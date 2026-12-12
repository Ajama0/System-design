# High-Level Design: The Concepts You Must Be Able to Defend

> Part of the [System Design for Senior Engineers](README.md) course. Read this file first, then move on to [DEEP_DIVE.md](DEEP_DIVE.md).

This file teaches every concept that comes up in a high-level design (HLD) interview, and, more importantly, **how to defend each choice when the interviewer pushes back**. A mid-level candidate can name the components. A senior candidate explains why each one is there, what it costs, how it fails, and what they would change at 10x the scale.

---

## How each lesson works

Every lesson follows the same shape:

- **Why it matters**: the problem the concept solves, before the mechanism
- **The concept**: the explanation, with diagrams where they help
- **Trade-offs**: what you gain and what you pay
- **In Spring Boot** (for the important ones): a small snippet showing how it looks in real code
- **Defend it**: a short answer you can say out loud in an interview
- **Common mistakes**: the ones that cost candidates the round
- **Check yourself**: questions with hidden answers. Answer first, then click.

The snippets are illustrative. They use Java 21+, Spring Boot 3/4 and common libraries (Spring Data JPA, Spring Kafka, Resilience4j, AWS SDK v2). They show the shape of an implementation, not a production library.

---

## Contents

**Part 0: The interview itself**
- [0. The senior system design interview](#0-the-senior-system-design-interview)

**Part 1: Foundations**
- [1. Latency, throughput and percentiles](#1-latency-throughput-and-percentiles)
- [2. Availability, SLIs, SLOs and error budgets](#2-availability-slis-slos-and-error-budgets)
- [3. Back-of-the-envelope estimation](#3-back-of-the-envelope-estimation)
- [4. CAP and PACELC](#4-cap-and-pacelc)
- [5. Consistency models](#5-consistency-models)
- [6. Durability, RPO and RTO](#6-durability-rpo-and-rto)

**Part 2: Building blocks**
- [7. Networking essentials](#7-networking-essentials)
- [8. Load balancers](#8-load-balancers)
- [9. API gateways and reverse proxies](#9-api-gateways-and-reverse-proxies)
- [10. API design](#10-api-design)
- [11. Real-time communication](#11-real-time-communication)
- [12. CDNs](#12-cdns)
- [13. Caching](#13-caching)
- [14. Choosing and modelling a database](#14-choosing-and-modelling-a-database)
- [15. Indexes](#15-indexes)
- [16. Replication](#16-replication)
- [17. Partitioning and sharding](#17-partitioning-and-sharding)
- [18. Object storage](#18-object-storage)
- [19. Queues and event streaming](#19-queues-and-event-streaming)
- [20. Search, time-series and other specialised stores](#20-search-time-series-and-other-specialised-stores)

**Part 3: Scale and reliability patterns**
- [21. Stateless services and horizontal scaling](#21-stateless-services-and-horizontal-scaling)
- [22. Resilience: timeouts, retries, circuit breakers, bulkheads](#22-resilience-timeouts-retries-circuit-breakers-bulkheads)
- [23. Backpressure and load shedding](#23-backpressure-and-load-shedding)
- [24. Rate limiting](#24-rate-limiting)
- [25. Concurrency control and contention](#25-concurrency-control-and-contention)
- [26. Transactions across services: 2PC, sagas and the outbox](#26-transactions-across-services-2pc-sagas-and-the-outbox)
- [27. Idempotency and delivery semantics](#27-idempotency-and-delivery-semantics)
- [28. Unique ID generation](#28-unique-id-generation)

**Part 4: Running it in production**
- [29. Observability](#29-observability)
- [30. Security](#30-security)
- [31. Multi-region and disaster recovery](#31-multi-region-and-disaster-recovery)
- [32. Deployments, migrations and evolving a system](#32-deployments-migrations-and-evolving-a-system)
- [33. Cost and capacity planning](#33-cost-and-capacity-planning)

**Part 5: Putting it together**
- [34. The HLD checklist and the pushback bank](#34-the-hld-checklist-and-the-pushback-bank)

---

# Part 0: The Interview Itself

## 0. The senior system design interview

### Why it matters

The same diagram can pass or fail. Interviewers at senior level are not checking whether you know that Redis exists. They are checking whether you can **drive an ambiguous problem to a defensible design**, make trade-offs explicitly, and anticipate failure. Knowing the framework means you spend your energy on the hard parts instead of wondering what to do next.

### The framework

```mermaid
flowchart LR
    R["1. Requirements<br/>functional + non-functional"] --> E["2. Estimation<br/>only what changes the design"]
    E --> D["3. Core entities"]
    D --> A["4. API"]
    A --> H["5. High-level design<br/>satisfy the functional reqs"]
    H --> DD["6. Deep dives<br/>satisfy the non-functional reqs"]
    DD --> W["7. Wrap up<br/>bottlenecks, evolution"]
```

A typical 45 to 60 minute split:

| Step | Time | What good looks like |
|---|---|---|
| Functional requirements | 3 to 5 min | 3 to 5 user-facing capabilities, prioritised. Explicitly park the rest ("out of scope: comments, search") |
| Non-functional requirements | 3 to 5 min | Specific, quantified, per operation: "feed reads p99 < 200 ms", not "low latency" |
| Estimation | 2 to 5 min | QPS (average and peak), read:write ratio, storage growth, bandwidth. Each number must lead to a decision |
| Core entities | 2 min | The handful of nouns: User, Paste, Booking. Not a full schema |
| API | 5 min | The endpoints for the functional requirements, with the user taken from the auth token |
| High-level design | 10 to 15 min | Boxes and arrows that satisfy each functional requirement, one by one |
| Deep dives | 10 to 15 min | The two or three hardest problems, chosen by you, tied back to the NFRs |

### The non-functional checklist (CADLRS)

Run through this every time so you never forget one:

- **C**onsistency: strong or eventual, *per operation*
- **A**vailability: a target (99.9%, 99.99%) per critical path
- **D**urability: which data must never be lost (RPO)
- **L**atency: p99 targets for the key reads and writes
- **R**ead/write ratio: read-heavy or write-heavy, which drives caching versus sharding
- **S**cale: users, QPS, data volume, growth

Then add the domain-specific ones: security and privacy, compliance (GDPR, PCI), cost, freshness ("viewable within 2 seconds").

### What makes an answer senior

| Mid-level | Senior |
|---|---|
| Follows the interviewer's lead | Drives the conversation and checks in at decision points |
| "We'll use Kafka" | "We need durable, ordered, replayable events per order, so a log like Kafka, keyed by order ID" |
| Lists components | States what each component costs and how it fails |
| One design | A design that works today, plus how it evolves at 10x and 100x |
| Happy path | Failure modes: what happens when this node, region or dependency dies |
| Technology names | Mechanisms: why the technology behaves the way it does |
| Ignores operations | Mentions deploys, migrations, observability and cost |

### Driving the deep dives

Pick the deep dives yourself. Use the NFRs as the menu: "The two things that make this hard are the hot-key problem on popular items and the exactly-once requirement on payments. I'd like to go deep on those, unless there's something you'd rather see."

### Defend it

> "I'll start with functional requirements, then the non-functional ones per operation, because those drive the architecture. I'll only estimate the numbers that change a decision. Then I'll design the simplest system that meets the functional requirements, and spend the rest of the time on the parts that make this problem hard."

### Common mistakes

- **Jumping to boxes before requirements.** You end up designing a different problem.
- **Estimation theatre.** Ten minutes of maths whose results you never use.
- **Generic NFRs.** "Scalable, available, fast" says nothing. Quantify, and say per operation.
- **Premature complexity.** Sharding, multi-region and microservices for 50 QPS. Seniors scale *when the numbers say so*.
- **Never stating trade-offs.** Every choice has a cost. Say it before the interviewer does.
- **Silence.** Think out loud. The interviewer grades your reasoning, not only your diagram.

### Check yourself

<details>
<summary>1. You have 45 minutes. After requirements, the interviewer says "skip estimation". What do you do?</summary>

Skip the formal maths but still state the one or two assumptions that drive the design, for example "I'll assume reads dominate writes about 100 to 1, which pushes us towards caching and a CDN". Assumptions you never state cannot justify your choices later.
</details>

<details>
<summary>2. Why should the NFRs be stated per operation?</summary>

Because different operations in the same system need different guarantees. Seat reservation needs strong consistency, while browsing events can be eventually consistent and served from a cache. Stating them per operation lets you use expensive guarantees only where stale or lost data causes real harm.
</details>

<details>
<summary>3. What is the purpose of the high-level design step versus the deep dives?</summary>

The high-level design proves the system *works*: every functional requirement has a path through the boxes. The deep dives prove it works *well*: they address the non-functional requirements (scale, latency, consistency, failure).
</details>

---

# Part 1: Foundations

## 1. Latency, throughput and percentiles

### Why it matters

Every latency target you write ("p99 < 200 ms") must be justified, and every design choice (cache, CDN, async processing) is ultimately about where time goes. If you can't explain where the milliseconds come from, you can't defend a latency budget.

### The concept

**Latency** is the time from a request being sent to the response arriving. It is the sum of every step on the path: network, queueing, processing and waiting on dependencies.

**Throughput** is how many requests are completed per unit of time. The two are related through **Little's Law**:

```
concurrent requests in flight = throughput × latency
```

At 1,000 requests per second and 200 ms latency, 200 requests are in flight at any moment. If latency doubles because a dependency slows down, you need twice the threads and connections, which is how a slow dependency exhausts a thread pool.

**Percentiles** describe the distribution. Sort 1,000 requests by duration: p50 is the 500th, p99 is the 990th.

- p50 is the typical experience. p99 and p99.9 are the tail.
- Averages hide the tail. An average of 80 ms can contain 1% of requests taking 3 seconds.
- **Fan-out amplifies the tail.** If a page calls 50 services in parallel, the page is as slow as the slowest call. The chance at least one of them is in its slowest 1% is `1 − 0.99^50 ≈ 40%`.
- **Queueing makes the tail explode near saturation.** As utilisation approaches 100%, waiting time grows non-linearly. That's why latency-sensitive services run at 50 to 70% utilisation.

### Numbers to know

| Operation | Rough time |
|---|---|
| Main memory reference | ~100 ns |
| Read 1 MB sequentially from memory | ~10 µs |
| SSD random read | ~16 to 100 µs |
| Round trip within one datacentre / availability zone | ~0.5 ms |
| Redis GET (same AZ, including network) | ~0.5 to 1 ms |
| Indexed Postgres point query | ~1 to 5 ms |
| Read 1 MB sequentially from SSD | ~1 ms |
| HDD seek | ~5 to 10 ms |
| S3 first-byte latency | ~tens of ms |
| London to US East round trip | ~70 to 80 ms |
| London to Sydney round trip | ~250 to 300 ms |

### Justifying a target

1. **Start from human perception.** About 100 ms feels instant, about 1 second keeps the user in flow, about 10 seconds loses their attention.
2. **Build a latency budget.** Split the end-to-end target across the request path and check it adds up. If it doesn't, the design must change (precompute, cache, go async).
3. **Separate reads from writes.** Reads that users wait on get tight targets. Slow work goes async and only the acknowledgement has a latency target.
4. **Respect physics.** No design gets a London-only deployment to answer Sydney in 50 ms. That forces a CDN, edge caching or multi-region.

### Trade-offs

| Lower latency through... | Costs you |
|---|---|
| Caching | Staleness, invalidation complexity, memory |
| Precomputing (fan-out on write) | Write amplification, storage |
| Async processing | Eventual consistency, more moving parts |
| Lower utilisation (more headroom) | Money |
| Hedged requests (send a duplicate after p95) | Extra load, only safe for idempotent reads |

### In Spring Boot

Measure percentiles, never averages. With Micrometer:

```java
@Configuration
class MetricsConfig {
    @Bean
    MeterFilter latencyPercentiles() {
        return new MeterFilter() {
            @Override
            public DistributionStatisticConfig configure(Meter.Id id, DistributionStatisticConfig config) {
                if (id.getName().startsWith("http.server.requests")) {
                    return DistributionStatisticConfig.builder()
                            .percentilesHistogram(true)          // histogram buckets, aggregatable across instances
                            .serviceLevelObjectives(Duration.ofMillis(200).toNanos())
                            .build()
                            .merge(config);
                }
                return config;
            }
        };
    }
}
```

Use histograms (not client-side percentiles) so you can compute p99 across all instances in Prometheus. **You cannot average percentiles from different hosts.**

### Defend it

> "Feed reads are the main path, so I'd target p99 under 200 ms at the API, leaving room for network and rendering inside a roughly 1 second page load. I use p99 because each session makes many requests and pages fan out, so the tail is what users actually feel. To hit that budget, reads can't do expensive joins at request time, so I'd precompute feeds and serve them from cache."

### Common mistakes

- Quoting averages, or a single number without a percentile.
- Setting a latency target on an upload whose duration depends on the user's bandwidth. Target the acknowledgement or the processing time instead.
- Forgetting that a CP or quorum write pays a network round trip, and cross-region pays tens of milliseconds.
- Averaging percentiles across hosts.

### Check yourself

<details>
<summary>1. Your service handles 2,000 RPS at 50 ms. A downstream slows down and your latency becomes 500 ms. Your thread pool has 200 threads. What happens?</summary>

By Little's Law you now need 2,000 × 0.5 = 1,000 concurrent requests, but only 200 threads exist. Requests queue, latency grows further, and the service fails even for endpoints that don't use that downstream. This is why you need tight timeouts and bulkheads (Lesson 22).
</details>

<details>
<summary>2. Why can a backend's p99 become a frontend's p50?</summary>

Fan-out. If one page makes many backend calls and waits for all of them, the probability that at least one call lands in its slow tail approaches certainty as the number of calls grows. The page's typical latency becomes the backend's tail latency.
</details>

<details>
<summary>3. When is p99.9 worth targeting over p99?</summary>

At very high traffic (0.1% of 50,000 RPS is still 50 slow requests per second), with high fan-out, or on latency-critical paths like payment authorisation where a slow request becomes a timeout with an unknown outcome.
</details>

---

## 2. Availability, SLIs, SLOs and error budgets

### Why it matters

"99.99%" is a commitment that dictates architecture. Each extra nine is roughly 10 times harder, and the main thing that changes between nines is **how fast you must recover**, which determines whether humans can be in the loop at all.

### The concept

- **SLI (indicator):** what you measure. Usually the ratio of good requests to total requests, where "good" means a successful response within a latency threshold.
- **SLO (objective):** the internal target, e.g. 99.9% of requests good over 30 days.
- **SLA (agreement):** the external contract with penalties. It is always looser than the SLO.
- **Error budget:** `1 − SLO`. At 99.9%, you may fail 0.1% of requests, about 43 minutes a month. Budget left means ship faster. Budget spent means freeze risky changes and invest in reliability.

| Availability | Per year | Per month | What it requires |
|---|---|---|---|
| 99% | ~3.65 days | ~7.3 hours | One instance with backups |
| 99.9% | ~8.8 hours | ~43 min | Redundant instances, multi-AZ, a human can still roll back |
| 99.99% | ~52 min | ~4.3 min | Automated failover, safe deploys (canary, auto-rollback), no single point of failure |
| 99.999% | ~5 min | ~26 s | Multi-region active-active, cell-based architecture, rare outside payments, telecoms and core infrastructure |

### The maths you need

**Serial dependencies multiply.** Three hard dependencies at 99.9% each give at most `0.999³ ≈ 99.7%`. You cannot be more available than your critical path.

**Redundancy compounds.** Two independent replicas at 99% each give `1 − 0.01² = 99.99%`, because both must fail at once. The key word is *independent*: two replicas in the same rack or AZ share failures.

So you raise availability by:
1. **Removing hard dependencies from the critical path** (make them optional, cache their results, call them asynchronously).
2. **Adding independent redundancy** (multi-AZ, multi-region).
3. **Recovering faster** (detection plus automatic failover). Availability ≈ MTBF / (MTBF + MTTR), and MTTR is usually the lever you control.

### Choosing a target

Set it per user journey, from the cost of downtime:

- Checkout, payment, login: 99.99%
- Browsing and search: 99.95 to 99.99%, cheap to achieve with caches and a CDN
- Recommendations, reviews: 99.9%, the page degrades gracefully without them
- Internal tools and batch reports: 99 to 99.5%

Higher than you need is a real cost: more infrastructure, slower releases (a tiny error budget), and no visible benefit to users whose own Wi-Fi is less reliable.

### CAP availability is not this

CAP's "A" is a yes/no property during a network partition. NFR availability is a percentage over time, covering *all* failures. A CP system (which refuses some requests during a partition) can still achieve 99.99%, because partitions are rare and short and the majority side keeps serving.

### Defend it

> "Checkout and login get 99.99%, which means multi-AZ, automated failover and canary deploys with automatic rollback, because there is no time for a human to fix things within four minutes a month. Recommendations get 99.9%, and the page renders without them. I'd also keep hard dependencies off the checkout path, since availability multiplies across serial calls."

### Common mistakes

- One availability number for the whole system.
- Ignoring the dependency maths: a 99.99% service calling a 99.9% service synchronously is a 99.9% service.
- Counting replicas in the same AZ as independent.
- Confusing CAP availability with uptime.

### Check yourself

<details>
<summary>1. Your service is 99.99% and calls an auth service (99.95%) and a profile service (99.9%) synchronously on every request. What is your real availability, and how do you improve it?</summary>

At most `0.9999 × 0.9995 × 0.999 ≈ 99.84%`. Improve it by caching auth decisions (e.g. validating JWTs locally instead of calling the auth service), making the profile call optional with a fallback, or caching profile data.
</details>

<details>
<summary>2. Why does moving from 99.9% to 99.99% usually mean removing humans from recovery?</summary>

99.99% allows about 4.3 minutes of failure per month. Paging someone, diagnosing and rolling back takes longer than that, so detection, failover and rollback must be automatic.
</details>

<details>
<summary>3. What do you do when the error budget is exhausted halfway through the month?</summary>

Freeze risky releases, prioritise reliability work (the causes of the failures), and only ship fixes. The error budget turns the reliability-versus-velocity argument into a data-driven policy.
</details>

---

## 3. Back-of-the-envelope estimation

### Why it matters

Estimation tells you **whether** you need a cache, a queue, sharding or a CDN. It's only useful if each number leads to a decision. "1,500 writes per second, so one Postgres primary is fine" is the point of the exercise.

### The toolkit

- Seconds in a day: 86,400, so use **~100,000** (10⁵).
- Seconds in a month: ~2.5 million, so use **~3 × 10⁶**.
- Peak: average × **2 to 5** (state your multiplier).
- Powers of ten: KB = 10³, MB = 10⁶, GB = 10⁹, TB = 10¹², PB = 10¹⁵ bytes.
- Use decimal units in estimates. Precision is not the goal; order of magnitude is.

### The four numbers that matter

1. **QPS (average and peak), split into reads and writes.**
   `writes/s = writes per day / 10⁵`, `reads/s = writes/s × read:write ratio`.
2. **Storage growth**, split by where it lives.
   Metadata in the database versus blobs in object storage. They differ by orders of magnitude.
3. **Bandwidth** in and out. This is what proves bytes must not flow through your app servers.
4. **Memory for the hot set**, to size a cache. A common rule: 20% of items get 80% of traffic.

### Worked example: image service

> 50M uploads per day, average 2 MB, read:write 100:1.

```
Writes:     50M / 10⁵                = 500 uploads/s,     peak ×3 ≈ 1,500/s
Reads:      500 × 100                = 50,000 reads/s,    peak ≈ 150,000/s
Blobs:      50M × 2 MB               = 100 TB/day          ≈ 36.5 PB/year
Metadata:   50M × 1 KB               = 50 GB/day           ≈ 18 TB/year
Ingress:    100 TB / 10⁵ s           ≈ 1 GB/s
Egress:     50,000/s × 200 KB (feed size) ≈ 10 GB/s
```

What each number decides:

| Number | Decision |
|---|---|
| 1,500 writes/s peak | One database primary handles the metadata writes |
| 150,000 reads/s | Cache plus CDN; replicas for what remains |
| 36.5 PB/year | Object storage (S3), with lifecycle tiering to cheaper storage classes |
| 18 TB/year metadata | Partition or shard within a year or two |
| 1 GB/s in, 10 GB/s out | Clients upload to and download from S3/CDN directly; bytes never touch app servers |

### Rough capacity of common components

These vary hugely with hardware and workload, so state them as assumptions:

| Component | Order of magnitude |
|---|---|
| Stateless app server (simple JSON API) | ~1,000s of requests/s per instance |
| Postgres primary, simple indexed writes | ~1,000s to ~10,000s/s |
| Postgres, simple indexed reads | ~10,000s/s per node |
| Postgres comfortable data size | a few TB per instance |
| Redis | ~100,000+ simple ops/s per node |
| Kafka | ~10s to 100s of MB/s per broker, millions of messages/s per cluster |

### Defend it

> "At about 1,500 peak writes per second, a single Postgres primary is fine for metadata. The real pressure is 150,000 reads per second and around 10 GB/s of image egress, so the design centres on a CDN and a cache, not on sharding the write path."

### Common mistakes

- Multiplying by DAU twice ("50M uploads/day" is already a total).
- Not splitting reads and writes.
- Computing storage for the database only and forgetting blobs, or the reverse.
- Estimating and then never using the numbers.
- Assuming Postgres can only do 50 reads per second. Reads are usually cheaper than writes.

### Check yourself

<details>
<summary>1. 10M new pastes per month, 200M reads per month. Average and peak QPS?</summary>

A month is about 3 × 10⁶ seconds. Writes ≈ 3.3/s, reads ≈ 67/s. At a ×5 peak, about 17 writes/s and about 330 reads/s. This is small: one primary with a replica handles it, so sharding is not justified for throughput.
</details>

<details>
<summary>2. 600M pastes over five years, metadata 1 KB each, body 10 KB on average. Where does each go?</summary>

Metadata: 600 GB, comfortable on one Postgres instance. Bodies: 6 TB plus a long tail of multi-MB pastes, so object storage, which is cheaper per GB, doesn't bloat the WAL, replicas and backups, and serves bytes without using database connections.
</details>

---

## 4. CAP and PACELC

### Why it matters

Every replicated store makes a choice about what happens when replicas can't talk to each other, and about the price of keeping them in sync when they can. You need to explain that choice for each piece of data.

### The concept

**CAP:** during a **network partition**, a distributed system must choose between:
- **Consistency (C):** every read sees the latest write (linearizability). Nodes that can't confirm they're current refuse to answer.
- **Availability (A):** every request to a non-failed node gets a non-error response, possibly stale.

Partition tolerance is not optional. Networks fail, and from one node's point of view "the other node is dead" and "the link is down" look identical. So the real choice is **CP or AP**, and only for the duration of a partition.

```mermaid
flowchart LR
    subgraph Majority["Majority side"]
        N1["Node 1"]
        N2["Node 2"]
        N3["Node 3"]
    end
    subgraph Minority["Minority side"]
        N4["Node 4"]
        N5["Node 5"]
    end
    Majority -.-x|"partition"| Minority
```

- **CP:** nodes 1 to 3 keep serving (they hold a quorum), nodes 4 and 5 reject requests. Used by etcd, ZooKeeper, Spanner, and databases with quorum writes.
- **AP:** all five nodes keep serving. Both sides may accept writes and diverge, then reconcile after the partition heals. Used by Cassandra and DynamoDB (default reads), and by DNS.

**PACELC** adds the normal case: **if Partition, choose A or C; Else, choose Latency or Consistency.** Even with a healthy network, strong consistency means waiting for replicas or a quorum to acknowledge, which costs latency, especially across regions. This is the trade-off you feel every day.

| System | PACELC |
|---|---|
| Cassandra, DynamoDB (defaults) | PA/EL: available and low latency, eventually consistent |
| Spanner | PC/EC: consistent everywhere, pays latency |
| Postgres primary with sync replica | PC/EC for writes |
| Postgres with async read replicas | Reads from replicas are effectively EL |

### The choice is per operation

- Payments, inventory decrements, seat booking, unique usernames, leader election: **CP**. Stale or conflicting data causes real damage.
- Feeds, likes, view counts, product catalogue, presence: **AP**. Being up matters more than being current.

Many stores let you choose per request: DynamoDB `ConsistentRead`, Cassandra consistency levels (`ONE`, `QUORUM`, `ALL`).

### Defend it

> "During a partition, booking must be CP: the minority side rejects reservations rather than risk double-selling. Browsing can be AP and served from caches. In normal operation the trade-off is latency versus consistency: quorum writes for bookings add a few milliseconds within a region, which is fine, but I wouldn't make them cross-region synchronous."

### Common mistakes

- "We pick two of three." P is mandatory; the choice is C or A during a partition.
- Confusing CAP's C (linearizability) with ACID's C (constraints hold).
- Calling a single-node database "CA". It just isn't distributed.
- Labelling a whole system CP or AP instead of each operation.
- Thinking CP means low availability. The majority side keeps working.

### Check yourself

<details>
<summary>1. A 5-node CP cluster splits 3 and 2. What do clients on each side see?</summary>

Clients connected to the 3-node side read and write normally because that side holds a majority. Clients on the 2-node side get errors or timeouts for operations that need a quorum, until the partition heals or they are routed to the majority side.
</details>

<details>
<summary>2. Why is PACELC more relevant day to day than CAP?</summary>

Partitions are rare, but every strongly consistent write pays the latency of waiting for replicas, all the time. PACELC captures that ongoing latency versus consistency trade-off.
</details>

<details>
<summary>3. Can a system need both strong consistency and 99.99% availability?</summary>

Yes. With replicas across three AZs, quorum writes and automatic leader election, the moments when the minority side rejects requests are rare and last seconds, which fits a four-nines budget. The real cost is write latency.
</details>

---

## 5. Consistency models

### Why it matters

"Strong versus eventual" is too coarse. Users usually need something specific, like seeing their own edits, and you can give them that without paying for full strong consistency everywhere.

### The spectrum

From strongest to weakest:

| Model | Guarantee | Example of where it matters |
|---|---|---|
| **Linearizable** (strong) | Every read sees the latest completed write, as if there were one copy | Bank balance, distributed lock, leader election |
| **Sequential / serializable ordering** | All nodes see operations in the same order | Replicated state machines |
| **Causal** | If B depends on A, nobody sees B without A | A reply never appears before the comment it replies to |
| **Read-your-writes** | After you write, *you* always see your write | "I updated my bio and it reverted on refresh" |
| **Monotonic reads** | You never see data go backwards in time | A comment appearing then disappearing |
| **Eventual** | If writes stop, replicas converge | Like counts, view counts, search indexes |

Don't confuse these with **isolation levels** (read committed, repeatable read, serializable), which describe concurrent transactions on one database. That's covered in [DEEP_DIVE.md](DEEP_DIVE.md).

### How the session guarantees are implemented

- **Read-your-writes:**
  - Route the writer's reads to the primary for a short window after a write (longer than normal replication lag).
  - Or track the WAL position of the write and only read from a replica that has replayed past it.
  - Invalidate or update the cache on write.
  - Or let the client render what it just submitted (optimistic UI).
- **Monotonic reads:** pin a user to one replica (sticky routing), or track the highest position they've seen.
- **Causal:** carry version information (vector clocks, or a "happened-after" position) and don't serve data that's missing its causes.

### Where staleness actually comes from

Even with a single primary database, eventual consistency shows up as soon as reads come from somewhere else:
- async read replicas (replication lag)
- caches (TTL, missed invalidation)
- CDNs
- derived stores fed by events: search indexes, read models, analytics

### In Spring Boot

Read-your-writes using a short "recent writer" window and a routing data source:

```java
public class ReplicaRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        boolean readOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        boolean recentWriter = RecentWriteContext.wroteWithin(Duration.ofSeconds(5)); // set after commits, e.g. from Redis or session
        return (readOnly && !recentWriter) ? "replica" : "primary";
    }
}

@Service
class ProfileService {
    @Transactional(readOnly = true)          // goes to a replica unless this user just wrote
    public Profile get(long userId) { ... }

    @Transactional                           // always the primary
    public Profile update(long userId, ProfileUpdate update) { ... }
}
```

Wrap the routing data source in a `LazyConnectionDataSourceProxy` so the routing decision happens when the connection is first used, after the transaction's read-only flag is set.

### Defend it

> "Feeds are eventually consistent, but the author gets read-your-writes: for a few seconds after posting, their reads go to the primary and the cache key is invalidated on write. Everyone else reads from replicas and caches. If lag were unpredictable, I'd track the WAL position of the write and only read from replicas that have caught up."

### Common mistakes

- Treating "eventual" as "anything goes". Users notice their own edits disappearing.
- Fixing staleness only at the database while the cache keeps serving the old value.
- Reading from a replica inside a check-then-write flow (check stock on a replica, then decrement on the primary).

### Check yourself

<details>
<summary>1. A user edits their profile, refreshes and sees the old value, refreshes again and sees the new one, and once more sees the old one. Which two guarantees are violated?</summary>

Read-your-writes (they didn't see their own write) and monotonic reads (the value went backwards). The fix is routing their reads to the primary briefly after writing, and pinning their reads to one replica.
</details>

<details>
<summary>2. Why is the time-window approach to read-your-writes not airtight?</summary>

It guesses that replication lag stays below the window. Under heavy load, lag can spike past it and the user sees stale data. Tracking the replication position is exact.
</details>

---

## 6. Durability, RPO and RTO

### Why it matters

Availability is "can I use it now". Durability is "will my data still exist". A system that stays up but silently loses acknowledged orders is worse than one that is briefly down.

### The concept

**Durable** means that once the system says a write succeeded, the write survives crashes, disk failures and the loss of a datacentre.

- **RPO (Recovery Point Objective):** how much recent data you may lose in a disaster, measured in time. RPO = 0 means no acknowledged write is ever lost.
- **RTO (Recovery Time Objective):** how long recovery may take. This is really an availability concern.

Each layer of protection covers a bigger failure:

| Failure | Protection |
|---|---|
| Process or machine crash | Write-ahead log, flushed to disk (fsync) before acknowledging |
| Disk dies | Replicate to another machine before acknowledging (sync or quorum replication) |
| AZ outage | Replicas in different AZs |
| Region loss | Cross-region replication or backups |
| Human or software error (bad migration, `DELETE` without `WHERE`) | Backups and point-in-time recovery. Replication doesn't help, because the mistake replicates too |
| Silent corruption | Checksums, periodic verification |

The rule: **only acknowledge a write after it's stored in more than one place.** With async replication, a primary dying before its WAL reaches a replica loses the last acknowledged writes on failover.

### Durability per data type

| Data | Requirement |
|---|---|
| Payments, orders, uploads, user content | RPO ≈ 0: sync or quorum replication, multi-AZ, backups |
| Messages, posts | High; loss is very visible |
| Caches | None needed; rebuild from the source of truth |
| Metrics, logs, counters | Losing seconds is often acceptable |

### Trade-offs

Higher durability costs write latency (fsync, waiting for a remote replica) and money (more copies). Object storage like S3 is designed for eleven nines of durability per object, already replicated across AZs, which is a big reason blobs belong there.

### Defend it

> "Acknowledged orders must never be lost, so RPO is zero for them. I'd only acknowledge after the write is in the WAL and replicated to a second AZ, keep point-in-time backups for mistakes replication would copy, and put files in S3. Caches and metrics don't get this treatment because they can be rebuilt or tolerate small loss."

### Common mistakes

- Saying "we have replicas" as the answer to every data-loss scenario. Replicas copy mistakes.
- Async replication with a claim of RPO = 0.
- Treating Redis as durable storage with default persistence settings.
- Never testing restores. An untested backup is a hope.

### Check yourself

<details>
<summary>1. A Postgres primary with async replicas dies. What happens to writes acknowledged in the last second?</summary>

Any writes whose WAL hadn't reached the replica are lost when the replica is promoted. The old primary's WAL is on the dead machine, and if it comes back its history has diverged, so it has to be rewound or rebuilt.
</details>

<details>
<summary>2. Someone runs a bad migration that deletes a column's data. Which protection helps?</summary>

Point-in-time recovery from backups, restoring to just before the migration (usually into a separate instance, then copying back the lost data). Replication does not help, because the deletion replicated immediately.
</details>

---

# Part 2: Building Blocks

## 7. Networking essentials

### Why it matters

You don't need to be a network engineer, but you will be asked why you chose WebSockets, why HTTP/2 helps, or where TLS terminates. These choices affect latency, connection limits and load balancing.

### The concept

**DNS** maps names to IP addresses. It's cached at many layers with TTLs, so changes propagate slowly. It's also a routing tool: GeoDNS returns the nearest region, weighted records shift traffic, and health-checked records fail over (e.g. Route 53).

**TCP vs UDP:**

| | TCP | UDP |
|---|---|---|
| Delivery | Reliable, ordered, retransmits | Best effort, no ordering |
| Setup | Handshake (plus TLS handshake) | None |
| Use for | Almost everything: HTTP/1.1, HTTP/2, databases | Real-time media, games, DNS, QUIC (HTTP/3) |

**HTTP versions:**
- **HTTP/1.1:** one request at a time per connection, so browsers open several connections.
- **HTTP/2:** many streams multiplexed over one TCP connection, header compression. gRPC runs on it. A lost packet still stalls all streams (TCP head-of-line blocking).
- **HTTP/3:** runs over QUIC (UDP). Fixes head-of-line blocking and has faster handshakes. Good for mobile and lossy networks.

**TLS** encrypts traffic. Where it terminates matters:
- At the load balancer or CDN: simplest, offloads crypto, and lets the L7 load balancer inspect requests.
- End-to-end (re-encrypt to the backend) or **mTLS** between services: needed for zero-trust and compliance.

**Connections are expensive resources.** Each TCP and TLS setup costs round trips, so use connection pooling (HTTP clients, database pools) and keep-alive.

### Defend it

> "TLS terminates at the load balancer, with mTLS between internal services. Service-to-service calls use gRPC over HTTP/2 for multiplexing and typed contracts, while the public API is REST over HTTPS. DNS-based routing sends users to the nearest region and fails over on health checks, with short TTLs on those records."

### Common mistakes

- Relying on DNS for fast failover with long TTLs. Clients cache records.
- Forgetting connection pooling to the database: each request opening a new connection is slow and can exhaust the database.
- Proposing UDP for something that needs reliable delivery.

### Check yourself

<details>
<summary>1. Why is DNS a poor mechanism for failing over within seconds?</summary>

Resolvers and clients cache records for the TTL, and some ignore low TTLs. Failover through DNS takes minutes for some users. Within a region, use load balancer health checks; across regions, combine low-TTL DNS with anycast or a global load balancer.
</details>

---

## 8. Load balancers

### Why it matters

The load balancer is what makes horizontal scaling and high availability possible. Its algorithm, health checks and layer decide how evenly load spreads and how failures are hidden.

### The concept

**Layer 4 vs layer 7:**

| | L4 (transport) | L7 (application) |
|---|---|---|
| Sees | IPs, ports, TCP/UDP | HTTP: paths, headers, cookies |
| Can do | Fast forwarding of connections | Path-based routing, TLS termination, retries, header rewrites, auth |
| Example | AWS NLB | AWS ALB, NGINX, Envoy |
| Use when | Raw throughput, non-HTTP protocols, long-lived TCP | Most web APIs and microservices |

**Algorithms:**
- **Round robin:** simple, assumes requests cost the same.
- **Least connections / least outstanding requests:** better when request cost varies or connections are long-lived (WebSockets).
- **Weighted:** for mixed instance sizes or canary traffic.
- **Consistent hashing on a key:** keeps the same user or key on the same backend, useful for caches with local state.

**Health checks:** the load balancer stops sending traffic to failed instances. Distinguish:
- **Liveness:** is the process alive? (Failing means restart it.)
- **Readiness:** can it serve traffic now? (Failing means stop routing to it, e.g. during startup or when a dependency is down.)

**Sticky sessions** pin a user to one backend. Avoid them for normal APIs: they unbalance load and lose sessions on failure. Keep services stateless instead (Lesson 21). They're acceptable for WebSockets, where the connection itself is stateful.

**The load balancer must not be a single point of failure:** managed load balancers are redundant across AZs; self-hosted ones use active-passive pairs with a floating IP.

### In Spring Boot

Expose readiness and liveness separately so the platform can act correctly:

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true          # /actuator/health/liveness and /actuator/health/readiness
      group:
        readiness:
          include: readinessState, db   # not ready if the DB is unreachable
```

Don't include downstream dependencies in **liveness**: a database outage would make every instance restart in a loop.

### Defend it

> "An L7 load balancer across three AZs routes by path and terminates TLS. I'd use least-outstanding-requests since request cost varies. Readiness checks remove instances that can't reach the database without restarting them, and the services are stateless, so no sticky sessions except for the WebSocket tier."

### Common mistakes

- Putting dependency checks in liveness probes, causing restart storms.
- Sticky sessions as a substitute for externalising state.
- Round robin with very uneven request costs.

### Check yourself

<details>
<summary>1. Your WebSocket servers are behind a round-robin L4 load balancer. After a deploy, the new instances get no traffic while old ones are overloaded. Why?</summary>

WebSocket connections are long-lived. Round robin only balances new connections, and existing ones stay where they are. Use least-connections, and gradually drain old instances (close connections so clients reconnect and spread out).
</details>

---

## 9. API gateways and reverse proxies

### Why it matters

As soon as you have more than one service, cross-cutting concerns (auth, rate limiting, routing, TLS) need a home. Doing them in every service is duplicated and inconsistent.

### The concept

A **reverse proxy** sits in front of servers and forwards requests (NGINX, Envoy). An **API gateway** is a reverse proxy with API features:

- Routing (`/orders/**` to the order service)
- Authentication (validate the JWT once at the edge)
- Rate limiting and quotas per client
- Request and response transformation, versioning
- Aggregation (one client call fans out to several services)
- Observability: request IDs, access logs, metrics

**Backend for Frontend (BFF):** a gateway per client type (web, mobile), shaping responses to each client's needs instead of one generic API.

**Service mesh** (Istio, Linkerd): sidecar proxies handle service-to-service concerns (mTLS, retries, timeouts, traffic shifting) without code changes. Powerful, but operationally heavy.

### Trade-offs

| Gain | Cost |
|---|---|
| One place for auth, limits, routing | An extra hop (~1 ms) on every request |
| Consistent policies | A critical component that must be highly available |
| Clients see one stable API | Risk of business logic leaking into the gateway |

### In Spring Boot

Spring Cloud Gateway route with a Redis-backed rate limit:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: orders
          uri: lb://order-service
          predicates:
            - Path=/api/v1/orders/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50     # tokens per second
                redis-rate-limiter.burstCapacity: 100    # bucket size
                key-resolver: "#{@userKeyResolver}"
```

Newer Spring Cloud Gateway releases move these properties under `spring.cloud.gateway.server.webflux.*`, so check the prefix for your version.

```java
@Bean
KeyResolver userKeyResolver() {
    return exchange -> exchange.getPrincipal()
            .map(Principal::getName)
            .defaultIfEmpty("anonymous");
}
```

### Defend it

> "An API gateway terminates TLS, validates JWTs, applies per-user rate limits and routes to services, so those concerns aren't reimplemented everywhere. It runs as a stateless, horizontally scaled tier across AZs. Business logic stays in the services."

### Common mistakes

- Putting business logic in the gateway.
- Making the gateway call the auth service on every request instead of validating tokens locally.
- Forgetting the gateway itself must scale and be redundant.

---

## 10. API design

### Why it matters

The API is the contract every client depends on. Bad decisions here (non-idempotent creates, offset pagination, user IDs in the body) cause bugs and security holes that are hard to undo.

### Resource modelling

- Plural nouns, methods as verbs: `POST /api/v1/orders`, `GET /api/v1/orders/{id}`.
- Nest only real ownership, at most two levels: `/users/{id}/orders`.
- Non-CRUD actions are fine as sub-resources: `POST /orders/{id}/cancel`, `POST /auth/login`.
- **Take the user from the token, not the path or body:** `GET /users/me/orders`. This prevents one user passing another's ID.

### Methods and status codes

| Method | Safe | Idempotent | Typical response |
|---|---|---|---|
| GET | Yes | Yes | 200, 304, 404 |
| POST | No | No | 201 + `Location`, or 202 for async |
| PUT | No | Yes | 200, 204 |
| PATCH | No | Not guaranteed | 200 |
| DELETE | No | Yes | 204 |

Key codes: 400 bad input, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 410 gone, 413 too large, 422 validation failed, 429 rate limited (with `Retry-After`), 503 unavailable. **4xx: the client should change something. 5xx: the server failed; retrying may help.**

### Pagination

| | Offset (`?page=3&size=20`) | Cursor (`?limit=20&cursor=...`) |
|---|---|---|
| Jump to page N | Yes | No |
| Deep pages | Slow: the database scans and discards rows | Fast: `WHERE (created_at, id) < (?, ?)` uses an index |
| Data changing while paging | Duplicates and skipped items | Stable |
| Use for | Small admin lists | Feeds, timelines, large lists |

Always cap `limit`.

### Idempotency

Clients retry after timeouts, and they cannot tell whether the original request succeeded. **Every non-idempotent write that matters should accept an `Idempotency-Key` header.** The server stores the key with the result and returns the stored result on a retry. See Lesson 27.

### REST, gRPC or GraphQL

| | Best for |
|---|---|
| REST/JSON | Public APIs, browser clients, HTTP caching, simplicity. The default answer |
| gRPC | Internal service-to-service: typed contracts (protobuf), HTTP/2, streaming, efficient |
| GraphQL | Many client types needing different shapes of data; avoids over-fetching. Harder caching, rate limiting and query-cost control |

### Versioning and evolution

- Version in the path (`/v1`) is simplest.
- Additive changes are safe (new optional fields, new endpoints). Removing, renaming or changing types is breaking.
- Clients must ignore unknown fields.

### In Spring Boot

Cursor pagination with keyset queries:

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("""
        select o from Order o
        where o.customerId = :customerId
          and (o.createdAt < :createdAt or (o.createdAt = :createdAt and o.id < :id))
        order by o.createdAt desc, o.id desc
        """)
    List<Order> findPageBefore(long customerId, Instant createdAt, long id, Limit limit);
}

public record Page<T>(List<T> items, String nextCursor) {}
```

The cursor is the last item's `(createdAt, id)` encoded as an opaque Base64 string. An index on `(customer_id, created_at DESC, id DESC)` makes every page an index range scan.

### Defend it

> "Resource-oriented REST, versioned in the path. Creates return 201 with a Location header and accept an idempotency key. Lists use cursor pagination with a capped limit. The user comes from the token, with per-resource authorisation. Internally, services talk gRPC for typed contracts and streaming."

### Common mistakes

- Verbs in paths for CRUD (`/createOrder`).
- Mutating state in a GET (caches, crawlers and retries assume GETs are safe).
- Offset pagination on a large, changing table.
- Trusting a `userId` in the request body.
- Returning 200 with an error body.

### Check yourself

<details>
<summary>1. Why is a key-claiming endpoint (which marks keys as used) a POST even if retries are harmless?</summary>

Because a GET can be cached or retried by intermediaries. A cache could return the same keys to two callers, causing duplicates. Anything with side effects should not be a GET.
</details>

<details>
<summary>2. A client creates an order, times out, and retries. How do you avoid two orders?</summary>

The client sends the same `Idempotency-Key` on both attempts. The server records the key with the result of the first attempt (atomically, with a unique constraint), and the retry returns the stored result instead of creating a second order.
</details>

---

## 11. Real-time communication

### Why it matters

Chat, live scores, notifications, collaborative editing and ride tracking all need the server to push data. The technique you choose changes your connection model, load balancing and scaling.

### The options

| Technique | How it works | Direction | Good for | Costs |
|---|---|---|---|---|
| Short polling | Client asks every N seconds | Client to server | Rare updates, simple systems | Wasted requests, delay up to N |
| Long polling | Server holds the request until data arrives or a timeout | Server to client (emulated) | Fallback when others aren't available | A held request per client, reconnect overhead |
| **Server-Sent Events (SSE)** | One long-lived HTTP response streaming events | Server to client only | Notifications, live feeds, progress, LLM token streaming | One-way; plain HTTP, auto-reconnect built in |
| **WebSockets** | Upgraded, full-duplex TCP connection | Both ways | Chat, multiplayer, collaborative editing | Stateful connections, harder load balancing and scaling |
| Webhooks | Server calls a URL you registered | Server to server | Integrations (payments, Git events) | Receiver must be reachable, needs retries and signature checks |

**Rule of thumb:** use SSE if the server only pushes, WebSockets if the client also sends frequently, webhooks between companies.

### Scaling persistent connections

The hard part is that the connection lives on one server, but the message may be produced anywhere:

```mermaid
flowchart LR
    U1["User A"] --- WS1["WS server 1"]
    U2["User B"] --- WS2["WS server 2"]
    P["Chat service"] --> PS["Pub/sub<br/>Redis or Kafka"]
    PS --> WS1
    PS --> WS2
    WS1 --> REG["Connection registry<br/>user → server"]
    WS2 --> REG
```

- Keep a **connection registry** (which user is connected to which server), usually in Redis with a TTL refreshed by heartbeats.
- Route messages through **pub/sub**: the producer publishes to a channel, and the server holding the user's connection delivers it.
- Each server can hold tens to hundreds of thousands of idle connections. Memory and file descriptors become the limit.
- On deploy, drain gracefully: stop accepting, close connections in batches, and let clients reconnect with **jittered backoff** so they don't stampede.
- Messages sent while a client is offline must be persisted and fetched on reconnect (the socket is a delivery optimisation, not the source of truth).

### In Spring Boot

SSE with Spring MVC:

```java
@RestController
class NotificationController {
    private final Map<String, SseEmitter> emitters = new ConcurrentHashMap<>();

    @GetMapping(path = "/api/v1/notifications/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    SseEmitter stream(Principal user) {
        SseEmitter emitter = new SseEmitter(Duration.ofMinutes(30).toMillis());
        emitters.put(user.getName(), emitter);
        emitter.onCompletion(() -> emitters.remove(user.getName()));
        emitter.onTimeout(() -> emitters.remove(user.getName()));
        return emitter;
    }

    // Called by a Redis/Kafka listener when a notification for this user arrives on this node
    void push(String userId, Notification n) throws IOException {
        SseEmitter emitter = emitters.get(userId);
        if (emitter != null) {
            emitter.send(SseEmitter.event().id(n.id()).name("notification").data(n));
        }
    }
}
```

The event `id` lets the browser send `Last-Event-ID` on reconnect, so the server can replay missed events.

### Defend it

> "Notifications only flow server to client, so SSE: it's plain HTTP, works through proxies, and reconnects automatically with Last-Event-ID for replay. For chat I'd use WebSockets, with a Redis registry mapping users to gateway servers and pub/sub to route messages. Messages are persisted first, so a client that was offline catches up on reconnect."

### Common mistakes

- WebSockets for one-way updates.
- Treating the socket as the source of truth (offline users lose messages).
- Forgetting the reconnect storm after a deploy or outage.
- Ignoring connection limits per server.

---

## 12. CDNs

### Why it matters

A CDN is the cheapest way to cut latency for global users and absorb read traffic. For media-heavy systems it is what makes the read path scale.

### The concept

A CDN is a network of edge servers (points of presence) that cache responses close to users.

1. The user requests `cdn.example.com/img/abc.jpg`. DNS or anycast routes them to the nearest edge.
2. **Hit:** the edge returns it in a few milliseconds.
3. **Miss:** the edge fetches from the **origin** (your service or an S3 bucket), returns it, and caches it according to `Cache-Control`.

**Pull vs push:** most CDNs pull from the origin on a miss. Push CDNs require you to upload content in advance.

**What to put on a CDN:** static assets, images, video segments, downloads, and public API responses that are identical for everyone. **Not** personalised responses, unless the cache key includes the user (which defeats caching) or access is controlled with signed URLs or cookies.

**Controlling freshness:**
- `Cache-Control: public, max-age=31536000, immutable` for versioned files (`app.3f9a2c.js`). A new deploy produces a new filename, so you never need to invalidate.
- Short TTLs for content that changes, plus invalidation when needed (slow-ish and sometimes billed).
- Origin shielding (a regional cache layer) so many edges share one fetch from the origin.

**Security bonuses:** DDoS absorption, TLS at the edge, WAF integration, and locking the S3 bucket so only the CDN can read it (CloudFront Origin Access Control).

### Trade-offs

| Gain | Cost |
|---|---|
| Lower latency worldwide | Staleness until TTL expiry or purge |
| Origin offload | Data transfer and request costs |
| DDoS protection | Cache-key mistakes can serve the wrong content to users |

### Defend it

> "Images are stored in S3 and served through CloudFront with S3 as the origin, so reads hit the edge and the origin only sees misses. Files are content-addressed or versioned, so I can cache them for a year with no invalidation. Private content uses signed URLs, never the shared cache."

### Common mistakes

- Caching personalised or private responses at a shared edge.
- Long TTLs on mutable URLs, then needing mass invalidations.
- Cache keys that ignore a header the response actually varies on (e.g. `Accept-Encoding`, language).

---

## 13. Caching

### Why it matters

Caching is usually the first and cheapest scaling move in read-heavy systems. It cuts latency and database load, but it introduces staleness and some notorious failure modes.

### Where caches live

```mermaid
flowchart LR
    B["Browser cache"] --> CDN["CDN"] --> GW["Gateway"] --> APP["App + in-process cache<br/>(Caffeine)"] --> R["Distributed cache<br/>(Redis)"] --> DB["Database<br/>(buffer pool)"]
```

Each layer protects the one behind it.

### Read and write patterns

| Pattern | How | Pros | Cons |
|---|---|---|---|
| **Cache-aside** (lazy loading) | App reads cache; on a miss reads the DB and populates the cache; on write updates the DB and **deletes** the key | Simple, only caches what's read, survives cache loss | First read is a miss; stale window between write and delete |
| Read-through | The cache itself loads from the DB on a miss | Cleaner app code | Needs cache support for loaders |
| Write-through | Write to cache and DB together | Cache always fresh | Slower writes; caches data that may never be read |
| Write-behind (write-back) | Write to the cache, flush to the DB later | Very fast writes, batching | Data loss if the cache dies; only for counters and similar |

Why delete rather than update on write? Two concurrent writers can update the cache in the opposite order to the database, leaving the older value cached. Deleting means the next read loads the truth.

### Eviction and expiry

- **TTL:** always set one, as a safety net for missed invalidations.
- **Eviction policy** when memory is full: LRU (recency), LFU (frequency, better for skewed popularity), or random.
- **Jitter TTLs** (e.g. 300 s ± 10%) so keys written together don't expire together.

### The failure modes interviewers ask about

| Problem | What happens | Fix |
|---|---|---|
| **Cache stampede** (thundering herd) | A hot key expires; thousands of requests miss at once and hit the DB | Single-flight: one request rebuilds while others wait or get stale data; early probabilistic refresh; jittered TTLs |
| **Hot key** | One key gets enormous traffic, overloading one Redis node | In-process cache for the hottest keys; replicate the key across nodes (`key#1..N`) and read a random copy |
| **Cache penetration** | Requests for keys that don't exist always miss and hit the DB (often malicious) | Cache negative results briefly; Bloom filter of existing keys |
| **Cold start** | After a deploy or flush, the DB takes full load | Warm popular keys before taking traffic; ramp traffic gradually |
| **Inconsistency** | Cache and DB disagree | Delete-on-write, TTLs, or update the cache from change data capture (CDC) events |

### In Spring Boot

Cache-aside with Redis using Spring's cache abstraction:

```java
@Configuration
@EnableCaching
class CacheConfig {
    @Bean
    RedisCacheManager cacheManager(RedisConnectionFactory cf) {
        RedisCacheConfiguration defaults = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new GenericJackson2JsonRedisSerializer()));
        return RedisCacheManager.builder(cf).cacheDefaults(defaults).build();
    }
}

@Service
class ProductService {
    @Cacheable(cacheNames = "products", key = "#id", sync = true)   // sync = one loader per key per instance
    public ProductDto get(long id) {
        return repository.findById(id).map(ProductDto::from).orElseThrow();
    }

    @CacheEvict(cacheNames = "products", key = "#id")
    @Transactional
    public ProductDto update(long id, ProductUpdate update) { ... }
}
```

`sync = true` only prevents a stampede within one instance. Across a fleet, use a short Redis lock (`SET key value NX PX 5000`) so one instance rebuilds, or serve the stale value while one refreshes.

Note that `@CacheEvict` runs when the method returns, which can be before the transaction commits. Under concurrency, another request can repopulate the cache from the old committed row. For strict correctness, evict after commit (`@TransactionalEventListener(phase = AFTER_COMMIT)`) or drive eviction from CDC.

### Defend it

> "Cache-aside in Redis for product and metadata reads, with a 10-minute jittered TTL and delete-on-write after commit. With a 90% hit ratio, the database sees a tenth of the read load. For hot keys I add an in-process Caffeine layer with a short TTL, and rebuilds are single-flight to avoid stampedes. Redis is never the source of truth: if it's lost, we rebuild from the database."

### Common mistakes

- No TTL.
- Updating the cache on write (race) instead of deleting it.
- Evicting before the transaction commits.
- Treating the cache as durable.
- Caching without measuring the hit ratio. A low hit ratio adds latency and cost for nothing.

### Check yourself

<details>
<summary>1. Why does caching come before sharding when scaling a read-heavy system?</summary>

Caching removes reads from the primary, which is usually the bottleneck in read-heavy systems, at a fraction of the cost and complexity of sharding. It doesn't help writes or storage, so if those are still the bottleneck after caching, then you shard.
</details>

<details>
<summary>2. A popular product's cache entry expires and the database CPU spikes to 100%. What happened, and what are two fixes?</summary>

A cache stampede: many concurrent misses all queried the database. Fixes: single-flight rebuilds (a lock so only one request loads the value while others wait or serve stale data), and refreshing popular keys before they expire, plus TTL jitter.
</details>

---

## 14. Choosing and modelling a database

### Why it matters

"Why Postgres and not DynamoDB?" is one of the most common pushbacks. The answer must come from your access patterns and requirements, not from preference.

### The decision

Start with a relational database unless something specific rules it out. Postgres handles far more than people expect, and gives you transactions, constraints, joins and flexible queries.

| Need | Strong fit |
|---|---|
| Transactions across rows, constraints, ad hoc queries, joins | **Relational** (Postgres, MySQL) |
| Simple key-based access at huge scale, predictable latency, managed scaling | **Key-value / wide-column** (DynamoDB, Cassandra) |
| Very high write throughput, time-ordered data, multi-region writes | **Wide-column** (Cassandra, ScyllaDB) |
| Flexible, nested documents read as a whole | **Document** (MongoDB, or Postgres `jsonb`) |
| Full-text search, relevance ranking | **Search engine** (Elasticsearch, OpenSearch) |
| Metrics, time-stamped events, downsampling | **Time-series** (TimescaleDB, Prometheus, InfluxDB) |
| Deep relationship traversal (friends of friends) | **Graph** (Neo4j), or adjacency lists if traversal is shallow |
| Hot data, counters, leaderboards, sessions | **In-memory** (Redis) |
| Large blobs | **Object storage** (S3) |

**Polyglot persistence** (several stores, each for its access pattern) is normal, but every extra store is more operations and more consistency boundaries. Justify each one.

### Modelling from access patterns

1. List the queries the system must answer, with their frequency and latency targets.
2. **Relational:** normalise first, then denormalise deliberately for hot reads (e.g. store `like_count` on the post).
3. **NoSQL (DynamoDB, Cassandra):** design the partition key and sort key *from the queries*. You can't join, so you store data the way you read it, often duplicated across tables.

Example (Cassandra-style) for "messages in a conversation, newest first":

```
PRIMARY KEY ((conversation_id), message_ts DESC, message_id)
```

The partition key keeps a conversation together; the clustering key orders messages within it.

### Trade-offs

| Relational | Wide-column / key-value |
|---|---|
| Rich queries, joins, transactions | Only the queries you designed for |
| Vertical scale first, then sharding is your problem | Built-in partitioning and replication |
| Strong consistency by default | Tunable, often eventual |
| Schema migrations needed | Schema per item is flexible, but data duplication is your problem |

### Defend it

> "I'd use Postgres for orders and payments because I need transactions, unique constraints and flexible queries, and the write volume fits one primary. For the message history, which is write-heavy, append-only and always read by conversation in time order, Cassandra with conversation_id as the partition key fits better and scales writes horizontally."

### Common mistakes

- Choosing NoSQL "because it scales" when the data is relational and small.
- Designing a DynamoDB or Cassandra table before listing the queries.
- Forgetting that Postgres `jsonb` covers many document-store use cases.
- Adding a new database for every feature.

---

## 15. Indexes

### Why it matters

Most "the database is slow" problems are missing or unusable indexes. Interviewers expect you to name the index that serves each hot query.

### The concept

An index is a separate data structure that lets the database find rows without scanning the table. The default is a **B-tree**: sorted, balanced, supports equality and range queries in O(log n).

**Composite indexes** follow the leftmost-prefix rule. An index on `(customer_id, created_at)` serves:
- `WHERE customer_id = ?`
- `WHERE customer_id = ? AND created_at > ?`
- `WHERE customer_id = ? ORDER BY created_at DESC`

But **not** `WHERE created_at > ?` alone. Order columns as equality first, then range or sort.

**Covering index:** includes every column the query needs, so the database never touches the table (`INCLUDE (status, total)` in Postgres).

**Other index types:**
- Hash: equality only.
- GIN: arrays, `jsonb`, full-text (`tsvector`).
- GiST / SP-GiST: geometric and geospatial (PostGIS).
- BRIN: tiny indexes for huge, naturally ordered tables (e.g. append-only time-series).
- Partial: `WHERE status = 'PENDING'`, index only the rows you query.
- Expression: `ON lower(email)`.

### Why an index isn't used

- A function on the column: `WHERE lower(email) = ?` without an expression index.
- Implicit type casts between the column and the parameter.
- Leading wildcard: `LIKE '%abc'`.
- Low selectivity: the planner rightly prefers a sequential scan when most rows match.
- Stale statistics (`ANALYZE`).

### The cost of indexes

Every index slows writes (each insert updates every index), uses disk and memory, and can bloat. Index for the queries you have, not for every column.

### In Spring Boot

Declare indexes with the entity, but manage them with migrations (Flyway or Liquibase) in real systems:

```java
@Entity
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_customer_created", columnList = "customer_id, created_at DESC")
})
class Order { ... }
```

```sql
-- Flyway: V12__orders_pending_partial_index.sql
CREATE INDEX CONCURRENTLY idx_orders_pending
    ON orders (created_at) WHERE status = 'PENDING';
```

`CONCURRENTLY` builds without blocking writes, which matters on a live table (it can't run inside a transaction, so Flyway needs that migration marked as non-transactional).

### Defend it

> "The hot query is a customer's recent orders, so a composite index on (customer_id, created_at DESC) turns it into an index range scan. The cleanup job queries pending orders by age, so a partial index on created_at where status is pending keeps that index tiny."

### Common mistakes

- Indexing every column.
- Composite indexes in the wrong column order.
- Creating indexes on large tables without `CONCURRENTLY`, locking writes.
- Assuming an index exists means it's used. Check with `EXPLAIN (ANALYZE, BUFFERS)`.

---

## 16. Replication

### Why it matters

Replication gives you read scaling, high availability and durability. Its mode (sync or async, single or multi-leader) decides your consistency, failover behaviour and data-loss risk.

### The three topologies

| Topology | Writes go to | Pros | Cons | Examples |
|---|---|---|---|---|
| **Single leader** | One primary; followers replicate | Simple, no write conflicts | Primary is the write bottleneck; failover needed | Postgres, MySQL, MongoDB, Kafka partitions |
| **Multi-leader** | Several leaders (often one per region) | Local writes in each region, survives region loss | Write conflicts must be resolved | Multi-region active-active setups, CouchDB |
| **Leaderless** | Any replica; quorum reads and writes | No failover, very available | Conflicts, read repair, tunable consistency complexity | Cassandra, DynamoDB-style |

### Sync vs async

- **Async:** the primary acknowledges after its own WAL is durable and streams to replicas in the background. Fast, but replicas lag (stale reads) and failover can lose the last writes.
- **Sync:** the primary waits for at least one replica to confirm. No acknowledged write is lost on failover, but every commit pays a round trip, and writes stall if the sync replica is unavailable.
- **Semi-sync / quorum:** wait for some replicas (e.g. one of two, or a majority). The usual compromise.

### Failover

When the primary dies:
1. Detect it (missed heartbeats, timeouts).
2. Choose the most up-to-date replica.
3. Promote it and redirect writes (update DNS, a virtual IP or the routing layer).
4. Fence the old primary so it can't accept writes if it comes back (**split brain** prevention).

Tools like Patroni (Postgres) or managed services (RDS Multi-AZ, Aurora) automate this. The details (fencing, timelines, lost writes) are in [DEEP_DIVE.md](DEEP_DIVE.md).

### Reading from replicas

- Writes always go to the primary.
- Reads go to replicas by default, and to the primary when the operation needs the latest data (read-your-writes, check-then-act logic).
- Monitor replication lag and remove lagging replicas from the read pool.

### Defend it

> "Postgres primary with two replicas across AZs. One replica is synchronous so failover loses no acknowledged writes, and the other is async for reads. Reads go to replicas except read-your-writes and check-then-act flows. Patroni or the managed service handles failover with fencing so the old primary can't take writes."

### Common mistakes

- "We have replicas, so we're consistent." Async replicas are eventually consistent.
- Ignoring data loss on failover with async replication.
- Using replicas to solve storage growth. Every replica holds a full copy.
- Reading from a replica and then writing a decision based on that read.

### Check yourself

<details>
<summary>1. Why does adding read replicas not help when the database is running out of disk?</summary>

Each replica stores a full copy of the data. Replicas scale reads and availability, not storage. Storage growth needs partitioning, archiving, moving blobs out, or sharding.
</details>

<details>
<summary>2. What's split brain and how is it prevented?</summary>

Two nodes both believe they are the primary and accept writes, so data diverges. It's prevented with quorum-based leader election (a leader needs a majority), and fencing: the old leader's writes are rejected using fencing tokens or by cutting it off (STONITH).
</details>

---

## 17. Partitioning and sharding

### Why it matters

When writes or data size outgrow a single primary, you split the data. Sharding is powerful and hard to undo, so a senior engineer knows when it's justified, how to pick the key, and how to avoid reshuffling everything when capacity is added.

### The concept

- **Partitioning:** splitting a table into pieces *within one database* (Postgres `PARTITION BY RANGE (created_at)`). Helps manageability: dropping old partitions, pruning queries.
- **Sharding:** splitting data across *multiple database servers*, each holding a subset. Scales writes and storage.
- **Replication** is orthogonal: each shard has its own primary and replicas.

```mermaid
flowchart TD
    APP["App / router"] -->|"hash(user_id) → shard"| S1["Shard 1<br/>primary + replicas"]
    APP --> S2["Shard 2<br/>primary + replicas"]
    APP --> S3["Shard 3<br/>primary + replicas"]
```

### Choosing the shard key

A good shard key:
1. Spreads data and traffic evenly.
2. Is present in the hot queries, so they hit one shard.
3. Keeps data that's transacted together on the same shard.

`user_id` is common for user-centric systems. `tenant_id` for B2B SaaS. A bad key (country, creation date, a celebrity's ID) creates hot shards.

### Strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| Range | Key ranges per shard | Range queries | Hotspots on recent or sequential keys |
| Hash mod N | `hash(key) % N` | Even spread | Changing N remaps about N/(N+1) of keys |
| **Consistent hashing** | Keys and nodes on a ring, key → next node clockwise | Adding a node moves ~1/N of keys | Uneven without virtual nodes |
| **Fixed logical shards** | `hash(key) % 1024` → map logical shard → machine | Move whole logical shards, explicit control | Needs a shard map service |
| Directory | Lookup table key → shard | Maximum flexibility | Lookup must be fast and highly available |

Most Postgres-based sharding (Citus, Instagram's design) uses fixed logical shards. Cassandra and Dynamo-style stores use consistent hashing with virtual nodes. The mechanics are in [DEEP_DIVE.md](DEEP_DIVE.md).

### What sharding costs you

- **Cross-shard queries** become scatter-gather (ask every shard, merge).
- **Cross-shard transactions** need 2PC or sagas.
- **Joins across shards** are gone, so you denormalise.
- **Global uniqueness** needs globally unique IDs.
- **Hot shards** (the celebrity problem).
- **Resharding** while live.
- Much more operational work.

### When to shard

In order: optimise queries and indexes, scale up, cache, add read replicas, partition and archive, and **only then** shard, when writes or storage genuinely exceed one primary.

### Defend it

> "Metadata grows about 18 TB a year, so a single primary won't hold it for long. I'd shard by user_id, since the main queries are per user, hashing into 1,024 logical shards mapped to physical Postgres nodes. Initially all logical shards sit on two machines, and adding capacity means moving whole logical shards and updating the map. The costs are cross-shard queries, which I avoid on hot paths, and globally unique IDs, which I generate with a Snowflake-style service."

### Common mistakes

- Sharding before you need to.
- Picking a key that isn't in the hot queries.
- Using `hash % N` without a plan for adding shards.
- Forgetting that unique constraints only work within a shard.

### Check yourself

<details>
<summary>1. Why does adding a fifth shard to `hash(key) % 4` move most of the data?</summary>

The modulus changes, so most keys produce a different remainder: going from N to N+1 remaps about N/(N+1) of keys, around 80% here. Consistent hashing or fixed logical shards avoid this by keeping the key-to-slot mapping stable.
</details>

<details>
<summary>2. Does caching help you postpone sharding? How?</summary>

Indirectly. Caching doesn't scale writes, but it removes reads from the primary, so all its capacity goes to writes, and it confirms whether you really have a write or storage problem. Write-behind caches can also batch counter-style writes.
</details>

---

## 18. Object storage

### Why it matters

Images, videos, documents, backups and large text belong in object storage, not the database. Getting the upload and download paths right keeps gigabytes per second away from your app servers.

### The concept

Object storage (S3, GCS, Azure Blob) stores immutable blobs by key, with:
- very high durability (S3 is designed for eleven nines) across multiple AZs
- effectively unlimited capacity, priced per GB-month plus requests and egress
- strong read-after-write consistency (S3, since 2020)
- no partial updates, no queries inside objects, slow listing

The database keeps **metadata** (owner, status, size, object key). The object store keeps **bytes**.

### Keeping bytes off your servers

**Uploads with presigned URLs:**

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Upload API
    participant DB as Metadata DB
    participant S3 as S3
    C->>API: POST /uploads (filename, size, type)
    API->>DB: insert row (status = PENDING)
    API-->>C: presigned PUT URL (expires in 15 min)
    C->>S3: PUT bytes directly
    S3-->>API: ObjectCreated event (via SQS/EventBridge)
    API->>DB: status = UPLOADED, trigger processing
```

- For large files or flaky mobile networks, use **multipart upload**: the file is split into parts (5 MB minimum except the last), each uploaded and retried independently, so a dropped connection resumes instead of restarting.
- Validate size and content type in the presigned request, and scan or process uploads asynchronously.

**Downloads:** public content via a CDN with the bucket as origin; private content via short-lived presigned GET URLs or CDN signed URLs.

### Lifecycle and cost

- Storage classes: Standard, Infrequent Access, Glacier tiers. Move old, rarely read objects down automatically with lifecycle rules.
- Lifecycle expiry runs asynchronously at day granularity, so enforce short expiries in your application.
- Watch out for per-request costs on millions of tiny objects, and minimum object sizes and durations in colder classes.

### In Spring Boot

Generating a presigned upload URL with the AWS SDK v2:

```java
@Service
class UploadService {
    private final S3Presigner presigner;

    UploadService(S3Presigner presigner) { this.presigner = presigner; }

    public URL presignUpload(String objectKey, String contentType, long contentLength) {
        PutObjectRequest put = PutObjectRequest.builder()
                .bucket("media-uploads")
                .key(objectKey)
                .contentType(contentType)
                .contentLength(contentLength)
                .build();

        PutObjectPresignRequest presign = PutObjectPresignRequest.builder()
                .signatureDuration(Duration.ofMinutes(15))
                .putObjectRequest(put)
                .build();

        return presigner.presignPutObject(presign).url();
    }
}
```

Because the content type and length are part of the signature, the client must upload exactly what it declared.

### Defend it

> "Image bytes never touch our app servers. The API creates a pending metadata row and returns a presigned multipart upload, so mobile clients resume after drops. An S3 event triggers async processing into thumbnail and feed sizes. Reads go through the CDN with the bucket as origin, and private images use short-lived signed URLs."

### Common mistakes

- Streaming uploads through the app servers.
- Storing multi-MB blobs in the database.
- Writing the object and the metadata row without handling partial failure (use a status flag and a cleanup job).
- Public buckets.

---

## 19. Queues and event streaming

### Why it matters

Asynchronous messaging decouples services, absorbs spikes and moves slow work off the request path. It also introduces delivery semantics, ordering and duplicate handling, which interviewers probe hard.

### Queue vs log

| | Message queue (SQS, RabbitMQ) | Event log (Kafka, Kinesis) |
|---|---|---|
| Model | Each message consumed and deleted | Append-only log retained for a period; consumers track offsets |
| Consumers | Competing consumers share work | Many independent consumer groups each read everything |
| Replay | No | Yes, rewind offsets |
| Ordering | Best effort (FIFO queues available, with limits) | Ordered within a partition |
| Good for | Task distribution, jobs, work queues | Event-driven architecture, streams, CDC, multiple downstream consumers |

### Kafka in one picture

```mermaid
flowchart LR
    P["Producer"] -->|"key = orderId"| T
    subgraph T["Topic: orders (6 partitions)"]
        P0["P0"]
        P1["P1"]
        P2["P2"]
        P3["P3"]
        P4["P4"]
        P5["P5"]
    end
    P0 --> CA["Consumer A"]
    P1 --> CA
    P2 --> CB["Consumer B"]
    P3 --> CB
    P4 --> CC["Consumer C"]
    P5 --> CC
```

- A topic is split into **partitions**. Order is guaranteed only within a partition.
- The **message key** picks the partition (`hash(key) % partitions`), so all events for one order or customer stay ordered.
- In a **consumer group**, each partition is read by exactly one consumer, so parallelism is capped by the partition count.
- Partitions are replicated across brokers; `acks=all` with `min.insync.replicas=2` makes writes durable.

### Delivery semantics

| Semantics | Meaning | How |
|---|---|---|
| At most once | May lose, never duplicates | Commit the offset before processing |
| **At least once** | Never loses, may duplicate | Commit after processing. **The default you design for** |
| Exactly once | Effectively once | Kafka transactions for read-process-write within Kafka; otherwise at-least-once plus **idempotent consumers** |

"Exactly once" across external systems (a database, an email provider) is achieved by making the consumer idempotent, not by the broker alone.

### Failures and poison messages

- Retry transient failures with backoff.
- After N attempts, send the message to a **dead-letter queue/topic** with the error, and alert.
- If per-key ordering matters, sending one event to a retry topic while processing the next one breaks the order. Either block the partition and retry in place, or park all later events for that key.

### Trade-offs

| Gain | Cost |
|---|---|
| Decoupling, spike absorption, independent scaling | Eventual consistency between producer and consumer |
| Retry and replay | Duplicates (so idempotency everywhere) |
| Multiple consumers from one stream | Operational complexity, schema evolution, harder debugging |

### In Spring Boot

Producer with a key (for ordering) and an idempotent producer config; consumer that commits after processing:

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true          # retries can't duplicate or reorder within a partition
    consumer:
      enable-auto-commit: false
      properties:
        isolation.level: read_committed
    listener:
      ack-mode: record                    # commit each record's offset after the listener returns
```

```java
@Service
class OrderEvents {
    private final KafkaTemplate<String, OrderPlaced> kafka;

    OrderEvents(KafkaTemplate<String, OrderPlaced> kafka) { this.kafka = kafka; }

    void publish(OrderPlaced event) {
        kafka.send("orders", event.orderId(), event);   // key = orderId keeps this order's events in sequence
    }
}

@Component
class ShippingListener {
    @RetryableTopic(attempts = "4", backoff = @Backoff(delay = 1000, multiplier = 2.0))
    @KafkaListener(topics = "orders", groupId = "shipping")
    void on(OrderPlaced event) {
        shippingService.createShipmentIfAbsent(event.orderId(), event);   // idempotent: safe on redelivery
    }

    @DltHandler
    void dead(OrderPlaced event) { alerting.deadLetter("orders", event.orderId()); }
}
```

`@RetryableTopic` uses separate retry topics, which **does not preserve per-key ordering** during retries. Use it when ordering doesn't matter; otherwise use blocking retries with a `DefaultErrorHandler`.

### Defend it

> "Order events go to Kafka keyed by order ID, so each order's events stay ordered while different orders process in parallel. Producers use acks=all and idempotence. Consumers are at-least-once with idempotent handlers, so redelivery after a rebalance is harmless. Failing events retry with backoff and land in a DLQ with alerting. I'd provision partitions for future throughput, since adding partitions later remaps keys."

### Common mistakes

- Assuming "exactly once" means no duplicates reach your database.
- Expecting global ordering across partitions.
- Fanning records out to a thread pool inside a consumer, which breaks ordering.
- Adding partitions to a keyed topic without considering that keys move.
- No DLQ, so a poison message blocks a partition forever.

### Check yourself

<details>
<summary>1. How do you keep events for the same customer ordered while scaling consumers?</summary>

Key messages by customer ID so they land in one partition, and scale with a consumer group where each partition has one consumer. Order holds per customer, parallelism comes from many partitions. Over-provision partitions, use idempotent producers, and don't parallelise within a partition except per key.
</details>

<details>
<summary>2. A consumer processes a message, writes to the database, then crashes before committing the offset. What happens and how do you make it safe?</summary>

After restart or rebalance the message is redelivered and processed again. Make the handler idempotent, for example a unique constraint on an event ID in a processed-events table written in the same transaction as the business change.
</details>

---

## 20. Search, time-series and other specialised stores

### Why it matters

Some access patterns are badly served by a general database: full-text search, high-volume metrics, geospatial queries, approximate counting. Knowing the right store, and how to keep it in sync, is expected at senior level.

### Full-text search

A search engine (Elasticsearch, OpenSearch) builds an **inverted index**: for each term, the list of documents containing it. That makes "find documents containing these words, ranked by relevance" fast, which `LIKE '%term%'` cannot do at scale.

**Keeping it in sync** is the design question:

```mermaid
flowchart LR
    APP["Service"] --> DB["Postgres<br/>source of truth"]
    DB -->|"WAL via CDC (Debezium)"| K["Kafka"]
    K --> IDX["Indexer"] --> ES["Elasticsearch"]
    Q["Search API"] --> ES
```

- **Never dual-write** from the app (DB then search): one write can fail and they drift.
- Use **CDC** (change data capture from the WAL) or the outbox pattern, so every committed change reaches the index exactly in order, eventually.
- The index is eventually consistent and rebuildable from the database.

Postgres full-text search (`tsvector`, GIN index) is good enough for many products. Reach for Elasticsearch when you need relevance tuning, fuzzy matching, facets or large scale.

### Time-series

Metrics and events are append-heavy, queried by time range, and aggregated. Time-series stores (Prometheus, TimescaleDB, InfluxDB) give compression, downsampling (keep per-second data for a week, per-hour for a year) and retention policies.

### Geospatial

"Drivers within 2 km" needs a spatial index: PostGIS, Redis `GEOSEARCH`, or geohash/quadtree/H3 cells. The internals are in [DEEP_DIVE.md](DEEP_DIVE.md).

### Other tools worth naming

- **Redis data structures:** sorted sets for leaderboards and top-K, HyperLogLog for unique counts, streams, bitmaps.
- **Graph databases** for deep relationship traversal.
- **Columnar warehouses** (BigQuery, Snowflake, ClickHouse, Redshift) for analytics, separate from OLTP.
- **Vector databases** (or `pgvector`) for similarity search over embeddings.

### Defend it

> "Postgres stays the source of truth. A Debezium connector streams committed changes from the WAL into Kafka, and an indexer updates Elasticsearch, so search is eventually consistent by a second or two and fully rebuildable. I wouldn't dual-write from the service, since a partial failure would leave the index permanently wrong."

### Common mistakes

- Using the search engine as the primary database.
- Dual writes to the database and the index.
- Running analytics queries on the OLTP primary.

---

# Part 3: Scale and Reliability Patterns

## 21. Stateless services and horizontal scaling

### Why it matters

Horizontal scaling (more instances behind a load balancer) is how almost every system scales its compute. It only works if any instance can serve any request.

### The concept

**Vertical scaling** (a bigger machine) is simple and often the right first step, but it has a ceiling and a single point of failure. **Horizontal scaling** adds instances, which requires services to be **stateless**:

- No user session in local memory: put sessions in Redis or use self-contained tokens (JWT).
- No files on local disk: use object storage.
- No in-memory state that must survive: use a database, cache or queue.
- Local caches are fine as long as losing them is harmless.

**Autoscaling** adds and removes instances based on a signal: CPU, request rate, queue depth or consumer lag. Scale-out is fast; plan for the cold start (JVM warm-up, cache warm-up). Scale on the metric that actually reflects saturation: for Kafka consumers that's lag, not CPU.

Stateful components (databases, brokers, WebSocket gateways) scale differently: replication, partitioning and connection-aware load balancing.

### Defend it

> "The API tier is stateless: sessions are JWTs, files go to S3, and anything durable lives in Postgres or Redis. That lets it autoscale behind the load balancer on request rate, with a minimum of three instances across AZs. Consumers autoscale on Kafka lag, capped by partition count."

### Common mistakes

- Scaling a stateless tier while the database is the real bottleneck.
- Autoscaling consumers beyond the partition count (extra consumers sit idle).
- In-memory sessions with sticky load balancing.

---

## 22. Resilience: timeouts, retries, circuit breakers, bulkheads

### Why it matters

In a distributed system, dependencies will be slow or down. Without protection, a slow dependency exhausts your threads and connections, and the failure cascades upstream until everything is down. This is one of the most common senior interview questions.

### How a slow dependency kills you

1. Each request blocks a thread waiting on the dependency.
2. The dependency goes from 50 ms to 30 s.
3. Threads and connection pools fill (Little's Law).
4. New requests queue and time out, even for endpoints that don't use that dependency.
5. Your callers now see you as slow, and the cascade continues.

Retries make it worse: every client retrying immediately multiplies load on a service that's already struggling (a **retry storm**).

### The patterns

| Pattern | What it does | Key settings |
|---|---|---|
| **Timeout** | Frees resources quickly. The first defence | Based on the dependency's normal p99, e.g. 300 ms to 2 s; respect an overall request deadline |
| **Retry with backoff and jitter** | Recovers from transient failures | 2 to 3 attempts, exponential backoff, random jitter, only for idempotent operations and transient errors (5xx, timeouts, 429) |
| **Circuit breaker** | Stops calling a failing dependency; fails fast | Open at, say, 50% failures over a window; half-open after a cooldown to test recovery |
| **Bulkhead** | Caps the resources one dependency can use | Separate thread pool or concurrency limit per dependency |
| **Fallback** | Returns something useful when a call fails | Cached data, a default, a partial response |
| **Retry budget** | Limits retries to a percentage of traffic | E.g. retries ≤ 10% of requests |

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate over threshold
    Open --> HalfOpen: after wait duration
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial calls fail
```

### Beyond patterns

- **Go async** where the user doesn't need the result now. A slow dependency becomes a growing queue, not failing requests.
- **Graceful degradation:** if recommendations fail, render the page without them.
- **Deadline propagation:** pass the remaining time budget downstream, so services don't work on requests the caller has already given up on.

### In Spring Boot

Resilience4j around a call to a pricing service:

```java
@Service
class PricingClient {
    private final RestClient rest;

    PricingClient(RestClient.Builder builder) {
        this.rest = builder.baseUrl("http://pricing-service").build();
    }

    @CircuitBreaker(name = "pricing", fallbackMethod = "cachedPrice")
    @Retry(name = "pricing")
    @Bulkhead(name = "pricing")
    public Price price(String sku) {
        return rest.get().uri("/prices/{sku}", sku).retrieve().body(Price.class);
    }

    private Price cachedPrice(String sku, Throwable cause) {
        return priceCache.lastKnown(sku).orElseThrow(() -> new PricingUnavailableException(sku, cause));
    }
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      pricing:
        sliding-window-size: 50
        failure-rate-threshold: 50
        slow-call-duration-threshold: 1s
        slow-call-rate-threshold: 50
        wait-duration-in-open-state: 10s
  retry:
    instances:
      pricing:
        max-attempts: 3
        wait-duration: 100ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        enable-randomized-wait: true          # jitter
        retry-exceptions: [java.io.IOException, org.springframework.web.client.ResourceAccessException]
  bulkhead:
    instances:
      pricing:
        max-concurrent-calls: 20
```

And always set client timeouts, which many HTTP clients don't do by default:

```java
@Bean
RestClientCustomizer timeouts() {
    var factory = new SimpleClientHttpRequestFactory();
    factory.setConnectTimeout(Duration.ofMillis(300));
    factory.setReadTimeout(Duration.ofSeconds(1));
    return builder -> builder.requestFactory(factory);
}
```

The annotation order matters. With Resilience4j's default aspect order, the retry wraps the circuit breaker, so each retry attempt is counted by the breaker. Check the order you intend.

### Defend it

> "Our threads block on the downstream, so when it slows down our pools exhaust and the failure cascades. I'd set tight timeouts from its p99, a circuit breaker to fail fast while it's unhealthy, a bulkhead so it can only use 20 concurrent calls, and retries with exponential backoff and jitter only for idempotent calls. The fallback is the last known cached value. If the call doesn't need to be synchronous, it goes behind a queue."

### Common mistakes

- No timeouts, or default infinite timeouts.
- Retrying non-idempotent operations (double charges).
- Retries at every layer of a deep call chain (3 × 3 × 3 = 27 attempts on the last service).
- Health checks that depend on the failing dependency, so every instance gets restarted.

### Check yourself

<details>
<summary>1. Why add jitter to backoff?</summary>

Without jitter, all clients that failed at the same time retry at the same moments, creating synchronised load spikes that keep the dependency down. Random jitter spreads the retries out.
</details>

<details>
<summary>2. What does a bulkhead protect that a circuit breaker doesn't?</summary>

A circuit breaker reacts after failures accumulate. A bulkhead limits concurrency from the start, so even before the breaker opens, a slow dependency can only consume its own small pool of threads, and the rest of the service keeps working.
</details>

---

## 23. Backpressure and load shedding

### Why it matters

When producers outpace consumers, the excess has to go somewhere. Unbounded buffers just delay the crash and hide it. Senior designs make overload show up as controlled slowing, rejection or lag.

### The options when a consumer can't keep up

1. **Slow the producer** (true backpressure): blocking a full bounded queue, reactive `request(n)`, TCP flow control, Kafka's pull model.
2. **Buffer, but bounded:** absorb spikes up to a limit.
3. **Shed load:** reject early with 429 or 503 (and `Retry-After`), drop low-priority work.
4. **Scale the consumer.**

**Kafka gives you backpressure for free:** consumers pull at their own pace, and a slow consumer just builds **lag** that Kafka stores on disk. Alert on lag and autoscale on it. But a queue only absorbs spikes: if input is permanently faster than processing, lag grows forever.

**Load shedding** protects the service: once concurrency or queueing time exceeds a threshold, reject new requests quickly instead of accepting everything and failing slowly. Shed the least important traffic first (background jobs before checkout).

### In Spring Boot

A bounded executor whose rejection policy pushes back on the submitter:

```java
@Bean
ThreadPoolTaskExecutor imageProcessingExecutor() {
    var executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(8);
    executor.setMaxPoolSize(8);
    executor.setQueueCapacity(500);                                         // bounded, never unbounded
    executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy()); // submitter slows down
    executor.setThreadNamePrefix("img-");
    return executor;
}
```

### Defend it

> "The ingestion API writes to Kafka, so a slow processor shows up as consumer lag, not memory growth. We alert on lag and autoscale consumers on it. If we're overloaded at the edge, we shed load with fast 429s and Retry-After rather than queueing unboundedly, starting with low-priority traffic."

### Common mistakes

- "Just add a queue" without saying what happens when it's full.
- Unbounded in-memory queues (an OutOfMemoryError waiting to happen).
- Assuming Kafka fixes a consumer that is permanently slower than its producers.

---

## 24. Rate limiting

### Why it matters

Rate limiting protects services from abuse, noisy neighbours and accidental overload, and enforces quotas. "Design a rate limiter" is also a standalone interview question.

### Algorithms

| Algorithm | How it works | Pros | Cons |
|---|---|---|---|
| **Token bucket** | Bucket of capacity B refills at R tokens/s; each request takes a token | Allows bursts up to B, smooth average rate, tiny state | Two parameters to tune |
| Leaky bucket | Requests drain from a queue at a fixed rate | Smooth output rate | Bursts are queued or dropped, adds latency |
| Fixed window counter | Count per calendar window (per minute) | Simplest | 2× burst at window boundaries |
| Sliding window log | Store each request timestamp | Exact | Memory per request |
| **Sliding window counter** | Weighted mix of current and previous window counts | Accurate, small state | Approximation |

Token bucket is the usual default (used by API gateways and cloud providers).

### Distributed rate limiting

With many gateway instances, the counter must be shared:
- **Central Redis** with an atomic Lua script per request: accurate, adds ~1 ms and a dependency.
- **Local limits** per instance (global limit / instance count): no network hop, inaccurate when traffic is uneven.
- **Hybrid:** local token buckets that sync with Redis periodically.

Decide what happens if Redis is down: **fail open** (allow traffic, protect availability) or **fail closed** (reject, protect the backend). Usually fail open for user-facing APIs, with a local fallback limit.

Return `429 Too Many Requests` with `Retry-After` and `X-RateLimit-Remaining` style headers. Limit by user or API key, with IP as a fallback for anonymous traffic.

### In Spring Boot

Token bucket in Redis, made atomic with a Lua script:

```lua
-- KEYS[1] = bucket key, ARGV = capacity, refill_per_sec, now_ms, cost
local tokens = tonumber(redis.call('HGET', KEYS[1], 'tokens') or ARGV[1])
local ts = tonumber(redis.call('HGET', KEYS[1], 'ts') or ARGV[3])
local refill = (tonumber(ARGV[3]) - ts) / 1000 * tonumber(ARGV[2])
tokens = math.min(tonumber(ARGV[1]), tokens + refill)
local allowed = tokens >= tonumber(ARGV[4])
if allowed then tokens = tokens - tonumber(ARGV[4]) end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[3])
redis.call('PEXPIRE', KEYS[1], 60000)
return allowed and 1 or 0
```

```java
@Component
class RateLimiter {
    private final StringRedisTemplate redis;
    private final RedisScript<Long> script = RedisScript.of(new ClassPathResource("token_bucket.lua"), Long.class);

    RateLimiter(StringRedisTemplate redis) { this.redis = redis; }

    boolean tryAcquire(String clientId) {
        Long ok = redis.execute(script, List.of("rl:" + clientId),
                "100", "50", String.valueOf(System.currentTimeMillis()), "1");   // capacity 100, 50 tokens/s
        return ok != null && ok == 1L;
    }
}
```

Using the app server's clock is a simplification. Clock skew between instances makes refills slightly inaccurate; using Redis's `TIME` inside the script avoids that. Libraries such as Bucket4j implement this properly.

### Defend it

> "Token bucket per API key, 100-request burst and 50 per second sustained, stored in Redis and updated atomically with a Lua script so concurrent gateways can't overspend. Over the limit returns 429 with Retry-After. If Redis is unavailable we fail open with a conservative local limit, because blocking all traffic would be worse than briefly exceeding quotas."

### Common mistakes

- Read-then-write counters without atomicity (concurrent requests all pass).
- Fixed windows without acknowledging the boundary burst.
- Not deciding fail-open versus fail-closed.
- Limiting only by IP (NAT, mobile carriers and corporate proxies share IPs).

---

## 25. Concurrency control and contention

### Why it matters

Locking is about **concurrent writes to the same data**, which is separate from replica consistency. Even an eventually consistent system can lose updates on its primary. High-contention problems (ticketing, inventory, counters) are interview favourites.

### The lost update

```
A reads stock = 1          B reads stock = 1
A writes stock = 0         B writes stock = 0     ← two sales, one item
```

### Options, lightest to heaviest

| Technique | How | Best for |
|---|---|---|
| **Atomic conditional update** | `UPDATE items SET stock = stock - 1 WHERE id = ? AND stock > 0` and check the row count | Counters, stock, seats. Usually the best answer |
| **Optimistic locking** | A `version` column; update only if the version is unchanged, otherwise retry | Low contention: edits to profiles, documents |
| **Pessimistic locking** | `SELECT ... FOR UPDATE` holds a row lock until commit | High contention where correctness matters; keep transactions tiny |
| **Unique constraints** | Let the database reject the second insert | "One booking per seat", "username taken" |
| **Remove the contention** | Redis `INCR`, sharded counters, batching, a single writer per key via Kafka | Very hot keys where slight staleness is fine |

Under high contention, optimistic locking turns into a retry storm, and pessimistic locks queue every request behind one row. The best designs reduce contention: reservations with expiry (hold a seat for 10 minutes), queues that serialise purchases for a hot item, or pre-split inventory.

### Distributed locks

Sometimes you need mutual exclusion across services (one instance runs a job). Options: database advisory locks, Redis `SET key token NX PX ttl`, or ZooKeeper/etcd leases.

The caveat seniors mention: a lock with a TTL can expire while the holder is paused (GC, network), so two holders can act at once. Protect the resource with a **fencing token**: an increasing number issued with each lock acquisition, which the resource checks and rejects if it's older than one it has seen. Where correctness matters, prefer a database constraint or a consensus-backed lock (etcd) over Redis.

### In Spring Boot

```java
// Atomic conditional update: no read-then-write race
@Modifying
@Query("update Inventory i set i.available = i.available - :qty where i.sku = :sku and i.available >= :qty")
int reserve(String sku, int qty);       // returns 0 if not enough stock

// Optimistic locking
@Entity
class Document {
    @Id Long id;
    @Version Long version;                // JPA adds "where version = ?" and throws on conflict
    String content;
}

// Pessimistic locking for a short critical section
@Lock(LockModeType.PESSIMISTIC_WRITE)
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "2000"))
@Query("select s from Seat s where s.id = :id")
Optional<Seat> lockSeat(long id);
```

### Defend it

> "Locking is about write contention, not replication. For stock I'd use a conditional UPDATE that decrements only if enough remains, which is atomic and lock-free from the app's point of view. Profile edits use optimistic locking because conflicts are rare. For a flash sale with extreme contention on one item, I'd put purchase requests on a queue keyed by item so one worker serialises them, and give users a reservation that expires."

### Common mistakes

- "Lock the database." Locks are row-level; table or database locks destroy throughput.
- Optimistic locking under heavy contention.
- Holding a pessimistic lock while calling another service.
- Trusting a Redis lock for correctness without fencing.

---

## 26. Transactions across services: 2PC, sagas and the outbox

### Why it matters

Once data lives in several services or stores, you lose single-database transactions. "Place an order, charge the card, reserve stock" across services is a classic senior question.

### Two-phase commit (2PC)

A coordinator asks every participant to **prepare** (promise they can commit), then tells them all to **commit**.

- Gives atomicity across resources.
- Participants hold locks while waiting; the coordinator is a single point of failure; a coordinator crash after prepare leaves participants blocked.
- Rarely used across microservices. Fine inside one database system or between XA-capable resources when you must.

### Sagas

A saga is a sequence of **local transactions**, each publishing an event or command that triggers the next. If a step fails, **compensating actions** undo the previous steps (refund the payment, release the stock).

```mermaid
flowchart LR
    O["Create order<br/>(PENDING)"] --> P["Charge payment"]
    P --> S["Reserve stock"]
    S --> C["Confirm order"]
    S -.->|"fails"| RP["Refund payment"]
    RP -.-> CO["Cancel order"]
```

- **Choreography:** each service reacts to events. Loosely coupled, but the flow is hard to see and debug.
- **Orchestration:** a coordinator (a saga orchestrator or workflow engine like Temporal) tells each service what to do and tracks state. Easier to reason about, which is usually the better choice for complex flows.

Sagas give **eventual** consistency, not isolation: other requests can see intermediate states (an order that's paid but not yet confirmed), so the domain must allow for that (status fields, pending states). Compensations must be idempotent and retryable.

### The dual-write problem and the transactional outbox

A service must update its database **and** publish an event. Doing both directly is unsafe: if the publish fails after the commit, or the process crashes between them, the two diverge.

**Outbox:** write the event into an `outbox` table **in the same database transaction** as the business change. A separate relay publishes outbox rows to Kafka and marks them sent (or a CDC tool like Debezium reads the outbox from the WAL).

```mermaid
flowchart LR
    S["Order service"] -->|"one transaction"| DB[("orders + outbox")]
    DB -->|"relay or CDC"| K["Kafka"]
    K --> C["Consumers<br/>(idempotent)"]
```

Delivery is at-least-once, so consumers must be idempotent.

### In Spring Boot

```java
@Entity
@Table(name = "outbox")
class OutboxEvent {
    @Id UUID id = UUID.randomUUID();
    String aggregateId;
    String type;
    @Column(columnDefinition = "jsonb") String payload;
    Instant createdAt = Instant.now();
    Instant publishedAt;
}

@Service
class OrderService {
    @Transactional
    public Order place(PlaceOrder cmd) {
        Order order = orders.save(Order.pending(cmd));
        outbox.save(OutboxEvent.of(order.getId(), "OrderPlaced", json(order)));   // same transaction
        return order;
    }
}

@Component
class OutboxRelay {
    @Scheduled(fixedDelay = 500)
    @Transactional
    public void publish() {
        // FOR UPDATE SKIP LOCKED lets several relay instances share the work without double-sending
        for (OutboxEvent e : outbox.lockNextBatch(100)) {
            kafka.send("orders", e.aggregateId, e.payload).join();   // wait for broker ack
            e.publishedAt = Instant.now();
        }
    }
}
```

If the relay crashes after sending but before marking a row published, the event is sent again, which is why consumers deduplicate by event ID.

### Defend it

> "Order, payment and inventory are separate services, so I'd use an orchestrated saga: create the order as pending, charge, reserve stock, confirm, with compensations (refund, cancel) if a step fails. Each service publishes its events through a transactional outbox, so a database change and its event can't diverge, and every consumer is idempotent because delivery is at-least-once. I'd avoid 2PC across services because of blocking and coordinator failure."

### Common mistakes

- Dual writes to the database and Kafka.
- Sagas without idempotent steps and compensations.
- Expecting saga isolation (intermediate states are visible).
- Reaching for 2PC across microservices.

---

## 27. Idempotency and delivery semantics

### Why it matters

Networks time out, clients retry, brokers redeliver. Without idempotency, retries become double charges, duplicate orders and repeated emails. It is the foundation of every reliable distributed system.

### The concept

An operation is **idempotent** if doing it twice has the same effect as doing it once.

- Naturally idempotent: `GET`, `PUT` (set to a value), `DELETE`, `SET status = 'SHIPPED'`.
- Not idempotent: `POST /payments`, `balance = balance - 10`, "send email".

**Making writes idempotent:**

1. **Idempotency keys** for APIs: the client generates a key (UUID) per logical operation and sends it on every retry. The server stores `key → result` atomically and returns the stored result on repeats.
2. **Deduplication in consumers:** store processed event IDs (unique constraint) in the same transaction as the side effect.
3. **Natural keys and upserts:** `INSERT ... ON CONFLICT DO NOTHING` keyed by a business identifier.
4. **Conditional updates:** `UPDATE ... WHERE status = 'PENDING'`, so a second run changes nothing.

### The race to handle

Two retries arrive at the same time. Both check "key not seen" and both execute. Fix: **insert the key first with a unique constraint** (status `IN_PROGRESS`), and only the request that wins the insert runs the operation. The loser waits, or returns 409 until the first completes.

### In Spring Boot

```java
@Entity
@Table(name = "idempotency_keys")
class IdempotencyRecord {
    @Id String key;                 // primary key: the database rejects duplicates
    String requestHash;             // reject reuse of a key with a different body
    String status;                  // IN_PROGRESS, COMPLETED
    Integer httpStatus;
    @Column(columnDefinition = "jsonb") String responseBody;
    Instant createdAt;
}

@Service
class PaymentService {
    public PaymentResult pay(String idempotencyKey, PaymentRequest req) {
        // Step 1, own short transaction: claim the key. A concurrent retry hits the primary key and loses.
        Optional<IdempotencyRecord> existing = idempotency.claim(idempotencyKey, hash(req));
        if (existing.isPresent()) {
            return replay(existing.get(), req);          // stored result, 409 if still IN_PROGRESS, 422 if the body differs
        }

        // Step 2, no database transaction open: call the provider with the same key, so it deduplicates too.
        PaymentResult result = processor.charge(req, idempotencyKey);

        // Step 3, own short transaction: store the outcome for future retries.
        idempotency.complete(idempotencyKey, result);
        return result;
    }
}

@Service
class IdempotencyStore {
    @Transactional
    public Optional<IdempotencyRecord> claim(String key, String requestHash) {
        try {
            keys.saveAndFlush(IdempotencyRecord.inProgress(key, requestHash));
            return Optional.empty();                     // we own this key
        } catch (DataIntegrityViolationException alreadyClaimed) {
            return keys.findById(key);
        }
    }

    @Transactional
    public void complete(String key, PaymentResult result) { ... }
}
```

The external call happens outside any database transaction, so a slow provider never holds a connection or locks. If the process crashes between steps 2 and 3, the key stays `IN_PROGRESS`, and a recovery job asks the provider for the outcome of that key.

(In real code, catching the exception inside a transactional method marks the transaction rollback-only; run the insert in its own `REQUIRES_NEW` transaction or use `INSERT ... ON CONFLICT DO NOTHING` and check the row count.)

Pass the same idempotency key to the payment provider (most PSP APIs accept one), so the external charge is also deduplicated. Expire keys after a retention window (e.g. 24 hours to 7 days).

### Defend it

> "Every payment and order creation takes an Idempotency-Key. The key is inserted first under a unique constraint, so concurrent retries can't both run, and completed results are replayed. Consumers deduplicate by event ID in the same transaction as their side effect, which is what turns at-least-once delivery into effectively-once processing."

### Common mistakes

- Checking for the key without a unique constraint (race).
- Generating the idempotency key on the server per request (a retry gets a new key).
- Allowing a reused key with a different request body.
- Believing broker "exactly once" removes the need for idempotent consumers.

---

## 28. Unique ID generation

### Why it matters

Sharded databases can't rely on a single auto-increment sequence. IDs also leak information (sequential IDs reveal volume and are enumerable) and affect index performance.

### Options

| Option | Size | Sortable by time | Coordination | Notes |
|---|---|---|---|---|
| Auto-increment | 64-bit | Yes | Single database | Fine until you shard; enumerable |
| UUID v4 | 128-bit | No | None | Random inserts fragment B-tree indexes |
| **UUID v7** | 128-bit | Yes (ms timestamp prefix) | None | Time-ordered, index-friendly. A good modern default |
| **Snowflake-style** | 64-bit | Roughly | Worker IDs assigned once | 41-bit timestamp, 10-bit worker, 12-bit sequence: 4,096 IDs per ms per worker |
| Ticket server / range allocation | 64-bit | Yes | Fetch ranges occasionally | Each server reserves a block of IDs |
| Random short codes / KGS | 6 to 22 chars | No | Unique constraint or pre-generation | For short URLs; unguessable |

Snowflake depends on clocks: if a machine's clock moves backwards, it must wait or refuse to issue IDs, or it risks duplicates.

### In Spring Boot (plain Java)

A minimal Snowflake generator:

```java
public final class SnowflakeIdGenerator {
    private static final long EPOCH = 1735689600000L;      // 2025-01-01T00:00:00Z
    private static final int WORKER_BITS = 10, SEQUENCE_BITS = 12;
    private static final long MAX_SEQUENCE = (1L << SEQUENCE_BITS) - 1;

    private final long workerId;
    private long lastTimestamp = -1L;
    private long sequence = 0L;

    public SnowflakeIdGenerator(long workerId) {
        if (workerId < 0 || workerId >= (1L << WORKER_BITS)) throw new IllegalArgumentException("workerId");
        this.workerId = workerId;
    }

    public synchronized long nextId() {
        long now = System.currentTimeMillis();
        if (now < lastTimestamp) {
            throw new IllegalStateException("Clock moved backwards by " + (lastTimestamp - now) + " ms");
        }
        if (now == lastTimestamp) {
            sequence = (sequence + 1) & MAX_SEQUENCE;
            if (sequence == 0) {                              // 4,096 IDs used this millisecond: wait for the next
                while ((now = System.currentTimeMillis()) <= lastTimestamp) { Thread.onSpinWait(); }
            }
        } else {
            sequence = 0;
        }
        lastTimestamp = now;
        return ((now - EPOCH) << (WORKER_BITS + SEQUENCE_BITS)) | (workerId << SEQUENCE_BITS) | sequence;
    }
}
```

Worker IDs must be unique per running instance: assign them from configuration, a database lease, or ZooKeeper/etcd.

### Defend it

> "Orders are sharded, so I need globally unique IDs without a central sequence. I'd use UUID v7, or Snowflake-style 64-bit IDs if I want compact keys: both are roughly time-ordered, so B-tree inserts stay at the right edge of the index. Public-facing identifiers like short links use random codes so they can't be enumerated."

### Common mistakes

- UUID v4 primary keys on huge, write-heavy B-tree tables without considering fragmentation.
- Exposing sequential IDs publicly.
- Snowflake with duplicated worker IDs, or ignoring clock skew.

---

# Part 4: Running It in Production

## 29. Observability

### Why it matters

You can't run, debug or prove an SLO for a system you can't see. Senior candidates mention how they'd know the design is working and how they'd find the cause when it isn't.

### The three pillars (and one more)

| Signal | Answers | Tools |
|---|---|---|
| **Metrics** | Is something wrong? How much? | Prometheus, Micrometer, CloudWatch, Grafana |
| **Logs** | What exactly happened in this request? | Structured JSON logs, ELK/OpenSearch, Loki |
| **Traces** | Where did the time go across services? | OpenTelemetry, Jaeger, Tempo, X-Ray |
| Profiles | Which code is burning CPU or memory? | Continuous profilers, JFR |

**What to measure:**
- **RED** for services: Rate, Errors, Duration (as percentiles).
- **USE** for resources: Utilisation, Saturation, Errors (CPU, connection pools, disks).
- **The four golden signals:** latency, traffic, errors, saturation.
- **Business metrics:** orders per minute, payment success rate. Often the first sign of trouble.
- **Queue metrics:** consumer lag, DLQ size, age of the oldest message.

**Alert on symptoms, not causes:** page on SLO burn rate ("we're consuming the monthly error budget 10 times too fast"), not on "CPU at 80%". Cause-based metrics go on dashboards for diagnosis.

**Correlation:** propagate a trace ID through every hop (HTTP headers, Kafka headers) and include it in every log line, so one ID leads you from an alert to the exact failing request.

**Cardinality:** never put unbounded values (user IDs, request IDs) in metric labels. Each unique label combination is a separate time series.

### In Spring Boot

Spring Boot Actuator plus Micrometer gives metrics and tracing with little code:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus
  tracing:
    sampling:
      probability: 0.1          # sample 10% of traces; keep errors via tail sampling in the collector
logging:
  pattern:
    correlation: "[${spring.application.name:},%X{traceId:-},%X{spanId:-}] "
```

```java
@Service
class CheckoutService {
    private final Counter paymentsFailed;
    private final Timer checkoutTimer;

    CheckoutService(MeterRegistry registry) {
        this.paymentsFailed = Counter.builder("payments.failed").tag("provider", "stripe").register(registry);
        this.checkoutTimer = Timer.builder("checkout.duration").publishPercentileHistogram().register(registry);
    }

    public Receipt checkout(Cart cart) {
        return checkoutTimer.record(() -> doCheckout(cart));
    }
}
```

### Defend it

> "Each service exports RED metrics with latency histograms, structured logs with trace IDs, and OpenTelemetry traces across HTTP and Kafka. Alerts fire on SLO burn rate for the checkout journey and on consumer lag, not on CPU. Dashboards show saturation signals like connection pool usage for diagnosis."

### Common mistakes

- Alerting on every cause, leading to alert fatigue.
- Averages instead of percentiles.
- High-cardinality labels that explode the metrics backend.
- No trace context through queues, so async flows are invisible.

---

## 30. Security

### Why it matters

Security is a non-functional requirement interviewers increasingly expect you to raise yourself, especially for payments, healthcare, multi-tenant SaaS and anything with personal data.

### What to cover

**Authentication (who are you):**
- Users: OAuth 2.0 / OpenID Connect through an identity provider. Short-lived access tokens (JWT) plus refresh tokens.
- Services: mTLS or signed service tokens (client credentials flow).

**Authorisation (what may you do):**
- Check permissions **per resource**, not just "is logged in". Broken object-level authorisation (changing an ID in the URL to read someone else's data) is the most common API vulnerability.
- RBAC (roles) for coarse access, ABAC or relationship-based access for fine-grained rules ("owner or shared with").

**JWT trade-off:** validating locally is fast and removes a dependency on the auth service, but revocation is hard before expiry. Use short expiry (5 to 15 minutes), refresh tokens and, if needed, a small revocation list.

**Data protection:**
- TLS in transit everywhere (mTLS internally for zero trust).
- Encryption at rest (KMS-managed keys); field-level encryption for especially sensitive fields.
- Secrets in a secrets manager (Vault, AWS Secrets Manager), never in code or images.
- Minimise and expire personal data. Know your compliance scope (GDPR, PCI DSS: never store raw card numbers; tokenise through the payment provider).

**Edge protection:** WAF, DDoS protection at the CDN, rate limiting, input validation and size limits, parameterised queries.

**Multi-tenancy:** every query scoped by tenant, enforced centrally (Postgres row-level security or a mandatory filter), with tests that try cross-tenant access.

**Auditability:** immutable audit logs for sensitive actions (who changed what, when).

### In Spring Boot

A resource server validating JWTs locally, with method-level authorisation:

```java
@Configuration
@EnableMethodSecurity
class SecurityConfig {
    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health/**").permitAll()
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))  // validates signature via the issuer's JWKS
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .build();
    }
}

@Service
class DocumentService {
    @PreAuthorize("@documentAccess.canRead(#id, authentication.name)")   // object-level check, not just "logged in"
    public Document get(UUID id) { ... }
}
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com/realms/main
```

### Defend it

> "Users authenticate through an OIDC provider and get short-lived JWTs, which the gateway and services validate locally against the issuer's keys, so there's no auth call per request. Every endpoint checks object-level permissions. Internal traffic uses mTLS, secrets live in a secrets manager, data is encrypted at rest with KMS, and card data never touches us: the payment provider tokenises it."

### Common mistakes

- Checking authentication but not object-level authorisation.
- Long-lived JWTs with no revocation strategy.
- Secrets in config files or environment variables committed to Git.
- Tenant isolation that relies on every developer remembering a `WHERE tenant_id = ?`.

---

## 31. Multi-region and disaster recovery

### Why it matters

Multi-region is how you survive a region outage and serve global users with low latency. It's also one of the most expensive and complex decisions in system design, so seniors justify it rather than reach for it by default.

### Deployment models

| Model | How it works | RTO / RPO | Cost and complexity |
|---|---|---|---|
| Backup and restore | Backups copied to another region | Hours / hours | Lowest |
| Pilot light / warm standby | Data replicated; minimal or scaled-down services in the second region | Minutes to an hour / seconds to minutes | Medium |
| **Active-passive** | One region serves; the other has a full replica ready for failover | Minutes / seconds (async replication) | High |
| **Active-active** | All regions serve reads and writes | Near zero / near zero for local writes | Highest: write conflicts, global routing |

### The hard part: data

- **Read-local, write-global:** writes go to one home region, reads served everywhere from replicas. Simple and consistent, with higher write latency for distant users.
- **Partition by geography or user:** each user has a home region where their data is written (data residency friendly). Cross-region interactions are the hard cases.
- **Multi-leader writes:** every region accepts writes, so you need conflict resolution (last-write-wins, CRDTs, application merge logic) or a globally consistent database (Spanner, CockroachDB) that pays cross-region latency on writes.

### Routing and failover

- GeoDNS or anycast sends users to the nearest healthy region.
- Failover must be **tested** regularly (game days). An untested failover plan usually fails.
- Beware of failing over into a region that can't absorb the load: keep capacity headroom.
- Avoid split brain: a region must not keep accepting writes for data another region now owns.

### Defend it

> "Within a region we're multi-AZ, which covers the common failures. For region loss, an active-passive setup with async database replication gives an RTO of minutes and an RPO of seconds, which matches the business tolerance. I wouldn't go active-active unless we needed low write latency globally, because that forces either conflict resolution or a globally consistent database with cross-region write latency."

### Common mistakes

- Proposing active-active without addressing write conflicts.
- Forgetting data residency laws (EU data staying in the EU).
- Never testing failover.
- Synchronous cross-region calls in the request path.

---

## 32. Deployments, migrations and evolving a system

### Why it matters

Systems change continuously. Most outages are caused by changes, so seniors design for safe change: deploys, schema migrations and backward compatibility.

### Deployment strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| Rolling | Replace instances a few at a time | Simple, no extra capacity | Old and new versions run side by side |
| Blue-green | Switch traffic from the old environment to a full new one | Instant rollback | Double capacity during the switch |
| **Canary** | Send a small percentage of traffic to the new version, watch metrics, expand | Limits blast radius, data-driven | Needs good metrics and automation |
| Feature flags | Ship code dark, enable per user or percentage | Decouples deploy from release, instant kill switch | Flag debt; needs cleanup |

Because old and new versions coexist during a rollout, **every change must be backward compatible**, including API contracts, event schemas and database schemas.

### Zero-downtime schema changes: expand and contract

Renaming a column in one step breaks the old version still running. Instead:

1. **Expand:** add the new column (nullable), deploy code that writes both old and new.
2. **Backfill:** copy existing data in batches.
3. **Switch reads** to the new column.
4. **Contract:** stop writing the old column, then drop it in a later release.

Also: build indexes `CONCURRENTLY`, avoid long-running locks on hot tables, and make migrations small and reversible.

### Event and API evolution

- Use a schema registry (Avro or Protobuf) with compatibility rules for Kafka events.
- Only additive changes in a version; consumers ignore unknown fields.
- Version or create a new topic for breaking changes, and dual-publish during migration.

### Migrating systems (the strangler fig)

To replace a legacy system: put a facade in front, move one capability at a time to the new system, shadow traffic to compare results, then cut over and retire the old path.

### Defend it

> "Deploys are canaried: 5% of traffic, automatic rollback on error-rate or latency regressions, then progressive rollout. Schema changes follow expand and contract so old and new versions can run together, and risky features ship behind flags so we can turn them off without a deploy."

### Common mistakes

- Breaking schema changes in a single deploy.
- No automatic rollback criteria.
- Feature flags that are never removed.
- Changing an event schema without considering existing consumers.

---

## 33. Cost and capacity planning

### Why it matters

At senior level, cost is a design dimension. Two designs that both meet the SLOs can differ in cost by 10 times. Interviewers like candidates who notice that.

### Where the money goes

- **Compute:** over-provisioning for peaks, idle headroom for low latency.
- **Storage:** database storage is several times more expensive per GB than object storage, and every replica, standby and backup multiplies it.
- **Data transfer:** egress to the internet and cross-region traffic are often the surprise bill. CDN-to-origin traffic from S3 is cheaper or free.
- **Managed services:** convenient, but per-request pricing (serverless, DynamoDB on-demand) can be expensive at a steady high volume.

### Levers

- Cache and CDN to cut compute and egress.
- Storage tiering and lifecycle rules for blobs.
- Compression for text, logs and events.
- Autoscaling and spot or preemptible instances for batch and stateless work.
- Right-size retention: logs, metrics and Kafka topics don't need to be kept forever.
- Choose the cheaper consistency or durability level where the data allows it.

### Capacity planning

1. Measure the current load and resource use per request.
2. Forecast growth (organic, launches, seasonal peaks).
3. Load-test to find the real limit of each component and the first bottleneck.
4. Keep headroom (e.g. run at 50 to 60% at peak) and plan the next scaling step before you need it.

### Defend it

> "Storing 36 PB a year of originals in the hot tier is the biggest cost, so originals move to infrequent-access storage after 30 days and to archive after a year, while the resized versions stay hot. Serving through the CDN cuts egress and origin load. Compute is stateless and autoscaled, and batch processing runs on spot instances."

### Common mistakes

- Never mentioning cost.
- Ignoring egress and cross-region transfer.
- Keeping all data in the most expensive tier forever.

---

# Part 5: Putting It Together

## 34. The HLD checklist and the pushback bank

### The checklist

Before you say "that's my design", check:

- [ ] Every functional requirement has a path through the diagram
- [ ] NFRs are quantified and stated per operation
- [ ] Estimates were used to justify at least one decision
- [ ] Reads: cache or CDN where read-heavy, with an invalidation strategy
- [ ] Writes: the bottleneck is identified (one primary, sharding, or a queue)
- [ ] Data: each store is justified by its access pattern; blobs in object storage
- [ ] Consistency: strong where stale data causes harm, eventual elsewhere, read-your-writes where users notice
- [ ] Failure: what happens when each component, AZ or dependency fails
- [ ] Retries are safe: idempotency keys and idempotent consumers
- [ ] Hot keys and contention are addressed
- [ ] Observability: how you'd know it's broken
- [ ] Security: authN/Z, data protection
- [ ] Evolution: what changes at 10x, and what you'd do first

### The pushback bank

| Interviewer says | A strong answer covers |
|---|---|
| "Why not just use a single database?" | Show the numbers. If they fit one primary plus replicas, agree; otherwise name the specific limit (writes, storage) |
| "What if Redis goes down?" | Redis isn't the source of truth; requests fall back to the database with load shedding to protect it; Redis is replicated with failover |
| "What if this service is slow?" | Timeouts, circuit breaker, bulkhead, fallback; async if possible |
| "How do you avoid double charges?" | Idempotency keys end to end, including with the payment provider; idempotent consumers |
| "What happens at 10x traffic?" | Name the first bottleneck from your estimates and the next scaling step for it |
| "How do you keep the search index consistent?" | CDC or outbox, eventual consistency, rebuildable index |
| "What about a celebrity / hot key?" | Caching layers, key replication, hybrid fan-out, sharded counters |
| "Why Kafka instead of SQS?" | Replay, multiple consumer groups, ordering per key; or concede SQS is simpler if those aren't needed |
| "How do you deploy this safely?" | Canary with automatic rollback, expand-and-contract migrations, feature flags |
| "Isn't this over-engineered?" | Tie each component to a requirement or a number; remove what you can't justify |

### The golden rule

Every component in your diagram should be able to answer three questions:

1. **Which requirement does it serve?**
2. **What does it cost** (latency, money, complexity, consistency)?
3. **What happens when it fails?**

If you can answer those for every box, you can defend your design.

Next: [DEEP_DIVE.md](DEEP_DIVE.md), the internals and classic designs.
