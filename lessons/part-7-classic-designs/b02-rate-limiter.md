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

## Defend it

> "Token buckets per client and rule, stored in a Redis Cluster sharded by client key and updated by a single atomic Lua script using Redis time, so concurrent gateways can't overspend. Very hot clients take token batches locally. If Redis is slow or down, gateways fail open with a local limit, because the limiter must never become the reason the API is down."

---

**Next: [B3, News feed](b03-news-feed.md)**
