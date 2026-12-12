# Lesson 1: Latency, throughput and percentiles

> ← [Lesson 0, The senior system design interview](../part-0-the-interview/00-the-senior-interview.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 2, Availability, SLIs, SLOs and error budgets](02-availability-and-slos.md) →

## Why it matters

Every latency target you write ("p99 < 200 ms") must be justified, and every design choice (cache, CDN, async processing) is ultimately about where time goes. If you can't explain where the milliseconds come from, you can't defend a latency budget.

## The concept

**Latency** is the time from a request being sent to the response arriving. It is the sum of every step on the path: network, queueing, processing and waiting on dependencies.

**Throughput** is how many requests are completed per unit of time. The two are related through **Little's Law**:

```
concurrent requests in flight = throughput × latency
```

At 1,000 requests per second and 200 ms latency, 200 requests are in flight at any moment. If latency doubles because a dependency slows down, you need twice the threads and connections, which is how a slow dependency exhausts a thread pool.

**Percentiles** describe the distribution. Sort 1,000 requests by duration: p50 is the 500th, p99 is the 990th.

- p50 is the typical experience. p99 and p99.9 are the tail.
- Averages hide the tail. An average of 80 ms can contain 1% of requests taking 3 seconds.
- **Fan-out amplifies the tail.** If a page calls 50 services in parallel, the page is as slow as the slowest call. The chance at least one of them is in its slowest 1% is `1 − 0.99^50 ≈ 40%`.
- **Queueing makes the tail explode near saturation.** As utilisation approaches 100%, waiting time grows non-linearly. That's why latency-sensitive services run at 50 to 70% utilisation.

## Numbers to know

| Operation | Rough time |
|---|---|
| Main memory reference | ~100 ns |
| Read 1 MB sequentially from memory | ~10 µs |
| SSD random read | ~16 to 100 µs |
| Round trip within one datacentre / availability zone | ~0.5 ms |
| Redis GET (same AZ, including network) | ~0.5 to 1 ms |
| Indexed Postgres point query | ~1 to 5 ms |
| Read 1 MB sequentially from SSD | ~1 ms |
| HDD seek | ~5 to 10 ms |
| S3 first-byte latency | ~tens of ms |
| London to US East round trip | ~70 to 80 ms |
| London to Sydney round trip | ~250 to 300 ms |

## Justifying a target

1. **Start from human perception.** About 100 ms feels instant, about 1 second keeps the user in flow, about 10 seconds loses their attention.
2. **Build a latency budget.** Split the end-to-end target across the request path and check it adds up. If it doesn't, the design must change (precompute, cache, go async).
3. **Separate reads from writes.** Reads that users wait on get tight targets. Slow work goes async and only the acknowledgement has a latency target.
4. **Respect physics.** No design gets a London-only deployment to answer Sydney in 50 ms. That forces a CDN, edge caching or multi-region.

## Trade-offs

| Lower latency through... | Costs you |
|---|---|
| Caching | Staleness, invalidation complexity, memory |
| Precomputing (fan-out on write) | Write amplification, storage |
| Async processing | Eventual consistency, more moving parts |
| Lower utilisation (more headroom) | Money |
| Hedged requests (send a duplicate after p95) | Extra load, only safe for idempotent reads |

## In Spring Boot

Measure percentiles, never averages. With Micrometer:

```java
@Configuration
class MetricsConfig {
    @Bean
    MeterFilter latencyPercentiles() {
        return new MeterFilter() {
            @Override
            public DistributionStatisticConfig configure(Meter.Id id, DistributionStatisticConfig config) {
                if (id.getName().startsWith("http.server.requests")) {
                    return DistributionStatisticConfig.builder()
                            .percentilesHistogram(true)          // histogram buckets, aggregatable across instances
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

Use histograms (not client-side percentiles) so you can compute p99 across all instances in Prometheus. **You cannot average percentiles from different hosts.**

## Defend it

> "Feed reads are the main path, so I'd target p99 under 200 ms at the API, leaving room for network and rendering inside a roughly 1 second page load. I use p99 because each session makes many requests and pages fan out, so the tail is what users actually feel. To hit that budget, reads can't do expensive joins at request time, so I'd precompute feeds and serve them from cache."

## Common mistakes

- Quoting averages, or a single number without a percentile.
- Setting a latency target on an upload whose duration depends on the user's bandwidth. Target the acknowledgement or the processing time instead.
- Forgetting that a CP or quorum write pays a network round trip, and cross-region pays tens of milliseconds.
- Averaging percentiles across hosts.

## Check yourself

<details>
<summary>1. Your service handles 2,000 RPS at 50 ms. A downstream slows down and your latency becomes 500 ms. Your thread pool has 200 threads. What happens?</summary>

By Little's Law you now need 2,000 × 0.5 = 1,000 concurrent requests, but only 200 threads exist. Requests queue, latency grows further, and the service fails even for endpoints that don't use that downstream. This is why you need tight timeouts and bulkheads (Lesson 22).
</details>

<details>
<summary>2. Why can a backend's p99 become a frontend's p50?</summary>

Fan-out. If one page makes many backend calls and waits for all of them, the probability that at least one call lands in its slow tail approaches certainty as the number of calls grows. The page's typical latency becomes the backend's tail latency.
</details>

<details>
<summary>3. When is p99.9 worth targeting over p99?</summary>

At very high traffic (0.1% of 50,000 RPS is still 50 slow requests per second), with high fan-out, or on latency-critical paths like payment authorisation where a slow request becomes a timeout with an unknown outcome.
</details>

---

**Next: [Lesson 2, Availability, SLIs, SLOs and error budgets](02-availability-and-slos.md)**
