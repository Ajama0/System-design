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

## Going deeper

### Bloom filter sizing

For n expected elements and a target false-positive rate p:

```text
bits m ≈ −n × ln(p) / (ln 2)²        hash functions k ≈ (m / n) × ln 2

n = 1,000,000, p = 1%   →  m ≈ 9.6 million bits ≈ 1.2 MB,  k ≈ 7
n = 1,000,000, p = 0.1% →  m ≈ 14.4 million bits ≈ 1.8 MB, k ≈ 10
```

About **10 bits per element for 1%**, and each 10× reduction in false positives costs ~4.8 more bits per element. Compare with storing a million 36-character UUIDs (~36 MB plus overhead).

If you insert more than n elements, the false-positive rate climbs steeply: size for growth or rebuild periodically.

**Variants:**
- **Counting Bloom filter:** counters instead of bits, so deletions are possible (more memory).
- **Cuckoo filter:** supports deletion, often smaller than Bloom at low false-positive rates.
- **Scalable Bloom filters:** chains of filters that grow as elements are added.

### Count-Min Sketch in practice

A grid of d rows × w columns:
- Error bound: estimates exceed true counts by at most ε × (total count) with probability 1 − δ, where w ≈ e/ε and d ≈ ln(1/δ).
- Example: ε = 0.001, δ = 0.01 → w ≈ 2,718, d ≈ 5 → ~13,600 counters, a few dozen KB, no matter how many distinct items.

**Top-K with a sketch:**
1. For each event, increment the sketch and read the item's estimate.
2. Keep a min-heap of the current top K items by estimate.
3. If the estimate beats the heap's minimum, insert or update the item.

Heavy hitters are estimated accurately because their counts dwarf the collision noise. For windows (last hour), keep one sketch per small time bucket and merge buckets (sketches of the same dimensions merge by element-wise addition).

### HyperLogLog intuition

Hash each element; look at the number of leading zeros. Seeing a hash with 20 leading zeros is unlikely unless you've seen around 2²⁰ distinct elements. HLL splits elements into many buckets (registers), records the maximum leading-zero count per bucket, and combines them with a harmonic mean to estimate cardinality.

- Redis HLL: 16,384 registers, ~12 KB, standard error ~0.81%.
- **Mergeable:** the union of two HLLs is the element-wise max of registers, so you can count daily uniques per shard or per hour and merge them for weekly or global totals (`PFMERGE`).
- Intersections are not directly supported (estimate with inclusion-exclusion, with larger error).

### Other useful structures

| Structure | Use |
|---|---|
| **t-digest / HDR histogram** | Mergeable percentile estimates (p99 latency across hosts) |
| **MinHash / LSH** | Similarity of sets (near-duplicate detection, recommendations) |
| **Reservoir sampling** | A uniform random sample from an unbounded stream |
| **Skip lists** | Ordered structure with O(log n) ops (Redis sorted sets use one) |
| **Merkle trees** | Detect which ranges differ between replicas (anti-entropy) |

### Choosing exact vs approximate

| Situation | Choice |
|---|---|
| Billing, payouts, compliance | Exact (batch pipeline over the event log) |
| Trending lists, dashboards, "~1.2M views" | Approximate |
| Cache penetration filter, SSTable skipping | Bloom filter (false positives only cost a lookup) |
| Unique visitors per page per day | HyperLogLog |
| Latency SLOs across a fleet | Mergeable histograms |

A common pattern: approximate in the real-time path, exact in a periodic batch job that reconciles.

## The follow-up ladder

1. **"How do you count unique visitors per article per day for millions of articles?"** → One HyperLogLog per article per day, ~12 KB each with ~0.8% error, merged for weekly totals.
2. **"Why not a set of user IDs?"** → Memory grows with visitors; popular articles would need megabytes each.
3. **"How do you find trending hashtags?"** → A Count-Min Sketch per minute bucket with a top-K heap; merge buckets for sliding windows.
4. **"What if the count must be exact for payouts?"** → Use the sketch for the live view and an exact batch aggregation over the raw events for payouts.

---

## Defend it

> "Trending hashtags use a Count-Min Sketch per time window plus a min-heap of the current top 100, which keeps memory fixed regardless of how many distinct hashtags appear. Small overcounts are fine for a trending list. Unique daily visitors use HyperLogLog, about 12 KB per counter instead of storing every user ID."

---

## Check yourself

<details>
<summary>1. Roughly how much memory does a Bloom filter need for 10 million items at a 1% false-positive rate?</summary>

About 10 bits per item: ~100 million bits ≈ 12 MB, with about 7 hash functions.
</details>

<details>
<summary>2. Why does a Count-Min Sketch take the minimum across rows?</summary>

Collisions only ever add to a counter, so every row overestimates; the smallest counter is the closest to the true count.
</details>

<details>
<summary>3. How do you get weekly unique users from daily HyperLogLogs?</summary>

Merge the seven daily HLLs (element-wise max of registers, `PFMERGE` in Redis) and count the result. You can't do this by adding daily counts, which would double-count returning users.
</details>

<details>
<summary>4. Why is a false positive acceptable in a Bloom filter used to avoid cache penetration?</summary>

A false positive just means one unnecessary database lookup for a missing key; there are no false negatives, so real keys are never wrongly rejected.
</details>

---

## Recap

- Bloom filters: ~10 bits per element for 1% false positives; no false negatives; size for growth.
- Count-Min Sketch plus a heap gives top-K in fixed memory; sketches merge by addition for windows.
- HyperLogLog counts uniques in ~12 KB with ~0.8% error and merges across shards and time.
- Use approximate structures in real-time paths and exact batch jobs where money or compliance is involved.

---

**Next: [A12, Geospatial indexing](a12-geospatial-indexing.md)**
