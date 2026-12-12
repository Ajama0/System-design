# Lesson 21: Stateless services and horizontal scaling

> ← [Lesson 20, Search, time-series and other specialised stores](../part-2-building-blocks/20-specialised-stores.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 22, Resilience: timeouts, retries, circuit breakers, bulkheads](22-resilience-patterns.md) →

## Why it matters

Horizontal scaling (more instances behind a load balancer) is how almost every system scales its compute. It only works if any instance can serve any request.

## The concept

**Vertical scaling** (a bigger machine) is simple and often the right first step, but it has a ceiling and a single point of failure. **Horizontal scaling** adds instances, which requires services to be **stateless**:

- No user session in local memory: put sessions in Redis or use self-contained tokens (JWT).
- No files on local disk: use object storage.
- No in-memory state that must survive: use a database, cache or queue.
- Local caches are fine as long as losing them is harmless.

**Autoscaling** adds and removes instances based on a signal: CPU, request rate, queue depth or consumer lag. Scale-out is fast; plan for the cold start (JVM warm-up, cache warm-up). Scale on the metric that actually reflects saturation: for Kafka consumers that's lag, not CPU.

Stateful components (databases, brokers, WebSocket gateways) scale differently: replication, partitioning and connection-aware load balancing.

## Going deeper

### Vertical vs horizontal scaling

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | Bigger machine | More machines |
| Simplicity | No code changes | Requires statelessness or partitioning |
| Ceiling | Largest instance available | Practically unlimited for stateless tiers |
| Availability | Single point of failure | Redundancy built in |
| Cost curve | Big instances cost disproportionately more | Roughly linear |
| Good for | Databases (first), quick relief | App tiers, workers, caches, brokers |

Seniors use both: scale the database up first (it's the hardest to scale out), scale stateless tiers out from day one.

### Where state hides

To scale horizontally, any instance must be able to handle any request. Common hidden state:

| Hidden state | Move it to |
|---|---|
| HTTP sessions in memory | Redis-backed sessions or stateless JWTs |
| Uploaded files on local disk | Object storage |
| In-memory caches treated as authoritative | Redis or the database (local caches only as a disposable layer) |
| Scheduled jobs running on every instance | A scheduler with a lock (ShedLock) or a job service |
| In-process queues / buffers | A durable queue (Kafka, SQS) |
| WebSocket connections | A dedicated connection tier with a registry |
| Rate-limit counters per instance | Shared store or deliberate local limits |
| Instance-specific config | Central configuration, injected at deploy |

### Autoscaling in practice

- **Signal choice:**
  - CPU: fine for CPU-bound services, poor for I/O-bound ones.
  - Requests per instance or concurrency: better for web services.
  - **Consumer lag** or queue depth: for workers (scale out when lag grows).
  - Custom business metrics: active sessions, jobs pending.
- **Reaction time:** new instances take time (image pull, JVM start, warm-up). Scale **before** saturation: target 50 to 70% utilisation, use step or predictive scaling for known peaks (evenings, sales).
- **Scale-in carefully:** drain connections and in-flight work; avoid flapping with cooldowns.
- **Caps:** autoscaling a stateless tier can overload what's behind it (the database). Cap maximum instances and rely on connection pools that fit the database's limits.
- **Pre-scaling** for known events (a launch, a sale) beats hoping the autoscaler keeps up.

### The JVM specifics

- Startup and warm-up (class loading, JIT) make new Java instances slower at first: use readiness gates, slow-start at the load balancer, or CRaC/AOT options to cut startup.
- Container memory limits must account for heap plus metaspace, threads and direct buffers; set `-XX:MaxRAMPercentage` rather than fixed heap sizes.
- Virtual threads reduce the cost of blocking I/O concurrency, but pools to databases and downstreams still cap real throughput.

### Stateful tiers scale differently

| Tier | How it scales out |
|---|---|
| Databases | Read replicas, then partitioning/sharding |
| Caches | Cluster sharding (Redis Cluster), consistent hashing |
| Brokers | More partitions and brokers |
| Connection gateways | More instances plus a registry; least-connections balancing |
| Search | More shards and replicas (shard count fixed per index) |

## Worked example

A Spring Boot API at 12,000 req/s peak, each instance handling ~1,000 req/s at 60% CPU.

- Baseline: 12 instances for peak, plus one extra per AZ for an AZ loss: **15 instances** across 3 AZs (static stability: 2 AZs must carry the peak, so 6 per AZ would be safer if AZ loss at peak must be absorbed without scaling).
- Autoscale on requests per instance (target 700), min 9, max 30.
- Database pool: 15 instances × 20 connections = 300, too many for one Postgres primary; cap per-instance pools at 10 and put PgBouncer in front.
- Sessions are JWTs; uploads go straight to S3; the nightly report runs under a ShedLock.

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Hidden local state | Users bounced between instances lose data | Externalise state; test with random routing |
| Scale-out overloads the database | More instances, more connections, DB falls over | Pool caps, PgBouncer, caching |
| Autoscaler too slow | Saturation before new instances are ready | Lower targets, pre-scaling, faster startup |
| Scale-in kills in-flight work | Errors, lost jobs | Graceful shutdown, draining, durable queues |
| Every instance runs the cron job | Duplicate work | Distributed lock or a job scheduler |

## At scale: what changes

- Autoscaling becomes multi-dimensional (per service, per region) with predictive scaling.
- Cell-based deployment: groups of instances serving subsets of users.
- Cost optimisation: spot instances for stateless and batch tiers, right-sizing.

## The follow-up ladder

1. **"How does the API scale?"** → Stateless instances behind a load balancer, autoscaled on requests per instance.
2. **"What state did you have to move?"** → Sessions to JWTs, files to S3, scheduled jobs behind a lock, nothing in local memory that matters.
3. **"What happens to the database when you scale to 50 instances?"** → Connections would exceed Postgres's limits, so pools are capped and PgBouncer multiplexes them; most reads are cached anyway.
4. **"How fast can you handle a sudden 5× spike?"** → Autoscaling takes minutes, so we keep headroom, pre-scale for known events and shed load at the edge for the rest.

---

## Defend it

> "The API tier is stateless: sessions are JWTs, files go to S3, and anything durable lives in Postgres or Redis. That lets it autoscale behind the load balancer on request rate, with a minimum of three instances across AZs. Consumers autoscale on Kafka lag, capped by partition count."

## Common mistakes

- Scaling a stateless tier while the database is the real bottleneck.
- Autoscaling consumers beyond the partition count (extra consumers sit idle).
- In-memory sessions with sticky load balancing.

---

## Check yourself

<details>
<summary>1. Why scale the database up before scaling it out?</summary>

Scaling out a database (sharding) adds permanent complexity to queries, transactions and operations. A bigger instance often buys years of growth with no code changes.
</details>

<details>
<summary>2. Why is CPU a poor autoscaling signal for a Kafka consumer?</summary>

A consumer waiting on I/O can be falling behind with low CPU. Consumer lag (or the age of the oldest message) directly measures whether it keeps up.
</details>

<details>
<summary>3. You scale the API from 10 to 40 instances and the database starts refusing connections. Why?</summary>

Each instance has its own connection pool, so total connections quadrupled past the database's limit. Cap pool sizes and use a connection pooler like PgBouncer.
</details>

<details>
<summary>4. How do you make sure a scheduled job runs once when there are 20 instances?</summary>

Use a distributed lock such as ShedLock, or move scheduling to a dedicated job scheduler, and make the job idempotent in case of overlap.
</details>

---

## Recap

- Scale stateless tiers out from day one; scale databases up first, then out.
- Hunt down hidden state: sessions, files, local caches, cron jobs, in-memory queues.
- Autoscale on the signal that reflects saturation, ahead of the peak, with caps that protect what's behind.
- Stateful tiers scale by replication and partitioning, not just more instances.

---

**Next: [Lesson 22, Resilience: timeouts, retries, circuit breakers, bulkheads](22-resilience-patterns.md)**
