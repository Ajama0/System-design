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

## Defend it

> "The ingestion API writes to Kafka, so a slow processor shows up as consumer lag, not memory growth. We alert on lag and autoscale consumers on it. If we're overloaded at the edge, we shed load with fast 429s and Retry-After rather than queueing unboundedly, starting with low-priority traffic."

## Common mistakes

- "Just add a queue" without saying what happens when it's full.
- Unbounded in-memory queues (an OutOfMemoryError waiting to happen).
- Assuming Kafka fixes a consumer that is permanently slower than its producers.

---

**Next: [Lesson 24, Rate limiting](24-rate-limiting.md)**
