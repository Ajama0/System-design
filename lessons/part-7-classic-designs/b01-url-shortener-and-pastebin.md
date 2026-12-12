# B1: URL shortener and Pastebin

> ← [A13, Search internals](../part-6-internals/a13-search-internals.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B2, Distributed rate limiter](b02-rate-limiter.md) →

## Requirements

- **Functional:** create a short link (or paste) and get a short URL; open the short URL; optional custom alias and expiry; visibility (public, unlisted, private) for pastes.
- **Non-functional:** reads p99 < 100 ms (redirects) / < 300 ms (pastes); 99.99% availability on reads; short codes unique and, for unlisted content, unguessable; acknowledged data never lost; read-heavy (about 100:1 for links, 20:1 for pastes).

## Estimates

```
Writes:   100M new links/month ≈ 40/s average, ~200/s peak
Reads:    100:1 → ~4,000/s average, ~20,000/s peak
Keys:     100M/month × 12 × 10 years ≈ 12B → 7 base62 chars (3.5 trillion) is plenty
Storage:  12B × ~500 B metadata ≈ 6 TB over 10 years
Pastes:   bodies average ~10 KB with a multi-MB tail → object storage
```

## API

```
POST   /api/v1/links          { "url": "...", "alias": "optional", "expiresAt": "optional" }  → 201 { "code", "shortUrl" }
GET    /{code}                → 302 Location: long URL   (pastes: 200 with content)
DELETE /api/v1/links/{code}   → 204 (owner only)
```

## High-level design

```mermaid
flowchart LR
    C["Client"] --> CDN["CDN"]
    CDN --> LB["Load balancer"]
    LB --> API["Link service<br/>(stateless)"]
    API --> R["Redis<br/>code → URL/metadata"]
    API --> DB[("Postgres<br/>links / pastes metadata")]
    API --> KGS["Key generation<br/>service"]
    API --> S3["S3<br/>paste bodies"]
    J["Expiry cleanup job"] --> DB
    J --> S3
```

## Deep dive 1: generating short codes

| Method | Collisions | Guessable | Notes |
|---|---|---|---|
| Hash of the URL, truncated | Yes, on truncation | No | Same URL gives the same code, which is wrong when owners or expiries differ |
| Random (CSPRNG) + unique constraint + retry | Rare, retried | No | Simplest correct answer at moderate write rates |
| Counter + base62 | Never | **Yes**, enumerable | Scramble with a keyed reversible permutation, or use ranges per server |
| **Key generation service** | Never at use time | No | Pre-generates random keys, hands out batches, marks them used at handout |

- The **database unique constraint** on the code is the real guarantee in every option.
- Length sets collision and guessing odds: at 600M used codes out of 3.5 trillion, about 1 in 6,000 random guesses hits something, which is too high for unlisted pastes. Use 16+ characters for those.
- A KGS keeps a table of unused keys, generated in batches with `INSERT ... ON CONFLICT DO NOTHING`. App servers claim batches with `UPDATE ... WHERE key IN (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1000) RETURNING key` and keep them in memory. A crash wastes some keys, which is harmless. Never recycle keys: old links and caches would point at the wrong content.

## Deep dive 2: the read path

- `GET /{code}` checks Redis (hit ratio is high because popularity is skewed), then Postgres.
- **301 vs 302:** a 301 is cached by browsers, so later clicks never reach you (less load, but no analytics and no way to change or expire the link). Most shorteners use 302 (or 307) so every click is counted and expiry is enforced.
- Pastes: metadata in Postgres, body in S3 under a key derived from the code. Public pastes are immutable, so the CDN caches them with a TTL capped at the expiry time. Private pastes check permissions and then return the body or a short-lived presigned URL.
- Click analytics go to Kafka asynchronously, never on the redirect path.

## Deep dive 3: writes across two stores and expiry

- Insert the metadata row as `PENDING` (this also reserves the code), upload the body to S3, then mark it `READY`. Readers ignore pending rows, and a cleanup job removes stale pending rows and their objects.
- Expiry is enforced at read time (`expires_at < now()` returns 410), and a background job deletes expired rows and objects in batches (index on `expires_at`, or time-partitioned tables).

## What a senior adds

- Abuse: rate limits on creation, malware and phishing URL scanning, blocking reserved words and offensive aliases.
- Unlisted pastes: `Referrer-Policy: no-referrer`, `noindex`, and rate-limiting 404s to slow enumeration.
- Scale: one Postgres primary handles these writes comfortably; shard by code only if storage forces it.

## Data model

```sql
CREATE TABLE links (
    code        varchar(16) PRIMARY KEY,         -- the uniqueness guarantee
    long_url    text        NOT NULL,
    owner_id    bigint,
    created_at  timestamptz NOT NULL DEFAULT now(),
    expires_at  timestamptz,
    status      text        NOT NULL DEFAULT 'ACTIVE'   -- ACTIVE, DISABLED (abuse), DELETED
);
CREATE INDEX idx_links_expires ON links (expires_at) WHERE expires_at IS NOT NULL;
CREATE INDEX idx_links_owner ON links (owner_id, created_at DESC);

CREATE TABLE pastes (
    code        varchar(22) PRIMARY KEY,
    owner_id    bigint,
    visibility  text        NOT NULL,            -- PUBLIC, UNLISTED, PRIVATE
    status      text        NOT NULL,            -- PENDING, READY, DELETED
    size_bytes  int,
    language    text,
    created_at  timestamptz NOT NULL DEFAULT now(),
    expires_at  timestamptz
    -- body lives in S3 at pastes/{code}
);
```

Rows are a few hundred bytes; at 12 billion links over 10 years that's a few TB, so one primary can hold years of data before sharding by `code` (which is already random, so it distributes evenly).

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Redis cluster down | Every redirect hits Postgres | Replicas absorb reads behind a concurrency limit; in-process cache for the hottest codes; shed excess with 503 |
| Primary database down | Creates fail; cached redirects keep working | Automatic failover (~30 s); clients retry creates with idempotency keys |
| KGS down | No new codes | App servers keep an in-memory batch; fall back to random generation with a unique constraint |
| Viral link (1M clicks/min) | Hot key | Served from CDN/in-process cache; analytics events batched |
| Phishing link reported | Abuse | Status `DISABLED` checked on redirect; purge CDN; blocklist at creation |
| Mass enumeration of unlisted pastes | Data exposure | Long random codes, 404 rate limiting, `noindex`, no-referrer |

## Scaling to 10×

- **Reads (200,000/s):** CDN and Redis already absorb them; add Redis shards and replicas.
- **Writes (2,000/s):** still fine for one primary; KGS batches remove per-write coordination.
- **Storage:** shard `links` by `code` once size or restore time demands it; random codes spread evenly.
- **Analytics:** click events through Kafka into a columnar store; never on the redirect path.

## Interviewer follow-ups

1. **"Why not hash the URL?"** → Truncated hashes collide, and identical URLs from different users would share a code despite different owners and expiry.
2. **"301 or 302?"** → 302, so every click reaches us for analytics, expiry and abuse takedowns; 301s get cached by browsers forever.
3. **"How do you stop someone guessing unlisted pastes?"** → 16+ random characters (about 95+ bits), rate limits on misses, and real access control for private pastes.
4. **"Paste bodies of several MB?"** → In S3 with a pending/ready flag; small hot ones cached in Redis; public ones on the CDN with TTL capped at expiry.

---

## Defend it

> "A KGS hands out pre-generated random 7-character base62 codes in batches, with a unique constraint as the backstop, so codes can't collide or be enumerated. Redirects are 302 so we keep analytics and expiry, served from Redis and Postgres replicas. Paste bodies live in S3 with a pending/ready flag for consistency with the metadata row, public pastes go through the CDN, and expiry is enforced at read time with a background cleanup."

---

## Check yourself

<details>
<summary>1. A KGS crashes after handing out 1,000 keys to an app server that then crashes. Is anything lost?</summary>

Only 1,000 unused keys, which are marked used and never reissued. Out of a keyspace of trillions, that's harmless. No link is lost, because a key only matters once it's stored in a row.
</details>

<details>
<summary>2. How is a paste's expiry enforced if S3 lifecycle rules work in days?</summary>

At read time: the metadata row's `expires_at` is checked and expired pastes return 410. A background job deletes expired rows and objects; caches and CDN TTLs are capped at the remaining lifetime.
</details>

<details>
<summary>3. Why keep click analytics off the redirect path?</summary>

Redirects must be fast and highly available; writing analytics synchronously would add latency and a dependency. Publishing an event asynchronously (and batching) keeps redirects independent.
</details>

---

## Recap

- Codes: random base62 from a CSPRNG or a KGS; unique constraint as the guarantee; longer codes for unlisted content.
- Redirects: 302, served from cache and replicas; analytics async.
- Pastes: metadata in Postgres, bodies in S3 with a status flag; expiry at read time plus cleanup.
- Abuse, enumeration and hot links are first-class concerns.

---

**Next: [B2, Distributed rate limiter](b02-rate-limiter.md)**
