# System Design Notes

Reviewed: November 20, 2026. Source: synthesized in original wording from general system-design-interview practice (not transcribed from any single book) — this file intentionally does not reproduce text from commercial sources studied alongside it, to respect copyright; it captures the repeatable interview *framework* plus a handful of worked problems built from first principles using the trade-offs already covered elsewhere in this repo.

**Context that shapes this file:** this is Layer 3 — the thing you actually do for 45 minutes in a system-design interview. It assumes you already have the vocabulary from [Architecture-Notes.md](Architecture-Notes.md) (CAP/PACELC, architecture styles) and [Microservices-Toolkit-Notes.md](Microservices-Toolkit-Notes.md) (decomposition, resilience, scalability patterns) — this file is the **process** that tells you when to reach for which of those, not a restatement of them. Don't re-derive CAP theorem here; cite it and move on.

Related: [Architecture-Notes.md](Architecture-Notes.md), [Microservices-Toolkit-Notes.md](Microservices-Toolkit-Notes.md), [Caching-Notes.md](../data/Caching-Notes.md), [Elasticsearch-Notes.md](../data/Elasticsearch-Notes.md), [Cosmos-DB-Notes.md](../data/Cosmos-DB-Notes.md), [System-Design-Index.md](System-Design-Index.md) (cross-file lookup table).

## 1. The repeatable framework

A system-design interview is graded on **process**, not on landing at "the one right answer" — there usually isn't one. Run the same five steps every time, out loud, so the interviewer can follow (and redirect) your reasoning:

1. **Clarify requirements (3-5 min).** Pin down functional scope (what must the system do — explicitly list what's *out* of scope too) and non-functional priorities (read-heavy or write-heavy? latency SLA? consistency requirement? expected scale?). Never skip this — assuming the wrong priority (e.g. optimizing for consistency when the interviewer wanted availability) wastes the rest of the interview.
2. **Back-of-envelope capacity estimate (3-5 min).** Rough numbers for DAU/QPS, read:write ratio, storage growth per year, bandwidth. The precision doesn't matter — the exercise does: it tells you whether you're building for "fits on one Postgres box" or "needs sharding and a CDN from day one," which changes every later decision.
3. **Define the API/interface (2-3 min).** A handful of endpoints or RPCs with request/response shapes. Forces you to nail down exactly what the system exposes before you design its internals.
4. **High-level design (10-15 min).** Draw boxes: client → load balancer/API gateway → services → datastores/caches/queues. Narrate data flow for the 1-2 most important use cases end to end. Keep it high-level first — resist diving into one box before the overall shape is agreed.
5. **Deep dive (15-20 min).** The interviewer will steer you into 1-2 specific hard parts (a hot partition, a race condition, a consistency edge case, a failure mode). This is where you actually earn the signal — cite specific patterns from Architecture/Microservices-Toolkit notes rather than hand-waving.

Throughout: **state trade-offs explicitly, never present a single option as if it were free.** "I'd use eventual consistency here because X, accepting Y risk, which I'd mitigate with Z" reads far stronger than silently picking a database and moving on.

## 2. Requirements-gathering: the questions that matter

### NFR mind map: workload, promise, mechanism, price

```mermaid
flowchart TD
    W["1. Workload: what arrives?<br/>Peak traffic, read/write mix, bursts, hot keys"]
    P["2. Promise: what must hold for this operation?"]
    W --> P
    P --> F["Performance and growth<br/>Latency, throughput, scalability"]
    P --> R["Dependability<br/>Availability, reliability, resilience"]
    P --> D["Data guarantees<br/>Consistency, durability"]
    P --> O["Other constraints<br/>Security, privacy, operability, cost"]
    F --> M["3. Mechanism: how will we meet the promise?"]
    R --> M
    D --> M
    O --> M
    M --> T["4. Price and proof: what gets worse?<br/>What do we measure or test under failure?"]
```

**Keep the layers separate.** A read/write ratio describes demand; *sustain 5,000 reads/s at p99 under 100 ms* is a target; caching is one possible technique. The mapping below is many-to-many: choose the technique for the bottleneck or failure you actually expect.

### NFR to technique: interview quick reference

| Category | Goal to recall | Techniques and the main catch |
|---|---|---|
| Performance | **Latency:** make one request faster | Index a slow lookup or cache repeated reads. Indexes add write work; cached values may be stale. |
| Performance | **Throughput:** finish more work per second | Batch writes to amortize overhead; process independent jobs in parallel. Batching adds wait time; extra workers help only until the downstream bottleneck saturates. |
| Growth | **Scalability:** handle more demand by adding resources | Load-balance across stateless instances; shard data when one database is the limit. A load balancer alone adds no capacity, and a hot key may still overload one shard. |
| Dependability | **Availability:** keep serving when an instance or zone fails | Place replicas in independent failure zones; use health checks and failover. Surviving replicas need enough spare capacity. |
| Dependability | **Reliability:** preserve the promised outcome across retries and partial failures | Use an idempotency key and durable deduplication to prevent a retried charge from charging twice; reconcile when the provider's outcome is unknown. A retry alone provides neither guarantee. |
| Dependability | **Resilience:** contain a fault and recover | Set deadlines, isolate worker pools, and use a durable queue for deferrable work. Checkout can continue through an email outage, but the backlog must drain afterward. |
| Data | **Consistency:** control what readers may observe | For fresh reads, use a consensus-backed store with linearizable reads; for eventual convergence, replicate asynchronously and reconcile conflicts. The former needs coordination; the latter permits stale reads. |
| Data | **Durability:** keep an acknowledged write through a stated failure | Flush the log to durable storage before acknowledging; if loss of a zone must be tolerated, require a durable copy outside it before acknowledging. Stronger acknowledgements add write latency. |
| Protection | **Security and privacy:** restrict access and retained data | Authorize each operation, encrypt in transit and at rest, and expire data after its retention period. Encryption does not prevent an authorized service from exposing too much. |
| Operations | **Operability and cost:** diagnose failures and stay within budget | Trace requests across dependencies and alert on user-visible failures; right-size capacity against measured peaks. Telemetry and spare capacity both cost money. |

### Worked examples: from promise to proof

| Same system, different promise | Mechanism and price | What to check |
|---|---|---|
| Browse must stay fast during a sale; descriptions may lag. | Balance traffic across healthy instances; cache hot descriptions. The load balancer cannot fix a saturated database, and cache hits can be stale. | Measure p99 at peak, including cold-cache periods. |
| After edits stop and communication recovers, regional copies of a description must converge. | **Eventual consistency** is the guarantee, not the mechanism. Async replication with retries and conflict resolution can deliver it. Eventual alone sets no time bound. | Disconnect a replica, update the description, reconnect it, and verify convergence. |
| No new authorization may accept a session after revocation is confirmed. | Use an authoritative, strongly consistent check. A consensus-backed store may use a **quorum** internally; a replica count alone does not establish freshness. Refuse the request if freshness cannot be established. | Isolate one region, revoke elsewhere, then try the old session in the isolated region. |
| Checkout need not wait for an email provider. | Record the order and an outbox entry atomically; deliver email work asynchronously. Checkout avoids provider latency, but email can lag and delivery retries need deduplication. | Stop the email worker; check that orders still complete and the backlog drains after recovery. |

Use the map as a prompt, not a checklist to recite. Pick the two or three promises that change this design. For more scenarios, see the [requirement-to-decision guide](System-Design-Index.md).

| Dimension | Questions to ask | Why it changes the design |
|---|---|---|
| **Read/write ratio** | Is this closer to Twitter (read-heavy, >100:1) or a payments ledger (write-heavy, strict ordering)? | Drives caching strategy, whether you denormalize, whether CQRS is worth the complexity (see [Design-Patterns-Principles-Notes.md § CQRS](Design-Patterns-Principles-Notes.md)). |
| **Consistency requirement** | Can a user see stale data for a few seconds, or must every read reflect the latest write (e.g. inventory, account balance)? | Picks your spot on the CAP/PACELC spectrum (see [Architecture-Notes.md](Architecture-Notes.md)) and whether you need synchronous replication somewhere. |
| **Latency SLA** | p99 budget — tens of ms (autocomplete) vs. seconds (batch report)? | Determines whether a cache/CDN is mandatory vs. optional, and whether synchronous cross-service calls are even viable. |
| **Scale** | DAU, peak QPS, data volume/growth rate | Decides single-box vs. sharded, SQL vs. a horizontally-scaled NoSQL store. |
| **Availability expectation** | Is a few minutes of downtime during a regional failure acceptable, or does it need active-active multi-region? | Drives replication topology and failover design — and the ops cost that comes with it. |
| **Durability** | Can data loss ever be tolerated (e.g. best-effort analytics events) or never (financial transactions)? | Decides sync vs. async write acknowledgement, and whether you need a write-ahead log / outbox pattern. |

**Interview follow-up:** *"The interviewer says 'design Twitter' and nothing else — what do you do?"* → Don't start drawing. Explicitly narrow scope out loud: "I'll focus on the post-and-timeline-read flow; I'll skip DMs, ads, and search unless you want me to come back to them." Naming what's out of scope is itself a signal of experience.

## 3. Back-of-envelope estimation cheat sheet

Numbers worth having memorized (approximate, that's the point):

- 1 day ≈ 86,400 s ≈ **~100k seconds** (round for quick math).
- QPS estimate: `DAU × actions/user/day ÷ 86,400`, then multiply by **2-3x for peak-to-average ratio** — average load is not what takes your system down.
- Storage: estimate per-record size × records/day × retention period; always sanity-check against "does this fit in RAM for caching, on one disk, or do I need to shard."
- Common latency intuition: in-memory/cache read ~1 ms, same-datacenter network round trip ~0.5-1 ms, SSD random read ~0.1 ms, cross-region network round trip ~100-150 ms. The cross-region number is the one that should scare you into caching/replicating data closer to users.
- Rule of thumb: a well-tuned single modern DB instance comfortably handles low-thousands of QPS for simple reads; beyond that you're talking read replicas, caching, or sharding — not "just add a bigger box" indefinitely.

**Interview follow-up:** *"Why bother with these numbers if they're all rough guesses anyway?"* → Because the rough number still answers a binary design question precisely enough: "do I need a CDN," "do I need to shard," "is a single Postgres with a read replica enough." Precision doesn't matter; which side of the threshold you land on does.

## 4. High-level building blocks (the toolbox you assemble from)

Rather than re-deriving each from scratch per problem, know these building blocks and when each is reached for — the deep mechanics live in their dedicated files:

- **Load balancer** — distributes traffic across stateless service instances (round-robin, least-connections, consistent-hashing for session affinity); first thing between client and services in almost every design.
- **API Gateway** — see [Microservices-Toolkit-Notes.md § Inter-Service Communication](Microservices-Toolkit-Notes.md) for the full pros/cons table.
- **Cache (CDN / in-memory / distributed/browser/HTTP)** — see [Caching-Notes.md](../data/Caching-Notes.md) for cache-aside vs. write-through vs. write-behind, eviction policies, thundering-herd mitigation.
- **Message queue / event bus** — decouples producers from consumers, smooths load spikes, enables async workflows; see [Message-Middleware-Notes.md](Message-Middleware-Notes.md) for broker-specific trade-offs (Kafka vs. RabbitMQ, ordering, at-least-once delivery) and [Microservices-Toolkit-Notes.md](Microservices-Toolkit-Notes.md) for event ordering/idempotency patterns.
- **Search index** — see [Elasticsearch-Notes.md](../data/Elasticsearch-Notes.md) when a problem needs free-text search, faceting, or relevance ranking that a relational `WHERE LIKE` can't deliver at scale.
- **Document/wide-column/NoSQL store** — see [Cosmos-DB-Notes.md](../data/Cosmos-DB-Notes.md) for partition-key design, consistency-level tuning, and when it beats a relational store.
- **Relational store** — default choice when strong consistency and relational integrity matter more than horizontal write scale; see [SQL-Notes.md](../data/SQL-Notes.md).
- **Consistent hashing / hash slots** — how keys find their shard or cache node with minimal movement when nodes change; vnodes, hot keys (reads vs. writes) and safe node add/remove are in [§7](#7-consistent-hashing-and-hot-keys).
- **Rate limiter** — protects downstream services from abuse/overload; typically token-bucket or sliding-window-counter, usually implemented at the gateway.
- **Object/blob storage** — for large binary payloads (images, videos, exports) that don't belong in a row-oriented DB; usually paired with a CDN for read-heavy delivery.

## 5. Worked problem walkthroughs

Each walkthrough is intentionally terse — it's meant to demonstrate *the shape of a strong answer*, not to be read as a finished design doc. Practice narrating each one out loud in under 10 minutes before an interview.

### 5.1 Design a URL shortener

- **Requirements:** given a long URL, return a short one; given the short one, redirect to the original. Read-heavy (redirects vastly outnumber creations). Mild consistency requirement — a short code briefly unavailable right after creation is tolerable; a code resolving to the *wrong* URL is not.
- **Capacity:** assume high write:read skew the other way — e.g. 100M new URLs/month, 100:1 read:write ratio on redirects. Storage per record is small (a few hundred bytes); even billions of records are a few hundred GB, well within a sharded key-value store.
- **API:** `POST /urls {longUrl} -> {shortCode}`, `GET /{shortCode} -> 302 redirect`.
- **High-level design:** service generates a short code (base-62 encoding of an auto-incrementing/distributed-unique ID, or a hash with collision retry), stores `{shortCode -> longUrl}` in a key-value store, fronts reads with a cache (hot URLs are heavily skewed — classic cache-aside candidate).
- **Deep dive the interviewer will likely steer into:** how to generate unique codes without a single-point-of-failure counter (pre-allocated ID ranges per server, or a distributed ID generator like Snowflake) — this is the signal-bearing part, not the redirect logic.

### 5.2 Design a rate limiter

- **Requirements:** cap how many requests a client (by API key/user/IP) can make per time window; must be low-latency (it sits in the hot path of every request) and correct even under concurrent requests from the same client.
- **Algorithms (know the trade-off, not just the name):** fixed window counter (simple, but allows 2x burst at window boundaries); sliding window log (accurate, but memory-heavy — one timestamp per request); sliding window counter (good approximation, bounded memory — usually the right default); token bucket (naturally allows controlled bursts, a common choice for API gateways); Leaking bucket - The leaking bucket algorithm is similar to the token bucket except that requests are processed at a fixed rate. It is usually implemented with a first-in-first-out (FIFO) queue. A burst of traffic fills up the queue with old requests, and if they are not processed in time, recent requests will be rate limited.
- **Where state lives:** a distributed cache (e.g. Redis) shared across all gateway instances, since the limiter must be consistent across horizontally-scaled nodes — a per-instance in-memory counter under-counts and lets through far more traffic than intended once you scale out.
- **Deep dive the interviewer will likely steer into:** 
    - Race conditions on **concurrent** increments (atomic INCR + TTL, or a Lua script for check-and-increment as one atomic operation) 
    - Fault Tolerance - What happens when the rate-limiter store itself is unavailable (fail-open vs. fail-closed).  
        - Fail closed will mean the API is unavailable to the user as long as the instance is not back up.
        - While fail open risks burdening the system with excessive load as this redis failure are generally triggered during excessive usage or malicious traffic for DDoS.
            - **For Abusive Traffic:**
                - **Automatic blocking**: When a client hits rate limits consistently (say, 10 times in a minute), temporarily block their IP/API key entirely by adding them to a blocklist. The list can be kept in one of the Redis shards and only checked in case of cache misses.
                - **DDoS protection**: Use services like Cloudflare or AWS Shield that can detect and block malicious traffic before it reaches your rate limiter.
    - With redis db already being an in memory store for further **latency** impropvement tcp connection pooling is a good choice which helps avoid connection cost to redis cluster on each invocation. Also use of edge servers helps route request to nearest instance. Using eventual consistency for synchronization in replicas also helps reduce response time. 
    - Redis instance can handle requests upto .2M/sec for a highly scalable system would need to have mutiple instances of redis **shards.** Could use either the user id or the API key as the hashing key. Also need to use consistent hashing to allow smooth add/remove of instances. (Redis Cluster does this with fixed hash slots rather than a ring, and a single hot API key needs the split-the-allowance treatment: see [§7.1](#71-the-job-why-not-hash-mod-n) and [§7.7](#77-practical-take-the-five-techniques-collapse-to-one-question).)
    - Dynamic Rule Configuration should be push based ... ideally though the based on the config change the redis key would switch from say user id to API key based hashing. Also for push based config zookeeper is an ideal choice.

#### Scenario follow-up: "From the logs, this API needs to be rate limited. How do you implement it?"

**The trap.** The interviewer has already made the decision for you: the API *will* be rate limited. A senior instinct is to ask "is it abuse, one noisy client, or real growth?" That instinct is correct. But stopping at "it depends on the diagnosis" sounds like dodging the question. The expected answer at 20+ years of experience is **diagnosis in one sentence, then a committed design that branches on that diagnosis**.

**Why the diagnosis still matters.** It decides the **limiting key**, and the key is the core of the design. It is not a junior detail.

| What the logs show | Likely cause | Limiting key | Where to enforce | Alongside the limit |
|---|---|---|---|---|
| Spikes from a few IPs, often unauthenticated | Abuse, scraping, credential stuffing | Source IP or device fingerprint | Edge, CDN or WAF | Blocklist, CAPTCHA, DDoS protection |
| One API key or user far above its peers | Buggy client retry loop, or a misbehaving integration | API key or user ID | API gateway | Contact the owner, enforce client backoff |
| One tenant hurting all the others | Noisy neighbour | Tenant ID, with tiered quotas | Gateway, with quotas from config | Per-tenant SLAs, upsell to a higher tier |
| Broad increase across many legitimate users | Organic growth | Global or per-endpoint limit, as a **temporary guard** | Gateway, plus load shedding in the service | Scale out, add caching, move to async processing |
| One expensive endpoint or query path hot | Hot path or regression | Per-endpoint, sometimes weighted by cost | Service or gateway route | Fix the query, add a cache, use a feature flag |

```mermaid
flowchart TD
    A[Logs show API under pressure] --> B{Traffic concentrated?}
    B -->|Few IPs, unauthenticated| C[Limit by IP at edge or WAF]
    B -->|One key or user| D[Limit by API key or user ID at gateway]
    B -->|One tenant| E[Per-tenant quota tiers]
    B -->|Spread across real users| F[Global or endpoint limit as a stopgap]
    F --> G[Real fix: scale, cache, go async]
    C --> H[Common mechanics: token bucket in Redis, 429 with Retry-After, shadow mode first]
    D --> H
    E --> H
    F --> H
```

**Model answer, about 2 minutes:**

1. **Diagnose briefly, then commit.** "I'd quickly confirm from metrics whether the traffic is concentrated or spread out, because that decides the key. Since we've established it needs limiting, here's the design."
2. **Pick the key from the diagnosis,** using the table above. Name the false-positive risks: per-IP limits penalise users behind corporate NAT or mobile carrier NAT, and per-key limits can be dodged by an attacker who rotates keys.
3. **Enforcement point.** Enforce at the gateway or edge so rejected requests never consume service capacity. Keep in-service limiters for business rules, such as "5 OTP requests per phone number per hour".
4. **Algorithm.** Use a token bucket when bursts are acceptable, or a sliding-window counter for a smooth, bounded-memory limit.
5. **Distributed state.** Keep counters in Redis and update them atomically with a Lua script or INCR plus TTL. Shard by the limiting key. If Redis fails, fail open with a local per-instance fallback limiter, except for security-sensitive endpoints such as login, which fail closed.
6. **Client contract.** Return `429 Too Many Requests` with `Retry-After` and `X-RateLimit-Limit/Remaining/Reset`. Document that clients should back off exponentially with jitter, or retries will amplify the spike.
7. **Safe rollout.** Keep limits in dynamic config. Run in **shadow mode** first: log would-be rejections without blocking, check who would be hit, then enforce. Allowlist internal callers and health checks.
8. **Observability.** Dashboard rejection rate by key and endpoint, and alert when legitimate top customers start getting 429s.
9. **Close the loop.** If the cause was organic growth, say explicitly that the limit protects the system now, but the real fix is capacity, caching, or async work. Limiting real users indefinitely is a self-inflicted outage.

**Likely follow-ups:**

- *"What if the attacker rotates IPs?"* Move up the stack: limit by account or device fingerprint, add behavioural detection at the WAF or bot manager, and require authentication for expensive operations.
- *"Your biggest customer is getting 429s. Now what?"* This is a quota problem, not an abuse problem. Raise their tier through config with no deploy, and check whether their traffic pattern is reasonable or a retry storm.
- *"Rate limiting vs load shedding?"* Rate limiting enforces fairness *per client*. Load shedding protects the *system* regardless of who is calling, for example rejecting low-priority work when CPU or queue depth crosses a threshold. A mature design uses both.


### 5.3 Design a chat/messaging system

- **Requirements:** 1:1 and group messaging, delivery and read receipts, online/offline handling, message history. Needs low latency for "online" delivery but must also durably persist for offline users.
- **High-level design:** clients hold a long-lived connection (WebSocket, or long-polling as a fallback) to a stateful connection-management service; a separate message-persistence service writes to a durable store; a message queue decouples "message received" from "fan out to all recipients' connections," which matters a lot for group chats.
- **Deep dive the interviewer will likely steer into:** how you route a message to the right connection-server when a user's WebSocket is held by one specific server instance out of many (a connection-registry/presence service mapping userId → serverId, often backed by the same cache tier used elsewhere), and how you guarantee message ordering within a conversation when multiple servers might handle different participants.
- **Connection failure:** a network can disappear without a clean close. Use heartbeats and bounded idle timeouts to detect stale connections; remove presence with expiry or connection ownership checks so an old disconnect cannot remove a newer connection. Clients reconnect with exponential backoff and jitter, reauthenticate, and resume from a durable cursor or fetch missed messages. A reconnect alone does not guarantee delivery or order: deduplicate by message ID and define ordering and replay/retention behavior.

### 5.4 Design a news feed / social timeline

- **Requirements:** users post content; followers see a reverse-chronological (or ranked) feed of posts from people they follow. Extremely read-heavy, and the central design tension is **fan-out-on-write vs. fan-out-on-read**.
- **Fan-out-on-write (push):** when a user posts, immediately push the post into every follower's precomputed feed (e.g. a list in a cache/store per user). Feed reads become a single cheap lookup — but a celebrity with millions of followers makes a single post trigger millions of writes ("the celebrity problem").
- **Fan-out-on-read (pull):** feed is computed at read time by merging the latest posts from everyone a user follows. Writes stay cheap and constant-cost, but every feed read now does real work — fine for a user following 50 people, expensive for one following 5,000.
- **Pragmatic answer (the one that actually impresses):** hybrid — fan-out-on-write for most users, fall back to fan-out-on-read merged in for accounts above a follower-count threshold. Naming this hybrid unprompted is usually the strongest single thing you can say in this problem.
- **Deep dive the interviewer will likely steer into:** ranking (relevance vs. pure recency) and how you'd cap/paginate the precomputed feed cache so it doesn't grow unbounded per user.

## 6. Interviewer follow-ups worth rehearsing

- *"How do you decide whether to shard, cache, or replicate when a store is overloaded?"* → Diagnose the actual bottleneck first: cache if it's read-heavy with a skewed hot set; add read replicas if it's read-heavy but *not* skewed (uniform access); shard if it's write-heavy or the data volume itself no longer fits one node regardless of read pattern. Picking the mechanism before diagnosing the bottleneck is the most common weak answer here.
- *"What's the single thing you'd change about your design if told to assume 10x the scale?"* → A strong answer names a concrete bottleneck that breaks first (e.g. "the single Postgres primary would become the write bottleneck; I'd introduce sharding by userId") rather than a vague "add more servers."
- *"One key gets 60% of the writes — can't you just add replicas or shards?"* → No: replicas multiply reads, not writes, and every write for a key still lands on its owner. Give the single-owner ceiling first, then ask what kind of write it is — commutative (split it), divisible limit (split the allowance), or strict ordered invariant (serialise through one owner and batch). Full treatment in [§7.7](#77-practical-take-the-five-techniques-collapse-to-one-question).
- *"Where's the single point of failure in what you just drew?"* → Always have an honest answer ready — every design has at least one, and naming it proactively (and how you'd mitigate it, e.g. leader election, multi-AZ replicas) reads far better than being caught by the question.

## 7. Consistent hashing and hot keys

This section answers a common interview thread, which usually goes: "You said shard by user ID. How do keys find their node? What happens when you add a node? What if one key is far hotter than the rest?" It reads in order. §7.1–7.3 cover the ring. §7.4 is the drill and how a panel scored it. §7.5–7.8 cover hot keys, with writes in detail. §7.9 covers adding or removing nodes safely. §7.10 lists rehearsal questions. §7.11–7.13 cover the single owner in practice (Kafka and the LMAX Disruptor) and how key-based routing appears across a whole system.

### 7.1 The job: why not hash mod N

With `node = hash(key) % N`, the node depends on N. When N changes, almost every key moves.

- When N goes to N+1, a key stays put only if `h % N == h % (N+1)`. That is about **1 in N+1 keys**, so roughly **N/(N+1) of keys move**. Going from 10 to 11 nodes moves about 91% of keys.
- For a cache, that is a near-total cold start, and the database takes the full miss load. For a datastore, it means streaming almost the whole dataset across the network.

**The consistent hash ring.** Hash both nodes and keys onto the same circular space, for example 0 to 2^32−1. A key belongs to the **first node clockwise** from the key's position.

- **Add a node:** it takes over only the arc between itself and its counter-clockwise neighbour. About **1/(N+1) of keys move**, all from one neighbour.
- **Remove a node:** only its keys move, to the next node clockwise. Every other key stays where it was.

```mermaid
flowchart LR
    subgraph ModN["hash(key) % N: going from 10 to 11 nodes"]
        M1["~91% of keys change node"] --> M2["Cache: near-total cold start<br/>Store: re-stream almost everything"]
    end
    subgraph Ring["Consistent hash ring: going from 10 to 11 nodes"]
        R1["~9% of keys move<br/>(only the new node's arc)"] --> R2["Every other key stays put"]
    end
```

**Where you meet it in practice.** These are useful to name in interviews, because "we use consistent hashing" is often only half right:

| System | What it actually does |
|---|---|
| Cassandra, Riak, Amazon's Dynamo paper | A token ring with virtual nodes. This is the textbook case. |
| memcached clients (ketama), Envoy `ring_hash` / `maglev` load balancing | Client-side or proxy-side consistent hashing, for cache affinity or sticky routing. |
| **Redis Cluster** | **Not a ring.** It uses 16,384 fixed **hash slots** (`CRC16(key) % 16384`), and each node owns a set of slots. Resharding moves whole slots. It reaches the same goal (bounded movement when nodes change) with a fixed partition count instead of a ring. |
| Kafka | `hash(key) % partitionCount`. The partition count is effectively fixed: adding partitions remaps keys and **breaks per-key ordering** for in-flight keys. This is why you over-provision partitions up front. |
| DynamoDB, Cosmos DB | Managed hash partitioning that splits partitions automatically. You never see the ring, but hot-partition limits still apply (§7.7). |

> ***Interview trap:*** *"Redis Cluster uses consistent hashing" is a common slip. The accurate statement is "Redis Cluster uses fixed hash slots, which give the same bounded movement on resharding." The same idea applies to §5.2's rate limiter: shard the counters by API key or user ID, and Redis Cluster's hash slots handle node changes.*

### 7.2 The lie: what the ring does not promise

1. **Placement is uneven.** With one position per node, random positions produce arcs of very different sizes. One node can own several times the average share of the keyspace. Virtual nodes fix this (§7.3).
2. **It balances key counts, not load.** The ring spreads *keys* (and so storage) evenly. It knows nothing about *requests per key*. A single popular key always lands on exactly one owner, or one replica set, and can saturate that node's CPU or network while the others sit idle. **No hash function fixes a hot key**, because the hotness belongs to the key, not to the hash. This is the subject of §7.5–7.8.
3. **Membership changes are not free.** Fewer keys move, but the keys that do move arrive cold on the new owner (a stampede risk), and two nodes can briefly both believe they own a range (a split-brain risk). See §7.9.

### 7.3 Virtual nodes (vnodes)

**Why place each node on the ring many times.** Each physical node gets many positions, typically 100–256 in older systems. Cassandra 4.0 lowered its default to 16 tokens per node and added a smarter token allocator to keep balance.

- **Smoother distribution.** With many small arcs per node, each node's total share converges toward 1/N. Load variance drops from "one node may own 3× the average" to roughly ±10%.
- **Heterogeneous hardware.** You can weight a node by giving a bigger machine more vnodes.
- **Spread-out failure and recovery.** This is the nuance from the drill. When a physical host dies, **all of its vnodes disappear at once**. Each vnode's arc falls to whichever node is next clockwise, and with random placement those are *different* nodes. So the dead host's load **fans out across many survivors** rather than landing on one neighbour. That is good for load spreading, provided the survivors have headroom. Rebuilding a replacement node can also stream from many peers in parallel, instead of from one.

**The question the drill asked that wasn't answered: a host that is slow, not dead.** Bad CPU, long GC pauses, a noisy neighbour, or a failing disk.

- **A slow host is worse than a dead one.** A dead host gets removed and its load reassigned. A slow host stays in the ring, so it keeps receiving its share of requests and answers them slowly.
- **vnodes make the blast radius wider.** The slow host owns small slices of many ranges, so a little of *everyone's* traffic now has bad latency. At fan-out (one user request touching many keys), most requests hit the slow node at least once. This is the "tail at scale" effect.
- **Mitigations:**
  - **Latency-aware routing.** Send reads to the faster replica. Cassandra's dynamic snitch and Envoy's outlier detection do this.
  - **Hedged or speculative reads.** If one replica hasn't answered by roughly the p95 latency, send the same read to another replica and use whichever answers first. Cassandra calls this `speculative_retry`.
  - **Eject or drain.** Lower its weight, or take it out of the ring, based on health checks that look at *latency*, not just liveness.
  - **Writes are harder.** With a single leader per range, fail over the leadership. With quorum writes (W < N), the write can complete without the slow replica, which catches up later through hinted handoff.

### 7.4 Drill: four-line interrogation, with a panel's scoring

**The questions** (answer each in one or two short lines):

1. **The job and the lie.** In one line, what problem does a consistent hash ring solve compared to `hash(key) % N`, and what does it lie about in production?
2. **Virtual nodes.** Why do real systems place each node on the ring many times (for example 100–256 vnodes) instead of once? What happens if one physical host has bad CPU, long GC pauses or noisy neighbours?
3. **Hot-key skew and cutover.** A flash-sale `merchant_id` or `account_id` drives 60% of reads and writes on one ring slot. Name one way to absorb that skew at the read or write layer, and one safeguard when adding or removing a node so you don't trigger a cache stampede or split-brain writes.

**My first-pass answers:**

1. It avoids mass migration of data when nodes are added or removed. One node can still carry most of the data because of where it sits on the ring.
2. Virtual nodes fix the uneven distribution of the ring. If one physical host goes down, only a few keys move to the next virtual nodes on the ring.
3. Maybe use a cache, but not sure. Keep replicas so reads are still served while a node is down.

**Panel grading:**

- **Job and lie: strong.** It names the job (minimal remapping on add or remove, unlike `% N`) and the placement lie (uneven arcs). *Add the second lie:* the ring balances key counts and storage, **not request or CPU load**. One popular key can still melt a node.
- **Virtual nodes: mostly right, with one nuance.** vnodes do smooth the distribution. But when a host fails, **all** of its vnodes go at once, so its keys don't "trickle to a few neighbours". They **fan out across many surviving nodes**, which helps spread load if those nodes have headroom. *Missed:* the slow-host half of the question. See §7.3.
- **Hot key and cutover: good instincts; tighten the mechanisms.**
  - *Read skew:* putting a cache in front of a hot key doesn't fix it, because the cache entry *is* the hot key. Use read replicas, a local near-cache with a short TTL plus jitter, or request coalescing (single-flight).
  - *Write skew:* you can't split serial debits on one `account_id` across nodes without breaking ordering. You salt or split the key only for **independent sub-keys** (for example `acct_999:shard_0..7` for counter increments), or you coalesce and batch at the owner.
  - *Safe add and remove:* replicas serve reads during churn, yes. To prevent **split-brain writes** during membership changes, use explicit **epoch or generation fencing**, plus quorum or lease-based ownership (W/R quorums or leader leases). To prevent a **cache stampede**, warm and backfill the range, or use handoff with read-through and stale-while-revalidate, instead of flushing it cold.

### 7.5 Hot keys on reads

Reads are the easy half, because **any copy can answer a read**. Adding copies adds capacity, in rough order of preference:

1. **Read replicas behind a load balancer.** Spread the hot key's reads across the replica set. They are stale or quorum reads, depending on the consistency you need.
2. **Local near-cache with a short TTL plus jitter.** Each app instance answers the hot key from memory, so the shard sees about one request per instance per TTL. Jitter stops all instances expiring together. Bounded staleness is the price. See [Caching-Notes.md § 8.10](../data/Caching-Notes.md#810-war-story-local-cache-served-stale-data-and-redis-added-latency) for keeping a near-cache coherent.
3. **Request coalescing (single-flight).** When the hot key misses, one request fetches it and the others wait for that result, so you get no thundering herd. See also [Caching-Notes.md § 7.9](../data/Caching-Notes.md#79-how-do-you-stop-hot-keys-expiring-under-load-without-hand-picking-them).
4. **Replicate the key itself.** Store copies as `key#0..k` on *different* shards, and have readers pick one at random. Writes must update all k copies, so this suits read-mostly keys.
5. **Shard further** only if the problem is the whole partition, not a single key.

> ***Why a cache isn't the answer on its own:*** *a distributed cache in front of a hot key just moves the hot key to a cache node. It helps only if the cache tier has more headroom per key than the store (often true: Redis on the order of 100k simple ops/sec per shard, compared with a database row), or if the copies are local (near-cache) or replicated (k copies).*

### 7.6 Hot keys on writes: why writes are different

For reads, replicas absorb load because copies can serve stale or quorum reads in parallel. For writes, a consistent hash ring does **not** multiply throughput. Every write for key X still routes to the replica set that owns X, and usually to **one leader or primary** for that key. Adding replicas adds *more* work per write (more copies to update), not less.

So when one key is hot on writes, you have to change **how the writes are shaped or owned**. Adding replicas doesn't help. The original discussion listed five techniques:

**1. Write-behind coalescing and batching (same key, fewer commits).** If a hot key gets 5,000 tiny updates a second, the bottleneck is often per-write I/O, WAL flushes or lock acquisitions, not the key count.

- *How it works:* buffer writes briefly (a 10–50 ms window, a bounded ring buffer or Disruptor, or a Kafka consumer batch) and collapse them into fewer database commits. Alternatively, write to an append-only log first and flush snapshots asynchronously.
- *Trade-off:* it adds a little latency, and it creates a crash window for buffered writes that haven't been flushed, unless a durable log or outbox backs them.

**2. Write sharding or salting (only when writes don't need one lock).** Salting (`acct_999:s0` … `acct_999:s7`) does work for writes, just not for every kind of write.

- *Where it works:* commutative, independent writes. Examples are metrics, rate-limit counters, fraud-score increments, analytics events, and fee or clearing buckets with no balance check.
- *Where it breaks:* strict single-row invariants, such as "reject if balance < amount". No single shard sees the whole truth unless it coordinates across all N shards. (§7.7 shows the one exception: invariants you can divide up.)

**3. Decouple the hot write from the authoritative change.** In high-contention systems, the biggest improvement on the write side is changing *what the hot path actually writes*.

- *Append-only intent or journal instead of an in-place update:* appending a row (`INSERT`) avoids hot-row lock contention far better than hammering `UPDATE ... WHERE id = ?` on the same row.
- *Holds, reservations and async settlement:* instead of updating a hot settlement account synchronously on every request, record immutable events or reservations, and let a controlled worker or batcher reconcile the balance.

**4. Dedicated hot-key isolation (contain the blast radius).** Sometimes you can't split the key at all, so you stop it hurting everyone else.

- *How it works:* detect hot keys dynamically, or pin known VIP or merchant IDs, and route them to dedicated partitions, larger pools, or an isolated queue or consumer group.
- *Trade-off:* it doesn't make the hot key faster. It keeps p99 normal for the other 99% of tenants.

**5. Leaderless or quorum writes (Dynamo-style) don't escape this.** With quorum writes (W + R > N) instead of a single leader, you still can't bypass the replica set responsible for that token range. You trade the leader bottleneck for read repair, version or vector-clock conflict resolution, and higher tail latency under contention. **This is not a hot-key fix.** Say so if the interviewer suggests it.

### 7.7 Practical take: the five techniques collapse to one question

The list above is correct, but as a menu of five it feels too complicated to use, and in practice it is more than most systems need. Two things make it manageable.

**First, check whether you actually have a write hot-key problem.** A single owner handles more than people assume. Rough per-key ceilings:

| Store | Rough ceiling for writes to one key | Notes |
|---|---|---|
| Redis (`INCR`, `HSET` on one key) | On the order of **100k ops/sec** per shard | Single-threaded, in memory. Most "hot counter" cases stop here, with no further design needed. |
| Postgres or MySQL, `UPDATE` of one row | Roughly **hundreds to low thousands per second** | Limited by the row lock held until commit, plus WAL fsync. Group commit helps. Measure it; don't guess. |
| DynamoDB, one partition | **1,000 WCU** per partition | Adaptive capacity helps, but one item can't go past the partition limit. AWS documents write sharding for this. |
| Firestore or Datastore, one document | About **1 sustained write per second** | Why Google documents "distributed counters" (sharded counters). |
| Kafka, one partition, single consumer | Thousands to tens of thousands per second with batching | The ceiling is the consumer's per-message work, not Kafka itself. |

If the peak load for the hot key is under the ceiling with headroom, **the answer is "a single owner is fine; here's the number"**. That is a strong answer, not a cop-out.

**Second, if it is over the ceiling, ask one question: does accepting a write require the key's current value?**

```mermaid
flowchart TD
    A["Hot key over the single-owner ceiling<br/>(check the numbers first)"] --> B{"Does accepting a write<br/>need the current value?"}
    B -->|"No: commutative<br/>(counters, likes, metrics, events)"| C["SPLIT IT<br/>Sharded counter / salted key,<br/>read = sum of shards;<br/>or batch increments at the edge"]
    B -->|"Yes, but the limit divides<br/>(stock >= 0, spend <= budget, rate <= limit)"| D["SPLIT THE ALLOWANCE<br/>Pre-split the budget into N buckets,<br/>each checks locally,<br/>rebalance when one runs dry"]
    B -->|"Yes, and it must be global and ordered<br/>(balance check with interleaved credits, seat N)"| E["SERIALISE THROUGH ONE OWNER<br/>Single writer per key (queue or partition by key),<br/>batch at that owner, append not update"]
    C --> F["Plus, regardless: isolate the hot key<br/>so it can't hurt other tenants"]
    D --> F
    E --> F
```

That gives three moves, plus one safety measure that applies regardless:

| Kind of write | Move | Real-world example | Cost you accept |
|---|---|---|---|
| **Commutative** (order and current value don't matter) | **Split it.** Sharded counter or salted keys; reads sum the shards. Or pre-aggregate at the edge and flush deltas. | Like and view counters, metrics, Firestore distributed counters, DynamoDB write sharding | Reads fan out over N shards, and totals are approximate or slightly stale |
| **Divisible invariant** (a limit you can divide into portions) | **Split the allowance.** Give each of N buckets part of the budget (for example 1,000 units as 10 × 100). Each bucket enforces its share locally; a coordinator moves spare allowance to buckets that run low. Sometimes called *escrow* or quota splitting. | Flash-sale inventory, ad spend budgets, distributed rate limits (each gateway gets limit/N) | It may report "sold out" while another bucket still has stock (until rebalanced), and limits are approximate at the edges |
| **Strict, global, ordered invariant** | **Serialise through one owner,** and make that owner cheap: one writer per key (Kafka partition by key, or an actor), batch inside the owner, and append to a ledger rather than updating in place. | Payment ledgers (append entries, roll up balances), seat-by-seat booking, matching engines (LMAX-style single thread) | The throughput ceiling is one owner's speed; you buy room with batching and in-memory state |
| **Any of the above** | **Isolate it.** Route the known or detected hot key to its own partition, pool or consumer group. | Big merchants on a dedicated shard, a waiting room in front of a flash sale | Operational overhead; it protects others but doesn't speed up the hot key |

**Seen this way, the five techniques from §7.6 map onto three moves:**

- Batching/coalescing (1) and append-not-update (3) are **how you make a single owner cheap**. They belong inside "serialise through one owner".
- Salting (2) is **"split it"**. Splitting the allowance is salting for invariants that divide.
- Isolation (4) is the measure you apply **regardless**.
- Leaderless writes (5) are **not a move**. They are a misconception to correct.

> ***What the interviewer is actually listening for:*** *not the menu, but whether you ask "what kind of write is this?" before picking a technique. "Is it a counter, a divisible limit, or a strict ordered invariant?" plus one number for the single-owner ceiling is a principal-level answer in 30 seconds.*

**Applying it to the drill's flash-sale merchant** (60% of writes on one `merchant_id`):

- *Order-count and revenue metrics* are commutative, so **split** them into sharded counters.
- *Inventory for the sale item* is a divisible invariant, so **split the allowance** into buckets. Put a waiting room or admission queue in front so the buckets aren't hammered.
- *The merchant's settlement balance* is a strict invariant, so **serialise**: append ledger entries for each order and roll them up into the balance in batches. Don't run `UPDATE balance` per order.
- *Everything for this merchant* goes on an **isolated** partition or consumer group, so other merchants' p99 is unaffected.

### 7.8 Hot keys: detection

You can't isolate or split what you can't see.

- **Pinned:** known large tenants (VIP merchants, celebrity accounts) are configured up front. This is the most common approach in practice.
- **Detected:** sample per-key request counts at the router or client, with a top-K or count-min sketch over a sliding window. Promote keys above a threshold to "hot" handling (near-cache, k-copy replication, or an isolated route), and demote them when they cool. Redis offers `redis-cli --hotkeys` with an LFU policy, and some managed services report hot partitions. See [Caching-Notes.md § 8.9](../data/Caching-Notes.md#89-does-redis-track-hot-keys-automatically).
- **Signal to watch:** one shard's CPU or throttling metrics diverge from its peers while the cluster's average looks fine.

### 7.9 Adding or removing nodes safely: no stampede, no split-brain

**Stampede risk.** When a new node takes over a range, it has none of that range's data (for a cache) or is still receiving it (for a store). If it starts serving immediately, every request for the range misses and falls through to the database at once.

- **Stores:** stream the range to the new node *before* it serves reads. Cassandra's bootstrap does this: the node joins, streams, and only then takes reads.
- **Caches:**
  - *Handoff read-through:* on a miss, the new owner reads from the old owner (still alive during a planned change) and backfills itself, before going to the database.
  - *Warm before cutover:* pre-load the hottest keys of the range.
  - *Stale-while-revalidate and request coalescing:* serve the last known value while one request refreshes it.
- **Add capacity gradually:** a vnode or a slot at a time, not a whole node's ranges at once.
- **Removal:** prefer a graceful drain to killing the node.

**Split-brain risk.** During a membership change, routing tables update on different clients at different times. For a moment, two nodes may both accept writes for the same range: the old owner, because some clients haven't heard the change, and the new owner.

- **Epoch or generation fencing.** Every ownership change bumps an epoch number. Writes carry the epoch the client believed, and the storage rejects writes with a stale epoch. An old owner that comes back after a GC pause can't overwrite newer data. This is the same idea as fencing tokens in distributed locks.
- **Quorum or lease ownership.** Either require W + R > N so that any read overlaps the latest write, or give the range owner a time-bound **lease** from a consensus system (ZooKeeper, etcd, or Raft inside the store) that it must hold to accept writes.
- **Hinted handoff** (Dynamo-style): if a replica is briefly unreachable, another node accepts the write with a "hint" and hands it over when the replica returns. This keeps availability without silently losing the write.

```mermaid
sequenceDiagram
    participant C as Coordinator (etcd/ZK)
    participant Old as Old owner (epoch 7)
    participant New as New owner
    participant S as Storage
    C->>New: Grant range R, epoch 8, lease
    New->>Old: Pull hot keys for R (warm-up)
    Old-->>New: Values
    New->>S: Write k=v, epoch 8
    S-->>New: OK (epoch 8 is newest)
    Old->>S: Late write k=v2, epoch 7 (after GC pause)
    S-->>Old: Rejected, stale epoch 7
```

### 7.10 Interviewer follow-ups to rehearse

- *"Why not just `hash % N`?"* Adding one node to 10 moves about 91% of keys, which means a cold-cache stampede or a full data reshuffle. A ring moves about 9%.
- *"What does consistent hashing not solve?"* Hot keys. It balances key counts, not request load. Then go to §7.7.
- *"Why vnodes?"* Even distribution, weighting for mixed hardware, and a failed node's load fanning out across many survivors. Follow with the slow-host caveat (§7.3).
- *"One key takes 60% of writes. What do you do?"* Give the ceiling number first, then the question "what kind of write is it?", then split / split the allowance / serialise, plus isolation (§7.7).
- *"Can't you just add replicas?"* Replicas multiply read capacity, not write capacity. Every write for a key still goes to its owner or replica set.
- *"How do you add a node without an outage?"* Warm up or stream first, take ranges over gradually, fence with epochs, and coalesce misses (§7.9).
- *"Does Redis Cluster use a ring?"* No. It uses 16,384 fixed hash slots, with the same goal.

### 7.11 Serialising through one owner, in practice: Kafka and the consumer's batch

**Is Kafka the usual choice for batching? Mostly, but be precise about what it does.** Kafka doesn't do the batching. **It gives you the single owner, plus a durable buffer the owner can batch from.**

**What Kafka provides:**
- **One writer per key.** If you partition by `account_id`, every event for that key goes to one partition. Within a consumer group, only one consumer reads that partition, so you get serialisation without any locks.
- **Natural batches.** Each `poll()` returns up to `max.poll.records` events, and a key that is hot on writes appears many times in one poll.
- **No lost writes on a crash.** In-memory buffering (§7.6, technique 1) loses whatever hasn't been flushed when the process dies. With Kafka, the events stay in the log, and the consumer re-reads from its last committed offset after a crash.

**The consumer still does the batching:**

```java
// one poll = many events; collapse per key, one DB transaction
var records = consumer.poll(Duration.ofMillis(50));
Map<String, List<LedgerEntry>> byAccount = group(records);
tx.run(() -> {
    byAccount.forEach((acct, entries) -> {
        ledger.insertAll(entries);                  // append, not UPDATE per event
        balances.applyDelta(acct, sum(entries));    // one update per account per batch
    });
    offsets.save(records.lastOffsets());            // offsets in the same transaction, so replay is safe
});
```

So 5,000 events a second for one account can become about 20 commits a second.

**The caveats an interviewer will probe:**
1. **The caller no longer gets an immediate answer.** "Reject if balance < amount" now happens after the event is queued. You either accept first and notify later (202 Accepted, then a callback or status poll), or do request-reply over Kafka, which adds latency. For a synchronous check on the user's path, Kafka is the wrong tool; use an in-memory owner (§7.12).
2. **Kafka doesn't raise the ceiling for one key.** It is still one partition and one consumer thread. Batching inside the consumer is what buys the headroom.
3. **Head-of-line blocking.** Other keys that hash to the hot partition queue behind it. Route the hot key to its own partition or topic, either with a custom partitioner or by sending known VIP merchants to a dedicated topic. That is the isolation step from §7.7.
4. **Redelivery means duplicates.** Make the writes idempotent: store the offset in the same transaction (as above), or deduplicate by event ID.

**Alternatives, and when each wins:**

| Option | When it's the better choice |
|---|---|
| **Kafka, Kinesis or Event Hubs, partitioned by key** | The default for distributed, multi-instance services where an asynchronous result is acceptable. It is the most widely used, for the reasons above. |
| **In-process single writer (LMAX Disruptor, a ring buffer)** | You need microsecond latency and a synchronous answer, for example a matching engine. Durability comes from a journal plus replicas. See §7.12. |
| **Actors (Akka/Pekko, Orleans grains)** | You want one in-memory owner per key with a synchronous request and response. The actor serialises and can batch its own persistence. |
| **Database group commit or batched JDBC** | The hot path is already one service writing to one database. You get cheaper fsyncs without adding new infrastructure. |
| **SQS FIFO with `MessageGroupId`** | You're on AWS and the volume is moderate. Ordering is per group, but batches are small (10 messages) and throughput is capped, so it's weaker for a really hot key. |

> ***One-line interview answer:*** *"Partition by key in Kafka to get a single writer, batch inside the consumer and append to a ledger, and commit offsets in the same transaction. If the caller needs a synchronous yes or no, use an in-memory owner such as an actor or Disruptor instead."*

### 7.12 The in-memory single owner: LMAX Disruptor

It comes from LMAX, a retail FX exchange in London, which open-sourced it around 2011. Martin Fowler's article "The LMAX Architecture" describes their matching engine handling about **6 million orders a second on a single Java thread**.

**How the architecture fits together:**

```mermaid
flowchart LR
    IN["Network input"] --> RB1["Input ring buffer"]
    RB1 --> J["Journaller: write event to disk"]
    RB1 --> R["Replicator: send to standby nodes"]
    RB1 --> U["Unmarshaller"]
    J --> BLP
    R --> BLP
    U --> BLP["Business logic: ONE thread,<br/>all state in memory"]
    BLP --> RB2["Output ring buffer"] --> OUT["Responses and market data"]
```

- The **business logic is one thread holding everything in memory**: order books and account balances. There are no locks, no database calls, and no I/O on the hot path. Each operation takes microseconds, so one thread handles millions a second.
- **Durability comes from the journal and the replicas, not from a database.** Before the logic thread processes an event, it has been written to disk and sent to the standby nodes in parallel. After a crash, a node reloads the last snapshot and replays the journal. That is event sourcing.
- **Why the ring buffer is fast:**
  - Entries are pre-allocated, so there is little garbage collection.
  - Each slot has a single writer, so no compare-and-swap contention.
  - Padding stops two threads' fields sharing a CPU cache line (false sharing).
  - **Batching is built in:** a consumer that falls behind processes all the available events in one go, so throughput rises under load instead of collapsing.

**Where you'll see it or its pattern:**

| Where | How |
|---|---|
| **Log4j2 async loggers** | Use the Disruptor internally. This is probably where most Java developers have used it without knowing. |
| **Exchanges and trading matching engines** | **One single-threaded engine per instrument.** The gateway routes every order for `AAPL` to the engine that owns `AAPL`. |
| **Aeron Cluster, Chronicle** | The same idea as a product: Raft-replicated log, then a single-threaded deterministic service. |
| **Redis** | The same principle: commands run on one thread, so `INCR` is atomic without locks. |
| **VoltDB** | One thread per partition, in memory, so no locking. |

**Disruptor compared with Kafka for the "one owner" pattern:**
- **Kafka** gives you *many* owners across machines (one per partition). It's durable and distributed, but the result is asynchronous and takes milliseconds.
- **The Disruptor** is *one* owner inside one process. Results are synchronous and take microseconds, but you build failover yourself (journal, replicas, a standby taking over).

> ***When to choose it:*** *when the business needs a synchronous answer in microseconds. You don't choose it for a typical microservice.*

### 7.13 Connecting it up: key-based routing across a real system

Consistent hashing isn't specific to NoSQL. It is one implementation of a broader idea: **route every request for a key to the component that owns that key.** That idea appears at almost every layer:

```mermaid
flowchart TD
    C[Client] --> CDN["CDN edge<br/>hash URL to an edge cache server"]
    CDN --> LB["Load balancer (Envoy, Nginx, HAProxy)<br/>ring hash for sticky routing to warm instances"]
    LB --> GW["API gateway"]
    GW --> RL["Rate limiter: Redis Cluster<br/>CRC16(apiKey) % 16384 slots"]
    GW --> SVC["Order service (stateless)"]
    SVC --> K["Kafka<br/>hash(merchantId) % partitions"]
    K --> CON["Consumer: single owner per partition,<br/>batches and appends to ledger"]
    CON --> DB["Cassandra / DynamoDB / Cosmos<br/>partition key on a token ring or hash partitions"]
    SVC --> CACHE["Memcached / Redis<br/>client-side ketama or cluster slots"]
```

| Layer | Mechanism | What breaks if you get it wrong |
|---|---|---|
| **CDN and web caches** | Consistent hashing was invented for this: the Karger et al. paper of 1997, which became Akamai. | Every URL is cached on every edge server, wasting memory, or a membership change wipes the cache. |
| **Load balancer** | Envoy `ring_hash` and `maglev`, Nginx `hash $key consistent`, HAProxy `hash-type consistent`. Routes a user or tenant to the instance holding its warm local state. | A scale-out reshuffles every user, so local caches go cold. |
| **Bounded-load variant** | "Consistent hashing with bounded loads" (Google research). HAProxy has `hash-balance-factor`, and Vimeo used it for video caches. A key goes to the next node if its owner is above, say, 125% of the average. | A hot key overloads its owner. This is the load-balancer answer to "the ring balances keys, not load" (§7.2). |
| **Cache client** | Memcached: the client hashes with ketama, and servers know nothing. Redis Cluster: the client caches the slot-to-node map and follows `MOVED` and `ASK` redirects during resharding. | A plain `% N` client turns a cache-node change into a database stampede. |
| **Datastore** | Cassandra and Dynamo use a token ring with vnodes. DynamoDB and Cosmos use managed hash partitions that split automatically. | A poor partition key (a date, a status) creates a hot partition and throttling. |
| **Messaging** | Kafka uses `hash % partitions`, not a ring. Hashing by key buys per-key order, and that is why you don't change the partition count casually. | Adding partitions remaps keys, so an entity's old and new events land in different partitions and can be processed out of order. |
| **Stateful services** | Chat or WebSocket servers (user to connection server), Orleans grains on a hash ring, Akka Cluster Sharding, matching engines by symbol. Discord's Elixir services route guilds this way using their `ex_hash_ring` library. | Two servers both think they own a user, so duplicate or lost messages. This is where §7.9's fencing applies. |
| **Relational sharding** | Usually not a ring. Vitess and Citus use **many logical shards mapped to fewer physical nodes**, or a lookup directory. | A shard count chosen too small forces a painful re-split later. |

> ***The pattern worth naming in an interview:*** *in production, the plain ring is less common than **fixed logical partitions mapped to physical nodes**. That covers Redis's 16,384 slots, Kafka partitions, Elasticsearch primary shards, and Vitess and Citus shards. You hash a key to a stable logical partition and move whole partitions between machines. You get the same bounded movement as a ring, with simpler operations, and the partition count is the one decision that's hard to change later.*

**How it ties together, using a flash sale:**
1. The gateway rate-limits by API key, with counters spread across Redis slots.
2. The order service publishes to Kafka keyed by `merchantId`, so the hot merchant gets a single owner (§7.11).
3. The consumer batches and appends ledger entries.
4. Inventory buckets live in Cassandra or DynamoDB partitions, using split allowances (§7.7).
5. If this were an exchange instead, step 3 would be a Disruptor engine per symbol, which answers synchronously in microseconds (§7.12).

At every step, a key decides which component owns the work. Consistent hashing, hash slots and partitions are just different ways of making that decision.
