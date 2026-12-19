# Message Middleware: JMS, MDBs and the Kafka Gap

Reviewed: November 19, 2026. Source: personal JMS/MDB notes covering message anatomy, acknowledgment/transaction modes, persistent/durable semantics, request-reply, JMS 2.0 features, message selectors, and ActiveMQ virtual topics vs. composite destinations.

**Context that shapes this file:** 20+ years hands-on with ActiveMQ, RabbitMQ, and IBM MQ — mostly through legacy EJB MDBs — but no production Kafka experience, which is now the de-facto expectation in interviews. This is explainable, not disqualifying: Kafka adoption accelerated well after the EJB/MQ-heavy era most JMS experience comes from. The content below is deliberately organized as a **bridge** — JMS/MQ concept first (where the existing depth already is), Kafka equivalent second, and the real difference that trips people up third. That structure is also the one to use in the interview itself: lead with depth, map it forward, don't fake Kafka production history.

Related: [Kafka Notes](Kafka-Notes.md) (Kafka in depth, one module at a time, building on this note's bridge), [Spring Boot](../spring/Spring-Boot-Notes.md) (where `@JmsListener`/`@KafkaListener` fit), [REST + MVC](../spring/Spring-REST-MVC-Notes.md#request-reply) (sync alternatives to request-reply messaging).

**Interview study path:** Start with the [classic questions](#classic-messaging-interview-questions), draw the [journey of one order](#one-order-through-kafka), then rehearse the [staff/principal design cases](#staff-and-principal-design-cases). Sections 1–6 are the reference for JMS semantics and broker comparisons.

## 1. JMS and MDB fundamentals — mechanics behind the interview answer

### 1.1 Message anatomy and grouping

**Scenario: "Why did we process the same payment twice?"** A JMS message has **headers** such as `JMSMessageID`, `JMSCorrelationID`, `JMSReplyTo`, `JMSDeliveryMode`, `JMSExpiration`, `JMSPriority` and `JMSRedelivered`; application **properties** can carry routing metadata; the **body** holds the payload. `JMSRedelivered=true` suggests possible earlier delivery, not proof of where or why it failed. Inspect the business idempotency key, logs and `JMSXDeliveryCount` too: a consumer might have committed a database update and crashed before acknowledgment.

Bodies include `TextMessage`, `BytesMessage`, `MapMessage`, `StreamMessage` and `ObjectMessage`. **Why avoid `ObjectMessage` across independently deployed services?** Java serialization couples both ends to compatible classes and object graphs; an agreed text or binary schema is often easier to evolve and use across languages. This is a trade-off, not a claim that only two JMS body types are valid. A received message's body and properties are read-only; `clearBody()` or `clearProperties()` clears the respective content before it can be rewritten.

**Follow-up: "How do multiple consumers process each account's events in order?"** Set an account identifier in `JMSXGroupID`. For example, ActiveMQ Classic's message groups normally assign a group to one consumer while it stays alive; different groups can be processed in parallel, and a group can be reassigned after consumer failure. Classic can close a group with a negative `JMSXGroupSeq`. Verify the provider's grouping implementation and configuration, including failover, cache limits and application concurrency; the property alone is not a universal end-to-end ordering guarantee. Kafka keys serve a related purpose, but their partition and offset mechanics differ. [ActiveMQ Classic message groups](https://activemq.apache.org/components/classic/documentation/message-groups).

**Topology follow-up: "Where does the broker run?"** An application server may host an embedded broker/provider, or its JMS resource adapter may connect to an external broker shared by several applications. In either case, producers send to a destination and the provider delivers to consumers such as MDBs; an MDB is not itself the broker. An embedded deployment couples broker lifecycle and capacity to the host; an external deployment adds network, independent operations and availability concerns. Neither placement alone guarantees persistence, atomicity or high availability—verify the actual storage, transaction and HA configuration.

### 1.2 Acknowledgment and MDB transaction boundaries

For a **plain, non-transacted JMS session**, no-argument `connection.createSession()` defaults to `AUTO_ACKNOWLEDGE`; an explicitly selected mode overrides it. The table describes JMS session behavior, not every listener container:

| Mode | When it takes effect | Failure / trade-off |
|---|---|---|
| `AUTO_ACKNOWLEDGE` | After synchronous `receive()` returns, or after a standard asynchronous JMS listener returns successfully | For `receive()`, application processing happens **after** acknowledgment; a crash before its durable side effect can lose work. |
| `CLIENT_ACKNOWLEDGE` | `message.acknowledge()` acknowledges all messages consumed so far in that session | Acknowledgment is session-scoped, not just for that message; unacknowledged work can be redelivered. |
| `DUPS_OK_ACKNOWLEDGE` | Provider may acknowledge lazily | Redelivery and duplicates are possible; make processing idempotent. |
| Transacted session (`SESSION_TRANSACTED`) | Consumed messages and sends in the JMS transaction commit or roll back together | A separate database is not automatically enlisted; rollback can cause redelivery. |

**MDB interview follow-up: "Is `AUTO_ACKNOWLEDGE` the default?"** It is a common activation setting for non-transactional delivery, but the effective behavior depends on transaction configuration:

- **Container-managed `REQUIRED`** is the normal EJB 3+ default. The container starts a JTA transaction around message consumption and `onMessage`; successful commit acknowledges consumption. A rollback, for example after an unchecked exception escapes, makes the message eligible for redelivery under the provider's policy. A database participates atomically only if it and the messaging resource are properly enlisted, commonly via XA.
- **Container-managed `NOT_SUPPORTED`:** no container-managed JTA transaction surrounds the listener. Non-transactional acknowledgment and failure behavior depend on the container/provider; don't assume that every failure either loses or redelivers the message. IBM documents syncpoint-dependent outcomes for WebSphere/MQ.
- **Bean-managed:** a user transaction started *inside* `onMessage` does not include receipt of that incoming message. Do not assume it makes receipt and the database update atomic.

**Concrete failure:** an MDB writes a payment row then crashes. With correctly enlisted XA resources and rollback, both consumption and the database update roll back. Without a shared transaction, the row can commit while the message is redelivered, so an idempotency key protects the business operation. Catching an exception and returning normally can also let a transaction commit unless it is marked rollback-only; a DLQ/redelivery limit must be configured and verified.

**Spring distinction:** Spring Boot's auto-configured `@JmsListener` factory is transactional by default (JTA when available, otherwise a transacted JMS session); a custom factory can differ. A non-transacted Spring `DefaultMessageListenerContainer` using `AUTO_ACKNOWLEDGE` acknowledges before listener execution, unlike a standard JMS asynchronous callback. [Spring Boot JMS](https://docs.spring.io/spring-boot/reference/messaging/jms.html) · [Spring listener container](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jms/listener/AbstractMessageListenerContainer.html) · [IBM MDB transactions](https://www.ibm.com/docs/ro/was-nd/8.5.5?topic=retrieval-message-driven-beans-transaction-support).

### 1.3 Persistent messages vs. durable subscriptions

**Question: "The consumer was down during an outage. Will it get the message?"** Persistence is a **message delivery mode**; durability is a **topic subscription** property. Neither is the same as a consumer acknowledgment.

| Destination / subscription | `NON_PERSISTENT` | `PERSISTENT` |
|---|---|---|
| Queue | May be held for an offline consumer but can be lost on provider failure | Intended to survive provider failure with correctly configured durable storage; retained pending consumption, expiry or policy |
| Non-durable topic subscription | No backlog while the subscription is inactive | Persistence doesn't create an offline subscription backlog |
| Existing durable topic subscription | Delivery while inactive or after provider failure is not guaranteed | Matching messages can be retained while inactive, subject to expiry, deletion and provider/storage policies |

A durable subscription must already exist when messages are published; it isn't a replay of earlier topic history. Persistent delivery is not a guarantee of exactly-once **business processing**: redelivery after an unacknowledged side effect is possible. Check expiration, storage, HA and broker limits rather than assuming “persistent” solves every failure.

### 1.4 Request–reply, temporary destinations and correlation

**Scenario:** an online service sends a request and needs its corresponding response. It sets `JMSReplyTo` to either a known reply queue or a temporary queue; the responder sends there. One correlation convention is to put an application-generated ID in the request's `JMSCorrelationID` and copy it to the reply. Another is to copy the request's `JMSMessageID` into the reply's `JMSCorrelationID`. On a shared reply queue, a selector or application-side dispatcher can match replies to pending requests; a selector per request is not mandatory.

A temporary queue/topic belongs to its creating connection and disappears when deleted or the connection closes; only consumers on that connection can consume from it, while other clients can send to it using `JMSReplyTo`. A known reply queue survives connection loss according to its configuration but needs correlation and cleanup. The legacy `QueueRequestor` hides temporary-queue setup, but its `request()` has no timeout argument; assess that limitation rather than waiting indefinitely. Even with an explicit timeout, the request might still execute later—retry safely with an idempotency key.

### 1.5 Selectors, backlog and queue design

Selectors use a SQL-like expression on eligible JMS headers and message properties, not the body. For example, a consumer selector `orderType = 'ONLINE'` matches an application property. On a queue, messages that match no available consumer can remain pending until an eligible consumer arrives, they expire, or policy handles them; a missing property can make a selector evaluate as unknown.

**Scenario:** 400 batch book orders are ahead of an online order. A single shared queue and listener pool can delay the online customer even though the message schemas are identical. Separate queues and independently sized consumers can isolate the workloads; a shared queue with selectors offers consumer-controlled filtering and may reduce producer routing knowledge, but adds selector and backlog management. Provider implementation, queue depth and selectors affect performance—measure on the actual broker rather than assuming a universal CPU formula.

**Why not just set priority?** A high-priority message cannot preempt workers already processing low-priority work, and JMS priority is not a strict scheduling guarantee. Use separate capacity where latency isolation matters. A `QueueBrowser` lets operators inspect messages without consuming them, but it is not a transactionally consistent or necessarily static snapshot.

### 1.6 Expiration, priority and API evolution

**Common bug:** setting `message.setJMSExpiration(...)` or `setJMSPriority(...)` before sending can be overwritten by the provider. Set **time-to-live** and priority on the producer or on the send operation instead. For example, in the JMS 2.0 simplified API:

```java
context.createProducer()
       .setTimeToLive(30_000) // milliseconds; 0 means no expiration
       .setPriority(9)
       .send(queue, body);
```

The provider calculates `JMSExpiration` from TTL and the send time; for a transacted send, that is not necessarily the commit time. A message can therefore expire while waiting for commit or a consumer. Confirm expiry handling and DLQ policy with the provider.

**JMS 2.0 additions:** delivery delay, shared durable and non-durable subscriptions, the `JMSContext` simplified API, asynchronous send in supported environments, and mandatory provider support for `JMSXDeliveryCount`. Modern Jakarta Messaging uses `jakarta.jms`; older JMS applications use `javax.jms`. [Jakarta Messaging specification](https://jakarta.ee/specifications/messaging/3.0/jakarta-messaging-spec-3.0.html).

**Shared-subscription follow-up:** billing and analytics each need their own copy of an event, while billing needs multiple workers. Give each system its own subscription and let billing workers share its subscription: workers compete for billing's copy, not one copy per worker. Make the subscription durable and provision it before publication if offline retention is required; expiration, broker policy and failures still apply. A non-durable shared subscription does not provide an offline backlog after all its consumers disconnect.

**Async-send follow-up:** a successful return from the call does not mean the send has completed; use the `CompletionListener` success/failure callback and don't mutate or reuse the message before completion. Check the specification and container/provider restrictions before using asynchronous send in managed environments; commit/close and failure handling still matter.

## 2. ActiveMQ virtual topics vs. composite destinations

This is the kind of detail a vendor-agnostic Kafka-only candidate can't answer, so it's worth having ready as a "here's something specific I've actually operated" moment — the scenario that surfaces it in an interview is "a new consumer team needs a copy of future order events, how do you add them without touching the producer or redeploying anything":

- **Virtual topic:** producer sends once to a topic; ActiveMQ fans it out to per-system queues (`Consumer.A.VirtualTopic.Foo`, `Consumer.B.VirtualTopic.Foo`, ...) — dynamic, broker-managed fan-out, with competing consumers sharing each queue. A new team can create its queue without changing the producer; the queue must exist when a message is published to receive its copy.
- **Composite destination:** a *static*, explicitly configured list of destinations receives copies of a send. The mapping can be configured at the producer or on the broker; adding a destination requires changing that mapping, not necessarily redeploying the producer.

The practical difference: virtual topics allow new system queues to be added under the naming convention; composite destinations require an explicit mapping change.

**Relevance today:** virtual topics are less essential for new JMS 2.0 designs: a regular topic with a separate shared durable subscription per system can provide fan-out, offline retention and competing consumers. Virtual topics remain useful in existing ActiveMQ Classic deployments or when teams specifically want queue-based operations and semantics. They are an ActiveMQ-specific option, not a requirement for topic fan-out.

## 3. The JMS -> Kafka bridge — concept by concept

| You know (JMS/MQ) | Kafka comparison | The difference that actually bites |
|---|---|---|
| Queue with competing consumers | One consumer group on a topic | A partition is assigned to one group member at a time; retries/rebalances can still repeat processing. The log isn't removed on acknowledgment. |
| Topic subscriptions / virtual-topic queues | Multiple consumer groups | Each group maintains an independent position; records are available only within the topic's retention and compaction rules. |
| Durable subscription | Group offsets plus retained records | A group's offset is a resume position, not a promise to retain records until it catches up. Expiry or compaction can remove them first. |
| `AUTO_ACKNOWLEDGE` | Periodic auto-commit | Both can leave a loss window if progress is recorded before work finishes, but timing differs. With Kafka, auto-commit safety depends on processing the polled batch before subsequent polls or closure; asynchronous workers need special care. |
| `CLIENT_ACKNOWLEDGE` | Manual offset commit | Both let the application control progress, but JMS acknowledgment covers consumed messages in a session; Kafka commits the **next** offset per partition, covering earlier offsets too. |
| Transacted JMS session / JTA | Kafka transactions | Kafka can atomically commit produced Kafka records and consumed offsets when configured for consume-transform-produce; `read_committed` hides aborted transactional records. This does not automatically include an external database or payment API. JTA/XA has different resource boundaries. |
| MDB rollback and redelivery | Offset recovery plus application/framework error handling | Not committing a failed record does **not** make the next `poll()` automatically replay it in the same running consumer: its in-memory position already advanced. Seek/retry, framework error handling or restart/rebalance can re-read; don't commit past unfinished work accidentally. |
| JMS selector | Application filtering or separate topics | Kafka consumers normally read records and filter in the application. A key chooses a partition; it is not a broker-side selector or subscription filter. |
| Request–reply using `JMSReplyTo` | Reply topic and correlation | Possible, but adds correlation, timeouts and operational complexity; choose messaging or HTTP/gRPC based on actual requirements rather than assuming either is always right. |
| JMS priority | No general per-message broker priority | Separate topics and consumer capacity can provide isolation; separate partitions alone do not automatically prioritize consumption. |

**Failure walkthrough:** a Kafka consumer polls offsets 10–12 and fails at 11. Its in-memory position may already be 13. Merely withholding a commit doesn't rewind it: configure a seek/retry or stop and resume from a safe committed offset, and don't commit 13 while 11 is unresolved. A retry or DLQ topic is one option, but deciding when to advance the source offset requires a reliable publish/error-handling strategy. Framework defaults differ.

**Exactly-once boundary:** Kafka's transactional consume-transform-produce pattern requires coordinating the input offsets with output writes in the Kafka transaction, and downstream consumers using `read_committed`. If input itself is transactional, consume it with `read_committed` too to avoid processing aborted records. Idempotent producer settings or `read_committed` alone do not give an external database or payment API exactly-once side effects. Design those separately with idempotency, transactional state or another suitable pattern. [Kafka consumer API](https://kafka.apache.org/40/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) · [Kafka transactions](https://developer.confluent.io/learn/kafka-transactions-and-guarantees/).

## 4. Closing the gap — a concrete plan

1. **Hands-on, this weekend, using an app you already have:** `docker-compose` up a single-broker Kafka (KRaft mode, no Zookeeper needed), add Spring Kafka to one of your existing Spring Boot apps, and build: a producer, a consumer with manual ack (`AckMode.MANUAL`), an idempotent-producer config, and a retry-topic + DLQ pattern for a message that throws. Then run two consumer instances in the same group against a multi-partition topic and watch partition rebalancing happen live — that single exercise answers three common interview questions at once.
2. **Lock in the vocabulary you don't have yet:** broker, partition, offset, consumer group, replication factor, ISR (in-sync replicas), leader/follower, producer `acks` levels (`0`/`1`/`all`), idempotent producer, transactions, Kafka Streams/Connect (awareness-level), Schema Registry + Avro (backward/forward compatibility) if your target role does event-driven integration.
3. **Rehearse the handful of questions that actually get asked:**
   - *"Why does partition key design matter?"* — ordering is guaranteed only within a partition; a bad key choice creates a hot partition and starves parallelism.
   - *"How do you handle a poison message?"* — check the MDB transaction and broker redelivery/DLQ policy; in Kafka configure seek/retry or error-handler behavior, and only advance a safe offset when the failure is resolved or reliably handled.
   - *"How do you get exactly-once in Kafka vs. a transacted JMS session?"* — first define the boundary: Kafka output and consumed offsets can be atomic in a Kafka transaction; JMS plus a database requires correctly enlisted JTA/XA resources. External effects need their own design.
   - *"When would you still pick JMS/MQ over Kafka?"* — consider existing mainframe/EJB integration, queue-oriented work distribution, request–reply needs and operational fit; compare ordering and throughput requirements for the actual workload.
4. **Interview framing — the honest version, not the padded one:** lead with the depth you actually have (three MQ vendors, MDB transaction internals, redelivery/ack semantics most candidates have never touched), state Kafka exposure as recent, deliberate, hands-on upskilling with a concrete thing you built, and answer every "have you used X" by mapping it to what you've run in production and naming the real difference. That's a credible senior narrative; claiming fabricated Kafka production history is not, and collapses under one follow-up question.

## 5. Kafka vs. RabbitMQ: the queue-vs-log mental model

Most "Kafka vs. RabbitMQ" debates are really "log vs. queue" debates — once that distinction is clear, the rest of the comparison falls out of it.

### But can't an MQ topic already do this?

**Yes for fan-out. The revealing question is: what does the service still have when it restarts?** Take one product-price feed and one search index. Change *only* what failed:

| What happened to Search? | Existing MQ topic + durable Search subscription | Kafka group on a retained topic |
|---|---|---|
| Offline for an hour; index intact | Drain the subscription's pending updates. It had to exist before the outage, and the updates must not have expired. | Resume at Search's committed offsets. The updates must still be retained. |
| Index deleted after Search acknowledged every update | The subscription can be healthy **and empty**. Restore a backup or take a DB snapshot at a known change position, then apply subsequent updates without a gap. | Start with an empty index and read from the earliest available records **if they contain enough state to rebuild**. Billing's offsets do not move. |
| Search team joins today and needs products that never change | A newly created conventional subscription sees future publications, not last year's product catalog. Bootstrap it separately. | A new group can read data published before the group existed. A compacted feed containing a full value per product can supply even unchanged products; a short time-retained feed cannot promise that. |

**So are streams and resetting positions the two unique features?** They are one design decision and its consequence: the topic retains data independently of consumption, so each group can move its own read position. Neither feature is exclusive to Kafka. Compaction adds a different choice (*keep current state per key*); Kafka Streams adds stateful computations (*maintain a rolling regional order count*). Neither is needed just to distribute work.

**Which of the four failure drills would actually rule out MQ?** None by itself. A durable subscription handles offline delivery; a properly configured HA queue manager can fail over; an uncertain publish needs a safe retry on either system; and the very same Avro contract can travel as MQ message bytes. Compare the *guarantee* and its scope, not the feature name. A producer retry that the broker deduplicates is still different from redelivery to a consumer that already charged a card.

**Two scale examples, not a migration threshold.** At 500 orders/sec, if each order is work for one available worker and the existing broker meets its latency and recovery targets, keep MQ. At 10,000 events/sec, if inventory, analytics and search each need days of independently replayable events, benchmark Kafka. Now **swap the rates**: a low-volume catalog may still need replay, and a high-volume job queue may still be the right design. Teams can also choose Kafka because a managed platform and connectors are already available, not because they have outgrown MQ. For the actual bottleneck test, see the [DB-to-search case](#staff-and-principal-design-cases).

**The foundational reframe:** a conventional RabbitMQ queue tracks deliveries and acknowledgments per message; Kafka consumers read an ordered partition log and track positions. Kafka brokers also store committed group offsets and manage retention, replication and group coordination—neither broker is simply “dumb.”

**The analogy:** a queue is a **to-do list**: after successful acknowledgment, the broker can remove that queue's copy. A Kafka log is a **shared journal**: reading or committing an offset does not remove a record; it remains available subject to retention and compaction.

| | Conventional RabbitMQ queue | Kafka topic |
|---|---|---|
| After successful consumption | Acknowledged message is removed from that queue | Record remains until retention/compaction removes it |
| Consumer progress | Broker tracks deliveries and acknowledgments | Consumer position advances locally; committed group offsets are stored by Kafka |
| Replay | An acknowledged queue message is not normally replayable from that queue; archive or republish separately | Reset offsets while the relevant records remain available |
| Independent consumers | Exchange routes copies to separate queues | Consumer groups read the same retained records independently |
| Ordering | Queue delivery order can be affected by competing consumers, redelivery and priorities; processing order needs design | Ordered within a partition, not across partitions; processing concurrency still matters |
| Scaling | Competing consumers share a queue, subject to workload and broker limits | At most one active group member owns a partition at a time; more members than partitions leave some idle |
| Recovery | Acknowledge, reject/requeue and DLQ policies are per message/delivery | Offset-based; retry/seek, pause or DLQ handling determines whether a bad record blocks later work |
| Latency / throughput | Depends on queue type, persistence, size and workload | Depends on partitions, replication, batching and workload; benchmark rather than assume fixed rates |

These are conventional **queues** versus Kafka logs; RabbitMQ also offers **streams**, which have log-like retention and replay semantics. Kafka partition counts can be increased, but doing so can change key-to-partition mapping and affect ordering assumptions.

**Decision heuristic, not a rule:** a task requiring one worker often fits a queue; an event many consumers may independently replay often fits a retained log. Either technology can carry commands or events. A durable queue also decouples producer and consumer in time; Kafka replay is limited to records still retained, not an indefinite historical archive.

**CDC / index-sync scenario:** if a search index must be rebuilt from change events, a retained Kafka topic can support replay by resetting offsets while the needed history remains available. A compacted topic retains the latest value per key eventually, but is not an immutable full history or a substitute for understanding tombstones, retention and a consistent rebuild. Ordering per entity also depends on stable key-to-partition mapping and processing. Compare these guarantees against a queue plus an external archive or database snapshot.

**Poison message trade-off:** blocking a Kafka partition while retrying preserves its order but delays later records. Sending a failed record to a retry/DLQ topic can keep the partition moving, but may change processing order and requires reliable handling of both the failure and the source offset. RabbitMQ's per-delivery `nack` offers another control point, but retry limits and DLQ behavior still need configuration.

## 6. RabbitMQ vs. ActiveMQ vs. IBM MQ — choosing and operating a broker

**Interview scenario:** "Our online banking app sends work to back-end systems. Some consumers are existing EJB applications; another is a new Spring Boot service. How would you choose between IBM MQ, ActiveMQ and RabbitMQ?" Start with the existing integration contracts and team's operational experience, then discuss routing, transactions, failure recovery and availability. All three support asynchronous messaging; none is automatically reliable simply because of its name.

| Dimension | RabbitMQ | ActiveMQ | IBM MQ |
|---|---|---|---|
| Common fit | Polyglot services and flexible message routing | Java/JMS-oriented systems | Enterprise integration, including IBM mainframe estates |
| Application interface | Commonly AMQP clients / Spring AMQP; a JMS client is also available | JMS is a prominent interface; other protocols are available | JMS and IBM MQ-native APIs, among other interfaces |
| Routing model | Exchanges route to queues via bindings | Queues and topics; Classic also offers virtual topics | Queue managers own destinations; channels connect queue managers |
| Deployment and support | Open source; commercial support is also available | Open source; **Classic and Artemis are different brokers** | Commercial IBM product with distributed and z/OS offerings |

These are tendencies, not exclusive capabilities: IBM MQ and ActiveMQ can serve non-Java clients, and RabbitMQ can be used from JMS. Exact features and guarantees depend on the broker, version, client and configuration.

**Follow-up: "We already use MDBs and IBM MQ. Would RabbitMQ be a drop-in replacement?"** Not necessarily. A JMS client for RabbitMQ can expose a familiar API, but check whether the existing transaction manager, selectors, message groups, durable subscriptions, retry/DLQ behavior and provider-specific configuration work as required. With native Spring AMQP, the application and operational model explicitly change to exchanges, bindings and queues. Even ActiveMQ Classic → Artemis is a broker migration with different configuration and operations, not just a version upgrade.

**Follow-up: "How do you know an order event was delivered?"** Separate three milestones: (1) the producer's send or publish result, (2) broker acceptance and routing/storage under the configured durability policy, and (3) the consumer's completed business work and acknowledgment. In RabbitMQ a **publisher confirm** reports broker handling, not that a consumer processed the event; an unroutable publish can still be confirmed, so handle unroutable messages separately (for example with mandatory returns). A consumer can update the database and crash before acknowledging, causing a duplicate delivery. Use an idempotency key or processed-message record; don't equate broker acceptance with end-to-end business success.

**Follow-up: "What happens if processing updates a database and the consumer crashes?"** With an MDB and a properly configured JTA/XA transaction, message consumption and an enlisted database update can commit or roll back together. That requires an XA-capable broker/client, database and transaction manager; a local JMS transaction alone doesn't include an independent database transaction. If distributed transactions aren't appropriate, use a deliberate alternative such as idempotent processing and, for reliably publishing events after a database change, a transactional outbox. Check the actual delivery and failure guarantees rather than assuming any broker makes external side effects exactly once.

**Follow-up: "Our consumer stops, or a broker node fails. Are messages safe?"** These are different failures. For consumer downtime, check destination/subscription existence, message persistence, expiry, retention and acknowledgment behavior. For node failure, also check the actual HA configuration: RabbitMQ quorum queues replicate queue data; ActiveMQ Classic and Artemis have distinct HA options; IBM MQ has platform-specific queue-manager HA, including z/OS queue-sharing groups. A clustered broker alone doesn't prove that a particular destination and message survive a failure. For poison messages, agree on retry limits, dead-letter handling and how operators inspect and replay or resolve them.

**Decision for the banking example:** if the mainframe and established queue-manager/channel infrastructure already use IBM MQ, integration and operational continuity are strong reasons to keep it. A JMS-centric Java estate may favor ActiveMQ; a polyglot estate needing flexible exchange-based routing may favor RabbitMQ. Validate the choice against existing contracts, failure guarantees, team skills and support requirements rather than assuming a universal winner.

References: [RabbitMQ publisher confirms and consumer acknowledgments](https://www.rabbitmq.com/docs/confirms), [ActiveMQ Classic virtual destinations](https://activemq.apache.org/components/classic/documentation/virtual-destinations), [IBM MQ for z/OS concepts](https://www.ibm.com/docs/en/ibm-mq/9.4.x?topic=overview-mq-zos-concepts).

## One order through Kafka

Read this picture left to right. The solid arrows carry records. The dotted lines show how clients learn their format; the registry is **not** a hop through which every event travels.

```mermaid
flowchart LR
    Registry["Schema Registry (optional)"] -. writer schema .-> Producer["Order service"]
    Producer -->|"OrderPlaced, key 42"| Topic["order-events: partition 0 or 1"]
    Topic --> Inventory["Inventory group: update stock"]
    Topic --> Analytics["Analytics group: independent offsets"]
    Registry -. schema lookup .-> Inventory
    Topic --> Streams["Streams app: count orders by region"]
    Streams --> Counts["regional-counts topic"]
    Topic --> Connect["Connect sink: index each order"]
    Connect --> Search["Elasticsearch"]
```

**Start with three different decisions: the topic says what feed this is, the key helps choose where a record is appended, and the group identifies whose progress to track.** Here is one possible placement, not one partition per order:

```text
Order service (producer) --> order-events (topic; 2 partitions)

                  offset 100           offset 101           offset 102
Partition 0:   [42: OrderPlaced] --> [99: OrderPlaced] --> [42: OrderPaid]
Partition 1:   [17: OrderPlaced] --> [17: OrderPaid]

Both groups read BOTH partitions. Zoom in on partition 0:
Inventory group: next committed offset 103  (finished through 102)
Analytics group: next committed offset 101  (resumes at 99: OrderPlaced)
```

The producer explicitly sets the **record key** to `orderId`; putting `orderId` in the JSON body alone does not key the record. With stable key serialization, partitioning and partition count, order 42's events go to the same partition. Its events need not be adjacent. Kafka preserves **append order**, not the chronological order in which two independent producers intended their updates. Offsets are local to a partition: offset 100 on partition 1 is unrelated to offset 100 on partition 0.

Within an ordinary consumer group, two workers can divide these two partitions; a third worker is idle until ownership changes. Another group gets its own assignments and offsets. Kafka stores committed group offsets internally (`__consumer_offsets`). If analytics goes down for an hour, inventory continues. On restart analytics resumes from its committed offsets **if the data is still available**; a stopped consumer does not extend retention.

### Zoom in: what exactly survived the write?

```text
Producer --> broker A: partition 0 leader     <-- followers fetch from A
                 |                                   |             |
                 +-- partition 0 log                 B: copy       C: copy

Replication factor = 3 (A, B, C). Initially ISR = {A, B, C}.
If B falls behind: still 3 assigned replicas, but ISR = {A, C}.
```

A **broker** is a Kafka server; leadership is per partition, not one leader for the entire cluster. If A fails, an eligible in-sync follower such as C can take over. Replication factor describes the intended copies; the **in-sync replicas (ISR)** describe which replicas are keeping up. What can the order service infer when `send` succeeds?

| Producer setting | What success establishes | Failure to rehearse |
|---|---|---|
| `acks=0` | No broker acknowledgment was requested. | A local send is not proof A received it. |
| `acks=1` | A appended the record. | If A fails before a follower copies it, the acknowledged record can be lost. |
| `acks=all` | All current ISR replicas have the record; `min.insync.replicas` sets the minimum ISR size for the write. | With minimum 2 and ISR `{A,C}`, writes can succeed. With only A in sync, the write fails rather than weakening that guarantee. |

**The acknowledgment gets lost, not the record.** A appends `OrderPlaced(42)` but the producer times out. Retrying the send with an **idempotent producer** prevents a duplicate append for that producer retry. It doesn't recognize two independently submitted business commands as the same order. Nor does it protect inventory if its database commits and it crashes before committing offset 101.

**What if one event produces another?** A processor reads `OrderPaid(42)`, writes `InvoiceRequested(42)` and includes the consumed offset in the same **Kafka transaction**. On abort, the offset does not advance through that transaction and `read_committed` readers do not see its aborted output. On commit, the output and progress become durable together. An invoice already sent through an external API cannot be rolled back by Kafka.

### What is the payload contract? Where do Connect and Streams fit?

Kafka can carry plain UTF-8 JSON such as `{"orderId":"42","amountInCents":1500}`. No registry or formal schema is required; the consumer still relies on an **implicit contract**, including the unit. Renaming `amountInCents` to `total` can break it even though the broker accepts the bytes.

For Avro, a writer schema is needed to encode the data, and the reader needs access to it to decode the data. A **Schema Registry** is a common way to share/version schemas and check evolution; it is not the broker or a requirement to use Avro. For example, version 1:

```json
{"type":"record","name":"OrderPlaced","fields":[
  {"name":"orderId","type":"string"},
  {"name":"amountInCents","type":"long"}
]}
```

In version 2 add `{"name":"channel","type":"string","default":"unknown"}`. **Backward:** the new reader reads an old event and supplies `"unknown"`. **Forward:** the old reader reads the new event and skips `channel`. This particular change works both ways. A type-compatible change from cents to dollars still breaks business meaning; registry checks won't catch it.

- **Kafka Connect moves records between systems.** A change-data-capture (CDC) source connector reads committed database changes into a topic; a sink connector can index records in Elasticsearch. Check the connector's key, delete, retry and delivery behavior.
- **Kafka Streams computes over records.** An application can join orders with product data or count orders per region in five-minute windows. It maintains processing state; logged state stores can recover from Kafka changelogs. Kafka's exactly-once processing mode coordinates Kafka results and input progress, not arbitrary external effects.

## Classic messaging interview questions

Use the first sentence as a spoken answer, then work the follow-up. The point is to identify **what state survives a failure and who owns it**, not to list product features.

| Interview prompt | Answer and follow-up to rehearse |
|---|---|
| One job, ten workers; now two departments both need it. Queue or topic? | A queue distributes a job among competing workers. For billing **and** analytics to see each event, use separate topic subscriptions (or queues bound to an exchange). Scale workers *inside* each subscription. In Kafka, use two group IDs; putting both departments in one group divides the records instead. |
| The subscriber was offline yesterday. Is that the same as replay? | No. An existing durable MQ subscription can catch up on pending messages. If analytics already acknowledged yesterday's orders but counted them incorrectly, its pending backlog cannot normally rebuild the count. A Kafka group can rewind retained records without rewinding billing. A new group can also start in the retained past. RabbitMQ Streams is a log-like counterexample to “only Kafka replays.” |
| At-most-once, at-least-once, or exactly-once? | Commit progress **before** the effect and a crash can skip work; commit **after** and a crash can repeat it. For a ledger entry, insert a unique event ID and the ledger change in the same database transaction. A duplicate then does no extra work. For a payment API, pass a stable business idempotency key rather than assuming a broker transaction covers the charge. |
| The producer got an acknowledgment. Has the order shipped? | No: broker acceptance, durable replication, successful routing and completed business work are different milestones. Ask which milestone the customer needs. For shipment confirmation, observe a business status or `OrderShipped`, not a publisher confirm. |
| A worker dies halfway through a batch. Which offset do you commit? | Commit only the next offset after the contiguous successfully handled records **for that partition**. If 100 succeeded, 101 failed and 102 finished asynchronously, committing 103 skips the failure on restart. A rebalance can assign the partition to another worker; design repeated processing to be safe. |
| Can we retry without blocking later orders? | Back off and bound retries for transient errors; quarantine a permanently malformed event with its key, source position and failure reason. Moving a bad record aside lets later records proceed but can violate per-order sequencing. Decide whether to block, isolate that key or reject stale versions. Give the DLQ an owner and a safe redrive procedure. |
| Will doubling consumers double throughput while preserving order? | Not necessarily. For conventional Kafka groups, parallelism is capped by partitions; one hot key still goes to one partition. Check per-partition lag and downstream capacity. MQ message groups also offer per-key affinity on supported brokers. Don't split a hot key before deciding which ordering guarantee can be relaxed. |
| What distinguishes persistence, HA and replay? | Persistence concerns survival in storage; HA concerns continued service after failure; replay concerns revisiting consumed data. A replicated durable queue can survive failover and still remove acknowledged work. Conversely, a long-retention single-broker log can replay yesterday's data but cannot serve through that broker's outage. |

**Recall drill:** Hide the answers. Draw one partition and two group positions. Stop analytics, fail its broker leader, lose a producer acknowledgment, then deploy a consumer with the new Avro field. For each change, predict **what is stored, what can repeat, and what the user sees**. In the single-broker exercise in §4 you can observe group catch-up and replay; the ISR/failover exercise needs multiple brokers.

**Try catch-up and replay as two different experiments.** Use a disposable topic, plain strings and two group IDs; no Avro, registry, Streams or Connect is needed. Predict what each group will see before doing each step:

1. Start `inventory-demo` and `analytics-demo` on the same empty topic. Publish `placed` keyed by `42`. Wait for both groups to process it and commit. Both see it; they do not compete.
2. Stop only analytics. Publish `paid` with the same key. Inventory sees it immediately. Restart analytics with the **same** group ID: it sees `paid`, not `placed`, because its committed position survived.
3. Stop analytics after it commits `paid`. Reset **only its group** to the earliest retained offsets and restart it. Now analytics sees both records again, although it previously processed them. Inventory sees neither a second time. This is replay, not outage recovery.
4. Start a **new** group configured to begin at `earliest`. It sees the retained records without resetting either existing group. `auto.offset.reset=earliest` is a fallback when a valid committed offset is unavailable, **not** an instruction to rewind an existing healthy group on every restart.

## Staff and principal design cases

### 1. Bursty DB writes must become searchable. Keep MQ or introduce Kafka?

Clarify the **freshness target** (DB commit to searchable document), peak size and duration, sustainable index rate, acceptable loss, and whether a complete rebuild must work while the source DB is busy. There is no message-rate crossover common to ActiveMQ, IBM MQ and Kafka. Even 500 messages/sec sustained is 43.2 million/day; payload size, persistence, batching, fan-out and burst shape matter more than a daily headline.

```text
Committed DB change --> CDC (or transactional outbox + relay)
                    --> MQ subscription or Kafka topic keyed by document ID
                    --> bulk indexer --> Elasticsearch --> searchable after refresh
```

**Size the burst.** At 10,000 updates/sec for 60 seconds, 600,000 updates arrive. If Elasticsearch indexes 4,000/sec throughout, it handles 240,000 and **360,000 remain**. With no further arrivals, draining takes another **90 seconds**. With 1,000/sec still arriving, spare capacity is 3,000/sec and drain time is **120 seconds**. These are illustrative backlog times, not individual search latencies. Neither broker increases Elasticsearch's write capacity.

| Observation | Decision |
|---|---|
| MQ absorbs the peak, drains within the target and survives the required outage. | Keep it. Provision storage for the backlog and alert on oldest pending age, not just queue depth. Independent subscriptions do not by themselves require Kafka. |
| Broker publishes remain fast; bulk requests get `429`s or individual items fail. | Inspect bulk item results, hot shards, batch size and concurrency. Back off and retry failed transient items; quarantine permanent mapping errors. Adding readers can make throttling worse. Measure search visibility as well as successful writes. |
| MQ saturates under the required durability while the sink has headroom. | Benchmark tuned MQ against partitioned Kafka with identical payloads, fan-out, failure guarantees and hardware/cost budget. Compare peak publish latency, per-key skew, recovery time after a broker loss and end-to-end freshness. Partitioning buys parallelism across keys, not across updates to one hot document. |
| New teams repeatedly need historical data, or indexing mappings change frequently. | Kafka may earn its keep for independent rebuilds even at modest volume. Compare broker storage, replication, operations and skills with the cost of snapshotting the DB plus catching up on MQ. An existing managed Kafka platform changes that cost comparison. |

**Failure follow-up: DB commits but the publisher crashes.** Don't rely on a separate best-effort send after commit. Use CDC over the committed log, or insert an outbox event with the row in one transaction and relay it later. The relay can repeat events. Use stable document IDs and monotonic source versions so retrying version 7 cannot overwrite version 8; include deletes. A stable ID alone prevents extra documents, not stale overwrites.

### 2. Can we rebuild after compaction? What about yesterday's price?

`product-prices` is keyed by product ID. A goes from 10 to 12 to 15 dollars; B stays at 8 dollars for a year. On a **compaction-only** topic, older A records can disappear while A's latest value and unchanged B remain. Ordinary seven-day time retention would eventually remove B's only record. Compaction runs asynchronously: a scan can still encounter several A versions. Adding time/size deletion alongside compaction changes what is guaranteed to remain.

**Current state, yes; historical reconstruction, not in general.** To rebuild an empty search index, each retained value must describe the full state the index needs (or the indexer must fetch missing data). If A's last record is just `price=15`, it cannot recreate A's missing name. Seed pre-existing products from a consistent snapshot and capture subsequent changes without a gap. A keyed null value (tombstone) represents a delete; tombstones can expire. An old index that missed a delete is not equivalent to an empty index: applying surviving upserts alone can leave a stale product behind.

**Cutover follow-up:** Build a **new** index from the retained state or a DB snapshot at a known change position, then follow live changes. Verify catch-up by source position, compare document counts and sampled values/deletes, and switch the search alias only when freshness and correctness meet the target. For “what price did customers see last Tuesday?”, keep a separate event history or audit store with the required retention. Rewinding an offset cannot recover compacted-away versions.

### 3. Five teams share order events. Who owns compatibility and replay?

**The Orders team owns what the event promises. Each consuming team owns what happens when it reads that event twice.** The messaging platform provides the controls both need; it doesn't decide what a sale means or whether a customer should get another receipt.

Suppose Orders publishes `OrderPaid`, keyed by `orderId`, with a stable `eventId`. Analytics counts revenue, Search updates the order index, Notifications emails a receipt, Fulfillment releases the order for shipping, and Loyalty awards points. Each team has its own consumer group. All five saw the same fact, but overwriting a search document and shipping a second package are very different consequences of replay.

| Who owns it? | Concrete responsibility |
|---|---|
| Orders (producer) | Define when `OrderPaid` is emitted, the key, ID, currency and amount units, and how refunds or deletions are represented. Publish examples and a migration plan before changing that meaning. |
| Each consumer | Test the fields and meanings its application relies on. Own its group, output, duplicate handling, and the decision that its output is safe to rebuild. |
| Messaging platform | Enforce agreed schema checks, access controls, retention and quotas; expose lag and broker capacity. Coordinate large backfills so a repair for one team doesn't delay live traffic for four others. |

**Compatibility example: “Can Orders add sales channel without scheduling five deployments?”** Yes, if both rollout directions work. With Avro, add `channel` with a reader default of `"unknown"`. Test an old reader against a new event: it should ignore `channel`. Then test the new reader against last month's event: it must handle `"unknown"`, not quietly count every historical order as a web sale. The second test matters even after every team upgrades, because the old **records** are still there. By contrast, changing the meaning of `amount` from cents to dollars can pass a numeric schema check and still inflate revenue a hundredfold. Introduce a separately named field or versioned contract, preserve the old meaning during migration, and retire it only after checking all five consumers and their replay needs.

**Replay incident: “Analytics counted some orders twice last week. Do we rewind the topic?”** No. The published facts are correct; one team's *derived total* is wrong. Rewinding its existing group into the same revenue table could count the week a third time. Instead:

1. **Bound the repair.** Analytics identifies the affected period and checks that all required events, including adjustments, are still readable. A seven-day rebuild cannot rely on three days of retention or a compacted feed that discarded intermediate changes. Use an authoritative snapshot or archive if history is missing.
2. **Rebuild in isolation.** Run the corrected calculation in a new analytics group into an empty replacement table for that period. Deduplicate by stable event ID. Keep the existing dashboard live and give the repair job no permission to send receipts, release shipments or award points. No other group's offsets change.
3. **Prove the result before switching.** Compare daily totals by currency against the payment ledger, not just against the broken dashboard. Let the replacement catch up to a recorded position in each partition; throttle it if live consumers start falling behind. Analytics switches the dashboard only after reconciliation and keeps the old table available for rollback.

**Interviewer pushback: “What if Notifications itself needs replay?”** That's a different operation. Rebuilding a table is reversible; resending an email is not. Notifications should reconcile which receipts are actually missing using a stable receipt ID and delivery records, then authorize a targeted resend. An independent group makes rereading possible; it does not make repeating a business action safe.

### 4. Leadership wants to replace IBM MQ across the estate. How do you lead the decision?

**First establish what leadership wants to stop paying for or struggling with.** “We need to rebuild Search without scanning the orders database” and “we need to exit our IBM MQ contract” are different objectives. Adding Kafka for Search might solve the first while making the second more expensive. Agree on the objective with the sponsor, then ask the application owners what must still work the morning after cutover.

Suppose two flows share the same queue manager:

| Flow today | What would a replacement have to prove? | Initial recommendation |
|---|---|---|
| **Billing command:** an MDB consumes `GenerateInvoice`. MQ receipt and the invoice database insert participate in one configured XA transaction. | If the worker crashes after inserting the invoice, the system must not issue it twice or silently skip it. A Kafka transaction cannot enlist that invoice database. Moving the listener alone breaks the existing reasoning about recovery. | Keep billing on MQ unless there is a reason to redesign it. If MQ exit is mandatory, first prove an alternative: a stable command ID, a unique processed-command row committed **with** the invoice, then offset commit. Test the crash between database commit and offset commit: redelivery must find the existing result. |
| **Product search:** a durable MQ subscription keeps Elasticsearch current, but rebuilding an empty index requires a production DB scan. | Can a new indexer reconstruct *every* current document, including unchanged products and deletes, and catch up without delaying live search? | Pilot a retained Kafka feed here. Indexing has a genuine replay use case and a separate index lets us test without changing customer-visible results. Compare with the simpler alternative of a snapshot plus MQ catch-up. |

For the remaining flows, have each owner identify an actual dependency rather than merely counting queues: for example, a mainframe caller waits for a correlated reply within a deadline, or a warehouse consumer requires per-order processing order. Those are acceptance tests and migration costs, not just broker configuration to translate.

**How I'd run the Search pilot:**

1. **Keep one source of truth.** Leave the live MQ indexer alone. Seed a separate Kafka-fed index from a consistent database snapshot, then follow committed changes from the snapshot's change position using CDC. Include document IDs, versions and deletes. Don't make the request handler send to MQ and then Kafka: a crash between sends would make the two indexes disagree even if both brokers were healthy.
2. **Agree on pass/fail criteria before the demo.** Search owns correctness and freshness; the platform team owns broker recovery and cost. For example, if the agreed target is “99% of changes searchable within 30 seconds during the nightly burst,” measure from DB commit to a searchable result, not to Kafka acknowledgment. Stop and restart the indexer mid-burst. At the same source position, compare IDs, versions, deletions and representative queries against expected database state. Equal document counts alone can hide a missing product and a stale one.
3. **Switch only what you proved.** Point the search read alias at the new index; keep the MQ-fed index current during an agreed rollback window. If freshness or correctness regresses, switch reads back. Retire that MQ subscription only after Search signs off and operations can repeat the rebuild. Billing never changed, so this pilot cannot accidentally generate another invoice.

**Interviewer pushback: “Are you proposing we operate two brokers forever?”** Not by default. Put a date and an owner on the decision after the pilot. Compare the cost of keeping MQ (including licensing and DB rebuild load), a mixed estate (two on-call skills, storage and monitoring), and full exit (including redesigning and testing billing and mainframe integrations). If snapshot plus MQ meets the target at lower cost, stop the pilot. If Kafka materially improves rebuilds, adopt it for that class of flow. If full exit is a business constraint, fund the harder migrations explicitly. **A successful Search cutover is evidence for Search, not proof that billing is safe to move.**

Further reading: [Kafka design: replication, compaction and delivery semantics](https://kafka.apache.org/documentation/#design), [Avro schema resolution](https://avro.apache.org/docs/1.12.0/specification/#schema-resolution), [RabbitMQ streams](https://www.rabbitmq.com/docs/streams).

**Two-minute interview answer for the search scenario:** “I'd keep the current MQ if it absorbs the burst and updates become searchable within the freshness target. I'd measure DB commit to broker acceptance, oldest pending event age, and bulk-index response and refresh times separately. If Elasticsearch is throttling, changing brokers just relocates the backlog. If we need a fresh index after a mapping change, I'd compare a database snapshot plus queued changes with replaying a keyed Kafka feed. Kafka earns its cost when that independent rebuild matters and the feed contains enough state to do it.”

**Self-check on expertise:** Identifying that MQ already offers fan-out shows architecture judgment; explaining why a healthy, empty subscription cannot restore a lost index demonstrates the next level of reasoning. For a staff interview, give the recommendation *before* naming features, say which measurement would reverse it, and distinguish a design you can reason about from a failover or rebuild you have actually operated.
