# Failover Runbook

A generic promote / verify / repoint procedure. Engine-specific commands are given for
PostgreSQL and MySQL, but the structure is the same for any primary-replica system.

Read the whole thing before you need it. The parts people get wrong under pressure are
fencing (step 2), TTL (step 5), and not resurrecting the old primary (step 6).

## 0. Decide

Failover is not free. It costs an availability blip, possible data loss, a topology
rebuild, and hours of follow-up work. The first decision is whether to do it at all.

### Symptoms table

| Symptom | Failover? | Reasoning |
|---|---|---|
| Primary host unreachable, replicas healthy, no recovery ETA | **Yes** | This is the case failover exists for. |
| Primary storage volume failed / filesystem read-only | **Yes** | Not recoverable in place. |
| Primary OOM-killed, restarting, crash recovery in progress | **Usually wait** | Crash recovery is often faster than failover + rebuild. Check WAL/redo replay progress; if it is advancing, wait. |
| Disk full on primary | **Wait, then fix** | Free space (drop old WAL/binlogs after archiving, truncate logs, extend the volume). Failing over to a replica that shares a storage pattern just moves the problem, and a replica may fill within minutes of taking writes. |
| Very high replication lag, primary healthy | **No** | Failing over to a lagging replica *causes* data loss. Fix the lag. |
| High CPU / slow queries / lock contention, primary responding | **No** | Failover does not fix a bad query plan or a runaway workload. The new primary inherits the workload and, with a cold cache, performs worse. |
| Connection exhaustion (`too many clients`) | **No** | Fix the pooler or kill the offending sessions. Failover under connection exhaustion usually fails, because the promotion tooling also needs a connection. |
| Corruption detected on primary | **Careful** | Check whether corruption has already replicated. If it has, failover does not help and you need a restore. |
| Planned maintenance / version upgrade | **Yes, planned** | Use switchover, not failover: it is a controlled, zero-data-loss variant. |
| Network partition, primary alive but unreachable from applications | **Careful** | Highest split-brain risk. Fencing is mandatory. Verify from multiple vantage points first. |
| Replica promoted itself (automation fired) | **Assess, do not fight it** | Confirm the outcome, fence the old primary, then repoint. Two operators pulling in opposite directions is worse than either outcome. |

### When to wait instead

Wait when: the primary is making forward progress (crash recovery advancing, queries
completing slowly but completing); the fault is workload-induced and will follow you; you
cannot yet confirm the primary is truly dead; no replica is sufficiently caught up; or the
expected repair time is shorter than the expected failover + rebuild time.

Write down the expected repair time before deciding. "It might come back any second" has
kept many outages going for an hour. Set a deadline — "if it is not accepting writes by
HH:MM, we fail over" — announce it, and stick to it.

**Automatic vs manual.** If you run Patroni, Orchestrator, MySQL Group Replication, or a
managed service with automatic failover, understand what it will do *before* you touch
anything. Manual intervention that races the automation is the most common way to create
split-brain. Either let the automation act, or disable it explicitly (`patronictl pause`,
Orchestrator's global recovery disable) before acting manually.

## 1. Pre-flight

### 1.1 Confirm the primary is really down

Verify from at least two independent vantage points (different AZ, different network
path) before concluding anything. A monitoring blind spot looks exactly like an outage.

```bash
# Reachability and port
nc -zv pg-primary.db.internal 5432
# Actual database liveness, not just TCP
pg_isready -h pg-primary.db.internal -p 5432 -t 5
psql -h pg-primary.db.internal -U monitor -d postgres -c "SELECT pg_is_in_recovery(), now();" \
  --set=ON_ERROR_STOP=1 -t

# MySQL
mysqladmin -h mysql-primary.db.internal -u monitor -p ping
mysql -h mysql-primary.db.internal -u monitor -p -e "SELECT @@read_only, @@super_read_only, NOW();"
```

Distinguish the failure mode, because it changes what you do next:

- **TCP refused / host unreachable**: process or host is down. Lowest risk.
- **TCP accepted, no response**: the database is alive but hung (lock storm, storage
  stall, exhausted connections). Higher split-brain risk — it can still write.
- **Reachable from some networks only**: a partition. **Highest** split-brain risk.
  Fencing is mandatory, not optional.

Record the timestamp of the last successful write you can observe. You will need it for
data-loss assessment.

### 1.2 Fence the old primary

**Fencing is the step that prevents split-brain, and it is the step people skip.** If the
old primary can accept a write after the new one is promoted, you have two divergent
histories and reconciling them is a manual, error-prone, sometimes-impossible job.

Fence at as many layers as you can, in this order of preference:

1. **Power / instance level** (STONITH): stop or terminate the instance via the cloud API,
   or power-fence via IPMI. Unambiguous and irreversible in the right way.
   ```bash
   aws ec2 stop-instances --instance-ids i-0abc123def456 --force
   gcloud compute instances stop pg-primary-1 --zone=europe-west1-b
   ```
2. **Storage level**: detach the volume, or revoke the storage-network path. Effective
   even if the host is unresponsive to the OS.
3. **Network level**: security group / firewall rule dropping client traffic to the
   database port. Fast and reversible; does not stop an in-flight transaction from
   committing locally.
4. **Database level** (only if the host still responds, and least reliable):
   ```sql
   -- MySQL
   SET GLOBAL super_read_only = ON;   -- implies read_only, blocks even SUPER users
   ```
   ```bash
   # PostgreSQL: stop it
   pg_ctl -D /var/lib/postgresql/16/main -m fast stop
   systemctl stop postgresql@16-main
   ```
   PostgreSQL has no `read_only` global equivalent; `ALTER SYSTEM SET
   default_transaction_read_only = on` does not stop explicit `BEGIN READ WRITE`.
   Stopping the process is the honest option.

If you cannot fence, say so out loud in the incident channel, and treat every subsequent
step as higher risk. In a network partition where the old primary is unreachable from
you *but reachable from application pods*, promoting without fencing is how you get two
primaries taking traffic.

Confirm fencing succeeded before promoting. "I issued the stop command" is not
confirmation; "the API reports state=stopped" or "the port no longer accepts connections
from any vantage point" is.

### 1.3 Pick the most advanced replica

The candidate with the most replicated data minimises data loss. Do not pick by name,
habit, or which one you have SSH access to.

**PostgreSQL** — compare LSNs. From the (still reachable) primary:

```sql
SELECT application_name, client_addr, state, sync_state,
       sent_lsn, write_lsn, flush_lsn, replay_lsn,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS replay_lag_bytes,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication
ORDER BY replay_lsn DESC;
```

If the primary is gone, query each replica directly and take the highest:

```sql
SELECT pg_last_wal_receive_lsn() AS received,
       pg_last_wal_replay_lsn()  AS replayed,
       pg_last_xact_replay_timestamp() AS last_txn_time,
       pg_is_in_recovery();
```

Prefer `pg_last_wal_receive_lsn()` for ranking — a replica may have received WAL it has
not yet replayed, and it will replay it during promotion.

With Patroni:

```bash
patronictl -c /etc/patroni/patroni.yml list app-cluster
```

The `Lag in MB` column and `TL` (timeline) tell you the same thing. Sync standbys
(`sync_state = 'sync'` / Patroni `Sync Standby`) are guaranteed to have every committed
transaction; prefer them unconditionally if present and healthy.

**MySQL** — compare GTID sets:

```sql
SHOW REPLICA STATUS\G
-- Key fields: Retrieved_Gtid_Set, Executed_Gtid_Set, Source_Log_File,
-- Read_Source_Log_Pos, Relay_Source_Log_File, Exec_Source_Log_Pos,
-- Seconds_Behind_Source, Replica_IO_Running, Replica_SQL_Running, Last_Error

SELECT @@GLOBAL.gtid_executed;
```

Compare candidates with `GTID_SUBSET` / `GTID_SUBTRACT`:

```sql
-- What does replica B have that replica A does not?
SELECT GTID_SUBTRACT('<B_gtid_executed>', '<A_gtid_executed>');
-- Empty result means A is at least as advanced as B.
```

Before promoting, let the chosen replica finish applying whatever it has already
received:

```sql
-- MySQL: stop fetching new events, drain the relay log
STOP REPLICA IO_THREAD;
SELECT MASTER_POS_WAIT('<Source_Log_File>', <Read_Source_Log_Pos>, 60);
-- or with GTIDs:
SELECT WAIT_FOR_EXECUTED_GTID_SET('<retrieved_gtid_set>', 60);
```

With Orchestrator, `orchestrator-client -c topology -i <cluster>` shows the tree and lag,
and Orchestrator will pick the best candidate itself during `graceful-master-takeover` or
recovery.

### 1.4 Final pre-flight checks

- [ ] Old primary fenced, and fencing **confirmed**.
- [ ] Candidate replica identified with recorded LSN/GTID position.
- [ ] Candidate's own health verified: disk space, memory, no replication errors, correct
      configuration for a primary (it will need different `max_connections`,
      `synchronous_standby_names`, backup credentials, `read_only=OFF`).
- [ ] Candidate hardware is adequate for the primary's workload. Replicas are sometimes
      provisioned smaller. Know this before, not after.
- [ ] Incident channel open, a scribe assigned, timeline being recorded.
- [ ] The most recent backup's location and age known (your fallback if promotion fails).
- [ ] Automatic failover tooling either enlisted or explicitly disabled.
- [ ] Someone owns the application side (connection draining, cache invalidation).

## 2. Promote

### PostgreSQL

Plain (no orchestrator):

```bash
# On the chosen replica
pg_ctl -D /var/lib/postgresql/16/main promote
# or
sudo -u postgres pg_ctlcluster 16 main promote
# or (PG 12+), from SQL:
psql -c "SELECT pg_promote(wait => true, wait_seconds => 60);"
```

Confirm:

```sql
SELECT pg_is_in_recovery();          -- must be false
SELECT pg_current_wal_lsn();         -- must be advancing
SHOW transaction_read_only;          -- must be off
```

Promotion increments the **timeline** (e.g. 3 -> 4). Every other replica must be told
about the new timeline; a replica on the old timeline cannot follow the new primary
without `pg_rewind` or a rebuild.

With Patroni:

```bash
# Controlled switchover (primary still healthy) - zero data loss
patronictl -c /etc/patroni/patroni.yml switchover app-cluster \
  --master pg-1 --candidate pg-2 --force

# Failover (primary gone)
patronictl -c /etc/patroni/patroni.yml failover app-cluster --candidate pg-2 --force

patronictl -c /etc/patroni/patroni.yml list app-cluster
```

Patroni handles fencing (via the DCS leader lock and its own demote logic), promotion, and
re-pointing the other members. Do not run `pg_ctl promote` by hand on a Patroni-managed
cluster — it will fight you and can produce a split brain.

### MySQL

Plain, GTID-based:

```sql
-- On the chosen replica:
STOP REPLICA;
RESET REPLICA ALL;             -- clears the replication source configuration
SET GLOBAL super_read_only = OFF;
SET GLOBAL read_only = OFF;
SELECT @@read_only, @@super_read_only, @@server_id, @@GLOBAL.gtid_executed;
```

Then re-point the remaining replicas at the new primary:

```sql
-- On each other replica:
STOP REPLICA;
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST = 'mysql-2.db.internal',
  SOURCE_PORT = 3306,
  SOURCE_USER = 'repl',
  SOURCE_PASSWORD = '<from secret store>',
  SOURCE_AUTO_POSITION = 1,
  SOURCE_SSL = 1;
START REPLICA;
SHOW REPLICA STATUS\G
```

`SOURCE_AUTO_POSITION = 1` requires GTIDs and is what makes this reliable — without
GTIDs you must compute binlog file/position offsets manually, which is error-prone
enough that it is worth enabling GTIDs before you ever need this.

With Orchestrator:

```bash
# Planned switchover
orchestrator-client -c graceful-master-takeover \
  -i mysql-1.db.internal:3306 -d mysql-2.db.internal:3306

# Emergency
orchestrator-client -c force-master-failover -i mysql-1.db.internal:3306

orchestrator-client -c topology -i app-cluster
```

With MySQL InnoDB Cluster / Group Replication, use MySQL Shell:

```javascript
var c = dba.getCluster();
c.status();
c.setPrimaryInstance('mysql-2.db.internal:3306');   // planned
c.forceQuorumUsingPartitionOf('mysql-2.db.internal:3306');  // quorum loss, last resort
```

`forceQuorumUsingPartitionOf` is dangerous — it declares one partition authoritative and
discards the other. Only after confirming the other partition is dead.

## 3. Verify

Do not announce success until all of these pass.

**3.1 Writes actually succeed.** Not `SELECT 1` — a real write through the real path.

```sql
CREATE TABLE IF NOT EXISTS failover_probe (
  id bigserial PRIMARY KEY, note text, ts timestamptz DEFAULT now()
);
INSERT INTO failover_probe (note) VALUES ('post-failover verification');
SELECT * FROM failover_probe ORDER BY id DESC LIMIT 1;
```

Then verify through the application's own path, not just a direct psql session — the
application may still be pointed at the old endpoint (see step 4).

**3.2 Data-loss assessment.** Compare the last LSN/GTID on the old primary (if it is
recoverable) against what the new primary has.

PostgreSQL: bring the old primary up *in isolation* (no network path to clients, no
replication) and read its final LSN, or read `pg_controldata`:

```bash
pg_controldata /var/lib/postgresql/16/main | grep -E "Latest checkpoint location|REDO location|Time of latest checkpoint"
```

Compare with the new primary's LSN at promotion time. `pg_waldump` on the delta shows you
exactly which transactions were lost. With synchronous replication configured and a sync
standby promoted, the answer should be zero.

MySQL:

```sql
-- On old primary (isolated):
SELECT @@GLOBAL.gtid_executed;
-- On new primary:
SELECT @@GLOBAL.gtid_executed;
-- Lost transactions:
SELECT GTID_SUBTRACT('<old_primary_gtid>', '<new_primary_gtid>');
```

A non-empty result is your data loss, expressed exactly. `mysqlbinlog` on the old
primary's last binlog file, filtered to those GTIDs, tells you what the transactions
were. Record the number in the incident timeline even if it is zero — especially if it is
zero, because that is the evidence your RPO commitment is real.

**3.3 Replica topology re-pointed.** Every surviving replica must be following the new
primary and actually applying.

```sql
-- On the new PostgreSQL primary:
SELECT application_name, client_addr, state, sync_state, replay_lsn,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;
```

Every expected replica must appear. A missing one is on the old timeline and needs
`pg_rewind` or a rebuild:

```bash
pg_rewind --target-pgdata=/var/lib/postgresql/16/main \
  --source-server="host=pg-2.db.internal user=postgres dbname=postgres" \
  --progress
```

`pg_rewind` requires `wal_log_hints = on` or data checksums on the target, and the target
must be cleanly shut down first. If those conditions were not met before the incident,
your only option is a full rebuild from a base backup — which is a good reason to check
`wal_log_hints` today rather than during an incident.

MySQL: confirm `Replica_IO_Running: Yes`, `Replica_SQL_Running: Yes`, `Last_Error` empty,
and that `Executed_Gtid_Set` is advancing on each replica.

**3.4 Sequences and auto-increment sanity.**

PostgreSQL sequences are WAL-logged but with a 32-value cache-ahead
(`SEQ_LOG_VALS`), so after promotion a sequence can be *ahead* of where it was — which is
harmless — but if the replica was behind, it can also be *behind* `max(id)`, which causes
duplicate-key errors on the first insert. Check the hot tables:

```sql
SELECT s.schemaname, s.sequencename, s.last_value
FROM pg_sequences s
WHERE s.schemaname = 'public'
ORDER BY s.sequencename;

-- For a specific table, confirm the sequence is ahead:
SELECT max(id) AS max_id, (SELECT last_value FROM orders_id_seq) AS seq_value FROM orders;

-- Fix if needed:
SELECT setval('orders_id_seq', (SELECT COALESCE(max(id), 1) FROM orders), true);
```

MySQL: InnoDB persists the auto-increment counter to the redo log since 8.0, so it
survives restart correctly; on 5.7 it was recomputed as `max(id)+1` at startup, which
combined with deletions could reuse values. Verify:

```sql
SELECT AUTO_INCREMENT FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'app' AND TABLE_NAME = 'orders';
SELECT MAX(id) FROM app.orders;
```

Also check: UUID/ULID generators that depend on `server_id` or node identity, any table
with an application-managed counter, and materialized views that need refreshing.

**3.5 Configuration correctness for a primary.** The promoted node was configured as a
replica. Verify the settings that differ: `synchronous_standby_names` (empty on a
replica), `archive_mode`/`archive_command` (WAL archiving must resume — check
`pg_stat_archiver`), `max_connections`, `hot_standby_feedback`, backup agent
configuration, and monitoring targets.

**A promoted primary with no WAL archiving is a primary with no PITR.** This is one of
the most common post-failover gaps. Check it explicitly:

```sql
SELECT archived_count, last_archived_wal, last_archived_time,
       failed_count, last_failed_wal, last_failed_time
FROM pg_stat_archiver;
```

## 4. Repoint

The database is healthy. The applications are still talking to a dead address. This step
is where most of the user-visible outage duration actually accumulates.

**4.1 The mechanism, in order of preference:**

- **Virtual IP / floating IP**: fastest (seconds), no DNS involved, but requires L2
  adjacency or cloud API support and its own fencing story.
- **Service discovery** (Consul, etcd, Kubernetes Service/Endpoints): a Kubernetes
  `Service` whose selector follows a Patroni-managed `role=master` label repoints as soon
  as the label moves. Patroni and Stolon do this natively. Propagation is typically
  1-5 seconds.
- **Connection pooler reconfiguration**: PgBouncer/ProxySQL point at the new backend and
  every client follows without an application change. Fast, single point of control.
- **DNS CNAME**: works everywhere, and is the slowest and trickiest. See below.

**4.2 Why TTL is the sneaky part.**

A CNAME with a 300-second TTL does not mean 300 seconds of staleness. It means *at least*
that, because:

- **Every resolver in the chain caches.** Your application's DNS TTL, the pod's
  `nodelocaldns` / `dnsmasq`, CoreDNS's own cache (default 30 s and it caps at the
  record's TTL), the recursive resolver, and the cloud metadata resolver each hold a copy.
- **JVM caching is the classic trap.** `networkaddress.cache.ttl` defaults to `-1` (cache
  forever) when a security manager is installed, and `30` seconds otherwise. Many
  long-running Java services resolve the database hostname once at startup and never
  again. Set `-Dnetworkaddress.cache.ttl=5` and `-Dnetworkaddress.cache.negative.ttl=1`.
- **Connection pools do not re-resolve.** A pool holding 20 established TCP connections to
  the old IP will keep using them until they error. A pool that only creates connections
  on demand may hold a stale resolution for hours. `server_lifetime` in PgBouncer and
  `maxLifetime` in HikariCP bound this — this is one of their underrated purposes.
- **Some clients resolve once and keep the IP for the process lifetime**, ignoring TTL
  entirely (older `libpq` usage patterns, some Go code that resolves manually, anything
  that stores an IP in configuration).

Practical handling:

- Pre-lower the TTL to 30-60 s **as standing configuration**, not as an incident step.
  Lowering it during an incident does nothing — the old high TTL is already cached.
- Do not rely on DNS as the only mechanism for tier-0. Combine it with pooler
  reconfiguration, which takes effect immediately for every client behind the pooler.
- After changing DNS, verify from several places and bypass caches:
  ```bash
  dig +short db-primary.app.internal @10.0.0.2       # cluster resolver
  dig +short db-primary.app.internal @1.1.1.1        # external recursive
  kubectl exec -n app deploy/api -- getent hosts db-primary.app.internal
  ```
- Expect to restart or roll application pods anyway. Plan for it; do not treat it as a
  failure of the DNS approach.

**4.3 Connection draining.** Existing connections to the old primary are dead but the
client may not know for minutes (TCP retransmission with default settings can take
~15 minutes before the socket errors). Force the issue:

- PostgreSQL clients: set `tcp_user_timeout` (libpq `tcp_user_timeout=10000`) and
  `keepalives_idle=30 keepalives_interval=5 keepalives_count=3` in the connection string.
  Without these, a hung primary produces application threads blocked for a quarter of an
  hour.
- MySQL clients: `net_read_timeout`, `net_write_timeout`, and driver-level socket
  timeouts.
- PgBouncer: `RECONNECT;` via the admin console, or `PAUSE; RESUME;` after editing
  `[databases]` and `RELOAD;`:
  ```
  psql -p 6432 -U pgbouncer_admin pgbouncer -c "RELOAD;"
  psql -p 6432 -U pgbouncer_admin pgbouncer -c "RECONNECT;"
  psql -p 6432 -U pgbouncer_admin pgbouncer -c "SHOW SERVERS;"
  ```
- ProxySQL: update `mysql_servers`, then `LOAD MYSQL SERVERS TO RUNTIME;`. In-flight
  connections to the removed backend are closed once drained.
- Rolling-restart application pods if connections do not recycle. Use a rolling restart,
  not a delete-all, so you do not cold-start the entire fleet at once against a
  cold-cache database.

**4.4 Verify the repoint from the application side.** Check application error rates,
confirm write success on a real endpoint, and confirm that connection counts on the new
primary match expectations (if they are far below, some clients are still pointing
elsewhere — possibly at the old primary, which is why fencing matters).

## 5. Post-failover

**5.1 Do not resurrect the old primary as a primary.** Ever, without a deliberate,
verified rebuild. Reasons: it may hold transactions the new primary does not; it may still
be configured to accept writes on boot; its data directory has diverged. Bringing it back
with its old identity and configuration is the classic split-brain incident, and it
usually happens because someone's automation restarts the service on boot.

Concrete precautions:

- Disable the service before restarting the host:
  `systemctl disable postgresql@16-main` / `systemctl disable mysql`.
- MySQL: set `read_only=ON` and `super_read_only=ON` in `my.cnf` and
  `skip_replica_start=ON` before it starts.
- Bring it up with no network path to application clients.
- Preserve its data directory or a snapshot of it before doing anything, so lost
  transactions can be extracted later. This is the only copy of that data.

**5.2 Rebuild it as a replica.**

PostgreSQL, if `wal_log_hints` or data checksums are enabled and it shut down cleanly:

```bash
systemctl stop postgresql@16-main
pg_rewind --target-pgdata=/var/lib/postgresql/16/main \
  --source-server="host=pg-2.db.internal user=postgres dbname=postgres" --progress
# then write standby.signal and primary_conninfo, and start
touch /var/lib/postgresql/16/main/standby.signal
systemctl start postgresql@16-main
```

Otherwise a full rebuild:

```bash
rm -rf /var/lib/postgresql/16/main/*
pg_basebackup -h pg-2.db.internal -U replicator -D /var/lib/postgresql/16/main \
  -Fp -Xs -P -R -c fast
# or from the backup repository, which does not load the new primary:
pgbackrest --stanza=main --delta --type=standby restore
```

Restoring from the backup repository instead of `pg_basebackup` is usually the better
choice: it does not add read load to a primary that is already carrying the whole
workload alone.

MySQL: rebuild from a backup plus GTID position, or use clone:

```sql
-- On the rebuilt node (MySQL 8.0 clone plugin):
CLONE INSTANCE FROM 'clone_user'@'mysql-2.db.internal':3306
  IDENTIFIED BY '<password>';
-- After clone completes and the instance restarts:
CHANGE REPLICATION SOURCE TO SOURCE_HOST='mysql-2.db.internal',
  SOURCE_USER='repl', SOURCE_PASSWORD='<secret>', SOURCE_AUTO_POSITION=1;
START REPLICA;
```

**5.3 Re-establish backups, monitoring, and guarantees.** The new primary must have, and
you must verify:

- WAL/binlog archiving running and succeeding (`pg_stat_archiver`, archive destination
  receiving files).
- The scheduled backup job pointing at the correct host, and a **successful full backup
  taken as soon as practical** — your PITR baseline changed with the timeline.
- Synchronous replication reconfigured: `synchronous_standby_names` on PostgreSQL,
  semi-sync plugin status on MySQL. Until this is done, your RPO commitment is not being
  met even though everything looks green.
- Monitoring targets, dashboards, and alert routing updated. Alerts scoped to the old
  primary's hostname will be silent about the new one.
- Backup verification pipeline re-pointed and its next run confirmed successful.
- Connection limits and pooler pool sizes appropriate for the new node's hardware.

**5.4 Follow-up.** Record in the incident review: detection time, decision time,
promotion time, repoint time, full recovery time, measured data loss (in transactions, not
adjectives), and which steps took longer than expected. Compare the measured RPO against
the committed RPO. Compare total time against the committed RTO. Feed both back into the
SLO document.

## 6. Communication and timeline expectations

Rough expectations for a well-drilled team, so you can tell whether you are on track:

| Phase | Typical duration |
|---|---|
| Detection to human acknowledged | 1-3 min (automated alert) |
| Confirm primary down, decide to fail over | 2-5 min |
| Fence | 1-3 min |
| Select candidate, verify position | 1-3 min |
| Promote | 10-60 s (automated: 5-30 s) |
| Verify writes | 1-2 min |
| Repoint (pooler / service discovery) | 10-60 s |
| Repoint (DNS-dependent clients) | 1-15 min, TTL-dominated |
| Application error rate back to baseline | 5-20 min from start |
| Topology rebuilt, backups re-established | 1-6 h |

With Patroni or Orchestrator handling detection, fencing, promotion, and endpoint updates,
the user-visible window is typically 20-60 seconds. Manual failover is realistically
10-30 minutes to full recovery. That gap is the entire argument for automation — and the
entire argument for testing the automation, since untested automation fails in more
creative ways than a human does.

**Communication cadence:**

- **T+0**: open the incident channel, state the symptom and current impact. Assign an
  incident lead and a scribe.
- **T+5**: state the decision (failing over / waiting, with a deadline) and the expected
  impact. This is the message stakeholders actually need.
- **Every 15 minutes** thereafter, even if the update is "no change, still working on
  X". Silence is interpreted as "worse than it is".
- **At recovery**: state that writes are restored, what the measured data loss was, and
  what remains degraded (replicas rebuilding, no backup yet, reduced redundancy).
- **Explicitly declare reduced redundancy.** After failover you usually have one fewer
  replica and possibly no synchronous standby. Another failure now is unsurvivable. Say
  this clearly, and treat the rebuild as urgent rather than as cleanup.
- Announce the end of the incident separately from the end of the recovery work. They are
  different, and conflating them is how the rebuild gets deprioritised.

## 7. Copy-paste checklist

```
DATABASE FAILOVER CHECKLIST                          incident: ______  lead: ______

DECIDE
[ ] Symptom identified: ______________________________________
[ ] Failover is the right action (not: workload issue, disk full, lag, crash recovery)
[ ] Automatic failover tooling status: [ ] will act  [ ] paused  [ ] n/a
[ ] Decision timestamp: ______   Deadline if waiting: ______

PRE-FLIGHT
[ ] Primary confirmed down from >= 2 vantage points        time: ______
[ ] Failure mode: [ ] refused  [ ] hung  [ ] partition (partition => fencing critical)
[ ] OLD PRIMARY FENCED and fencing CONFIRMED               time: ______
    method: [ ] instance stop  [ ] volume detach  [ ] network  [ ] db-level
[ ] Candidate replica chosen: ____________
[ ] Candidate position recorded: LSN/GTID ____________________
[ ] Candidate health OK: disk, memory, no repl errors, adequate hardware
[ ] Latest backup location + age known: ______________________

PROMOTE
[ ] Promotion executed                                     time: ______
[ ] pg_is_in_recovery() = false  /  read_only = OFF
[ ] New timeline / GTID recorded: ____________

VERIFY
[ ] Test write succeeded on the new primary
[ ] Data loss assessed:  ______ transactions   (GTID_SUBTRACT / LSN delta)
[ ] All surviving replicas following the new primary and applying
[ ] Replicas needing rewind/rebuild: ____________
[ ] Sequences / AUTO_INCREMENT ahead of max(id) on hot tables
[ ] WAL/binlog archiving confirmed running on the new primary

REPOINT
[ ] Pooler reconfigured and reloaded (PgBouncer RELOAD/RECONNECT, ProxySQL LOAD)
[ ] Service discovery / VIP / DNS updated                  time: ______
[ ] DNS verified from >= 2 resolvers
[ ] Stale connections drained; application pods rolled if needed
[ ] Application error rate back to baseline                time: ______

POST
[ ] Old primary service DISABLED on boot; data directory preserved
[ ] Old primary rebuilt as a REPLICA (never restarted as primary)
[ ] Fresh full backup taken on the new primary
[ ] Synchronous replication / semi-sync reconfigured
[ ] Monitoring, alerting, dashboards, backup verification re-pointed
[ ] Reduced redundancy announced; rebuild tracked as urgent
[ ] Timeline recorded; measured RPO/RTO compared against committed values
```

## 8. Common mistakes

1. **Promoting without fencing.** The single most expensive mistake. Two primaries taking
   writes produces divergent histories that may be impossible to reconcile. Cost: hours to
   days of manual data reconciliation, or accepted data loss.
2. **Picking the wrong replica.** Promoting a lagging replica when a caught-up one exists
   throws away data for no reason. Always compare LSNs/GTIDs; never pick by habit.
3. **Forgetting the other replicas.** Promotion moves the primary; it does not
   automatically move the followers. Replicas left pointing at a dead primary silently
   stop replicating, and you discover it during the *next* incident when there is nothing
   to fail over to.
4. **Assuming DNS propagated.** Verify from multiple resolvers and from inside an actual
   application pod. JVM `networkaddress.cache.ttl=-1` and long-lived pool connections mean
   "the record changed" and "clients are using it" are unrelated facts.
5. **Not checking sequences.** A sequence behind `max(id)` produces duplicate-key errors
   on the first writes after cutover — a confusing failure that looks like the failover
   went wrong.
6. **Restarting the old primary with its old configuration.** Automation, `systemd`
   enablement, or a well-meaning colleague reboots the host; it comes up writable and
   possibly still advertised somewhere. Disable the service before touching the host.
7. **Forgetting WAL/binlog archiving on the new primary.** The cluster looks healthy and
   has no PITR capability. Discovered weeks later during a restore attempt.
8. **Not taking a fresh backup after failover.** The timeline changed; old WAL may not
   apply cleanly to the new lineage. Take a full backup as soon as the system is stable.
9. **Declaring the incident over when writes resume.** Redundancy is still reduced, there
   may be no synchronous standby, and there may be no valid recent backup. Another failure
   at this moment is unsurvivable. Keep the incident open until the topology is rebuilt.
10. **Failing over to fix a workload problem.** A runaway query, a lock storm, or
    connection exhaustion all follow you to the new primary — which additionally has a
    cold cache and will perform *worse*. Diagnose before promoting.
11. **Racing the automation.** Manual `pg_ctl promote` on a Patroni cluster, or manual
    `CHANGE REPLICATION SOURCE` while Orchestrator is recovering, creates exactly the
    state both tools are designed to prevent. Pause the automation explicitly or let it
    finish.
12. **Never having practised.** The first failover should not be the real one. Run
    switchover drills quarterly in production during a low-traffic window — a planned
    switchover is safe, exercises the same path, and finds the stale runbook steps, the
    missing credential, and the hardcoded IP before they cost you.
