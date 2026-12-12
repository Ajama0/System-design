# Lesson 13: Caching

> ← [Lesson 12, CDNs](12-cdns.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 14, Choosing and modelling a database](14-choosing-a-database.md) →

## What you'll learn

- Where caches live in a system and what each layer protects
- The read and write patterns (cache-aside, read-through, write-through, write-behind, refresh-ahead) and their exact race conditions
- Invalidation strategies, including the commit-ordering problem and CDC-driven invalidation
- Eviction policies, sizing, and the hit-ratio maths
- The failure modes interviewers ask about: stampedes, hot keys, penetration, avalanches, cold starts
- How to design caching for correctness, not just speed

---

## Why it matters

Caching is usually the first and cheapest scaling move for read-heavy systems. A cache with a 90% hit ratio removes 90% of reads from the database and turns 5 ms queries into sub-millisecond lookups. It's also the source of some of the nastiest production incidents: stale data that never expires, stampedes that knock over the database, and a cache cluster failure that turns into a full outage because the database can no longer cope.

At senior level, "add Redis" is not an answer. The answer covers what you cache, how it stays correct, how it fails, and what happens to the system behind it when it does.

---

## The concept

### Where caches live

```mermaid
flowchart LR
    B["Browser / app cache"] --> CDN["CDN edge"]
    CDN --> GW["Gateway / reverse proxy cache"]
    GW --> APP["App instance<br/>in-process cache (Caffeine)"]
    APP --> R["Distributed cache<br/>(Redis, Memcached)"]
    R --> DB["Database<br/>(buffer pool, OS page cache)"]
```

| Layer | Latency | Scope | Good for | Watch out for |
|---|---|---|---|---|
| Client | 0 | One user | Static assets, user's own data | Hard to invalidate |
| CDN | ms near the user | Everyone | Public, cacheable responses, media | Never cache private data by mistake |
| In-process | ~µs | One instance | Very hot keys, config, reference data | Each instance has its own copy; inconsistency between instances |
| Distributed (Redis) | ~0.5 to 1 ms | All instances | Shared hot data, sessions, computed results | Network hop, cluster failure modes |
| Database buffer pool | Internal | The database | Hot pages | Not controllable per query |

Each layer protects the one behind it. A senior design often uses two layers for hot data: a small in-process cache with a short TTL in front of Redis.

### What to cache

Good candidates:
- **Read-heavy, rarely changing:** product details, user profiles, configuration, permissions.
- **Expensive to compute:** aggregated stats, rendered fragments, feed pages, recommendation results.
- **Skewed popularity:** the top 10 to 20% of items serve most reads.

Poor candidates:
- Data that must be strongly consistent at every read (balances during a transfer).
- Highly personalised data with no reuse.
- Data that changes more often than it's read.

### The hit-ratio maths

```text
average latency = hit ratio × cache latency + (1 − hit ratio) × (cache latency + DB latency)
database load   = total reads × (1 − hit ratio)
```

| Hit ratio | DB reads at 100,000 reads/s | Avg latency (1 ms cache, 10 ms DB) |
|---|---|---|
| 0% | 100,000/s | 10 ms |
| 80% | 20,000/s | 3 ms |
| 90% | 10,000/s | 2 ms |
| 99% | 1,000/s | 1.1 ms |

The jump from 90% to 99% cuts database load **10×**. That's why hit ratio is the cache metric to watch, and why a cache failure is dangerous: if the database is sized for 1,000 reads/s and the cache disappears, it suddenly receives 100,000.

### Read and write patterns

**Cache-aside (lazy loading)** is the default:

```text
read(key):
    value = cache.get(key)
    if value is missing:
        value = db.query(key)
        cache.set(key, value, ttl)
    return value

write(key, newValue):
    db.update(key, newValue)
    cache.delete(key)           # not cache.set
```

- Only caches what's actually read.
- Survives cache loss (falls back to the database).
- First read after a write or expiry is a miss.

**Why delete instead of update on write?** Two concurrent writers:

```text
Writer A: db.update(x = 1)
Writer B: db.update(x = 2)
Writer B: cache.set(x = 2)
Writer A: cache.set(x = 1)      ← cache now says 1, database says 2, until TTL expiry
```

Deleting avoids ordering the cache writes; the next read loads the current truth.

**The remaining race (read-then-repopulate):**

```text
Reader: cache miss, reads x = 1 from the database
Writer: db.update(x = 2), cache.delete(x)
Reader: cache.set(x = 1)        ← stale value written after the delete
```

It's rare (the reader must be slower than the whole write), and the TTL bounds it. Mitigations: short TTLs on volatile keys, a version number in the cached value that writers bump, or delayed double delete (delete again a short time later). For strict needs, drive invalidation from CDC (below).

**Read-through:** the cache library loads from the database on a miss (e.g. Caffeine `LoadingCache`, or a cache provider with loaders). Same semantics as cache-aside, cleaner application code.

**Write-through:** every write goes to the cache and the database synchronously. The cache is always fresh for written keys, but every write is slower, and you cache data that may never be read.

**Write-behind (write-back):** writes go to the cache and are flushed to the database asynchronously, often batched. Very fast writes and fewer database writes, but data is lost if the cache fails before flushing. Use only for data that tolerates loss: counters, view counts, analytics.

**Refresh-ahead:** popular keys are refreshed before they expire, so users never see a miss on them. Good for a known hot set; wasteful for long-tail keys.

### Invalidation

> There are only two hard things in computer science: cache invalidation and naming things.

| Strategy | How | Pros | Cons |
|---|---|---|---|
| TTL only | Entries expire after N seconds | Simple, self-healing | Stale for up to N seconds |
| Delete on write | Application deletes keys after updating | Fresh quickly | Every writer must know every affected key; misses in multi-service systems |
| Event-driven / CDC | A consumer of the database's change stream deletes or updates keys | Catches every change, including other services and manual fixes, in commit order | Extra pipeline, small delay |
| Versioned keys | Key includes a version (`product:42:v17`); writers bump the version | No delete needed; old entries just age out | Must read the current version first |

**Always set a TTL**, even with explicit invalidation. It's the safety net for every invalidation you'll inevitably miss.

**Commit ordering:** evict **after** the transaction commits. If you evict before commit (or inside the transaction), a concurrent reader can reload the old committed row into the cache, and the commit then lands with a stale cache. In Spring, `@CacheEvict` on a `@Transactional` method runs when the method returns, which can be before the commit. Use `@TransactionalEventListener(phase = AFTER_COMMIT)` or CDC.

**Derived keys:** one row can feed many cache entries (a product appears in its own key, category pages, search results, a "top sellers" list). Track dependencies explicitly, use short TTLs for aggregate views, or use tag-based invalidation.

### Eviction and sizing

When memory fills, something must go:

| Policy | Evicts | Best for |
|---|---|---|
| LRU | Least recently used | General purpose |
| LFU | Least frequently used | Skewed, stable popularity (one viral spike doesn't evict steady favourites) |
| TTL-based | Soonest to expire | Data with natural freshness limits |
| Random | Random key | Cheap approximation |

Redis uses approximated LRU or LFU (`allkeys-lru`, `allkeys-lfu`). Caffeine uses W-TinyLFU, which handles both recency and frequency well.

**Sizing:** estimate the working set: distinct keys read per day × value size × the fraction that's hot. Then check the hit ratio in production and grow or shrink. Watch for **big keys** (a single 50 MB value) and **unbounded keys** (a cache key per search query string).

---

## The failure modes interviewers ask about

### Cache stampede (thundering herd, dog-piling)

A hot key expires. Thousands of concurrent requests miss at once and all query the database for the same value.

Fixes:
- **Single-flight / request coalescing:** only one request per key rebuilds; the others wait for its result. Per instance: `@Cacheable(sync = true)` or Caffeine's loading cache. Across instances: a short Redis lock (`SET lock:key token NX PX 5000`) so one instance rebuilds while others serve the stale value or wait briefly.
- **Serve stale while revalidating:** keep a soft expiry inside the value; after it passes, one request refreshes in the background while everyone gets the slightly stale value.
- **Probabilistic early refresh:** each request refreshes early with a probability that rises as expiry approaches, so refreshes are spread out.
- **TTL jitter:** add ±10% randomness so keys written together don't expire together.

### Cache avalanche

Many keys expire at the same moment (they were all loaded by a warm-up job or a deploy), or the whole cache cluster fails. The database receives the full read load.

Fixes: TTL jitter, staggered warm-up, a replicated cache cluster with failover, and **load shedding plus request coalescing in front of the database** so a cache outage degrades instead of cascading.

### Hot keys

One key (a celebrity profile, a flash-sale product) receives a huge share of traffic and saturates one Redis shard.

Fixes:
- **In-process cache** on each app instance with a short TTL (1 to 5 seconds), so most requests never reach Redis.
- **Key replication:** store copies under `key#0` … `key#N` on different shards and read a random copy; writes update or delete all copies.
- Read replicas for the Redis shard.
- Detect hot keys (Redis `--hotkeys` with LFU, client-side sampling) so you can react.

### Cache penetration

Requests for keys that don't exist (deleted items, random IDs from a scanner) always miss and always hit the database.

Fixes: **negative caching** (cache "not found" for a short TTL), a **Bloom filter** of existing IDs checked before the database, and rate limiting on 404-heavy clients.

### Cold start

After a deploy, a cache flush or a new region launch, the cache is empty and the hit ratio is zero.

Fixes: warm the hottest keys before taking traffic (from access logs or a "top keys" list), ramp traffic gradually, and keep the cache cluster's lifecycle independent from application deploys.

### Inconsistency between layers

An in-process cache on 50 instances holds the old value after Redis was updated.

Fixes: very short in-process TTLs, or broadcast invalidations (Redis pub/sub) to all instances, accepting that they're best effort.

---

## Worked example: product pages at 100,000 reads/s

**Requirements:** product page p99 < 100 ms; price changes visible within 60 seconds; stock shown on the page can be slightly stale (checked again at checkout).

1. **CDN:** public product page HTML or JSON, `max-age=30`, `stale-while-revalidate=60`. Absorbs most anonymous traffic.
2. **Caffeine in-process:** top ~10,000 products, TTL 5 s, protecting Redis from hot keys during sales.
3. **Redis (cache-aside):** product DTO keyed by `product:{id}`, TTL 10 minutes ± 10% jitter.
4. **Invalidation:** a Debezium CDC stream on the products table deletes `product:{id}` in Redis and purges the CDN path for price changes. TTLs bound staleness if the stream lags.
5. **Stock:** not cached with the product; served by a separate endpoint with a 5-second TTL, and the authoritative check happens with a conditional update at checkout.
6. **Protection:** single-flight loading, negative caching of unknown IDs for 30 s, and if Redis is unavailable, the service falls back to replicas with a concurrency limit and sheds excess load with 503s.

Expected: >95% of requests served from CDN or in-process caches, Redis hit ratio >95% for the rest, database load in the low thousands of reads per second.

---

## Trade-offs

| Gain | Cost |
|---|---|
| Lower latency, less database load | Staleness and invalidation complexity |
| Cheap read scaling | Memory cost, another cluster to operate |
| Absorbs spikes | Dangerous dependency: the database may be sized assuming the cache exists |
| In-process speed | Per-instance inconsistency |
| Write-behind speed | Possible data loss |

---

## In Spring Boot

**Redis cache-aside with TTLs per cache:**

```java
@Configuration
@EnableCaching
class CacheConfig {
    @Bean
    RedisCacheManager cacheManager(RedisConnectionFactory cf) {
        RedisCacheConfiguration defaults = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new GenericJackson2JsonRedisSerializer()));
        return RedisCacheManager.builder(cf)
                .cacheDefaults(defaults)
                .withCacheConfiguration("prices", defaults.entryTtl(Duration.ofSeconds(60)))
                .build();
    }
}

@Service
class ProductService {
    @Cacheable(cacheNames = "products", key = "#id", sync = true)   // one loader per key per instance
    public ProductDto get(long id) {
        return repository.findById(id).map(ProductDto::from).orElseThrow(NotFound::new);
    }

    @Transactional
    public ProductDto update(long id, ProductUpdate update) {
        Product p = repository.save(repository.getReferenceById(id).apply(update));
        events.publishEvent(new ProductChanged(id));                   // evict after commit, below
        return ProductDto.from(p);
    }
}

@Component
class ProductCacheEvictor {
    private final CacheManager caches;

    ProductCacheEvictor(CacheManager caches) { this.caches = caches; }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void on(ProductChanged e) {
        caches.getCache("products").evict(e.id());
    }
}
```

**Stampede protection across instances (lock plus stale serving):**

```java
public ProductDto getWithLock(long id) {
    CachedValue<ProductDto> cached = redis.get("product:" + id);
    if (cached != null && !cached.softExpired()) return cached.value();

    boolean rebuild = Boolean.TRUE.equals(lockOps.setIfAbsent("lock:product:" + id, nodeId, Duration.ofSeconds(5)));
    if (rebuild) {
        ProductDto fresh = ProductDto.from(repository.findById(id).orElseThrow());
        redis.set("product:" + id, CachedValue.of(fresh, Duration.ofMinutes(10)), Duration.ofMinutes(15));
        return fresh;
    }
    if (cached != null) return cached.value();                      // someone else is rebuilding: serve stale
    return ProductDto.from(repository.findById(id).orElseThrow());  // no stale copy: fall through (rare)
}
```

The stored value has a **soft** expiry (10 minutes) shorter than the Redis TTL (15 minutes), so there's a window where stale data can be served while one instance refreshes.

**Two-level cache for hot keys:**

```java
private final Cache<Long, ProductDto> local = Caffeine.newBuilder()
        .maximumSize(10_000)
        .expireAfterWrite(Duration.ofSeconds(5))
        .build();

public ProductDto getHot(long id) {
    return local.get(id, this::get);   // in-process first, then the Redis-backed @Cacheable method
}
```

Calling `this::get` inside the same class bypasses Spring's proxy, so `@Cacheable` wouldn't apply. In real code, inject the cached service or put the local cache in a separate bean.

---

## At scale: what changes

- **Cache becomes critical infrastructure:** the database can't survive without it, so the cache cluster needs replication, failover, capacity planning and its own SLO.
- **Multi-region:** each region has its own cache; invalidations must be propagated per region (CDC per region or a global invalidation bus).
- **Memory cost** pushes towards compact serialisation, compression, and caching IDs rather than full objects where hydration is cheap.
- **Hot keys** become routine during events; automatic hot-key detection and local caching become standard.

---

## The follow-up ladder

1. **"Why a cache?"** → Reads outnumber writes 100:1 and the hot set is small, so a cache removes most database load and cuts latency.
2. **"How does it stay correct?"** → Cache-aside, delete after commit, plus a TTL as a safety net.
3. **"What about the race where a reader repopulates a stale value?"** → It's bounded by the TTL; for stricter needs, CDC-driven invalidation follows commit order and catches every writer.
4. **"The hot product's key expires during a flash sale. What happens?"** → Single-flight rebuild with stale serving, plus an in-process cache in front, so the database sees one query, not thousands.
5. **"And if the Redis cluster dies?"** → Reads fall back to replicas behind a concurrency limit with request coalescing; excess load is shed. Redis is replicated with failover, and the hottest keys are warmed first on recovery.

---

## Defend it

> "Cache-aside in Redis for product and metadata reads, with jittered TTLs and eviction after commit driven by CDC, so every writer's changes invalidate the cache in commit order. With a 95% hit ratio the database sees a twentieth of the reads. Hot keys get a five-second in-process layer, and rebuilds are single-flight with stale serving to avoid stampedes. Redis is never the source of truth: if it fails we fall back to replicas behind a concurrency limit and shed load rather than let the database collapse."

---

## Common mistakes

- No TTL.
- Updating the cache on write instead of deleting.
- Evicting before the transaction commits.
- Treating the cache as durable or as the source of truth.
- Sizing the database as if the cache always exists, with no plan for cache failure.
- Not measuring hit ratio.
- Caching personalised responses at a shared layer.
- Unbounded key spaces (caching every search query string).

---

## Check yourself

<details>
<summary>1. Why does caching come before sharding when scaling a read-heavy system?</summary>

It removes reads from the primary, usually the real bottleneck in read-heavy systems, at a fraction of the cost and complexity of sharding. It doesn't help writes or storage, so if those are still the bottleneck after caching, you shard.
</details>

<details>
<summary>2. A popular product's cache entry expires and database CPU spikes to 100%. What happened, and what are three fixes?</summary>

A cache stampede: many concurrent misses queried the database for the same key. Fixes: single-flight rebuilds (one loader, others wait or get stale data), serving stale while one request refreshes, and TTL jitter or probabilistic early refresh.
</details>

<details>
<summary>3. Why delete the cache key on write rather than updating it with the new value?</summary>

Concurrent writers can update the cache in a different order than the database, leaving an older value cached until the TTL. Deleting means the next read loads the current committed value.
</details>

<details>
<summary>4. Your hit ratio drops from 95% to 80%. How much does database read load change?</summary>

Misses go from 5% to 20% of reads: four times the database load. Small hit-ratio changes have large effects, which is why it's the key cache metric.
</details>

<details>
<summary>5. An attacker requests random product IDs that don't exist. What happens and how do you stop it?</summary>

Every request misses and hits the database (cache penetration). Cache negative results briefly, check a Bloom filter of valid IDs before querying, and rate-limit clients with high 404 rates.
</details>

<details>
<summary>6. Why might `@CacheEvict` on a `@Transactional` method leave stale data?</summary>

The eviction can happen when the method returns, before the commit. A concurrent reader can then reload the old committed row into the cache, and the commit lands afterwards. Evict after commit with a transactional event listener, or from CDC.
</details>

<details>
<summary>7. When would you use write-behind caching, and when must you not?</summary>

For high-volume data that tolerates small loss: view counts, likes, analytics. Never for orders, payments or anything whose loss is unacceptable, because writes sitting in the cache are lost if it fails before flushing.
</details>

---

## Recap

- Caches at every layer protect the layer behind; hot data often gets two layers.
- Hit ratio drives database load non-linearly; measure it.
- Cache-aside with delete-after-commit and a TTL is the default; understand its races.
- Invalidation: TTL always, plus delete-on-write or CDC; watch derived keys.
- Know the failure modes: stampede, avalanche, hot keys, penetration, cold start, cross-layer inconsistency.
- Plan for cache failure: the database must degrade gracefully, not collapse.

---

**Next: [Lesson 14, Choosing and modelling a database](14-choosing-a-database.md)**
