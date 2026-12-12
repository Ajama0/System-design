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

## Defend it

> "Reservations are a conditional update on the seat row, or a unique constraint on confirmed bookings, so two users can't both get the seat. Holds expire after 10 minutes and confirmation requires a valid hold plus an idempotent payment. Browsing is served from CDN and cache, and popular on-sales go through a virtual waiting room that admits users at the rate the booking service can take."

---

**Next: [B7, Payment system](b07-payments.md)**
