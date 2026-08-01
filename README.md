# database-reliability

Reference material and operational notes on running relational databases as a reliability
concern rather than a storage concern. The focus is cross-engine: PostgreSQL and MySQL
specifics where they differ, engine-agnostic principles where they do not. These notes are
distilled from production DevOps/SRE practice and written to be read before an incident,
not during one — connection pooling arithmetic that most teams get wrong, backup
verification that actually proves restorability, schema migrations that do not require a
maintenance window, SLOs that describe user experience instead of CPU graphs, and a
failover procedure that survives contact with a real outage.

## Structure

```
database-reliability/
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    ├── connection-pooling.md          # pool sizing math, PgBouncer/ProxySQL, where to run the pooler
    ├── backup-verification.md         # automated restore verification, PITR proof, RTO as a measurement
    ├── zero-downtime-migrations.md    # expand-contract, a worked 4-phase retype, engine hazards
    ├── database-slos.md               # user-facing SLIs, error budget policy, burn-rate alerting
    └── failover-runbook.md            # decide / fence / promote / verify / repoint, with a checklist
```

## Contents

**[docs/connection-pooling.md](docs/connection-pooling.md)** — why `replicas x pool_size`
is the number that matters and nobody computes it, PostgreSQL's process-per-connection
cost versus MySQL's thread-per-connection cost, sizing from Little's Law
(`concurrency = throughput x latency`) rather than from a tutorial, PgBouncer pooling
modes and the exact features transaction mode takes away (prepared statements, advisory
locks, `SET`, `LISTEN`/`NOTIFY`, temp tables), the `pgbouncer.ini` settings that matter,
ProxySQL hostgroups/query rules/multiplexing and what silently disables multiplexing,
sidecar versus central pooler failure domains, and how to read pool queueing out of
metrics. Includes a worked sizing example with real numbers.

**[docs/backup-verification.md](docs/backup-verification.md)** — a backup you have not
restored is not a backup. The failure modes that produce a green backup job (truncated
artifact, unavailable key, WAL gap, schema-only dump, a perfectly consistent copy of a
replica that broke three weeks ago), a layered verification pipeline from cheap integrity
checks to full semantic validation, PITR verified against a heartbeat table, restore
duration recorded as the real RTO, alerting on both failure and staleness, 3-2-1-1-0 and
immutability against ransomware, and how to run drills that produce findings.

**[docs/zero-downtime-migrations.md](docs/zero-downtime-migrations.md)** —
expand-contract in four phases, worked end to end on retyping and renaming a column on a
380M-row hot table, with the actual DDL for PostgreSQL and MySQL 8.0, a batched and
throttled backfill with durable progress tracking, the rollback action and verification
step for every phase, and the engine hazards that cause outages: PostgreSQL's
`ACCESS EXCLUSIVE` lock queue, `CREATE INDEX CONCURRENTLY` failure modes, safe `NOT NULL`,
enum changes; MySQL's online DDL algorithms, metadata locks, and gh-ost.

**[docs/database-slos.md](docs/database-slos.md)** — why CPU and buffer hit ratio are
diagnostics rather than SLIs, concrete SLI definitions with their measurement source
(client-side success ratio, per-query-class latency thresholds, heartbeat-measured replica
freshness, RPO capability, restore verification), why an average hides a broken shard,
error budget policy that freezes schema changes rather than deploys, and multi-window
multi-burn-rate alerting with a complete `PrometheusRule`.

**[docs/failover-runbook.md](docs/failover-runbook.md)** — a symptom table for deciding
whether to fail over at all, fencing before promotion and why it is the step people skip,
choosing the most advanced replica by LSN or GTID, promotion for plain PostgreSQL, Patroni,
plain MySQL, Orchestrator and InnoDB Cluster, verification including data-loss
quantification and sequence sanity, repointing and why DNS TTL is the sneaky part,
rebuilding the old primary as a replica, communication cadence, a copy-pasteable checklist,
and twelve common mistakes.

## How to use

Read a document end to end before you need it; each one is self-contained and ordered so
that the reasoning precedes the commands. Every document ends with a checklist intended to
be lifted into a project's own runbook, design review, or change template.

- Reviewing a service before it takes production traffic: `connection-pooling.md` and
  `database-slos.md`.
- Preparing a schema change on a large table: `zero-downtime-migrations.md`, starting from
  the pre-flight checklist at the end.
- Auditing disaster recovery: `backup-verification.md`, then run the drill described in
  section 5 and see what breaks.
- Building or reviewing an incident runbook: `failover-runbook.md`, section 7 is written
  to be pasted directly into an incident document.

Commands, SQL, and configuration are given for PostgreSQL 13+ / MySQL 8.0 unless stated
otherwise, and are meant to be adapted rather than executed verbatim.

## Scope and disclaimer

Reference notes, not a product and not a turnkey framework. The numbers in the worked
examples come from specific workloads and hardware described inline; they illustrate the
method, and copying them without redoing the arithmetic for your own system will give you
the wrong answer. Nothing here is derived from or represents the systems of any particular
employer or client. Verify every command against your own engine version and test it in a
non-production environment before relying on it.

## License

MIT — see [LICENSE](LICENSE).
