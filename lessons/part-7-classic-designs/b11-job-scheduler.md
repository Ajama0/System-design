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

## Data model

```sql
CREATE TABLE jobs (
    job_id        uuid PRIMARY KEY,
    tenant_id     bigint NOT NULL,
    type          text NOT NULL,
    payload       jsonb,
    schedule      text,                         -- cron expression, NULL for one-off
    timezone      text DEFAULT 'UTC',
    next_run_at   timestamptz NOT NULL,
    status        text NOT NULL,                -- SCHEDULED, PAUSED, CANCELLED
    max_attempts  int DEFAULT 5,
    timeout_s     int DEFAULT 300
);
CREATE INDEX idx_jobs_due ON jobs (next_run_at) WHERE status = 'SCHEDULED';

CREATE TABLE job_runs (
    run_id        uuid PRIMARY KEY,             -- the idempotency key handed to handlers
    job_id        uuid NOT NULL,
    scheduled_for timestamptz NOT NULL,
    status        text NOT NULL,                -- QUEUED, RUNNING, SUCCEEDED, FAILED, DEAD
    attempt       int NOT NULL DEFAULT 0,
    worker_id     text,
    lease_until   timestamptz,
    last_error    text,
    UNIQUE (job_id, scheduled_for)              -- one run per scheduled occurrence
);
```

The `UNIQUE (job_id, scheduled_for)` constraint means that even if two schedulers both try to enqueue the same occurrence, only one run is created.

## Run lifecycle

```mermaid
stateDiagram-v2
    [*] --> QUEUED: scheduler claims due job, creates run, computes next_run_at
    QUEUED --> RUNNING: worker takes it, sets lease
    RUNNING --> RUNNING: heartbeat extends lease
    RUNNING --> SUCCEEDED
    RUNNING --> QUEUED: failure, attempts left (backoff)
    RUNNING --> QUEUED: lease expired (worker died)
    QUEUED --> DEAD: attempts exhausted → DLQ + alert
```

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Scheduler node dies | Its claimed batch stalls | Short claim; other nodes pick up due jobs; runs created idempotently |
| Worker dies mid-run | Job incomplete | Lease expires, run retried; handlers idempotent via run ID |
| Clock skew between schedulers | Early/late or double triggers | Use the database's `now()`; unique run per occurrence |
| Thundering herd at midnight | Millions due at 00:00 | Jitter schedules, spread over minutes, rate-limit per tenant |
| A job type keeps failing | Retry storms | Backoff, DLQ, per-type circuit breaker |
| Noisy tenant | Starves others | Per-tenant concurrency limits and fair queuing |
| DST transitions | Runs skipped or doubled | Compute next runs in the job's timezone with a cron library; define behaviour for gaps/overlaps |

## Scaling to 10×

- Partition jobs by `next_run_at` time buckets or by hash of job ID across scheduler shards.
- Separate queues per job type or priority so long jobs don't block short ones.
- For huge volumes of short delays (e.g. "remind in 10 minutes" for millions), an in-memory hierarchical timing wheel loaded from the database for the next few minutes.

## Interviewer follow-ups

1. **"How do several schedulers avoid double-enqueueing?"** → `FOR UPDATE SKIP LOCKED` claiming plus a unique constraint per job occurrence.
2. **"Can a job run twice?"** → Yes, if a worker dies after finishing but before recording success; handlers deduplicate by run ID.
3. **"How precise is timing?"** → About a second with one-second polling; finer precision with timing wheels.
4. **"What about cron at midnight for every tenant?"** → Add jitter or spread schedules, and apply per-tenant limits so the system isn't flooded at the same second.

---

## Defend it

> "Jobs live in Postgres indexed by next_run_at. Scheduler nodes claim due jobs in batches with FOR UPDATE SKIP LOCKED, so they share work without a single leader, and push them to a queue for workers. Workers hold leases with heartbeats, so a crashed worker's job is retried, which means handlers must be idempotent using a run ID. Recurring jobs get their next run time written when they're enqueued."

---

## Check yourself

<details>
<summary>1. What does the unique constraint on (job_id, scheduled_for) protect against?</summary>

Two scheduler nodes (or a retry) creating two runs for the same scheduled occurrence; the database allows only one.
</details>

<details>
<summary>2. Why give workers leases with heartbeats instead of a fixed timeout?</summary>

Long jobs can keep extending their lease while healthy, and a crashed worker's lease expires quickly so the job is retried, without guessing a single timeout for all jobs.
</details>

<details>
<summary>3. Why use the database's clock rather than each scheduler's clock to decide which jobs are due?</summary>

Scheduler clocks may skew; using one authoritative clock (`now()` in the database query) keeps due-time decisions consistent.
</details>

---

## Recap

- Jobs indexed by next run time; schedulers claim with SKIP LOCKED and create one run per occurrence.
- Workers hold leases with heartbeats; handlers are idempotent by run ID.
- Backoff, DLQ, per-tenant fairness and jittered schedules prevent storms.
- Timing wheels for high-volume, fine-grained delays.

---

**Next: [B12, Ride sharing and proximity search](b12-ride-sharing.md)**
