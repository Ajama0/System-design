# Lesson 27: Idempotency and delivery semantics

> ← [Lesson 26, Transactions across services: 2PC, sagas and the outbox](26-distributed-transactions.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 28, Unique ID generation](28-unique-ids.md) →

## What you'll learn

- Why duplicates are unavoidable in distributed systems, and where they come from
- What idempotency means precisely, and which operations are naturally idempotent
- Idempotency keys for APIs: the full protocol, including concurrent retries, mismatched bodies, crashes and expiry
- Idempotent consumers for queues and events: dedup tables, natural keys, conditional updates, version checks
- End-to-end idempotency across third parties, and why "exactly once" is really "at least once plus idempotency"

---

## Why it matters

Networks time out, clients retry, load balancers retry, brokers redeliver, consumers crash after doing work but before recording it. A client that gets a timeout **can't know** whether the server did the work. Without idempotency, every retry risks a double charge, a duplicate order, a second shipment or a repeated email.

Idempotency is the foundation of every reliable system with retries, queues or sagas. Interviewers expect it in any payments, ordering or messaging design, and they probe the edge cases: two retries at once, a crash mid-request, a retry with a different body.

---

## The concept

### Where duplicates come from

| Source | Example |
|---|---|
| Client retries | Mobile app times out and resends "place order" |
| Gateway / load balancer retries | A proxy retries a request after a backend reset |
| User actions | Double-clicking "Pay" |
| Producer retries | Broker ack lost; producer sends again |
| Consumer redelivery | Consumer crashes after processing, before committing the offset |
| Rebalances and visibility timeouts | Message reassigned while still being processed |
| Saga and workflow retries | A step is retried after a timeout |
| Webhooks | Providers deliver at least once |

The **two generals problem** says you can't guarantee both sides agree whether a message was received over an unreliable channel. So systems choose at-least-once delivery and make processing idempotent.

### What idempotent means

An operation is idempotent if applying it **once or many times** leaves the system in the same state (and, for APIs, returns an equivalent response).

| Naturally idempotent | Not idempotent |
|---|---|
| `GET /orders/1` | `POST /orders` |
| `PUT /users/1/email` with a value | `POST /payments` |
| `DELETE /carts/1` | `balance = balance - 10` |
| `SET status = 'SHIPPED' WHERE id = 1` | `INSERT INTO shipments ...` without a unique key |
| `INSERT ... ON CONFLICT DO NOTHING` | "Send email", "call PSP charge" |

Note the difference between **same state** and **same side effects**: `DELETE` twice leaves the same state but returns 204 then 404, which is still idempotent.

### Idempotency keys for APIs

The client generates a unique key (UUID) **per logical operation** and sends it with every attempt:

```http
POST /api/v1/payments
Idempotency-Key: 9b2f8c0e-6a1d-4f5e-8d3b-2c7a1e9f4b60
Content-Type: application/json

{ "orderId": "o_123", "amountMinor": 4999, "currency": "GBP" }
```

**Server protocol:**

```mermaid
flowchart TD
    A["Request with key K"] --> B{"Insert K as IN_PROGRESS<br/>(unique constraint)"}
    B -->|"inserted: we own K"| C["Execute the operation"]
    C --> D["Store response; mark K COMPLETED"]
    D --> E["Return response"]
    B -->|"conflict: K exists"| F{"Stored request hash matches?"}
    F -->|"no"| G["422: key reused with a different body"]
    F -->|"yes"| H{"Status?"}
    H -->|"COMPLETED"| I["Replay the stored response"]
    H -->|"IN_PROGRESS"| J["409 / retry later (or wait briefly)"]
```

The details that make it correct:

1. **Claim before executing.** Insert the key with a unique constraint *first*. Checking "does the key exist?" and then inserting is a race: two concurrent retries both see "no" and both execute.
2. **Bind the key to the request.** Store a hash of the request body; reusing a key with a different body is a client bug (422), not a replay.
3. **Store the full response** (status code and body) and replay it exactly, so the client sees the same result whether the first attempt or the fifth succeeded.
4. **Handle in-progress keys:** a retry arriving while the first is still running gets 409 (or waits briefly and then replays).
5. **Don't hold a database transaction open across external calls.** Claim the key in one short transaction, call the external system, record the result in another.
6. **Recover from crashes:** if the server dies after executing but before recording, the key stays `IN_PROGRESS`. A recovery job resolves it by checking the downstream (e.g. asking the PSP for the outcome of this key) and recording the result.
7. **Scope keys** to the client or account (so different tenants can't collide or probe each other's keys).
8. **Expire keys** after a retention window (24 hours to 7 days), longer than any realistic retry horizon.
9. **Which failures to store:** store successful responses and deterministic failures (validation errors, declines). Don't cache transient failures (5xx, timeouts from downstream) as final, or the client can never succeed with that key.

### Idempotent consumers

For events and messages, the event ID is the idempotency key.

**1. Processed-events table (dedup), in the same transaction as the side effect:**

```sql
CREATE TABLE processed_events (
    consumer   text,
    event_id   uuid,
    processed_at timestamptz DEFAULT now(),
    PRIMARY KEY (consumer, event_id)
);

BEGIN;
INSERT INTO processed_events (consumer, event_id) VALUES ('shipping', :event_id)
    ON CONFLICT DO NOTHING;              -- 0 rows → duplicate → skip
-- if 1 row inserted: do the business change here
COMMIT;
```

Because both are in one transaction, either the event is marked processed **and** the change happened, or neither.

**2. Natural keys and upserts:**

```sql
INSERT INTO shipments (order_id, address, status) VALUES (:order, :addr, 'CREATED')
    ON CONFLICT (order_id) DO NOTHING;   -- one shipment per order, however many deliveries
```

**3. Conditional state transitions:**

```sql
UPDATE orders SET status = 'SHIPPED' WHERE id = :id AND status = 'PAID';
-- a duplicate finds status already SHIPPED and changes nothing
```

**4. Version checks for out-of-order events:**

```sql
UPDATE accounts SET balance = :new_balance, version = :v
WHERE id = :id AND version < :v;          -- ignore older or repeated events
```

**5. Side effects outside your database** (emails, third-party APIs): record the intent in your database first (outbox, keyed by event ID), and pass an idempotency key to the third party if it supports one. Where it doesn't (most email providers), accept rare duplicates or deduplicate by keeping a "sent" record before calling, knowing a crash in between can still duplicate.

### End-to-end idempotency

A chain is only as idempotent as its weakest link:

```text
Client ──(Idempotency-Key K)──▶ Payment API ──(key K or derived)──▶ PSP
                                     │
                                     └──(event ID)──▶ Kafka ──▶ Ledger consumer (dedup by event ID)
```

- The client generates K once per checkout attempt and reuses it on retries.
- The API claims K and passes K (or `K:capture`) to the PSP, which deduplicates its side.
- Events carry unique IDs; every consumer deduplicates.
- Saga steps use `(sagaId, step)` as their key.

### Exactly once is a combination

| Layer | Guarantee |
|---|---|
| Delivery (broker, network) | At least once |
| Processing (your consumer) | Idempotent |
| Result | **Effectively once** |

Kafka's exactly-once semantics cover read-process-write **within Kafka**. The moment a side effect leaves Kafka (a database, an API), idempotency is your job.

---

## Worked example: checkout on a flaky mobile network

1. The app creates `K = uuid()` when the user taps "Pay", stores it with the pending checkout, and sends `POST /payments` with `Idempotency-Key: K`.
2. The API inserts `K` as `IN_PROGRESS` with the request hash. Success: it owns K.
3. It calls the PSP's create-payment endpoint with the PSP's idempotency key header set to K.
4. The PSP charges the card and responds, but the mobile connection drops before our response reaches the app.
5. The app retries with the same K. The API finds K `COMPLETED` with a matching hash and **replays** the stored 201 response. No second charge.
6. Variant: our server crashed after step 3 but before recording. K is stuck `IN_PROGRESS`. The retry gets 409; a recovery job asks the PSP for the payment created with key K, records the result, and the next retry replays it.
7. Variant: the user taps "Pay" twice quickly. Both taps reuse the same pending checkout's K (the app generated it once per checkout, not per tap), so the second is a replay or a 409.

---

## Trade-offs

| Gain | Cost |
|---|---|
| Safe retries everywhere | A key store (rows, storage, cleanup) |
| Correct money movement | Extra write per operation |
| Simple client retry logic | Clients must generate and persist keys properly |
| Effectively-once processing | Dedup tables grow; need retention and partitioning |
| Robustness to redelivery | Careful handling of in-progress and crash states |

---

## In Spring Boot

**API idempotency with short transactions around the external call:**

```java
@Entity
@Table(name = "idempotency_keys")
class IdempotencyRecord {
    @Id String key;                         // scoped as "<clientId>:<key>"
    String requestHash;
    String status;                          // IN_PROGRESS, COMPLETED
    Integer httpStatus;
    @JdbcTypeCode(SqlTypes.JSON) @Column(columnDefinition = "jsonb") String responseBody;
    Instant createdAt;
    Instant expiresAt;
}

@Service
class IdempotencyStore {
    private final JdbcTemplate jdbc;
    private final IdempotencyRepository repo;

    IdempotencyStore(JdbcTemplate jdbc, IdempotencyRepository repo) {
        this.jdbc = jdbc;
        this.repo = repo;
    }

    /** Returns empty if we claimed the key, otherwise the existing record. */
    @Transactional
    public Optional<IdempotencyRecord> claim(String key, String requestHash) {
        int inserted = jdbc.update("""
                insert into idempotency_keys (key, request_hash, status, created_at, expires_at)
                values (?, ?, 'IN_PROGRESS', now(), now() + interval '24 hours')
                on conflict (key) do nothing
                """, key, requestHash);
        return inserted == 1 ? Optional.empty() : repo.findById(key);
    }

    @Transactional
    public void complete(String key, int status, String body) {
        jdbc.update("update idempotency_keys set status = 'COMPLETED', http_status = ?, response_body = ?::jsonb where key = ?",
                status, body, key);
    }

    @Transactional
    public void release(String key) {                     // transient failure: allow a clean retry
        jdbc.update("delete from idempotency_keys where key = ? and status = 'IN_PROGRESS'", key);
    }
}

@RestController
class PaymentController {
    @PostMapping("/api/v1/payments")
    ResponseEntity<String> pay(@RequestHeader("Idempotency-Key") String rawKey,
                               @RequestBody PaymentRequest req, Principal client) {
        String key = client.getName() + ":" + rawKey;
        String hash = sha256(canonicalJson(req));

        Optional<IdempotencyRecord> existing = store.claim(key, hash);
        if (existing.isPresent()) {
            IdempotencyRecord r = existing.get();
            if (!r.requestHash.equals(hash)) return ResponseEntity.unprocessableEntity().build();
            if ("IN_PROGRESS".equals(r.status)) return ResponseEntity.status(HttpStatus.CONFLICT).build();
            return ResponseEntity.status(r.httpStatus).body(r.responseBody);           // replay
        }

        try {
            PaymentResult result = psp.createPayment(req, rawKey);                    // PSP dedupes on the same key
            String body = toJson(result);
            store.complete(key, 201, body);
            return ResponseEntity.status(HttpStatus.CREATED).body(body);
        } catch (PaymentDeclinedException declined) {                                 // deterministic: store it
            String body = toJson(declined.problem());
            store.complete(key, 402, body);
            return ResponseEntity.status(HttpStatus.PAYMENT_REQUIRED).body(body);
        } catch (TransientPspException e) {
            // Outcome unknown: keep IN_PROGRESS for the recovery job, which asks the PSP by key.
            throw e;
        }
    }
}
```

**Idempotent Kafka consumer:**

```java
@KafkaListener(topics = "payments")
@Transactional
public void on(PaymentCaptured event) {
    int fresh = jdbc.update("""
            insert into processed_events (consumer, event_id) values ('ledger', ?)
            on conflict do nothing
            """, event.eventId());
    if (fresh == 0) return;                       // duplicate delivery
    ledger.post(event);                           // same transaction as the dedup row
}
```

---

## Failure modes

| Failure | Cause | Fix |
|---|---|---|
| Double charge on retry | No key, or key generated per attempt | One key per logical operation, persisted by the client |
| Two concurrent retries both execute | Check-then-insert race | Claim with a unique constraint first |
| Retry with a different amount succeeds | Key not bound to the request | Store and compare a request hash |
| Key stuck in progress | Crash between call and record | Recovery job querying the downstream by key |
| Client can never succeed | Transient failure stored as final | Only store deterministic outcomes |
| Duplicate side effects downstream | Consumers not idempotent | Dedup tables, upserts, conditional updates |
| Dedup table grows forever | No retention | Expiry, time partitioning |

---

## At scale: what changes

- Idempotency stores move to fast key-value stores (DynamoDB conditional writes, Redis with persistence for short windows), partitioned by key, with TTLs.
- Dedup windows become explicit design parameters (how long can a duplicate arrive?), tied to retry policies and broker retention.
- Platform libraries standardise the protocol so every team implements it the same way.

---

## The follow-up ladder

1. **"How do you stop double charges?"** → Idempotency keys: the client sends the same key on every retry, and we replay the stored result.
2. **"Two retries arrive at the same millisecond."** → We insert the key under a unique constraint before doing anything, so one wins; the other gets 409 or waits for the result.
3. **"The server crashes after charging, before saving the result."** → The key stays in progress; a recovery job asks the PSP for the outcome of that key, because we passed the same key to the PSP, which also deduplicated.
4. **"What about the events you publish afterwards?"** → They're published via the outbox with unique event IDs, and every consumer records processed IDs in the same transaction as its side effect.

---

## Defend it

> "Every payment and order creation takes an Idempotency-Key, generated once per checkout by the client. We claim the key under a unique constraint before doing anything, bind it to a hash of the request, call the PSP outside any transaction with the same key so its side is deduplicated too, and store the final response to replay on retries. A crash mid-request leaves the key in progress for a recovery job that asks the PSP. Downstream, every consumer deduplicates by event ID in the same transaction as its side effect, which turns at-least-once delivery into effectively-once processing."

---

## Common mistakes

- Checking for a key without a unique constraint.
- Server-generated keys per request (a retry gets a new key).
- Not binding keys to the request body.
- Holding a transaction open across the external call.
- Caching transient failures as final responses.
- Believing broker "exactly once" removes the need for idempotent consumers.
- No expiry on keys or dedup rows.

---

## Check yourself

<details>
<summary>1. Is `DELETE /items/5` idempotent if the second call returns 404?</summary>

Yes. Idempotency is about the resulting state: the item is gone after one call or many. Different response codes on repeats are acceptable.
</details>

<details>
<summary>2. Why must the idempotency key be inserted before executing, not after?</summary>

If you only check for its existence and insert after executing, two concurrent retries both pass the check and both execute. Inserting first under a unique constraint lets exactly one proceed.
</details>

<details>
<summary>3. A client retries with the same key but a different amount. What should happen?</summary>

Reject with 422: the key is bound to the original request's hash. Silently replaying the old response or executing the new one would both be wrong.
</details>

<details>
<summary>4. Why shouldn't a downstream timeout be stored as the final response for a key?</summary>

The outcome is unknown and the failure may be transient. Storing it would make every retry return the same failure forever. Keep the key in progress (or release it) and resolve the outcome first.
</details>

<details>
<summary>5. How do you make "send a welcome email" idempotent when the email provider has no idempotency support?</summary>

Record the intent keyed by the event ID (an outbox or "sent" table) and check it before sending. A crash between sending and recording can still duplicate rarely, which is usually acceptable for email; for anything stricter, choose a provider that supports idempotency keys.
</details>

<details>
<summary>6. Why put the processed-event insert and the business change in the same transaction?</summary>

So they succeed or fail together. If they were separate, a crash between them could mark an event processed without doing the work (lost update) or do the work without marking it (duplicate on redelivery).
</details>

---

## Recap

- Duplicates are inevitable: clients, proxies, brokers and consumers all retry.
- Idempotent means the same end state however many times it runs.
- API idempotency keys: claim first under a unique constraint, bind to a request hash, replay stored responses, handle in-progress and crash states, expire keys.
- Consumers: dedup tables in the same transaction, upserts on natural keys, conditional transitions, version checks.
- Carry idempotency end to end, including third parties. Effectively-once = at-least-once + idempotency.

---

**Next: [Lesson 28, Unique ID generation](28-unique-ids.md)**
