# Caching and Redis Notes

Reviewed: November 19, 2026. Source: the five-page Caching PDF, covering in-process vs. distributed caching, Redis data types, Spring Cache abstraction, and Redis internals (replication, Sentinel, Cluster, persistence, eviction).

This is a scoped editorial conversion, not a verbatim transcript. In real Spring Boot teams, Redis is almost always consumed behind an abstraction — Spring Cache annotations or Spring Data Redis — not operated directly. Deep Redis Cluster/Sentinel topology internals are trimmed to brief awareness notes; app-level caching decisions get full depth since those are what you actually design and defend in an interview.

Related: [Spring Data](../spring/Spring-Data-Notes.md) (transactions, repositories), [Boot vs. Cloud](../spring/Spring-Boot-Notes.md#7-boot-vs-cloud) (where a dedicated cache/service mesh fits a microservice stack).

## 1. In-process vs. distributed cache

| | In-process (Caffeine, Guava, ConcurrentHashMap) | Distributed (Redis, Memcached) |
|---|---|---|
| **Latency** | Fastest — no network hop | Extra network round trip, but still far cheaper than a DB/external call |
| **Scope** | Local to one JVM instance | Shared across all instances/pods |
| **Consistency across replicas** | None — each pod has its own stale copy after a write | Single shared view (subject to its own replication lag) |
| **Capacity** | Bounded by heap on one instance | Bounded by the cache cluster, independent of app heap |
| **Survives restart/redeploy** | No | Yes (if persistence enabled) |
| **Failure mode** | Cache loss is local; other pods unaffected | A shared cache outage/latency spike affects every pod at once |

**The interview trap:** "just add a cache" ignores this trade-off. A rolling deployment with an in-process cache gives every pod a potentially different stale view until its TTL expires or it's evicted — unsuitable for cross-instance read-your-writes without more coordination. A shared cache reduces divergent copies but does not by itself make database writes and cache updates atomic. It also adds a network dependency: when Redis is slow or down, decide explicitly whether to fall back to the DB, fail closed or circuit-break, considering DB capacity and correctness.

**Two-level caching** (L1 in-process + L2 distributed) is a legitimate real pattern — Caffeine as a short-TTL L1 in front of Redis as L2 — to shave the network hop for very hot keys, accepting a short window of cross-pod staleness on just those keys.

→ How to shrink that staleness window with pub/sub invalidation, and two full implementations (Redisson, Ehcache + Redis): [§8.10–8.12](#810-war-story-local-cache-served-stale-data-and-redis-added-latency).

> ***Write choices under load:*** *write-through updates the backing store as part of the write path, trading latency for a clearer persistence boundary. Write-behind acknowledges a cache update before an asynchronous persistence step: it can absorb bursts, but a crash, lost queue or reordered writes can lose or corrupt acknowledged updates unless durability, ordering, retries and reconciliation are designed explicitly. Write-around writes directly to the store and avoids polluting the cache with rarely reread data; invalidate/update any existing cached value or a later read can still be stale.*

**Freshness follow-up:** TTL is an expiry policy, not an absolute end-to-end staleness guarantee: stale source reads, update races or multiple cache layers can extend the observed window. An HTTP `ETag` with `If-None-Match` validates a representation and can yield `304`; it is not itself a cache invalidation event or a guarantee that every intermediary contacts the origin on each request.

**Stacking two `@Cacheable` annotations for L1 + L2 (Ehcache + Redis) — yes, order matters, and there's a gap.** `@Cacheable` isn't `@Repeatable`, so two of them on one method need `@Caching`, each pointed at a different `cacheManager`:
```java
@Caching(cacheable = {
    @Cacheable(cacheNames = "products-l1", cacheManager = "ehCacheManager", key = "#id"),
    @Cacheable(cacheNames = "products-l2", cacheManager = "redisCacheManager", key = "#id")
})
public Product findById(Long id) { ... }
```
On a **read**, Spring checks the caches in the order the `@Cacheable` entries are declared — L1 (Ehcache) first, then L2 (Redis) — and returns on the first hit, short-circuiting the rest. So yes, order matters: list the fastest/local cache first, or every call pays the Redis round trip even when a hit is sitting one line later in declaration order. On a full **miss** (both L1 and L2 miss), the method runs once and the result is written into *both* caches.

**The gap this doesn't cover:** if L1 misses but L2 hits — the common case right after a redeploy wipes the local Ehcache but Redis still has the value — Spring returns the L2 value *without writing it back into L1*. Write-back to earlier-listed caches only happens when the underlying method actually executes (a full miss), not when a later cache serves the hit. So until that key is naturally re-populated (next full miss) or evicted from Redis, every request on that pod keeps paying the Redis network hop for it — L1 never gets "warmed" from an L2 hit under plain `@Caching`. If true read-through promotion matters, the fix is a custom composite `org.springframework.cache.Cache` that wraps both delegates and performs the L1 write-back itself inside `get()` (registered as one `CacheManager`, so the method only needs a single `@Cacheable`), rather than relying on stacked annotations. That composite `Cache` is written out in full, with cross-instance invalidation, in [§8.12](#812-implementing-it-ehcache-and-redis-behind-spring-cache).

## 2. Redis data types — pick by access pattern, not by habit

| Type | Use when | Example |
|---|---|---|
| **String** | Simple key -> value, counters (`INCR`), session blobs | Cached DTO serialized as JSON; rate-limit counter |
| **Hash** | Group related fields under one key, update one field without re-sending the whole object | User profile fields (`name`, `email`, `lastLogin`) under `user:123` |
| **List** | Ordered, push/pop from either end | Simple job queue, recent-activity feed (capped) |
| **Set** | Unique membership, set algebra (union/intersect/diff) | Tags on a post; "users currently online" |
| **Sorted Set (ZSet)** | Ranked data, range queries by score | Leaderboards, rate-limiting sliding windows, delayed-job schedules (score = execute-at timestamp) |
| **Bitmap** | Dense boolean flags at huge key counts, memory-cheap | Daily active-user tracking (`SETBIT` per user id per day) |
| **HyperLogLog** | Approximate distinct-count at fixed, tiny memory | "Unique visitors today" when exact count isn't required |

**Why this matters beyond definitions:** choosing String when you needed a Hash means re-serializing and re-sending the *whole* object for a one-field update, and losing the ability to `HINCRBY` a single counter field atomically. Choosing a List for a leaderboard means no O(log N) ranked range query — you'd have to pull everything and sort in the app. The data type is a design decision, not a syntax choice.

## 3. Spring Cache abstraction

Spring Cache is a declarative, provider-agnostic abstraction — the same annotations work whether the backing `CacheManager` is `ConcurrentMapCacheManager` (in-process, tests), Caffeine, or Redis (via `RedisCacheManager`/Spring Data Redis). Swapping providers is a configuration change, not an annotation rewrite.

| Annotation | Effect |
|---|---|
| `@Cacheable` | Check cache first; on miss, run the method and store the result; on hit, skip the method entirely |
| `@CachePut` | Always run the method, then update the cache with the result (use for writes that should also refresh the cache) |
| `@CacheEvict` | Remove an entry (or `allEntries = true` to clear the whole cache) after the method runs |
| `@Caching` | Combine multiple cache operations on one method (e.g., evict one cache and put another) |
| `@CacheConfig` | Class-level default `cacheNames`, so each method doesn't repeat it |

```java
@Cacheable(cacheNames = "products", key = "#id")
public Product findById(Long id) { ... }

@CachePut(cacheNames = "products", key = "#product.id")
public Product update(Product product) { ... }

@CacheEvict(cacheNames = "products", key = "#id")
public void delete(Long id) { ... }
```

→ When `@CachePut` and `@CacheEvict` actually hit the cache relative to a `@Transactional` commit, and why `@CacheEvict` is the safer write-side choice with several writers: [§8.5](#85-spring-when-cacheput-actually-writes-relative-to-the-commit).

**`@Caching` — why it exists and when you actually reach for it.** `@Cacheable`, `@CachePut`, and `@CacheEvict` are **not** `@Repeatable`, so you can't stack two of the *same* annotation on one method directly. `@Caching` is the container annotation that groups multiple `cacheable`/`put`/`evict` operations — same type or mixed — onto a single method:

```java
@Caching(
    put = {
        @CachePut(cacheNames = "products", key = "#product.id")
    },
    evict = {
        @CacheEvict(cacheNames = "products-by-category", key = "#product.categoryId"),
        @CacheEvict(cacheNames = "products-search-results", allEntries = true)
    }
)
public Product update(Product product) { ... }
```

Two distinct use cases show up in practice:

- **Mixed operations, one method** (the classic case): an `update()` needs to refresh its own cache entry (`@CachePut`) *and* invalidate derived/secondary caches that are now stale (a category listing, a search-results cache) via `@CacheEvict` — different cache names, different semantics, can't express that with a single annotation.
- **Same operation repeated across tiers**, e.g. the L1+L2 `@Cacheable` stacking from §1 above — multiple `@Cacheable` entries pointed at different `cacheManager`s so one method populates/reads both an in-process and a distributed cache.

Without `@Caching`, the workaround is a separate helper method per cache operation, which is clunkier and splits what's logically one unit of work across the call stack.

> ***Traps that come up in interviews:***
>
> ***Self-invocation bypasses the cache,*** *same root cause as `@Transactional` — these are proxy-based AOP. Calling `this.findById(id)` from another method in the same bean skips the proxy, so no cache check happens.*
>
> ***Key design matters.*** *The default key generator combines all method args; an overload with the same effective lookup but different parameter order/count silently gets a different key. Use explicit `key = "#id"` (SpEL) for anything non-trivial.*
>
> ***A `null` key is not the same as a `null` value.*** *If an explicit expression such as `key = "#id"` evaluates to null, Spring's cache interceptor rejects the key rather than treating it as a miss. Validate the argument or use a condition such as `condition = "#id != null"`. By contrast, the default `SimpleKeyGenerator` wraps a single null argument in a non-null `SimpleKey`; it does not produce a null key. Null results are a separate provider/configuration decision.*
>
> ***`@Cacheable` on a method that can return `null`:*** *if the provider and configuration allow caching nulls, a miss can remain cached until expiration or eviction. Use `unless = "#result == null"` when subsequent calls should retry instead; negative caching can be useful with an intentionally short lifetime.*
>
> ***Exceptions are not cached*** *by default — a failed call doesn't populate the entry, so the next call retries the method. That's usually what you want, but it also means a failing downstream dependency gets hammered repeatedly if callers retry in a tight loop; pair with a circuit breaker if that's a risk.*

## 4. Spring Cache abstraction vs. Spring Data Redis — use both, for different jobs

These solve different problems and are commonly used **together**, not as alternatives:

- **Spring Cache abstraction** (`@Cacheable` etc.) is for the "cache the result of this method call" pattern — declarative, works with any provider, minimal code.
- **Spring Data Redis** (`RedisTemplate`/`ReactiveRedisTemplate`, repositories) is for when Redis **is** the primary data store or you need direct access to its data structures — ZSet-based leaderboards, pub/sub, distributed locks, rate limiters. You can't express "give me the top 10 by score" through `@Cacheable`; that needs direct `RedisTemplate.opsForZSet()` access.

**Practical rule of thumb:** if you're caching the output of a DB query/computation, reach for `@Cacheable`. If Redis itself holds data with structure you need to query (ranked, set membership, counters), use `RedisTemplate` directly.

**"Just annotate and the object gets serialized" — correct, but that's exactly the abstraction's blind spot.** `RedisCacheManager` stores every `@Cacheable` result as a single opaque blob (Redis `String` type) under a key like `cacheName::key`; it never touches Redis's native `Hash`/`List`/`Set`/`ZSet` structures. Concretely:
- **Serializer matters and isn't automatic by default.** Spring Boot's default value serializer is JDK Java serialization (`SerializationPair.fromSerializer(JdkSerializationRedisSerializer)`) — binary, not human-readable in `redis-cli`, and brittle across class changes. Most setups override it to `GenericJackson2JsonRedisSerializer` so the blob is JSON:
```java
@Bean
public RedisCacheConfiguration cacheConfiguration() {
    return RedisCacheConfiguration.defaultCacheConfig()
        .serializeValuesWith(SerializationPair.fromSerializer(new GenericJackson2JsonRedisSerializer()))
        .entryTtl(Duration.ofMinutes(10));
}
```
- **No partial updates, no atomic ops.** Because the whole object is one serialized value, there's no way to bump a counter field or push onto a list inside it without read-serialize-deserialize-modify-write the entire blob yourself — the moment you need that, you're back to `RedisTemplate.opsForValue()/opsForHash()/opsForZSet()` directly, outside the annotation.
- **TTL is configured on the cache**, not directly by the annotation. A fixed `entryTtl(Duration)` applies the same duration to its entries; Spring Data Redis 3.2+ also supports `entryTtl(TtlFunction)` to calculate a duration per entry from its key and/or value.
- **`@CacheEvict(allEntries = true)` works but isn't free** — the default Redis cache writer uses `KEYS` and `DEL` for the cache prefix. For large keyspaces, configure a `SCAN` batch strategy where supported by your driver and deployment mode; neither approach is an O(1) table truncate.

So yes — for plain request/response caching you genuinely never need to think about Redis data types. The moment the ask becomes "rank these", "atomically increment", "intersect these sets", or "give me field-level TTL", that's the signal to drop to `RedisTemplate` for that specific need rather than fighting the annotation.

## 5. Eviction policies and cache patterns

**`maxmemory-policy`** (what Redis evicts once `maxmemory` is hit) — commonly asked, worth knowing cold:

| Policy | Behavior |
|---|---|
| `noeviction` | Reject writes once full; reads still work. Default — surprises people in production. |
| `allkeys-lru` | Evict least-recently-used key across the whole keyspace |
| `allkeys-lfu` | Evict least-frequently-used key across the whole keyspace |
| `volatile-lru` / `volatile-lfu` | Same, but only among keys with a TTL set |
| `allkeys-random` / `volatile-random` | Evict a random key (cheap, less predictable) |
| `volatile-ttl` | Evict the key with the nearest expiry first |

Pick `volatile-*` policies when some keys must never be evicted (e.g., session data vs. disposable query-result cache sharing one Redis instance) — set a TTL only on the evictable ones.

**Fixed TTL per cache is a simple choice.** To give session data no expiry and query results a five-minute expiry, register **two different cache names**, each with its own configuration, on the same `RedisCacheManager`:

```java
@Bean
public RedisCacheManager cacheManager(RedisConnectionFactory cf) {
    RedisCacheConfiguration noTtl = RedisCacheConfiguration.defaultCacheConfig(); // never expires
    RedisCacheConfiguration shortTtl = RedisCacheConfiguration.defaultCacheConfig()
        .entryTtl(Duration.ofMinutes(5));

    return RedisCacheManager.builder(cf)
        .withInitialCacheConfigurations(Map.of(
            "sessions", noTtl,       // keys: sessions::<id> — no TTL, never auto-expires
            "searchResults", shortTtl // keys: searchResults::<id> — 5 min TTL
        ))
        .build();
}
```

Both caches live in the same Redis instance; `sessions::*` keys have no TTL so `volatile-lru`/`volatile-ttl` skip them under memory pressure, while `searchResults::*` keys do have a TTL and are fair game. For different lifetimes **within one cache**, configure a `RedisCacheWriter.TtlFunction` through `entryTtl(...)` in Spring Data Redis 3.2+; direct `RedisTemplate` writes are another option when the application needs explicit Redis operations.

**Stale data and invalidation** are the two hard problems: TTL limits an individual entry's lifetime but does not alone bound end-to-end staleness (§1). Explicit `@CacheEvict` requires every write path to evict at the correct time; missed evictions or races can leave stale values until another eviction or expiry, potentially indefinitely without either.

## 6. Replication, persistence and cluster — operational reasoning

Redis offers both durability options; which one matters depends on what's cached:

- **RDB** (point-in-time snapshot) — compact, fast restart, but can lose writes since the last snapshot.
- **AOF** (append-only log of writes) — more durable, replayable, larger file, slower restart.
- **Defaults:** stock open-source Redis ships with **RDB enabled, AOF disabled**. The default `redis.conf` has `save` directives wired in out of the box (e.g. `save 3600 1`, `save 300 100`, `save 60 10000` — snapshot if N seconds passed and at least M keys changed), so an unconfigured Redis is already snapshotting periodically; `appendonly` defaults to `no`. Managed services differ: Azure Cache for Redis only exposes persistence (RDB or AOF, your choice) on **Premium+** tiers — Basic/Standard have none; AWS ElastiCache enables snapshotting by default on replication groups but it's tunable/disable-able per cluster.
- For most **caching** use cases (not primary-store use cases), durability is a secondary concern — a cold cache after a restart is a performance hit, not data loss, since the source of truth is the DB. Durability matters far more when Redis holds data with no other system of record (session store, rate-limit counters you can't afford to reset).

**Replication/Sentinel/Cluster** — in practice you consume these as managed infrastructure (Azure Cache for Redis, AWS ElastiCache) configured declaratively, not hand-rolled:

- **Replication** gives read replicas and failover; **Sentinel** adds automatic failover/monitoring for non-clustered deployments; **Cluster** adds horizontal sharding across hash slots for datasets/throughput too large for one node.
- Replication is asynchronous by default, so a failover can lose recent acknowledged writes; replica reads can be stale. Sentinel monitors a primary and coordinates failover, but isn't a sharding mechanism or an absolute guarantee against acknowledged-write loss. Clients must discover the new primary, reconnect and handle ambiguous in-flight writes safely.

**Cluster scenario:** one primary owns a subset of 16,384 hash slots. A primary failure affects keys in those slots until an eligible replica is promoted and clients refresh their routing; service behavior depends on cluster state and configuration. A hot key still lives on one shard, so adding shards alone won't split its traffic. A hash tag such as `{account:42}:balance` and `{account:42}:limits` deliberately places related keys in the same slot for supported multi-key operations, but overusing the same tag creates a hot slot. During resharding, cluster-aware clients must handle `MOVED`/`ASK` redirects.

**When the interviewer asks how to reduce round trips:** pipelining sends multiple commands without waiting for each response; it does not make them atomic. `MULTI`/`EXEC` executes queued commands together, and `WATCH` can detect concurrent changes before `EXEC`; Redis transactions do not roll back successful commands after a runtime error. A Lua script can perform a bounded check-and-update atomically on the server, but long scripts block other work and writes made before a script error are not automatically rolled back. In Cluster, multi-key transactions/scripts must respect same-slot restrictions.

**Pub/Sub versus Streams:** Pub/Sub is live, fire-and-forget delivery; a disconnected subscriber misses messages. Streams persist entries and support consumer groups, acknowledgments and replay while entries remain retained; consumers still need retry, idempotency and retention/lag monitoring. Neither should be assumed to provide exactly-once business effects.

## 7. *Interview questions with answers and scenarios*

### 7.1 Why use Redis instead of just caching in the application's memory?

An in-process cache is per-JVM: after a write, other pods keep serving the old value from their own copy until TTL/eviction catches up, and a redeploy wipes it entirely. Redis gives one shared, consistent-enough view across every pod, and survives individual pod restarts.

### 7.2 `@Cacheable` isn't working when called from another method in the same class — why?

Self-invocation. `@Cacheable` is proxy-based AOP, same as `@Transactional`; calling a sibling method via `this.method()` bypasses the proxy entirely, so the cache check never happens. Fix by calling through the proxy (self-injection, `AopContext.currentProxy()`, or restructuring into a separate bean).

### 7.3 A cache entry still shows old data minutes after an update. What do you check first?

In order: (1) does the write path actually call `@CachePut`/`@CacheEvict`, or did someone add a new update path that forgot to? (2) is the cache key generated the same way on read and write — a key mismatch means the evict silently misses the entry the read path is actually using; (3) is there a second cache layer (L1 in-process in front of Redis) with its own, longer TTL.

### 7.4 When would you choose Spring Data Redis's `RedisTemplate` over `@Cacheable`?

When Redis needs to do more than store a method's return value — ranked queries (`ZSet` leaderboard), atomic counters (`INCR` for rate limiting), pub/sub, or a distributed lock. `@Cacheable` only expresses "cache this method call"; it can't express "give me the top 10 by score."

### 7.5 Your app's Redis cluster goes down. What happens to the app?

**Correction to a common assumption:** the *actual* Spring default is **not** fail-open. Spring's out-of-the-box `CacheErrorHandler` is `SimpleCacheErrorHandler`, and its own Javadoc says it plainly — "a simple `CacheErrorHandler` that does not handle the exception at all, simply throwing it back at the client." So with no custom error handler configured (Spring Boot's cache auto-configuration doesn't supply one either), a `RedisConnectionFailureException` thrown while `@Cacheable` tries to `GET` from the cache propagates straight out of the aspect — the target method is **never invoked**, and the caller sees that exception (a 500, if nothing else catches it upstream). "Execute the underlying method" is the behavior you *want*, but you have to build it yourself.

To get fail-open-to-DB behavior, register a custom `CacheErrorHandler` bean that logs (so the Redis outage is visible — silently swallowing it would otherwise hide a real incident) and simply returns instead of rethrowing:

```java
@Configuration
public class CacheConfig implements CachingConfigurer {

    private static final Logger log = LoggerFactory.getLogger(CacheConfig.class);

    @Override
    public CacheErrorHandler errorHandler() {
        return new CacheErrorHandler() {
            @Override
            public void handleCacheGetError(RuntimeException ex, Cache cache, Object key) {
                log.warn("Cache GET failed for cache={} key={}, falling through to method", cache.getName(), key, ex);
                // no rethrow -> treated as a cache miss, method still runs
            }
            @Override
            public void handleCachePutError(RuntimeException ex, Cache cache, Object key, Object value) {
                log.warn("Cache PUT failed for cache={} key={}", cache.getName(), key, ex);
            }
            @Override
            public void handleCacheEvictError(RuntimeException ex, Cache cache, Object key) {
                log.warn("Cache EVICT failed for cache={} key={}", cache.getName(), key, ex);
            }
            @Override
            public void handleCacheClearError(RuntimeException ex, Cache cache) {
                log.warn("Cache CLEAR failed for cache={}", cache.getName(), ex);
            }
        };
    }
}
```

With that in place: the method runs against the DB on a cache GET failure (reads still succeed, just slower), writes/evicts are logged and dropped rather than crashing the write path, and — critically — none of it fails silently. The DB then absorbs full load with no cache cushioning, so size connection pools and expect latency to rise, but the app serves correct (just slower) responses instead of 500s. Without the logging, an ops team has no signal that Redis is down until latency/DB load alarms fire indirectly.

### 7.6 Why is `noeviction` risky as a default `maxmemory-policy`?

Once the cache hits `maxmemory`, every write-type command starts failing (reads still work). If Redis is also used for anything beyond pure disposable caching — e.g., session storage or counters sharing the same instance — that's a silent outage for new writes, not a performance-only degradation. Pick an explicit eviction policy matched to which keys are safe to lose.

### 7.7 Three services write to the same product. Why cache-aside rather than write-through?

The DB serializes the commits, but each writer then SETs the cache on its own network path. Those SETs can arrive in a different order from the commits, so you can't know which cache write survives, and it may not match the DB. DEL is idempotent and order-independent: whatever order the deletes arrive in, the next read reloads the last committed value. Full reasoning in [§8.1](#81-worked-case-day-08-several-writers-leave-the-cache-stale) and [§8.2](#82-challenge-doesnt-optimistic-locking-already-fix-this).

### 7.8 Some instances serve stale data from a local cache. How do you fix it without giving up local-cache latency?

Use two tiers: a small local cache for hot reads, Redis as the shared tier, and invalidation of every instance's local copy through Redis pub/sub after each commit. Keep a short local TTL as a safety net for missed messages. Off the shelf: Redis client-side caching, Redisson `RLocalCachedMap`, or a Hazelcast near cache. See [§8.10](#810-war-story-local-cache-served-stale-data-and-redis-added-latency) to [§8.12](#812-implementing-it-ehcache-and-redis-behind-spring-cache).

### 7.9 How do you stop hot keys expiring under load without hand-picking them?

Make the refresh read-triggered: Caffeine `refreshAfterWrite` locally, or probabilistic early expiry (XFetch) on Redis. Only keys being read near their expiry get refreshed, and cold keys simply expire. Keep an explicit hot-key list only for warming up before a predictable spike. See [§8.8](#88-challenge-refreshing-only-the-hot-keys-inside-one-cache).

## 8. Cache consistency deep dive: from "which pattern" to a working two-tier cache

This chapter follows one line of reasoning, in the order the questions came up:

1. **Why it goes wrong:** with several writers, write-through leaves the cache wrong. Covered in 8.1 to 8.3.
2. **Choosing a pattern:** which caching pattern fits which situation. Covered in 8.4.
3. **How Spring behaves:** what the annotations actually do around a transaction, and how far refresh-ahead can go with `@Cacheable`. Covered in 8.5 to 8.7.
4. **Hot keys:** how they're handled in practice. Covered in 8.8 and 8.9.
5. **A real fix:** a two-tier cache for a real stale-data incident, built two ways. Covered in 8.10 to 8.12.

The challenge boxes record pushback on a first answer and the refined answer that came out of it.

### 8.1 Worked case: Day 08, several writers leave the cache stale

**The scenario** (system design ebook, Day 08):

- An e-commerce product catalog serves 40K RPS at peak, with Redis in front of Postgres.
- Staging looked healthy: a 94% hit ratio and responses under 20 ms.
- Within 48 hours of the production launch, customers saw wrong prices, old stock counts, and products shown as "available" three hours after they had shipped.
- **Writers:** the admin panel (price updates), the inventory service (stock decrements) and the order service (purchase events).
- **Readers:** product pages, search results and checkout.

The ebook offered four options:

- **A. Write-through:** every write hits the cache and Postgres "in the same transaction".
- **B. Write-behind.**
- **C. Cache-aside:** write to Postgres, invalidate the key, and let the next read refill it. This is the ebook's answer.
- **D. Read-through.**

**Where a pushback on "A is the trap" is fair:**

- **A's wording is a straw man.** There is no transaction that spans Redis and Postgres, so "the same transaction" can't exist. Read A fairly as "write to Postgres, then SET the cache".
- **Cache-aside has the same dual-write gap.** The ebook says a failed Redis write breaks A. A failed Redis DEL after the Postgres commit breaks C in exactly the same way, so that argument doesn't separate them.
- **Write-through does work** with a single writer, when you need read-your-writes, and for hot keys where a miss would stampede Postgres.

**The real reason C wins: DEL is order-independent, SET is not.** The ebook misses this. Three concurrent writers can race on the same product:

```mermaid
sequenceDiagram
    participant W1 as Inventory svc (stock=5)
    participant W2 as Order svc (stock=4)
    participant DB as Postgres
    participant R as Redis
    W1->>DB: UPDATE stock=5
    W2->>DB: UPDATE stock=4  (DB final = 4, correct)
    W2->>R: SET stock=4
    W1->>R: SET stock=5  (delayed: GC / network)
    Note over R: Redis = 5 forever (until TTL), DB = 4
```

- **With write-through,** the cache ends up holding whichever SET arrives *last*, not whichever commit happened last. The cache stays wrong until something else overwrites it. This is the same root cause as message ordering: arrival order isn't commit order.
- **With cache-aside,** both writers send `DEL product:123`. Deletes are idempotent and commute, so the cache ends up empty in either order, and the next read loads the latest committed value.

**Other practical problems with A:**

- Every writer must know the cache key format and the full serialized product. A stock decrement now has to rebuild and write the whole product object.
- The cache fills with entries that may never be read.
- Every service needs Redis credentials, and a Redis outage now affects every write path. The ebook does make this point.

**A isn't wrong in general.** It is the wrong fit for **several concurrent writers**.

### 8.2 Challenge: doesn't optimistic locking already fix this?

> **Pushback:** "Two writes may come through simultaneously or one after the other, but one will fail because optimistic locking will prevail. So the claim that commits can happen in any order isn't right. What we should say is that we don't know which cache update survives the DB update."

**The pushback is right about the DB.** Postgres serializes writes to the same row. With optimistic locking, two writers that read the same version can't both commit; one gets a conflict. The DB does not commit in random order. The better framing is:

> "With write-through, nothing guarantees that the cache write which survives matches the DB write which survived."

**Why optimistic locking still doesn't close the gap.** The diagram in 8.1 shows **two successful writes one after the other**, not two that conflict:

1. The inventory service commits version 1→2 (stock=5).
2. The order service then reads version 2 and commits 2→3 (stock=4).

Both commits are valid, so the version check passes for both, and the DB ends at stock=4. The cache writes happen after the commits, on separate network paths. If the inventory service's SET stalls (a GC pause or a retry), it lands last, and the cache keeps stock=5 indefinitely.

**The core point:** optimistic locking makes sure the **DB** applies writes in a valid order. It does nothing for the order in which the **cache SETs arrive**.

Two further points:

- **Many writers don't use version checks at all.** Stock decrements are usually an atomic `UPDATE ... SET stock = stock - 1`. Nothing fails, so every writer goes on to SET.
- **The losing writer is only safe if it sets the cache after the commit.** If the code writes the cache first, a writer can update the cache and then lose the DB conflict. 8.5 covers how Spring orders this.

**The refined interview one-liner:**

> "The DB serializes writes, through row locks or optimistic versioning, so the final DB value is well-defined. With write-through, each writer then SETs the cache independently, and those SETs can arrive in a different order than the commits. So you can't know which cache write survives, and it may not match the DB. Cache-aside sidesteps this because DEL is idempotent and order-independent: the next read always reloads whatever the DB committed last."

**If you must keep write-through: use a version-conditional SET.** A Lua script writes only if the incoming version is higher than the cached one, which moves optimistic locking into the cache as well. It works, but it's extra machinery that cache-aside doesn't need.

```lua
-- KEYS[1] = product:123   ARGV[1] = version   ARGV[2] = serialized value   ARGV[3] = ttl seconds
local cur = redis.call('HGET', KEYS[1], 'v')
if cur and tonumber(cur) >= tonumber(ARGV[1]) then return 0 end   -- an older write arrived late: drop it
redis.call('HSET', KEYS[1], 'v', ARGV[1], 'data', ARGV[2])
redis.call('EXPIRE', KEYS[1], ARGV[3])
return 1
```

### 8.3 Cache-aside isn't race-free either: closing the remaining gaps

Cache-aside has a smaller race of its own:

1. A reader misses and reads the **old** value from the DB.
2. A writer commits and deletes the key.
3. The reader then writes the old value into the cache.

The stale entry now survives until its TTL expires. Ways to close or bound the gap:

- **Always set a TTL,** so staleness has an upper bound. "Available three hours after shipping" in 8.1 suggests either no TTL or a write path that skipped invalidation.
- **Drive invalidation from CDC.** Debezium tails the Postgres WAL and deletes the affected keys, so no service talks to Redis directly. Invalidation then happens in commit order and can't be forgotten on any write path. It also removes the coupling the ebook complains about, where every service needs Redis credentials.
- **Use versioned or conditional sets** (only set if the version is newer, as in 8.2), or a **delayed double delete.** Delete the key at commit, then delete it again a few hundred milliseconds later, which removes a stale value a slow reader wrote in the meantime.
- **Read stock and price for checkout from Postgres,** not from the cache. Catalog pages can tolerate slightly stale data; the checkout total can't.

**Day 08 interview answer:**

> "Write-through works for a single writer, but with three independent writers, concurrent SETs can land out of commit order and leave the cache permanently wrong. DEL is idempotent and order-independent, so I'd use cache-aside with a TTL, drive invalidation from CDC on Postgres so every write path is covered in commit order, and keep checkout reading the source of truth."

### 8.4 Choosing a caching pattern: where each one beats cache-aside

**Cache-aside is the sensible default** for most setups where services talk to a database: several writers, the database as the source of truth, and the cache as a disposable speed-up.

The other patterns win where cache-aside struggles. Most of the choice comes down to one question: **is the cache the only way into the data?** Read-through, write-through and write-behind work best when every read and write goes through a single cache layer, so the cache and the store can't be updated separately.

| Pattern | When it wins over cache-aside | Typical real examples | Main risk |
|---|---|---|---|
| **Cache-aside** (the default) | Many writers, the DB is the truth, slightly stale data is acceptable, and the app should still work if the cache goes down | Product catalogue, user profiles, config | Stale data between the write and the invalidation; a cache stampede on a miss |
| **Read-through** | You want the loading logic written once, inside the cache layer, instead of copied into every service; or you need request coalescing (only one load per missed key) | Hazelcast or Coherence `MapLoader`, Caffeine `LoadingCache`, Spring `@Cacheable`, a CDN fetching from its origin | The cache becomes a required dependency; it still needs invalidation if anything writes around it |
| **Write-through** | A single write path, data that's read straight after it's written (read-your-writes), and hot keys where a miss would cause a stampede | AWS DAX in front of DynamoDB, Hazelcast `MapStore`, session or profile stores behind one service | Slower writes (two systems per write); fills the cache with data that may never be read; the SET-ordering race if there are several writers (8.1) |
| **Write-behind** (write-back) | Writes are very frequent and losing the last few seconds is acceptable, or many updates to the same key can be merged into one | View and like counters, metrics, IoT telemetry, game state, CPU caches and OS page caches | Data loss if the cache crashes; the cache effectively becomes the source of truth |
| **Write-around** | Data that's written often but rarely read back | Logs, audit trails, bulk imports | The first read after a write always misses |
| **Refresh-ahead** | Hot keys where latency spikes at expiry aren't acceptable; reload them before the TTL runs out | Home-page feeds, FX rates, pricing tables | Reloads keys nobody asks for again |
| **CDC-driven invalidation** | Cache-aside with many writers, where no write path can be allowed to forget to invalidate | Debezium tailing the Postgres log and deleting the affected keys | More moving parts; a short lag between commit and invalidation |
| **Two-tier (near cache)** | Very high read rates where even a Redis round trip is too slow | A local Caffeine cache in front of Redis, a Hazelcast near cache | Local copies drift apart; needs pub/sub invalidation or very short TTLs (8.10) |

**Read-through and write-through usually come as a pair.** In real systems they are rarely chosen separately. They are features of a **cache product that sits in front of the store**, such as DAX, Hazelcast or Coherence. With plain Redis, the "cache" is just a store your code talks to, so you naturally end up with cache-aside. That is why the Day 08 options felt artificial: with Redis and three independent services, A and D aren't really available unless you add a layer that owns all access.

**A quick way to decide:**

```mermaid
flowchart TD
    A[Need a cache?] --> B{Can losing recent writes be tolerated?}
    B -->|Yes, writes very frequent| WB[Write-behind]
    B -->|No| C{Do all writes go through one layer?}
    C -->|Yes| D{Read-after-write or hot keys?}
    D -->|Yes| WT[Read-through + write-through]
    D -->|No| CA[Cache-aside]
    C -->|No, many writers| E{Can every writer be trusted to invalidate?}
    E -->|Yes| CA
    E -->|No| CDC[Cache-aside + CDC invalidation]
    CA --> F{Hot keys with costly misses?}
    F -->|Yes| RA[Add refresh-ahead or request coalescing]
    F -->|Very hot reads| NC[Add near cache]
```

**Interview line:**

> "My default is cache-aside with TTLs, because the database stays the truth and the cache is disposable. I'd move to read-through or write-through only when a single layer owns all access to the data and I need read-your-writes. I'd use write-behind only for high-volume data that can lose a few seconds, like counters. Refresh-ahead and near caches I'd add on top of cache-aside to fix hot-key latency."

### 8.5 Spring: when `@CachePut` actually writes, relative to the commit

**`@CachePut` always runs after the method.** It runs the method first and then puts the return value into the cache. It has to work that way, because the return value is what it caches. There is no `beforeInvocation` option, and if the method throws, nothing is put.

**The catch:** "after the method" is not the same as "after the commit". That depends on how `@CachePut` is combined with `@Transactional`.

```java
@Transactional
@CachePut(value = "product", key = "#p.id")
public Product update(Product p) { return repo.save(p); }
```

Both annotations are applied by interceptors around the same method, and by default their relative order isn't defined. If the transaction interceptor is the outer one, which is common, the sequence is:

1. The transaction begins.
2. The method runs (`save`).
3. `@CachePut` writes to Redis **while the transaction is still open**.
4. The transaction commits, or rolls back.

That order has two risks:

- **Rollback after the put.** The cache now holds a value the database never committed. This is a phantom value, which is worse than stale data.
- **The value is visible early.** Other readers see the new value in the cache before it is in the database.

**The fix is a transaction-aware cache:**

```java
RedisCacheManager.builder(factory).transactionAware().build();
// or wrap the cache in TransactionAwareCacheDecorator / TransactionAwareCacheManagerProxy
```

With this, puts and evicts are held back and run in an `afterCommit` callback. Nothing is cached on rollback, and the cache write genuinely happens after the commit.

**The ordering race from 8.1 still exists.** Even with an after-commit put, the commit and the Redis `SET` are two separate network calls. If writer A's put stalls after its commit, writer B's later commit and put can land first, and A's older value then overwrites the cache. Moving the put after the commit fixes the **rollback** problem, not the **ordering** problem.

| Annotation | When it acts | Notes |
|---|---|---|
| `@Cacheable` | Before the method, on a miss | Cache-aside or read-through style. `sync = true` lets only one caller load a missing key. |
| `@CachePut` | Always after the method | Write-through style. It has the SET-ordering race. |
| `@CacheEvict` | After the method by default (`beforeInvocation = false`) | Cache-aside invalidation. Use `beforeInvocation = true` to evict even if the method throws. |

**For several writers, the safer Spring choice** is `@CacheEvict` on writes with a transaction-aware cache manager, plus `@Cacheable` on reads. That is cache-aside, and its eviction doesn't depend on which write arrives last.

### 8.6 Write-around and refresh-ahead

#### Write-around

**What it is:** writes go straight to the database and skip the cache. The cache only gets filled when someone reads the data.

```mermaid
flowchart LR
    W[Write] --> DB[(DB)]
    R[Read] --> C{Cache hit?}
    C -->|yes| R2[Return]
    C -->|no| DB2[(DB)] --> P[Populate cache] --> R2
```

**You've likely used it already.** The write side of cache-aside *is* write-around. When you save to the DB with `@CacheEvict`, or don't touch the cache at all, the write goes around the cache. It gets its own name to contrast it with:

- **write-through:** the write also updates the cache.
- **write-behind:** the write goes to the cache first.

**When it's the right choice:** data that's written once and rarely read back, such as audit logs, order history, bulk imports or uploaded files. Pushing those into the cache would evict hot entries to make room for data nobody will read.

**Trade-off:** the first read after a write always misses and pays the DB latency.

#### Refresh-ahead

**What it is:** the cache reloads a hot entry **before** its TTL expires, in the background. Readers keep getting the current value while the new one loads.

**The problem it solves:** with a plain TTL, a hot key expires, and for a moment every request misses. Either they all hit the DB together (a stampede), or some unlucky user waits for the reload.

```mermaid
sequenceDiagram
    participant U as Users
    participant C as Cache
    participant DB as DB
    Note over C: TTL 60s, refresh at 48s (80%)
    U->>C: read at 50s
    C-->>U: cached value (no wait)
    C->>DB: async reload
    DB-->>C: fresh value, TTL reset
    U->>C: read at 65s
    C-->>U: fresh value (never missed)
```

**In practice, Caffeine has it built in**, and it works with Spring's `CaffeineCacheManager`:

```java
Caffeine.newBuilder()
    .expireAfterWrite(Duration.ofMinutes(10))   // hard limit
    .refreshAfterWrite(Duration.ofMinutes(1))   // after 1 min, the next read returns the old value and triggers an async reload
    .build(key -> loadFromDb(key));
```

Caffeine only refreshes when someone reads an older entry, so keys nobody reads are never reloaded.

**Plain Redis has no built-in refresh-ahead.** People build it with either:

- **a scheduled job** that re-warms known hot keys, such as the home-page feed, top products or exchange rates; or
- **probabilistic early expiry:** as the TTL gets close, each reader has a small and growing chance of refreshing early (see 8.8).

**When it's the right choice:** a small set of very hot keys that are expensive to rebuild and can tolerate slightly stale data, such as the home-page feed, pricing tables, feature flags or config.

**Trade-offs:**

- A blind refresh reloads keys nobody asks for again.
- Data can still be stale for up to the refresh interval.
- It doesn't help with keys that are rarely read.

| | Write-around | Refresh-ahead |
|---|---|---|
| Which side it handles | Writes | Reads and expiry |
| What it optimises | Keeps rarely-read data out of the cache | No miss spikes on hot keys |
| Combined with | Cache-aside, as its write half | Cache-aside or read-through |
| Where you've likely seen it | `@CacheEvict` or an uncached save | Caffeine `refreshAfterWrite`, cache warm-up jobs |

**Interview line:**

> "Write-around keeps one-off writes from polluting the cache. Refresh-ahead keeps hot keys from ever expiring under load. Both sit on top of cache-aside rather than replacing it."

### 8.7 Refresh-ahead with `@Cacheable`

**It's possible with Caffeine, with one catch: the refresh doesn't call your `@Cacheable` method.** Plain `@Cacheable` has no concept of refresh-ahead, and the Redis cache manager doesn't support it either.

**Why `@Cacheable` alone can't do it.** `@Cacheable` is a proxy around the method:

- On a hit, it returns the cached value.
- On a miss, it calls the method and stores the result.

The cache itself never knows how to rebuild a value. Only the proxy does, and only during a call. A background refresh needs a loader that the cache itself owns.

#### Option 1: Caffeine with a loader (in-process, built in)

```java
@Bean
CacheManager cacheManager(ProductRepository repo) {
    CaffeineCacheManager mgr = new CaffeineCacheManager();
    mgr.registerCustomCache("product",
        Caffeine.newBuilder()
            .expireAfterWrite(Duration.ofMinutes(10))
            .refreshAfterWrite(Duration.ofMinutes(1))
            .build(key -> repo.findById((Long) key).orElse(null)));  // the loader used for refresh
    return mgr;
}

@Cacheable("product")
public Product get(Long id) { return repo.findById(id).orElseThrow(); }
```

**How it works:**

- Spring's `CaffeineCache` sees a `LoadingCache`, so reads go through Caffeine.
- Once an entry is older than 1 minute, the next read gets the old value immediately, and Caffeine reloads it in the background using the loader.

**Caveats:**

- **The load logic exists twice:** once in the method and once in the loader. Have both call the same repository or service method.
- **The loader receives Spring's generated key.** With multiple parameters that key is a `SimpleKey`, so use a single-parameter key or a custom `key = "..."`.
- **It's per JVM.** Each instance refreshes its own copy.
- **Loaders per cache or for all caches.** `CaffeineCacheManager.setCacheLoader(...)` sets one loader for every cache, while `registerCustomCache` gives each cache its own loader and settings. Spring 6.1 also added an async mode (`setAsyncCacheMode`).

#### Option 2: Redis (`RedisCacheManager`) has nothing built in

| Approach | How |
|---|---|
| **Scheduled warm-up** | `@Scheduled` calls a `@CachePut` method for the known hot keys every N seconds, before the TTL expires. Simple and widely used. |
| **Custom cache decorator** | Wrap `RedisCache`. On `get`, check the remaining TTL (`PTTL`); if it's below a threshold, start an async reload under a lock (`SET NX`) so only one instance refreshes. |
| **Two-tier cache** | Caffeine with `refreshAfterWrite` in front of Redis, with a Caffeine loader that reads from Redis or the DB. |
| **Avoid stampedes without refresh-ahead** | `@Cacheable(sync = true)` makes concurrent misses wait for a single load. That only works within one JVM, so add jittered TTLs on top. |

**In short:**

- **Caffeine:** yes, through `refreshAfterWrite` plus a loader. `@Cacheable` keeps working, but the loader does the refresh, not your method.
- **Redis:** not out of the box. Use a scheduled warm-up with `@CachePut`, or a custom decorator that checks the remaining TTL.

### 8.8 Challenge: refreshing only the hot keys inside one cache

> **Pushback:** "Since we only want to refresh the hot keys, a real implementation would be tricky. Within one cache, such as `user`, we'd be trying to pick out just a few keys."

Picking a few hot keys out of a cache like `user` is hard if you have to choose them yourself. In practice you usually don't. Good refresh-ahead implementations are **triggered by reads**, so the traffic selects the hot keys for you.

**Read-triggered refresh picks hot keys automatically.** With Caffeine's `refreshAfterWrite`, nothing runs on a timer. A key is refreshed only when **someone reads it** after the refresh threshold:

| Key | Reads | What happens |
|---|---|---|
| Celebrity user (1,000 reads/s) | Read just after 1 min | Refreshed in the background; readers never wait |
| Normal user (a few reads/day) | Not read again | Never refreshed; it simply expires at the 10-min TTL |
| Rare user | Read after 12 min | Already expired, so a normal miss and load |

So within the same `user` cache, only keys that keep being read stay warm. The cost has a ceiling: at most one reload per key per refresh interval, and only for keys that are actually being read. There's no list of hot keys to maintain.

**The same idea on Redis: probabilistic early expiration (the XFetch algorithm).** On each read, a reader recomputes the value early with a probability that rises as the TTL approaches:

```
recompute if  now - delta * beta * ln(rand()) >= expiry
```

- `delta` is how long the recompute takes.
- `beta` is a tuning factor, usually 1.
- `ln(rand())` is negative, so the left side is `now` pushed forward by a random amount.

A hot key gets many reads near its expiry, so one of them almost certainly refreshes it early. A cold key is rarely read in that window, so it simply expires. Again, no explicit hot-key list is needed.

**When you do need an explicit hot-key list:** only for the **scheduled warm-up** approach, or when a key must be warm *before* its first read, for example right after a deploy or for a flash sale. Ways to get the list:

| Source | How |
|---|---|
| Known in advance | From the business: home-page products, sale items, top merchants |
| Redis itself | With the `allkeys-lfu` eviction policy, `redis-cli --hotkeys` or `OBJECT FREQ key` (see 8.9) |
| App-side counting | A top-K or Count-Min Sketch of keys per instance, reported periodically. Caffeine's TinyLFU already tracks frequency internally for eviction. |
| Logs or metrics | Top-N keys from the last hour of access logs, fed to the warm-up job |

**What to do in practice:**

1. **Default:** cache-aside with jittered TTLs, plus `sync = true` or a lock to collapse concurrent misses on the same key.
2. **If hot keys cause latency spikes at expiry:** add a read-triggered refresh. Use Caffeine `refreshAfterWrite` locally, or XFetch-style early refresh on Redis. Either picks the hot keys automatically.
3. **Only for predictable events,** such as a sale, a deploy or a campaign: an explicit warm-up job driven by a known key list.

**Interview line:**

> "I wouldn't hand-pick hot keys. I'd make the refresh triggered by reads, using Caffeine's `refreshAfterWrite` or probabilistic early expiry on Redis, so only keys being read near their expiry get refreshed and cold keys just expire. An explicit hot-key list is only for warming up before a predictable spike."

### 8.9 Does Redis track hot keys automatically?

**Not in a way you can use at runtime.** Redis has no built-in feature that tracks hot keys in real time and pushes them to your app. What it offers is mostly for diagnosis; real-time detection is something you build around it.

| Feature | What it does | Limitation |
|---|---|---|
| **LFU counters** (when `maxmemory-policy` is `allkeys-lfu` or `volatile-lfu`, see §5) | Redis keeps an approximate, decaying access count per key, which `OBJECT FREQ key` reads | You have to ask key by key; it's not a list or a feed |
| **`redis-cli --hotkeys`** | Scans the keyspace with `SCAN` and reports the keys with the highest LFU counts | A one-off snapshot, costly on a large keyspace, and it needs an LFU policy |
| **`MONITOR`** | Streams every command, so you can count keys yourself | Too expensive for production; it can cut throughput sharply, so use it only briefly for debugging |
| **`TOPK.*`** (RedisBloom, included in Redis Stack and Redis 8) | A probabilistic top-K structure: `TOPK.ADD` on each read, `TOPK.LIST` for the current hottest keys | You have to call `TOPK.ADD` yourself; Redis doesn't record your reads automatically |
| **Client-side caching** (`CLIENT TRACKING`, RESP3, supported by Lettuce) | Redis remembers which keys each client has cached locally and pushes invalidations when they change | Keeps a near cache correct, but doesn't rank or refresh keys |

**Managed services** such as ElastiCache, Azure Cache for Redis and Memorystore expose metrics per node and per shard (CPU, network, hot shards), but generally not a real-time hot-key feed. Some vendors, for example Alibaba Cloud's Redis/Tair, offer hot-key analysis in their consoles.

**What large companies actually build.** Hot-key detection usually runs **on the application side**, together with a **near cache**:

```mermaid
flowchart LR
    A[App instances] -->|sample key accesses| D[Hot-key detector<br/>Count-Min Sketch / Top-K over a sliding window]
    D -->|"key X is hot"| A
    A -->|hot keys| L[Local Caffeine cache<br/>short TTL + refreshAfterWrite]
    A -->|other keys| R[(Redis)]
    R -.invalidation via pub/sub or client tracking.-> L
```

1. Each instance counts key accesses locally, using a sketch or `TOPK`, or reports samples to a central detector.
2. Once a key crosses a threshold, every instance is told it's hot.
3. Hot keys are then served from a local cache with refresh-ahead. This also removes load from the one Redis shard that owns them, and that shard overload is the real hot-key problem on Redis (see §6 on cluster sharding).
4. Invalidation arrives through pub/sub or Redis client tracking.

Open-source examples of this approach are JD.com's `hotkey` framework and Youzan's TMC (Transparent Multilevel Cache). Both detect hot keys in real time and promote them to a local JVM cache.

**The practical answer for a Spring Boot app.** You often don't need detection at all. A **two-tier cache** gives most of the benefit:

- **Caffeine in front of Redis,** with a size limit and `refreshAfterWrite`. Caffeine's W-TinyLFU eviction keeps frequently used keys and drops the rest, so the local tier ends up holding the hot set on its own. Refresh only happens for keys that are read.
- **Redis** as the shared tier for everything else.
- **Invalidation** of the local tier through Redis pub/sub or Lettuce's client-side caching.

**Interview line:**

> "Redis can tell me hot keys after the fact, with LFU counters or `--hotkeys`, but it doesn't track them for me in real time. In production I'd put a frequency-aware local cache (Caffeine with TinyLFU) in front of Redis, with read-triggered refresh. That handles hot keys automatically. At very large scale I'd add an explicit hot-key detector that promotes keys to the local tier."

### 8.10 War story: local cache served stale data, and Redis added latency

**What happened, about six years ago:**

- An app used a local, per-instance cache, and some instances returned stale data.
- The fix at the time: introduce a Redis distributed cache and remove the local cache.
- Latency rose, and clients raised a flag.

**The question:** could pub/sub, combined with a local cache and a distributed cache, have avoided this?

**Yes. A local cache in front of Redis, with pub/sub invalidation, is the standard fix for exactly this problem.** It's usually called a two-tier cache or a near cache. Removing the local cache traded a correctness problem for a latency problem; the two-tier design addresses both. It extends the brief two-level note in [§1](#1-in-process-vs-distributed-cache).

**Which local cache was it?** **Ehcache** is an in-process (local) cache, which fits the symptom of one instance serving stale data. **Memcached** runs as a separate server shared by all instances, so on its own it wouldn't make one instance stale while others were fresh. It was most likely Ehcache.

**What went wrong originally.** Each instance had its own local copy. When one instance, or another service, updated the database, only that instance's cache changed, if any did at all. The other instances kept serving their old copy until the TTL expired.

**How the two-tier design fixes it:**

```mermaid
sequenceDiagram
    participant A as Instance A
    participant DB as Database
    participant R as Redis
    participant B as Instance B
    participant C as Instance C
    A->>DB: UPDATE user 42 (commit)
    A->>R: DEL user:42
    A->>R: PUBLISH cache-invalidate "user:42"
    R-->>B: message "user:42"
    R-->>C: message "user:42"
    B->>B: evict local user:42
    C->>C: evict local user:42
    Note over B,C: next read: local miss, then Redis (or DB), then refill local
```

- **Reads:** local cache (microseconds), then Redis (about 1 ms), then the database.
- **Writes:** commit to the database, delete the key in Redis, then publish the key name. Every instance evicts its local copy.
- **Hot reads keep local latency.** Data is only stale for as long as the pub/sub message takes to arrive, typically milliseconds.

**Rules that make it reliable:**

| Rule | Why |
|---|---|
| **Publish after the DB commit** | If you publish before the commit, other instances can reload the old value from the DB (the same timing problem as `@CachePut` in 8.5). |
| **Publish the key to invalidate, not the new value** | Evicting is order-independent, the same reason cache-aside DEL beats SET (8.1). |
| **Keep a short TTL on the local cache** (for example 30–60 s) | Redis pub/sub is fire-and-forget. If an instance is disconnected or restarting, it misses the message for good. The TTL limits how long it can stay stale. |
| **Clear the whole local cache on reconnect** | After a pub/sub disconnect you don't know which messages were missed. |
| **Every writer must publish** | Other services, admin tools and batch jobs that write to the DB must also publish, or use CDC (for example Debezium) to publish invalidations from the database log (8.3). |
| **Cache locally only what can be slightly stale** | Balances, stock levels and permission checks should go to Redis or the DB. |

If you need guaranteed delivery rather than fire-and-forget, use Redis Streams or Kafka for the invalidation messages.

**Off-the-shelf options, and whether they existed at the time:**

| Option | What it is | Available about six years ago? |
|---|---|---|
| **Hand-built pub/sub invalidation** | Redis `PUBLISH`/`SUBSCRIBE` plus a local Caffeine or Ehcache tier | Yes, Redis has had pub/sub since 2.0 |
| **Redisson `RLocalCachedMap`** | A local cache backed by Redis, with built-in invalidation or update messages and clear-on-reconnect (8.11) | Yes |
| **Hazelcast or Infinispan near cache** | The same idea, built into the product | Yes |
| **Ehcache 2.x replication** | Cluster replication over RMI, JGroups or JMS. Ehcache 3 relies on Terracotta for clustering. | Yes |
| **Redis client-side caching** | `CLIENT TRACKING` (Redis 6+, RESP3): Redis remembers which keys each client cached and pushes invalidations. Lettuce supports it. | No, Redis 6 arrived in 2020, around the time of the incident |

**How to tell this story in an interview:**

> "We had per-instance Ehcache, and instances served stale data after updates. I moved to Redis, which fixed consistency but added network latency on every read. In hindsight, the better design was two tiers: keep a small local cache for hot reads, use Redis as the shared tier, and invalidate local copies through Redis pub/sub after each commit, with a short local TTL as a safety net for missed messages. Today I'd use Redis client-side caching or Redisson's local cached map instead of building it by hand."

This framing shows that you understood the trade-off and know the fix, which matters more than having got it right the first time.

### 8.11 Implementing it: Redisson

**Does Redisson replace Ehcache and the pub/sub code?** Yes. Redisson's local cached map replaces both. The local cache, the Redis tier, the invalidation messages and reconnect handling are all configuration. Two caveats before relying on it:

- **Spring Cache integration is paid.** It's in **Redisson PRO**, the commercial edition.
- **It only sees writes made through Redisson.** A service that updates the database directly still has to tell it.

#### Step 1: the `RedissonClient` bean, which is where Redis is configured

The map is tied to the central Redis through the **`RedissonClient`** bean. That client holds the Redis address and connection settings, and every object created from it uses the same Redis server: the local cached map, pub/sub topics and locks.

**Option A: the Spring Boot starter** (`org.redisson:redisson-spring-boot-starter`). It creates the `RedissonClient` from `application.yml`:

```yaml
spring:
  data:
    redis:
      host: redis.prod.internal
      port: 6379
      password: ${REDIS_PASSWORD}
```

**Option B: an explicit bean.**

```java
@Bean(destroyMethod = "shutdown")
RedissonClient redisson() {
    Config config = new Config();
    config.useSingleServer()                     // or useClusterServers() / useSentinelServers()
          .setAddress("rediss://redis.prod.internal:6380")
          .setPassword(System.getenv("REDIS_PASSWORD"))
          .setConnectionPoolSize(64);
    return Redisson.create(config);
}
```

- **Redis Cluster:** `useClusterServers().addNodeAddress(...)`.
- **Sentinel:** `useSentinelServers().setMasterName(...).addSentinelAddress(...)`.

#### Step 2: the local cached map and the service using it

```java
@Bean
RLocalCachedMap<Long, User> userCache(RedissonClient redisson) {   // the bean from step 1
    return redisson.getLocalCachedMap(
        LocalCachedMapOptions.<Long, User>name("user")                       // "user" is the Redis key name
            .cacheSize(10_000)                                               // local tier size
            .evictionPolicy(LocalCachedMapOptions.EvictionPolicy.LFU)
            .timeToLive(Duration.ofSeconds(60))                              // safety net for missed messages
            .syncStrategy(LocalCachedMapOptions.SyncStrategy.INVALIDATE)     // other instances evict on change
            .reconnectionStrategy(LocalCachedMapOptions.ReconnectionStrategy.CLEAR)); // clear local cache after a disconnect
}

@Service
class UserService {
    private final RLocalCachedMap<Long, User> cache;
    private final UserRepository repo;

    User get(Long id) {
        User u = cache.get(id);                 // local first, then Redis
        if (u == null) {
            u = repo.findById(id).orElseThrow();
            cache.fastPut(id, u);
        }
        return u;
    }

    @Transactional
    void update(User u) {
        repo.save(u);
        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
            public void afterCommit() { cache.fastRemove(u.getId()); }  // removes from Redis and from every instance's local cache
        });
    }
}
```

On older Redisson 3.x releases, the call is `redisson.getLocalCachedMap("user", LocalCachedMapOptions.<Long, User>defaults()...)`.

| Redisson handles | Redisson does not handle |
|---|---|
| The local tier, the Redis tier, pub/sub invalidation, clearing the local cache on reconnect, and the TTL | Writes that bypass it. If a batch job or another service writes to the database, that writer must call `fastRemove`, or CDC on the database must do it. |

With Redisson PRO, `RedissonSpringLocalCachedCacheManager` makes plain `@Cacheable` work on top of this. With the open-source edition you call the map directly, as shown above.

#### What the map name connects to in Redis

```mermaid
flowchart LR
    subgraph Instance A
      LA[Local map 'user'] --- CA[RedissonClient]
    end
    subgraph Instance B
      LB[Local map 'user'] --- CB[RedissonClient]
    end
    CA --> R[(Redis)]
    CB --> R
    R --- H["Hash key: user<br/>(shared tier)"]
    R --- T["Pub/sub channel<br/>{user}:topic (invalidations)"]
```

- **Redis hash `user`:** the shared tier. `fastPut` and `fastRemove` write to it, and a local miss reads from it.
- **A pub/sub channel derived from the name** (internally `{user}:topic`): when one instance changes a key, Redisson publishes the invalidation here.
- **No extra setup:** instances that use the **same Redis server and the same map name** share data and invalidations automatically. That is the only coupling between them.

**Name maps per app.** The map name is also the Redis key, so if several apps share one Redis, make it unique per app or environment, for example `orders-svc:user`.

### 8.12 Implementing it: Ehcache and Redis behind Spring Cache

**Does the Spring cache abstraction still work here?** Yes. Spring has no built-in tiered cache manager, so you write one small two-level `Cache` class plus a pub/sub listener, about 80 lines.

- `@Cacheable` and `@CacheEvict` stay unchanged.
- `RedisTemplate` only appears inside the plumbing, to publish messages.

This is the "custom composite `Cache`" that [§1](#1-in-process-vs-distributed-cache) recommends for the L2-hit-doesn't-fill-L1 gap of stacked `@Caching`. The `get()` below performs that write-back to the local tier, and it adds cross-instance invalidation on top.

```mermaid
flowchart LR
    S["@Cacheable / @CacheEvict"] --> T[TwoLevelCache]
    T -->|1. get| L[Ehcache local]
    T -->|2. miss| R[RedisCache]
    T -->|evict| P[PUBLISH cache-evict]
    P --> O[Other instances: listener evicts local]
```

#### 1. The two-level cache

```java
public class TwoLevelCache implements Cache {
    private final String name;
    private final Cache local;   // Ehcache through JCache
    private final Cache remote;  // RedisCache
    private final StringRedisTemplate redis;
    private final String instanceId;

    @Override public String getName() { return name; }
    @Override public Object getNativeCache() { return this; }

    @Override
    public ValueWrapper get(Object key) {
        ValueWrapper v = local.get(key);
        if (v != null) return v;                 // microseconds
        v = remote.get(key);                     // about 1 ms
        if (v != null) local.put(key, v.get());  // fill the local tier
        return v;
    }

    @Override
    public <T> T get(Object key, Callable<T> loader) {   // used by @Cacheable(sync = true)
        ValueWrapper v = get(key);
        if (v != null) return (T) v.get();
        T value = remote.get(key, loader);       // calls the DB on a miss
        local.put(key, value);
        return value;
    }

    @Override public <T> T get(Object key, Class<T> type) {
        ValueWrapper v = get(key);
        return v == null ? null : type.cast(v.get());
    }

    @Override
    public void put(Object key, Object value) {
        remote.put(key, value);
        local.put(key, value);
        publish(key);                            // other instances drop their copy
    }

    @Override
    public void evict(Object key) {
        remote.evict(key);
        local.evict(key);
        publish(key);
    }

    @Override public void clear() { remote.clear(); local.clear(); publish("*"); }

    void evictLocal(Object key) {                // called by the listener
        if ("*".equals(key)) local.clear(); else local.evict(key);
    }

    private void publish(Object key) {
        redis.convertAndSend("cache-evict", instanceId + "|" + name + "|" + key);
    }
}
```

#### 2. Cache manager and listener

```java
@Configuration
@EnableCaching
class CacheConfig {
    private final String instanceId = UUID.randomUUID().toString();

    @Bean
    CacheManager cacheManager(javax.cache.CacheManager ehcache,   // Ehcache 3 through JCache, from ehcache.xml
                              RedisConnectionFactory cf,
                              StringRedisTemplate redis) {
        var local = new JCacheCacheManager(ehcache);
        var remote = RedisCacheManager.builder(cf)
            .cacheDefaults(RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(10)))
            .transactionAware()                  // put and evict run after the DB commit
            .build();
        remote.afterPropertiesSet();             // needed because it isn't a bean of its own
        return new TwoLevelCacheManager(local, remote, redis, instanceId);
    }

    @Bean
    RedisMessageListenerContainer evictListener(RedisConnectionFactory cf, TwoLevelCacheManager mgr) {
        var c = new RedisMessageListenerContainer();
        c.setConnectionFactory(cf);
        c.addMessageListener((msg, pattern) -> {
            String[] p = new String(msg.getBody()).split("\\|", 3);  // instanceId|cacheName|key
            if (p[0].equals(instanceId)) return;                       // ignore my own message
            mgr.twoLevel(p[1]).evictLocal(p[2]);
        }, new ChannelTopic("cache-evict"));
        return c;
    }
}
```

`TwoLevelCacheManager` is a simple `CacheManager`. It looks up the named cache in both managers, wraps the pair in a `TwoLevelCache`, and keeps them in a map so that `twoLevel(name)` can return them.

#### 3. Business code is unchanged

```java
@Cacheable(cacheNames = "user", key = "#id", sync = true)
public User get(Long id) { return repo.findById(id).orElseThrow(); }

@Transactional
@CacheEvict(cacheNames = "user", key = "#u.id")
public void update(User u) { repo.save(u); }
```

#### What to watch for

| Issue | How to handle it |
|---|---|
| **Keys arrive as strings.** The listener receives `"42"`, but the local cache stores the key as `Long 42`, so the evict silently misses. | Use string keys in `@Cacheable` (`key = "'' + #id"`), or convert the key in the listener. |
| **The local evict runs before the commit.** `transactionAware()` only delays the Redis calls. The local evict and the publish in `TwoLevelCache` still run before the commit. | Wrap the whole `TwoLevelCache` in a `TransactionAwareCacheDecorator`, not just Redis (8.5). |
| **Missed messages.** Pub/sub is fire-and-forget. | Keep the Ehcache TTL short (30–60 s), and clear the local cache when the listener reconnects (8.10). |
| **Prefer evict over put.** `@CachePut` still has the SET-ordering race. | Use `@CacheEvict` on writes (8.1, 8.5). |

**Was this possible at the time of the incident?** All of these pieces were available about six years ago, with Spring Boot 2.x, Ehcache 3 and Spring Data Redis. Ready-made alternatives also existed then, such as Alibaba's JetCache and J2Cache.
