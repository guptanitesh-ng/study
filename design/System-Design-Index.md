# System Design Prep: Navigation Index

Use the decision guide when you recognize the problem but can't recall the pattern. If you already know the topic name, skip to the lookup table below.

## When you hear this requirement…

Walk one catalog request from browsing to checkout. Read just the **bold prompt**, then answer aloud: “I'd choose ___ because ___. I give up ___. I'd switch if ___.”

### Traffic: what does “100 requests per minute” promise?

**“Spread catalog traffic across healthy replicas, but don't let one customer use the entire quota.”** A load balancer solves the first problem; a gateway that identifies the customer and enforces a quota solves the second. One product can do both. If the quota is global, independent counters on each gateway replica are not enough: an atomic check against shared state enforces one limit but adds a dependency to every request. [Worked rate limiter](System-Design-Notes.md#52-design-a-rate-limiter)

| What the caller or downstream service needs | Choice and trade-off |
|---|---|
| At most 100 in each **clock minute** | **Fixed-window counter:** one counter per customer for the minute. Cheap, but 100 at 12:00:59 and 100 at 12:01:00 both pass. |
| At most 100 in **any preceding 60 seconds** | **Sliding-window log:** expire old timestamps and count admitted requests. Exact, but stores a timestamp per admission in the window. If approximation is fine, a **sliding-window counter** weights the previous bucket instead of storing individual timestamps. |
| Short bursts are fine; sustained traffic must be capped | **Token bucket:** idle time earns tokens up to a cap; each admission spends one. Bucket capacity sets the burst, refill rate sets the long-run rate. This does **not** promise a strict rolling cap. |
| The indexer needs a **steady output rate**, even after an idle period | **Leaky-bucket shaping:** queue arrivals and release work at a fixed pace. Unlike a token bucket it doesn't release a saved-up burst, but callers must tolerate waiting or rejection when the queue fills. |

### Caching: who loads a miss, and when is a write durable?

**“Thousands of shoppers open the same product page; a slightly stale description is fine.”** Start with **cache-aside**: on a miss the catalog service reads the database and fills the cache. Hits spare the DB; the first reader pays for the miss, and concurrent misses can all hit the DB. Choose **read-through** if a cache loader should own that logic instead. Neither choice guarantees freshness: checkout should validate the price against the authoritative price or an agreed quote, not trust the browse cache. [Stale-entry scenario, §7.3](../data/Caching-Notes.md#73-a-cache-entry-still-shows-old-data-minutes-after-an-update-what-do-you-check-first)

**“A seller sees ‘price saved’ only after the database accepts it.”** A DB-first write followed by cache invalidation fits; readers can still see the old cached price during invalidation. If the cache owns writes, **write-through** waits for persistence, so DB latency is on the write path. **Write-behind** acknowledges before the DB write: use it only if lag is acceptable and pending writes can survive failure or be lost within the agreed guarantee. [Cache patterns, §5](../data/Caching-Notes.md#5-eviction-policies-and-cache-patterns)

### Storage, messaging, correctness and recovery

- **“Sellers usually query their own listings.”** Partitioning by seller keeps those queries together. If one giant seller saturates a partition, split that seller across buckets; writes spread out, but listing all their products now reads multiple buckets. [Partition-key decisions, §2](../data/Cosmos-DB-Notes.md)
- **“Search was down overnight.”** A durable MQ subscription can catch up on pending updates; that alone doesn't require Kafka. Change the requirement to *reprocess last week's already-acknowledged updates after an indexing bug*, and a retained log with an independent replay cursor is a better fit. Retention costs storage, and the retained events must contain enough data to rebuild. [Search rebuild after compaction](Message-Middleware-Notes.md#2-can-we-rebuild-after-compaction-what-about-yesterdays-price)
- **“Two shoppers both see the last item.”** An atomic DB update that decrements stock **only if stock is still positive** lets just one claim it; a cached availability check cannot. The inventory row becomes a contention point. If payment runs in another service, a local update can't make both steps atomic: reserve the item, then confirm or release it when payment resolves. [Cross-service consistency, §5](Microservices-Toolkit-Notes.md#5-data--consistency-across-services)
- **“Checkout timed out after sending the payment request.”** A timeout means *outcome unknown*, not *payment failed*. Retry a transient failure within a deadline using the **same idempotency key** if the provider honors it. Without deduplication, look up or reconcile the original payment rather than risk a second charge. A circuit breaker limits calls during a sustained outage; it can't tell you whether the first charge succeeded. [Resilience patterns, §3](Microservices-Toolkit-Notes.md#3-resilience-patterns)

For a cold rep, change just one promise (clock minute → rolling minute, pending delivery → historical replay). Explain which part of your design must change and which can stay. Record the decision you missed in the [practice log](System-Design-Practice-Log.md), not a copy of the whole answer.

## How the four files relate

```mermaid
graph TD
    A["Design-Patterns-Principles<br/>(micro-level: inside one class/service)"] --> B["Architecture<br/>(macro-level: which style for the whole system)"]
    B --> C["Microservices-Toolkit<br/>(deep-dive once microservices is chosen)"]
    B --> D["System-Design<br/>(the interview process + worked problems)"]
    C --> D
    A --> D
```

- **Design-Patterns-Principles** = the vocabulary you apply *inside* a service (SOLID, GoF patterns, CQRS, Event Sourcing, idempotency).
- **Architecture** = the decision layer above that: which architecture *style* fits this system, and the CAP/PACELC trade-offs that constrain every choice below it.
- **Microservices-Toolkit** = the deep-dive reference *once* "microservices" is the chosen style — decomposition, resilience, scalability, data, deployment, observability, testing.
- **System-Design** = the thing you actually perform in the interview: the 5-step process, capacity math, and worked problems that pull from all three of the above.

## "If asked about X, go to..." lookup table

| If the interviewer asks about... | Go to | Section |
|---|---|---|
| SOLID principles, a specific GoF pattern | Design-Patterns-Principles | §§ 1, 4–6 |
| Inheritance vs. composition, why a design broke LSP | Design-Patterns-Principles | §§ 1, 7 |
| CQRS, Event Sourcing | Design-Patterns-Principles | §§ 8–9 |
| Idempotency, at-least-once delivery, event ordering | Design-Patterns-Principles | § 10 |
| CAP theorem, PACELC, consistency vs. availability trade-off | Architecture | § CAP/PACELC |
| Which architecture style fits this system (layered/modular monolith/microservices/event-driven) | Architecture | § 1 |
| Modular monolith internals, "don't share tables" | Architecture | § 4 |
| gRPC vs. REST | Architecture | gRPC vs. REST section |
| Should this even *be* microservices (YAGNI argument) | Microservices-Toolkit | § 1 |
| Service boundaries, DDD (bounded context, aggregate), Strangler Fig | Microservices-Toolkit | § 1 |
| Sync vs. async communication, API Gateway trade-offs | Microservices-Toolkit | § 2 |
| Circuit breaker, retries, bulkhead, timeout patterns | Microservices-Toolkit | Resilience Patterns section |
| Horizontal scaling patterns, load shedding | Microservices-Toolkit | Scalability Patterns section |
| Distributed transactions, Saga, data consistency across services | Microservices-Toolkit | Data & Consistency section |
| Deployment strategies (blue-green, canary), service mesh | Microservices-Toolkit | Deployment & Operational Concerns |
| Distributed tracing, observability across services | Microservices-Toolkit | Observability section |
| Testing strategy for microservices (contract tests, etc.) | Microservices-Toolkit | Testing section |
| "Walk me through your interview process/framework" | System-Design | § 1 |
| Back-of-envelope capacity estimation | System-Design | § 3 |
| URL shortener, rate limiter, chat system, news feed worked examples | System-Design | § 5 |
| Caching strategy mechanics (cache-aside, write-through, eviction) | [Caching-Notes.md](../data/Caching-Notes.md) | whole file |
| Who picks the healthy replica: the load balancer, gateway or Kubernetes Service? | [Cloud Fundamentals](Cloud-Fundamentals-Notes.md) | Application Gateway and AKS ingress examples |
| Where should login state live, and what happens to a token after logout? | [Application Security](Security-Notes.md#9-focused-study-plan-security-decisions-and-defenses) | § 9 scenarios; [Spring Security](../spring/Spring-Security-Notes.md) for implementation |
| Message broker specifics (Kafka vs. RabbitMQ) | [Message-Middleware-Notes.md](Message-Middleware-Notes.md) | whole file |
| Search/relevance ranking at scale | [Elasticsearch-Notes.md](../data/Elasticsearch-Notes.md) | whole file |
| NoSQL partition-key design, consistency tuning | [Cosmos-DB-Notes.md](../data/Cosmos-DB-Notes.md) | whole file |

## Suggested study order

1. Design-Patterns-Principles (foundation vocabulary).
2. Architecture (macro decision layer — builds on #1).
3. Microservices-Toolkit (deep-dive, read once decomposition/resilience/scalability concepts from Architecture are solid).
4. System-Design (process + worked problems — the integration/practice layer; revisit after #1-3 are comfortable, and keep re-practicing the worked problems out loud).
5. [System-Design-Practice-Log.md](System-Design-Practice-Log.md) — switch from reading to logged, timed reps here; this is the ongoing step, not a one-time read.
