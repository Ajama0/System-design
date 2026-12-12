# B11: Distributed job scheduler

> ← [B10, Top-K and trending](b10-top-k-and-trending.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B12, Ride sharing and proximity search](b12-ride-sharing.md) →

## Requirements

- **Functional:** schedule one-off and recurring (cron) jobs; run them on a worker fleet; retries; status and history; cancel.
- **Non-functional:** jobs run at their scheduled time (within seconds); **each run happens at least once and, ideally, effectively once**; scales to millions of scheduled jobs; survives node failures.

## High-level design

```mermaid
flowchart LR
    API["Scheduler API"] --> DB[("Jobs DB<br/>next_run_at index")]
    SCH["Scheduler nodes<br/>poll due jobs"] --> DB
    SCH --> Q["Queue / Kafka<br/>ready jobs"]
    Q --> W["Worker fleet"]
    W --> DB
    W --> DLQ["DLQ"]
```

## Deep dive 1: claiming due jobs without double-running

- Jobs table with `next_run_at` (indexed) and `status`. Several scheduler nodes poll for due jobs and claim them atomically:

```sql
UPDATE jobs SET status = 'QUEUED', locked_by = :node, locked_until = now() + interval '5 minutes'
 WHERE id IN (
   SELECT id FROM jobs
    WHERE next_run_at <= now() AND status = 'SCHEDULED'
    ORDER BY next_run_at
    LIMIT 500
    FOR UPDATE SKIP LOCKED)
RETURNING id;
```

- `SKIP LOCKED` lets nodes claim disjoint batches without blocking each other. No single leader is needed (or use leader election via etcd if you prefer one active scheduler).
- For recurring jobs, compute and store the next `next_run_at` when a run is enqueued.

## Deep dive 2: execution guarantees

- Workers heartbeat while running. If a worker dies, the lease (`locked_until`) expires and the run is retried, so a run can happen twice: **job handlers must be idempotent** (each run has a run ID used for deduplication downstream).
- Retries with exponential backoff, then DLQ and alerting.
- Long jobs checkpoint progress so a retry resumes instead of restarting.

## Deep dive 3: scale

- Millions of jobs: partition the jobs table by `next_run_at` time buckets or shard by job ID, with scheduler nodes owning partitions.
- Timing precision: polling every second gives roughly 1-second accuracy. For very precise or very high-volume delays, use a hierarchical **timing wheel** in memory, fed from the database.
- In Spring, `@Scheduled` plus **ShedLock** gives single-execution per cluster for simple internal jobs; a dedicated scheduler service (or Temporal, Quartz in clustered mode) handles the general case.

## Defend it

> "Jobs live in Postgres indexed by next_run_at. Scheduler nodes claim due jobs in batches with FOR UPDATE SKIP LOCKED, so they share work without a single leader, and push them to a queue for workers. Workers hold leases with heartbeats, so a crashed worker's job is retried, which means handlers must be idempotent using a run ID. Recurring jobs get their next run time written when they're enqueued."

---

**Next: [B12, Ride sharing and proximity search](b12-ride-sharing.md)**
