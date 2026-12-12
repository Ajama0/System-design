# Lesson 24: Rate limiting

> ← [Lesson 23, Backpressure and load shedding](23-backpressure-and-load-shedding.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 25, Concurrency control and contention](25-concurrency-control.md) →

## What you'll learn

- Why rate limit, what to limit by, and where in the stack limits belong
- Five algorithms in detail (token bucket, leaky bucket, fixed window, sliding log, sliding window counter) with their trade-offs
- Distributed rate limiting: atomicity, accuracy, latency and failure behaviour
- Rate limiting versus concurrency limiting versus quotas
- Client-facing behaviour: headers, 429s and well-behaved clients

---

## Why it matters

Rate limiting protects services from abuse, runaway clients, noisy neighbours and accidental overload, and it enforces commercial quotas. It's also a classic standalone interview question ("design a rate limiter") that tests algorithms, distributed state, atomicity and failure handling in one problem.

The senior details: choosing the algorithm for the traffic shape, making the check atomic across many gateways, keeping it under a couple of milliseconds, and deciding what happens when the limiter's own storage is down.

---

## The concept

### Why limit

| Goal | Example |
|---|---|
| Protect capacity | Stop one client from consuming all database connections |
| Fairness | One tenant's batch job shouldn't slow everyone else |
| Abuse prevention | Credential stuffing, scraping, enumeration of IDs |
| Cost control | Expensive operations (LLM calls, SMS) |
| Commercial quotas | Free tier: 1,000 calls/day; paid: 100,000 |

### What to limit by

- **API key or user ID:** the normal choice for authenticated traffic.
- **IP address:** for anonymous traffic and login endpoints, but NAT, corporate proxies and mobile carriers put many users behind one IP, and attackers rotate IPs.
- **Tenant:** for B2B fairness.
- **Endpoint or operation cost:** a search may cost 10 tokens, a profile read 1.
- Combinations: per user per endpoint, plus a global per-tenant ceiling.

### Where limits live

```mermaid
flowchart LR
    C["Clients"] --> E["Edge / CDN / WAF<br/>coarse per-IP limits, DDoS"]
    E --> GW["API gateway<br/>per key / tenant quotas"]
    GW --> S["Service<br/>concurrency limits, per-operation limits"]
    S --> D["Dependencies<br/>client-side limits for third-party APIs"]
```

Defence in depth: cheap, coarse limits at the edge; precise quotas at the gateway; self-protection (concurrency limits, load shedding) inside each service; and outbound limits so you respect third-party APIs' limits.

### The algorithms

**1. Token bucket**

A bucket holds up to **B** tokens and refills at **R** tokens per second. Each request takes one token (or more for expensive requests). No token, request rejected.

```text
capacity B = 10, refill R = 1/s
t=0: 10 tokens → burst of 10 requests allowed → 0 tokens
t=1: 1 token   → 1 request allowed
t=60 (idle):   bucket full again at 10
```

- Allows **bursts** up to B while enforcing an average rate R.
- State per key: token count and last refill timestamp. Tiny.
- Refill is computed lazily on each request: `tokens = min(B, tokens + (now − last) × R)`.
- The most common choice (AWS API Gateway, Stripe, Spring Cloud Gateway's Redis limiter).

**2. Leaky bucket**

Requests enter a queue that drains at a fixed rate; when the queue is full, new requests are dropped.

- Produces a **smooth output rate**, ideal for protecting a downstream that can't take bursts (e.g. a third-party API with strict per-second limits).
- Bursts are delayed (queueing latency) or dropped.

**3. Fixed window counter**

Count requests per key per calendar window (e.g. per minute). Reject above the limit.

```text
Limit 100/min
12:00:59 → 100 requests (allowed)
12:01:00 → 100 requests (allowed)
→ 200 requests within ~1 second
```

- Simplest: one counter with `INCR` and an expiry.
- **Boundary burst:** up to 2× the limit around window edges.

**4. Sliding window log**

Store a timestamp per request (e.g. a Redis sorted set); count timestamps within the last window; remove older ones.

- Exact.
- Memory grows with the limit (every request stored), so expensive for high limits.

**5. Sliding window counter**

Keep counts for the current and previous fixed windows, and weight the previous one by how much of it overlaps the sliding window:

```text
estimate = current_count + previous_count × (1 − elapsed_fraction_of_current_window)
Limit 100/min; previous minute 80; current minute 30; 25% into current minute
estimate = 30 + 80 × 0.75 = 90 → allowed
```

- Close to exact, with two counters per key.
- A good choice when you need "N per rolling window" semantics cheaply.

| Algorithm | Bursts | Accuracy | Memory per key | Typical use |
|---|---|---|---|---|
| Token bucket | Allowed up to B | Good | 2 numbers | API rate limits |
| Leaky bucket | Smoothed (queued) | Good | Queue | Shaping outbound traffic |
| Fixed window | 2× at boundaries | Approximate | 1 counter | Simple quotas (per day) |
| Sliding log | None | Exact | 1 entry per request | Low limits needing precision (login attempts) |
| Sliding window counter | Minimal | Near exact | 2 counters | Rolling-window limits |

### Distributed rate limiting

With 50 gateway instances, each request may hit a different instance, so the counter must be shared or coordinated.

**Option A: central store (Redis), atomic per request**
- Each check runs one atomic operation: a Lua script (Redis executes scripts atomically), or `INCR` with `EXPIRE` for fixed windows.
- Accurate; costs a network round trip (~0.5 to 1 ms) and makes Redis a dependency of every request.
- Shard by key across a Redis Cluster so load spreads.

**Option B: local limits**
- Each instance enforces `global_limit / instance_count`.
- No network hop; inaccurate when traffic is unevenly spread across instances or instance counts change.

**Option C: hybrid (local batches)**
- An instance takes a batch of tokens from Redis (e.g. 50 at a time) and spends them locally, refilling when low.
- Far fewer Redis calls, slight overshoot possible. Good for very hot keys.

**Race conditions** are the classic bug: "read the counter, check it, write it back" from two gateways lets both through. The check and the update must be **one atomic operation**.

**Clock skew:** if the token bucket uses each gateway's clock, skew between gateways causes over- or under-refill. Use the Redis server's time inside the script (`redis.call('TIME')`).

### Failure behaviour: fail open or fail closed?

If Redis is slow or down:
- **Fail open:** allow requests (optionally with a local fallback limit). Protects availability; limits are briefly unenforced.
- **Fail closed:** reject requests. Protects the backend and quotas; turns a Redis outage into a full outage.

Most user-facing APIs fail open with a conservative local limit and an alert. Security-sensitive limits (login attempts, OTP verification) may fail closed.

Always put a **short timeout** (a few milliseconds) on the limiter call, so a slow Redis doesn't add latency to every request.

### Rate limits vs concurrency limits vs quotas

| | Limits | Protects against |
|---|---|---|
| Rate limit | Requests per unit time | Bursty or excessive request rates |
| Concurrency limit | Requests in flight at once | Slow requests piling up (a few expensive requests can overload a service at a low rate) |
| Quota | Total usage per period (day, month) | Commercial overuse |

Services protect themselves best with **concurrency limits** (or adaptive limits based on latency), because rate alone doesn't capture request cost.

### Client-facing behaviour

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 2
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 2
```

- Return **429** with `Retry-After`, plus remaining-quota headers so clients can pace themselves.
- Well-behaved clients back off with jitter and respect `Retry-After`.
- Return 503 (not 429) when you're shedding load because the service itself is overloaded, rather than because the client exceeded its limit.

---

## Worked example: a public API

**Requirements:** free tier 10 req/s burst 20; paid tier 200 req/s burst 400; 500,000 req/s overall across 80 gateway instances; limiter adds < 2 ms p99.

1. **Edge:** WAF with per-IP limits for anonymous and abusive traffic.
2. **Gateway:** token bucket per API key, rules loaded from a config store and cached locally (refreshed every 30 s).
3. **State:** Redis Cluster sharded by API key; one Lua script per request; 3 ms client timeout.
4. **Hot keys:** for the largest paid customers, gateways take batches of 100 tokens locally.
5. **Failure:** if Redis times out, fail open with a local bucket at `limit / instance_count` and raise an alert.
6. **Expensive endpoints:** cost-weighted tokens (search costs 5).
7. **Services:** adaptive concurrency limits behind the gateway, shedding with 503 when overloaded.

Capacity check: 500,000 checks/s spread across a Redis Cluster at ~100,000 ops/s per node → 6 to 10 primaries plus replicas.

---

## Trade-offs

| Choice | Gain | Cost |
|---|---|---|
| Central Redis | Accurate global limits | Latency and a dependency on every request |
| Local limits | No network hop | Inaccuracy with uneven traffic |
| Local batches | Few Redis calls | Small overshoot |
| Fail open | Availability | Temporary unenforced limits |
| Fail closed | Protection | Limiter outage becomes an API outage |
| Token bucket | Bursts allowed, simple | Two parameters to tune |
| Sliding log | Exact | Memory per request |

---

## In Spring Boot

**Token bucket as a Redis Lua script (using Redis server time):**

```lua
-- KEYS[1] = bucket key; ARGV[1] = capacity; ARGV[2] = refill per second; ARGV[3] = cost
local t = redis.call('TIME')
local now = tonumber(t[1]) * 1000 + math.floor(tonumber(t[2]) / 1000)   -- ms

local capacity = tonumber(ARGV[1])
local rate     = tonumber(ARGV[2])
local cost     = tonumber(ARGV[3])

local tokens = tonumber(redis.call('HGET', KEYS[1], 'tokens') or capacity)
local ts     = tonumber(redis.call('HGET', KEYS[1], 'ts') or now)

tokens = math.min(capacity, tokens + (now - ts) / 1000 * rate)
local allowed = tokens >= cost
if allowed then tokens = tokens - cost end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity / rate * 1000) + 1000)
return allowed and 1 or 0
```

**A filter that applies it, failing open with a local fallback:**

```java
@Component
class RateLimitFilter extends OncePerRequestFilter {
    private final StringRedisTemplate redis;
    private final RedisScript<Long> script =
            RedisScript.of(new ClassPathResource("token_bucket.lua"), Long.class);
    private final LocalLimiter fallback = new LocalLimiter();   // e.g. Bucket4j in-memory, conservative

    RateLimitFilter(StringRedisTemplate redis) { this.redis = redis; }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String key = apiKeyOf(req);
        Plan plan = plans.forKey(key);                        // cached rules

        boolean allowed;
        try {
            Long r = redis.execute(script, List.of("rl:" + key),
                    String.valueOf(plan.burst()), String.valueOf(plan.perSecond()), "1");
            allowed = r != null && r == 1L;
        } catch (DataAccessException redisUnavailable) {
            allowed = fallback.tryAcquire(key, plan);         // fail open, but not unlimited
            metrics.counter("ratelimit.fallback").increment();
        }

        if (!allowed) {
            res.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            res.setHeader("Retry-After", "1");
            return;
        }
        chain.doFilter(req, res);
    }
}
```

Configure a short command timeout on the Redis client (e.g. Lettuce `spring.data.redis.timeout: 5ms` for this connection) so a slow Redis triggers the fallback quickly. For production, libraries like **Bucket4j** (with a Redis or JCache backend) or **Spring Cloud Gateway's `RequestRateLimiter`** implement this robustly.

---

## Failure modes

| Failure | Cause | Fix |
|---|---|---|
| Limits exceeded under concurrency | Non-atomic read-check-write | Single atomic script or `INCR` |
| 2× burst at window edges | Fixed windows | Token bucket or sliding window counter |
| Every request slowed | Limiter latency, Redis slow | Short timeouts, local batches, co-located Redis |
| Total outage when Redis fails | Fail closed by default | Fail open with local fallback for most endpoints |
| Legitimate users blocked | IP-based limits behind NAT | Limit by API key or user; IP only as a coarse layer |
| Hot key overloads one Redis shard | Huge customer on one key | Local token batches, split the key |
| Clients hammer after 429 | No `Retry-After`, bad client retry logic | Headers, documented backoff, SDK support |

---

## At scale: what changes

- Global limits across regions: either per-region budgets (simple, slightly inaccurate) or async reconciliation between regions.
- Adaptive limits that tighten automatically when backend latency rises.
- Usage metering for billing becomes a separate, exact pipeline (stream processing), distinct from real-time limiting.
- Bot detection and behavioural signals complement simple rate limits at the edge.

---

## The follow-up ladder

1. **"Which algorithm?"** → Token bucket: it allows short bursts while enforcing the average rate, with two numbers of state per key.
2. **"You have 80 gateways. How do they share limits?"** → Buckets live in a Redis Cluster sharded by API key, updated by one atomic Lua script per request.
3. **"Why a script and not get-then-set?"** → Concurrent gateways would both read the same count and both allow the request; the script runs atomically in Redis.
4. **"Redis goes down. What happens?"** → We fail open with a conservative local limit per gateway and alert, because blocking all traffic would be worse than briefly exceeding quotas. Login-attempt limits fail closed.
5. **"One customer sends 50,000 req/s."** → Their gateways take token batches locally instead of calling Redis per request, accepting a small overshoot.

---

## Defend it

> "Token buckets per API key and rule, burst 100 and 50 per second sustained, stored in a Redis Cluster sharded by key and updated by a single atomic Lua script using Redis time, so concurrent gateways can't overspend and clock skew doesn't matter. Over the limit returns 429 with Retry-After and remaining-quota headers. The limiter call has a few-millisecond timeout; if Redis is unavailable we fail open with a conservative local limit, except for security-sensitive limits like login attempts, which fail closed. Very hot keys take token batches locally."

---

## Common mistakes

- Read-then-write counters without atomicity.
- Ignoring the fixed-window boundary burst.
- Not deciding fail-open versus fail-closed.
- Limiting only by IP.
- No timeout on the limiter call.
- Using rate limits where concurrency limits are what protects the service.

---

## Check yourself

<details>
<summary>1. A fixed window allows 100 requests per minute. How can a client send 200 in about one second?</summary>

100 at 12:00:59 and 100 at 12:01:00: each window sees only 100. Token bucket or sliding window counters avoid this.
</details>

<details>
<summary>2. Why must the token bucket update be a single atomic operation in Redis?</summary>

Two gateways could both read "1 token left", both allow their request and both write 0, letting two requests through. A Lua script runs atomically, so reads and writes can't interleave.
</details>

<details>
<summary>3. Why use the Redis server's clock in the script?</summary>

Gateway clocks drift relative to each other. If each gateway supplies its own timestamp, refills are computed inconsistently, over- or under-crediting tokens. Using one clock (Redis's) removes the skew.
</details>

<details>
<summary>4. A service handles 1,000 cheap requests/s fine but falls over at 50 req/s of an expensive report endpoint. What kind of limit is missing?</summary>

A concurrency limit (or cost-weighted limits). Rate alone doesn't capture that each report request holds resources for seconds; limiting concurrent report requests protects the service.
</details>

<details>
<summary>5. When would you fail closed?</summary>

For security-sensitive limits where unlimited attempts are dangerous, such as login, password reset or one-time-code verification, and for paid third-party operations where overspending is costly.
</details>

---

## Recap

- Limit by key, user or tenant (IP only as a coarse layer), at the edge, gateway and service.
- Token bucket for bursts with an average rate; leaky bucket to smooth output; sliding window counter for rolling limits.
- Distributed limits need atomic updates in a shared store, a short timeout, and a clear fail-open or fail-closed policy.
- Batch tokens locally for hot keys; use server time to avoid skew.
- Concurrency limits protect services from expensive requests; quotas enforce commercial plans.
- Return 429 with `Retry-After` and quota headers.

---

**Next: [Lesson 25, Concurrency control and contention](25-concurrency-control.md)**
