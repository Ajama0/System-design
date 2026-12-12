# Lesson 10: API design

> ← [Lesson 9, API gateways and reverse proxies](09-api-gateways.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 11, Real-time communication](11-real-time-communication.md) →

## What you'll learn

- Resource modelling, HTTP method semantics and status codes, and the decisions behind them
- Pagination (offset, cursor, keyset), filtering and sorting at scale
- Idempotency, concurrency control with ETags, and long-running operations
- Choosing between REST, gRPC, GraphQL and async APIs, and evolving an API without breaking clients
- Security and error design that interviewers expect at senior level

---

## Why it matters

The API is the contract every client depends on, and it's the hardest part of a system to change. A non-idempotent create causes duplicate orders for years. Offset pagination collapses at scale. A `userId` in the request body becomes a security incident. Senior engineers design APIs for retries, concurrency, evolution and abuse from the start.

In interviews, the API step also shows whether you understand the system's behaviour: is this call synchronous or asynchronous? What happens on retry? Who is the user?

---

## The concept

### Resource modelling

- **Resources are nouns, plural:** `/orders`, `/users/{id}`. HTTP methods are the verbs.
- **Hierarchy only for real ownership:** `/users/{id}/orders` if orders belong to a user. Avoid more than two levels; expose deep children at the top level with filters (`/order-items?orderId=...`).
- **Actions that aren't CRUD** become sub-resources or explicit commands: `POST /orders/{id}/cancel`, `POST /payments/{id}/refunds`.
- **Identity comes from authentication:** `GET /users/me/orders`, never `?userId=42` trusted from the client.
- **Don't expose your tables.** Model what clients need. A "checkout" resource might span carts, orders and payments internally.

### Method semantics

| Method | Safe | Idempotent | Typical use | Typical success |
|---|---|---|---|---|
| GET | Yes | Yes | Read | 200, 304 |
| HEAD | Yes | Yes | Metadata only | 200 |
| POST | No | No | Create (server assigns ID), commands | 201 + `Location`, 202 |
| PUT | No | Yes | Create or replace at a known URI | 200, 201, 204 |
| PATCH | No | Not guaranteed | Partial update | 200, 204 |
| DELETE | No | Yes | Remove | 204 (404 on repeat is fine) |

- **Safe:** no side effects. Caches, crawlers, prefetchers and retry middleware call safe methods freely, which is why a GET must never change state.
- **Idempotent:** repeating gives the same end state, so retries are safe.

### Status codes that matter

| Code | Meaning | When |
|---|---|---|
| 200 / 201 / 204 | OK / Created / No content | 201 with a `Location` header for creates |
| 202 | Accepted | Async processing started; return a status URL |
| 304 | Not modified | Conditional GET with a matching ETag |
| 400 | Bad request | Malformed input |
| 401 / 403 | Unauthenticated / forbidden | No valid credentials / not allowed |
| 404 / 410 | Not found / gone | 410 for expired or deliberately removed |
| 409 | Conflict | Duplicate, state conflict, idempotency key in progress |
| 412 | Precondition failed | ETag mismatch on update |
| 413 | Payload too large | Over size limits |
| 422 | Unprocessable | Valid syntax, fails validation |
| 429 | Too many requests | With `Retry-After` |
| 500 / 502 / 503 / 504 | Server error / bad gateway / unavailable / timeout | 503 with `Retry-After` when shedding load |

**4xx means the client must change something; 5xx means the server failed and a retry may help.** Clients and gateways make retry decisions from this, so getting it right matters.

### Consistent errors

```json
{
  "type": "https://api.example.com/errors/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "Only 2 units of SKU-123 are available.",
  "instance": "/api/v1/orders",
  "requestId": "req_8f3a12",
  "errors": [{ "field": "items[0].quantity", "issue": "max 2" }]
}
```

This is RFC 9457 Problem Details, which Spring supports natively. A machine-readable type, a human message, field-level errors and a request ID that appears in logs.

### Pagination

**Offset:** `?page=50&size=20` → `LIMIT 20 OFFSET 980`.
- The database reads and throws away 980 rows: deep pages get slower linearly.
- Inserts and deletes during paging cause duplicates and skipped items.
- Fine for small admin lists where jumping to page N matters.

**Cursor (keyset):** `?limit=20&cursor=eyJ0IjoiMjAyNi0xMi0wMVQxMDowMDowMFoiLCJpZCI6OTg3fQ`
- The cursor encodes the last item's sort key: `(created_at, id)`.
- Query: `WHERE (created_at, id) < (:t, :id) ORDER BY created_at DESC, id DESC LIMIT 20`, served by an index range scan regardless of depth.
- Stable under concurrent inserts.
- Can't jump to page N, which is fine for feeds, timelines, logs and "my orders".

Rules: always **cap `limit`** (default 20, max 100), always use a **deterministic sort** with a unique tiebreaker (the ID), and keep cursors **opaque** (Base64 of JSON, optionally signed) so you can change their contents.

### Filtering, sorting and field selection

- Filters as query params: `?status=SHIPPED&createdAfter=2026-12-01`.
- Sorting: `?sort=-createdAt,id`. Only allow sorts you have indexes for.
- Sparse fields (`?fields=id,status,total`) or separate summary and detail representations for large resources.
- Never allow arbitrary query expressions on large tables without limits: one expensive query from a client can take down the database.

### Idempotency

Clients retry after timeouts and can't tell whether the original request succeeded. For non-idempotent operations:

```http
POST /api/v1/payments
Idempotency-Key: 6f1c2b7e-0d4b-4c43-9a51-6d1b3b2f8a10
```

- The client generates the key once per logical operation and reuses it on every retry.
- The server stores key → (request hash, status, response) with a unique constraint, **claims the key before executing**, and replays the stored response on repeats.
- Reusing a key with a different body is a client bug: return 422.
- A retry while the first attempt is still running: return 409 (or wait).
- Keys expire after a retention window (24 hours to 7 days).

Details and code in [Lesson 27](../part-3-scale-and-reliability/27-idempotency.md).

### Concurrency control: ETags and conditional requests

Two users edit the same document. Without protection, the second save silently overwrites the first (a lost update).

```http
GET /api/v1/documents/42           → 200, ETag: "v7"
PUT /api/v1/documents/42
If-Match: "v7"                     → 200, ETag: "v8"     (if still v7)
                                   → 412 Precondition Failed (if someone saved v8 first)
```

This is optimistic locking exposed through HTTP. ETags also enable cheap revalidation for reads (`If-None-Match` → 304).

### Long-running operations

Don't hold a connection open for 30 seconds. Return **202 Accepted** with a status resource:

```http
POST /api/v1/exports          → 202, Location: /api/v1/exports/exp_123
GET  /api/v1/exports/exp_123  → 200 { "status": "RUNNING", "progress": 0.4 }
GET  /api/v1/exports/exp_123  → 200 { "status": "DONE", "downloadUrl": "..." }
```

Clients poll (with backoff), or you notify them via webhook, SSE or push.

### REST, gRPC, GraphQL, async

| | Strengths | Weaknesses | Typical use |
|---|---|---|---|
| **REST/JSON** | Universal, cacheable, simple tooling, human-readable | Over/under-fetching, weakly typed without a spec | Public and browser-facing APIs |
| **gRPC** | Typed contracts (protobuf), HTTP/2 multiplexing, streaming, efficient | Browsers need a proxy (gRPC-Web), less human-friendly, L7 load balancing needed | Internal service-to-service |
| **GraphQL** | Clients ask for exactly what they need; one endpoint for many clients | Harder caching, query cost control, N+1 resolvers, authorisation per field | Many client types over a rich graph (BFF) |
| **Async (events, webhooks)** | Decoupling, no waiting | Eventual consistency, harder debugging | Integrations, notifications, workflows |

A common senior answer: REST at the edge, gRPC internally, events between bounded contexts.

### Versioning and evolution

- **Additive changes are non-breaking:** new optional fields, new endpoints, new enum values (if clients handle unknown values).
- **Breaking:** removing or renaming fields, changing types or meaning, making optional fields required, changing error codes.
- **Tolerant readers:** clients ignore unknown fields.
- Version in the path (`/v1`) is the most common and visible; headers or media types are alternatives.
- Deprecate with notice: `Deprecation` and `Sunset` headers, usage monitoring, a migration window.
- Maintain an **OpenAPI** (or protobuf) contract and run compatibility checks in CI.

### Security essentials

- Auth via `Authorization: Bearer <token>`, never tokens in URLs (they end up in logs, history and referrers).
- **Object-level authorisation on every request**: changing `/orders/123` to `/orders/124` must not work. This is the most common API vulnerability (BOLA).
- Validate and bound all input: sizes, lengths, enum values, page limits.
- Rate limit per client; return 429 with `Retry-After`.
- Don't leak internals in errors (stack traces, SQL).

---

## Worked example: an orders API

```http
POST   /api/v1/orders                       Idempotency-Key required → 201, Location
GET    /api/v1/orders/{id}                  → 200 + ETag; 404 if not yours (don't reveal existence)
GET    /api/v1/users/me/orders?limit=20&cursor=...&status=SHIPPED
POST   /api/v1/orders/{id}/cancel           → 202 (refund runs async), 409 if already shipped
PATCH  /api/v1/orders/{id}                  If-Match required for address changes → 412 on conflict
GET    /api/v1/orders/{id}/events           → SSE stream of status changes
```

Decisions you can defend:
- Create is idempotent via the key, because checkout retries are common on mobile.
- Cancel is a command, not a DELETE, because the order isn't removed; it transitions state and triggers a refund.
- 404 rather than 403 for other users' orders, so IDs can't be probed.
- Cursor pagination with an index on `(user_id, created_at DESC, id DESC)`.

---

## Trade-offs

| Decision | Gain | Cost |
|---|---|---|
| Cursor over offset | Fast, stable at any depth | No random page access |
| Idempotency keys | Safe retries | Storage, a claim step, key expiry |
| ETags / If-Match | No lost updates | Clients must handle 412 |
| 202 + status resource | No long-held connections | Polling or notification plumbing |
| gRPC internally | Performance, typed contracts | Tooling, debugging, L7 balancing |
| GraphQL | Flexible client queries | Cost control, caching, authorisation complexity |

---

## In Spring Boot

**Cursor pagination with keyset queries:**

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

record Cursor(Instant createdAt, long id) {
    String encode() {
        return Base64.getUrlEncoder().withoutPadding()
                .encodeToString((createdAt.toEpochMilli() + ":" + id).getBytes(StandardCharsets.UTF_8));
    }
    static Cursor decode(String s) {
        String[] parts = new String(Base64.getUrlDecoder().decode(s), StandardCharsets.UTF_8).split(":");
        return new Cursor(Instant.ofEpochMilli(Long.parseLong(parts[0])), Long.parseLong(parts[1]));
    }
}
```

**Problem Details errors:**

```java
@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(InsufficientStockException.class)
    ProblemDetail insufficientStock(InsufficientStockException e) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
        pd.setType(URI.create("https://api.example.com/errors/insufficient-stock"));
        pd.setTitle("Insufficient stock");
        pd.setProperty("requestId", MDC.get("traceId"));
        return pd;
    }
}
```

**Optimistic concurrency with ETags:**

```java
@PatchMapping("/api/v1/orders/{id}")
ResponseEntity<OrderDto> updateAddress(@PathVariable long id,
                                       @RequestHeader("If-Match") String ifMatch,
                                       @RequestBody AddressChange change) {
    Order order = orders.findOwned(id, currentUser());
    if (!ifMatch.equals("\"" + order.getVersion() + "\"")) {
        return ResponseEntity.status(HttpStatus.PRECONDITION_FAILED).build();
    }
    Order saved = orders.changeAddress(order, change);           // @Version still guards the race
    return ResponseEntity.ok().eTag("\"" + saved.getVersion() + "\"").body(OrderDto.from(saved));
}
```

The ETag check gives clients a clean 412; the JPA `@Version` column still protects the gap between the check and the write.

---

## Failure modes

| Failure | Cause | Prevention |
|---|---|---|
| Duplicate orders or charges | Retries of non-idempotent POSTs | Idempotency keys end to end |
| Database overload from one client | Unbounded `limit`, deep offsets, arbitrary filters | Caps, cursor pagination, indexed sorts only |
| Lost updates | Concurrent edits without preconditions | ETags + `If-Match`, `@Version` |
| Data leak across users | Missing object-level checks | Ownership checks in every handler; tests that try other IDs |
| Clients break on deploy | Breaking change shipped in place | Additive changes, contract tests, versioning |
| Connections held for minutes | Synchronous long-running work | 202 + status resource or async notification |

---

## At scale: what changes

- **Public APIs** need quotas, API keys, usage analytics, SDKs and deprecation programmes.
- **Many client types** push towards BFFs or GraphQL to avoid one generic API serving everyone badly.
- **Internal call volume** favours gRPC and schema registries; contract testing becomes essential across dozens of teams.
- **Global latency** favours fewer round trips: batch endpoints and compound documents.

---

## The follow-up ladder

1. **"How does a client create an order?"** → `POST /orders` with an `Idempotency-Key`, returning 201 and a `Location` header.
2. **"Why the idempotency key?"** → Mobile clients time out and retry, and they can't tell whether the first request succeeded; without it, a retry creates a second order.
3. **"Two retries arrive at the same time. What happens?"** → The key is inserted with a unique constraint before executing, so only one wins; the other gets 409 or waits for the stored result.
4. **"And the payment provider?"** → We pass the same key (or a derived one) to the PSP, so the external charge is deduplicated too.

---

## Defend it

> "Resource-oriented REST, versioned in the path, with the user taken from the token. Creates return 201 with a Location header and require an idempotency key, because mobile retries are common. Lists use cursor pagination over an index with a capped limit, so deep pages stay fast and stable. Updates use ETags and If-Match to prevent lost updates, and long-running work returns 202 with a status resource. Internally, services use gRPC for typed contracts, and errors everywhere use Problem Details with a request ID."

---

## Common mistakes

- Verbs in paths for CRUD (`/createOrder`).
- State changes in GET.
- Offset pagination on large, changing tables.
- Trusting a user ID from the request.
- Returning 200 with an error body.
- Non-idempotent creates with no key.
- Breaking changes in place.

---

## Check yourself

<details>
<summary>1. Why is a key-claiming or job-claiming endpoint a POST even if duplicates are harmless?</summary>

A GET can be cached or retried by intermediaries; a cache could hand the same response to two callers. Anything with side effects shouldn't be a GET.
</details>

<details>
<summary>2. A client creates an order, times out, and retries. How do you avoid two orders?</summary>

The same `Idempotency-Key` on both attempts. The server claims the key under a unique constraint before executing, and the retry gets the stored result instead of a new order.
</details>

<details>
<summary>3. Page 5,000 of `GET /products?page=5000&size=20` takes 3 seconds. Why, and what do you change?</summary>

Offset pagination makes the database scan and discard 99,980 rows. Switch to keyset (cursor) pagination over an index on the sort key plus ID, so each page is an index range scan.
</details>

<details>
<summary>4. Two support agents edit the same customer record. How do you stop the second save silently overwriting the first?</summary>

Return an ETag on read and require `If-Match` on update; a mismatch returns 412 and the client must reload. Back it with a `@Version` column so the database rejects the stale write.
</details>

<details>
<summary>5. Should `GET /orders/124` return 403 or 404 when the order belongs to someone else?</summary>

Usually 404, so callers can't probe which IDs exist. Use 403 when the resource's existence isn't sensitive and the client needs to know it lacks permission.
</details>

<details>
<summary>6. When would you choose gRPC over REST, and what does it cost?</summary>

For internal service-to-service calls needing typed contracts, low overhead, multiplexing or streaming. It costs tooling complexity, browser support (needs gRPC-Web), less human-readable debugging, and L7-aware load balancing because connections are long-lived.
</details>

---

## Recap

- Nouns for resources, methods for verbs, identity from the token.
- Safe and idempotent semantics drive retry and caching behaviour; never mutate in GET.
- Status codes are a contract: 4xx client fix, 5xx retryable; errors as Problem Details with a request ID.
- Cursor pagination with a capped limit and deterministic sort.
- Idempotency keys for creates, ETags for concurrent updates, 202 for long-running work.
- REST at the edge, gRPC inside, events between domains; evolve additively.

---

**Next: [Lesson 11, Real-time communication](11-real-time-communication.md)**
