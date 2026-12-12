# Lesson 22: Resilience: timeouts, retries, circuit breakers, bulkheads

> ← [Lesson 21, Stateless services and horizontal scaling](21-stateless-and-horizontal-scaling.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 23, Backpressure and load shedding](23-backpressure-and-load-shedding.md) →

## Why it matters

In a distributed system, dependencies will be slow or down. Without protection, a slow dependency exhausts your threads and connections, and the failure cascades upstream until everything is down. This is one of the most common senior interview questions.

## How a slow dependency kills you

1. Each request blocks a thread waiting on the dependency.
2. The dependency goes from 50 ms to 30 s.
3. Threads and connection pools fill (Little's Law).
4. New requests queue and time out, even for endpoints that don't use that dependency.
5. Your callers now see you as slow, and the cascade continues.

Retries make it worse: every client retrying immediately multiplies load on a service that's already struggling (a **retry storm**).

## The patterns

| Pattern | What it does | Key settings |
|---|---|---|
| **Timeout** | Frees resources quickly. The first defence | Based on the dependency's normal p99, e.g. 300 ms to 2 s; respect an overall request deadline |
| **Retry with backoff and jitter** | Recovers from transient failures | 2 to 3 attempts, exponential backoff, random jitter, only for idempotent operations and transient errors (5xx, timeouts, 429) |
| **Circuit breaker** | Stops calling a failing dependency; fails fast | Open at, say, 50% failures over a window; half-open after a cooldown to test recovery |
| **Bulkhead** | Caps the resources one dependency can use | Separate thread pool or concurrency limit per dependency |
| **Fallback** | Returns something useful when a call fails | Cached data, a default, a partial response |
| **Retry budget** | Limits retries to a percentage of traffic | E.g. retries ≤ 10% of requests |

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate over threshold
    Open --> HalfOpen: after wait duration
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial calls fail
```

## Beyond patterns

- **Go async** where the user doesn't need the result now. A slow dependency becomes a growing queue, not failing requests.
- **Graceful degradation:** if recommendations fail, render the page without them.
- **Deadline propagation:** pass the remaining time budget downstream, so services don't work on requests the caller has already given up on.

## In Spring Boot

Resilience4j around a call to a pricing service:

```java
@Service
class PricingClient {
    private final RestClient rest;

    PricingClient(RestClient.Builder builder) {
        this.rest = builder.baseUrl("http://pricing-service").build();
    }

    @CircuitBreaker(name = "pricing", fallbackMethod = "cachedPrice")
    @Retry(name = "pricing")
    @Bulkhead(name = "pricing")
    public Price price(String sku) {
        return rest.get().uri("/prices/{sku}", sku).retrieve().body(Price.class);
    }

    private Price cachedPrice(String sku, Throwable cause) {
        return priceCache.lastKnown(sku).orElseThrow(() -> new PricingUnavailableException(sku, cause));
    }
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      pricing:
        sliding-window-size: 50
        failure-rate-threshold: 50
        slow-call-duration-threshold: 1s
        slow-call-rate-threshold: 50
        wait-duration-in-open-state: 10s
  retry:
    instances:
      pricing:
        max-attempts: 3
        wait-duration: 100ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        enable-randomized-wait: true          # jitter
        retry-exceptions: [java.io.IOException, org.springframework.web.client.ResourceAccessException]
  bulkhead:
    instances:
      pricing:
        max-concurrent-calls: 20
```

And always set client timeouts, which many HTTP clients don't do by default:

```java
@Bean
RestClientCustomizer timeouts() {
    var factory = new SimpleClientHttpRequestFactory();
    factory.setConnectTimeout(Duration.ofMillis(300));
    factory.setReadTimeout(Duration.ofSeconds(1));
    return builder -> builder.requestFactory(factory);
}
```

The annotation order matters. With Resilience4j's default aspect order, the retry wraps the circuit breaker, so each retry attempt is counted by the breaker. Check the order you intend.

## Defend it

> "Our threads block on the downstream, so when it slows down our pools exhaust and the failure cascades. I'd set tight timeouts from its p99, a circuit breaker to fail fast while it's unhealthy, a bulkhead so it can only use 20 concurrent calls, and retries with exponential backoff and jitter only for idempotent calls. The fallback is the last known cached value. If the call doesn't need to be synchronous, it goes behind a queue."

## Common mistakes

- No timeouts, or default infinite timeouts.
- Retrying non-idempotent operations (double charges).
- Retries at every layer of a deep call chain (3 × 3 × 3 = 27 attempts on the last service).
- Health checks that depend on the failing dependency, so every instance gets restarted.

## Check yourself

<details>
<summary>1. Why add jitter to backoff?</summary>

Without jitter, all clients that failed at the same time retry at the same moments, creating synchronised load spikes that keep the dependency down. Random jitter spreads the retries out.
</details>

<details>
<summary>2. What does a bulkhead protect that a circuit breaker doesn't?</summary>

A circuit breaker reacts after failures accumulate. A bulkhead limits concurrency from the start, so even before the breaker opens, a slow dependency can only consume its own small pool of threads, and the rest of the service keeps working.
</details>

---

**Next: [Lesson 23, Backpressure and load shedding](23-backpressure-and-load-shedding.md)**
