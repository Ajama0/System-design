# B3: News feed

> ← [B2, Distributed rate limiter](b02-rate-limiter.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B4, Chat and messaging](b04-chat.md) →

## Requirements

- **Functional:** post; follow users; view a home feed of followed users' posts, newest or ranked first, paginated.
- **Non-functional:** feed load p99 < 200 ms; eventual consistency (a post may take seconds to appear for followers, but the author sees it immediately); 99.99% availability for reading; very read-heavy.

## Estimates

```
DAU 200M, 2 posts/day, 20 feed loads/day
Posts:      400M/day ≈ 4,000/s average, ~15,000/s peak
Feed reads: 4B/day ≈ 40,000/s average, ~150,000/s peak
Average follows: 200; some accounts have 100M+ followers
```

## High-level design

```mermaid
flowchart LR
    U["Client"] --> API["Feed API"]
    U --> PS["Post service"]
    PS --> PDB[("Posts DB<br/>sharded by author")]
    PS --> K["Kafka: post-created"]
    K --> FO["Fan-out workers"]
    FO --> FC["Feed cache (Redis)<br/>user → list of post IDs"]
    FO --> G[("Follow graph")]
    API --> FC
    API --> PC["Post cache"]
    API --> CEL["Celebrity posts cache"]
```

## Deep dive 1: fan-out on write vs read

| | Fan-out on write (push) | Fan-out on read (pull) |
|---|---|---|
| On post | Insert the post ID into every follower's feed | Nothing extra |
| On read | Read one precomputed list | Query every followed account and merge |
| Good for | Most users: fast reads | Accounts with huge follower counts |
| Breaks on | Celebrities: one post means 100M writes | Users who follow thousands of accounts |

**Hybrid (the standard answer):**
- Normal authors: push post IDs into followers' feed lists in Redis (capped at, say, the latest 800 IDs).
- Celebrities (above a follower threshold): not fanned out. At read time, fetch recent posts from the few celebrities the user follows (heavily cached, because everyone reads them) and merge with the precomputed feed.
- Inactive users: skip fan-out for them and build their feed on demand when they return.

## Deep dive 2: hydration and caching

- Feed lists store only IDs. The API fetches post bodies and author info in batches from a post cache, then the database for misses.
- Like and comment counts come from separate counters (eventually consistent, possibly approximate), not from the post row on every like.
- Cursor pagination over the feed (by post ID or score), never offsets.

## Deep dive 3: consistency and edge cases

- Author read-your-writes: insert the new post into the author's own feed synchronously, or have the client render it locally.
- Deletes and privacy changes: remove from feed caches asynchronously, and filter at hydration time (a deleted or now-private post is dropped when its body is fetched).
- Ranking: a ranking service scores candidates (recency, affinity, engagement). The feed then becomes "candidate generation + ranking", which tolerates eventual consistency well.

## What a senior adds

- Feed cache is rebuildable from the posts and follow graph; size it for active users only.
- Kafka decouples posting from fan-out, so a celebrity spike creates lag, not failed posts.
- Hot posts: in-process caches and key replication for viral post bodies and counters.

## Defend it

> "Hybrid fan-out: posts from normal accounts are pushed as IDs into followers' Redis feed lists via Kafka workers, while celebrity posts are pulled at read time from a heavily cached per-author timeline and merged. Feeds hold IDs only and are hydrated in batches from a post cache. Authors see their own post immediately, everyone else within seconds, and counts are approximate and eventually consistent."

---

**Next: [B4, Chat and messaging](b04-chat.md)**
