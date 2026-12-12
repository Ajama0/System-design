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

## Exact vs approximate, worked

**Exact per-window counting:** a hash map of item → count per one-minute window per processor. With 200M distinct items per hour across 100 processors, each holds ~2M entries per window: feasible in memory (tens to hundreds of MB), as long as items are partitioned by ID so each processor owns a disjoint set.

**Approximate:** when the number of distinct items is unbounded or memory is tight, a Count-Min Sketch per window plus a min-heap of size K per processor keeps memory fixed. Heavy hitters are accurate; tail items may be overcounted.

**Trending vs top:** "most viewed" is raw counts; "trending" usually means **growth relative to a baseline** (this hour vs the same hour last week, or a z-score), otherwise permanently popular items always dominate.

```text
trend_score(item) = (count_last_hour − expected_count) / sqrt(expected_count + 1)
```

## Windowing

| Window type | Meaning | Use |
|---|---|---|
| Tumbling | Fixed, non-overlapping (each minute) | Building blocks |
| Hopping / sliding | Overlapping (last 60 min, updated every minute) | "Last hour" views, from summed tumbling buckets |
| Session | Activity separated by gaps | User sessions |

Use **event time** with watermarks so late mobile events land in the right window ([A9](../part-6-internals/a09-time-and-clocks.md)).

## Serving the results

- Write the top 100 per (window, region, category) to Redis sorted sets or a key-value store every few seconds.
- The API reads a precomputed list; it never computes on request.
- Cache at the CDN for a few seconds: everyone sees the same list.

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Stream processor restarts | Lost in-memory counts | Checkpointed state (Flink/Kafka Streams changelogs); replay from Kafka offsets |
| Late events | Wrong window | Watermarks with allowed lateness |
| Viral item hot partition | One processor overloaded | Two-stage aggregation with salted keys |
| Bots inflate counts | Manipulated trending | Filter by bot signals, count distinct users (HyperLogLog) instead of raw events |
| Exact numbers needed later | Approximations disputed | Batch recomputation from the raw log |

## Interviewer follow-ups

1. **"Why not count in a database?"** → A million increments per second on hot rows would contend; streaming aggregation in memory with periodic results is far cheaper.
2. **"How do you combine per-partition top lists correctly?"** → Because each item belongs to exactly one partition, merging local top-K lists gives the exact global top K for that window.
3. **"How do you stop a bot from making something trend?"** → Count distinct users rather than events, and filter suspicious traffic before aggregation.
4. **"Trending or just popular?"** → Score growth against a baseline, so steady favourites don't dominate.

---

## Defend it

> "View events go to Kafka keyed by item, stream processors count per item in one-minute tumbling windows, emit local top-K lists that a merger combines, and the result lands in Redis sorted sets per window and region. Sliding windows are sums of minute buckets. Hot items are pre-aggregated with a salted key, and exact counts for billing come from a separate batch job over the same log."

---

## Check yourself

<details>
<summary>1. Why is merging local top-K lists exact when items are partitioned by ID?</summary>

Each item's full count lives in exactly one partition, so any item in the global top K must be in its own partition's top K; merging the lists can't miss it.
</details>

<details>
<summary>2. Why count distinct users instead of raw views for trending?</summary>

A single bot or user refreshing repeatedly inflates raw counts; distinct-user counts (with HyperLogLog for scale) reflect genuine interest.
</details>

<details>
<summary>3. How are "last hour" results produced every minute cheaply?</summary>

Keep one-minute tumbling buckets and sum the last 60 when emitting, dropping the oldest bucket as the window slides.
</details>

---

## Recap

- Partition by item, count in windows, merge local top-K lists; sketches when distinct items are unbounded.
- Trending = growth versus baseline, not raw popularity.
- Event time with watermarks; checkpointed stream state.
- Precompute results for serving; exact batch recomputation where accuracy matters.

---

**Next: [B11, Distributed job scheduler](b11-job-scheduler.md)**
