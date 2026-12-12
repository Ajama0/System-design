# A6: Consistent hashing and rebalancing

> ← [A5, Quorums and leaderless replication](a05-quorums-and-leaderless.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A7, Kafka internals](a07-kafka-internals.md) →

## What you'll learn

- Why we hash keys at all, and exactly why `hash % N` breaks when N changes
- Consistent hashing on a ring, virtual nodes, and replication on the ring
- The alternatives: fixed hash slots (logical shards), rendezvous hashing, jump consistent hash, and bounded-load variants
- How real systems move data when nodes join or leave: Redis Cluster, Cassandra, Citus
- How to choose a scheme for caches, databases and stateful services

---

## Why interviewers ask

Every sharding answer gets the follow-up: "what happens when you add a node?" A strong answer explains the remapping problem with numbers, gives two standard solutions with their trade-offs, and describes how data physically moves without downtime.

---

## Why hash, and why mod N breaks

We assign keys to nodes with a function of the key. We **hash first** because raw keys are rarely uniform: sequential IDs, IDs with fixed patterns (all ending in 0 or 5), strings, clustered values. A good hash (MurmurHash, xxHash) makes similar keys land in unrelated places.

The naive scheme:

```text
node = hash(key) % N
```

spreads keys evenly, but **N is part of the formula**. Change N and almost every key gets a different answer:

| hash(key) | % 4 | % 5 | Moved? |
|---|---|---|---|
| 0 | 0 | 0 | No |
| 1 | 1 | 1 | No |
| 2 | 2 | 2 | No |
| 3 | 3 | 3 | No |
| 4 | 0 | 4 | Yes |
| 5 | 1 | 0 | Yes |
| 6 | 2 | 1 | Yes |
| 7 | 3 | 2 | Yes |
| 8 | 0 | 3 | Yes |
| 9 | 1 | 4 | Yes |
| 10 | 2 | 0 | Yes |
| 11 | 3 | 1 | Yes |

Going from N to N+1 moves about **N/(N+1)** of keys: ~80% from 4 to 5 nodes. For a cache, that's a near-total cache miss storm. For a database, it's a migration of most of your data, while serving traffic. The ideal is to move only **1/(N+1)**: exactly the share the new node should own.

## Consistent hashing

1. Treat the hash space as a **ring** (0 to 2³² − 1, wrapping around).
2. Hash each **node** to a position on the ring.
3. Hash each **key**; walk clockwise to the first node: that node owns the key.

```mermaid
flowchart LR
    K1["key k1"] -->|"clockwise"| B["Node B"]
    K2["key k2"] -->|"clockwise"| C["Node C"]
    K3["key k3"] -->|"clockwise"| A["Node A"]
    A --- B --- C --- A
```

**Adding a node E** between A and B: only keys between A and E, which used to belong to B, move to E. Everything else stays. Expected movement: ~1/N of keys.

**Removing a node B:** only B's keys move, to the next node clockwise.

### The two flaws of the plain ring

1. **Uneven ownership:** with few nodes, random positions leave gaps of very different sizes. One node might own 40% of the ring, another 10%.
2. **Lumpy rebalancing:** a new node takes load from one neighbour only; a failed node dumps all its load on one neighbour, which may then overload.

### Virtual nodes

Place each physical node at **many** points (100 to 256 virtual nodes): `hash("A#0")`, `hash("A#1")`, ...

- Ownership averages out: each physical node owns close to 1/N of the ring.
- A new node takes many small slices from **all** existing nodes.
- A failed node's load spreads across all survivors.
- **Heterogeneous capacity:** give bigger machines more virtual nodes.

Cost: a bigger routing table (N × vnodes entries), and more ranges to track during repairs and streaming.

### Replication on the ring

To store R copies, walk clockwise from the key and take the next **R distinct physical nodes** (skipping vnodes of a node already chosen). Placement can also be **rack- or AZ-aware**: choose replicas in different AZs. Cassandra and Dynamo-style stores do this.

### Lookup

Keep the ring as a sorted map; a lookup is a binary search for the first position ≥ hash(key), wrapping to the start. O(log(N × vnodes)).

```java
public final class ConsistentHashRing {
    private final NavigableMap<Long, String> ring = new TreeMap<>();
    private final int virtualNodes;

    public ConsistentHashRing(int virtualNodes) { this.virtualNodes = virtualNodes; }

    public void addNode(String node) {
        for (int i = 0; i < virtualNodes; i++) ring.put(hash(node + "#" + i), node);
    }

    public void removeNode(String node) {
        for (int i = 0; i < virtualNodes; i++) ring.remove(hash(node + "#" + i));
    }

    public String nodeFor(String key) {
        if (ring.isEmpty()) throw new IllegalStateException("no nodes");
        Map.Entry<Long, String> e = ring.ceilingEntry(hash(key));     // first node clockwise
        return (e != null ? e : ring.firstEntry()).getValue();          // wrap around
    }

    /** The next `copies` distinct physical nodes clockwise, for replication. */
    public List<String> replicasFor(String key, int copies) {
        List<String> out = new ArrayList<>();
        for (String node : ring.tailMap(hash(key), true).values()) {
            if (!out.contains(node)) out.add(node);
            if (out.size() == copies) return out;
        }
        for (String node : ring.values()) {                              // wrap around
            if (!out.contains(node)) out.add(node);
            if (out.size() == copies) break;
        }
        return out;
    }

    private static long hash(String s) {
        try {
            byte[] d = MessageDigest.getInstance("MD5").digest(s.getBytes(StandardCharsets.UTF_8));
            return ((long) (d[3] & 0xFF) << 24) | ((d[2] & 0xFF) << 16) | ((d[1] & 0xFF) << 8) | (d[0] & 0xFF);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

With 150 virtual nodes and 4 → 5 nodes, this moves about 20% of keys (verified with 100,000 keys), versus about 80% for mod N.

## The alternatives

### Fixed hash slots (logical shards)

```text
slot = hash(key) % S        (S fixed forever, e.g. 1,024 or 16,384)
node = slot_map[slot]       (small table, changes when you rebalance)
```

- Adding a node: reassign some slots to it and move only those slots' data.
- Explicit, inspectable placement; easy to move one hot slot to its own node.
- Needs a slot map stored somewhere strongly consistent and cached by routers.
- Choose S well above the maximum number of nodes you'll ever have.

Used by **Redis Cluster** (16,384 slots), **Citus** (fixed shard count per distributed table), **Vitess** (keyspace ranges), **Couchbase** (1,024 vBuckets), **Elasticsearch** (fixed primary shard count per index), and Instagram's Postgres sharding.

Virtual nodes and hash slots are close cousins: both add an indirection layer so physical changes don't change the key's logical home.

### Rendezvous hashing (highest random weight)

For each key, compute `score = hash(key, node)` for every node and pick the highest.

- Adding or removing a node only moves keys whose top score was that node: minimal movement, perfectly even in expectation.
- No ring or table, just the node list.
- O(N) per lookup, which is fine for tens of nodes (CDN edge selection, small cache clusters).
- Choosing the top R scores gives replicas naturally.

### Jump consistent hash

A compact algorithm (Google, 2014) that maps a key to one of N **numbered** buckets with minimal movement, using no memory.

- Very fast and perfectly balanced.
- Buckets must be numbered 0..N−1 and you can only add or remove at the end, so it suits sharded storage where shards are numbered, not arbitrary node failures.

### Consistent hashing with bounded loads

Plain consistent hashing balances **keys**, not **load**: a few hot keys can overload one node. The bounded-loads variant caps each node at, say, 1.25× the average load; a key whose node is full walks clockwise to the next node with capacity. Used for load balancing requests to caches (e.g. by HAProxy and at Vimeo), where keeping affinity matters but overload must be avoided.

### Comparison

| Scheme | Movement on change | Balance | Lookup cost | State | Best for |
|---|---|---|---|---|---|
| `hash % N` | ~N/(N+1) | Even | O(1) | None | Fixed node counts only |
| Ring + vnodes | ~1/N | Good with many vnodes | O(log V) | Ring | Leaderless stores, caches |
| Fixed slots + map | Only moved slots | Controlled | O(1) | Slot map | Databases, Redis Cluster, explicit rebalancing |
| Rendezvous | ~1/N | Even | O(N) | Node list | Small clusters, edge selection |
| Jump hash | ~1/N | Even | O(log N) | None | Numbered shards that grow at the end |
| Bounded loads | ~1/N plus overflow | Load-capped | O(log V) | Ring + load | Request routing with hot keys |

## How data actually moves

None of these schemes moves data by itself; they only say where data **should** be. Moving it live follows the same pattern everywhere:

1. **Add the node** and assign it ranges or slots (nothing served from it yet).
2. **Copy** a snapshot of the affected data while the old owner serves traffic.
3. **Catch up** on changes during the copy (streaming, logical replication, change logs).
4. **Cut over:** briefly route writes for that range to the new owner (or double-write), update the map, then route reads.
5. **Clean up** the old copies.

**Redis Cluster** migrates slot by slot: the source marks a slot `MIGRATING`, the target `IMPORTING`; keys are moved with `MIGRATE`; during migration, a request for a key that's already moved gets an **`ASK`** redirect (one-off), and when the slot is done, clients get **`MOVED`** and update their slot map.

**Cassandra** bootstraps a new node: it takes token ranges (with vnodes, many small ones), **streams** the data for those ranges from existing replicas, receives writes for those ranges during bootstrap (as a pending replica), then starts serving reads. Old owners run `nodetool cleanup` to delete data they no longer own.

**Citus** moves shards with its rebalancer using logical replication: copy the shard, replicate changes, briefly block writes to that shard, switch metadata, drop the old copy.

## Choosing in practice

- **Distributed cache client** (memcached-style): ring with vnodes, or rendezvous for small clusters. A node change only invalidates ~1/N of the cache.
- **Postgres sharding:** fixed logical shards with a map (Citus, or application-level). Explicit control matters more than automatic placement.
- **Redis at scale:** Redis Cluster's hash slots; use hash tags (`{user42}:cart`) to keep related keys in one slot.
- **Leaderless KV store:** ring with vnodes and replica placement across AZs.
- **Request routing with affinity** (sending a user's requests to the same cache-warm server): consistent hashing with bounded loads.

---

## What it means for your design

- Never plan to scale a stateful tier with `hash % N` unless N is fixed.
- Name the scheme: "1,024 logical shards mapped to nodes" or "a ring with 256 vnodes per node".
- Explain the movement: copy, catch-up, cutover, cleanup; one range at a time.
- Remember that balanced keys aren't balanced load: plan for hot keys separately.

---

## Defend it

> "Plain hash mod N would remap about 80% of keys going from 4 to 5 nodes, which for a cache is a miss storm and for a database a near-total migration. For the Postgres shards I'd hash into 1,024 fixed logical shards with a slot map in etcd, so adding a node means moving a chosen set of shards with copy, catch-up and a brief per-shard cutover, while every key keeps its logical shard. For the cache tier, clients use a consistent-hash ring with 200 virtual nodes, so a node change only invalidates about 1/N of the cache. Hot keys are handled separately, because balanced keys aren't balanced load."

---

## Check yourself

<details>
<summary>1. Why hash keys before assigning them, instead of using the raw key modulo N?</summary>

Raw keys often have patterns (sequential, fixed suffixes, clustered strings) that would map unevenly; strings can't be used directly. A good hash spreads similar keys unpredictably and evenly.
</details>

<details>
<summary>2. With a plain ring and 3 nodes, one node is overloaded. Why, and what's the fix?</summary>

Random node positions create uneven arcs, so one node owns a larger share of the ring. Virtual nodes (many positions per node) average out ownership.
</details>

<details>
<summary>3. What's the difference between virtual nodes and fixed hash slots?</summary>

Both add indirection. Virtual nodes place many points per node on a ring determined by hashing; fixed slots divide the space into a fixed number of buckets assigned to nodes by an explicit map. Slots give explicit control over placement and movement; vnodes are placement by hashing.
</details>

<details>
<summary>4. During a Redis Cluster slot migration, a client asks the old node for a key that has already moved. What happens?</summary>

The old node replies with an `ASK` redirect to the target node, and the client retries there once (with `ASKING`) without updating its slot map. When the migration completes, the old node replies `MOVED`, and the client updates its map.
</details>

<details>
<summary>5. When would you choose rendezvous hashing over a ring?</summary>

For small node sets where O(N) scoring per lookup is cheap and you want perfect balance and minimal movement without maintaining a ring, such as choosing a CDN edge or a small cache cluster.
</details>

<details>
<summary>6. Consistent hashing balances keys. Why can a node still be overloaded?</summary>

Load isn't uniform across keys: one hot key (a celebrity, a flash-sale product) concentrates traffic on its owner. Use caching, key splitting, or consistent hashing with bounded loads for request routing.
</details>

---

## Recap

- Hash keys for uniformity; `hash % N` remaps ~N/(N+1) of keys when N changes.
- Consistent hashing moves ~1/N; virtual nodes fix uneven ownership and lumpy rebalancing; replicas are the next R distinct nodes.
- Fixed slots with a map give explicit control (Redis Cluster, Citus, Vitess); rendezvous and jump hashing are alternatives; bounded loads handle hot spots in routing.
- Data moves by copy, catch-up, cutover and cleanup, one range or slot at a time.

---

**Next: [A7, Kafka internals](a07-kafka-internals.md)**
