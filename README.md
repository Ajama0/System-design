<div align="center">

# System Design for Senior Engineers

### From requirements to deep dives: every concept you need to design, and defend, a distributed system

**35 HLD lessons · 13 internals deep dives · 12 classic designs · Spring Boot snippets for the concepts that matter**

[![Level](https://img.shields.io/badge/level-senior-f0196a?style=for-the-badge)](HLD.md)
[![Java](https://img.shields.io/badge/Java-21%2B-12121f?style=for-the-badge&logo=openjdk&logoColor=white)](#how-to-use-this-course)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3%2F4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](#how-to-use-this-course)
[![Designs](https://img.shields.io/badge/classic_designs-12-12121f?style=for-the-badge)](DEEP_DIVE.md#part-b-classic-designs)

[**Start with HLD →**](HLD.md) &nbsp;·&nbsp; [Deep dives](DEEP_DIVE.md) &nbsp;·&nbsp; [The interview framework](HLD.md#0-the-senior-system-design-interview) &nbsp;·&nbsp; [Pushback bank](HLD.md#34-the-hld-checklist-and-the-pushback-bank)

</div>

---

## Why this course

Most system design material teaches you to name components: "add a cache, add a queue, shard the database". That's enough to draw a diagram. It's not enough to pass a senior interview, where the interviewer's next question is always **"why?"**, then **"what does it cost?"**, then **"what happens when it fails?"**

This course is built around those three questions. Every concept comes with the trade-offs, the failure modes, and a short answer you can say out loud to defend it.

```text
Mid-level:  "We'll put Redis in front of the database."
Senior:     "Reads outnumber writes 100 to 1, so cache-aside in Redis with delete-on-write after
             commit takes ~90% of reads off the primary. Redis isn't the source of truth, so if
             it fails we fall back to replicas with load shedding. Hot keys get an in-process
             layer, and rebuilds are single-flight to avoid stampedes."
```

<table>
<tr>
<td width="33%" valign="top">

### Defend, don't recite
Every lesson ends with a **"Defend it"** answer: the two or three sentences that show you understand the trade-off, not just the term.

</td>
<td width="33%" valign="top">

### Mechanisms, not buzzwords
The [deep dives](DEEP_DIVE.md) go one level down: WAL replication, Raft, MVCC, Kafka's ISR, consistent hashing. That's where you answer the second and third "why".

</td>
<td width="33%" valign="top">

### See it in code
The important concepts include a **Spring Boot snippet**: cache-aside, read/write routing, idempotency keys, the outbox, Resilience4j, Kafka, rate limiting, presigned uploads.

</td>
</tr>
</table>

---

## The path

```mermaid
flowchart LR
    P0["HLD Part 0<br/>The interview"] --> P1["HLD Part 1<br/>Foundations"]
    P1 --> P2["HLD Part 2<br/>Building blocks"]
    P2 --> P3["HLD Part 3<br/>Scale and reliability"]
    P3 --> P4["HLD Part 4<br/>Production"]
    P4 --> P5["HLD Part 5<br/>Checklist"]
    P5 --> DA["Deep Dive A<br/>Internals"]
    DA --> DB["Deep Dive B<br/>Classic designs"]

    style P0 fill:#12121f,stroke:#f0196a,color:#fff
    style P1 fill:#12121f,stroke:#f0196a,color:#fff
    style P2 fill:#12121f,stroke:#f0196a,color:#fff
    style P3 fill:#12121f,stroke:#f0196a,color:#fff
    style P4 fill:#12121f,stroke:#f0196a,color:#fff
    style P5 fill:#12121f,stroke:#f0196a,color:#fff
    style DA fill:#12121f,stroke:#f0196a,color:#fff
    style DB fill:#f0196a,stroke:#f0196a,color:#fff
```

---

## How to use this course

1. **Read [HLD.md](HLD.md) in order.** Each lesson builds on the previous ones.
2. **Answer the "Check yourself" questions before revealing the answers.** If you can't explain it out loud, you can't defend it in an interview.
3. **Say the "Defend it" answers out loud**, then rephrase them in your own words for a different system.
4. **Move to [DEEP_DIVE.md](DEEP_DIVE.md).** Use Part A when you want to understand *why* something behaves the way it does. Use Part B to practise: attempt each design yourself, timed, before reading it.

Each HLD lesson has the same shape:

| Section | What it gives you |
|---|---|
| **Why it matters** | The problem the concept solves |
| **The concept** | The explanation, with diagrams |
| **Trade-offs** | What you gain and what you pay |
| **In Spring Boot** | A small snippet for the important concepts |
| **Defend it** | A short answer to say out loud |
| **Common mistakes** | What costs candidates the round |
| **Check yourself** | Questions with hidden answers |

The snippets target Java 21+ and Spring Boot 3/4 with common libraries (Spring Data JPA, Spring Kafka, Spring Cloud Gateway, Resilience4j, AWS SDK v2, Micrometer). They're illustrative, showing the shape of an implementation rather than a finished library.

---

## Contents

<details open>
<summary><b>HLD Part 0 · The interview</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 0 | [The senior system design interview](HLD.md#0-the-senior-system-design-interview) | The framework, timing, the NFR checklist, what makes an answer senior |

</details>

<details open>
<summary><b>HLD Part 1 · Foundations</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 1 | [Latency, throughput and percentiles](HLD.md#1-latency-throughput-and-percentiles) | Little's Law, tail latency, latency budgets, numbers to know |
| 2 | [Availability, SLIs, SLOs and error budgets](HLD.md#2-availability-slis-slos-and-error-budgets) | The nines, dependency maths, choosing targets per journey |
| 3 | [Back-of-the-envelope estimation](HLD.md#3-back-of-the-envelope-estimation) | The four numbers that matter and the decision each one drives |
| 4 | [CAP and PACELC](HLD.md#4-cap-and-pacelc) | CP vs AP per operation, the latency vs consistency trade-off |
| 5 | [Consistency models](HLD.md#5-consistency-models) | Linearizable to eventual, read-your-writes, monotonic reads |
| 6 | [Durability, RPO and RTO](HLD.md#6-durability-rpo-and-rto) | Layers of protection, what replication can't save you from |

</details>

<details>
<summary><b>HLD Part 2 · Building blocks</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 7 | [Networking essentials](HLD.md#7-networking-essentials) | DNS, TCP/UDP, HTTP/2 and 3, TLS termination |
| 8 | [Load balancers](HLD.md#8-load-balancers) | L4 vs L7, algorithms, liveness vs readiness |
| 9 | [API gateways and reverse proxies](HLD.md#9-api-gateways-and-reverse-proxies) | Cross-cutting concerns, BFF, service mesh |
| 10 | [API design](HLD.md#10-api-design) | REST semantics, cursor pagination, idempotency, gRPC vs GraphQL |
| 11 | [Real-time communication](HLD.md#11-real-time-communication) | Polling, SSE, WebSockets, webhooks, scaling connections |
| 12 | [CDNs](HLD.md#12-cdns) | Edge caching, cache keys, immutable assets |
| 13 | [Caching](HLD.md#13-caching) | Cache-aside and friends, stampedes, hot keys, invalidation |
| 14 | [Choosing and modelling a database](HLD.md#14-choosing-and-modelling-a-database) | SQL vs NoSQL from access patterns |
| 15 | [Indexes](HLD.md#15-indexes) | Composite, covering, partial indexes and why they're ignored |
| 16 | [Replication](HLD.md#16-replication) | Single, multi-leader, leaderless; sync vs async; failover |
| 17 | [Partitioning and sharding](HLD.md#17-partitioning-and-sharding) | Shard keys, strategies, when to shard |
| 18 | [Object storage](HLD.md#18-object-storage) | Presigned and multipart uploads, lifecycle tiers |
| 19 | [Queues and event streaming](HLD.md#19-queues-and-event-streaming) | Queue vs log, Kafka partitions, delivery semantics, DLQs |
| 20 | [Search, time-series and other specialised stores](HLD.md#20-search-time-series-and-other-specialised-stores) | Inverted indexes, CDC-fed indexes, picking the right store |

</details>

<details>
<summary><b>HLD Part 3 · Scale and reliability patterns</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 21 | [Stateless services and horizontal scaling](HLD.md#21-stateless-services-and-horizontal-scaling) | Externalising state, autoscaling signals |
| 22 | [Resilience: timeouts, retries, circuit breakers, bulkheads](HLD.md#22-resilience-timeouts-retries-circuit-breakers-bulkheads) | Stopping cascading failures |
| 23 | [Backpressure and load shedding](HLD.md#23-backpressure-and-load-shedding) | Bounded queues, lag, shedding by priority |
| 24 | [Rate limiting](HLD.md#24-rate-limiting) | Token bucket and friends, distributed limits, fail open vs closed |
| 25 | [Concurrency control and contention](HLD.md#25-concurrency-control-and-contention) | Atomic updates, optimistic and pessimistic locks, fencing |
| 26 | [Transactions across services: 2PC, sagas and the outbox](HLD.md#26-transactions-across-services-2pc-sagas-and-the-outbox) | Compensations, the dual-write problem |
| 27 | [Idempotency and delivery semantics](HLD.md#27-idempotency-and-delivery-semantics) | Idempotency keys, deduplicating consumers |
| 28 | [Unique ID generation](HLD.md#28-unique-id-generation) | UUID v7, Snowflake, ranges, short codes |

</details>

<details>
<summary><b>HLD Part 4 · Running it in production</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 29 | [Observability](HLD.md#29-observability) | RED/USE, SLO burn-rate alerts, tracing across queues |
| 30 | [Security](HLD.md#30-security) | OAuth2/OIDC, object-level authorisation, data protection |
| 31 | [Multi-region and disaster recovery](HLD.md#31-multi-region-and-disaster-recovery) | Active-passive vs active-active, the data problem |
| 32 | [Deployments, migrations and evolving a system](HLD.md#32-deployments-migrations-and-evolving-a-system) | Canaries, expand and contract, strangler fig |
| 33 | [Cost and capacity planning](HLD.md#33-cost-and-capacity-planning) | Where the money goes and the levers |

</details>

<details>
<summary><b>HLD Part 5 · Putting it together</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 34 | [The HLD checklist and the pushback bank](HLD.md#34-the-hld-checklist-and-the-pushback-bank) | A pre-submit checklist and answers to common pushbacks |

</details>

<details>
<summary><b>Deep Dive Part A · Internals</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| A1 | [Storage engines: B-trees vs LSM trees](DEEP_DIVE.md#a1-storage-engines-b-trees-vs-lsm-trees) | Why some stores are write-optimised |
| A2 | [Transactions, isolation levels and MVCC](DEEP_DIVE.md#a2-transactions-isolation-levels-and-mvcc) | Lost updates, write skew, what each level allows |
| A3 | [Replication internals and failover](DEEP_DIVE.md#a3-replication-internals-and-failover) | WAL streaming, lost writes, split brain, fencing |
| A4 | [Consensus and Raft](DEEP_DIVE.md#a4-consensus-and-raft) | Elections, log replication, majority quorums |
| A5 | [Quorums and leaderless replication](DEEP_DIVE.md#a5-quorums-and-leaderless-replication) | N/W/R, read repair, hinted handoff |
| A6 | [Consistent hashing and rebalancing](DEEP_DIVE.md#a6-consistent-hashing-and-rebalancing) | Rings, virtual nodes, logical shards, moving data live |
| A7 | [Kafka internals](DEEP_DIVE.md#a7-kafka-internals) | ISR, idempotent producers, rebalancing, exactly-once |
| A8 | [Redis internals](DEEP_DIVE.md#a8-redis-internals) | Single-threaded atomicity, persistence, cluster slots, locks |
| A9 | [Time, clocks and ordering](DEEP_DIVE.md#a9-time-clocks-and-ordering) | Clock skew, Lamport and vector clocks, HLC |
| A10 | [Conflict resolution and CRDTs](DEEP_DIVE.md#a10-conflict-resolution-and-crdts) | LWW, siblings, CRDT counters and sets |
| A11 | [Probabilistic data structures](DEEP_DIVE.md#a11-probabilistic-data-structures) | Bloom filters, Count-Min Sketch, HyperLogLog |
| A12 | [Geospatial indexing](DEEP_DIVE.md#a12-geospatial-indexing) | Geohash, quadtrees, S2/H3, moving points |
| A13 | [Search internals](DEEP_DIVE.md#a13-search-internals) | Inverted indexes, BM25, scaling search |

</details>

<details>
<summary><b>Deep Dive Part B · Classic designs</b></summary>

| # | Design | The hard parts |
|:-:|---|---|
| B1 | [URL shortener and Pastebin](DEEP_DIVE.md#b1-url-shortener-and-pastebin) | Key generation, 301 vs 302, two-store writes, expiry |
| B2 | [Distributed rate limiter](DEEP_DIVE.md#b2-distributed-rate-limiter) | Atomicity across gateways, hot clients, fail open |
| B3 | [News feed](DEEP_DIVE.md#b3-news-feed) | Hybrid fan-out, the celebrity problem, hydration |
| B4 | [Chat and messaging](DEEP_DIVE.md#b4-chat-and-messaging) | Delivery guarantees, ordering, presence |
| B5 | [Notification system](DEEP_DIVE.md#b5-notification-system) | Deduplication, priorities, provider limits |
| B6 | [Ticket booking](DEEP_DIVE.md#b6-ticket-booking) | No double booking, holds, waiting rooms |
| B7 | [Payment system](DEEP_DIVE.md#b7-payment-system) | End-to-end idempotency, unknown outcomes, ledgers |
| B8 | [Image and video upload and delivery](DEEP_DIVE.md#b8-image-and-video-upload-and-delivery) | Presigned multipart uploads, progressive processing |
| B9 | [Search autocomplete](DEEP_DIVE.md#b9-search-autocomplete) | Precomputed tries, keystroke-rate serving |
| B10 | [Top-K and trending](DEEP_DIVE.md#b10-top-k-and-trending) | Windowed stream counting, hot items |
| B11 | [Distributed job scheduler](DEEP_DIVE.md#b11-distributed-job-scheduler) | SKIP LOCKED claiming, leases, idempotent runs |
| B12 | [Ride sharing and proximity search](DEEP_DIVE.md#b12-ride-sharing-and-proximity-search) | 500k location writes/s, atomic driver assignment |

</details>

---

## The one-page cheat sheet

### The framework (45 to 60 minutes)

```text
Requirements (functional, then NFRs per operation)  →  Estimates (only what changes a decision)
→  Entities  →  API  →  High-level design (functional reqs)  →  Deep dives (NFRs)  →  Wrap up
```

### The NFR checklist: CADLRS

**C**onsistency · **A**vailability · **D**urability · **L**atency · **R**ead/write ratio · **S**cale. Then domain-specific ones: security, compliance, cost, freshness.

### Numbers to know

| | |
|---|---|
| Seconds per day | ~10⁵ |
| Seconds per month | ~3 × 10⁶ |
| Same-AZ round trip | ~0.5 ms |
| Redis GET | ~1 ms |
| Indexed Postgres read | ~1 to 5 ms |
| S3 first byte | tens of ms |
| London ↔ US East | ~75 ms |
| 99.9% / 99.99% / 99.999% | ~43 min / ~4.3 min / ~26 s per month |
| One Postgres instance | a few TB comfortably |
| Metadata row (estimate) | ~1 KB |

### The scaling order

```text
Fix queries and indexes → scale up → cache and CDN → read replicas → partition and archive → shard
```

### The three questions for every box

1. Which requirement does it serve?
2. What does it cost?
3. What happens when it fails?

---

## Further reading

The lessons are built from these primary sources. Go to them when you want the full detail:

- **Designing Data-Intensive Applications** by Martin Kleppmann: the best single book on the internals
- [PostgreSQL documentation](https://www.postgresql.org/docs/current/): MVCC, isolation, replication, indexes
- [Apache Kafka documentation](https://kafka.apache.org/documentation/): design, replication, semantics
- [Redis documentation](https://redis.io/docs/latest/): data types, persistence, cluster
- [AWS Builders' Library](https://aws.amazon.com/builders-library/): timeouts, retries, backoff with jitter, load shedding
- [Google SRE book](https://sre.google/sre-book/table-of-contents/): SLOs, error budgets, overload handling
- [The Raft paper and visualisation](https://raft.github.io/)
- [Spring Boot reference](https://docs.spring.io/spring-boot/) and [Resilience4j documentation](https://resilience4j.readme.io/)
- [Microservices.io patterns](https://microservices.io/patterns/): sagas, outbox, API gateway

---

<div align="center">

**Start here: [HLD Lesson 0, the senior system design interview →](HLD.md#0-the-senior-system-design-interview)**

</div>
