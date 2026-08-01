# Database SLOs

Most database "SLO" dashboards are collections of resource metrics with thresholds. CPU
under 80%. Buffer cache hit ratio above 99%. Replication lag under 10 seconds. These are
useful diagnostics and they are not SLOs, because none of them describes something a user
can experience.

## 1. Why internal metrics make bad SLOs

**CPU utilisation.** A database at 95% CPU serving every query in 2 ms is doing its job
perfectly and efficiently. A database at 30% CPU with every query stuck behind a lock is
completely broken. CPU tells you about headroom, which matters for capacity planning; it
tells you nothing about whether the service is meeting its obligations. Alerting on CPU
generates pages for healthy systems and silence during outages.

**Buffer cache hit ratio.** The classic anti-metric. A 99.9% hit ratio can mean a
well-tuned working set — or it can mean a runaway sequential scan repeatedly reading the
same cached pages and inflating both the numerator and the denominator. Meanwhile a
correctly indexed, low-traffic OLAP query legitimately runs at a 60% hit ratio. Oracle
practitioners retired this metric decades ago; it survives in PostgreSQL and MySQL
tutorials out of inertia.

**Replication lag in seconds.** Closer to useful, but still an internal quantity. Users
do not experience "8 seconds of lag." They experience "I saved my profile and it showed
the old value." Whether that happens depends on lag *and* on routing, session stickiness,
and read-your-writes handling. Lag is an input to a user-facing SLI, not the SLI.

**Connection count, disk usage, index bloat, autovacuum backlog, `Threads_running`.** All
valuable. All diagnostic.

The test for whether something belongs in an SLO: *can you describe the failure in terms
of what a user or a calling service could not do?* If not, it is a diagnostic metric —
dashboard it, alert on it at low severity if it predicts future harm, but do not put it in
the error budget.

The second test: *would you be comfortable if this metric were bad but all user-facing
metrics were good?* For CPU, yes. For query success rate, no. That asymmetry is the whole
distinction.

## 2. SLI definitions

An SLI needs three things stated explicitly: **what is measured**, **where it is
measured**, and **what counts as good**. Vague SLIs produce arguments during incidents.

### 2.1 Availability — successful query ratio, measured client-side

```
SLI = (successful database operations) / (total attempted database operations)
```

**Measured from the client.** This is not a stylistic preference. Server-side metrics
cannot observe:

- connection refusals (`too many clients`, `Too many connections`) — the database never
  logs a query because there was no session,
- pooler saturation — the query waited 15 s in PgBouncer and timed out before reaching
  the server,
- network partition between application and database,
- DNS or service-discovery failure pointing at a dead endpoint,
- the database being entirely down, which conveniently also stops the exporter.

The last point is decisive: a database that is down reports 100% availability, because
nothing is reporting.

Implementation: instrument the data access layer. Every query emits a counter with
`outcome` in `{success, error_client, error_server, timeout, conn_error}` and a duration
histogram, labelled by `query_class` (not by raw SQL — cardinality) and `cluster`.

```
db_client_operations_total{cluster="app-prod",query_class="order_by_id",outcome="success"}
db_client_operations_total{cluster="app-prod",query_class="order_by_id",outcome="timeout"}
db_client_operation_duration_seconds_bucket{cluster="app-prod",query_class="order_by_id",le="0.01"}
```

**What counts as an error is a design decision.** A unique-constraint violation is the
database working correctly and the application misbehaving — exclude it (`error_client`),
or you will burn budget on application bugs. A serialization failure that the application
successfully retries is arguably not user-visible — count the final outcome of the retry
sequence, not each attempt. Deadlocks, `too many clients`, timeouts, connection failures,
and internal errors are budget-burning. Write the classification table down and put it in
the SLO document; it is the thing people argue about at 03:00.

Supplement (do not replace) with an external synthetic prober: a small job that connects
fresh — including DNS resolution, TLS handshake, authentication — and runs
`SELECT 1` plus a trivial write against a dedicated table, every 10 seconds, from each
availability zone. This gives you a signal that is independent of application traffic and
still works when traffic is zero at 04:00. It also measures the connection path, which is
where a surprising share of database incidents actually live.

### 2.2 Latency — percentiles per query class

A global p99 across all queries is close to meaningless: it mixes a 0.4 ms primary-key
lookup with a 900 ms reporting aggregate, and it moves whenever the *mix* changes rather
than when performance changes. A deploy that adds a new batch endpoint can "regress" your
p99 while every existing query got faster.

Define **query classes** — a small, stable, named set (10-40 for a typical service) —
where each class has a distinct latency expectation, and set a target per class:

| Class | Description | Target |
|---|---|---|
| `pk_lookup` | single-row fetch by primary key | 99% < 5 ms |
| `list_by_owner` | indexed range scan, bounded page size | 99% < 25 ms |
| `write_txn` | interactive write transaction | 99% < 50 ms |
| `search` | full-text or multi-column filter | 95% < 300 ms |
| `report` | analytical aggregate | 95% < 5 s |

Rules that make this work:

- The class label is assigned in application code at the call site, not derived by
  regex from SQL text. It is stable across query rewrites and refactors.
- Bound the cardinality. `query_class x cluster x outcome` is fine;
  `query_class x tenant_id` is not.
- Measure client-side, including connection acquisition (pool wait) and network time.
  Server-side `pg_stat_statements.mean_exec_time` excludes exactly the parts that break.
- Prefer a *threshold ratio* over a computed percentile for the SLI itself:
  "the proportion of `pk_lookup` operations completing under 5 ms is >= 99%". This is
  additive across time windows and aggregatable across instances; a percentile is neither
  (you cannot average p99s). Histogram buckets must be chosen so that a bucket boundary
  sits exactly on the threshold.

Server-side latency (`pg_stat_statements`, `performance_schema.events_statements_summary_by_digest`)
remains essential for *diagnosis* — it tells you which statement got slower — it just
isn't the SLI.

### 2.3 Replication freshness / staleness

For read replicas serving user traffic, the user-facing property is: *how out of date can
a read be?*

SLI:

```
freshness = proportion of measurement intervals where replica staleness <= T
```

Measure staleness with a **heartbeat**, not with the engine's own lag counter:

```sql
-- On the primary, every second:
INSERT INTO repl_heartbeat (id, ts) VALUES (1, now())
ON CONFLICT (id) DO UPDATE SET ts = EXCLUDED.ts;

-- On each replica:
SELECT extract(epoch FROM (now() - ts)) AS staleness_seconds FROM repl_heartbeat;
```

Why a heartbeat: MySQL's `Seconds_Behind_Source` reports `0` when the applier thread has
*stopped* — a completely broken replica looks perfectly fresh. PostgreSQL's
`pg_last_xact_replay_timestamp()` similarly stops advancing on an idle primary, making an
idle system look stale. A round-trip heartbeat measures the actual end-to-end path and
distinguishes "no writes happening" from "replication is dead". `pt-heartbeat` implements
this for MySQL.

Set T per read path, because it is a product decision, not an infrastructure one:
account balance reads might require T <= 1 s (or must go to the primary); a
recommendations feed is fine with T <= 60 s. Publishing a single global lag threshold
means either over-constraining cheap reads or under-protecting sensitive ones.

Also useful as a separate SLI: **read-your-writes violation rate**, sampled — after a
write, immediately read back through the normal read path and count mismatches. This
measures the property users actually complain about.

### 2.4 Durability and RPO

Durability deserves an explicit SLO because it is the failure users never forgive.

- **RPO target**: the maximum acceptable data loss window, e.g. "RPO <= 5 seconds for
  tier-0". This is a commitment about the failover path, and it is directly determined by
  configuration: `synchronous_commit` and `synchronous_standby_names` in PostgreSQL,
  semi-synchronous replication (`rpl_semi_sync_source_wait_for_replica_count`,
  `rpl_semi_sync_source_timeout`) in MySQL.
- **The measurable SLI**: the proportion of time the system is in a state where the RPO
  commitment can be met. Concretely: at least N synchronous standbys are connected and
  streaming with the flush LSN within the RPO window.

  ```
  rpo_capable = (time with >= 1 healthy sync standby within X bytes of primary flush LSN)
              / (total time)
  ```

  This is measurable continuously, unlike "data lost", which is only measurable after a
  disaster. Note the subtlety in MySQL: semi-sync with
  `rpl_semi_sync_source_timeout` will silently *downgrade to asynchronous* under load,
  and your RPO commitment evaporates without any error. Alert on
  `Rpl_semi_sync_source_status = 0` and on `Rpl_semi_sync_source_no_tx` increasing.

- **Recorded RPO from real failovers**: after every failover, planned or not, compute and
  record the actual data loss (transactions on the old primary not present on the new
  one). This is the only ground truth you will ever get, and it is often surprising.

### 2.5 Successful backup-restore

Treat restorability as an SLO, not a project. See `backup-verification.md` for the
mechanics; the SLO framing:

- **SLI**: proportion of scheduled verification runs that fully succeed (restore
  completes, structural checks pass, semantic checks pass).
- **Target**: e.g. 99% of daily verifications succeed over a 90-day window — which allows
  about one failure per quarter before the budget is exhausted.
- **Companion SLI**: measured restore duration <= committed RTO. Reported per run, so RTO
  drift is visible months before it becomes a DR failure.
- **Staleness condition**: no successful verification in 48 hours is a hard budget event
  regardless of whether any run *failed* — because a pipeline that stops running never
  fails.

This is the SLO with the strongest business argument attached and the least
implementation cost relative to its value.

## 3. SLIs vs diagnostic metrics

| Category | Examples | Use |
|---|---|---|
| **SLI** (in the error budget, pages) | client-side query success ratio, per-class latency threshold ratio, replica freshness, RPO-capable time, verification success | contractual; drives error budget policy |
| **Diagnostic** (dashboards, low-severity alerts) | CPU, memory, `Threads_running`, buffer hit ratio, index bloat, autovacuum lag, checkpoint frequency, `pg_stat_statements` top-N, lock waits, WAL generation rate | explains *why* an SLI moved; used during investigation |
| **Predictive** (ticket, not page) | disk fill projection, transaction-ID wraparound age, connection-count trend, backup size trend, restore-time trend | fires before user impact; deserves urgency without a page |

The predictive category is worth calling out. Transaction ID wraparound
(`age(datfrozenxid)` approaching `autovacuum_freeze_max_age`) and disk exhaustion are the
two most reliable ways to turn a healthy database into a hard-down one. Neither is an SLI
— there is no user impact until suddenly there is total impact — but both warrant an alert
days in advance. The correct treatment is a ticket-severity alert with a hard deadline,
escalating to a page only when the projection is inside a few hours.

## 4. Per-tenant vs aggregate: why averages hide broken shards

If you serve 400 tenants across 8 shards and one shard is down, aggregate availability
reads 87.5%. Against a 99.9% target that is obviously a breach — but the more common case
is subtler: one shard degraded to 60% success, everything else perfect. Aggregate:
`(7 x 100 + 60) / 8 = 95%`. Still a breach, but a *smaller-looking* one, and it looks
identical to "everything is 5% worse", which has a completely different diagnosis and a
different urgency.

Worse: 1 tenant of 400 completely broken is 99.75% aggregate availability. That passes a
99.5% SLO while a customer is entirely unable to use the product.

Handle this with **two SLOs, not one**:

1. **Aggregate SLI** — the overall service health number, used for reporting and
   error-budget accounting.
2. **Worst-shard / worst-tenant SLI** — `min over shards of (per-shard success ratio)`,
   with its own (usually looser) target. This is the one that catches a single broken
   partition.

```promql
# worst-performing shard's success ratio over 5 minutes
min by (cluster) (
    sum by (cluster, shard) (rate(db_client_operations_total{outcome="success"}[5m]))
  /
    sum by (cluster, shard) (rate(db_client_operations_total[5m]))
)
```

For tenants, per-tenant time series is usually too high-cardinality. Practical
alternatives: bucket tenants into tiers (`tier="enterprise|standard|free"`) and SLO per
tier; or export only an aggregate plus a "count of tenants below threshold" gauge, which
is one series and answers the important question.

Related trap: **traffic-weighted averages hide low-volume, high-value paths.** A checkout
write path with 50 requests/sec that fails completely is invisible inside a 50,000
requests/sec read stream. Give critical low-volume paths their own SLO. Their low volume
also means their SLI is statistically noisy — use longer windows and lower burn-rate
sensitivity for them, and expect them to be measured over hours rather than minutes.

## 5. Error budget policy

The error budget is `1 - SLO` over the compliance window. For 99.9% over 30 days:
43.2 minutes of failure.

A policy is only real if it changes behaviour automatically, without a negotiation. For a
database, the actions worth pre-committing to:

| Budget consumed (30d window) | Response |
|---|---|
| < 50% | Normal operations. Schema changes, maintenance, and experiments proceed. |
| 50-75% | Warning. Migrations require a named reviewer and a rollback rehearsal. Non-urgent maintenance moves to low-traffic windows. |
| 75-100% | **Freeze schema changes.** No index builds, no backfills, no `VACUUM FULL`/`pg_repack`, no version upgrades, no failover drills. Only reliability work and security fixes ship. |
| > 100% (exhausted) | Full change freeze on the database. Reliability work is the team's top priority until the trailing 30-day window is back in budget. A written review with action items is required before the freeze lifts. |

Why these specific actions for databases: schema changes, backfills, and maintenance
operations are the *largest controllable source* of database risk. Freezing them is the
one lever that reliably reduces the risk rate. Freezing application deploys, by contrast,
often makes things worse — it blocks the fix.

Additional database-specific policy clauses worth writing down:

- **Burn caused by a migration halts the migration automatically.** The backfill driver
  should read the burn-rate metric and stop itself. This is trivially implementable and
  removes a human decision from the loop at the worst possible time.
- **Budget exhaustion blocks non-essential read traffic** — analytics and export jobs get
  shed first, via a documented mechanism (a `statement_timeout` change on the analytics
  role, or ProxySQL rules routing them to a dedicated replica, or simply pausing them).
- **Durability budget is separate and stricter.** An RPO-capability breach should trigger
  action immediately, not after 75% consumption. Data loss is not fungible with latency.
- **Verification-SLO breach blocks risky operations.** If you cannot prove you can
  restore, you should not be doing anything that might require restoring.

Publish the budget as a metric so the policy is enforceable by tooling and visible on the
same dashboard as everything else.

## 6. Multi-window, multi-burn-rate alerting

Single-threshold alerting on an SLI has two failure modes: a tight threshold pages on
noise, and a loose threshold misses slow burns that quietly consume the whole budget over
a week.

The standard solution (Google SRE Workbook, chapter 5) is to alert on **burn rate** — how
fast budget is being consumed relative to uniform consumption — using multiple windows
simultaneously:

- A **long window** determines significance (is this actually consuming budget?).
- A **short window** determines currency (is this still happening right now?). It resets
  the alert quickly once the problem stops, instead of leaving it firing for an hour.
- **Multiple burn rates** separate urgency: fast burn pages, slow burn tickets.

For a 99.9% SLO over 30 days, the conventional configuration:

| Burn rate | Long window | Short window | Budget consumed if sustained for the long window | Severity |
|---|---|---|---|---|
| 14.4x | 1 h | 5 m | 2% | page |
| 6x | 6 h | 30 m | 5% | page |
| 3x | 1 d | 2 h | 10% | ticket |
| 1x | 3 d | 6 h | 10% | ticket |

Burn rate 14.4 means the error ratio is 14.4 x (1 - 0.999) = 1.44%. At that rate the
entire 30-day budget is gone in about 50 hours.

### Concrete PrometheusRule

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: database-slo-availability
  namespace: monitoring
  labels:
    prometheus: platform
    role: alert-rules
spec:
  groups:
    - name: db-availability-sli
      interval: 30s
      rules:
        # Error ratio recording rules, one per window. Recording them keeps the alert
        # expressions readable and cheap to evaluate.
        - record: db:request_error_ratio:rate5m
          expr: |
            sum by (cluster) (rate(db_client_operations_total{outcome=~"error_server|timeout|conn_error"}[5m]))
            /
            sum by (cluster) (rate(db_client_operations_total[5m]))

        - record: db:request_error_ratio:rate30m
          expr: |
            sum by (cluster) (rate(db_client_operations_total{outcome=~"error_server|timeout|conn_error"}[30m]))
            /
            sum by (cluster) (rate(db_client_operations_total[30m]))

        - record: db:request_error_ratio:rate1h
          expr: |
            sum by (cluster) (rate(db_client_operations_total{outcome=~"error_server|timeout|conn_error"}[1h]))
            /
            sum by (cluster) (rate(db_client_operations_total[1h]))

        - record: db:request_error_ratio:rate6h
          expr: |
            sum by (cluster) (rate(db_client_operations_total{outcome=~"error_server|timeout|conn_error"}[6h]))
            /
            sum by (cluster) (rate(db_client_operations_total[6h]))

        # Static SLO target, kept as a series so alert expressions are self-documenting
        # and the target can be changed in one place.
        - record: db:slo_error_budget_target
          expr: vector(0.001)
          labels:
            cluster: app-prod
            slo: availability

    - name: db-availability-burn
      rules:
        # Fast burn: 14.4x over 1h, confirmed by 5m. Budget gone in ~50h at this rate.
        - alert: DatabaseErrorBudgetFastBurn
          expr: |
            (
                  db:request_error_ratio:rate1h  > (14.4 * 0.001)
              and db:request_error_ratio:rate5m  > (14.4 * 0.001)
            )
          for: 2m
          labels:
            severity: critical
            slo: availability
            burn_rate: "14.4"
          annotations:
            summary: "Fast error-budget burn on {{ $labels.cluster }}"
            description: >-
              Database client error ratio is {{ $value | humanizePercentage }} over 1h,
              burning the 30-day 99.9% availability budget 14.4x faster than sustainable.
              At this rate the budget is exhausted in roughly 50 hours.
            runbook_url: "https://runbooks.internal/db/error-budget-burn"

        # Slow burn: 6x over 6h, confirmed by 30m.
        - alert: DatabaseErrorBudgetSlowBurn
          expr: |
            (
                  db:request_error_ratio:rate6h  > (6 * 0.001)
              and db:request_error_ratio:rate30m > (6 * 0.001)
            )
          for: 15m
          labels:
            severity: warning
            slo: availability
            burn_rate: "6"
          annotations:
            summary: "Sustained error-budget burn on {{ $labels.cluster }}"
            description: >-
              Error ratio {{ $value | humanizePercentage }} over 6h. Roughly 5% of the
              monthly budget consumed if this continues for the full window.
            runbook_url: "https://runbooks.internal/db/error-budget-burn"

        # Worst-shard guard: catches a single broken partition that the aggregate hides.
        - alert: DatabaseShardAvailabilityDegraded
          expr: |
            min by (cluster) (
                sum by (cluster, shard) (rate(db_client_operations_total{outcome="success"}[5m]))
              /
                sum by (cluster, shard) (rate(db_client_operations_total[5m]))
            ) < 0.95
          for: 5m
          labels:
            severity: critical
            slo: availability
          annotations:
            summary: "At least one shard of {{ $labels.cluster }} is below 95% success rate"
            runbook_url: "https://runbooks.internal/db/shard-degraded"
```

Notes on the implementation:

- The `and` of a long and a short window is what makes this both sensitive and
  self-resolving. Without the short window, a 10-minute outage keeps the alert firing for
  the remaining 50 minutes of the 1h window.
- `for: 2m` on the fast-burn alert is deliberately short — the multi-window construction
  already provides the noise suppression that `for` usually provides.
- The literal `0.001` appears in the alert expressions rather than referencing the
  recorded target series, because joining a `vector()` into a burn-rate comparison
  requires label matching that makes the rule harder to read than it is worth. Keep the
  target in one place per file and treat it as configuration.
- Low-traffic clusters need a minimum-volume guard, or a single failed request out of
  three produces a 33% error ratio and pages. Add
  `and sum by (cluster) (rate(db_client_operations_total[5m])) > 0.5` to the fast-burn
  expression for low-volume services.

## 7. Putting it together

A workable database SLO document is short. For each tier-0 cluster:

1. **Availability**: 99.95% of client-side database operations succeed, measured at the
   data-access layer, excluding client-caused errors. 30-day window.
2. **Latency**: per query class, threshold ratios as tabulated. 30-day window.
3. **Freshness**: 99% of 10-second intervals have replica staleness <= 5 s, measured by
   round-trip heartbeat.
4. **Durability**: 99.9% of time with an RPO-capable topology (>= 1 healthy synchronous
   standby within the RPO window). Every actual failover's real RPO recorded.
5. **Restorability**: 99% of scheduled verification runs succeed over 90 days; measured
   restore duration within the committed RTO.
6. **Error budget policy** as tabulated, with schema-change freeze at 75%.
7. **Diagnostic metrics** listed explicitly as *not* SLIs, so nobody re-litigates it
   during an incident.

Everything else is a dashboard.
