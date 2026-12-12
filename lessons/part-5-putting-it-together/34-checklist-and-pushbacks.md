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

**Next: [A1, Storage engines: B-trees vs LSM trees](../part-6-internals/a01-storage-engines.md)**
