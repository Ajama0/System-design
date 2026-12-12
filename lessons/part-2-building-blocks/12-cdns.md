# Lesson 12: CDNs

> ← [Lesson 11, Real-time communication](11-real-time-communication.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 13, Caching](13-caching.md) →

## Why it matters

A CDN is the cheapest way to cut latency for global users and absorb read traffic. For media-heavy systems it is what makes the read path scale.

## The concept

A CDN is a network of edge servers (points of presence) that cache responses close to users.

1. The user requests `cdn.example.com/img/abc.jpg`. DNS or anycast routes them to the nearest edge.
2. **Hit:** the edge returns it in a few milliseconds.
3. **Miss:** the edge fetches from the **origin** (your service or an S3 bucket), returns it, and caches it according to `Cache-Control`.

**Pull vs push:** most CDNs pull from the origin on a miss. Push CDNs require you to upload content in advance.

**What to put on a CDN:** static assets, images, video segments, downloads, and public API responses that are identical for everyone. **Not** personalised responses, unless the cache key includes the user (which defeats caching) or access is controlled with signed URLs or cookies.

**Controlling freshness:**
- `Cache-Control: public, max-age=31536000, immutable` for versioned files (`app.3f9a2c.js`). A new deploy produces a new filename, so you never need to invalidate.
- Short TTLs for content that changes, plus invalidation when needed (slow-ish and sometimes billed).
- Origin shielding (a regional cache layer) so many edges share one fetch from the origin.

**Security bonuses:** DDoS absorption, TLS at the edge, WAF integration, and locking the S3 bucket so only the CDN can read it (CloudFront Origin Access Control).

## Trade-offs

| Gain | Cost |
|---|---|
| Lower latency worldwide | Staleness until TTL expiry or purge |
| Origin offload | Data transfer and request costs |
| DDoS protection | Cache-key mistakes can serve the wrong content to users |

## Going deeper

### How a CDN request flows

```mermaid
flowchart LR
    U["User in Sydney"] --> E["Edge PoP (Sydney)"]
    E -->|"miss"| S["Regional / shield cache"]
    S -->|"miss"| O["Origin: S3 or your service"]
    O --> S --> E --> U
    U2["Next user in Sydney"] --> E
    E -->|"hit, ~ms"| U2
```

- **Edge PoPs:** many locations close to users.
- **Origin shield / regional tier:** a middle cache so many edges share one fetch from your origin, protecting it during spikes and cold starts.
- **Request collapsing:** when many requests for the same uncached object arrive at once, the CDN sends one request to the origin and serves everyone from it.

### The cache key

The cache key decides which requests share a cached response. By default: scheme, host, path and (often) query string.

- **Too broad** (ignoring something the response varies on): users get the wrong content, e.g. a cached French page served to English users, or one user's data served to another.
- **Too narrow** (including irrelevant parts): low hit ratio, e.g. tracking query parameters (`?utm_source=...`) creating separate cache entries for identical content.
- `Vary` headers tell caches which request headers change the response (`Vary: Accept-Encoding`). Avoid `Vary: Cookie` or `Vary: User-Agent` on shared caches unless you mean it: it fragments the cache.
- Normalise: strip tracking params, sort query parameters, collapse device variants into a few buckets.

### Cache-Control in practice

| Header | Meaning |
|---|---|
| `public, max-age=31536000, immutable` | Cache for a year everywhere; never revalidate (versioned assets) |
| `public, max-age=60, s-maxage=300` | Browsers 60 s, shared caches (CDN) 300 s |
| `stale-while-revalidate=60` | Serve stale for up to 60 s while refreshing in the background |
| `stale-if-error=86400` | Serve stale for a day if the origin errors (resilience) |
| `private, no-store` | Never store in shared caches (personal data) |
| `no-cache` | Store, but revalidate with the origin before each use (ETag / 304) |

**Revalidation** (`ETag` / `If-None-Match`, `Last-Modified`): the CDN asks the origin "has this changed?" and gets a cheap 304 if not.

### Invalidation strategies

1. **Versioned (content-hashed) URLs:** `app.3f9a2c.js`, `photos/123/v2/feed.jpg`. New content gets a new URL; caches never need purging. The best approach for static assets and media.
2. **Short TTLs with stale-while-revalidate:** for content that changes but tolerates seconds of staleness (product pages, public API responses).
3. **Purge / invalidation API:** for urgent removals (legal takedowns, deleted content, mistakes). Often takes seconds to minutes to propagate and may be rate-limited or billed. Some CDNs support **surrogate keys / cache tags** to purge every object tagged with, say, `product-42` at once.

### Dynamic content and edge compute

- CDNs also accelerate **uncached** dynamic requests: TLS terminates near the user, and the CDN keeps warm, optimised connections to the origin, saving round trips.
- **Micro-caching** (1 to 5 seconds) of popular dynamic responses absorbs huge spikes (breaking news, live scores) with barely noticeable staleness.
- **Edge functions** (CloudFront Functions, Lambda@Edge, Cloudflare Workers): redirects, auth token checks, A/B routing, header rewrites, image resizing at the edge.

### Private content via the CDN

- **Signed URLs / signed cookies:** the application authorises the user and issues a short-lived signature; the CDN verifies it and serves cached content. You get access control and edge caching.
- Never cache personalised responses under a shared key. Mark them `private` or include the user in the key (which kills reuse).

### Video delivery

Adaptive bitrate streaming (HLS, DASH) splits video into small segments (2 to 6 s) at multiple bitrates; the player fetches segments via the CDN and switches bitrate with network conditions. Segments are immutable and highly cacheable, which is why video scales on CDNs.

## Worked example: hit ratio and origin load

A news site gets 50,000 requests/s at peak for article pages.

- Without caching: the origin renders 50,000 pages/s.
- With `s-maxage=30` and request collapsing: each popular article is fetched from the origin at most once per 30 s per shield location. With 1,000 hot articles and 5 shield regions: ~170 origin requests/s.
- With `stale-while-revalidate`, users never wait for those refreshes, and with `stale-if-error`, an origin outage is invisible for popular pages.

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Private data cached publicly | Data leak between users | `private, no-store`; review cache keys and headers |
| Cache key ignores language/auth header | Wrong content served | Correct `Vary` or explicit cache key rules |
| Tracking params in cache key | Low hit ratio, origin overloaded | Normalise query strings |
| Mass purge before a big event | Origin stampede | Versioned URLs; origin shield; staggered warm-up |
| Long TTL on mutable URLs | Stale content you can't fix quickly | Versioned URLs or short TTL plus purge |
| Origin exposed directly | CDN bypassed, origin attacked | Lock origin to CDN only (origin access control, allow-lists) |

## At scale: what changes

- Multi-CDN setups for resilience and cost, with traffic steering between providers.
- Edge compute takes over personalisation and routing logic.
- Egress and request costs become a major line item; cache hit ratio becomes a business metric.

## The follow-up ladder

1. **"How are images served?"** → From S3 through a CDN; the origin only sees misses.
2. **"How do you update an image?"** → New version, new URL; caches never need purging, so we can cache for a year.
3. **"What about private images?"** → Short-lived signed URLs or cookies, verified at the edge, so we keep caching without making them public.
4. **"A viral article gets 100,000 requests/s. Does the origin survive?"** → Request collapsing and an origin shield mean the origin sees one fetch per TTL per shield region; stale-while-revalidate hides refreshes.

---

## Defend it

> "Images are stored in S3 and served through CloudFront with S3 as the origin, so reads hit the edge and the origin only sees misses. Files are content-addressed or versioned, so I can cache them for a year with no invalidation. Private content uses signed URLs, never the shared cache."

## Common mistakes

- Caching personalised or private responses at a shared edge.
- Long TTLs on mutable URLs, then needing mass invalidations.
- Cache keys that ignore a header the response actually varies on (e.g. `Accept-Encoding`, language).

---

## Check yourself

<details>
<summary>1. Why are content-hashed asset URLs better than purging the CDN after each deploy?</summary>

A new file gets a new URL, so old cached versions simply stop being requested; there's no purge latency, cost or risk of a stampede, and assets can be cached for a year.
</details>

<details>
<summary>2. What does `stale-while-revalidate` give you?</summary>

Users get the cached (slightly stale) response immediately while the CDN refreshes it in the background, so expiry never adds latency, and refreshes are collapsed into one origin request.
</details>

<details>
<summary>3. How can a CDN serve private content safely?</summary>

The application authorises the user and issues a short-lived signed URL or cookie; the CDN verifies the signature and serves the object from cache. Personalised API responses should be marked private and not cached at shared layers.
</details>

<details>
<summary>4. Your CDN hit ratio is 40% for static images. What would you check?</summary>

The cache key (query parameters, headers or cookies fragmenting it), `Vary` headers, TTLs and `Cache-Control` from the origin, and whether URLs are versioned so long TTLs are safe.
</details>

---

## Recap

- CDNs cache at edge PoPs, with an origin shield and request collapsing to protect the origin.
- Get the cache key right: include what the response varies on, nothing else.
- Use `Cache-Control` deliberately: immutable versioned assets, short TTLs with stale-while-revalidate, private for personal data.
- Prefer versioned URLs over purges; use signed URLs for private content.
- CDNs accelerate dynamic traffic too, and edge compute moves logic closer to users.

---

**Next: [Lesson 13, Caching](13-caching.md)**
