# System Design Prep: Navigation Index

## When you hear this requirement…

### Caching: who loads a miss, and when is a write durable?

**“Thousands of shoppers open the same product page; a slightly stale description is fine.”** Start with **cache-aside**: on a miss the catalog service reads the database and fills the cache. Hits spare the DB; the first reader pays for the miss, and concurrent misses can all hit the DB. Choose **read-through** if a cache loader should own that logic instead. Neither choice guarantees freshness: checkout should validate the price against the authoritative price or an agreed quote, not trust the browse cache. [Stale-entry scenario, §7.3](../data/Caching-Notes.md#73-a-cache-entry-still-shows-old-data-minutes-after-an-update-what-do-you-check-first)

**“A seller sees ‘price saved’ only after the database accepts it.”** A DB-first write followed by cache invalidation fits; readers can still see the old cached price during invalidation. If the cache owns writes, **write-through** waits for persistence, so DB latency is on the write path. **Write-behind** acknowledges before the DB write: use it only if lag is acceptable and pending writes can survive failure or be lost within the agreed guarantee. [Cache patterns, §5](../data/Caching-Notes.md#5-eviction-policies-and-cache-patterns)

### Storage, messaging, correctness and recovery

- **“Search was down overnight.”** A durable MQ subscription can catch up on pending updates; that alone doesn't require Kafka. Change the requirement to *reprocess last week's already-acknowledged updates after an indexing bug*, and a retained log with an independent replay cursor is a better fit. Retention costs storage, and the retained events must contain enough data to rebuild. [Search rebuild after compaction](Message-Middleware-Notes.md#2-can-we-rebuild-after-compaction-what-about-yesterdays-price)
- **“Two shoppers both see the last item.”** An atomic DB update that decrements stock **only if stock is still positive** lets just one claim it; a cached availability check cannot. The inventory row becomes a contention point. If payment runs in another service, a local update can't make both steps atomic: reserve the item, then confirm or release it when payment resolves. [Cross-service consistency, §5](Microservices-Toolkit-Notes.md#5-data--consistency-across-services)
- **“Checkout timed out after sending the payment request.”** A timeout means *outcome unknown*, not *payment failed*. Retry a transient failure within a deadline using the **same idempotency key** if the provider honors it. Without deduplication, look up or reconcile the original payment rather than risk a second charge. A circuit breaker limits calls during a sustained outage; it can't tell you whether the first charge succeeded. [Resilience patterns, §3](Microservices-Toolkit-Notes.md#3-resilience-patterns)

For a cold rep, change just one promise (clock minute → rolling minute, pending delivery → historical replay). Explain which part of your design must change and which can stay. Record the decision you missed in the [practice log](System-Design-Practice-Log.md), not a copy of the whole answer.