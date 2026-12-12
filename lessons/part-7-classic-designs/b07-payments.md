# B7: Payment system

> ← [B6, Ticket booking](b06-ticket-booking.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B8, Image and video upload and delivery](b08-image-and-video-upload.md) →

## Requirements

- **Functional:** accept payments from customers to merchants via external payment providers (PSPs); refunds; track every money movement; pay out merchants.
- **Non-functional:** **exactly-once effect** (never double-charge, never lose a payment); strong consistency and full auditability; high availability for checkout; security and PCI compliance; reconciliation with providers and banks.

## High-level design

```mermaid
flowchart LR
    C["Checkout"] --> PAPI["Payment API<br/>(idempotency keys)"]
    PAPI --> PDB[("Payments DB<br/>state machine")]
    PAPI --> PSP["External PSP<br/>(Stripe, Adyen)"]
    PSP -->|"webhooks"| WH["Webhook handler"]
    WH --> PDB
    PDB -->|"outbox"| K["Kafka"]
    K --> LED["Ledger service<br/>(double-entry, append-only)"]
    REC["Reconciliation job"] --> LED
    REC --> SET["PSP settlement files"]
```

## Deep dive 1: idempotency end to end

- The client sends an `Idempotency-Key` per checkout attempt. The payment API inserts it under a unique constraint before doing anything ([Lesson 27](../part-3-scale-and-reliability/27-idempotency.md)).
- The same key (or a derived one) is passed to the PSP, so the external charge is also deduplicated.
- The external call happens outside any database transaction, and the result is stored in a second transaction.

## Deep dive 2: the payment state machine and unknown outcomes

```
CREATED → AUTHORISING → AUTHORISED → CAPTURED → (REFUNDED)
                 │
                 └→ FAILED
```

- A timeout from the PSP doesn't mean failure. The payment stays `AUTHORISING` (unknown), and a recovery job queries the PSP by idempotency key, or the webhook arrives and resolves it. **Never retry with a new key** on an unknown outcome.
- Webhooks are delivered at least once and out of order: verify signatures, deduplicate by event ID, and only allow valid state transitions.

## Deep dive 3: the ledger and reconciliation

- A **double-entry ledger**: every movement is recorded as balanced debit and credit entries (customer → merchant → fees). Entries are **append-only**; corrections are new entries, never updates.
- Balances are derived from entries (or maintained alongside them in the same transaction).
- **Reconciliation:** daily jobs compare internal records with PSP settlement reports and bank statements, and flag mismatches for investigation. This is how you catch the bugs and edge cases that no design fully prevents.

## What a senior adds

- PCI scope reduction: card details are tokenised by the PSP and never touch our servers.
- Money as integer minor units (pence) or decimal types, never floating point; currency on every amount.
- Synchronous replication and point-in-time recovery for the payments database (RPO = 0).

## Defend it

> "Idempotency keys run end to end, from client to our API to the PSP, so retries can't double-charge. Payments are a state machine, and a PSP timeout leaves the payment in an unknown state that a recovery job or webhook resolves, never a blind retry. Every movement goes into an append-only double-entry ledger via the outbox, and daily reconciliation against PSP settlement files catches anything that slipped through."

---

**Next: [B8, Image and video upload and delivery](b08-image-and-video-upload.md)**
