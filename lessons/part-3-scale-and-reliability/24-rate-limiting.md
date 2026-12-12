# Lesson 24: Rate limiting

> ← [Lesson 23, Backpressure and load shedding](23-backpressure-and-load-shedding.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 25, Concurrency control and contention](25-concurrency-control.md) →

## Why it matters

Rate limiting protects services from abuse, noisy neighbours and accidental overload, and enforces quotas. "Design a rate limiter" is also a standalone interview question.

## Algorithms

| Algorithm | How it works | Pros | Cons |
|---|---|---|---|
| **Token bucket** | Bucket of capacity B refills at R tokens/s; each request takes a token | Allows bursts up to B, smooth average rate, tiny state | Two parameters to tune |
| Leaky bucket | Requests drain from a queue at a fixed rate | Smooth output rate | Bursts are queued or dropped, adds latency |
| Fixed window counter | Count per calendar window (per minute) | Simplest | 2× burst at window boundaries |
| Sliding window log | Store each request timestamp | Exact | Memory per request |
| **Sliding window counter** | Weighted mix of current and previous window counts | Accurate, small state | Approximation |

Token bucket is the usual default (used by API gateways and cloud providers).

## Distributed rate limiting

With many gateway instances, the counter must be shared:
- **Central Redis** with an atomic Lua script per request: accurate, adds ~1 ms and a dependency.
- **Local limits** per instance (global limit / instance count): no network hop, inaccurate when traffic is uneven.
- **Hybrid:** local token buckets that sync with Redis periodically.

Decide what happens if Redis is down: **fail open** (allow traffic, protect availability) or **fail closed** (reject, protect the backend). Usually fail open for user-facing APIs, with a local fallback limit.

Return `429 Too Many Requests` with `Retry-After` and `X-RateLimit-Remaining` style headers. Limit by user or API key, with IP as a fallback for anonymous traffic.

## In Spring Boot

Token bucket in Redis, made atomic with a Lua script:

```lua
-- KEYS[1] = bucket key, ARGV = capacity, refill_per_sec, now_ms, cost
local tokens = tonumber(redis.call('HGET', KEYS[1], 'tokens') or ARGV[1])
local ts = tonumber(redis.call('HGET', KEYS[1], 'ts') or ARGV[3])
local refill = (tonumber(ARGV[3]) - ts) / 1000 * tonumber(ARGV[2])
tokens = math.min(tonumber(ARGV[1]), tokens + refill)
local allowed = tokens >= tonumber(ARGV[4])
if allowed then tokens = tokens - tonumber(ARGV[4]) end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[3])
redis.call('PEXPIRE', KEYS[1], 60000)
return allowed and 1 or 0
```

```java
@Component
class RateLimiter {
    private final StringRedisTemplate redis;
    private final RedisScript<Long> script = RedisScript.of(new ClassPathResource("token_bucket.lua"), Long.class);

    RateLimiter(StringRedisTemplate redis) { this.redis = redis; }

    boolean tryAcquire(String clientId) {
        Long ok = redis.execute(script, List.of("rl:" + clientId),
                "100", "50", String.valueOf(System.currentTimeMillis()), "1");   // capacity 100, 50 tokens/s
        return ok != null && ok == 1L;
    }
}
```

Using the app server's clock is a simplification. Clock skew between instances makes refills slightly inaccurate; using Redis's `TIME` inside the script avoids that. Libraries such as Bucket4j implement this properly.

## Defend it

> "Token bucket per API key, 100-request burst and 50 per second sustained, stored in Redis and updated atomically with a Lua script so concurrent gateways can't overspend. Over the limit returns 429 with Retry-After. If Redis is unavailable we fail open with a conservative local limit, because blocking all traffic would be worse than briefly exceeding quotas."

## Common mistakes

- Read-then-write counters without atomicity (concurrent requests all pass).
- Fixed windows without acknowledging the boundary burst.
- Not deciding fail-open versus fail-closed.
- Limiting only by IP (NAT, mobile carriers and corporate proxies share IPs).

---

**Next: [Lesson 25, Concurrency control and contention](25-concurrency-control.md)**
