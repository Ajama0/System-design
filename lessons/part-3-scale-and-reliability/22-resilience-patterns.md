# Lesson 22: Resilience: timeouts, retries, circuit breakers, bulkheads

> ← [Lesson 21, Stateless services and horizontal scaling](21-stateless-and-horizontal-scaling.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 23, Backpressure and load shedding](23-backpressure-and-load-shedding.md) →

## What you'll learn

- How one slow dependency cascades into a full outage, step by step
- Timeouts and deadline propagation: how to choose values that actually protect you
- Retries done safely: backoff, jitter, retry budgets, and where in the stack to retry
- Circuit breakers, bulkheads and fallbacks: the mechanics and the tuning
- How the patterns combine, how to test them, and the senior-level failure stories behind them

---

## Why it matters

In a distributed system, dependencies **will** be slow or down: a database failover, a GC pause, a deploy, a noisy neighbour, a downstream bug. The question isn't whether, but what your service does when it happens. Without protection, a slow dependency ties up your threads and connections until your service fails for every request, then your callers fail the same way. Most large outages are cascades like this, often made worse by well-intentioned retries.

"A downstream service is slow and it's taking us down. What do you do?" is one of the most common senior questions, because the answer shows whether you understand both the mechanism and the fixes.

---

## The concept

### Anatomy of a cascading failure

```mermaid
sequenceDiagram
    participant U as Users (1,000 req/s)
    participant A as Service A (200 threads)
    participant B as Service B
    Note over B: B slows from 50 ms to 10 s
    U->>A: requests keep arriving
    A->>B: each call blocks a thread
    Note over A: Little's Law: 1,000 req/s × 10 s = 10,000 in flight<br/>but only 200 threads
    A--xU: queueing, timeouts, 503s on ALL endpoints
    Note over U: clients retry, adding more load
```

1. B gets slow (not down: slow is worse, because callers wait instead of failing fast).
2. A's threads and connection pool fill with calls waiting on B.
3. A can't serve anything, including endpoints that never touch B.
4. A's callers now see A as slow and the same thing happens to them.
5. Clients and services retry, multiplying load on B, which keeps it down.
6. Health checks fail, autoscalers or orchestrators restart instances, which lose warm caches and connections, making recovery slower.

Every pattern below breaks one link in this chain.

### Timeouts

The first and most important defence: **nothing waits forever.**

- **Connect timeout:** short (100 to 500 ms). Failing to connect is usually immediate or never.
- **Read/response timeout:** based on the dependency's **normal p99**, plus margin. If B's p99 is 300 ms, a 1 s timeout is reasonable; 30 s is not.
- **Pool acquisition timeout:** how long to wait for a free connection. Short, so pool exhaustion fails fast instead of queueing.
- **Overall request deadline:** the user-facing budget, e.g. 2 s. Inner timeouts must fit inside it.

**Deadline propagation:** if the caller has 800 ms left, pass that budget downstream (gRPC deadlines, a header like `X-Request-Deadline`). Each service uses `min(own timeout, remaining budget)` and skips work for requests whose caller has already given up. Otherwise services keep working on requests nobody will read.

**Default timeouts are often dangerous:** many HTTP clients default to infinite or very long read timeouts. Set them explicitly on every client.

### Retries

Retries recover from transient failures (a dropped connection, a brief failover, a 503 during a deploy). Done badly, they cause outages.

**Rules:**
1. **Only retry transient errors:** timeouts, connection failures, 502/503/504, 429 (respecting `Retry-After`). Never 400/401/403/404/422.
2. **Only retry idempotent operations,** or non-idempotent ones protected by an idempotency key.
3. **Limit attempts:** 2 to 3 total.
4. **Exponential backoff with jitter:**

   ```text
   delay = random(0, min(cap, base × 2^attempt))      ("full jitter")
   attempt 1: 0–100 ms, attempt 2: 0–200 ms, attempt 3: 0–400 ms ...
   ```

   Without jitter, clients that failed together retry together, producing synchronised waves.
5. **Retry budgets:** cap retries to a percentage of normal traffic (e.g. 10%). When the dependency is really down, retries stop amplifying load.
6. **Retry at one layer only.** If the gateway, service A and service B each retry three times, the last service sees up to 27 attempts per user request.

```text
Gateway (3 tries) → A (3 tries) → B (3 tries) → C
Worst case at C: 3 × 3 × 3 = 27 calls for one user request
```

Retry close to the failure (the caller of the flaky dependency) and make the other layers fail fast.

### Circuit breakers

A circuit breaker stops calling a dependency that's failing, so you fail fast (or fall back) instead of waiting on timeouts, and the dependency gets breathing room to recover.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure or slow-call rate over threshold<br/>(min number of calls reached)
    Open --> HalfOpen: after wait duration
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial calls fail
```

- **Closed:** calls pass through; outcomes are recorded in a sliding window (count-based or time-based).
- **Open:** calls fail immediately with a known exception (or go to a fallback) for a wait duration.
- **Half-open:** a few trial calls are allowed; success closes the breaker, failure reopens it.

**Tuning:**
- Count **slow calls** as failures (a dependency answering in 9 s is effectively down).
- Require a **minimum number of calls** before evaluating, so three failures at 3 a.m. don't open it.
- Scope breakers per dependency (and sometimes per endpoint or per shard/host), not globally.
- Expose breaker state as a metric and alert when breakers open.

### Bulkheads

Named after ship compartments: one flooded compartment doesn't sink the ship.

- Give each dependency its **own limited pool** of threads or concurrent calls (semaphores).
- When pricing is slow, it can only consume its 20 slots; the rest of the service keeps serving.
- Also apply at a coarser level: separate thread pools or instances for critical and non-critical traffic, separate connection pools per downstream, separate clusters for internal batch jobs and user traffic.

A circuit breaker reacts after failures accumulate. A bulkhead limits damage from the first second.

### Fallbacks and graceful degradation

When a call fails or the breaker is open, return something useful:

| Fallback | Example |
|---|---|
| Cached / last known value | Last known price, with a "may be outdated" flag |
| Default | Generic recommendations instead of personalised ones |
| Partial response | Product page without reviews |
| Queue for later | Accept the order as pending; charge asynchronously |
| Fail fast with a clear error | "Payments are temporarily unavailable" rather than a 30 s spinner |

Rules: the fallback must be **cheaper and more reliable** than the primary path (a fallback that calls another fragile service just moves the problem); and correctness-critical paths (payment authorisation) must **fail** rather than fake success.

### Other related tools

- **Hedged requests:** for idempotent reads, send a second request to another replica if the first hasn't answered by the p95 time. Cuts tail latency at the cost of a little extra load.
- **Rate limiting and load shedding** protect a service from its callers ([Lessons 23](23-backpressure-and-load-shedding.md) and [24](24-rate-limiting.md)).
- **Async decoupling:** if the user doesn't need the result now, put the work on a queue; a slow dependency becomes lag, not errors.
- **Caching dependency results** turns short outages into invisible ones.

### How they fit together

From outermost to innermost around one call:

```text
deadline check → bulkhead (concurrency limit) → circuit breaker → retry (with backoff, budget)
              → timeout per attempt → the call
              → on failure: fallback
```

Resilience4j's default aspect order is `Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( call ) ) ) ) )`, i.e. retries wrap the breaker, so each attempt is recorded by the breaker. Decide the order deliberately; the configuration below shows a common setup.

---

## Worked example: product page calling four services

| Dependency | Criticality | Timeout | Retry | Breaker | Bulkhead | Fallback |
|---|---|---|---|---|---|---|
| Catalogue | Critical | 300 ms | 1 retry (idempotent GET) | Yes | 50 | None: return 503 (page can't render) |
| Pricing | Critical | 200 ms | 1 retry | Yes | 30 | Last known price from Redis, flagged |
| Reviews | Optional | 150 ms | None | Yes | 10 | Hide the reviews section |
| Recommendations | Optional | 100 ms | None | Yes | 10 | Static bestsellers list |

Calls to independent services run **in parallel**, so the page takes roughly the slowest critical call, and optional calls can't push it past budget. If reviews goes down completely: its breaker opens within seconds, calls fail instantly, the bulkhead means it never held more than 10 threads, and the page renders without reviews. Users barely notice.

---

## Trade-offs

| Pattern | Gain | Cost |
|---|---|---|
| Tight timeouts | Fast failure, freed resources | Some slow-but-successful calls become errors |
| Retries | Recover transient failures | Extra load; duplicates without idempotency |
| Circuit breaker | Fail fast, protect the dependency | Brief false-open periods; tuning |
| Bulkhead | Isolates failures | Unused reserved capacity; tuning per dependency |
| Fallbacks | Availability | Stale or degraded results; extra code paths to test |
| Hedging | Lower tail latency | Extra load; idempotent reads only |

---

## In Spring Boot

**Resilience4j around a dependency, with a fallback:**

```java
@Service
class PricingClient {
    private final RestClient rest;
    private final PriceCache priceCache;

    PricingClient(RestClient.Builder builder, PriceCache priceCache) {
        this.rest = builder.baseUrl("http://pricing-service").build();
        this.priceCache = priceCache;
    }

    @Bulkhead(name = "pricing")
    @CircuitBreaker(name = "pricing", fallbackMethod = "lastKnownPrice")
    @Retry(name = "pricing")
    public Price price(String sku) {
        Price p = rest.get().uri("/prices/{sku}", sku).retrieve().body(Price.class);
        priceCache.remember(sku, p);
        return p;
    }

    private Price lastKnownPrice(String sku, Throwable cause) {
        return priceCache.lastKnown(sku)
                .map(Price::markStale)
                .orElseThrow(() -> new PricingUnavailableException(sku, cause));
    }
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      pricing:
        sliding-window-type: TIME_BASED
        sliding-window-size: 30                 # seconds
        minimum-number-of-calls: 20
        failure-rate-threshold: 50
        slow-call-duration-threshold: 500ms
        slow-call-rate-threshold: 50
        wait-duration-in-open-state: 10s
        permitted-number-of-calls-in-half-open-state: 5
        record-exceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
          - org.springframework.web.client.HttpServerErrorException
        ignore-exceptions:
          - org.springframework.web.client.HttpClientErrorException   # 4xx is the caller's problem
  retry:
    instances:
      pricing:
        max-attempts: 2
        wait-duration: 100ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        enable-randomized-wait: true
        retry-exceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
  bulkhead:
    instances:
      pricing:
        max-concurrent-calls: 30
        max-wait-duration: 0                   # don't queue: fail fast when full
```

**Timeouts on the HTTP client (never rely on defaults):**

```java
@Bean
RestClientCustomizer pricingTimeouts() {
    var factory = new SimpleClientHttpRequestFactory();
    factory.setConnectTimeout(Duration.ofMillis(300));
    factory.setReadTimeout(Duration.ofMillis(500));
    return builder -> builder.requestFactory(factory);
}
```

**Database protection:** set HikariCP's `connection-timeout` low (e.g. 1 to 2 s) and a `statement_timeout` in Postgres, so a slow database can't hold every request thread indefinitely.

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      connection-timeout: 1500
      data-source-properties:
        options: "-c statement_timeout=2000"
```

---

## Testing resilience

- **Unit/integration tests** with fault-injecting stubs (WireMock delays and 503s; Toxiproxy for latency and dropped connections).
- **Load tests with a degraded dependency:** confirm the bulkhead holds and the rest of the service stays healthy.
- **Chaos experiments** in staging and, carefully, production: kill instances, add latency, fail an AZ.
- **Game days:** practise the incident, including the human response.

If you've never seen your circuit breaker open, you don't know that it works.

---

## Failure modes

| Failure | Cause | Fix |
|---|---|---|
| Whole service down when one dependency slows | No timeouts or shared pools | Timeouts, bulkheads |
| Dependency can't recover | Retry storm | Backoff with jitter, retry budgets, breakers |
| Duplicate charges | Retrying non-idempotent calls | Idempotency keys or no retry |
| 27× load amplification | Retries at every layer | Retry at one layer |
| Breaker flaps open and closed | Thresholds too sensitive, no minimum calls | Minimum calls, time-based windows |
| Fallback causes a second outage | Fallback calls another fragile service | Fallbacks must be local and cheap |
| Restart storm | Liveness probes include dependencies | Liveness checks only the process itself |

---

## At scale: what changes

- A service mesh (Envoy, Istio) can apply timeouts, retries, outlier detection and circuit breaking uniformly, but the application still owns fallbacks and idempotency.
- **Adaptive concurrency limits** (adjusting limits from observed latency, as in Netflix's concurrency-limits library) replace hand-tuned bulkhead sizes.
- **Retry budgets and deadline propagation** become organisation-wide standards.
- **Cell-based architectures** limit how far any cascade can spread.

---

## The follow-up ladder

1. **"A downstream is slow and it's taking you down. Why?"** → Our threads block waiting on it; by Little's Law in-flight requests explode, pools exhaust, and every endpoint fails.
2. **"What do you do first?"** → Tight timeouts from its p99 so threads free quickly, and a bulkhead so it can only use a fixed number of concurrent calls.
3. **"Do you retry?"** → Only transient errors, only idempotent calls, at most once or twice, with exponential backoff and jitter, and only at this layer.
4. **"What stops you hammering it while it's down?"** → A circuit breaker opens on failure or slow-call rate and fails fast, returning the last cached value, then half-opens to test recovery.
5. **"How do you know any of this works?"** → Fault-injection tests and chaos experiments, and metrics on breaker state, bulkhead rejections and fallback usage.

---

## Defend it

> "Our threads block on the downstream, so when it slows our pools exhaust and the failure spreads to every endpoint. I'd set timeouts from its p99, a bulkhead so it can use at most 30 concurrent calls, and a circuit breaker that counts slow calls as failures and fails fast to the last cached price. Retries only for transient errors on idempotent calls, with exponential backoff, jitter and a retry budget, and only at this layer so we don't multiply load. Optional dependencies degrade the page instead of failing it, and if the call doesn't need to be synchronous it goes behind a queue."

---

## Common mistakes

- No timeouts, or default infinite ones.
- Retrying non-idempotent operations.
- Retries at every layer.
- Retrying without jitter.
- Circuit breakers that ignore slow calls.
- Fallbacks that call other fragile services.
- Liveness probes that depend on downstreams.
- Never testing the failure path.

---

## Check yourself

<details>
<summary>1. Why is a slow dependency often worse than a dead one?</summary>

A dead one fails fast (connection refused), freeing resources immediately. A slow one holds threads and connections for the whole timeout, so in-flight requests pile up and exhaust your pools.
</details>

<details>
<summary>2. Why add jitter to exponential backoff?</summary>

Clients that failed at the same moment would otherwise retry at the same moments, creating synchronised load spikes that keep the dependency down. Jitter spreads retries out.
</details>

<details>
<summary>3. What does a bulkhead protect that a circuit breaker doesn't?</summary>

A breaker only opens after enough failures are recorded. A bulkhead limits concurrency from the start, so even before the breaker opens, a slow dependency can only consume its own small pool.
</details>

<details>
<summary>4. The gateway, service A and service B all retry three times. What's the worst-case load on service C for one user request, and what's the fix?</summary>

3 × 3 × 3 = 27 calls. Retry at one layer (closest to the flaky dependency), fail fast elsewhere, and use retry budgets.
</details>

<details>
<summary>5. Your circuit breaker never opens even though the dependency takes 8 seconds per call. Why?</summary>

It's probably only counting exceptions, and the calls eventually succeed. Configure slow-call thresholds so calls over, say, 500 ms count as failures, and set a timeout shorter than 8 seconds.
</details>

<details>
<summary>6. When should a fallback not be used?</summary>

When a degraded answer would be incorrect in a harmful way, such as payment authorisation or balance checks. Those should fail clearly so the caller can retry or abort, rather than proceed on fake data.
</details>

---

## Recap

- Cascades happen because waiting consumes threads and connections (Little's Law), and retries amplify load.
- Timeouts first, based on p99, inside an overall deadline that's propagated downstream.
- Retry only transient errors on idempotent calls, with backoff, jitter, budgets, at one layer.
- Circuit breakers fail fast and give dependencies room to recover; count slow calls.
- Bulkheads isolate each dependency's resource use from the start.
- Fallbacks degrade gracefully; correctness-critical paths fail clearly.
- Test failure paths deliberately.

---

**Next: [Lesson 23, Backpressure and load shedding](23-backpressure-and-load-shedding.md)**
