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

## Data model

```sql
CREATE TABLE payments (
    payment_id       uuid PRIMARY KEY,
    order_id         uuid NOT NULL,
    merchant_id      bigint NOT NULL,
    amount_minor     bigint NOT NULL,          -- integer minor units, never floats
    currency         char(3) NOT NULL,
    status           text NOT NULL,            -- CREATED, AUTHORISING, AUTHORISED, CAPTURED, FAILED, REFUNDED
    idempotency_key  text NOT NULL UNIQUE,
    psp              text,
    psp_reference    text,
    version          int NOT NULL DEFAULT 0,
    created_at       timestamptz DEFAULT now(),
    updated_at       timestamptz
);

-- Double-entry ledger: append-only, every transaction balances to zero
CREATE TABLE ledger_entries (
    entry_id        bigserial PRIMARY KEY,
    transaction_id  uuid NOT NULL,             -- groups the balanced entries
    account_id      text NOT NULL,             -- e.g. customer_cash, merchant_payable:42, fees_revenue
    amount_minor    bigint NOT NULL,           -- positive = debit, negative = credit (by convention)
    currency        char(3) NOT NULL,
    created_at      timestamptz DEFAULT now()
);
-- Invariant enforced in the posting transaction: SUM(amount_minor) per transaction_id = 0
```

**Example posting** for a £49.99 payment with a £1.50 fee:

| Account | Amount |
|---|---|
| psp_receivable | +4,999 |
| merchant_payable:42 | −4,849 |
| fees_revenue | −150 |
| **Sum** | **0** |

## State machine with webhooks and recovery

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> AUTHORISING: call PSP (idempotency key)
    AUTHORISING --> AUTHORISED: PSP ok / webhook
    AUTHORISING --> FAILED: declined
    AUTHORISING --> AUTHORISING: timeout → recovery job queries PSP
    AUTHORISED --> CAPTURED: capture
    AUTHORISED --> VOIDED: order cancelled
    CAPTURED --> REFUNDED: refund
```

Transitions are conditional updates (`UPDATE ... SET status = 'AUTHORISED' WHERE payment_id = ? AND status = 'AUTHORISING'`), so duplicate or out-of-order webhooks can't move a payment backwards.

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Client retries checkout | Possible double charge | Idempotency key end to end |
| PSP times out | Unknown outcome | Stay AUTHORISING; recovery job queries the PSP by key; webhook resolves |
| Duplicate or late webhook | Wrong state | Signature check, dedup by event ID, conditional transitions |
| Ledger consumer down | Ledger lags | Outbox keeps events; consumer catches up; balances eventually consistent |
| PSP outage | Checkout fails | Route to a secondary PSP; or accept order as pending and charge later (business decision) |
| Mismatch with settlement file | Money discrepancy | Daily reconciliation flags it for investigation |

## Scaling to 10×

- Shard payments and ledger by merchant (most queries are per merchant).
- Ledger balances: maintain running balances per account alongside entries, or snapshot periodically, so balance reads don't sum millions of rows.
- Multiple PSPs with smart routing (cost, success rate, region).

## Interviewer follow-ups

1. **"How do you guarantee no double charge?"** → One idempotency key per checkout attempt, claimed under a unique constraint and passed to the PSP.
2. **"The PSP call timed out. Retry?"** → Not with a new key: query the outcome by the same key, or wait for the webhook.
3. **"Why a double-entry ledger?"** → Every movement balances, so errors show up as imbalances, and the full history is auditable and immutable.
4. **"How do you find bugs that slipped through?"** → Daily reconciliation against PSP settlement reports and bank statements.

---

## Defend it

> "Idempotency keys run end to end, from client to our API to the PSP, so retries can't double-charge. Payments are a state machine, and a PSP timeout leaves the payment in an unknown state that a recovery job or webhook resolves, never a blind retry. Every movement goes into an append-only double-entry ledger via the outbox, and daily reconciliation against PSP settlement files catches anything that slipped through."

---

## Check yourself

<details>
<summary>1. Why store money as integer minor units?</summary>

Floating point can't represent many decimal amounts exactly (0.1 + 0.2 ≠ 0.3), causing rounding errors that accumulate. Integers in pence (with the currency) are exact.
</details>

<details>
<summary>2. Why is the ledger append-only?</summary>

For auditability and correctness: history is never rewritten; corrections are new balancing entries, so you can always explain how a balance came to be.
</details>

<details>
<summary>3. What protects the payment state machine from out-of-order webhooks?</summary>

Conditional transitions: each update requires the current status to be the expected predecessor, so a late "authorised" event can't overwrite "captured".
</details>

---

## Recap

- Idempotency keys from client to PSP; external calls outside database transactions.
- A payment state machine with conditional transitions; timeouts are unknown, resolved by query or webhook.
- An append-only double-entry ledger fed by the outbox; integer money with currency.
- Reconciliation catches what design can't prevent.

---

**Next: [B8, Image and video upload and delivery](b08-image-and-video-upload.md)**
