# Lesson 27: Idempotency and delivery semantics

> ← [Lesson 26, Transactions across services: 2PC, sagas and the outbox](26-distributed-transactions.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 28, Unique ID generation](28-unique-ids.md) →

## Why it matters

Networks time out, clients retry, brokers redeliver. Without idempotency, retries become double charges, duplicate orders and repeated emails. It is the foundation of every reliable distributed system.

## The concept

An operation is **idempotent** if doing it twice has the same effect as doing it once.

- Naturally idempotent: `GET`, `PUT` (set to a value), `DELETE`, `SET status = 'SHIPPED'`.
- Not idempotent: `POST /payments`, `balance = balance - 10`, "send email".

**Making writes idempotent:**

1. **Idempotency keys** for APIs: the client generates a key (UUID) per logical operation and sends it on every retry. The server stores `key → result` atomically and returns the stored result on repeats.
2. **Deduplication in consumers:** store processed event IDs (unique constraint) in the same transaction as the side effect.
3. **Natural keys and upserts:** `INSERT ... ON CONFLICT DO NOTHING` keyed by a business identifier.
4. **Conditional updates:** `UPDATE ... WHERE status = 'PENDING'`, so a second run changes nothing.

## The race to handle

Two retries arrive at the same time. Both check "key not seen" and both execute. Fix: **insert the key first with a unique constraint** (status `IN_PROGRESS`), and only the request that wins the insert runs the operation. The loser waits, or returns 409 until the first completes.

## In Spring Boot

```java
@Entity
@Table(name = "idempotency_keys")
class IdempotencyRecord {
    @Id String key;                 // primary key: the database rejects duplicates
    String requestHash;             // reject reuse of a key with a different body
    String status;                  // IN_PROGRESS, COMPLETED
    Integer httpStatus;
    @Column(columnDefinition = "jsonb") String responseBody;
    Instant createdAt;
}

@Service
class PaymentService {
    public PaymentResult pay(String idempotencyKey, PaymentRequest req) {
        // Step 1, own short transaction: claim the key. A concurrent retry hits the primary key and loses.
        Optional<IdempotencyRecord> existing = idempotency.claim(idempotencyKey, hash(req));
        if (existing.isPresent()) {
            return replay(existing.get(), req);          // stored result, 409 if still IN_PROGRESS, 422 if the body differs
        }

        // Step 2, no database transaction open: call the provider with the same key, so it deduplicates too.
        PaymentResult result = processor.charge(req, idempotencyKey);

        // Step 3, own short transaction: store the outcome for future retries.
        idempotency.complete(idempotencyKey, result);
        return result;
    }
}

@Service
class IdempotencyStore {
    @Transactional
    public Optional<IdempotencyRecord> claim(String key, String requestHash) {
        try {
            keys.saveAndFlush(IdempotencyRecord.inProgress(key, requestHash));
            return Optional.empty();                     // we own this key
        } catch (DataIntegrityViolationException alreadyClaimed) {
            return keys.findById(key);
        }
    }

    @Transactional
    public void complete(String key, PaymentResult result) { ... }
}
```

The external call happens outside any database transaction, so a slow provider never holds a connection or locks. If the process crashes between steps 2 and 3, the key stays `IN_PROGRESS`, and a recovery job asks the provider for the outcome of that key.

(In real code, catching the exception inside a transactional method marks the transaction rollback-only; run the insert in its own `REQUIRES_NEW` transaction or use `INSERT ... ON CONFLICT DO NOTHING` and check the row count.)

Pass the same idempotency key to the payment provider (most PSP APIs accept one), so the external charge is also deduplicated. Expire keys after a retention window (e.g. 24 hours to 7 days).

## Defend it

> "Every payment and order creation takes an Idempotency-Key. The key is inserted first under a unique constraint, so concurrent retries can't both run, and completed results are replayed. Consumers deduplicate by event ID in the same transaction as their side effect, which is what turns at-least-once delivery into effectively-once processing."

## Common mistakes

- Checking for the key without a unique constraint (race).
- Generating the idempotency key on the server per request (a retry gets a new key).
- Allowing a reused key with a different request body.
- Believing broker "exactly once" removes the need for idempotent consumers.

---

**Next: [Lesson 28, Unique ID generation](28-unique-ids.md)**
