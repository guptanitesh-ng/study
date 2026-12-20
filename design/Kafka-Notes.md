# Kafka Notes: Building the Mental Model from JMS/MQ

Started: December 19, 2026. Written one module at a time, so later modules are listed but not yet written.

**Context that shapes this file:** 20+ years of hands-on IBM MQ, RabbitMQ and ActiveMQ, but no production Kafka. The goal is to reason about Kafka as confidently as about JMS brokers: explain it, design with it, debug it, and push back when it's the wrong tool. Every module therefore follows the same pattern: **why the mechanism exists → how it works → how it behaves under failure → the production symptom → the interviewer's follow-up**, and ends with an **MQ lens** table that ties it back to what you already know.

Related: [Message Middleware](Message-Middleware-Notes.md) is the comparison note. It holds the JMS → Kafka concept bridge (§3 of [Message Middleware](Message-Middleware-Notes.md)), [one order traced through Kafka](Message-Middleware-Notes.md#one-order-through-kafka) (partitions, groups, ISR, `acks`, Schema Registry), the [classic interview questions](Message-Middleware-Notes.md#classic-messaging-interview-questions) and the [staff-level design cases](Message-Middleware-Notes.md#staff-and-principal-design-cases). This file goes deeper into Kafka itself and doesn't repeat those.

## Roadmap

| # | Module | Status |
|---|---|---|
| 1 | [Why Kafka is a log, and why it's fast](#module-1-why-kafka-is-a-log-and-why-its-fast) | ✅ Written |
| 2 | Producer internals: batching, partitioning, retries and ordering | Planned |
| 3 | Consumer internals: the poll loop, rebalancing and lag | Planned |
| 4 | Delivery patterns: outbox, CDC, idempotent consumers, retry topics and DLQs | Planned |
| 5 | Spring Kafka, mapped to MDB and JMS listener-container behavior | Planned |
| 6 | Operations and triage: KRaft, replication settings, lag and a symptom table | Planned |
| 7 | Managed Kafka and alternatives: Event Hubs, Confluent, MSK, RabbitMQ Streams, share groups | Planned |
| 8 | When not to use Kafka | Planned |
| 9 | Interview scenario bank | Planned |

**Hands-on (kept small):** Lab A, a single broker driven only from the CLI (~45 min), follows Module 3. Lab B, Spring Kafka in an existing Spring Boot app with retries and a DLQ (~1.5 hr), follows Module 5. A multi-broker failover lab is deliberately skipped; the replication behavior is covered on paper.

**Running example:** the same `order-events` topic used in the middleware notes. An order service publishes `OrderPlaced`, `OrderPaid` and `OrderShipped`, keyed by `orderId`; inventory, billing and analytics each read it as a separate consumer group.

---

## Module 1: Why Kafka is a log, and why it's fast

### 1.1 The one idea everything else follows from

A JMS queue is a **to-do list owned by the broker**. The broker tracks the state of every message (ready, delivered, acknowledged, redelivery count) and deletes it once it's acknowledged. A Kafka topic partition is an **append-only file**. The broker appends records and serves byte ranges; it doesn't track which consumer has processed which record. Each consumer group tracks a single number per partition: the next offset it will read.

```mermaid
flowchart LR
    subgraph MQ["JMS queue: broker owns per-message state"]
        direction TB
        Q1["msg A: delivered to worker 1, unacked"]
        Q2["msg B: ready"]
        Q3["msg C: redelivered 2x"]
        Q4["msg D: acked, deleted"]
    end
    subgraph K["Kafka partition: broker owns an append-only file"]
        direction LR
        O0["offset 0"] --> O1["offset 1"] --> O2["offset 2"] --> O3["offset 3"] --> O4["offset 4 ... next append"]
    end
    G1["billing group:<br/>next offset = 4"] -.-> O4
    G2["analytics group:<br/>next offset = 1"] -.-> O1
```

That single design choice explains most of Kafka's behavior:

| Because the broker only appends and serves byte ranges… | Consequence you'll be asked about |
|---|---|
| Reading doesn't delete anything | Many independent groups can read the same data; replay means moving an offset back |
| There's no per-message delivery state | No broker-side redelivery count, selectors, per-message priority or per-message TTL |
| Progress is one number per partition per group | A failed record can't simply be "left unacknowledged" while later ones are acknowledged (see the failure walkthrough in §3 of [Message Middleware](Message-Middleware-Notes.md)) |
| Order exists only inside one file | Ordering is per partition, never across a whole topic |
| One partition is read by one member of a group at a time | Consumer parallelism within a group is capped by partition count |

**Worked example — the cost of fan-out.** 1 million order events, read by 3 departments.
- **MQ topic with 3 durable subscriptions:** the broker holds and tracks up to 3 million pending deliveries (implementations share storage differently, but each subscription has its own per-message state), and each one is acknowledged and removed separately.
- **Kafka:** the broker stores 1 million records once. The three groups' entire state is 3 offsets per partition. Adding a fourth department adds a few more numbers, not another million deliveries.

### 1.2 What a partition looks like on disk

A partition is a directory of **segment** files. Only the newest, the **active segment**, receives appends.

```text
/var/kafka-logs/order-events-0/          <- partition 0 of topic order-events
  00000000000000000000.log        segment: records with offsets 0 .. 41,999       (closed)
  00000000000000000000.index      sparse map: offset -> byte position in .log
  00000000000000000000.timeindex  sparse map: timestamp -> offset
  00000000000000042000.log        segment: offsets 42,000 .. 83,999               (closed)
  00000000000000042000.index
  00000000000000042000.timeindex
  00000000000000084000.log        ACTIVE segment: offset 84,000 onwards, still being appended
  00000000000000084000.index
  00000000000000084000.timeindex
```

- **The file name is the segment's first offset.** To find offset 50,000, Kafka picks the segment named 42,000 (the largest base offset ≤ 50,000), looks up the nearest entry in its sparse `.index`, then scans forward a short distance in the `.log`. No database-style per-message index is needed.
- **`.timeindex` is what makes "replay from yesterday 10:00" possible.** An offset reset to a timestamp uses it to find the first offset at or after that time.
- **A segment rolls** (closes, and a new active segment starts) when it reaches `segment.bytes` (default 1 GiB) or ages past `segment.ms` (default 7 days).
- **Records are stored in batches.** The producer sends a batch of records, often compressed; the broker validates it and generally writes it as a batch. Module 2 covers how the producer forms batches.

### 1.3 Why it's fast: four design choices

```mermaid
flowchart LR
    P["Producer:<br/>batches + compresses"] -->|"one request,<br/>many records"| B["Broker:<br/>append to active segment"]
    B -->|"write()"| PC[("OS page cache")]
    PC -.->|"flushed to disk later<br/>by the OS"| D[("Disk: sequential writes")]
    PC -->|"sendfile(): page cache to socket,<br/>no copy into the JVM"| C["Consumer:<br/>fetches a byte range, decompresses"]
```

1. **Sequential I/O.** Appends go to the end of one file, and consumers that are keeping up read near the end. Sequential disk access is far faster than random access, on spinning disks and SSDs alike.
2. **The OS page cache instead of a JVM cache.** Kafka doesn't keep its own message cache on the heap. Recently written data sits in the operating system's page cache, so a consumer that is close behind the producer is usually served from memory without touching disk, and the broker's JVM heap stays small, so garbage-collection pauses stay small.
3. **Zero-copy reads.** For plaintext connections, Kafka uses `FileChannel.transferTo`, which maps to the Linux `sendfile()` system call: bytes move from the page cache to the network socket without being copied into the JVM. This works because the broker sends the stored bytes unchanged.
4. **Batching and end-to-end compression.** The producer compresses a whole batch (for example with `lz4` or `zstd`). The broker stores it compressed, and the consumer decompresses it. Compression ratios are better across many similar JSON records than one at a time, and one network request and one disk write carry hundreds of records.

And the fifth, often forgotten, reason: **the broker does very little per message.** There's no per-message acknowledgment bookkeeping, no selector evaluation, no priority reordering and no redelivery tracking. That work either disappears or moves to the client.

**Where those advantages disappear — each one is a real interview follow-up:**

| Situation | What breaks | Symptom |
|---|---|---|
| TLS between clients and brokers | Bytes must be encrypted in user space, so the classic zero-copy path is lost | Higher broker CPU and lower throughput after enabling TLS; still usually the right trade-off |
| A consumer reading old data (catch-up or replay) | The data is no longer in the page cache, so reads hit disk and evict hot data | Live consumers on the same broker get slower while a backfill runs |
| Many partitions per broker | Many active segments mean writes are spread across many files, plus more open files and more metadata | Throughput and recovery time degrade well before disk or network limits |
| Tiny batches (producer sends each record immediately) | Per-request overhead dominates and compression barely helps | High request rate, low throughput (tuning in Module 2) |
| Broker version conversion for old clients | The broker must rewrite batches into an older format, losing zero-copy | High broker CPU with one specific old client |

**Durability isn't fsync.** By default Kafka doesn't force each write to disk before acknowledging it; the record is in the page cache. Durability comes from **replication**: with `acks=all` the record is in the memory of every in-sync replica, so losing it needs all of them to fail before the OS flushes it. That's why replication factor and `min.insync.replicas` ([covered in the middleware notes](Message-Middleware-Notes.md#zoom-in-what-exactly-survived-the-write)) matter more for Kafka than flush settings do. IBM MQ persistent messages, by contrast, are typically forced to the recovery log before the commit completes. Both are durable by design; they get there differently.

### 1.4 Retention: how data leaves a log

Because reading doesn't delete anything, something else must. Each topic has a `cleanup.policy`: `delete`, `compact`, or both.

**Time- or size-based deletion (`cleanup.policy=delete`):**
- `retention.ms` (default 7 days) and/or `retention.bytes` (per partition, unlimited by default).
- Deletion works on **whole closed segments**. A segment is deleted only when its *newest* record is older than the retention time. The active segment is never deleted.
- The partition's **log start offset** moves forward as segments are deleted. Offsets are never renumbered.

```text
retention.ms = 7 days, segment.ms = 7 days, low traffic

day 0          day 7            day 14
|-- segment 1 --|-- segment 2 ---|
                ^ segment 1 rolls only now (it's 7 days old)
                                 ^ segment 1 is deleted only when its NEWEST record is 7 days old
Oldest surviving record can be ~14 days old, not 7.
```

**Practical consequences:**
- Retention is a **minimum, not an exact deadline**. Don't promise "data is gone after 7 days" for compliance on a low-traffic topic without also setting `segment.ms`.
- Lowering `retention.ms` doesn't immediately free disk: segments must roll and the cleanup check (every few minutes) must run.
- Disk usage depends on **write rate × retention**, not on whether consumers have read the data. A queue's depth shrinks as consumers catch up; a Kafka topic's size doesn't.

**A consumer that falls behind retention.** The analytics group was stopped for 9 days; the topic keeps 7. Its committed offset now points before the log start offset. Kafka returns an "offset out of range" condition and the consumer applies `auto.offset.reset`:
- `latest` (the client default): jump to the end. **9 days of events are silently skipped.**
- `earliest`: start from the oldest retained record. Two days are still lost, but at least the gap is bounded and visible in metrics.
- `none`: throw an error, so a human decides.

Related trap: committed offsets for a group that has had no members are themselves deleted after `offsets.retention.minutes` (default 7 days). A batch job that runs every 10 days can find **no committed offset at all**, and `auto.offset.reset` decides where it starts.

### 1.5 Compaction: a log that keeps the latest value per key

With `cleanup.policy=compact`, a background **log cleaner** keeps at least the latest record for each key and removes older records with the same key. Offsets are preserved, so a compacted log has gaps.

```text
Before compaction (key: value), offsets 0..7
0: C1: {tier: silver}
1: C2: {tier: gold}
2: C1: {tier: gold}
3: C3: {tier: bronze}
4: C2: null              <- tombstone: "C2 is deleted"
5: C1: {tier: platinum}
6: C4: {tier: silver}
7: C3: {tier: silver}    <- in the ACTIVE segment, never compacted yet

After the cleaner runs (offsets 0..6 are in closed segments, 7 is in the active one)
3: C3: {tier: bronze}    <- kept: the cleaner can't see offset 7 yet
4: C2: null              <- kept for delete.retention.ms, then removed
5: C1: {tier: platinum}
6: C4: {tier: silver}
7: C3: {tier: silver}
Offsets 0, 1, 2 are gone. A consumer reading from the start sees 3, 4, 5, 6, 7.
```

How to read that: offsets 0, 1 and 2 are removed because later records exist for C1 and C2. Offset 3 survives because the cleaner only works on closed segments, so it doesn't yet know about offset 7; once that segment closes and is cleaned, offset 3 goes too. The tombstone at offset 4 is kept for `delete.retention.ms` (default 24 hours) so consumers can see the delete, and then removed too.

**What compaction is for:** current-state feeds, such as customer profile, product price or account settings, where a new consumer must be able to rebuild the latest state of every key by reading from the beginning. Kafka itself uses compaction for `__consumer_offsets` and for Kafka Streams state-store changelogs.

**What compaction does not guarantee — common interview traps:**
- **It doesn't guarantee one record per key at any moment.** The active segment is never compacted, and the cleaner runs only when enough of the log is "dirty" (`min.cleanable.dirty.ratio`). Consumers must handle several values for the same key.
- **It's not a history.** "What was this product's price last Tuesday?" can't be answered from a compacted topic. Keep a separate `delete`-policy topic or a database for history (see [design case 2](Message-Middleware-Notes.md#2-can-we-rebuild-after-compaction-what-about-yesterdays-price)).
- **A slow consumer can miss deletes.** If a consumer is offline longer than `delete.retention.ms`, the tombstone may be gone when it returns. It never learns C2 was deleted, so a deleted customer "reappears" in its local copy. Size `delete.retention.ms` against the longest realistic consumer outage.
- **Keys are mandatory.** Records without a key are rejected on a compacted topic.
- **`compact,delete` together** keeps the latest value per key *and* drops everything older than the retention time, for state that only matters while it's recent.

### 1.6 Why Kafka isn't automatically the better broker

The same design that makes Kafka fast pushes work onto clients and operators:

| Kafka trade-off | What you lose compared with a JMS broker |
|---|---|
| No per-message state | No broker redelivery count, no automatic DLQ after *n* attempts; retries and DLQs are application or framework patterns (Module 4) |
| Ordering and parallelism tied to partitions | One slow or poison record blocks every later record in its partition (head-of-line blocking). You can't simply add consumers beyond the partition count |
| Partition count is hard to change safely | Adding partitions changes which partition a key maps to, breaking per-key ordering for keys in flight (Module 2) |
| Retention isn't driven by consumption | Disk is sized for write rate × retention, whether or not anyone reads the data |
| No selectors, priority or per-message TTL | Filtering happens in consumers; priority needs separate topics and capacity |
| More moving parts per consumer | Offset management, rebalancing and idempotency are the client's problem (Modules 3–5) |

A good one-line answer to "why not always Kafka?": *Kafka makes the broker simple and fast by making consumers responsible for progress and failure handling. When the workload needs per-message workflow (retries, priorities, selective consumption, request–reply) more than it needs throughput, retention and replay, a queue broker does that work for you.*

### 1.7 Production symptoms to recognize

| Symptom | Likely cause | What to check or change |
|---|---|---|
| Disk usage didn't drop after lowering `retention.ms` | Active segment not rolled yet, or the cleanup check hasn't run | `segment.ms`, `segment.bytes`, and when the newest record in the oldest segment was written |
| Data older than retention is still readable | Deletion is per closed segment, based on its newest record | Expected; set `segment.ms` if you need a tighter bound |
| A restarted consumer silently skipped days of events | Committed offset fell behind the log start offset (or expired), and `auto.offset.reset=latest` | Lag alerts before retention is reached; `earliest` or `none` for important consumers |
| A compacted topic still has several values per key | Active segment and dirty ratio | Expected; consumers must treat the latest one as current |
| A deleted entity reappears in a downstream cache | Consumer offline longer than `delete.retention.ms`, so it missed the tombstone | Increase `delete.retention.ms`, or rebuild the cache from the start of the topic |
| Live consumers slow down during a replay | Backfill reads from disk and evicts hot data from the page cache | Throttle the backfill, run it off-peak, or use a separate cluster/tiered storage |
| Broker CPU jumped after enabling TLS | Zero-copy path lost, encryption cost | Expected; size brokers for it |

### 1.8 MQ lens

| You know from JMS/MQ | Kafka equivalent | The difference that matters |
|---|---|---|
| Queue depth falls as consumers acknowledge | Topic size depends on retention, not consumption | Monitor **consumer lag** (end offset − committed offset), not topic size, to see who's behind |
| Message expiry (`JMSExpiration`) per message | `retention.ms` per topic | No per-message TTL; old records leave in whole segments |
| Broker deletes on acknowledgment | Consumer commits an offset; data stays | Replay is possible, and so is forgetting to commit |
| Redelivery count and backout queue (IBM MQ `BOTHRESH`/`BOQNAME`) | None at broker level | Retries and DLQs are built by the client or framework |
| Broker memory limits and producer flow control when queues get deep | A deep backlog is normal; it's just older offsets | Deep MQ backlogs can stress a broker; for Kafka the risk is consumers falling behind retention |
| Last-value or retained publication (e.g. IBM MQ retained publications, RabbitMQ last-value-cache plugin) | Compacted topic | Compaction keeps the latest value for *every* key, not just one per topic, and is eventual |
| Recovery log forced on commit | Page cache plus replication | Durability comes from copies on several brokers, not a per-write disk flush |

### 1.9 Interviewer follow-ups

**"Why can Kafka handle such high throughput?"** Sequential appends, serving reads from the OS page cache, zero-copy transfer to the socket, batched and compressed records, and very little per-message work on the broker. Then add the honest qualifier: TLS, catch-up reads, tiny batches and too many partitions each remove part of that advantage.

**"If Kafka keeps everything, how do you stop the disk filling up?"** Retention by time or size, applied to whole closed segments, or compaction by key. Size disks for write rate × retention × replication factor, plus headroom; consumers reading data doesn't free anything.

**"A consumer was down for a long weekend and lost data. How?"** Its committed offset fell behind the log start offset, or the group's committed offsets expired, and `auto.offset.reset=latest` jumped it to the end. Prevent it with lag alerting tied to retention and a deliberate reset policy for that consumer.

**"Can a compacted topic replace a database table?"** It can be the **source** from which a consumer rebuilds current state, and Kafka Streams uses it that way. It isn't queryable by key, it can temporarily hold several values per key, and it has no history. Most systems materialize it into a database or state store for reads.

**"Is Kafka durable if it doesn't fsync?"** Yes, through replication: with `acks=all` and `min.insync.replicas` of 2 or more, an acknowledged record exists on several brokers. A single broker with replication factor 1 is not durable against power loss, which is a common mistake in development setups that leaks into production.

### 1.10 Recall drill

Without looking, draw one partition directory with three segments and two consumer groups' offsets. Then predict what happens in each case:
1. Retention is 3 days, `segment.ms` is 7 days, and traffic is low. How old can the oldest record be?
2. Analytics was stopped for 10 days with `auto.offset.reset=latest`. Where does it resume, and what was lost?
3. A customer is deleted with a tombstone, and a cache consumer is offline for 3 days with default `delete.retention.ms`. What does the cache show afterwards?
4. A backfill job reads 30 days of history from the same brokers at peak time. What do live consumers notice, and why?
5. Why does adding a fourth consumer group cost almost nothing on the broker, when adding a fourth durable subscription in MQ doesn't?

Answers: (1) up to roughly 7 days plus the time for the segment to age out, because deletion waits for the whole segment; (2) at the end of the log, skipping everything written while it was down; (3) the deleted customer, because the tombstone was removed after 24 hours; (4) higher latency, because disk reads evict hot data from the page cache; (5) a Kafka group adds one offset per partition, while an MQ subscription adds per-message delivery state.
