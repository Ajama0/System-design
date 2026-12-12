# A13: Search internals

> ← [A12, Geospatial indexing](a12-geospatial-indexing.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [B1, URL shortener and Pastebin](../part-7-classic-designs/b01-url-shortener-and-pastebin.md) →

## Why interviewers ask

Search appears inside many designs (product search, log search, autocomplete). You should know why a search engine is fast and how it scales.

## The inverted index

```
Documents:                      Inverted index:
1: "red running shoes"          red      → [1, 3]
2: "blue running jacket"        running  → [1, 2]
3: "red wool jacket"            shoes    → [1]
                                jacket   → [2, 3]
                                blue     → [2]
                                wool     → [3]
```

A query for "red jacket" intersects (or unions, for OR) the posting lists [1, 3] and [2, 3], then ranks the matches.

**Text analysis** happens at index time and query time: tokenising, lowercasing, removing stop words, stemming ("running" → "run"), synonyms, n-grams for partial matching.

**Relevance:** BM25 scores documents by term frequency (more occurrences, more relevant, with diminishing returns), inverse document frequency (rare terms matter more) and document length. Business signals (popularity, recency) are combined on top.

## Scaling Elasticsearch / OpenSearch

- An index is split into **shards** (each a Lucene index), each with replicas. Queries scatter to all shards and gather the top results.
- Shard count is fixed at index creation (changing it means reindexing), so plan it from expected data size. A common guideline is tens of GB per shard.
- Indexing is **near real-time**: new documents become searchable after a refresh (default 1 second).
- Segments are immutable and merged in the background, similar to LSM compaction.

## What it means for your design

- Search is eventually consistent with the source of truth. Feed it with CDC or an outbox, and keep it rebuildable (reindex from the database into a new index, then switch an alias).
- Deep pagination is expensive (every shard must return `from + size` results); use `search_after` cursors.
- Separate indexing and query load if heavy reindexing would hurt search latency.

## Going deeper

### Analysis pipeline

At index time and query time, text passes through an **analyzer**:

```text
"The Runners' Shoes!"  →  char filters (strip HTML, normalise)
                       →  tokenizer: ["The", "Runners'", "Shoes"]
                       →  token filters: lowercase, possessive, stop words, stemming
                       →  ["runner", "shoe"]
```

- The same (or compatible) analysis must happen at query time, or queries won't match indexed terms.
- Choices that change behaviour: stemming (run/running), synonyms (sneakers ↔ trainers), language-specific analyzers, ASCII folding (café → cafe).
- **Keyword fields** (not analysed) for exact matching, filters, sorting and aggregations (IDs, statuses, tags); **text fields** for full-text search. A field can be indexed both ways.

### Relevance: BM25 intuition

A document scores higher for a query term when:
- the term appears **more often** in it (with diminishing returns, controlled by k₁),
- the term is **rare** across the corpus (inverse document frequency),
- the document is **shorter** than average for that field (length normalisation, controlled by b).

Real search combines BM25 with business signals (popularity, recency, personalisation) via function scores or a learning-to-rank model, plus filters that don't affect scoring (in stock, region, permissions).

### Inside a shard: Lucene segments

- Documents are buffered in memory and periodically written as immutable **segments**; a **refresh** (default every 1 s) makes them searchable: that's why search is near real-time.
- A **translog** provides durability between flushes (similar to a WAL).
- Updates are delete + reinsert (deletes are marked, and space is reclaimed when segments **merge** in the background, like LSM compaction).
- Bulk indexing with longer refresh intervals is much faster than indexing documents one by one.

### Distributed query execution

```mermaid
flowchart LR
    Q["Query"] --> CO["Coordinating node"]
    CO --> S1["Shard 1: top 10"]
    CO --> S2["Shard 2: top 10"]
    CO --> S3["Shard 3: top 10"]
    S1 --> CO
    S2 --> CO
    S3 --> CO
    CO --> M["Merge → global top 10 → fetch documents"]
```

- **Query phase:** each shard returns its top (from + size) document IDs and scores; the coordinator merges.
- **Fetch phase:** the coordinator fetches the winning documents.
- Deep pagination (`from = 10,000`) makes every shard return 10,010 results: use `search_after` with a sort key.
- Each shard computes term statistics locally, so scores can vary slightly across shards with skewed data.

### Sizing and operations

- **Shard size:** a common guideline is tens of GB per shard; too many small shards waste memory and coordination, too few huge shards slow recovery and limit parallelism.
- **Replicas** add query throughput and availability (and cost).
- **Time-based indices** for logs and events (`logs-2026.12.01`), with index lifecycle management moving old indices to cheaper nodes and deleting them.
- **Index aliases** make reindexing and rollover invisible to clients.
- Separate hot (indexing) and warm (query-mostly) tiers for log workloads.

### Autocomplete and fuzzy matching

| Technique | Use |
|---|---|
| Edge n-grams at index time | Prefix matching on words ("iph" → "iphone") |
| Completion suggester (in-memory FST) | Fast prefix suggestions |
| Fuzzy queries (edit distance) | Typo tolerance ("iphnoe") |
| Phonetic analyzers | Sound-alike names |
| Synonym graphs | Domain vocabulary |

### Search in the architecture

- Source of truth stays in the database; the index is fed by CDC or an outbox, idempotently, with version checks so out-of-order updates don't regress documents.
- Reindex behind an alias for mapping changes.
- Permissions: filter by document ACLs at query time (security filters), or maintain per-tenant indices for strong isolation.
- Monitor indexing lag, query latency percentiles, rejected requests and cluster health.

## The follow-up ladder

1. **"Why not `LIKE '%term%'` in Postgres?"** → It can't use a B-tree index, so it scans every row, and it has no relevance ranking; an inverted index looks up the term's posting list directly.
2. **"How is relevance computed?"** → BM25 over term frequency, rarity and document length, combined with popularity and recency boosts.
3. **"How fresh is search?"** → Near real-time: documents become searchable at the next refresh, about a second, plus the CDC pipeline's lag.
4. **"Why is page 500 slow?"** → Every shard must return from + size results to the coordinator; `search_after` with a sort key fixes it.

---

## Defend it

> "Products are indexed in OpenSearch from Postgres via CDC, so search lags writes by a second or two and can be fully rebuilt by reindexing into a new index behind an alias. Queries use BM25 with a popularity boost, and pagination uses search_after rather than deep offsets."

---

## Check yourself

<details>
<summary>1. Why must index-time and query-time analysis match?</summary>

The index stores analysed terms (lowercased, stemmed). If a query isn't analysed the same way, its terms won't match: "Running" wouldn't find documents indexed as "run".
</details>

<details>
<summary>2. Why is search "near real-time" rather than immediate?</summary>

New documents become visible only when the in-memory buffer is refreshed into a searchable segment, by default every second.
</details>

<details>
<summary>3. When would you use per-tenant indices instead of a shared index with a tenant filter?</summary>

When tenants need strong isolation (security, noisy neighbours), different mappings or retention, or when a few tenants are huge. Many small tenants usually share indices with filters to avoid shard explosion.
</details>

---

## Recap

- Analyzers turn text into terms; keep index and query analysis compatible; use keyword fields for exact matches.
- BM25 plus business signals drive relevance.
- Lucene segments, refreshes and merges make indexing near real-time and LSM-like.
- Queries scatter to shards and merge; avoid deep pagination; size shards sensibly; reindex behind aliases.
- Search is a CDC-fed, rebuildable read model with permission filters.

---

**Next: [B1, URL shortener and Pastebin](../part-7-classic-designs/b01-url-shortener-and-pastebin.md)**
