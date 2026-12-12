# Lesson 34: The HLD checklist and the pushback bank

> ← [Lesson 33, Cost and capacity planning](../part-4-production/33-cost-and-capacity.md) · [Course index](../README.md) · [Part 5: Putting It Together](./README.md) · [A1, Storage engines: B-trees vs LSM trees](../part-6-internals/a01-storage-engines.md) →

## The checklist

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

## The pushback bank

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

## The golden rule

Every component in your diagram should be able to answer three questions:

1. **Which requirement does it serve?**
2. **What does it cost** (latency, money, complexity, consistency)?
3. **What happens when it fails?**

If you can answer those for every box, you can defend your design.

Next: [Part 6, Internals](../part-6-internals/README.md), then the classic designs in Part 7.

---

## More pushbacks, with model answers

| Interviewer says | Model answer |
|---|---|
| "Why not microservices from the start?" | "Team size and domain clarity decide it. With one team, a modular monolith with clear boundaries is faster and avoids distributed transactions; I'd split out the parts with different scaling or ownership needs, like media processing, first." |
| "Why not serverless?" | "It's great for spiky, low-volume or event-driven work like thumbnail generation. For a steady, high-throughput API, cold starts, per-request pricing and connection limits to Postgres push me towards containers." |
| "Can't you just use one big Postgres?" | "Up to the numbers: 1,500 writes/s and a few TB fit, with replicas and caching for reads. I'd shard when storage growth or write volume says so, and I'd pick the shard key now." |
| "What if Kafka goes down?" | "Producers write through the outbox, so events wait safely in the database; consumers resume from committed offsets. The user-facing path doesn't depend on Kafka being up." |
| "How do you handle a 10× spike tomorrow?" | "Reads are cached and CDN-served, so they absorb it. Writes queue in Kafka. The API autoscales, and beyond capacity we shed low-priority traffic at the edge." |
| "How do you test this?" | "Contract tests between services, integration tests with Testcontainers, load tests with production-like data, and fault injection for timeouts and dependency failures." |
| "What would you do differently with more time?" | Name the real gaps: multi-region, a stronger audit trail, better hot-key handling. Honesty about limits reads as seniority. |
| "That's not how we'd do it." | "Interesting, what's the constraint I'm missing?" Then adapt if they reveal a real requirement, or explain your trade-off if it's preference. |

## Mock prompts to practise

Time yourself (45 minutes) and use the checklist above at the end:

1. Design a URL shortener with analytics.
2. Design a rate limiter for a public API.
3. Design a news feed for 200M daily users.
4. Design WhatsApp-style messaging.
5. Design a notification service (push, SMS, email).
6. Design Ticketmaster for a sell-out concert.
7. Design a payment system for a marketplace.
8. Design Instagram photo upload and delivery.
9. Design search autocomplete.
10. Design a top-K trending service.
11. Design a distributed job scheduler.
12. Design Uber's driver matching.
13. Design a distributed cache.
14. Design a metrics and logging pipeline.
15. Design Google Docs-style collaborative editing.
16. Design a hotel booking system.
17. Design a web crawler.
18. Design YouTube view counting.

The first twelve have walkthroughs in [Part 7](../part-7-classic-designs/README.md). For the rest, apply the same framework and compare your design against the lessons it draws on (caching, sharding, CRDTs, stream processing).

## Self-assessment rubric

Score yourself 1 to 4 after each mock:

| Dimension | 1 | 4 |
|---|---|---|
| Scoping | Jumped into boxes | Prioritised FRs, quantified NFRs per operation, stated out-of-scope |
| Estimation | None or unused | Few numbers, each driving a decision |
| Design | Missing paths | Every FR has a clear path; simple first |
| Depth | Named technologies | Explained mechanisms on the two hardest problems |
| Trade-offs | Only when asked | Unprompted, with costs and alternatives |
| Failure | Happy path only | Covered node, AZ, dependency failure and degradation |
| Communication | Disorganised | Signposted, checked in, handled pushback calmly |

A consistent 3 or 4 across the board is a senior performance.

---

## Recap

- Before finishing, run the checklist: every FR has a path, every NFR a mechanism, every box a reason, a cost and a failure story.
- Answer pushback with numbers and mechanisms; concede when the interviewer reveals a real constraint.
- Practise timed mocks, then score yourself honestly against the rubric.

---

**Next: [A1, Storage engines: B-trees vs LSM trees](../part-6-internals/a01-storage-engines.md)**
