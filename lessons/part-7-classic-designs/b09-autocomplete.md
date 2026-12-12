# B9: Search autocomplete

> ← [B8, Image and video upload and delivery](b08-image-and-video-upload.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B10, Top-K and trending](b10-top-k-and-trending.md) →

## Requirements

- **Functional:** as the user types, suggest the top 5 to 10 completions for the prefix, ranked by popularity (optionally personalised).
- **Non-functional:** p99 < 50 to 100 ms per keystroke; very high read rate; suggestions can be minutes to hours stale; filter offensive suggestions.

## Estimates

```
DAU 100M × 10 searches × ~6 keystrokes ≈ 6B requests/day ≈ 70,000/s average, ~200,000/s peak
```

## High-level design

```mermaid
flowchart LR
    U["Browser<br/>debounced requests"] --> CDN["CDN / edge cache<br/>by prefix"]
    CDN --> AS["Autocomplete service<br/>in-memory tries"]
    LOGS["Search logs"] --> K["Kafka"]
    K --> AGG["Aggregation job<br/>counts per query, per window"]
    AGG --> BUILD["Trie builder"]
    BUILD --> SNAP["Trie snapshots (S3)"]
    SNAP --> AS
```

## Deep dive 1: the data structure

- A **trie** of queries, where each node stores the **precomputed top K completions** for its prefix. A lookup is just walking to the prefix node: O(length of prefix), no traversal of the subtree at query time.
- Built offline from aggregated query counts (with decay so recent popularity matters), serialised, and loaded into memory by the service. Swap in new snapshots periodically (blue-green style).
- Alternatives: Redis sorted sets per prefix, or a search engine's completion suggester.

## Deep dive 2: serving at keystroke rates

- The client debounces (e.g. 100 to 150 ms) and caches recent responses locally.
- Short prefixes are extremely common and identical for everyone, so cache them at the CDN with a short TTL.
- Shard the trie by prefix range if it doesn't fit on one machine; replicate each shard for throughput.
- Personalisation: merge a small per-user list (recent searches) with global suggestions at request time.

## What a senior adds

- Separate the write path (logs → aggregation → build) from the read path entirely; the read path never computes counts.
- Blocklists and moderation applied at build time, with an emergency override list at serve time.

## Defend it

> "An offline pipeline aggregates search logs with time decay and builds a trie where every node holds its precomputed top 10, so serving is a walk to the prefix node in memory. Snapshots are swapped in every few minutes. Clients debounce, and short prefixes are cached at the CDN, so most keystrokes never reach the service."

---

**Next: [B10, Top-K and trending](b10-top-k-and-trending.md)**
