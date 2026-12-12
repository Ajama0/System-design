# Lesson 23: Backpressure and load shedding

> ← [Lesson 22, Resilience: timeouts, retries, circuit breakers, bulkheads](22-resilience-patterns.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 24, Rate limiting](24-rate-limiting.md) →

## Why it matters

When producers outpace consumers, the excess has to go somewhere. Unbounded buffers just delay the crash and hide it. Senior designs make overload show up as controlled slowing, rejection or lag.

## The options when a consumer can't keep up

1. **Slow the producer** (true backpressure): blocking a full bounded queue, reactive `request(n)`, TCP flow control, Kafka's pull model.
2. **Buffer, but bounded:** absorb spikes up to a limit.
3. **Shed load:** reject early with 429 or 503 (and `Retry-After`), drop low-priority work.
4. **Scale the consumer.**

**Kafka gives you backpressure for free:** consumers pull at their own pace, and a slow consumer just builds **lag** that Kafka stores on disk. Alert on lag and autoscale on it. But a queue only absorbs spikes: if input is permanently faster than processing, lag grows forever.

**Load shedding** protects the service: once concurrency or queueing time exceeds a threshold, reject new requests quickly instead of accepting everything and failing slowly. Shed the least important traffic first (background jobs before checkout).

## In Spring Boot

A bounded executor whose rejection policy pushes back on the submitter:

```java
@Bean
ThreadPoolTaskExecutor imageProcessingExecutor() {
    var executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(8);
    executor.setMaxPoolSize(8);
    executor.setQueueCapacity(500);                                         // bounded, never unbounded
    executor.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy()); // submitter slows down
    executor.setThreadNamePrefix("img-");
    return executor;
}
```

## Going deeper

### Overload is a when, not an if

Every system has a maximum throughput. Beyond it, without protection, **goodput** (useful completed work) collapses: requests queue, time out, get retried, and the system spends its capacity on work nobody will receive.

```text
Throughput
   │        ┌──────── with load shedding: stays near capacity
   │       ╱
   │      ╱ ╲
   │     ╱   ╲________ without: collapses (timeouts, retries, wasted work)
   │    ╱
   └──────────────────── Offered load
```

The goal of backpressure and load shedding is to keep goodput near capacity under overload, and recover quickly when it passes.

### Bounded queues everywhere

- Every queue (thread pool, HTTP server accept queue, connection pool waiters, in-memory buffers, message queues) must have a **bound** and a **policy** for when it's full.
- Unbounded queues turn overload into memory exhaustion and enormous latency: requests wait minutes and are processed after the client gave up.
- **Queue time is wasted time** for a request whose caller has timed out. Drop requests that have waited longer than their deadline (check on dequeue).

### Load-shedding strategies

| Strategy | How | Notes |
|---|---|---|
| Concurrency limit | Reject when in-flight requests exceed N | Simple, effective; N from Little's Law |
| **Adaptive concurrency** | Adjust N from observed latency (TCP-Vegas/AIMD style) | Tracks real capacity as it changes |
| Queue-time shedding | Reject requests that waited too long | Avoids processing dead requests |
| Priority shedding | Drop low-priority traffic first | Needs request classification (critical, normal, background) |
| CPU or latency based | Shed when utilisation or p99 crosses a threshold | Coarse; risk of oscillation |
| Client-side throttling | Clients reduce their own rate when they see rejections | Google's adaptive throttling: clients reject locally when backend accepts drop |

**Priorities** matter: during overload, a checkout request is worth far more than a recommendation refresh or a batch export. Tag requests by criticality and shed from the bottom.

### Rejecting well

- **Fast:** rejection must be cheap (before parsing bodies, before database calls).
- **Clear:** 503 with `Retry-After` for overload (429 is for a client exceeding its own limit).
- **Retry-safe:** clients must back off with jitter; otherwise shedding triggers a retry storm that keeps you overloaded.
- **Observable:** metrics for shed requests by reason and priority.

### Backpressure through the stack

- **TCP:** flow control windows slow senders automatically.
- **HTTP/2 / gRPC:** per-stream flow control.
- **Reactive streams** (Reactor, WebFlux): subscribers request `n` items; publishers never send more.
- **Kafka:** consumers pull; lag accumulates on disk instead of in memory.
- **Thread pools:** `CallerRunsPolicy` slows the submitter by making it do the work.
- **Bulkheads and pools:** acquisition timeouts fail fast when downstream capacity is exhausted.

### Recovery after overload

When the overload ends, systems often stay broken:
- Retry storms and reconnect storms keep load above capacity (**metastable failure**).
- Cold caches after a restart push more load onto databases.
- Autoscalers lag behind.

Recovery tools: retry budgets and jittered backoff, shedding until queues drain, gradual traffic ramp-up after an outage, warming caches before accepting full traffic, and admission control at the edge.

## Worked example

An order API with capacity ~4,000 req/s gets 10,000 req/s during a sale.

- **Edge:** per-client rate limits block abusive clients.
- **Service:** adaptive concurrency limit; requests classified as `checkout` (critical), `browse` (normal), `recommendations` (background).
- At overload: background requests are shed first (fast 503), then normal ones; checkout keeps its share.
- Requests that waited over 500 ms in the queue are dropped before processing (their callers' deadlines have passed).
- Clients back off with jitter on 503; the mobile app shows cached browse data.
- Goodput stays at ~4,000 req/s, mostly checkouts, instead of collapsing to near zero.

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Unbounded queue | Memory exhaustion, huge latency | Bound every queue |
| Processing requests whose caller gave up | Wasted capacity | Deadline checks on dequeue |
| Shedding triggers retry storm | Overload persists | Retry-After, client backoff with jitter, retry budgets |
| No priorities | Critical traffic shed with the rest | Criticality classes |
| Shedding too late | Collapse before limits engage | Adaptive limits, latency-based triggers |
| Metastable failure | System stays down after the trigger passes | Shed until queues drain, ramp traffic gradually |

## At scale: what changes

- Admission control at multiple layers (edge, gateway, service) coordinated by request criticality.
- Adaptive limits replace hand-tuned numbers.
- Overload testing (load tests past capacity) becomes routine, because recovery behaviour matters as much as peak throughput.

## The follow-up ladder

1. **"What happens when traffic exceeds capacity?"** → We shed load early with fast 503s and Retry-After, starting with low-priority traffic, so goodput stays near capacity.
2. **"Why not queue everything?"** → Queued requests wait past their callers' timeouts and are processed for nobody; unbounded queues exhaust memory.
3. **"How do you set the limit?"** → Adaptive concurrency based on observed latency, or from Little's Law using measured capacity.
4. **"After the spike ends, why might the system stay down?"** → Retry and reconnect storms keep load above capacity; jittered backoff, retry budgets and gradual ramp-up get it out.

---

## Defend it

> "The ingestion API writes to Kafka, so a slow processor shows up as consumer lag, not memory growth. We alert on lag and autoscale consumers on it. If we're overloaded at the edge, we shed load with fast 429s and Retry-After rather than queueing unboundedly, starting with low-priority traffic."

## Common mistakes

- "Just add a queue" without saying what happens when it's full.
- Unbounded in-memory queues (an OutOfMemoryError waiting to happen).
- Assuming Kafka fixes a consumer that is permanently slower than its producers.

---

## Check yourself

<details>
<summary>1. Why does throughput collapse under overload without shedding?</summary>

Requests queue until they time out; clients retry; the system spends capacity on requests whose callers have already given up, so useful completed work falls even as offered load rises.
</details>

<details>
<summary>2. 429 or 503 when shedding load?</summary>

503 (with Retry-After) when the service itself is overloaded; 429 when a specific client exceeded its own rate limit.
</details>

<details>
<summary>3. What's a metastable failure?</summary>

A failure state that persists after its trigger is gone, because the system's own behaviour (retries, reconnects, cold caches) keeps load above capacity. Breaking it needs shedding, backoff and gradual recovery.
</details>

<details>
<summary>4. How do priorities improve load shedding?</summary>

They let you drop low-value work (background refreshes, recommendations) first, preserving capacity for critical requests like checkout and login.
</details>

---

## Recap

- Overload is inevitable; the goal is to keep goodput near capacity.
- Bound every queue and drop requests whose deadline has passed.
- Shed early, cheaply and by priority, with 503 + Retry-After; prefer adaptive limits.
- Backpressure flows naturally through TCP, reactive streams, Kafka lag and bounded pools.
- Plan recovery: jittered backoff, retry budgets, gradual ramp-up, cache warming.

---

**Next: [Lesson 24, Rate limiting](24-rate-limiting.md)**
