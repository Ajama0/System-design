<div align="center">

# System Design for Senior Engineers

### From requirements to deep dives: every concept you need to design, and defend, a distributed system

**35 HLD lessons · 13 internals deep dives · 12 classic designs · Spring Boot snippets for the concepts that matter**

[![Level](https://img.shields.io/badge/level-senior-f0196a?style=for-the-badge)](lessons/README.md)
[![Java](https://img.shields.io/badge/Java-21%2B-12121f?style=for-the-badge&logo=openjdk&logoColor=white)](#how-to-use-this-course)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3%2F4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](#how-to-use-this-course)
[![Designs](https://img.shields.io/badge/classic_designs-12-12121f?style=for-the-badge)](lessons/part-7-classic-designs/README.md)

[**Start the course →**](lessons/README.md) &nbsp;·&nbsp; [Internals](lessons/part-6-internals/README.md) &nbsp;·&nbsp; [Classic designs](lessons/part-7-classic-designs/README.md) &nbsp;·&nbsp; [The interview framework](lessons/part-0-the-interview/00-the-senior-interview.md) &nbsp;·&nbsp; [Pushback bank](lessons/part-5-putting-it-together/34-checklist-and-pushbacks.md)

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
The [internals lessons](lessons/part-6-internals/README.md) go one level down: WAL replication, Raft, MVCC, Kafka's ISR, consistent hashing. That's where you answer the second and third "why".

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
    P0["Part 0<br/>The interview"] --> P1["Part 1<br/>Foundations"]
    P1 --> P2["Part 2<br/>Building blocks"]
    P2 --> P3["Part 3<br/>Scale and reliability"]
    P3 --> P4["Part 4<br/>Production"]
    P4 --> P5["Part 5<br/>Checklist"]
    P5 --> DA["Part 6<br/>Internals"]
    DA --> DB["Part 7<br/>Classic designs"]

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

1. **Open the [`lessons`](lessons/README.md) folder and work through Parts 0 to 5 in order.** Each part is a folder and each lesson is one file, with Previous and Next links so you can move straight through.
2. **Answer the "Check yourself" questions before revealing the answers.** If you can't explain it out loud, you can't defend it in an interview.
3. **Say the "Defend it" answers out loud**, then rephrase them in your own words for a different system.
4. **Move on to [Part 6, Internals](lessons/part-6-internals/README.md) and [Part 7, Classic designs](lessons/part-7-classic-designs/README.md).** Use Part 6 when you want to understand *why* something behaves the way it does. Use Part 7 to practise: attempt each design yourself, timed, before reading it.

Lessons in Parts 0 to 5 are built from these sections, and the core lessons include all of them:

| Section | What it gives you |
|---|---|
| **What you'll learn** | The takeaways, up front |
| **Why it matters** | The problem the concept solves |
| **The concept** | The explanation, diagrams and mechanics |
| **Worked example** | The concept applied to a real system with numbers |
| **Trade-offs** | What you gain and what you pay |
| **In Spring Boot** | A snippet for the important concepts |
| **Failure modes** | What breaks, how you notice, how you mitigate |
| **At scale** | What changes at 10x and 100x |
| **The follow-up ladder** | The interviewer's next three or four "why?" questions, answered |
| **Defend it** | A short answer to say out loud |
| **Common mistakes** | What costs candidates the round |
| **Check yourself** | Questions with hidden answers |
| **Recap** | The lesson in a few bullets |

The internals lessons (Part 6) and classic designs (Part 7) follow the same spirit: mechanisms first, then failure scenarios, scaling and follow-up questions.

The snippets target Java 21+ and Spring Boot 3/4 with common libraries (Spring Data JPA, Spring Kafka, Spring Cloud Gateway, Resilience4j, AWS SDK v2, Micrometer). They're illustrative, showing the shape of an implementation rather than a finished library.

---

## Repository layout

```text
lessons/
├── README.md                          ← course index: every lesson in one table
├── part-0-the-interview/              ← each part is a folder with its own README
├── part-1-foundations/
├── part-2-building-blocks/
├── part-3-scale-and-reliability/
├── part-4-production/
├── part-5-putting-it-together/
├── part-6-internals/                  ← a01 to a13
└── part-7-classic-designs/            ← b01 to b12
```

---

## Contents

<details open>
<summary><b>Part 0 · The interview</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 0 | [The senior system design interview](lessons/part-0-the-interview/00-the-senior-interview.md) | The framework, timing, the NFR checklist, what makes an answer senior |

</details>

<details open>
<summary><b>Part 1 · Foundations</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 1 | [Latency, throughput and percentiles](lessons/part-1-foundations/01-latency-and-percentiles.md) | Little's Law, tail latency, latency budgets, numbers to know |
| 2 | [Availability, SLIs, SLOs and error budgets](lessons/part-1-foundations/02-availability-and-slos.md) | The nines, dependency maths, choosing targets per journey |
| 3 | [Back-of-the-envelope estimation](lessons/part-1-foundations/03-estimation.md) | The four numbers that matter and the decision each one drives |
| 4 | [CAP and PACELC](lessons/part-1-foundations/04-cap-and-pacelc.md) | CP vs AP per operation, the latency vs consistency trade-off |
| 5 | [Consistency models](lessons/part-1-foundations/05-consistency-models.md) | Linearizable to eventual, read-your-writes, monotonic reads |
| 6 | [Durability, RPO and RTO](lessons/part-1-foundations/06-durability-rpo-rto.md) | Layers of protection, what replication can't save you from |

</details>

<details>
<summary><b>Part 2 · Building blocks</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 7 | [Networking essentials](lessons/part-2-building-blocks/07-networking.md) | DNS, TCP/UDP, HTTP/2 and 3, TLS termination |
| 8 | [Load balancers](lessons/part-2-building-blocks/08-load-balancers.md) | L4 vs L7, algorithms, liveness vs readiness |
| 9 | [API gateways and reverse proxies](lessons/part-2-building-blocks/09-api-gateways.md) | Cross-cutting concerns, BFF, service mesh |
| 10 | [API design](lessons/part-2-building-blocks/10-api-design.md) | REST semantics, cursor pagination, idempotency, gRPC vs GraphQL |
| 11 | [Real-time communication](lessons/part-2-building-blocks/11-real-time-communication.md) | Polling, SSE, WebSockets, webhooks, scaling connections |
| 12 | [CDNs](lessons/part-2-building-blocks/12-cdns.md) | Edge caching, cache keys, immutable assets |
| 13 | [Caching](lessons/part-2-building-blocks/13-caching.md) | Cache-aside and friends, stampedes, hot keys, invalidation |
| 14 | [Choosing and modelling a database](lessons/part-2-building-blocks/14-choosing-a-database.md) | SQL vs NoSQL from access patterns |
| 15 | [Indexes](lessons/part-2-building-blocks/15-indexes.md) | Composite, covering, partial indexes and why they're ignored |
| 16 | [Replication](lessons/part-2-building-blocks/16-replication.md) | Single, multi-leader, leaderless; sync vs async; failover |
| 17 | [Partitioning and sharding](lessons/part-2-building-blocks/17-partitioning-and-sharding.md) | Shard keys, strategies, when to shard |
| 18 | [Object storage](lessons/part-2-building-blocks/18-object-storage.md) | Presigned and multipart uploads, lifecycle tiers |
| 19 | [Queues and event streaming](lessons/part-2-building-blocks/19-queues-and-streaming.md) | Queue vs log, Kafka partitions, delivery semantics, DLQs |
| 20 | [Search, time-series and other specialised stores](lessons/part-2-building-blocks/20-specialised-stores.md) | Inverted indexes, CDC-fed indexes, picking the right store |

</details>

<details>
<summary><b>Part 3 · Scale and reliability patterns</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 21 | [Stateless services and horizontal scaling](lessons/part-3-scale-and-reliability/21-stateless-and-horizontal-scaling.md) | Externalising state, autoscaling signals |
| 22 | [Resilience: timeouts, retries, circuit breakers, bulkheads](lessons/part-3-scale-and-reliability/22-resilience-patterns.md) | Stopping cascading failures |
| 23 | [Backpressure and load shedding](lessons/part-3-scale-and-reliability/23-backpressure-and-load-shedding.md) | Bounded queues, lag, shedding by priority |
| 24 | [Rate limiting](lessons/part-3-scale-and-reliability/24-rate-limiting.md) | Token bucket and friends, distributed limits, fail open vs closed |
| 25 | [Concurrency control and contention](lessons/part-3-scale-and-reliability/25-concurrency-control.md) | Atomic updates, optimistic and pessimistic locks, fencing |
| 26 | [Transactions across services: 2PC, sagas and the outbox](lessons/part-3-scale-and-reliability/26-distributed-transactions.md) | Compensations, the dual-write problem |
| 27 | [Idempotency and delivery semantics](lessons/part-3-scale-and-reliability/27-idempotency.md) | Idempotency keys, deduplicating consumers |
| 28 | [Unique ID generation](lessons/part-3-scale-and-reliability/28-unique-ids.md) | UUID v7, Snowflake, ranges, short codes |

</details>

<details>
<summary><b>Part 4 · Running it in production</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 29 | [Observability](lessons/part-4-production/29-observability.md) | RED/USE, SLO burn-rate alerts, tracing across queues |
| 30 | [Security](lessons/part-4-production/30-security.md) | OAuth2/OIDC, object-level authorisation, data protection |
| 31 | [Multi-region and disaster recovery](lessons/part-4-production/31-multi-region-and-dr.md) | Active-passive vs active-active, the data problem |
| 32 | [Deployments, migrations and evolving a system](lessons/part-4-production/32-deployments-and-migrations.md) | Canaries, expand and contract, strangler fig |
| 33 | [Cost and capacity planning](lessons/part-4-production/33-cost-and-capacity.md) | Where the money goes and the levers |

</details>

<details>
<summary><b>Part 5 · Putting it together</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| 34 | [The HLD checklist and the pushback bank](lessons/part-5-putting-it-together/34-checklist-and-pushbacks.md) | A pre-submit checklist and answers to common pushbacks |

</details>

<details>
<summary><b>Part 6 · Internals</b></summary>

| # | Lesson | You'll learn |
|:-:|---|---|
| A1 | [Storage engines: B-trees vs LSM trees](lessons/part-6-internals/a01-storage-engines.md) | Why some stores are write-optimised |
| A2 | [Transactions, isolation levels and MVCC](lessons/part-6-internals/a02-transactions-and-mvcc.md) | Lost updates, write skew, what each level allows |
| A3 | [Replication internals and failover](lessons/part-6-internals/a03-replication-internals.md) | WAL streaming, lost writes, split brain, fencing |
| A4 | [Consensus and Raft](lessons/part-6-internals/a04-consensus-and-raft.md) | Elections, log replication, majority quorums |
| A5 | [Quorums and leaderless replication](lessons/part-6-internals/a05-quorums-and-leaderless.md) | N/W/R, read repair, hinted handoff |
| A6 | [Consistent hashing and rebalancing](lessons/part-6-internals/a06-consistent-hashing.md) | Rings, virtual nodes, logical shards, moving data live |
| A7 | [Kafka internals](lessons/part-6-internals/a07-kafka-internals.md) | ISR, idempotent producers, rebalancing, exactly-once |
| A8 | [Redis internals](lessons/part-6-internals/a08-redis-internals.md) | Single-threaded atomicity, persistence, cluster slots, locks |
| A9 | [Time, clocks and ordering](lessons/part-6-internals/a09-time-and-clocks.md) | Clock skew, Lamport and vector clocks, HLC |
| A10 | [Conflict resolution and CRDTs](lessons/part-6-internals/a10-crdts.md) | LWW, siblings, CRDT counters and sets |
| A11 | [Probabilistic data structures](lessons/part-6-internals/a11-probabilistic-structures.md) | Bloom filters, Count-Min Sketch, HyperLogLog |
| A12 | [Geospatial indexing](lessons/part-6-internals/a12-geospatial-indexing.md) | Geohash, quadtrees, S2/H3, moving points |
| A13 | [Search internals](lessons/part-6-internals/a13-search-internals.md) | Inverted indexes, BM25, scaling search |

</details>

<details>
<summary><b>Part 7 · Classic designs</b></summary>

| # | Design | The hard parts |
|:-:|---|---|
| B1 | [URL shortener and Pastebin](lessons/part-7-classic-designs/b01-url-shortener-and-pastebin.md) | Key generation, 301 vs 302, two-store writes, expiry |
| B2 | [Distributed rate limiter](lessons/part-7-classic-designs/b02-rate-limiter.md) | Atomicity across gateways, hot clients, fail open |
| B3 | [News feed](lessons/part-7-classic-designs/b03-news-feed.md) | Hybrid fan-out, the celebrity problem, hydration |
| B4 | [Chat and messaging](lessons/part-7-classic-designs/b04-chat.md) | Delivery guarantees, ordering, presence |
| B5 | [Notification system](lessons/part-7-classic-designs/b05-notifications.md) | Deduplication, priorities, provider limits |
| B6 | [Ticket booking](lessons/part-7-classic-designs/b06-ticket-booking.md) | No double booking, holds, waiting rooms |
| B7 | [Payment system](lessons/part-7-classic-designs/b07-payments.md) | End-to-end idempotency, unknown outcomes, ledgers |
| B8 | [Image and video upload and delivery](lessons/part-7-classic-designs/b08-image-and-video-upload.md) | Presigned multipart uploads, progressive processing |
| B9 | [Search autocomplete](lessons/part-7-classic-designs/b09-autocomplete.md) | Precomputed tries, keystroke-rate serving |
| B10 | [Top-K and trending](lessons/part-7-classic-designs/b10-top-k-and-trending.md) | Windowed stream counting, hot items |
| B11 | [Distributed job scheduler](lessons/part-7-classic-designs/b11-job-scheduler.md) | SKIP LOCKED claiming, leases, idempotent runs |
| B12 | [Ride sharing and proximity search](lessons/part-7-classic-designs/b12-ride-sharing.md) | 500k location writes/s, atomic driver assignment |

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

**Start here: [Lesson 0, the senior system design interview →](lessons/part-0-the-interview/00-the-senior-interview.md)**

</div>
