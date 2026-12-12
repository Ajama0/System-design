# A10: Conflict resolution and CRDTs

> ← [A9, Time, clocks and ordering](a09-time-and-clocks.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A11, Probabilistic data structures](a11-probabilistic-structures.md) →

## Why interviewers ask

Any design with multi-leader writes, offline clients or AP stores eventually asks: "two people changed the same thing at the same time; who wins?"

## Strategies

| Strategy | How | Trade-off |
|---|---|---|
| Avoid conflicts | Route all writes for a key to one leader (home region, partition owner) | Simplest; costs latency for distant writers |
| Last-write-wins | Highest timestamp wins | Silently loses data; clock skew picks the "wrong" winner |
| Keep siblings | Store all concurrent versions; the app or user merges | Correct, but pushes complexity to the app |
| Application merge logic | Domain rules, e.g. union of shopping cart items | Correct for that domain; deletes need care (a removed item can reappear) |
| **CRDTs** | Data types whose merge is mathematically guaranteed to converge | Automatic and correct, limited to supported types, metadata overhead |

## CRDTs (conflict-free replicated data types)

Replicas update independently and merge in any order, and all converge to the same state, because merge is commutative, associative and idempotent.

- **G-Counter:** each replica keeps its own count; the value is the sum; merge takes the per-replica maximum.
- **PN-Counter:** two G-Counters, increments and decrements.
- **OR-Set (observed-remove set):** adds and removes tagged with unique IDs, so a concurrent add and remove resolve sensibly.
- **LWW-Register:** last-writer-wins, explicitly.
- **Sequence CRDTs** (RGA, and libraries like Yjs and Automerge) for collaborative text editing.

Used by Riak, Redis Enterprise active-active, and collaborative editors. Google Docs-style editors historically used **operational transformation (OT)**, which needs a central server to order operations; CRDTs work peer-to-peer and offline.

## What it means for your design

- First, try to **avoid** conflicts with single-writer ownership.
- Counters and sets replicated across regions: CRDTs.
- Money: never resolve conflicts automatically. Use a single source of truth and strong consistency.

## Defend it

> "Likes are counted in each region and replicated as a PN-counter CRDT, so concurrent increments merge without losing any. Account balances never use multi-leader writes: each account has one home region that owns its writes, because no automatic merge is acceptable for money."

---

**Next: [A11, Probabilistic data structures](a11-probabilistic-structures.md)**
