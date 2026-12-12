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

## Defend it

> "Images are stored in S3 and served through CloudFront with S3 as the origin, so reads hit the edge and the origin only sees misses. Files are content-addressed or versioned, so I can cache them for a year with no invalidation. Private content uses signed URLs, never the shared cache."

## Common mistakes

- Caching personalised or private responses at a shared edge.
- Long TTLs on mutable URLs, then needing mass invalidations.
- Cache keys that ignore a header the response actually varies on (e.g. `Accept-Encoding`, language).

---

**Next: [Lesson 13, Caching](13-caching.md)**
