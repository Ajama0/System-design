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

## Going deeper

### Why CRDT merges always converge

A **state-based** CRDT has a merge function that is:
- **Commutative:** merge(a, b) = merge(b, a), so order doesn't matter.
- **Associative:** merge(merge(a, b), c) = merge(a, merge(b, c)), so grouping doesn't matter.
- **Idempotent:** merge(a, a) = a, so duplicates don't matter.

So replicas can exchange state in any order, any number of times, through any path, and still converge. That's exactly the property you need when messages are delayed, duplicated or reordered.

**Operation-based** CRDTs send operations instead of state; operations must commute, and the delivery layer must deliver each exactly once in causal order. Smaller messages, stronger requirements on delivery.

### G-Counter and PN-Counter, worked

```text
G-Counter (grow-only), three replicas:
  A: {A:5, B:0, C:0}     B: {A:0, B:3, C:0}     C: {A:0, B:0, C:2}
  merge = element-wise max → {A:5, B:3, C:2}   value = 10

PN-Counter: one G-Counter for increments (P), one for decrements (N)
  value = sum(P) − sum(N)
```

Why per-replica entries? Because "add my increments to a shared total" isn't idempotent (merging twice would double-count), while "take the max of each replica's own count" is.

### Sets

| CRDT | Semantics | Catch |
|---|---|---|
| G-Set | Add only | Can't remove |
| 2P-Set | Adds and removes; removed elements can't be re-added | Remove is permanent |
| LWW-Element-Set | Each add/remove timestamped; latest wins per element | Depends on clocks |
| **OR-Set** (observed-remove) | Each add gets a unique tag; remove deletes the tags it has observed | A concurrent add (new tag) survives a remove: "add wins" |

The OR-Set's "add wins" is usually what users expect: if one device adds an item while another removes it, the item stays.

### Registers and maps

- **LWW-Register:** a value with a timestamp; latest wins. Simple; loses concurrent updates.
- **MV-Register** (multi-value): keeps all concurrent values for the application to resolve.
- **OR-Map:** a map whose values are CRDTs themselves, enabling nested documents (JSON-like CRDTs, as in Automerge).

### Text and collaborative editing

- **Operational Transformation (OT):** operations are transformed against concurrent ones to preserve intent; typically requires a central server to order operations. Historically used by Google Docs.
- **Sequence CRDTs** (RGA, Logoot, YATA as used in Yjs): each character gets a unique, ordered identifier, so concurrent inserts interleave deterministically. They work peer-to-peer and offline, at the cost of metadata per character (mitigated by run-length encoding and compaction).

### Costs and limits

- **Metadata growth:** tombstones for removed elements, per-replica entries, tags. Needs garbage collection, which requires knowing all replicas have seen a removal.
- **Limited invariants:** CRDTs can't enforce constraints like "balance ≥ 0" or "max 100 tickets" on their own, because enforcing them requires coordination. (Escrow-style approaches pre-allocate budget to replicas.)
- **Semantics may surprise:** "add wins" or "LWW" may not match business rules; choose the type deliberately.

### Where CRDTs are used

- Redis Enterprise active-active (CRDT-based data types across regions), Riak data types, Azure Cosmos DB conflict resolution options.
- Collaborative editors and local-first apps (Yjs, Automerge).
- Counters, presence, likes, carts and sets in multi-region systems.

## The follow-up ladder

1. **"Likes are written in three regions. How do counts stay correct?"** → A PN-counter CRDT: each region counts its own increments, merges take per-region maxima, so no increment is lost or double-counted.
2. **"Why not just add the numbers together when replicating?"** → Replication can deliver the same update twice or out of order; adding isn't idempotent, so totals would drift.
3. **"Could you use a CRDT for stock levels?"** → Not on its own: "never below zero" needs coordination. Single-writer per SKU, or escrow (allocating stock budgets per region), instead.
4. **"How do collaborative editors merge concurrent typing?"** → Sequence CRDTs give every character a unique position identifier, so concurrent inserts interleave deterministically on every replica.

---

## Defend it

> "Likes are counted in each region and replicated as a PN-counter CRDT, so concurrent increments merge without losing any. Account balances never use multi-leader writes: each account has one home region that owns its writes, because no automatic merge is acceptable for money."

---

## Check yourself

<details>
<summary>1. Why must a state-based CRDT merge be idempotent?</summary>

Replicas may receive the same state more than once (retries, gossip through several paths). Idempotent merges make duplicates harmless.
</details>

<details>
<summary>2. In an OR-Set, one device removes "milk" while another concurrently adds "milk". What's the result?</summary>

"Milk" remains: the concurrent add created a new unique tag that the remove never observed, so only the old tags are removed ("add wins").
</details>

<details>
<summary>3. Why can't a plain CRDT enforce "at most 100 tickets sold"?</summary>

Replicas accept operations independently without coordinating, so each could sell up to the limit concurrently. Enforcing a global limit needs coordination or pre-allocating quotas (escrow) to replicas.
</details>

---

## Recap

- CRDT merges are commutative, associative and idempotent, so replicas converge regardless of delivery order or duplication.
- Counters (G, PN), sets (OR-Set "add wins"), registers and maps cover most needs; sequence CRDTs power collaborative text.
- Costs: metadata and tombstones; limits: no global invariants without coordination.
- Prefer avoiding conflicts (single writer) where possible; use CRDTs where concurrent writes are inherent.

---

**Next: [A11, Probabilistic data structures](a11-probabilistic-structures.md)**
