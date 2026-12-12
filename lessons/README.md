# System Design for Senior Engineers: The Course

> [← Back to the repository README](../README.md)

This course has 35 HLD lessons, 13 internals deep dives and 12 classic designs. It starts with how a senior system design interview runs and ends with full walkthroughs of the problems that come up most.

Most system design material teaches you to name components. This course is built around the three questions a senior interviewer always asks next: **why?**, **what does it cost?**, and **what happens when it fails?**

---

## How to use this course

Each part is a folder, and each lesson is one file. Open a part folder to see its lessons, or follow the **Next** link at the bottom of every lesson.

Lessons in Parts 0 to 5 are built from these sections. The core lessons (caching, replication, sharding, queues, resilience and so on) include all of them:

- **What you'll learn**: the takeaways, up front
- **Why it matters**: the problem the concept solves
- **The concept**: explanation, diagrams and the mechanics underneath
- **Worked example**: the concept applied to a concrete system with numbers
- **Trade-offs**: what you gain and what you pay
- **In Spring Boot**: a snippet, for the important concepts
- **Failure modes**: what breaks, how you'd notice, and how you'd mitigate it
- **At scale**: what changes at 10x and 100x
- **The follow-up ladder**: the "why?" questions an interviewer asks next, three or four levels deep, with answers
- **Defend it**: a short answer to say out loud in the interview
- **Common mistakes**: the ones that cost candidates the round
- **Check yourself**: questions with hidden answers. Answer first, then click
- **Recap**

Part 6 (internals) lessons go one level down and end with **what it means for your design**, a follow-up ladder and a quiz. Part 7 (classic designs) follows the interview framework: requirements, estimates, API, data model, architecture diagrams, the deep dives, failure scenarios, scaling to 10x and the interviewer's follow-ups.

The snippets target Java 21+ and Spring Boot 3/4 with common libraries (Spring Data JPA, Spring Kafka, Spring Cloud Gateway, Resilience4j, AWS SDK v2, Micrometer). They show the shape of an implementation, not a finished library.

---

## The path

```mermaid
flowchart LR
    P0["Part 0<br/>The Interview"]
    P1["Part 1<br/>Foundations"]
    P2["Part 2<br/>Building Blocks"]
    P3["Part 3<br/>Scale and Reliability Patterns"]
    P4["Part 4<br/>Running It in Production"]
    P5["Part 5<br/>Putting It Together"]
    P6["Part 6<br/>Internals"]
    P7["Part 7<br/>Classic Designs"]
    P0 --> P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7
```

---

## [Part 0: The Interview](part-0-the-interview/README.md)

How a senior system design interview runs, and what makes an answer senior.

| # | Lesson |
|---|---|
| 0 | [The senior system design interview](part-0-the-interview/00-the-senior-interview.md) |

## [Part 1: Foundations](part-1-foundations/README.md)

The vocabulary and maths behind every non-functional requirement.

| # | Lesson |
|---|---|
| 1 | [Latency, throughput and percentiles](part-1-foundations/01-latency-and-percentiles.md) |
| 2 | [Availability, SLIs, SLOs and error budgets](part-1-foundations/02-availability-and-slos.md) |
| 3 | [Back-of-the-envelope estimation](part-1-foundations/03-estimation.md) |
| 4 | [CAP and PACELC](part-1-foundations/04-cap-and-pacelc.md) |
| 5 | [Consistency models](part-1-foundations/05-consistency-models.md) |
| 6 | [Durability, RPO and RTO](part-1-foundations/06-durability-rpo-rto.md) |

## [Part 2: Building Blocks](part-2-building-blocks/README.md)

The components every design is assembled from, and when to use each.

| # | Lesson |
|---|---|
| 7 | [Networking essentials](part-2-building-blocks/07-networking.md) |
| 8 | [Load balancers](part-2-building-blocks/08-load-balancers.md) |
| 9 | [API gateways and reverse proxies](part-2-building-blocks/09-api-gateways.md) |
| 10 | [API design](part-2-building-blocks/10-api-design.md) |
| 11 | [Real-time communication](part-2-building-blocks/11-real-time-communication.md) |
| 12 | [CDNs](part-2-building-blocks/12-cdns.md) |
| 13 | [Caching](part-2-building-blocks/13-caching.md) |
| 14 | [Choosing and modelling a database](part-2-building-blocks/14-choosing-a-database.md) |
| 15 | [Indexes](part-2-building-blocks/15-indexes.md) |
| 16 | [Replication](part-2-building-blocks/16-replication.md) |
| 17 | [Partitioning and sharding](part-2-building-blocks/17-partitioning-and-sharding.md) |
| 18 | [Object storage](part-2-building-blocks/18-object-storage.md) |
| 19 | [Queues and event streaming](part-2-building-blocks/19-queues-and-streaming.md) |
| 20 | [Search, time-series and other specialised stores](part-2-building-blocks/20-specialised-stores.md) |

## [Part 3: Scale and Reliability Patterns](part-3-scale-and-reliability/README.md)

How systems keep working under load, contention and failure.

| # | Lesson |
|---|---|
| 21 | [Stateless services and horizontal scaling](part-3-scale-and-reliability/21-stateless-and-horizontal-scaling.md) |
| 22 | [Resilience: timeouts, retries, circuit breakers, bulkheads](part-3-scale-and-reliability/22-resilience-patterns.md) |
| 23 | [Backpressure and load shedding](part-3-scale-and-reliability/23-backpressure-and-load-shedding.md) |
| 24 | [Rate limiting](part-3-scale-and-reliability/24-rate-limiting.md) |
| 25 | [Concurrency control and contention](part-3-scale-and-reliability/25-concurrency-control.md) |
| 26 | [Transactions across services: 2PC, sagas and the outbox](part-3-scale-and-reliability/26-distributed-transactions.md) |
| 27 | [Idempotency and delivery semantics](part-3-scale-and-reliability/27-idempotency.md) |
| 28 | [Unique ID generation](part-3-scale-and-reliability/28-unique-ids.md) |

## [Part 4: Running It in Production](part-4-production/README.md)

Observability, security, multi-region, safe change and cost.

| # | Lesson |
|---|---|
| 29 | [Observability](part-4-production/29-observability.md) |
| 30 | [Security](part-4-production/30-security.md) |
| 31 | [Multi-region and disaster recovery](part-4-production/31-multi-region-and-dr.md) |
| 32 | [Deployments, migrations and evolving a system](part-4-production/32-deployments-and-migrations.md) |
| 33 | [Cost and capacity planning](part-4-production/33-cost-and-capacity.md) |

## [Part 5: Putting It Together](part-5-putting-it-together/README.md)

A pre-submit checklist and answers to the most common pushbacks.

| # | Lesson |
|---|---|
| 34 | [The HLD checklist and the pushback bank](part-5-putting-it-together/34-checklist-and-pushbacks.md) |

## [Part 6: Internals](part-6-internals/README.md)

One level down: how the building blocks actually work, so you can answer "why?" three times in a row.

| # | Lesson |
|---|---|
| A1 | [Storage engines: B-trees vs LSM trees](part-6-internals/a01-storage-engines.md) |
| A2 | [Transactions, isolation levels and MVCC](part-6-internals/a02-transactions-and-mvcc.md) |
| A3 | [Replication internals and failover](part-6-internals/a03-replication-internals.md) |
| A4 | [Consensus and Raft](part-6-internals/a04-consensus-and-raft.md) |
| A5 | [Quorums and leaderless replication](part-6-internals/a05-quorums-and-leaderless.md) |
| A6 | [Consistent hashing and rebalancing](part-6-internals/a06-consistent-hashing.md) |
| A7 | [Kafka internals](part-6-internals/a07-kafka-internals.md) |
| A8 | [Redis internals](part-6-internals/a08-redis-internals.md) |
| A9 | [Time, clocks and ordering](part-6-internals/a09-time-and-clocks.md) |
| A10 | [Conflict resolution and CRDTs](part-6-internals/a10-crdts.md) |
| A11 | [Probabilistic data structures](part-6-internals/a11-probabilistic-structures.md) |
| A12 | [Geospatial indexing](part-6-internals/a12-geospatial-indexing.md) |
| A13 | [Search internals](part-6-internals/a13-search-internals.md) |

## [Part 7: Classic Designs](part-7-classic-designs/README.md)

Full walkthroughs of the problems that come up most, focused on the deep dives that make each one hard.

| # | Lesson |
|---|---|
| B1 | [URL shortener and Pastebin](part-7-classic-designs/b01-url-shortener-and-pastebin.md) |
| B2 | [Distributed rate limiter](part-7-classic-designs/b02-rate-limiter.md) |
| B3 | [News feed](part-7-classic-designs/b03-news-feed.md) |
| B4 | [Chat and messaging](part-7-classic-designs/b04-chat.md) |
| B5 | [Notification system](part-7-classic-designs/b05-notifications.md) |
| B6 | [Ticket booking](part-7-classic-designs/b06-ticket-booking.md) |
| B7 | [Payment system](part-7-classic-designs/b07-payments.md) |
| B8 | [Image and video upload and delivery](part-7-classic-designs/b08-image-and-video-upload.md) |
| B9 | [Search autocomplete](part-7-classic-designs/b09-autocomplete.md) |
| B10 | [Top-K and trending](part-7-classic-designs/b10-top-k-and-trending.md) |
| B11 | [Distributed job scheduler](part-7-classic-designs/b11-job-scheduler.md) |
| B12 | [Ride sharing and proximity search](part-7-classic-designs/b12-ride-sharing.md) |

---

**Start here: [Lesson 0, The senior system design interview](part-0-the-interview/00-the-senior-interview.md)**
