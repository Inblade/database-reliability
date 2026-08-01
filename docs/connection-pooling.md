# Connection Pooling

Connection pooling is the single most common place where an application team and a
database team disagree about arithmetic. The application team sizes a pool per process;
the database team sizes memory per connection. Nobody multiplies.

## 1. Why application-side pools overwhelm databases

An application-side pool (HikariCP, `pgx`, SQLAlchemy, `database/sql`, Sequelize) is
configured per *process*. In Kubernetes the process count is elastic and usually invisible
to whoever set the pool size.

```
total_db_connections = replicas x containers_per_pod x pool_max_size
                       + workers x pool_max_size
                       + cron/batch jobs
                       + migration jobs, admin sessions, monitoring exporters
```

A concrete, boring failure: a service with `maxPoolSize: 20`, an HPA with
`minReplicas: 6 / maxReplicas: 40`, plus 8 async worker pods with the same pool config.
Steady state is 6 x 20 + 8 x 20 = 280 connections. Under a traffic spike the HPA scales
to 40 and the number becomes 40 x 20 + 8 x 20 = 960. PostgreSQL's `max_connections` is
200. The database starts rejecting with `FATAL: sorry, too many clients already`, the
application retries, health checks fail because they also need a connection, the HPA sees
elevated latency and scales *up* further. That feedback loop is the actual outage.

Two properties make this worse than it looks:

- The database never agreed to those connections. `max_connections` is a promise the DBA
  made about memory; the application changed the input without changing the promise.
- Connections are held during application-side work too — a pool connection checked out
  across an HTTP call to a third party is an idle-in-transaction connection on the server.

### PostgreSQL: process per connection

Each PostgreSQL backend is a separate OS process (`postgres: user db host(port)`). Cost
per connection:

- ~5-10 MB RSS for a backend at rest, mostly shared-page mappings, but private memory
  grows with `work_mem` allocations, catalog cache, and plan cache. Long-lived
  connections that touch many relations accumulate `CacheMemoryContext` — 50-100 MB per
  backend after weeks of uptime is normal for a wide schema.
- `work_mem` is *per sort/hash node per query*, not per connection. 500 connections x a
  query with 3 hash joins x `work_mem = 64MB` is a theoretical 96 GB. It rarely happens
  all at once, which is exactly why it is a latent OOM.
- Every snapshot acquisition and every `ProcArray` scan is O(connections). At high
  connection counts with high transaction rates, `ProcArrayLock` and
  `LWLock:LockManager` contention appear in `pg_stat_activity.wait_event`. PostgreSQL 14+
  improved snapshot scalability substantially, but the shape of the curve is unchanged:
  throughput rises with concurrency to a peak, then declines.
- Context switching: 900 runnable backends on 16 cores means the scheduler thrashes.
  `vmstat 1` showing `cs` in the hundreds of thousands with `r` far above core count is
  the signature.

PostgreSQL has no built-in connection pooler. This is not an oversight you can configure
around; you need PgBouncer, pgcat, Odyssey, or a cloud-managed equivalent (RDS Proxy,
Cloud SQL's built-in PgBouncer, Aurora's proxy).

### MySQL: thread per connection

MySQL's default `thread_handling = one-thread-per-connection` allocates a thread per
connection rather than a process, so the per-connection cost is lower — but not zero:

- Per-thread buffers are allocated on demand: `sort_buffer_size`, `join_buffer_size`,
  `read_buffer_size`, `read_rnd_buffer_size`, `net_buffer_length`, plus `tmp_table_size`
  for in-memory temp tables. A generous `sort_buffer_size = 32M` across 1000 connections
  is a 32 GB ceiling.
- `thread_cache_size` recycles threads instead of creating them per connection. Watch
  `Threads_created` vs `Connections`: if `Threads_created` grows steadily, the cache is
  too small and you are paying thread creation on every connect. Target
  `Threads_created / Connections < 1%`.
- `Threads_running` is the number that matters, not `Threads_connected`. InnoDB
  throughput peaks somewhere near 2-4x core count of *running* threads and degrades past
  it because of mutex and latch contention. `Threads_connected` of 2000 with
  `Threads_running` of 12 is fine; `Threads_running` of 400 is a stall.
- Percona Server and MySQL Enterprise offer a thread pool plugin
  (`thread_handling = pool-of-threads`) which bounds concurrent execution. Community
  MySQL does not; use ProxySQL instead.

## 2. Sizing math

### The classic starting formula

```
connections = (core_count x 2) + effective_spindles
```

This comes from the PostgreSQL wiki and it is a *starting point*, not a law. On a 16-core
machine with NVMe storage (treat `effective_spindles` as small — 1 to 4 for a single
SSD/NVMe volume, since it models how many concurrent I/Os the storage can usefully
service), you get 33-36. Most teams' reaction is "that cannot possibly be right, we have
2000 clients." Both statements are true: 2000 *clients*, ~35 *server connections*. That
gap is exactly what a pooler exists to absorb.

The `x 2` accounts for connections blocked on I/O while others use CPU. On cloud block
storage with high queue depth you can go higher; the honest method is to measure.

### Little's Law framing

Little's Law: `L = λ x W`, where `L` is the number of in-flight requests, `λ` is arrival
rate, and `W` is time in system. For a database pool:

```
required_concurrency = throughput (queries/sec) x mean_service_time (sec)
```

If you serve 3000 queries/sec with a mean service time of 4 ms:

```
3000 x 0.004 = 12 concurrent server connections
```

Twelve. Not 300. The pool needs headroom for variance (service times are not uniform;
a p99 of 80 ms drags the tail), so size to roughly 2-3x the Little's Law number and cap
it at what the hardware formula allows. Somewhere around 24-36 for this workload.

### Why a smaller pool is often faster

A database has a fixed amount of parallel work capacity. Beyond that point, adding
concurrency does not add throughput — it adds queueing *inside* the database, where the
queue is invisible, unbounded, and unfair. Symptoms:

- Every query gets slower simultaneously, including trivial ones.
- Lock waits increase superlinearly because each transaction is held open longer.
- CPU is high but useful work per CPU-second drops (more time in scheduler, spinlocks,
  latch contention).

A bounded pool moves the queue to the client, where it is visible (`pool wait time`
metric), bounded (`connectionTimeout`), and fair (FIFO). Queue in the pool, not in the
database. The counterintuitive result — reducing `maxPoolSize` from 100 to 20 and
watching p99 drop by half — is common enough that it should be the first thing you try
when a database is saturated.

Corollary: the pool's *wait time* is a first-class SLI. If `pool_wait_p99` is near zero,
the pool is oversized or the database is underloaded. If it is growing, either the
database got slower or the pool is genuinely too small. The two look identical in
application latency and completely different in database metrics.

## 3. PgBouncer

### Pooling modes

| Mode | Server connection is released | Typical use |
|---|---|---|
| `session` | when the client disconnects | drop-in compatibility, long-lived admin sessions |
| `transaction` | at `COMMIT` / `ROLLBACK` | the useful one — web/API workloads |
| `statement` | after each statement | only where autocommit is guaranteed; multi-statement transactions are rejected |

Session mode gives you almost no multiplexing benefit if clients hold connections (which
pooled application clients do by definition). Transaction mode is where the 20:1 or 100:1
ratios come from.

### What breaks in transaction mode

Because a client can land on a different server connection for each transaction, anything
holding state outside a transaction breaks:

- **Prepared statements.** Server-side named prepared statements live on the server
  connection. PgBouncer 1.21+ can track and re-prepare them
  (`max_prepared_statements > 0`), which handles the common case, but you still want the
  driver in a compatible mode. Historically: JDBC `prepareThreshold=0`,
  Npgsql `Max Auto Prepare=0`, `pgx` with `QueryExecModeSimpleProtocol` or
  `default_query_exec_mode=exec`, asyncpg with `statement_cache_size=0`.
- **Advisory locks.** `pg_advisory_lock()` (session-scoped) is held on a server
  connection you will not get back. Use `pg_advisory_xact_lock()`, which releases at
  commit, or move locking out of the database.
- **`SET` / `SET SESSION`.** `SET search_path`, `SET TIME ZONE`, `SET statement_timeout`
  leak into another tenant's transaction or vanish. Use `SET LOCAL` inside a transaction,
  or set them per-role with `ALTER ROLE ... SET`, or in the PgBouncer
  `connect_query` / pool-level `server_reset_query`.
- **`LISTEN` / `NOTIFY`.** Fundamentally session-scoped. Route notification listeners
  through a separate PgBouncer database entry in session mode, or bypass the pooler.
- **Temp tables.** `CREATE TEMP TABLE` outside a transaction is invisible on the next
  transaction's connection. `ON COMMIT DROP` temp tables inside one transaction are fine.
- **Cursors** declared `WITHOUT HOLD` across transactions, and unnamed portals spanning
  transactions.
- **`SERIALIZABLE` with retries** still works, but session-level `SET TRANSACTION
  ISOLATION LEVEL` does not; use `BEGIN ISOLATION LEVEL SERIALIZABLE`.

A useful policy: two PgBouncer databases pointing at the same backend — `app` in
transaction mode for the hot path, `app_session` in session mode for migrations, admin
tooling, and listeners. The application only ever uses `app`.

### Settings that matter

- `max_client_conn` — how many clients PgBouncer will accept. Set generously
  (5000-10000); each idle client costs ~2 KB in PgBouncer, not a backend on the database.
  This is the number that stops `too many clients` from ever reaching PostgreSQL.
- `default_pool_size` — server connections per (user, database) pair. This is the real
  cap on database concurrency. Derive it from the sizing math above, then divide by the
  number of PgBouncer instances if you run several.
- `min_pool_size` — keeps warm connections so a traffic spike does not pay TCP + TLS +
  auth + backend fork latency. Useful when connection setup is expensive (TLS to a
  managed database can be 20-40 ms).
- `reserve_pool_size` / `reserve_pool_timeout` — an emergency overflow of N extra server
  connections, released to clients that have waited longer than `reserve_pool_timeout`
  seconds. Prevents a single slow query class from starving everything else. Keep it
  small (10-20% of `default_pool_size`).
- `server_lifetime` — recycle a server connection after N seconds regardless of health.
  Bounds PostgreSQL backend memory growth and makes rolling failovers converge. 1800-3600
  is typical.
- `server_idle_timeout` — close idle server connections; lets the pool shrink off-peak.
- `query_wait_timeout` — how long a client may wait for a server connection before
  PgBouncer errors it out. **Do not disable this.** Without it, a database stall turns
  into an unbounded queue and the application's own timeouts stop meaning anything.
  Set it below the application's request timeout (e.g. app timeout 30 s ->
  `query_wait_timeout = 15`).
- `server_reset_query` — `DISCARD ALL` in session mode. In transaction mode set it to
  empty (or rely on `server_reset_query_always = 0`) since PostgreSQL already resets at
  commit; running `DISCARD ALL` per transaction is wasted round-trips.
- `max_db_connections` / `max_user_connections` — a hard ceiling across all pools, useful
  as a guard rail when many services share one database cluster.

### Worked example

Workload and hardware:

- PostgreSQL primary: 16 vCPU, 64 GB RAM, NVMe (`effective_spindles` treated as 4).
- 40 application pods at peak, plus 8 worker pods, plus batch jobs.
- Measured: 3200 queries/sec, mean service time 4.1 ms, p99 55 ms.

Sizing:

```
hardware ceiling        = 16 x 2 + 4                 = 36
Little's Law            = 3200 x 0.0041              = 13.1 concurrent
target with headroom    = 13.1 x 2.5                 = 33
PgBouncer instances     = 3 (one per AZ)
default_pool_size each  = 33 / 3                     = 11  -> round to 12
reserve_pool_size each  = 12 x 0.2                   = 2   -> use 3
total server conns      = 3 x (12 + 3)               = 45
plus replication, monitoring, admin, migrations      = ~15
max_connections on the server                        = 60 -> set 100 for slack
```

Client side: `maxPoolSize` per pod drops from 20 to 5, because the pod is now talking to
PgBouncer, not PostgreSQL. 48 pods x 5 = 240 client connections against
`max_client_conn = 5000`, multiplexed onto 45 backends. Ratio ~5:1 at the client layer,
and the database never sees more than 45 no matter what the HPA does.

`pgbouncer.ini`:

```ini
[databases]
app         = host=pg-primary.db.svc.cluster.local port=5432 dbname=app pool_mode=transaction
app_session = host=pg-primary.db.svc.cluster.local port=5432 dbname=app pool_mode=session pool_size=4
app_ro      = host=pg-replica.db.svc.cluster.local port=5432 dbname=app pool_mode=transaction pool_size=16

[pgbouncer]
listen_addr = 0.0.0.0
listen_port = 6432
auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt
auth_query = SELECT usename, passwd FROM pgbouncer.user_lookup($1)

pool_mode = transaction
max_client_conn = 5000
default_pool_size = 12
min_pool_size = 4
reserve_pool_size = 3
reserve_pool_timeout = 3
max_db_connections = 40

server_lifetime = 1800
server_idle_timeout = 300
server_connect_timeout = 5
server_login_retry = 2
query_wait_timeout = 15
client_idle_timeout = 0
idle_transaction_timeout = 30

max_prepared_statements = 200
server_reset_query = DISCARD ALL
server_reset_query_always = 0
application_name_add_host = 1

ignore_startup_parameters = extra_float_digits,options

admin_users = pgbouncer_admin
stats_users = pgbouncer_stats

log_connections = 0
log_disconnections = 0
logfile = /dev/stdout
pidfile = /tmp/pgbouncer.pid
```

Note `idle_transaction_timeout = 30`: in transaction mode an application that opens a
transaction and then makes a slow external call pins a server connection. This kills it.
Pair it with PostgreSQL's own `idle_in_transaction_session_timeout`.

## 4. ProxySQL (MySQL)

ProxySQL is a different animal: it is a full L7 proxy with query routing, not just a
connection multiplexer.

Equivalents and additions:

- `mysql-max_connections` — frontend connections ProxySQL accepts (analogous to
  `max_client_conn`).
- **Hostgroups** — backends are grouped (e.g. hostgroup 10 = writer, 20 = readers) in
  `mysql_servers`. `max_connections` is set *per backend server row*, which is the real
  equivalent of `default_pool_size`.
- **Query rules** (`mysql_query_rules`) — regex or digest-based routing that sends
  `SELECT` to the reader hostgroup, `SELECT ... FOR UPDATE` and DML to the writer, and
  can rewrite, mirror, cache (`cache_ttl`), or throttle specific query digests.
  `mysql_query_rules` is also the emergency brake: you can block a runaway query digest
  at the proxy in seconds without an application deploy.
- **Multiplexing** — ProxySQL's transaction-mode analogue: a frontend connection is
  detached from a backend connection between statements. It is on by default
  (`mysql-multiplexing=true`).

What disables multiplexing (ProxySQL falls back to pinning the backend connection):

- An open transaction (`autocommit=0` or an explicit `BEGIN`) until commit/rollback.
- User variables (`SET @x = ...`) — controlled by
  `mysql-enable_client_deprecate_eof` / detected via query analysis; ProxySQL pins on
  seeing `@` variables unless `mysql-query_digests` says otherwise.
- `SET` statements ProxySQL does not know how to track (unknown session variables). It
  tracks a known set (`sql_mode`, `time_zone`, `character_set_*`, `autocommit`,
  `transaction_isolation`) and pins on anything else.
- `LOCK TABLES`, `GET_LOCK()`, temporary tables, prepared statements in some
  configurations, and `LAST_INSERT_ID()` usage patterns.

Practical consequence: an ORM that issues `SET SESSION ...` on connect, or code that
relies on `@@identity` semantics across statements, silently destroys your multiplexing
ratio. Check `stats_mysql_connection_pool` — if `ConnUsed` tracks frontend connections
1:1, multiplexing is not happening.

Minimal routing config:

```sql
INSERT INTO mysql_servers (hostgroup_id, hostname, port, max_connections, weight)
VALUES (10, 'mysql-primary.db.svc.cluster.local', 3306, 60, 1000),
       (20, 'mysql-replica-a.db.svc.cluster.local', 3306, 80, 1000),
       (20, 'mysql-replica-b.db.svc.cluster.local', 3306, 80, 1000);

INSERT INTO mysql_query_rules (rule_id, active, match_digest, destination_hostgroup, apply)
VALUES (100, 1, '^SELECT.*FOR UPDATE',  10, 1),
       (110, 1, '^SELECT',              20, 1);

LOAD MYSQL SERVERS TO RUNTIME;
LOAD MYSQL QUERY RULES TO RUNTIME;
SAVE MYSQL SERVERS TO DISK;
SAVE MYSQL QUERY RULES TO DISK;
```

Read-after-write is the trap: rule 110 routes a `SELECT` to a replica that may not have
the write yet. Either mark read-after-write paths with a query hint/comment that a
higher-priority rule pins to hostgroup 10, or wrap them in a transaction (which pins to
the writer anyway).

## 5. Where to run the pooler

**Sidecar (one pooler container per application pod).**

- Failure domain is one pod. A crashed pooler kills one replica.
- No extra network hop across nodes; latency is loopback (tens of microseconds).
- Scales with the application automatically — and that is the problem: 200 pods x
  `default_pool_size = 5` is 1000 backends. Sidecars only work if you shrink
  `default_pool_size` proportionally, which means each sidecar has a tiny pool and gets
  poor multiplexing. Sidecars are a good fit when pod count is stable and modest.
- No shared view: you cannot enforce a global `max_db_connections`.

**Central (a Deployment of poolers behind a Service, or a DaemonSet per node).**

- Real multiplexing: 3 replicas x 12 connections is a genuinely global cap.
- Extra network hop (+0.2-1 ms typically, more across AZs), and TLS terminated twice.
- The pooler becomes a shared failure domain. Mitigate with 3+ replicas across AZs,
  a `PodDisruptionBudget`, `topologySpreadConstraints`, aggressive readiness probes,
  and connection-level retry in the client.
- A rolling restart of the pooler drops in-flight transactions unless you use
  `PAUSE`/`RESUME` via the admin console or a graceful shutdown (`SIGINT` makes
  PgBouncer stop accepting new clients and finish in-flight work).

**DaemonSet (node-local pooler)** is the middle ground: failure domain is one node,
network hop stays on-node, and the pool count scales with nodes (a slower-moving,
more predictable number than pods).

Trade-off in one line: sidecars minimise blast radius and maximise connection count;
central poolers minimise connection count and concentrate blast radius. Pick based on
which one is currently hurting.

## 6. Telling that pooling is the bottleneck

Look for the signature of *queueing at the pool* rather than slowness in the database.

Client-side / pool metrics:

- `hikaricp_connections_pending` > 0 sustained, or `pool_wait_time` p99 climbing while
  database query duration is flat. This is the definitive signal: the database is fine,
  the pool is the queue.
- Connection acquisition timeouts (`SQLTransientConnectionException: ... request timed
  out after 30000ms`, `pool timeout`, `TimeoutError: QueuePool limit ... overflow`).
- `hikaricp_connections_active == hikaricp_connections_max` for extended periods.

PgBouncer (`SHOW POOLS;`, `SHOW STATS;` via the admin console, or `pgbouncer_exporter`):

- `cl_waiting` > 0 sustained — clients queued for a server connection.
- `maxwait` / `maxwait_us` above your latency budget. `maxwait` of 2 s means someone
  waited 2 seconds before the database even saw their query.
- `sv_active` pinned at `pool_size` while `sv_idle` is 0.
- Rising `avg_query_time` in `SHOW STATS` with flat `pg_stat_statements.mean_exec_time`
  means the extra time is queueing, not execution.

PostgreSQL:

- `pg_stat_activity` dominated by `state = 'idle in transaction'` — the pool is fine,
  the application is holding transactions open. Different bug, same symptom.
- `wait_event_type = 'LWLock'` with `wait_event IN ('LockManager','BufferMapping')` at
  high connection counts — genuine connection-count contention.
- `SELECT count(*) FROM pg_stat_activity` approaching `max_connections`.

MySQL / ProxySQL:

- `Threads_running` sustained above ~4x core count while `Threads_connected` is high.
- `Threads_created` growing linearly — undersized `thread_cache_size`.
- `stats_mysql_connection_pool`: `ConnFree` at 0 and `Queries` per backend flat while
  frontend `Questions` rises — proxy-side queueing.
- `mysql_connect_timeouts` / `Aborted_connects` incrementing.

Disambiguation table:

| Observation | Likely cause | Action |
|---|---|---|
| Pool wait high, DB query time flat | pool too small **or** connections held too long | check for idle-in-transaction first, then raise pool size |
| Pool wait high, DB query time also high | database saturated | do **not** raise the pool; find the slow query |
| Pool wait ~0, DB CPU high | genuinely more work than hardware | scale hardware or shed load |
| Connections at max, `Threads_running` low | leaked/idle connections | fix leaks, set idle timeouts |
| Latency drops after reducing pool size | queueing was inside the DB | keep the smaller pool |

The rule that resolves most arguments: **if pool wait time and database execution time
both rise together, the pool is not the problem — the database is.** Enlarging the pool
in that situation makes it strictly worse.

## 7. Checklist

- [ ] Total possible connections computed from max replicas, not current replicas.
- [ ] `max_connections` on the server exceeds that total, or a pooler enforces a cap.
- [ ] Pool size derived from Little's Law and the hardware formula, not copied from a
      tutorial.
- [ ] Transaction mode chosen deliberately, with the feature losses audited against the
      application (prepared statements, advisory locks, `SET`, `LISTEN`, temp tables).
- [ ] A separate session-mode route exists for migrations and admin tooling.
- [ ] `query_wait_timeout` set below the application request timeout.
- [ ] `server_lifetime` set so backends recycle.
- [ ] `idle_in_transaction_session_timeout` set on the server.
- [ ] Pool wait time exported as a metric and alerted on.
- [ ] `cl_waiting` / `maxwait` (or ProxySQL pool stats) scraped and dashboarded.
- [ ] Pooler failure domain matches the availability target (replicas, PDB, AZ spread).
