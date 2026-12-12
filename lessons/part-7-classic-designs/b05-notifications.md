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

## Data model

```text
notification_requests   (idempotency_key PK, user_id, template_id, params, priority, channels, created_at, status)
user_preferences        (user_id, channel, category → enabled, quiet_hours, timezone)
devices                 (user_id, device_token, platform, last_seen, valid)
delivery_attempts       (notification_id, channel PK, status, provider, attempts, last_error, provider_message_id)
templates               (template_id, version, locale, channel, body)
```

## Flow

```mermaid
sequenceDiagram
    participant P as Producer service
    participant API as Notification API
    participant DB as Store
    participant Q as Priority queues
    participant W as Channel worker
    participant PR as Provider (APNs/FCM/SMS/email)
    P->>API: send {idempotency_key, user, template, params}
    API->>DB: insert request (unique key) → duplicate? return existing
    API->>Q: enqueue by priority
    Q->>W: consume
    W->>DB: check preferences and quiet hours, render template
    W->>DB: claim attempt (notification, channel)
    W->>PR: send (provider idempotency key if supported)
    PR-->>W: accepted / error
    W->>DB: record outcome
    PR-->>API: delivery callback (delivered, bounced)
```

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Provider outage | Channel fails | Retry with backoff; fail over to a secondary provider |
| Provider rate limit | 429s | Per-provider token bucket; spread bulk sends |
| Worker crash after send, before record | Possible duplicate | Claim before send, provider idempotency keys, accept rare duplicates for email/SMS |
| Invalid device tokens | Wasted sends | Mark tokens invalid on provider feedback |
| Bulk campaign floods queues | Security codes delayed | Separate high-priority queue and workers |
| User opts out mid-campaign | Unwanted messages | Check preferences at send time |

## Scaling to 10×

- Shard queues and workers per channel and priority; autoscale on lag.
- Campaign expansion as a batch job producing batches over time.
- Provider diversity per region for capacity and resilience.

## Interviewer follow-ups

1. **"How do you avoid sending the same SMS twice?"** → Idempotency at the API and a claimed delivery attempt per channel; providers that support idempotency keys get them.
2. **"How does a login code never wait behind a marketing blast?"** → Separate high-priority queues and dedicated workers.
3. **"What if APNs is down?"** → Retry with backoff; for critical messages fall back to SMS or email per user preference.
4. **"How do you avoid spamming users?"** → Aggregation windows, per-user rate limits, quiet hours and preference checks.

---

## Defend it

> "The notification API dedupes by idempotency key, applies preferences and templates, and enqueues by priority, so security codes never queue behind campaigns. Channel workers send through providers with per-provider rate limits and failover, record every attempt to avoid duplicates on redelivery, retry transient errors with backoff and park permanent failures in a DLQ."

---

## Check yourself

<details>
<summary>1. Why check preferences at send time and not only at enqueue time?</summary>

Queued notifications may wait minutes or hours (bulk campaigns, retries); the user might opt out or enter quiet hours in between.
</details>

<details>
<summary>2. Why process provider callbacks asynchronously?</summary>

Providers retry webhooks on slow responses; acknowledging fast and processing from a queue avoids duplicates and keeps the callback endpoint resilient.
</details>

<details>
<summary>3. How do you send a campaign to 20 million users without overwhelming providers?</summary>

Expand recipients in batches, enqueue on the bulk queue, and let per-provider rate limiters pace delivery over minutes or hours, respecting time zones.
</details>

---

## Recap

- Idempotency at the API, claimed attempts per channel, and provider keys prevent duplicates.
- Priority queues isolate critical messages from bulk sends.
- Per-provider rate limits and failover; preferences checked at send time.
- Callbacks update delivery state and clean invalid addresses.

---

**Next: [B6, Ticket booking](b06-ticket-booking.md)**
