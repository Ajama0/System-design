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

## Data model

```text
posts            (Postgres or Cassandra, sharded by author_id)
  post_id (Snowflake), author_id, body, media_keys, created_at, visibility, status

follows          (sharded by follower_id; a reverse table sharded by followee_id for fan-out)
  follower_id, followee_id, created_at

feed:{user_id}   (Redis sorted set, capped at ~800 entries)
  member = post_id, score = created_at (or ranking score)

celebrity_timeline:{author_id}   (Redis sorted set of recent post IDs, heavily cached)

post_counters    (likes, comments: sharded counters, async aggregated)
```

## Fan-out flow

```mermaid
sequenceDiagram
    participant A as Author
    participant PS as Post service
    participant K as Kafka
    participant FO as Fan-out workers
    participant G as Follow graph
    participant FC as Feed cache
    A->>PS: create post
    PS->>PS: persist post (+ outbox)
    PS->>FC: add to author's own feed (read-your-writes)
    PS->>K: PostCreated (key = author_id)
    K->>FO: consume
    FO->>G: followers of author (paged)
    alt author has < 1M followers
        FO->>FC: ZADD feed:{follower} for each active follower (batched pipelines)
    else celebrity
        FO->>FC: ZADD celebrity_timeline:{author} only
    end
```

Reading the feed: `ZREVRANGE feed:{user}` for IDs, plus the recent posts of the celebrities the user follows, merged and ranked, then hydrated in batches from the post cache.

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Fan-out workers lag (big spike) | Followers see posts late | Kafka absorbs; autoscale workers on lag; author still sees their post |
| Feed cache lost | Feeds empty | Rebuild on demand from follows + recent posts (pull) for active users; warm gradually |
| Post deleted after fan-out | Stale IDs in feeds | Filter at hydration; async cleanup |
| Celebrity posts at peak | Hot timeline key | Cached in-process and replicated; pull model avoids write storms |
| Post store shard down | Some posts can't hydrate | Skip missing posts; show the rest |

## Scaling to 10×

- Fan-out writes grow with posts × followers: lower the celebrity threshold, skip inactive users, and store only IDs.
- Feed cache memory: cap list length, evict inactive users, compact encodings.
- Ranking becomes the expensive part: precompute candidates, score with a separate ranking service, cache ranked pages briefly.

## Interviewer follow-ups

1. **"Push or pull?"** → Hybrid: push for normal authors, pull for celebrities, merged at read time.
2. **"Where's the threshold?"** → A follower count (around 1M, tuned by measuring fan-out cost versus read-time merge cost).
3. **"How do new followers see old posts?"** → On follow, backfill recent posts from the followee into the follower's feed asynchronously.
4. **"How is the like count shown?"** → From sharded or batched counters, eventually consistent and approximate for large numbers.

---

## Defend it

> "Hybrid fan-out: posts from normal accounts are pushed as IDs into followers' Redis feed lists via Kafka workers, while celebrity posts are pulled at read time from a heavily cached per-author timeline and merged. Feeds hold IDs only and are hydrated in batches from a post cache. Authors see their own post immediately, everyone else within seconds, and counts are approximate and eventually consistent."

---

## Check yourself

<details>
<summary>1. Why does pure fan-out-on-write fail for celebrities?</summary>

One post must be written into every follower's feed: 100M writes for a big account, taking minutes and creating massive load spikes each time they post.
</details>

<details>
<summary>2. Why store only post IDs in feed lists?</summary>

It keeps feeds small (more users fit in memory) and avoids updating millions of copies when a post is edited or deleted; bodies are hydrated from a post cache at read time.
</details>

<details>
<summary>3. How does the author see their post immediately if fan-out is async?</summary>

The post service inserts it into the author's own feed synchronously (or the client renders it locally), so read-your-writes holds for the author while others receive it via fan-out.
</details>

---

## Recap

- Hybrid fan-out: push IDs for normal authors, pull celebrity timelines at read time.
- Feeds are capped ID lists in Redis, hydrated in batches; counters are separate and approximate.
- Kafka decouples posting from fan-out; lag is the health signal.
- Read-your-writes for authors; deletes filtered at hydration.

---

**Next: [B4, Chat and messaging](b04-chat.md)**
