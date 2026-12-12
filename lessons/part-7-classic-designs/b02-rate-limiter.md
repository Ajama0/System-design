# B2: Distributed rate limiter

> ← [B1, URL shortener and Pastebin](b01-url-shortener-and-pastebin.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B3, News feed](b03-news-feed.md) →

## Requirements

- **Functional:** limit requests per client (user, API key, IP) per rule; return 429 with retry information; configurable rules.
- **Non-functional:** adds < 2 ms p99; highly available (the limiter must not take the API down); accurate enough (small overshoot acceptable); scales to millions of clients.

## Estimates

```
Traffic:  1M requests/s across the gateway fleet
State:    10M active clients × ~100 B per bucket ≈ 1 GB → fits in a Redis cluster
```

## High-level design

```mermaid
flowchart LR
    C["Clients"] --> GW["API gateways<br/>(limiter middleware)"]
    GW --> RC["Redis Cluster<br/>buckets by client key"]
    GW --> SVC["Backend services"]
    CFG["Rules config<br/>(DB + cache)"] --> GW
```

## Deep dive 1: algorithm

Token bucket per (client, rule): capacity B allows bursts, refill rate R sets the sustained limit. State is two numbers (tokens, last refill time). A sliding window counter is the alternative when you need precise per-window limits. See [Lesson 24](../part-3-scale-and-reliability/24-rate-limiting.md).

## Deep dive 2: atomicity and accuracy across gateways

- Read-modify-write from many gateways races, so each check is one atomic Lua script in Redis (read tokens, refill, decrement, write, set TTL).
- Use Redis server time inside the script to avoid gateway clock skew.
- Shard buckets across the Redis Cluster by client key; all of one client's state is on one node.
- **Hot clients** (one huge API customer) concentrate on one Redis node: give them local pre-allocated token batches (take 100 tokens at a time from Redis and spend them locally), accepting slight inaccuracy.

## Deep dive 3: failure behaviour

- Redis timeout of a few milliseconds; if Redis is unavailable, **fail open** with a conservative in-memory limit per gateway, and alert. Failing closed would turn a Redis blip into a total outage.
- Rules are cached in each gateway and refreshed periodically, so rule storage isn't on the hot path.

## What a senior adds

- Layers: coarse per-IP limits at the CDN/WAF for DDoS, per-key quotas at the gateway, and concurrency limits inside services for self-protection.
- Different limits per tier (free versus paid), and clear headers (`Retry-After`, remaining quota).

## Data model

```text
Rules (Postgres, cached in every gateway, refreshed every 30 s):
  rule_id, match (api_key / tenant / endpoint pattern), algorithm, capacity, refill_per_sec, cost

Buckets (Redis Cluster, one hash per client+rule, TTL ≈ time to refill):
  rl:{apiKey}:{ruleId} → { tokens: 37.5, ts: 1765530000123 }
```

The hash tag `{apiKey}` keeps all of one client's buckets in the same slot, so a request checking several rules can run one script.

## Request flow

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant R as Redis (client's shard)
    participant S as Service
    C->>G: request (API key)
    G->>G: match rules from local cache
    G->>R: EVALSHA token_bucket(keys, capacity, rate, cost)  [timeout 3 ms]
    alt allowed
        R-->>G: 1, remaining
        G->>S: forward
        S-->>C: response + RateLimit-Remaining
    else limited
        R-->>G: 0, retry-after
        G-->>C: 429 + Retry-After
    else Redis timeout
        G->>G: local fallback bucket (fail open, conservative)
    end
```

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Redis shard down | Clients on that shard unlimited or limited locally | Replica failover; local fallback limits meanwhile; alert |
| Redis slow | Every request slowed | 3 ms timeout, then fallback |
| Rules store down | Can't load new rules | Gateways keep the last cached rules |
| Clock skew between gateways | Over/under refill | Script uses Redis `TIME` |
| One client at 100,000 req/s | Its Redis shard saturates | Local token batches for that client |
| Abuse from many IPs | Distributed attack | Edge WAF and per-IP limits, bot detection |

## Scaling to 10×

- 10M checks/s: ~100 Redis primaries, or move the majority of checks to local token batches synced with Redis (accepting small overshoot).
- Per-region limiters with per-region budgets if global accuracy isn't required.
- Separate the real-time limiter from exact usage metering for billing (stream processing over request logs).

## Interviewer follow-ups

1. **"Token bucket or sliding window?"** → Token bucket for API limits (bursts plus an average); sliding window counter where the contract is "N per rolling window".
2. **"Why Lua?"** → The read, refill, check and write must be atomic across concurrent gateways.
3. **"What if Redis is down?"** → Fail open with conservative local limits for normal APIs; fail closed for login and OTP endpoints.
4. **"How do you limit a tenant across all its API keys?"** → An additional tenant-level bucket checked in the same script (same hash tag on the tenant).

---

## Defend it

> "Token buckets per client and rule, stored in a Redis Cluster sharded by client key and updated by a single atomic Lua script using Redis time, so concurrent gateways can't overspend. Very hot clients take token batches locally. If Redis is slow or down, gateways fail open with a local limit, because the limiter must never become the reason the API is down."

---

## Check yourself

<details>
<summary>1. Why cache rules in each gateway instead of reading them per request?</summary>

Rules change rarely; reading them per request would add latency and make the rules store a dependency of every request. A periodically refreshed local cache keeps the hot path to one Redis call.
</details>

<details>
<summary>2. How do local token batches reduce Redis load, and what's the trade-off?</summary>

A gateway takes, say, 100 tokens from Redis at once and spends them locally, cutting Redis calls by up to 100×. The trade-off is slight overshoot if several gateways hold unspent tokens when the limit is reached.
</details>

<details>
<summary>3. Why return remaining-quota headers on successful responses too?</summary>

Clients can pace themselves before hitting the limit, reducing 429s and retry traffic.
</details>

---

## Recap

- Token buckets per client and rule in a sharded Redis, updated by one atomic script using Redis time.
- Rules cached locally; limiter calls bounded by a few-millisecond timeout.
- Fail open with local fallbacks (closed for security-sensitive limits).
- Local token batches for hot clients; layered limits from edge to service.

---

**Next: [B3, News feed](b03-news-feed.md)**
