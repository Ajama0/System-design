# B6: Ticket booking

> ← [B5, Notification system](b05-notifications.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B7, Payment system](b07-payments.md) →

## Requirements

- **Functional:** browse events and seat maps; reserve seats for a short time; pay and confirm; release on timeout or failure.
- **Non-functional:** **never double-book a seat** (strong consistency on reservations); browsing is eventually consistent and highly available; handle massive spikes on popular releases (millions of users for thousands of seats); fairness.

## High-level design

```mermaid
flowchart LR
    U["Users"] --> CDN["CDN<br/>event pages"]
    U --> WR["Virtual waiting room"]
    WR --> BK["Booking service"]
    U --> EV["Event service<br/>(cached reads)"]
    BK --> DB[("Postgres<br/>seats, reservations")]
    BK --> R["Redis<br/>seat holds with TTL"]
    BK --> PAY["Payment service"]
    EX["Expiry worker"] --> DB
```

## Deep dive 1: preventing double booking

The reservation must be atomic in the source of truth:

```sql
-- Option A: conditional update on the seat row
UPDATE seats
   SET status = 'HELD', held_by = :user, hold_expires_at = now() + interval '10 minutes'
 WHERE event_id = :event AND seat_id = :seat
   AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < now()));
-- 1 row updated → you hold it; 0 rows → someone else does

-- Option B: unique constraint on confirmed bookings
CREATE UNIQUE INDEX one_booking_per_seat ON bookings (event_id, seat_id) WHERE status = 'CONFIRMED';
```

- Holds expire so abandoned carts release seats; an expiry worker (or the conditional update itself) reclaims them.
- Payment uses an idempotency key; confirmation happens only if the hold is still valid and owned by this user.
- A Redis hold with TTL (`SET seat:{event}:{seat} user NX EX 600`) can absorb the read-heavy "is it free?" checks, but the database update is the final authority.

## Deep dive 2: surviving the spike

- **Virtual waiting room:** users join a queue and are admitted at a rate the booking service can handle; everyone else sees their position. This turns an unmanageable spike into a steady flow and gives fairness (first come, first served).
- Event and seat-map pages are served from the CDN and cache with short TTLs. The seat map may be slightly stale; the reservation step is the real check.
- Pre-scale before known on-sale times, and shed load at the edge.

## What a senior adds

- Seat-level contention is per row, so it scales across seats; for general admission (one counter), use a conditional decrement or pre-split inventory into buckets.
- Bot protection: CAPTCHAs, per-account limits, verified fan programmes.

## Data model

```sql
CREATE TABLE seats (
    event_id        bigint,
    seat_id         text,
    section         text,
    price_minor     bigint,
    status          text NOT NULL DEFAULT 'AVAILABLE',   -- AVAILABLE, HELD, SOLD
    held_by         bigint,
    hold_expires_at timestamptz,
    version         int NOT NULL DEFAULT 0,
    PRIMARY KEY (event_id, seat_id)
);

CREATE TABLE bookings (
    booking_id      uuid PRIMARY KEY,
    event_id        bigint,
    seat_id         text,
    user_id         bigint,
    status          text,                                -- PENDING_PAYMENT, CONFIRMED, CANCELLED
    idempotency_key text UNIQUE,
    created_at      timestamptz DEFAULT now()
);
CREATE UNIQUE INDEX one_confirmed_booking_per_seat
    ON bookings (event_id, seat_id) WHERE status = 'CONFIRMED';
```

Seats are partitioned by `event_id`, so all contention for one event lives together (and big events can be isolated).

## Booking flow

```mermaid
sequenceDiagram
    participant U as User
    participant WR as Waiting room
    participant B as Booking service
    participant DB as Seats DB
    participant P as Payment
    U->>WR: join queue
    WR-->>U: admitted (signed token)
    U->>B: hold seat 14C (token)
    B->>DB: conditional UPDATE → HELD until +10 min
    DB-->>B: 1 row (held) / 0 rows (taken)
    U->>B: pay (idempotency key)
    B->>P: authorise
    P-->>B: ok
    B->>DB: confirm if hold valid and owned → SOLD, insert CONFIRMED booking
    B-->>U: ticket
```

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| User abandons after holding | Seat locked | Hold expires; conditional update treats expired holds as free |
| Payment succeeds, confirm fails | Charged without a ticket | Retry confirm; if hold expired and seat resold, refund automatically (saga) |
| Payment times out | Unknown outcome | Query PSP by idempotency key before deciding |
| Bots grab holds | Real fans locked out | Waiting room tokens, CAPTCHA, per-account limits |
| Database hot partition for one event | Latency spikes | Waiting room caps admission; read traffic from cache |
| Waiting room down | Stampede on booking | Fail closed for on-sale events (better to pause than collapse) |

## Scaling to 10×

- The waiting room scales independently (static pages plus a token service); admission rate is the dial.
- Seat maps served from cache with short TTLs; holds are the only strongly consistent writes.
- Very large events get dedicated database capacity.

## Interviewer follow-ups

1. **"Two users click the same seat at the same moment."** → The conditional update succeeds for exactly one; the other sees "just taken" and the map refreshes.
2. **"Why holds instead of selling immediately?"** → Payment takes time; holds keep the seat for the buyer without locking it in a database transaction for minutes.
3. **"What if the hold expires during payment?"** → Confirmation checks the hold; if it lapsed and the seat was resold, the payment is voided or refunded.
4. **"How is it fair?"** → The waiting room admits in arrival order, with tokens bound to the session.

---

## Defend it

> "Reservations are a conditional update on the seat row, or a unique constraint on confirmed bookings, so two users can't both get the seat. Holds expire after 10 minutes and confirmation requires a valid hold plus an idempotent payment. Browsing is served from CDN and cache, and popular on-sales go through a virtual waiting room that admits users at the rate the booking service can take."

---

## Check yourself

<details>
<summary>1. Why is the conditional update better than SELECT then UPDATE for holds?</summary>

The check (available or expired hold) and the write happen atomically in one statement, so two concurrent requests can't both see "available" and both hold the seat.
</details>

<details>
<summary>2. What does the partial unique index on confirmed bookings protect against?</summary>

Any bug or race in the hold logic that would confirm two bookings for the same seat: the database rejects the second confirmation regardless of isolation level.
</details>

<details>
<summary>3. Why fail closed if the waiting room breaks during a major on-sale?</summary>

Letting millions of users hit the booking service at once would overload it and fail everyone; pausing admission degrades gracefully and protects correctness.
</details>

---

## Recap

- Holds via conditional updates, expiring automatically; confirmations guarded by a partial unique index.
- Idempotent payments; sagas refund when confirmation can't complete.
- A waiting room turns spikes into a controlled flow and provides fairness.
- Browse from cache; only holds and confirmations need strong consistency.

---

**Next: [B7, Payment system](b07-payments.md)**
