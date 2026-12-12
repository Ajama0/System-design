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

## Data model

```text
Search logs (Kafka → object storage): query text, user/session (hashed), locale, timestamp, clicked result

Aggregates (batch/stream job output):
  (locale, normalised_query) → weighted_count with time decay, e.g. score = Σ count_day × 0.9^age_days

Trie snapshot (serialised, per locale, per shard of prefixes):
  node(prefix) → children, top_k: [(query, score) × 10]
```

## Building the trie

```mermaid
flowchart LR
    L["Search logs"] --> N["Normalise<br/>(lowercase, trim, dedupe sessions)"]
    N --> F["Filter<br/>(blocklist, PII patterns, min count)"]
    F --> A["Aggregate with time decay"]
    A --> B["Build trie with top-K per node"]
    B --> V["Validate snapshot<br/>(size, sanity queries)"]
    V --> P["Publish to S3 → servers hot-swap"]
```

- **Normalise** to avoid duplicates ("iPhone", "iphone ").
- **Minimum count thresholds** stop rare (possibly private) queries from appearing as suggestions.
- **Top-K per node** computed bottom-up: a node's top K is the best K among its own terminal query and its children's top K lists.
- **Memory:** for 10 million queries the trie with top-10 lists fits in a few GB; compress with shared prefixes (radix tree) and integer IDs for queries.

## Serving

- Lookup: walk the prefix (O(prefix length)), return the node's top K. No subtree traversal at request time.
- Servers load a snapshot into memory and swap atomically when a new one is published (keep the old one until the swap completes).
- Shard by prefix range if one machine can't hold it; replicate each shard for throughput.
- **Freshness for trending terms:** a small real-time layer (stream counts over the last hour) merged at request time, for breaking news.
- **Personalisation:** merge the user's recent searches (from a per-user store) with global suggestions.

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Bad snapshot (empty, corrupted) | Broken suggestions | Validate before publishing; keep last-known-good |
| Offensive suggestion appears | Reputational risk | Blocklist at build time plus an emergency override list at serve time |
| Hot prefix ("a") | High load | CDN and client caching of short prefixes |
| Build pipeline fails | Suggestions go stale | Serve the old snapshot; alert |
| Server restart | Cold load time | Load snapshot before readiness passes |

## Interviewer follow-ups

1. **"Why precompute top K per node?"** → So each keystroke is an O(prefix) lookup instead of traversing the subtree under a short prefix.
2. **"How fresh are suggestions?"** → Snapshots every few minutes to hours, plus a small streaming layer for trending queries.
3. **"How do you stop private data appearing?"** → Minimum frequency thresholds across distinct users, PII filters and blocklists.
4. **"How many requests actually reach the service?"** → Far fewer than keystrokes: client debouncing and caching, plus CDN caching of common short prefixes.

---

## Defend it

> "An offline pipeline aggregates search logs with time decay and builds a trie where every node holds its precomputed top 10, so serving is a walk to the prefix node in memory. Snapshots are swapped in every few minutes. Clients debounce, and short prefixes are cached at the CDN, so most keystrokes never reach the service."

---

## Check yourself

<details>
<summary>1. Why apply a minimum count threshold before a query can be suggested?</summary>

Rare queries might contain personal information (names, addresses) typed by one person. Requiring many distinct users to have searched it protects privacy and removes noise.
</details>

<details>
<summary>2. How do you compute each trie node's top K efficiently?</summary>

Bottom-up: each node's top K is the best K among its own query (if terminal) and its children's top-K lists, merged once at build time.
</details>

<details>
<summary>3. Why hot-swap snapshots instead of updating the trie in place?</summary>

Building offline keeps the serving path simple and fast; an atomic swap avoids locking or partial states, and rollback to the previous snapshot is trivial.
</details>

---

## Recap

- Offline pipeline: normalise, filter, aggregate with decay, build a trie with top-K per node, validate, publish.
- Serving: in-memory prefix walk, hot-swapped snapshots, sharded and replicated.
- Freshness from a small streaming layer; personalisation merged at request time.
- Debounce and cache aggressively; guard against offensive and private suggestions.

---

**Next: [B10, Top-K and trending](b10-top-k-and-trending.md)**
