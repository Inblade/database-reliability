# Backup Verification

**A backup you have not restored is not a backup. It is a file with an optimistic name.**

Backup jobs report on whether the *job* succeeded. Nobody is paid to check whether the
*artifact* is restorable. The gap between those two facts is where data-loss incidents
live.

## 1. Failure modes of unverified backups

Each of these produces a green backup job.

**Truncated or partial artifact.** The dump is streamed to object storage; the process is
OOM-killed at 80%; the uploader still finalises a multipart upload. You have a 340 GB
file where a 420 GB file should be. `pg_restore -l` fails at the end of the TOC; nobody
ran `pg_restore -l`. Related: a `pg_dump | gzip | aws s3 cp -` pipeline where only the
last command's exit code is checked, so a failing `pg_dump` yields a valid, tiny gzip.
Always use `set -o pipefail`.

**Encrypted with a key nobody has.** Backups are encrypted with a KMS key. The key is in
the same account/region/cluster as the database. The failure that destroys the database
destroys or blocks access to the key. Or: the key was rotated and old material was
scheduled for deletion, and the retention window on backups is longer than the key's.
Verification catches this because verification decrypts.

**Missing WAL / binlog segments.** The base backup is intact but the WAL archive has a
hole — `archive_command` failed for 40 minutes during a disk-full event, the alert was
routed to a channel nobody watches, and archiving resumed afterwards. The base backup is
now only restorable to a point *before* the gap, and PITR to anything after it is
impossible. Same shape in MySQL: `binlog_expire_logs_seconds` shorter than the interval
between full backups, or `PURGE BINARY LOGS` run by a disk-space cleanup script.

**Restore takes 14 hours and nobody knew.** The backup is perfect. It is a 4 TB logical
dump. `pg_restore` single-threaded with index rebuilds takes most of a day. The RTO in
the DR document says 2 hours. That number was never measured, only asserted. Restore
duration is a *property of the backup*, and it drifts upward as data grows — silently.

**Schema-only dump.** Somebody added `--schema-only` (or `-s`) while debugging, or the
backup runs as a role without `SELECT` on the tables and `pg_dump` happily emits an empty
but valid archive. File size dropped from 400 GB to 12 MB and no alert fired because
nobody alerts on backup size deltas.

**Backing up a broken replica.** Backups are taken from a replica to spare the primary.
Replication broke three weeks ago. The replica is consistent and restorable — it is just
three weeks stale. Every backup since has been a perfect copy of stale data. This one is
particularly nasty because checksum and consistency checks all pass.

**Other recurring ones:** backup and database in the same blast radius (same region, same
account, same storage bucket a compromised credential can delete); retention policy
shorter than the time to *notice* corruption (logical corruption discovered on day 40
with 30-day retention); restore requires a tool version no longer installed anywhere;
`--exclude-table` on the table that mattered; large objects not included in the dump
(`pg_dump` includes them by default only for non-`--schema-only`/full dumps; selective
dumps with `-t` silently drop them).

## 2. Design of an automated verification pipeline

The core loop: **on a schedule, restore the most recent backup into disposable
infrastructure, prove it is correct, record how long it took, then destroy it.**

Ephemeral infrastructure matters for three reasons: it costs nothing between runs, it
guarantees no shared state contaminates the result, and the restore exercises the *same
path* a real DR restore would take.

### Layer 1 — artifact integrity (cheap, run on every backup)

Runs immediately after the backup, before anything else.

- **Object-store checksum**: verify the uploaded object's ETag/SHA-256 against the
  locally computed digest. Confirms the bytes that left match the bytes that landed.
- **Size delta**: compare against a trailing 7-run median. Alert on a change beyond
  +/- 30% or on any drop below 50%. This catches `--schema-only` and truncation.
- **PostgreSQL, physical**: `pg_verifybackup /path/to/backup` (PG 13+) validates
  `backup_manifest` — every file present, correct size, correct checksum. Exit 0 or fail.
  With pgBackRest, `pgbackrest --stanza=main verify` does the equivalent including WAL.
- **PostgreSQL, logical**: `pg_restore --list backup.dump > /dev/null` parses the whole
  TOC and fails on truncation. For plain-SQL dumps, at minimum verify the trailing
  `-- PostgreSQL database dump complete` marker and gzip integrity (`gzip -t`).
- **MySQL/Percona XtraBackup**: `xtrabackup --prepare --target-dir=...` — a non-zero exit
  status means the backup cannot be made consistent. The `completed OK!` line at the end
  of the log is the other signal; check both. For `mysqldump`, check for the trailing
  `-- Dump completed on ...` line, which is only written on success.
- **mydumper**: verify the `metadata` file exists and contains a binlog position.

### Layer 2 — restore into ephemeral infrastructure (nightly)

1. Provision: a Kubernetes Job with an ephemeral PVC, or a spot/preemptible VM, or an
   RDS/Cloud SQL restore-to-new-instance. Size it like production or note the difference
   — restoring onto faster hardware invalidates the RTO measurement.
2. Fetch the backup from object storage (this measures download throughput, which is
   often the dominant RTO term — 4 TB at 250 MB/s is 4.4 hours before any database work).
3. Restore. Record wall-clock time for each phase separately: download, prepare/extract,
   replay, index build, analyze.
4. Start the database and wait for it to accept connections.

### Layer 3 — structural consistency (post-restore)

- **PostgreSQL**: `amcheck`. `bt_index_check()` for a cheap check under a normal lock,
  `bt_index_parent_check()` for a thorough one (takes `ShareLock`, fine on a throwaway
  instance). Add `heapallindexed => true` to verify every heap tuple has an index entry —
  this catches the corruption classes that a plain index check misses. On a throwaway
  restore you can afford the expensive variant; run it over all indexes on the top-N
  largest tables and rotate the rest.

  ```sql
  CREATE EXTENSION IF NOT EXISTS amcheck;

  SELECT bt_index_parent_check(index => c.oid, heapallindexed => true)
  FROM pg_index i
  JOIN pg_class c ON c.oid = i.indexrelid
  JOIN pg_class t ON t.oid = i.indrelid
  JOIN pg_namespace n ON n.oid = c.relnamespace
  WHERE c.relam = (SELECT oid FROM pg_am WHERE amname = 'btree')
    AND n.nspname NOT IN ('pg_catalog', 'pg_toast')
    AND i.indisready AND i.indisvalid
  ORDER BY pg_relation_size(t.oid) DESC
  LIMIT 50;
  ```

  Also run a full-table read to force detection of page-level corruption when
  `data_checksums` is on: `SELECT count(*) FROM each_large_table;` or `VACUUM (DISABLE_PAGE_SKIPPING) ANALYZE;`
  A checksum failure raises `ERROR: invalid page in block ...`.

- **MySQL**: `CHECK TABLE ... EXTENDED` on InnoDB tables (or `mysqlcheck --all-databases
  --check --extended`). Note that InnoDB's `CHECK TABLE` is less thorough than its MyISAM
  ancestor; supplement with `innodb_force_recovery = 0` startup success, a clean error
  log (no `Database page corruption` / `Checksum mismatch`), and
  `SELECT * FROM information_schema.INNODB_TABLESPACES` sanity. A full logical dump of
  the restored instance (`mysqldump --all-databases > /dev/null`) forces a full read of
  every row and every clustered index — a crude but effective corruption sweep.

### Layer 4 — semantic validation (the part most teams skip)

Structural correctness does not mean the data is the right data. This layer is what
catches the "backing up a broken replica" case.

- **Row counts vs source.** For each of the top ~30 tables, compare `count(*)` on the
  restored instance against the source at the backup's snapshot time. Exact match is only
  possible for a point-consistent backup; otherwise compare against the source's count as
  of the backup LSN/GTID, or accept a tolerance band and alert on anything outside it.
  Cheap approximation for large tables: `reltuples` from `pg_class` after `ANALYZE`, or
  `information_schema.TABLES.TABLE_ROWS` for MySQL — good to a few percent, enough to
  catch a missing table.

- **Freshness / latest-timestamp check.** The single highest-value check. For the busiest
  append-heavy tables, assert that the newest row is close to the backup time:

  ```sql
  SELECT max(created_at) AS newest,
         now() - max(created_at) AS staleness
  FROM orders;
  ```

  Fail the verification if `staleness > backup_age + tolerance` (e.g. backup taken 6
  hours ago, newest order is 21 days old -> the source was a dead replica). Do this for
  3-5 tables that are guaranteed to receive writes continuously.

- **Business invariants, sampled.** Pick invariants that must hold in any consistent
  snapshot and are cheap to evaluate:

  ```sql
  -- referential integrity that is enforced by application code, not FKs
  SELECT count(*) FROM order_items oi
  LEFT JOIN orders o ON o.id = oi.order_id
  WHERE o.id IS NULL;                                   -- must be 0

  -- ledger balance
  SELECT sum(amount_cents) FROM ledger_entries;         -- must be 0

  -- no future-dated rows
  SELECT count(*) FROM events WHERE occurred_at > now() + interval '1 hour';  -- must be 0
  ```

  Keep the invariant set small (5-15 assertions), fast, and owned by the application
  team. They are also excellent regression detectors for migrations.

- **Application smoke test.** The strongest version: point a copy of the application (or
  its integration test suite, read-only subset) at the restored database and run it. This
  verifies schema compatibility, extension availability, role/grant correctness, and
  sequence state all at once.

- **Grants, roles, extensions, sequences.** Logical dumps commonly lose role membership
  and ownership if not dumped with `pg_dumpall --globals-only`. Verify that the expected
  roles exist and that sequences are ahead of `max(id)` — a restored sequence behind its
  table causes duplicate-key errors on the first write after a DR cutover, which is a
  spectacular way to fail an already-bad day.

  ```sql
  SELECT s.relname AS seq, last_value
  FROM pg_class s JOIN pg_sequences q ON q.sequencename = s.relname
  WHERE s.relkind = 'S';
  ```

### Layer 5 — PITR verification specifically

Full-backup restore proves the base is good. It does **not** prove you can recover to an
arbitrary point in time, which is what you actually need for "someone ran `DELETE`
without a `WHERE` at 14:37".

The PITR test:

1. Pick a recovery target strictly *between* two base backups — e.g. base backup at
   02:00, target 13:12:00 today. This forces WAL/binlog replay.
2. Restore the base backup, then replay to the target.

   PostgreSQL: restore, then set in `postgresql.conf` (PG 12+; these are no longer in
   `recovery.conf`) and create `recovery.signal`:

   ```ini
   restore_command = 'pgbackrest --stanza=main archive-get %f "%p"'
   recovery_target_time = '2026-07-31 13:12:00+00'
   recovery_target_action = 'promote'
   recovery_target_inclusive = 'on'
   ```

   Or with pgBackRest directly:

   ```bash
   pgbackrest --stanza=main --type=time \
     --target="2026-07-31 13:12:00+00" --target-action=promote \
     --delta restore
   ```

   MySQL: restore the base with `xtrabackup --prepare` (recording the binlog position
   from `xtrabackup_binlog_info`), then:

   ```bash
   mysqlbinlog --start-position=194 --stop-datetime="2026-07-31 13:12:00" \
     binlog.000431 binlog.000432 | mysql -h 127.0.0.1 -u root
   ```

   With GTIDs, prefer `--start-position` derived from `xtrabackup_binlog_info` /
   `--exclude-gtids` over datetimes.

3. Assert a **known marker**. Write a heartbeat row every minute in production:

   ```sql
   -- production, every 60s
   INSERT INTO recovery_heartbeat (observed_at, token)
   VALUES (now(), gen_random_uuid());
   ```

   After PITR to 13:12:00, assert that heartbeat rows exist up to 13:12 and none after.
   That is a precise, unambiguous proof of correct point-in-time recovery — far better
   than "the database started".

4. Verify WAL/binlog continuity independently and continuously, not just at test time:
   PostgreSQL — alert if `pg_stat_archiver.last_failed_wal` is recent or
   `last_archived_time` is older than a few minutes; pgBackRest `verify` checks the
   archive for gaps. MySQL — verify the set of binlog files in the archive has no
   sequence gap and that retained binlogs reach back past the oldest full backup.

### Layer 6 — record restore duration as the real RTO

The verification pipeline is also your RTO instrument. Emit per-phase durations as
metrics on every run:

```
db_restore_duration_seconds{cluster="app-prod",phase="download"}    3120
db_restore_duration_seconds{cluster="app-prod",phase="prepare"}      840
db_restore_duration_seconds{cluster="app-prod",phase="wal_replay"}  1560
db_restore_duration_seconds{cluster="app-prod",phase="index_build"}  420
db_restore_duration_seconds{cluster="app-prod",phase="validate"}     260
db_restore_total_seconds{cluster="app-prod"}                        6200
db_backup_verified_timestamp_seconds{cluster="app-prod"}    1.7538e+09
db_backup_size_bytes{cluster="app-prod"}                    4.31e+11
```

Now RTO is a measured number with a trend line, and you can alert when it approaches the
committed value:

- Page when `db_restore_total_seconds > 0.7 x rto_target_seconds` — you are on track to
  breach and have time to fix it.
- Track the trend: restore time growing 8% a month means you will breach in six months.
  That is a capacity-planning input, not an incident.

Publish the measured RTO in the DR document and date it. An RTO without a measurement
date is a wish.

### Layer 7 — alerting

Two distinct alert classes, and the second is the one people forget:

1. **Verification failed** — a restore or a check returned non-zero. Severity: high, but
   not necessarily paging at 03:00 unless the last *successful* verification is also old.
2. **Verification is stale** — no successful verification within N intervals. This
   catches the pipeline itself being broken, which is a silent failure that the first
   alert can never detect (a job that never runs never fails).

```yaml
groups:
  - name: backup-verification
    rules:
      - alert: BackupVerificationFailed
        expr: db_backup_verification_success == 0
        for: 15m
        labels:
          severity: critical
        annotations:
          summary: "Backup verification failed for {{ $labels.cluster }}"
          runbook_url: "https://runbooks.internal/db/backup-verification"

      - alert: BackupVerificationStale
        expr: time() - db_backup_verified_timestamp_seconds > 172800
        for: 30m
        labels:
          severity: critical
        annotations:
          summary: "No verified restore of {{ $labels.cluster }} in over 48h"

      - alert: BackupSizeAnomaly
        expr: |
          abs(
            db_backup_size_bytes
            - avg_over_time(db_backup_size_bytes[7d])
          ) / avg_over_time(db_backup_size_bytes[7d]) > 0.30
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Backup size for {{ $labels.cluster }} deviates >30% from 7d average"

      - alert: RestoreTimeApproachingRTO
        expr: db_restore_total_seconds > 0.7 * db_rto_target_seconds
        for: 1h
        labels:
          severity: warning
        annotations:
          summary: "Measured restore time is within 30% of the committed RTO"

      - alert: WALArchiveFailing
        expr: pg_stat_archiver_failed_count > 0
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "WAL archiving is failing; PITR window is decaying"
```

### Layer 8 — cost control

Verification restores are the second-largest database cost line if you are careless.

- Use spot/preemptible instances with checkpointing, or serverless/burstable tiers. A
  restore is throughput-bound, not latency-bound.
- Tier the cadence by criticality: tier-0 clusters verified nightly with full semantic
  checks and a weekly PITR test; tier-1 weekly; tier-2 monthly. Integrity checks (Layer 1)
  run on *every* backup regardless — they are nearly free.
- Restore into the same region as the backup bucket. Cross-region egress on 4 TB is
  frequently more expensive than the compute.
- Delete the instance and volume in a `finally`/`onExit` block, and add an independent
  reaper that deletes any verification resource older than N hours by label. Orphaned
  verification volumes are a classic recurring cost surprise.
- Sample rather than sweep for expensive checks: full `bt_index_parent_check` on 50
  largest indexes nightly, rotating through the rest weekly.
- Use storage-snapshot restores (EBS snapshot -> volume, or cloud-native snapshot clone)
  where available; they are far cheaper and faster than a logical restore, but note they
  verify a *different* thing (the snapshot chain, not the dump).

## 3. Concrete pipeline outline

```
stage 0  post-backup integrity              (runs on the backup host, every backup)
         - set -o pipefail on every pipeline
         - compute SHA-256, compare with object-store checksum
         - pg_verifybackup / pg_restore --list / xtrabackup --prepare (dry) exit status
         - size delta vs trailing 7-run median
         - emit: db_backup_size_bytes, db_backup_integrity_success
         - alert: BackupSizeAnomaly, integrity failure -> ticket + Slack

stage 1  provision ephemeral target         (CI runner / K8s Job, nightly 02:30 UTC)
         - create namespace + PVC sized 1.3x backup, or spot VM
         - label everything verify=true, ttl=6h  (reaper deletes strays)
         - start timer

stage 2  fetch + restore                    (in the ephemeral target)
         - download from object storage      -> phase metric: download
         - decrypt with the DR KMS key, NOT the primary key   <- proves key access
         - pg_basebackup restore / pgbackrest restore / xtrabackup --prepare --copy-back
                                             -> phase metric: prepare
         - start server, wait for readiness  -> phase metric: startup

stage 3  structural checks                  (in the ephemeral target)
         - amcheck bt_index_parent_check(heapallindexed) on top-50 indexes
         - full scan of top-10 tables to trip data checksums
         - MySQL: mysqlcheck --check --extended; scan error log for corruption strings
         - fail fast on first error

stage 4  semantic checks                    (in the ephemeral target)
         - row counts / reltuples vs recorded source counts (tolerance band)
         - freshness: max(created_at) per hot table vs backup timestamp
         - business invariants (ledger sums to 0, no orphan FKs, no future rows)
         - sequences ahead of max(id); expected roles and extensions present
         - optional: run the app's read-only integration suite against it

stage 5  PITR check                         (weekly, separate job)
         - restore base + replay to a target between two base backups
         - assert recovery_heartbeat rows exist up to the target and none after

stage 6  publish + teardown                 (always runs, even on failure)
         - push phase durations + success flag to Pushgateway / OTLP
         - write a one-line result to the verification log table
         - destroy namespace/VM/volume; reaper cleans anything missed
         - alert on: verification failure (critical), staleness > 48h (critical),
                     restore time > 70% of RTO (warning)
```

What runs where, explicitly: stage 0 on the backup host (or the backup sidecar); stages
1-6 in a dedicated verification namespace or account with **read-only** access to the
backup bucket and **no** network path to production. That isolation is deliberate — the
verification environment holds a full copy of production data and must be treated as
production-sensitive, but it must never be able to write to production.

### Kubernetes CronJob snippet

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: pg-restore-verify
  namespace: db-verification
spec:
  schedule: "30 2 * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 7
  startingDeadlineSeconds: 3600
  jobTemplate:
    spec:
      backoffLimit: 1
      activeDeadlineSeconds: 28800
      ttlSecondsAfterFinished: 86400
      template:
        metadata:
          labels:
            app: pg-restore-verify
            ttl: 6h
        spec:
          restartPolicy: Never
          serviceAccountName: restore-verifier
          securityContext:
            runAsNonRoot: true
            runAsUser: 26
            fsGroup: 26
          containers:
            - name: verify
              image: registry.example.internal/db/restore-verifier:1.8.2
              command: ["/usr/local/bin/verify-restore.sh"]
              args:
                - --stanza=app-prod
                - --target-dir=/restore
                - --checks=/etc/verify/checks.sql
                - --pushgateway=http://pushgateway.monitoring.svc:9091
              env:
                - name: PGBACKREST_REPO1_S3_BUCKET
                  value: db-backups-prod
                - name: PGBACKREST_REPO1_CIPHER_PASS
                  valueFrom:
                    secretKeyRef:
                      name: pgbackrest-dr-key
                      key: cipher-pass
                - name: RTO_TARGET_SECONDS
                  value: "10800"
              resources:
                requests:
                  cpu: "4"
                  memory: 8Gi
                limits:
                  cpu: "8"
                  memory: 16Gi
              volumeMounts:
                - name: restore
                  mountPath: /restore
                - name: checks
                  mountPath: /etc/verify
                  readOnly: true
          volumes:
            - name: restore
              ephemeral:
                volumeClaimTemplate:
                  spec:
                    accessModes: ["ReadWriteOnce"]
                    storageClassName: fast-ssd
                    resources:
                      requests:
                        storage: 600Gi
            - name: checks
              configMap:
                name: verification-checks
```

`ephemeral.volumeClaimTemplate` is the important detail: the PVC is created with the Pod
and deleted with it, so a failed run cannot leave a 600 GB volume behind.

## 4. 3-2-1, immutability, and ransomware

**3-2-1**: at least 3 copies of the data, on 2 different media/storage classes, with 1
off-site. The modern restatement is **3-2-1-1-0**: plus 1 immutable/offline copy, and 0
verification errors. The trailing zero is the entire subject of this document.

Practical translation for a cloud database:

- Copy 1: the running database (plus its synchronous replica — note that a replica is
  *not* a backup; it replicates `DROP TABLE` in milliseconds).
- Copy 2: automated backups in the primary region's object storage.
- Copy 3: cross-region replicated copy, in a **different account** with different
  credentials. Same-account backups die with a compromised root credential.

**Immutability.** Object Lock in compliance mode (S3 Object Lock, GCS retention policy,
Azure immutable blob storage) prevents deletion or overwrite for a retention period even
by an account administrator. This is the specific control that survives a credential
compromise. Requirements to get it right:

- Enable versioning and Object Lock at bucket creation (S3 Object Lock cannot be enabled
  on an existing bucket without support intervention).
- Compliance mode, not governance mode, for the copy you are betting the company on —
  governance mode can be bypassed with `s3:BypassGovernanceRetention`.
- The backup writer's IAM role gets `s3:PutObject` only. **No** `s3:DeleteObject`, no
  lifecycle-configuration permissions. Deletion is done by a lifecycle policy managed
  from a separate identity.
- The verification role gets `s3:GetObject` only.
- Retention period longer than your detection time for logical corruption. If it can take
  45 days to notice that a background job has been quietly corrupting rows, 30-day
  retention is a policy that guarantees loss.

**Ransomware framing.** Assume the attacker has the same credentials your automation has,
and has had them for weeks. Under that assumption:

- Encrypted backups protect confidentiality, not availability. Immutability protects
  availability.
- Backup deletion is usually the *first* action in a modern intrusion, well before
  encryption. Alert on unusual `DeleteObject`/`DeleteBucket` API volume on backup buckets
  and on any change to lifecycle or Object Lock configuration.
- Keep a copy the production automation cannot reach at all: a different cloud provider,
  or offline/tape for the highest tier. The test is: "which single credential, if
  compromised, destroys all copies?" If the answer is not "none", you have one copy.
- Keep the *restore tooling and credentials* somewhere independent of the production
  identity provider. A DR runbook that requires SSO through the compromised IdP is not a
  DR runbook.

## 5. Game-day drills

Automation verifies the artifact. Drills verify the *organisation*. Run a manual restore
drill quarterly per tier-0 database, with these rules:

- **Unannounced timing within an announced window** ("some day this quarter"). Fully
  announced drills test the person who prepared, not the process.
- **The runbook is the only allowed input.** If someone has to ask the one person who
  knows, that is the finding. Log every such question — each is a runbook gap.
- **Rotate the operator.** The person who wrote the automation is not allowed to drive.
- **Include the boring parts**: opening the incident channel, paging the right rotation,
  finding the credentials, getting network access to the DR environment, and telling
  stakeholders. These consistently take longer than the restore itself.
- **Scenario variety**, not just "restore the latest backup":
  - accidental `DELETE` at a known past time (PITR to a specific second),
  - region loss (restore from the cross-region copy with the DR key),
  - logical corruption discovered 10 days late (restore to a point before it, reconcile
    the delta),
  - primary credential compromised (restore using only the break-glass identity),
  - single-table restore into the live database without downtime.
- **Record the timeline** with real timestamps: detection -> decision -> restore start ->
  database up -> validated -> traffic restored. That timeline is your true RTO, and it is
  always longer than the automated measurement because it includes humans.
- **Produce findings, not a pass/fail.** Every drill should generate 3-10 concrete
  runbook or tooling changes. A drill that produces none was not hard enough.

## 6. Checklist

- [ ] Every backup pipeline uses `set -o pipefail`; exit status of the producer is checked.
- [ ] Integrity check (`pg_verifybackup` / `pg_restore --list` / `xtrabackup --prepare`)
      runs on every backup.
- [ ] Backup size anomaly alert configured against a trailing median.
- [ ] Full restore into ephemeral infrastructure runs at least nightly for tier-0.
- [ ] Restore uses the DR key, proving key availability independent of production.
- [ ] `amcheck` / `CHECK TABLE EXTENDED` runs post-restore.
- [ ] Freshness assertion on 3+ continuously written tables (catches the stale-replica case).
- [ ] Business invariants asserted post-restore and owned by the application team.
- [ ] Sequences, roles, grants, and extensions verified.
- [ ] PITR tested weekly against a heartbeat table with an exact recovery target.
- [ ] WAL/binlog archive continuity alerted on continuously, not only at test time.
- [ ] Per-phase restore durations exported; RTO is a measured, dated number.
- [ ] Alerts exist for both verification failure and verification staleness.
- [ ] Backups exist in a second account/region; at least one copy is immutable.
- [ ] The backup writer identity has no delete permission.
- [ ] Retention exceeds realistic detection time for logical corruption.
- [ ] Verification resources are labelled and reaped; cost is tracked.
- [ ] Quarterly unannounced game-day drill per tier-0 database, with recorded timeline.
