# Lesson 3: Back-of-the-envelope estimation

> ← [Lesson 2, Availability, SLIs, SLOs and error budgets](02-availability-and-slos.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 4, CAP and PACELC](04-cap-and-pacelc.md) →

## Why it matters

Estimation tells you **whether** you need a cache, a queue, sharding or a CDN. It's only useful if each number leads to a decision. "1,500 writes per second, so one Postgres primary is fine" is the point of the exercise.

## The toolkit

- Seconds in a day: 86,400, so use **~100,000** (10⁵).
- Seconds in a month: ~2.5 million, so use **~3 × 10⁶**.
- Peak: average × **2 to 5** (state your multiplier).
- Powers of ten: KB = 10³, MB = 10⁶, GB = 10⁹, TB = 10¹², PB = 10¹⁵ bytes.
- Use decimal units in estimates. Precision is not the goal; order of magnitude is.

## The four numbers that matter

1. **QPS (average and peak), split into reads and writes.**
   `writes/s = writes per day / 10⁵`, `reads/s = writes/s × read:write ratio`.
2. **Storage growth**, split by where it lives.
   Metadata in the database versus blobs in object storage. They differ by orders of magnitude.
3. **Bandwidth** in and out. This is what proves bytes must not flow through your app servers.
4. **Memory for the hot set**, to size a cache. A common rule: 20% of items get 80% of traffic.

## Worked example: image service

> 50M uploads per day, average 2 MB, read:write 100:1.

```
Writes:     50M / 10⁵                = 500 uploads/s,     peak ×3 ≈ 1,500/s
Reads:      500 × 100                = 50,000 reads/s,    peak ≈ 150,000/s
Blobs:      50M × 2 MB               = 100 TB/day          ≈ 36.5 PB/year
Metadata:   50M × 1 KB               = 50 GB/day           ≈ 18 TB/year
Ingress:    100 TB / 10⁵ s           ≈ 1 GB/s
Egress:     50,000/s × 200 KB (feed size) ≈ 10 GB/s
```

What each number decides:

| Number | Decision |
|---|---|
| 1,500 writes/s peak | One database primary handles the metadata writes |
| 150,000 reads/s | Cache plus CDN; replicas for what remains |
| 36.5 PB/year | Object storage (S3), with lifecycle tiering to cheaper storage classes |
| 18 TB/year metadata | Partition or shard within a year or two |
| 1 GB/s in, 10 GB/s out | Clients upload to and download from S3/CDN directly; bytes never touch app servers |

## Rough capacity of common components

These vary hugely with hardware and workload, so state them as assumptions:

| Component | Order of magnitude |
|---|---|
| Stateless app server (simple JSON API) | ~1,000s of requests/s per instance |
| Postgres primary, simple indexed writes | ~1,000s to ~10,000s/s |
| Postgres, simple indexed reads | ~10,000s/s per node |
| Postgres comfortable data size | a few TB per instance |
| Redis | ~100,000+ simple ops/s per node |
| Kafka | ~10s to 100s of MB/s per broker, millions of messages/s per cluster |

## Defend it

> "At about 1,500 peak writes per second, a single Postgres primary is fine for metadata. The real pressure is 150,000 reads per second and around 10 GB/s of image egress, so the design centres on a CDN and a cache, not on sharding the write path."

## Common mistakes

- Multiplying by DAU twice ("50M uploads/day" is already a total).
- Not splitting reads and writes.
- Computing storage for the database only and forgetting blobs, or the reverse.
- Estimating and then never using the numbers.
- Assuming Postgres can only do 50 reads per second. Reads are usually cheaper than writes.

## Check yourself

<details>
<summary>1. 10M new pastes per month, 200M reads per month. Average and peak QPS?</summary>

A month is about 3 × 10⁶ seconds. Writes ≈ 3.3/s, reads ≈ 67/s. At a ×5 peak, about 17 writes/s and about 330 reads/s. This is small: one primary with a replica handles it, so sharding is not justified for throughput.
</details>

<details>
<summary>2. 600M pastes over five years, metadata 1 KB each, body 10 KB on average. Where does each go?</summary>

Metadata: 600 GB, comfortable on one Postgres instance. Bodies: 6 TB plus a long tail of multi-MB pastes, so object storage, which is cheaper per GB, doesn't bloat the WAL, replicas and backups, and serves bytes without using database connections.
</details>

---

**Next: [Lesson 4, CAP and PACELC](04-cap-and-pacelc.md)**
