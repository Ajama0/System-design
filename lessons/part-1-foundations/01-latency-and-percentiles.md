# Lesson 1: Latency, throughput and percentiles

> ← [Lesson 0, The senior system design interview](../part-0-the-interview/00-the-senior-interview.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 2, Availability, SLIs, SLOs and error budgets](02-availability-and-slos.md) →

## What you'll learn

- Where every millisecond of a request goes, and how to build a latency budget you can defend
- Little's Law, and why a slow dependency exhausts your thread pool
- Percentiles, tail latency, and the maths of fan-out amplification
- Why latency explodes near saturation (queueing), and what that means for capacity
- Techniques for cutting both median and tail latency, and how to measure latency correctly

---

## Why it matters

Every latency target you write ("p99 < 200 ms") must be justified, and nearly every design choice (cache, CDN, precomputation, async processing) is ultimately a decision about where time goes. If you can't explain where the milliseconds come from, you can't defend a latency budget, and you can't diagnose why production is slower than your laptop.

Latency is also where reliability problems start. A slow dependency doesn't just make one call slow: through queueing and resource exhaustion, it takes down services that never call it.

---

## The concept

### Latency and throughput

- **Latency:** time from a request being sent to the response arriving. It's the sum of every step on the path.
- **Response time:** what the client sees, including queueing and network. Interviews use the two interchangeably; be precise only if asked.
- **Throughput:** requests completed per unit of time.

A request's latency is roughly:

```text
latency = network (both ways)
        + queueing (waiting for a thread, connection, lock or CPU)
        + processing (your code, serialisation, GC)
        + dependency calls (databases, caches, other services)
```

Queueing is the term people forget, and it's the one that explodes under load.

### Little's Law

For any stable system:

```text
L = λ × W
concurrent requests in flight = arrival rate × time each request spends in the system
```

| Arrival rate | Latency | In flight |
|---|---|---|
| 1,000 req/s | 50 ms | 50 |
| 1,000 req/s | 200 ms | 200 |
| 1,000 req/s | 2 s (dependency slowed down) | 2,000 |

If each in-flight request holds a thread and a connection, the third row needs 2,000 threads. A Tomcat default of 200 threads saturates, requests queue, latency grows further, and the service fails for **every** endpoint. That's the mechanism behind cascading failures, and why timeouts and bulkheads (Lesson 22) exist.

Little's Law is also how you size pools: a database pool serving 500 queries/s at 10 ms each needs about 5 connections busy on average. Add headroom for variance, but 200 connections is almost certainly wrong.

### Percentiles

Sort 1,000 requests by duration:

- **p50 (median):** the 500th. The typical experience.
- **p95:** the 950th.
- **p99:** the 990th. Only 10 requests were slower.
- **p99.9:** the 999th.
- **max:** one freak request. Not useful as a target; control it with timeouts.

```text
Request durations (ms), sorted:
12 13 13 14 15 15 16 ... 48 52 61 ... 180 240 950 3100
          ↑ p50 ≈ 16 ms                 ↑ p99 ≈ 240 ms   ↑ max
```

**Averages hide the tail.** An average of 80 ms can contain 1% of requests taking 3 seconds. Always state latency as a percentile.

**You cannot average percentiles.** The p99 of three hosts is not the mean of their three p99s. Aggregate histograms (bucket counts) and compute the percentile from the combined histogram.

### Why tails exist

Requests are unlucky in different ways:
- a cache miss sends them to the database
- a GC pause, a noisy neighbour, or CPU throttling hits mid-request
- they queue behind a burst
- they belong to a big customer with far more data
- a packet is dropped and TCP waits to retransmit (often 200 ms or more)
- a lock is held by a slow transaction
- a retry happens

### Tail amplification

**Fan-out:** if a page calls N services in parallel and waits for all of them, it's as slow as the slowest. The probability that at least one call lands in its slow 1%:

```text
P(at least one slow) = 1 − 0.99^N

N = 1    →  1%
N = 10   →  10%
N = 50   →  40%
N = 100  →  63%
```

A backend's p99 becomes the frontend's p50. That's why large systems obsess over p99.9.

**Serial chains** add up: five sequential calls of 40 ms each give 200 ms before your own code runs, and each step's tail can push the total past your target.

**Users make many requests:** a session with 50 requests hits the p99 tail with high probability, so "only 1% of requests" is not "only 1% of users".

### Queueing: why latency explodes near saturation

For a simple queue (one server, random arrivals), average time in the system is:

```text
W = S / (1 − ρ)        S = service time, ρ = utilisation

ρ = 50%  →  W = 2 × S
ρ = 80%  →  W = 5 × S
ρ = 90%  →  W = 10 × S
ρ = 95%  →  W = 20 × S
```

Real systems aren't this simple, but the shape holds: **latency grows non-linearly as utilisation approaches 100%**, and the tail grows fastest. That's why latency-sensitive services run at 40 to 70% utilisation at peak, and why "the CPU is only at 80%" can still mean terrible p99.

### Numbers to know

| Operation | Rough time |
|---|---|
| L1 cache reference | ~1 ns |
| Main memory reference | ~100 ns |
| Compress 1 KB (fast codec) | ~2 µs |
| Read 1 MB sequentially from memory | ~10 µs |
| SSD random read | ~16 to 100 µs |
| Round trip within one AZ | ~0.5 ms |
| Round trip between AZs in a region | ~1 to 2 ms |
| Redis GET including network | ~0.5 to 1 ms |
| Indexed Postgres point query | ~1 to 5 ms |
| Read 1 MB sequentially from SSD | ~1 ms |
| HDD seek | ~5 to 10 ms |
| S3 first-byte latency | ~tens of ms |
| TLS handshake on a new connection | 1 to 2 extra round trips |
| London ↔ US East round trip | ~70 to 80 ms |
| London ↔ Sydney round trip | ~250 to 300 ms |

The ones that matter most in interviews: memory is ~100× faster than SSD, a same-AZ hop is ~0.5 ms, cross-region is tens to hundreds of milliseconds, and the speed of light can't be optimised away.

### Throughput versus latency

- **Batching** raises throughput and adds latency (messages wait to fill a batch). Kafka's `linger.ms` is exactly this dial.
- **Parallelism** cuts latency for independent work, at the cost of more concurrent resource use.
- **Overload** raises throughput only until queues form; after that, latency rises and throughput collapses (retries, timeouts, wasted work).

---

## Worked example: a latency budget

**Target:** the home feed should feel instant, about 1 second end to end on a mobile network.

```text
Mobile network + TLS, both ways          ~150–300 ms   (we don't control this)
Rendering and image loading on device    ~300 ms
API budget at the server                 → p99 200 ms
```

Now split the 200 ms server budget:

```text
Gateway + auth (JWT validated locally)       5 ms
Feed service logic + serialisation          10 ms
Read precomputed feed IDs from Redis         2 ms
Batch-fetch 20 posts from the post cache     5 ms
Cache misses → Postgres (indexed, batched)  20 ms   (only on misses)
Like counts from the counter service         5 ms   (in parallel with posts)
Headroom for GC, queueing, retries         ~150 ms
```

It fits, with plenty of headroom. Now check the alternative design, building the feed at read time:

```text
User follows 500 accounts → query recent posts for each → merge and sort
Even batched: hundreds of ms of database time, with a fat tail for heavy users
```

It doesn't fit. **The latency budget justified precomputing feeds (fan-out on write).** That's the move interviewers want: a number that forces a design decision.

---

## Reducing latency

### For the median

| Technique | How it helps | Cost |
|---|---|---|
| Cache (Redis, in-process) | Memory instead of disk and network | Staleness, memory |
| CDN / edge | Removes long-haul round trips | Staleness, cost |
| Precompute | Moves work from read time to write time | Write amplification |
| Denormalise | One read instead of joins | Duplication, update complexity |
| Parallelise independent calls | Total ≈ slowest call, not the sum | More concurrent load |
| Batch lookups | One round trip instead of N (fixes N+1) | Slightly more complex code |
| Connection reuse | Avoids TCP and TLS handshakes | Pool tuning |
| Co-locate | Same AZ for chatty services | Less fault isolation |
| Go async | Only the acknowledgement is on the critical path | Eventual consistency |

### For the tail

| Technique | How it helps | Cost |
|---|---|---|
| Timeouts | Bounds how long anyone waits | Some requests fail instead of being slow |
| Hedged requests | After the p95 time, send a duplicate to another replica; use the first reply | ~5% extra load; only for idempotent reads |
| Least-outstanding-requests load balancing | Avoids sending work to a server that's already slow | Needs L7 load balancing |
| Lower utilisation | Less queueing | Money |
| GC tuning (low-pause collectors) | Fewer long pauses | Memory, CPU |
| Isolate noisy workloads | Batch jobs don't steal resources from serving | More infrastructure |
| Pagination and limits | No request processes unbounded data | API constraints |

---

## Measuring latency correctly

- **Histograms, not averages.** Export bucket counts so percentiles can be computed across instances.
- **Measure at the right place.** Server-side latency excludes the network and client. Measure both, and real-user monitoring for the client view.
- **Separate by endpoint and status.** One slow endpoint hides in an aggregate.
- **Coordinated omission.** A load test that waits for each response before sending the next under-reports latency during stalls, because it stops sending requests exactly when the system is slow. Use tools that send at a fixed rate (e.g. wrk2, Gatling's open-model injection) and correct for it.
- **Watch saturation alongside latency:** thread pool queue length, connection pool wait time, CPU throttling.

---

## Trade-offs

| Lower latency through... | Costs you |
|---|---|
| Caching | Staleness, invalidation complexity, memory |
| Precomputing | Write amplification, storage, harder updates |
| Async processing | Eventual consistency, more moving parts |
| More headroom | Money |
| Hedged requests | Extra load, idempotent reads only |
| Strong consistency avoided | Possible stale reads (PACELC) |
| Multi-region | Data replication complexity, conflict handling |

---

## In Spring Boot

**Measure percentiles with histograms:**

```java
@Configuration
class MetricsConfig {
    @Bean
    MeterFilter latencyHistograms() {
        return new MeterFilter() {
            @Override
            public DistributionStatisticConfig configure(Meter.Id id, DistributionStatisticConfig config) {
                if (id.getName().startsWith("http.server.requests")) {
                    return DistributionStatisticConfig.builder()
                            .percentilesHistogram(true)                           // aggregatable in Prometheus
                            .serviceLevelObjectives(Duration.ofMillis(200).toNanos())
                            .build()
                            .merge(config);
                }
                return config;
            }
        };
    }
}
```

In Prometheus: `histogram_quantile(0.99, sum by (le) (rate(http_server_requests_seconds_bucket{uri="/api/v1/feed"}[5m])))`.

**Parallelise independent calls with a deadline:**

```java
@Service
class FeedAssembler {
    private final ExecutorService io = Executors.newVirtualThreadPerTaskExecutor();

    FeedPage assemble(long userId, List<Long> postIds) {
        CompletableFuture<List<Post>> posts =
                CompletableFuture.supplyAsync(() -> postClient.batchGet(postIds), io)
                        .orTimeout(150, TimeUnit.MILLISECONDS);
        CompletableFuture<Map<Long, Long>> likes =
                CompletableFuture.supplyAsync(() -> counterClient.likeCounts(postIds), io)
                        .completeOnTimeout(Map.of(), 50, TimeUnit.MILLISECONDS);   // optional data: degrade, don't fail

        return posts.thenCombine(likes, FeedPage::new).join();
    }
}
```

The total is roughly the slower of the two calls, not the sum, and the optional like counts can't drag the page past its budget.

---

## Failure modes

| What happens | Mechanism | Detection | Mitigation |
|---|---|---|---|
| A slow dependency takes the service down | Little's Law: in-flight requests pile up, pools exhaust | Pool usage, queue length, rising p99 everywhere | Timeouts, bulkheads, circuit breakers |
| p99 spikes every few minutes | GC pauses, cron jobs, cache expiry waves | Latency heatmaps aligned with GC logs and job schedules | GC tuning, spread jobs, jitter TTLs |
| Latency fine in tests, bad in production | Small data, no concurrency, coordinated omission in the load test | Compare production histograms with test results | Test with production-like data and open-model load |
| p99 rises while CPU is "only" 75% | Queueing near saturation, CPU throttling in containers | Throttling metrics, run-queue length | More headroom, fix limits |
| Retries make latency worse | Retry storms add load to the slow component | Retry rate metrics | Retry budgets, backoff with jitter |

---

## At scale: what changes

- **10x traffic:** queueing effects dominate. Keep utilisation targets, autoscale before saturation, and watch pool limits.
- **More services per request:** tail amplification becomes the main problem, so track p99.9 for high fan-out services and use hedging selectively.
- **Global users:** physics. Edge caching, regional read replicas, and accepting eventual consistency for reads (PACELC).
- **Bigger customers:** per-tenant latency SLOs, pagination everywhere, and isolating heavy tenants.

---

## The follow-up ladder

1. **"Why p99 and not average?"** → Averages hide the slow requests, and each user makes many requests, so the tail is what users feel.
2. **"Why would p99 be so much worse than p50?"** → Cache misses, GC, queueing bursts, big tenants, retransmits; and fan-out makes the backend's tail the page's typical latency.
3. **"How would you cut the tail?"** → Timeouts, least-outstanding load balancing, more headroom, and hedged requests for idempotent reads after the p95 time.
4. **"What does hedging cost, and when is it dangerous?"** → A few percent more load, and it's unsafe for non-idempotent operations. Under overload it adds load exactly when the system can least afford it, so cap it with a budget.

---

## Defend it

> "Feed reads are the main path, so I'd target p99 under 200 ms at the API, which leaves room for the mobile network and rendering inside a roughly one-second page load. I use p99 because each session makes many requests and pages fan out to several services, so the tail is what users feel. Building the feed at read time would blow that budget for users who follow hundreds of accounts, so I'd precompute feeds and serve them from Redis, parallelise hydration, and give optional data like like counts a short timeout so it degrades instead of failing."

---

## Common mistakes

- Quoting averages, or a number without a percentile.
- Averaging percentiles across hosts.
- Setting a latency target on an upload whose duration depends on the user's bandwidth. Target the acknowledgement or the processing time instead.
- Forgetting that strongly consistent and cross-region writes pay network round trips.
- Running hot (90% utilisation) and being surprised by the tail.
- Load tests with coordinated omission and toy data.

---

## Check yourself

<details>
<summary>1. Your service handles 2,000 req/s at 50 ms. A downstream slows down and your latency becomes 500 ms. Your thread pool has 200 threads. What happens?</summary>

By Little's Law you now need 2,000 × 0.5 = 1,000 concurrent requests, but only 200 threads exist. Requests queue, latency grows further, and the service fails even for endpoints that don't use that downstream. Tight timeouts and a bulkhead for that dependency prevent it.
</details>

<details>
<summary>2. Why can a backend's p99 become a frontend's p50?</summary>

Fan-out. A page that makes many backend calls and waits for all of them hits at least one call's slow tail with high probability: with 100 calls, about 63% of page loads include a p99-or-worse call.
</details>

<details>
<summary>3. Average CPU is 75% and p99 has tripled since last month, though p50 barely moved. What's likely going on?</summary>

Queueing near saturation: as utilisation rises, waiting time grows non-linearly and the tail grows fastest. Bursts push instantaneous utilisation to 100%. In containers, CPU throttling against limits makes it worse. Add capacity or headroom, and check throttling metrics.
</details>

<details>
<summary>4. How many database connections does a service need at 600 queries/s with a 5 ms average query time?</summary>

Little's Law: 600 × 0.005 = 3 connections busy on average. Allow headroom for bursts and variance, say 10 to 20, not hundreds. Oversized pools can overload the database and make throughput worse.
</details>

<details>
<summary>5. When are hedged requests a bad idea?</summary>

For non-idempotent operations (they could run twice), and under overload, where duplicates add load exactly when the system is struggling. Use them only for idempotent reads, triggered after roughly the p95 time, with a cap on the extra load.
</details>

<details>
<summary>6. Your load test shows p99 of 80 ms, but production shows 600 ms at similar throughput. Name three possible reasons.</summary>

Coordinated omission in the load test (it stops sending during stalls), test data far smaller than production (indexes and caches fit in memory), and missing concurrency effects in production (lock contention, connection pool waits, noisy neighbours, GC under real allocation rates).
</details>

---

## Recap

- Latency = network + queueing + processing + dependencies. Queueing is the term that explodes.
- Little's Law (L = λ × W) explains thread-pool exhaustion and sizes pools.
- State latency as percentiles; aggregate histograms, never averages of percentiles.
- Fan-out and serial chains amplify the tail, so large systems target p99 or p99.9.
- Latency grows non-linearly near saturation: keep headroom.
- Justify targets from human perception, then build a budget; if it doesn't fit, the design changes.
- Cut the median with caching, precomputation and parallelism; cut the tail with timeouts, smart load balancing, headroom and hedging.

---

**Next: [Lesson 2, Availability, SLIs, SLOs and error budgets](02-availability-and-slos.md)**
