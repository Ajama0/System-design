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

## Defend it

> "A KGS hands out pre-generated random 7-character base62 codes in batches, with a unique constraint as the backstop, so codes can't collide or be enumerated. Redirects are 302 so we keep analytics and expiry, served from Redis and Postgres replicas. Paste bodies live in S3 with a pending/ready flag for consistency with the metadata row, public pastes go through the CDN, and expiry is enforced at read time with a background cleanup."

---

**Next: [B2, Distributed rate limiter](b02-rate-limiter.md)**
