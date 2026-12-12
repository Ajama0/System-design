# B10: Top-K and trending

> ← [B9, Search autocomplete](b09-autocomplete.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B11, Distributed job scheduler](b11-job-scheduler.md) →

## Requirements

- **Functional:** most viewed videos, top hashtags or trending products over sliding windows (last 5 minutes, hour, day), globally and per region.
- **Non-functional:** ingest a very high event rate; results refreshed every few seconds to minutes; approximate counts acceptable for trending (exact needed for anything billed).

## Estimates

```
Events: 1M views/s; distinct items per hour: hundreds of millions
Exact counting of every item in memory per window is expensive → approximate and pre-aggregated
```

## High-level design

```mermaid
flowchart LR
    E["View events"] --> K["Kafka<br/>key = item_id"]
    K --> SP["Stream processors<br/>(Flink / Kafka Streams)<br/>per-partition counts"]
    SP --> MERGE["Merge top-K<br/>per window"]
    MERGE --> R["Redis sorted sets<br/>top-K per window/region"]
    API["Trending API"] --> R
    K --> BATCH["Batch job (exact)<br/>data warehouse"]
```

## Deep dive 1: counting at scale

- Partition events by item ID so each processor counts a disjoint set of items, aggregating in memory per **tumbling window** (e.g. 1 minute).
- Each processor emits its local top K per window; a merger combines them. (Local top-K merging is exact if each item lives on exactly one partition.)
- Sliding windows are built from the small tumbling buckets: "last hour" = sum of the last 60 one-minute buckets.
- For unbounded distinct items, a **Count-Min Sketch** plus a min-heap keeps memory fixed with small overcounts.

## Deep dive 2: hot items and correctness

- A viral item makes one partition hot: pre-aggregate on the producer or in a first stage keyed by `item_id + random suffix`, then combine.
- **Lambda-style split:** the streaming path gives fast approximate results; a batch job over the event log computes exact counts for reporting and billing.

## Defend it

> "View events go to Kafka keyed by item, stream processors count per item in one-minute tumbling windows, emit local top-K lists that a merger combines, and the result lands in Redis sorted sets per window and region. Sliding windows are sums of minute buckets. Hot items are pre-aggregated with a salted key, and exact counts for billing come from a separate batch job over the same log."

---

**Next: [B11, Distributed job scheduler](b11-job-scheduler.md)**
