# Zero-Downtime Migrations

The pattern is **expand-contract**, also called **parallel change**. Instead of
transforming a schema from state A to state B in one step, you pass through an
intermediate state that supports both, migrate the data and the readers, then remove the
old shape. Every intermediate state is a valid, deployable production state.

The reason this works is not clever DDL. It is that it decouples the schema change from
the code change, so neither one needs the other to be simultaneous — and simultaneity is
what causes downtime.

## 1. Core rules

**Never change a column in place.** `ALTER TABLE ... ALTER COLUMN ... TYPE`,
`RENAME COLUMN`, and `MODIFY COLUMN` are atomic from the database's perspective and
catastrophic from the application's: there is a window where deployed code references a
column that no longer exists under that name or type. Add a new column, migrate, drop the
old one. The same applies to renaming tables and changing constraint semantics.

**Deploys and migrations are separate artifacts, separately revertible.** If a migration
runs as part of the application's startup, then rolling back the deploy does not roll back
the schema, and the old code now runs against a new schema it was not tested against. Run
migrations as their own job, gated, with their own approval and their own rollback path.
Corollary: a deploy must never be blocked on a migration that is still backfilling.

**Code must tolerate both schema versions.** At any moment during a rolling deploy, both
the old and the new version of the application are running against the same database.
Therefore: every migration step must be compatible with the code version before it *and*
the code version after it. Write this down explicitly per step — "compatible with N-1 and
N" — and treat it as an acceptance criterion.

**Backfills are batched and throttled.** A single `UPDATE` over 400 million rows takes a
lock-free but enormous transaction, generates tens of GB of WAL/binlog, blocks
`autovacuum`/purge, blows out replication lag, and cannot be interrupted safely. Batch it
(5k-50k rows), commit each batch, sleep between batches, track progress durably, and
throttle on a live signal (replication lag, database CPU, or lock waits).

**Every step is independently revertible.** Before running step N, be able to state the
exact revert action for step N and confirm it is cheap. If a step's revert is "restore
from backup", it is not a step, it is a gamble. Steps that add things are trivially
revertible (drop the thing). Steps that remove things are not — which is why all removal
happens last, after a soak period, when the removal is provably unused.

**Soak between phases.** Do not run all four phases in one afternoon. Each phase needs
long enough in production to expose the traffic patterns you did not think of: the
monthly batch job, the reporting query, the mobile client version from 2024 that is still
in the field. Days, not minutes, between phases for a hot table.

**Additional rules worth stating:**

- Migrations take a `lock_timeout` and retry. An unbounded DDL statement waiting for a
  lock is an outage generator (see PostgreSQL hazards below).
- No `SELECT *` in application code. It makes column addition and removal unsafe.
- ORMs that generate DDL automatically (`synchronize: true`, `db.create_all()`) are
  banned in production.
- Feature flags gate the read switch, not a deploy. Switching reads should be a
  configuration change reversible in seconds.
- Have a way to measure parity between old and new representations before you trust the
  new one.

## 2. Worked example: retyping a hot column

Scenario: `orders` is 380 million rows, ~90 GB, taking 1200 writes/sec at peak. The
column `orders.legacy_ref` is `VARCHAR(32)` holding what is really a UUID; we need it to
be a proper `uuid` type named `order_ref`, indexed and `NOT NULL`. So this is both a
rename and a retype, on a table that is never idle.

Direct approach and why it fails:

- PostgreSQL: `ALTER TABLE orders ALTER COLUMN legacy_ref TYPE uuid USING legacy_ref::uuid;`
  takes `ACCESS EXCLUSIVE` and rewrites the entire 90 GB table. Every read and write on
  `orders` blocks for the duration (tens of minutes), and because the lock request queues,
  *every subsequent query also queues behind it* — including ones that would not have
  conflicted. This is a full outage.
- MySQL: `ALTER TABLE orders MODIFY COLUMN ...` with a type change is
  `ALGORITHM=COPY`, which historically blocks writes and, even with InnoDB online DDL
  where applicable, holds a metadata lock at start and end.

### Phase 1 — Expand

Add the new structure. Nothing reads or writes it yet. Fully backward compatible.

**PostgreSQL**

```sql
-- Fast: adding a nullable column with no default is a catalog-only change (PG 11+ also
-- makes non-volatile defaults catalog-only, but keep it NULL to be unambiguous).
SET lock_timeout = '3s';
ALTER TABLE orders ADD COLUMN order_ref uuid;
RESET lock_timeout;

-- Built outside a transaction, does not block writes. Takes two table scans and
-- waits for concurrent transactions; slow but non-blocking.
CREATE INDEX CONCURRENTLY IF NOT EXISTS orders_order_ref_idx ON orders (order_ref);

-- Add the future NOT NULL as a NOT VALID check constraint. NOT VALID takes a brief
-- ACCESS EXCLUSIVE lock but does NOT scan the table.
ALTER TABLE orders
  ADD CONSTRAINT orders_order_ref_not_null CHECK (order_ref IS NOT NULL) NOT VALID;
```

Verify the concurrent index actually succeeded — `CREATE INDEX CONCURRENTLY` can fail and
leave an invalid index behind that still costs write overhead:

```sql
SELECT c.relname, i.indisvalid
FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid
WHERE c.relname = 'orders_order_ref_idx';
-- indisvalid must be true; if false: DROP INDEX CONCURRENTLY orders_order_ref_idx; and retry.
```

**MySQL 8.0**

```sql
ALTER TABLE orders
  ADD COLUMN order_ref BINARY(16) NULL,
  ALGORITHM=INSTANT;

-- INSTANT cannot add an index. Add it separately with INPLACE (online, allows
-- concurrent DML, but still takes brief metadata locks at start and end).
ALTER TABLE orders
  ADD INDEX orders_order_ref_idx (order_ref),
  ALGORITHM=INPLACE, LOCK=NONE;
```

Being explicit about `ALGORITHM` and `LOCK` is important: if MySQL cannot satisfy the
requested algorithm it **errors instead of silently falling back to a blocking copy**.
Never run production DDL without them.

For very large tables or MySQL 5.7, use `gh-ost` instead:

```bash
gh-ost \
  --host=mysql-replica-a.db.internal --port=3306 \
  --database=app --table=orders \
  --alter="ADD COLUMN order_ref BINARY(16) NULL, ADD INDEX orders_order_ref_idx (order_ref)" \
  --allow-on-master --assume-rbr \
  --max-load='Threads_running=40' \
  --critical-load='Threads_running=120' \
  --chunk-size=1000 --dml-batch-size=100 \
  --max-lag-millis=1500 \
  --throttle-control-replicas='mysql-replica-b.db.internal:3306' \
  --cut-over=atomic --cut-over-lock-timeout-seconds=3 \
  --postpone-cut-over-flag-file=/tmp/ghost.orders.postpone \
  --initially-drop-ghost-table --initially-drop-old-table=false \
  --panic-flag-file=/tmp/ghost.orders.panic \
  --execute
```

`--postpone-cut-over-flag-file` is the operationally important flag: gh-ost does all the
copying, then waits until you delete the flag file to perform the ~sub-second cut-over.
You choose the moment, during business hours, with people watching.

**Rollback for Phase 1**: `DROP INDEX CONCURRENTLY orders_order_ref_idx;` then
`ALTER TABLE orders DROP COLUMN order_ref;` (fast in both engines). Zero risk — nothing
depends on the column.

**Verify Phase 1**: column exists and is nullable; index exists and is valid; write
latency on `orders` unchanged (the new index adds a small write cost — measure it);
no application errors; replication lag returned to baseline.

### Phase 2 — Dual write and backfill

Deploy code that writes **both** columns on every insert and update. The old column
remains the source of truth. Then backfill history.

Application-side dual write is preferred over a trigger because it is visible in code
review, deploys and reverts with the application, and does not add a per-row function
call to the hot write path. A trigger is the right choice when you cannot change all
writers (multiple services, batch jobs, direct SQL).

Trigger version, PostgreSQL:

```sql
CREATE OR REPLACE FUNCTION orders_sync_order_ref() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  IF NEW.legacy_ref IS NOT NULL AND NEW.order_ref IS DISTINCT FROM NEW.legacy_ref::uuid THEN
    NEW.order_ref := NEW.legacy_ref::uuid;
  END IF;
  RETURN NEW;
END;
$$;

CREATE TRIGGER orders_sync_order_ref_trg
  BEFORE INSERT OR UPDATE OF legacy_ref, order_ref ON orders
  FOR EACH ROW EXECUTE FUNCTION orders_sync_order_ref();
```

`CREATE TRIGGER` takes `ACCESS EXCLUSIVE` briefly — use `lock_timeout` and retry.

Backfill, PostgreSQL — batched by primary key, resumable, throttled:

```sql
CREATE TABLE IF NOT EXISTS backfill_progress (
  job_name    text PRIMARY KEY,
  last_id     bigint NOT NULL,
  rows_done   bigint NOT NULL DEFAULT 0,
  updated_at  timestamptz NOT NULL DEFAULT now()
);

INSERT INTO backfill_progress (job_name, last_id)
VALUES ('orders_order_ref', 0)
ON CONFLICT (job_name) DO NOTHING;
```

```sql
-- One batch. Run in a loop from a script, one transaction per batch.
WITH bounds AS (
  SELECT last_id FROM backfill_progress WHERE job_name = 'orders_order_ref' FOR UPDATE
),
batch AS (
  SELECT id, legacy_ref
  FROM orders
  WHERE id > (SELECT last_id FROM bounds)
  ORDER BY id
  LIMIT 5000
),
upd AS (
  UPDATE orders o
  SET order_ref = b.legacy_ref::uuid
  FROM batch b
  WHERE o.id = b.id
    AND o.order_ref IS NULL
    AND b.legacy_ref IS NOT NULL
  RETURNING o.id
)
UPDATE backfill_progress p
SET last_id    = COALESCE((SELECT max(id) FROM batch), p.last_id),
    rows_done  = p.rows_done + (SELECT count(*) FROM upd),
    updated_at = now()
WHERE p.job_name = 'orders_order_ref'
RETURNING p.last_id, p.rows_done;
```

Driver loop with throttling:

```bash
#!/usr/bin/env bash
set -euo pipefail

PSQL="psql -qtAX -v ON_ERROR_STOP=1 -h pg-primary.db.internal -U migrator -d app"
MAX_LAG_BYTES=$((256 * 1024 * 1024))   # 256 MB
SLEEP_BASE=0.15

while :; do
  # Throttle on the worst replica's lag before doing any work.
  lag=$($PSQL -c "SELECT COALESCE(max(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)), 0)::bigint
                  FROM pg_stat_replication;")
  if (( lag > MAX_LAG_BYTES )); then
    echo "throttling: replica lag ${lag} bytes"
    sleep 10
    continue
  fi

  out=$($PSQL -f batch.sql)
  last_id=${out%%|*}
  done_rows=${out##*|}
  echo "last_id=${last_id} rows_done=${done_rows}"

  # Terminate when a batch advanced nothing.
  [[ "${last_id}" == "${prev_id:-}" ]] && break
  prev_id=$last_id
  sleep "$SLEEP_BASE"
done
```

MySQL backfill is the same shape:

```sql
UPDATE orders
SET order_ref = UUID_TO_BIN(legacy_ref)
WHERE id > ? AND id <= ? AND order_ref IS NULL AND legacy_ref IS NOT NULL;
```

with the driver throttling on `SHOW REPLICA STATUS` `Seconds_Behind_Source` (or, better,
a `pt-heartbeat` derived lag, which does not go to 0 when replication is broken) and on
`Threads_running`. `pt-online-schema-change`'s `--max-lag` and `--check-interval` do this
for you if you route the backfill through it.

Throttle inputs worth wiring in, in priority order:

1. Replication lag on the *slowest* replica (bytes for PostgreSQL, `pt-heartbeat` seconds
   for MySQL).
2. Database CPU / `Threads_running` / active backend count.
3. Lock wait events or deadlock rate.
4. Application p99 latency on the affected endpoints — the only signal that measures what
   users experience.

Progress and ETA should be emitted as metrics so the backfill is observable:
`backfill_rows_done`, `backfill_rows_total`, `backfill_batch_duration_seconds`.

**Rollback for Phase 2**: revert the application deploy (stops dual writing) or
`DROP TRIGGER orders_sync_order_ref_trg ON orders;`, and stop the backfill script. The
partially populated `order_ref` column is harmless because nothing reads it. This is the
key property of expand-contract: an abandoned migration leaves inert artifacts, not
broken state.

**Verify Phase 2**: backfill reaches the end; then prove parity.

```sql
-- Must be 0. Run before considering the phase complete, and again after a soak.
SELECT count(*) FROM orders
WHERE legacy_ref IS NOT NULL
  AND (order_ref IS NULL OR order_ref <> legacy_ref::uuid);
```

On a 380M-row table this is an expensive scan; run it on a replica, or sample:

```sql
SELECT count(*) FROM orders TABLESAMPLE SYSTEM (1)
WHERE legacy_ref IS NOT NULL AND order_ref IS DISTINCT FROM legacy_ref::uuid;
```

Also validate the constraint now that data is complete — this scans the table but takes
only `SHARE UPDATE EXCLUSIVE`, so it does not block reads or writes:

```sql
ALTER TABLE orders VALIDATE CONSTRAINT orders_order_ref_not_null;
```

### Phase 3 — Read switch

Change readers to use `order_ref`, keeping dual writes on. Gate it with a flag so it
reverses in seconds.

```
if flag("orders.read_new_ref") {
    ref = row.OrderRef
} else {
    ref = parseUUID(row.LegacyRef)
}
```

Roll it out gradually: 1% -> 10% -> 50% -> 100%, watching error rate and latency at each
step. A shadow-compare mode (read both, use old, log mismatches) run for a few hours
before the switch turns "we think it's correct" into "we have measured zero mismatches
over 40 million reads".

Watch during rollout: application error rate, p99 latency on affected endpoints, index
usage (`pg_stat_user_indexes.idx_scan` on `orders_order_ref_idx` should climb — if it
does not, your queries are not using the new index and you have a plan problem, not a
data problem), and any query plan regression on the changed paths.

**Rollback for Phase 3**: flip the flag off. Instant, no schema change, no deploy. This
is the entire reason the read switch is a flag and not a deploy.

**Verify Phase 3**: zero mismatch in shadow compare; error rate flat; new index shows
scans; old index scan count on `legacy_ref` drops to near zero (which is also your proof
that nothing is still reading the old column).

### Phase 4 — Contract

Only after a soak period — at least one full business cycle, typically 1-2 weeks — and
only when you can prove the old column is unread.

Step 4a: stop writing the old column. Deploy code that writes `order_ref` only; drop the
trigger. Soak again (a few days). If something breaks, redeploy the dual-write version;
the old column is stale for that window but recoverable from `order_ref`.

Step 4b: prove it is unused. Check `pg_stat_user_indexes` / `pg_stat_statements` for any
reference to `legacy_ref`, grep the whole codebase including reporting tools, BI queries,
and scheduled jobs, and check for dependent views:

```sql
SELECT schemaname, viewname FROM pg_views
WHERE definition ILIKE '%legacy_ref%';

SELECT calls, query FROM pg_stat_statements
WHERE query ILIKE '%legacy_ref%' ORDER BY calls DESC LIMIT 20;
```

Step 4c: enforce and drop.

PostgreSQL — convert the validated check into a real `NOT NULL` without a table scan
(PG 12+ recognises an equivalent validated `CHECK` constraint and skips the scan; on
PG 18+ this is expressed via `NOT NULL NOT VALID` directly):

```sql
SET lock_timeout = '3s';
ALTER TABLE orders ALTER COLUMN order_ref SET NOT NULL;
ALTER TABLE orders DROP CONSTRAINT orders_order_ref_not_null;

-- Dropping a column is a catalog-only operation: fast, but takes ACCESS EXCLUSIVE.
ALTER TABLE orders DROP COLUMN legacy_ref;
RESET lock_timeout;
```

MySQL:

```sql
ALTER TABLE orders
  MODIFY COLUMN order_ref BINARY(16) NOT NULL,
  ALGORITHM=INPLACE, LOCK=NONE;

ALTER TABLE orders
  DROP COLUMN legacy_ref,
  ALGORITHM=INPLACE, LOCK=NONE;
```

A safer intermediate for the drop: rename the old column first
(`ALTER TABLE orders RENAME COLUMN legacy_ref TO legacy_ref_deprecated_20260814;`) and
leave it a week. Anything still referencing it fails loudly and immediately, and the
revert is another rename rather than a restore.

**Rollback for Phase 4**: once the column is dropped, rollback means re-adding the column
and re-deriving it from `order_ref` — possible here because the data is convertible in
both directions, but *not* possible in general (dropping a column whose data cannot be
reconstructed is irreversible). This asymmetry is why Phase 4 comes last and slowly.

**Verify Phase 4**: no errors after the drop; table size decreases after the next
`VACUUM FULL`/`pg_repack` (a plain `DROP COLUMN` in PostgreSQL does not reclaim space —
the data stays in the tuples until rows are rewritten); backups and the verification
pipeline still pass against the new schema.

## 3. Engine-specific hazards

### PostgreSQL

**`ACCESS EXCLUSIVE` and the lock queue.** This is the single most important PostgreSQL
DDL fact. A DDL statement requesting `ACCESS EXCLUSIVE` must wait for all existing
transactions touching the table to finish. While it waits, **it blocks every new query on
that table**, because lock requests are queued in order. So a 200 ms DDL statement behind
one 5-minute analytics query produces a 5-minute outage on that table. Mitigation:

```sql
SET lock_timeout = '3s';
-- ... DDL ...
RESET lock_timeout;
```

and retry with backoff. Three seconds of queueing is a latency blip; five minutes is an
incident. Also check for long-running transactions before starting:

```sql
SELECT pid, state, now() - xact_start AS xact_age, left(query, 80)
FROM pg_stat_activity
WHERE xact_start < now() - interval '1 minute'
  AND backend_type = 'client backend'
ORDER BY xact_start;
```

Every migration wrapper should set `lock_timeout` and `statement_timeout` by default.

**`CREATE INDEX CONCURRENTLY`.**
- Cannot run inside a transaction block — which means it cannot run inside most migration
  frameworks' default transactional migration. Mark the migration non-transactional
  (Rails `disable_ddl_transaction!`, Django `atomic = False`, golang-migrate: separate
  file).
- Takes two table scans and waits for all transactions older than the second scan to
  finish. On a busy table this can take hours. A single long-running transaction anywhere
  in the database can stall it indefinitely.
- On failure it leaves an **invalid** index that still incurs write overhead and is not
  used for reads. Always check `pg_index.indisvalid` afterwards and
  `DROP INDEX CONCURRENTLY` before retrying.
- `DROP INDEX CONCURRENTLY` and `REINDEX INDEX CONCURRENTLY` (PG 12+) exist too. Use them.

**Adding `NOT NULL`.** `ALTER COLUMN ... SET NOT NULL` normally scans the whole table
under `ACCESS EXCLUSIVE`. The two-step pattern above (`CHECK ... NOT VALID`,
`VALIDATE CONSTRAINT`, then `SET NOT NULL`) avoids that: the `NOT VALID` add is
catalog-only, the validation scan takes only `SHARE UPDATE EXCLUSIVE`, and PG 12+ then
uses the validated constraint to skip the scan when setting `NOT NULL`.

**Adding a column with a default.** PG 11+ stores a non-volatile default in the catalog
(`pg_attribute.atthasmissing`) — instant, no rewrite. But a *volatile* default
(`DEFAULT gen_random_uuid()`, `DEFAULT now()` on some paths) still rewrites the table.
Add the column nullable, backfill in batches, then `SET DEFAULT`.

**Enum changes.** `ALTER TYPE ... ADD VALUE` cannot run inside a transaction block before
PG 12 and, even after, the new value cannot be used in the same transaction that adds it.
`ALTER TYPE ... RENAME VALUE` exists (PG 10+); removing a value does not — it requires
creating a new type and rewriting every column that uses it, under `ACCESS EXCLUSIVE`.
Practical advice: prefer a lookup table with a foreign key, or a `text` column with a
`CHECK` constraint, over a native enum for anything expected to change.

**Foreign keys.** `ADD FOREIGN KEY` scans and locks both tables. Use
`ADD CONSTRAINT ... FOREIGN KEY ... NOT VALID` then `VALIDATE CONSTRAINT` — same pattern
as `CHECK`.

**Changing column type.** Any type change other than a small set of binary-coercible ones
(e.g. `varchar(32)` -> `varchar(64)`, `varchar` -> `text`) rewrites the table. Widening a
`varchar` length limit is free; narrowing it is not.

**Table rewrites and `VACUUM`.** After a large backfill, the table is bloated with dead
tuples and autovacuum may fall behind. Consider `pg_repack` (online) rather than
`VACUUM FULL` (`ACCESS EXCLUSIVE` for the duration). Also make sure the backfill did not
push the table past `autovacuum_freeze_max_age`, triggering an aggressive anti-wraparound
vacuum at an inconvenient time.

**Partitioned tables.** `ATTACH PARTITION` takes `ACCESS EXCLUSIVE` on the parent (PG 14+
reduced this to `SHARE UPDATE EXCLUSIVE` in the common case). Add a matching `CHECK`
constraint on the child first so attach skips the validation scan.

### MySQL

**Online DDL algorithms**, from cheapest to most expensive:

| `ALGORITHM` | Rebuilds table | Permits concurrent DML | Typical uses |
|---|---|---|---|
| `INSTANT` | no | yes | add column (8.0.12+, at end of row; 8.0.29+ anywhere), drop column (8.0.29+), rename column, set/drop default, extend `VARCHAR` within the same length-byte class |
| `INPLACE` | sometimes | usually (`LOCK=NONE`) | add/drop index, add FK (with `foreign_key_checks=0`), change `NULL`/`NOT NULL`, add/drop virtual column |
| `COPY` | yes | **no** (`LOCK=SHARED` at best) | type changes, primary key changes, changing row format, converting charset |

Always specify both `ALGORITHM=` and `LOCK=` so an unexpected `COPY` errors instead of
running. `ALGORITHM=INSTANT` operations still take a brief exclusive metadata lock;
`INSTANT`-added columns also accumulate row-format versions, and there is a hard limit
(64 instant-add operations before a rebuild is required — check
`information_schema.INNODB_TABLES.INSTANT_COLS` / `TOTAL_ROW_VERSIONS`).

**Metadata locks (MDL)** are MySQL's version of the lock-queue problem. Any DDL needs an
exclusive MDL at the start and end. A long-running `SELECT` (or an open transaction that
touched the table and never committed) holds a shared MDL and blocks the DDL, which then
blocks all new queries on that table. Set `lock_wait_timeout` (a session variable
governing MDL acquisition, default 31536000 seconds — one year):

```sql
SET SESSION lock_wait_timeout = 5;
```

Check what is holding MDL:

```sql
SELECT * FROM performance_schema.metadata_locks WHERE OBJECT_NAME = 'orders';
SELECT * FROM information_schema.INNODB_TRX ORDER BY trx_started LIMIT 10;
```

**Replication of DDL.** In statement-based or mixed binlog format, DDL replicates as a
statement and executes serially on each replica — a 40-minute `ALTER` on the primary is a
40-minute replication stall on every replica, which usually matters more than the primary
impact. With MySQL 8.0's atomic DDL and row-based replication the exposure is smaller but
the serialization on the replica applier is still real.

**gh-ost vs pt-online-schema-change.** Both build a shadow table, copy rows in chunks,
and cut over with a rename.
- `pt-online-schema-change` uses triggers on the original table to keep the shadow in
  sync. Triggers add write latency, are subject to the same MDL problems, and can
  interact badly with existing triggers.
- `gh-ost` reads the binary stream instead — no triggers, lower impact on the primary,
  can run the copy against a replica, supports pausing/throttling interactively, and
  supports `--postpone-cut-over-flag-file` so the cut-over happens when you choose. This
  is why it is the default recommendation for large hot tables.
- Both require a primary key or unique key, and neither handles foreign keys pointing at
  the table well. Audit FKs before starting.

**Other MySQL notes.** `pt-heartbeat` for lag measurement, because
`Seconds_Behind_Source` reports 0 when the replica's applier thread has stopped. Watch
`innodb_online_alter_log_max_size` — an `INPLACE` DDL buffers concurrent DML into a
temporary log, and if that log overflows the DDL fails after doing all the work.

## 4. Rollback summary

| Phase | State after | Revert action | Cost |
|---|---|---|---|
| 1 Expand | new column + index exist, unused | drop index concurrently, drop column | seconds, zero risk |
| 2 Dual write + backfill | both columns written, history migrating | revert deploy / drop trigger, stop backfill | seconds; leaves inert partial data |
| 3 Read switch | reads from new, writes to both | flip feature flag off | seconds; no schema change |
| 4a Stop old write | writes only new; old column stale | redeploy dual write, re-backfill the gap | minutes; recoverable |
| 4b Drop old column | only new column exists | re-add column and re-derive (only if derivable) | expensive; often irreversible |

The asymmetry is the design: risk is concentrated in the last step, and the last step is
the one you take after the longest soak, with the most evidence, at the calmest moment.

## 5. Pre-flight checklist for any production migration

- [ ] The change is expressed as expand-contract; no in-place column change.
- [ ] Migration runs as its own job, not on application startup.
- [ ] Each step's compatibility with code version N-1 and N is written down.
- [ ] Each step's revert action is written down and is cheap.
- [ ] `lock_timeout` (PostgreSQL) / `lock_wait_timeout` (MySQL) set, with retry.
- [ ] `ALGORITHM=` and `LOCK=` specified explicitly on every MySQL `ALTER`.
- [ ] `CREATE INDEX CONCURRENTLY` migrations marked non-transactional; `indisvalid`
      checked afterwards.
- [ ] Long-running transactions checked for immediately before DDL.
- [ ] Backfill is batched, resumable (durable progress), and throttled on replica lag.
- [ ] Backfill emits progress metrics and has a measured ETA.
- [ ] Estimated WAL/binlog volume checked against archive throughput and disk headroom.
- [ ] Parity query defined and run before the read switch.
- [ ] Read switch is behind a feature flag with gradual rollout.
- [ ] Soak period defined per phase (>= one business cycle before contract).
- [ ] Dependent views, reporting queries, BI tools, and cron jobs audited for the old
      column before dropping it.
- [ ] Tested against a production-sized restore, with timings recorded.
- [ ] Rollout scheduled when the people who understand it are awake and available.
