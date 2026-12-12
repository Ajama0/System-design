# B5: Notification system

> ← [B4, Chat and messaging](b04-chat.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B6, Ticket booking](b06-ticket-booking.md) →

## Requirements

- **Functional:** services send notifications to users over push, SMS and email; user preferences and opt-outs; templates; scheduled and bulk sends.
- **Non-functional:** reliable (at-least-once, no silent drops); deduplicated (no double SMS); priority (security codes before marketing); respects provider rate limits; scales to bulk campaigns of tens of millions.

## High-level design

```mermaid
flowchart LR
    SVC["Producer services"] --> API["Notification API<br/>(idempotency key)"]
    API --> PREF["Preferences + templates"]
    API --> Q1["Queue: high priority"]
    API --> Q2["Queue: bulk"]
    Q1 --> W["Channel workers<br/>push / SMS / email"]
    Q2 --> W
    W --> P1["APNs / FCM"]
    W --> P2["SMS provider"]
    W --> P3["Email provider"]
    W --> LOG[("Delivery log")]
    W --> DLQ["DLQ"]
```

## Deep dive 1: reliability and deduplication

- Producers send an idempotency key (e.g. `order-123-shipped`). The API stores it and drops repeats.
- Workers record each attempt in a delivery log keyed by (notification, channel), so a redelivered message doesn't send a second SMS.
- Retries with exponential backoff for provider errors; permanent failures (invalid number, unsubscribed) are not retried; exhausted retries go to a DLQ.
- Provider callbacks (delivered, bounced) update the log and suppress future sends to bad addresses.

## Deep dive 2: priority, rate limits and bulk

- Separate queues or topics per priority so a 20M-user campaign never delays a login code.
- Per-provider token buckets match their rate limits; multiple providers per channel for failover.
- Bulk sends are expanded in batches by a scheduler, spread over time, and respect quiet hours and user time zones.

## What a senior adds

- Preference checks at send time (not just at enqueue), because users may opt out in between.
- Template versioning and localisation; aggregation ("5 people liked your post") to avoid spam.
- Compliance: unsubscribe links, consent records, regional regulations.

## Defend it

> "The notification API dedupes by idempotency key, applies preferences and templates, and enqueues by priority, so security codes never queue behind campaigns. Channel workers send through providers with per-provider rate limits and failover, record every attempt to avoid duplicates on redelivery, retry transient errors with backoff and park permanent failures in a DLQ."

---

**Next: [B6, Ticket booking](b06-ticket-booking.md)**
