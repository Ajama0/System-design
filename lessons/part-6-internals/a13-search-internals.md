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

## Defend it

> "Products are indexed in OpenSearch from Postgres via CDC, so search lags writes by a second or two and can be fully rebuilt by reindexing into a new index behind an alias. Queries use BM25 with a popularity boost, and pagination uses search_after rather than deep offsets."

---

**Next: [B1, URL shortener and Pastebin](../part-7-classic-designs/b01-url-shortener-and-pastebin.md)**
