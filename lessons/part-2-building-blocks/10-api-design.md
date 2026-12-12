# Lesson 10: API design

> ← [Lesson 9, API gateways and reverse proxies](09-api-gateways.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 11, Real-time communication](11-real-time-communication.md) →

## Why it matters

The API is the contract every client depends on. Bad decisions here (non-idempotent creates, offset pagination, user IDs in the body) cause bugs and security holes that are hard to undo.

## Resource modelling

- Plural nouns, methods as verbs: `POST /api/v1/orders`, `GET /api/v1/orders/{id}`.
- Nest only real ownership, at most two levels: `/users/{id}/orders`.
- Non-CRUD actions are fine as sub-resources: `POST /orders/{id}/cancel`, `POST /auth/login`.
- **Take the user from the token, not the path or body:** `GET /users/me/orders`. This prevents one user passing another's ID.

## Methods and status codes

| Method | Safe | Idempotent | Typical response |
|---|---|---|---|
| GET | Yes | Yes | 200, 304, 404 |
| POST | No | No | 201 + `Location`, or 202 for async |
| PUT | No | Yes | 200, 204 |
| PATCH | No | Not guaranteed | 200 |
| DELETE | No | Yes | 204 |

Key codes: 400 bad input, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 410 gone, 413 too large, 422 validation failed, 429 rate limited (with `Retry-After`), 503 unavailable. **4xx: the client should change something. 5xx: the server failed; retrying may help.**

## Pagination

| | Offset (`?page=3&size=20`) | Cursor (`?limit=20&cursor=...`) |
|---|---|---|
| Jump to page N | Yes | No |
| Deep pages | Slow: the database scans and discards rows | Fast: `WHERE (created_at, id) < (?, ?)` uses an index |
| Data changing while paging | Duplicates and skipped items | Stable |
| Use for | Small admin lists | Feeds, timelines, large lists |

Always cap `limit`.

## Idempotency

Clients retry after timeouts, and they cannot tell whether the original request succeeded. **Every non-idempotent write that matters should accept an `Idempotency-Key` header.** The server stores the key with the result and returns the stored result on a retry. See Lesson 27.

## REST, gRPC or GraphQL

| | Best for |
|---|---|
| REST/JSON | Public APIs, browser clients, HTTP caching, simplicity. The default answer |
| gRPC | Internal service-to-service: typed contracts (protobuf), HTTP/2, streaming, efficient |
| GraphQL | Many client types needing different shapes of data; avoids over-fetching. Harder caching, rate limiting and query-cost control |

## Versioning and evolution

- Version in the path (`/v1`) is simplest.
- Additive changes are safe (new optional fields, new endpoints). Removing, renaming or changing types is breaking.
- Clients must ignore unknown fields.

## In Spring Boot

Cursor pagination with keyset queries:

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @Query("""
        select o from Order o
        where o.customerId = :customerId
          and (o.createdAt < :createdAt or (o.createdAt = :createdAt and o.id < :id))
        order by o.createdAt desc, o.id desc
        """)
    List<Order> findPageBefore(long customerId, Instant createdAt, long id, Limit limit);
}

public record Page<T>(List<T> items, String nextCursor) {}
```

The cursor is the last item's `(createdAt, id)` encoded as an opaque Base64 string. An index on `(customer_id, created_at DESC, id DESC)` makes every page an index range scan.

## Defend it

> "Resource-oriented REST, versioned in the path. Creates return 201 with a Location header and accept an idempotency key. Lists use cursor pagination with a capped limit. The user comes from the token, with per-resource authorisation. Internally, services talk gRPC for typed contracts and streaming."

## Common mistakes

- Verbs in paths for CRUD (`/createOrder`).
- Mutating state in a GET (caches, crawlers and retries assume GETs are safe).
- Offset pagination on a large, changing table.
- Trusting a `userId` in the request body.
- Returning 200 with an error body.

## Check yourself

<details>
<summary>1. Why is a key-claiming endpoint (which marks keys as used) a POST even if retries are harmless?</summary>

Because a GET can be cached or retried by intermediaries. A cache could return the same keys to two callers, causing duplicates. Anything with side effects should not be a GET.
</details>

<details>
<summary>2. A client creates an order, times out, and retries. How do you avoid two orders?</summary>

The client sends the same `Idempotency-Key` on both attempts. The server records the key with the result of the first attempt (atomically, with a unique constraint), and the retry returns the stored result instead of creating a second order.
</details>

---

**Next: [Lesson 11, Real-time communication](11-real-time-communication.md)**
