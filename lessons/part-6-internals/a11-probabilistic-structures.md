# A11: Probabilistic data structures

> ← [A10, Conflict resolution and CRDTs](a10-crdts.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A12, Geospatial indexing](a12-geospatial-indexing.md) →

## Why interviewers ask

At scale, exact answers can be too expensive. These structures trade a small, bounded error for huge memory savings, and they come up in top-K, unique counts, caching and storage engines.

| Structure | Answers | Error | Memory | Used for |
|---|---|---|---|---|
| **Bloom filter** | "Is X possibly in the set?" | False positives, **never** false negatives | A few bits per element | Skip SSTable reads, avoid cache penetration, "username probably taken", crawler seen-URLs |
| **Count-Min Sketch** | "How often has X occurred?" | Overestimates, never underestimates | Fixed, independent of item count | Heavy hitters, trending topics, top-K |
| **HyperLogLog** | "How many distinct items?" | ~0.8% standard error (Redis) | ~12 KB per counter in Redis | Unique visitors, distinct users per day |
| T-Digest / HDR histogram | Percentiles of a stream | Small, bounded | Small | p99 latency across many hosts |

## How a Bloom filter works

A bit array of m bits and k hash functions. To add X, set the k bits at `hash_i(X)`. To check X, look at those k bits: if any is 0, X is definitely absent; if all are 1, X is **probably** present. You can't delete from a standard Bloom filter (use a counting Bloom filter or cuckoo filter).

## How a Count-Min Sketch works

A grid of d rows × w counters, one hash function per row. To count X, increment one counter per row. To estimate X, take the **minimum** of its counters (collisions only ever add, so the minimum is the closest estimate).

## What it means for your design

- Use them when an approximate answer is acceptable and exactness would be expensive.
- Redis has HyperLogLog built in (`PFADD`, `PFCOUNT`), and Bloom and Count-Min are available as modules.
- Billing and anything audited needs exact counts: use the sketch for the live view and an exact batch job for the final numbers.

## Defend it

> "Trending hashtags use a Count-Min Sketch per time window plus a min-heap of the current top 100, which keeps memory fixed regardless of how many distinct hashtags appear. Small overcounts are fine for a trending list. Unique daily visitors use HyperLogLog, about 12 KB per counter instead of storing every user ID."

---

**Next: [A12, Geospatial indexing](a12-geospatial-indexing.md)**
