# Lesson 3: Back-of-the-envelope estimation

> ← [Lesson 2, Availability, SLIs, SLOs and error budgets](02-availability-and-slos.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 4, CAP and PACELC](04-cap-and-pacelc.md) →

## What you'll learn

- The arithmetic toolkit for fast, defensible estimates
- The core estimates (traffic, storage, bandwidth, memory, servers, partitions) and the decision each one drives
- How to handle peaks, replication, indexes and growth so your numbers are realistic
- Two full worked examples, and how to present estimates in under four minutes

---

## Why it matters

Estimation tells you **whether** you need a cache, a queue, sharding, a CDN or multi-region. It's the bridge between requirements and architecture. Done well, it's the strongest justification you have: "at 1,500 writes per second, one Postgres primary is fine" ends an argument about sharding before it starts.

Done badly, it's theatre: ten minutes of maths the candidate never uses. The rule for this whole lesson: **every number must lead to a decision, or don't compute it.**

---

## The toolkit

### Powers of ten

| | Value | Bytes |
|---|---|---|
| Thousand | 10³ | KB |
| Million | 10⁶ | MB |
| Billion | 10⁹ | GB |
| Trillion | 10¹² | TB |
| Quadrillion | 10¹⁵ | PB |

Multiply by adding exponents: 5 × 10⁷ items × 2 × 10⁶ bytes = 10 × 10¹³ = 10¹⁴ bytes = 100 TB.

### Time

| | Exact | Use |
|---|---|---|
| Seconds per day | 86,400 | **~10⁵** |
| Seconds per month | ~2.6 × 10⁶ | **~2.5 to 3 × 10⁶** |
| Seconds per year | ~3.15 × 10⁷ | **~3 × 10⁷** |
| Days per year | 365 | ~400 for quick upper bounds |

### Rules of thumb

- **1 million per day ≈ 12 per second.** (10⁶ / 10⁵ = 10, and 86,400 makes it ~11.6.)
- **1 billion per day ≈ 12,000 per second.**
- **Peak = average × 2 to 5**, depending on how spiky the traffic is. State your multiplier.
- **Decimal units** (1 KB = 1,000 bytes) in estimates. The 2.4% difference from binary units doesn't matter.
- **Round aggressively:** 86,400 → 100,000; 365 → 400 when you want an upper bound.

---

## The core estimates

### 1. Traffic: reads and writes, average and peak

```text
writes/s = writes per day / 10⁵
reads/s  = writes/s × read:write ratio        (or from actions per user per day)
peak     = average × peak factor
```

Keep reads and writes separate: they're solved by different tools. Reads scale with caches, CDNs and replicas. Writes scale with partitioning, batching and queues.

**Choosing the peak factor:**
- Steady global traffic (APIs, messaging): ×2 to 3.
- One time zone, strong daily pattern (a UK retail site): ×3 to 5.
- Event-driven spikes (ticket on-sales, Black Friday, live sports): ×10 or more, and that's when you talk about waiting rooms and pre-scaling.

### 2. Storage

Split by **where it lives**, because the numbers differ by orders of magnitude:

```text
metadata (database)       = records per day × bytes per record × days retained
blobs (object storage)    = files per day × average size × days retained
```

Then adjust:
- **Replication:** a database with two replicas stores three copies. Object storage replicates internally (you pay per logical GB).
- **Indexes:** often 30 to 100% on top of row data.
- **Growth:** compute for one year and for three to five, since storage only grows.
- **Retention:** messages kept forever, logs kept 30 days. Retention can change the answer by 100×.

A common assumption is **~1 KB per metadata row** including indexes. It's usually an overestimate (real rows are often 100 to 500 bytes), which makes it safe.

### 3. Bandwidth

```text
ingress = writes/s × average write size
egress  = reads/s × average response size
```

Use the size actually served: a feed shows a 200 KB resized image, not the 2 MB original. Bandwidth is what proves **bytes must go through a CDN or directly to object storage**, not through your app servers.

### 4. Memory (cache sizing)

```text
cache size ≈ daily distinct items read × item size × fraction you want cached
```

Popularity is usually skewed (roughly **20% of items get 80% of reads**), so caching the top 20% of a day's items often gives a high hit ratio. Compare with how much RAM one cache node has (tens to a few hundred GB) to decide on a cluster.

### 5. Servers

```text
instances = peak requests/s / requests per instance at target utilisation
```

A simple stateless JSON API handles roughly 1,000 to a few thousand requests/s per instance, highly dependent on the work. Add N+1 or N+AZ redundancy. This estimate is often unnecessary in interviews; do it only if asked or if it changes the design.

### 6. Connections and partitions

- **Persistent connections** (WebSockets): concurrent users ÷ connections per server (~50,000 to 100,000+ idle connections each).
- **Kafka partitions:** peak throughput ÷ throughput one consumer can process. If one consumer handles 2,000 messages/s and peak is 60,000/s, you need at least 30 partitions; provision more for growth, since adding partitions later remaps keys.

---

## Rough capacities (state them as assumptions)

| Component | Order of magnitude |
|---|---|
| Stateless API instance | ~1,000s requests/s |
| Postgres primary, simple indexed writes | ~1,000s to ~10,000s/s |
| Postgres, simple indexed reads per node | ~10,000s/s |
| Postgres comfortable size per instance | a few TB |
| Redis node | ~100,000+ simple ops/s |
| Kafka broker | ~10s to 100s of MB/s |
| Cassandra node | ~10,000s writes/s |
| WebSocket server | ~50,000 to 100,000+ idle connections |

These vary hugely with hardware and workload. Their purpose is to show order of magnitude: "1,500 writes/s is well within one primary" or "1,000,000 writes/s clearly isn't".

---

## Worked example 1: image service

> 50M uploads per day, average 2 MB original, read:write 100:1, feed images ~200 KB.

```text
Writes:     50M / 10⁵                     = 500 uploads/s      peak ×3 ≈ 1,500/s
Reads:      500 × 100                     = 50,000/s           peak ≈ 150,000/s
Originals:  50M × 2 MB                    = 100 TB/day         ≈ 36.5 PB/year
Derived:    +10 to 20% for resized versions
Metadata:   50M × 1 KB                    = 50 GB/day          ≈ 18 TB/year
Ingress:    100 TB / 10⁵ s                ≈ 1 GB/s
Egress:     50,000/s × 200 KB             ≈ 10 GB/s average, ~30 GB/s peak
Hot cache:  say 10M distinct images/day read, 20% hot × 1 KB metadata ≈ 2 GB metadata cache
```

| Number | Decision |
|---|---|
| 1,500 metadata writes/s peak | One database primary is fine for now |
| 150,000 reads/s | CDN for bytes, Redis for metadata, replicas for the rest |
| 36.5 PB/year | Object storage with lifecycle tiering; the database never holds bytes |
| 18 TB/year metadata | Partition by time now; plan to shard within 1 to 2 years |
| 1 GB/s in, 10 to 30 GB/s out | Presigned uploads directly to S3; delivery via CDN |
| 2 GB hot metadata | A small Redis cluster (replicated) is plenty |

## Worked example 2: chat

> 500M DAU, 40 messages per user per day, 200 bytes per message, kept forever. 20% of DAU online at peak.

```text
Messages:   500M × 40                     = 20B/day ≈ 200,000/s     peak ×3 ≈ 600,000/s
Storage:    20B × 200 B                   = 4 TB/day ≈ 1.5 PB/year  (×3 replication ≈ 4.5 PB)
Connections: 500M × 20%                   = 100M concurrent
Gateways:   100M / 100,000 per server     ≈ 1,000 servers (plus headroom)
Kafka:      600,000 msgs/s ÷ 5,000 per consumer ≈ 120 partitions minimum → provision ~256
```

| Number | Decision |
|---|---|
| 600,000 writes/s, append-only | A write-optimised, horizontally scalable store (Cassandra/ScyllaDB), partitioned by conversation |
| 1.5 PB/year | Time-bucketed partitions; consider tiering old messages |
| 100M connections | A dedicated WebSocket gateway tier with a connection registry |
| 120+ partitions | Kafka keyed by conversation ID, over-provisioned |

---

## Presenting estimates

Aim for three to four minutes:

1. **State assumptions first:** "I'll assume 100M DAU, each viewing 20 photos and posting 0.5 a day."
2. **Compute out loud, rounded:** "That's 2 billion reads a day, about 20,000 a second, 60,000 at peak."
3. **Say the decision immediately:** "So reads need a cache and CDN; writes at 500 a second are easy."
4. **Write the summary** on the board so you can point back to it in the deep dives.

If the interviewer gives you numbers, use them. If they say "skip estimation", still state the one or two assumptions your design depends on.

---

## Sanity checks

- **Cross-check against known systems:** 20 billion messages a day is WhatsApp-scale; 50 writes/s is a startup. If your number implies one is the other, recheck.
- **Check units:** per day versus per second, bits versus bytes (network links are quoted in bits: 10 Gbps ≈ 1.25 GB/s).
- **Check the reverse:** 600,000 writes/s × 86,400 ≈ 52 billion/day. Does that match the input?

---

## Failure modes (of estimation)

| Mistake | Effect |
|---|---|
| Multiplying by DAU twice ("50M uploads/day" is already a total) | Numbers 10⁷ times too big |
| Not separating reads and writes | Can't tell whether you need caching or sharding |
| Forgetting blobs, or putting them in the database | Wildly wrong storage design |
| Ignoring retention and replication | Storage off by 3 to 100× |
| Using average instead of peak | System sized to fail at the daily peak |
| Computing and never using the result | Wasted minutes; looks like theatre |
| Assuming Postgres only does dozens of reads/s | Over-engineering with unnecessary shards |

---

## At scale: what changes

- At 10× traffic, recompute the bottleneck: it usually moves (from the database to the cache, from storage to egress cost).
- At very large scale, cost estimates (storage per PB, egress per GB) become as important as capacity.
- Planning horizon matters: design for 3 to 5 years of storage growth, but don't build for 100× traffic on day one.

---

## The follow-up ladder

1. **"Why do you need sharding?"** → Metadata grows ~18 TB a year; one instance is comfortable at a few TB, so within one to two years.
2. **"Why not just a bigger instance?"** → We'll scale up first, but storage keeps growing and backups, restores and failover get slower with size; at some point that risk forces a split.
3. **"What about the write rate?"** → 1,500/s at peak fits one primary. Writes aren't the reason to shard; storage is.
4. **"So what would you do first?"** → Time-partition the tables and archive old metadata, which postpones sharding, and choose the shard key now so the later migration is easier.

---

## Defend it

> "At about 1,500 peak writes per second, a single Postgres primary is fine for metadata. The real pressure is 150,000 reads per second and around 10 GB/s of image egress, so the design centres on a CDN and caching, not on sharding the write path. Metadata grows about 18 TB a year, so I'd partition by time now and plan to shard by user ID within a year or two."

---

## Common mistakes

- Estimating things that don't change the design.
- Forgetting peaks.
- Mixing up bits and bytes on network bandwidth.
- Putting blob storage into the database estimate.
- Spending more than five minutes.

---

## Check yourself

<details>
<summary>1. 10M new pastes per month, 200M reads per month. Average and peak QPS?</summary>

A month is about 3 × 10⁶ seconds. Writes ≈ 3.3/s, reads ≈ 67/s. With a ×5 peak, about 17 writes/s and 330 reads/s. Small: one primary with a replica handles it, so sharding isn't justified for throughput.
</details>

<details>
<summary>2. 600M pastes over five years: metadata 1 KB each, bodies 10 KB average with a multi-MB tail. Where does each go?</summary>

Metadata: ~600 GB, comfortable in one Postgres instance. Bodies: ~6 TB plus a long tail, so object storage: cheaper per GB, doesn't bloat the WAL, replicas and backups, and serves bytes without holding database connections.
</details>

<details>
<summary>3. A service needs 25 Gbps of egress at peak. How many GB/s is that, and what does it suggest?</summary>

25 Gbps ÷ 8 ≈ 3.1 GB/s. That's far too much to push through a small app tier economically, so the bytes should be served from a CDN or directly from object storage.
</details>

<details>
<summary>4. Peak consumption is 90,000 events/s and one consumer processes 3,000/s. How many Kafka partitions?</summary>

At least 30 to keep up at peak. Provision more (say 64 to 128) for growth and catch-up after incidents, because adding partitions later remaps keys and breaks per-key ordering during the transition.
</details>

<details>
<summary>5. The interviewer says 1 billion daily active users. What do you do differently?</summary>

The same arithmetic, but at this scale almost every component is distributed: expect sharding, multi-region, CDNs and cells. Peaks follow the sun, so peak factors may be lower. Cost and failure isolation become first-class concerns, so mention them.
</details>

---

## Recap

- Round to powers of ten: 10⁵ seconds a day, 1M/day ≈ 12/s.
- Estimate reads and writes separately, average and peak.
- Split storage by where it lives, and account for replication, indexes, retention and growth.
- Bandwidth proves where bytes must flow; memory sizes the cache; partitions cap consumer parallelism.
- Say the decision each number drives, immediately.

---

**Next: [Lesson 4, CAP and PACELC](04-cap-and-pacelc.md)**
