# Kafka Interview Questions and Scenario-Based Questions (Spring Boot + Microservices)

Below is a comprehensive Kafka interview preparation set, covering basic concepts, advanced concepts, Spring Boot implementation, production troubleshooting, and real-world scenarios.

I'll focus especially on questions commonly asked for Java, Spring Boot, microservices, and distributed systems roles.

# Part 1: Core Kafka Interview Questions

## Q1. What is Apache Kafka?

Answer:

Apache Kafka is a distributed event-streaming platform used to exchange messages between multiple applications and microservices.

It provides:

- High-throughput message processing.
- Asynchronous communication.
- Fault tolerance.
- Message durability.
- Horizontal scalability.

Example:

Order Service publishes an `OrderCreated` event, and Payment Service consumes it asynchronously.

## Q2. What are the main components of Kafka?

| Component | Description |
| --- | --- |
| Producer | Sends messages to Kafka |
| Consumer | Reads messages from Kafka |
| Broker | Kafka server |
| Topic | Logical message category |
| Partition | Divides a topic into multiple ordered logs |
| Offset | Position of a message within a partition |
| Consumer Group | Group of consumers sharing workload |
| Zookeeper | Legacy Kafka metadata management; KRaft is used in modern Kafka |

## Q3. What is a Kafka Topic?

A topic is a logical category where messages are stored.

Example:

text

```text
order-events
payment-events
inventory-events
```

Order Service publishes messages to `order-events`, and Payment Service consumes them.

## Q4. What is a Kafka Partition?

A partition is a subdivision of a Kafka topic.

For example:

Kafka Cheat Sheet

[redpanda.com](<https://www.redpanda.com/guides/kafka-tutorial-kafka-cheat-sheet?utm_source=chatgpt.com>)

If a topic has three partitions, Kafka can distribute messages among those partitions.

Benefits:

- Parallel processing.
- Scalability.
- Higher throughput.

Important: Ordering is guaranteed within a partition, not across all partitions of a topic.

## Q5. What is an Offset in Kafka?

An offset is the position of a message within a particular partition.

Example:

text

```text
Partition 0:

Offset 0 -> Order 101
Offset 1 -> Order 102
Offset 2 -> Order 103
Offset 3 -> Order 104
```

Kafka consumers use offsets to track their reading position.

## Q6. What is a Consumer Group?

A consumer group allows multiple consumers to share the processing workload of a topic.

Example:

text

```text
Topic: order-events

Consumer Group: payment-group

Consumer 1 -> Partition 0
Consumer 2 -> Partition 1
Consumer 3 -> Partition 2
```

Each partition is assigned to only one consumer within a consumer group at a time.

## Q7. What happens if we have more consumers than partitions?

Suppose:

- Partitions = 3
- Consumers = 5

Only three consumers can actively consume partitions in that group at a time. The remaining two consumers stay idle.

## Q8. What is the difference between Kafka and RabbitMQ?

| Feature | Kafka | RabbitMQ |
| --- | --- | --- |
| Architecture | Distributed event log | Message broker |
| Message retention | Configurable retention | Typically removed after acknowledgement |
| Message replay | Supported | Not native in the same way |
| Throughput | Generally very high | Depends on workload and configuration |
| Ordering | Within partition | Queue-dependent |
| Best use case | Event streaming | Task queues and routing |

## Q9. What is the difference between Kafka and REST API?

| REST API | Kafka |
| --- | --- |
| Synchronous communication | Usually asynchronous |
| Caller waits for response | Producer usually does not wait for consumer processing |
| Direct request-response | Event-based communication |
| Services are more directly coupled | Producer and consumer are more decoupled |
| Good for immediate responses | Good for event-driven workflows |

## Q10. What is the difference between `send()` and `send().get()`?

java

```java
kafkaTemplate.send("order-events", event);
```

This returns a future and normally allows the application to continue without waiting for broker acknowledgement.

java

```java
kafkaTemplate.send("order-events", event).get();
```

This blocks the calling thread until the send completes or fails.

Use asynchronous sending for high-throughput workloads, and handle the future's success and failure.

# Part 2: Important Advanced Kafka Questions

## Q11. What are the different delivery semantics in Kafka?

Kafka supports three commonly discussed delivery semantics:

1. At-most-once: A message may be lost, but is not redelivered.
2. At-least-once: A message is delivered one or more times; duplicates are possible.
3. Exactly-once: Kafka can provide transactional exactly-once processing under appropriate configuration and within supported processing boundaries.

## Q12. What is idempotency in Kafka?

Idempotency means processing the same message multiple times should not produce duplicate business effects.

Example:

Suppose Kafka delivers the same payment event twice.

Without idempotency:

text

```text
Payment processed twice.
Customer charged twice.
```

With idempotency:

text

```text
Payment processed once.
Duplicate event ignored.
```

Example Spring Boot code:

java

```java
@KafkaListener(topics = "payment-events")
public void processPayment(PaymentEvent event) {

    if (paymentRepository.existsByOrderId(
            event.orderId())) {

        return;
    }

    paymentRepository.save(
        new Payment(event.orderId(), event.amount())
    );
}
```

For production, enforce uniqueness using a database constraint or an idempotency-key table. A simple check followed by an insert is vulnerable to concurrent duplicate deliveries.

## Q13. What is Kafka Consumer Lag?

Consumer lag is the difference between the latest available offset and the consumer's committed offset.

Example:

text

```text
Latest offset = 1000
Committed offset = 800

Consumer lag = 200
```

It indicates how far behind a consumer is.

Common causes:

- Slow business processing.
- Insufficient consumers.
- Database bottlenecks.
- Large messages.
- External service latency.

## Q14. What is a Dead Letter Topic (DLT)?

A Dead Letter Topic stores messages that cannot be processed successfully after configured retry attempts.

Example:

text

```text
order-events
     |
     v
Payment Consumer
     |
     v
Retry 3 times
     |
     v
Still failing?
     |
     v
payment-events.DLT
```

Example Spring Boot configuration:

java

```java
@Bean
DefaultErrorHandler errorHandler(
        KafkaTemplate<Object, Object> template) {

    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(template);

    return new DefaultErrorHandler(
        recoverer,
        new FixedBackOff(1000L, 3)
    );
}
```

This configuration performs up to three retry attempts before publishing to the DLT, subject to proper producer configuration.

## Q15. What is the difference between `enable.auto.commit` and manual acknowledgment?

Auto commit:

Kafka periodically commits offsets automatically.

Manual acknowledgment:

The application explicitly acknowledges a message after processing it.

Example:

java

```java
@KafkaListener(
    topics = "order-events",
    containerFactory = "manualKafkaListenerFactory"
)
public void consume(
    OrderEvent event,
    Acknowledgment acknowledgment) {

    processOrder(event);

    acknowledgment.acknowledge();
}
```

Manual acknowledgment gives more control over offset commits, but the acknowledgement mode and error-handling configuration must be chosen carefully.

## Q16. What is Kafka Rebalancing?

Rebalancing occurs when Kafka redistributes partitions among consumers in a consumer group.

Common reasons:

- Consumer joins.
- Consumer leaves.
- Consumer crashes.
- Partition count changes.

During rebalancing, some consumption may temporarily pause.

## Q17. What is the difference between `assign()` and `subscribe()`?

- `subscribe()` allows Kafka to automatically assign partitions through consumer group coordination.
- `assign()` allows manual partition assignment without normal group-managed assignment.

## Q18. What is a Kafka Retention Policy?

Retention determines how long Kafka stores messages.

Example:

properties

```properties
retention.ms=604800000
```

This retains messages for seven days, subject to other retention and storage settings.

## Q19. What is Log Compaction?

Log compaction retains the latest value for each key over time.

Example:

text

```text
Key: USER101 -> Name: Rahul
Key: USER101 -> Name: Rahul Kumar
Key: USER101 -> Name: Rahul Sharma
```

After compaction, the latest value is retained for that key, subject to compaction processing and tombstone retention.

## Q20. What is a Kafka Transaction?

Kafka transactions allow multiple Kafka writes and consumed offsets to be committed atomically within Kafka's transactional processing model.

They are useful for Kafka-to-Kafka processing where atomicity matters.

They do not automatically make a Kafka operation and an external database transaction atomic.

# Part 3: Scenario-Based Kafka Interview Questions

These are particularly important for experienced Spring Boot and microservices developers.

## Q21. What happens if a Kafka consumer crashes while processing a message?

Answer:

If a consumer crashes before committing its offset, another consumer in the group can process that message again after partition reassignment.

This can lead to duplicate processing.

Solution:

- Implement idempotent consumers.
- Commit offsets only after successful processing.
- Use retry and DLT mechanisms.
- Monitor consumer health and lag.

## Q22. What happens if Kafka receives 100,000 messages but the consumer can process only 10,000?

Answer:

Messages accumulate in Kafka, and consumer lag increases.

Solutions:

- Increase partition count when appropriate.
- Increase consumer instances up to available partition parallelism.
- Optimize database queries.
- Improve consumer processing time.
- Use batch consumption where appropriate.
- Apply backpressure to downstream systems.

## Q23. How do you ensure message ordering in Kafka?

Answer:

Kafka guarantees ordering within a partition.

To maintain order for a particular customer or order, use the same message key.

Example:

java

```java
kafkaTemplate.send(
    "order-events",
    orderId,
    event
);
```

Messages with the same key are normally routed to the same partition using the configured partitioner.

## Q24. What happens if a producer sends the same message multiple times?

Answer:

Duplicate messages can occur due to retries, application-level resubmission, or uncertain send outcomes.

Solutions:

- Enable producer idempotence.
- Use unique business event IDs.
- Implement idempotent consumers.
- Use database uniqueness constraints.

Example:

yaml

```yaml
spring:
  kafka:
    producer:
      properties:
        enable.idempotence: true
        acks: all
```

## Q25. How do you handle a slow database in a Kafka consumer?

Answer:

A slow database increases consumer processing time and consumer lag.

I would:

- Optimize database queries.
- Add appropriate indexes.
- Configure connection pools.
- Tune consumer concurrency carefully.
- Monitor processing latency.
- Avoid increasing consumers beyond database capacity.

## Q26. What happens if a consumer receives a poison message?

A poison message is a message that repeatedly fails processing.

Solution:

- Configure retry with backoff.
- Send the failed message to a DLT.
- Capture exception details.
- Investigate and fix the underlying issue.
- Replay the message after correction when safe.

## Q27. How do you prevent one Kafka consumer from overloading another microservice?

Answer:

I use:

- Rate limiting.
- Bounded concurrency.
- Backpressure.
- Consumer pause/resume where appropriate.
- Bounded queues.
- Database connection pool limits.
- Retry with backoff.
- Circuit breakers for downstream HTTP calls.

For example, if Payment Service is processing Kafka messages and calling Inventory Service, I would control how many concurrent requests are sent to Inventory Service.

## Q28. What happens if a Kafka message is published successfully but the database transaction fails?

Answer:

This can create inconsistent business state.

For example:

text

```text
Order saved successfully
Kafka event published
Database transaction rolls back
```

Or the reverse:

text

```text
Database committed
Application crashes before publishing Kafka event
```

A common solution is the Transactional Outbox Pattern.

The application saves the business record and an outbox event in the same database transaction. A separate publisher reads the outbox and publishes events to Kafka.

## Q29. How do you handle duplicate Kafka events?

Answer:

I use an event ID as an idempotency key.

Before applying a business operation, I check whether that event has already been processed.

I also enforce uniqueness at the database level to handle concurrent deliveries.

## Q30. How do you monitor Kafka in production?

Answer:

I monitor:

- Consumer lag.
- Broker availability.
- Under-replicated partitions.
- Producer failures.
- Consumer failures.
- Request latency.
- Throughput.
- Disk utilization.
- Rebalance frequency.
- DLT message count.

Tools include Prometheus, Grafana, Kafka Exporter, JMX metrics, and OpenTelemetry.

# Part 4: Advanced Real-World Architecture Scenarios

## Q31. How do you implement Saga Pattern using Kafka?

Suppose an order requires three operations:

1. Payment.
2. Inventory reservation.
3. Shipping.

If inventory reservation fails after payment succeeds, we must compensate for the payment operation.

This is a distributed transaction problem.

A Saga can be implemented using orchestration or choreography.

The Microservices Dilemma: Saga Choreography vs. Orchestration | by Sharad Bharadwaj | Mar, 2026 | Medium

[isharadbharadwaj.medium.com](<https://isharadbharadwaj.medium.com/the-microservices-dilemma-saga-choreography-vs-orchestration-2ab74b510a21?utm_source=chatgpt.com>)

Example:

text

```text
OrderCreated
     |
     v
PaymentCompleted
     |
     v
InventoryFailed
     |
     v
RefundPayment
     |
     v
OrderCancelled
```

## Q32. How do you implement the Transactional Outbox Pattern?

Answer:

Instead of directly publishing Kafka events inside a database transaction, save both the business record and the event in an outbox table.

Example:

sql

```sql
BEGIN;

INSERT INTO orders(order_id, status)
VALUES ('ORD101', 'CREATED');

INSERT INTO outbox(event_id, event_type, payload)
VALUES ('EVT101', 'OrderCreated', '{...}');

COMMIT;
```

A separate publisher reads the outbox and sends events to Kafka.

This avoids the dual-write problem.

## Q33. How do you handle Kafka messages that arrive out of order?

Answer:

Kafka preserves order within a partition, but business events can still be processed out of order due to multiple producers, retries, or asynchronous processing.

Solutions:

- Use a consistent message key.
- Include an aggregate version or sequence number.
- Validate event ordering in consumers.
- Buffer or defer events when predecessors are missing.
- Make processing idempotent.

## Q34. How do you migrate from one Kafka topic to another without losing messages?

Answer:

I would use a controlled migration approach:

1. Create the new topic.
2. Validate its partitioning and retention configuration.
3. Start a new consumer or replication process.
4. Synchronize existing messages.
5. Verify offsets and message counts.
6. Switch producers and consumers gradually.
7. Monitor failures and lag.
8. Retain a rollback path.

For larger migrations, tools such as MirrorMaker 2 may help.

## Q35. How do you secure Kafka?

Answer:

I use:

- TLS encryption.
- SASL authentication.
- ACL-based authorization.
- Network restrictions.
- Secrets management.
- Credential rotation.
- Encryption of sensitive data where necessary.

# Part 5: Practical Spring Boot Coding Questions

These are common hands-on interview topics.

| No. | Coding question |
| --- | --- |
| 36 | Create a Kafka producer using KafkaTemplate. |
| 37 | Create a Kafka consumer using @KafkaListener. |
| 38 | Implement retry and Dead Letter Topic. |
| 39 | Implement manual offset acknowledgment. |
| 40 | Configure multiple Kafka consumers. |
| 41 | Implement batch message consumption. |
| 42 | Implement Kafka message filtering. |
| 43 | Configure producer idempotence. |
| 44 | Implement Kafka transactions. |
| 45 | Implement Transactional Outbox Pattern. |
| 46 | Implement Kafka tracing using Micrometer and OpenTelemetry. |
| 47 | Implement consumer idempotency using a database. |
| 48 | Implement Kafka message ordering using message keys. |
| 49 | Handle schema evolution using Avro or Protobuf. |
| 50 | Implement Kafka consumer pause and resume. |

# Part 6: Important Scenario Questions for Experienced Developers

These questions test production-level thinking.

| No. | Interview question |
| --- | --- |
| 51 | Your Kafka consumer lag suddenly increases. How will you troubleshoot it? |
| 52 | Your consumer is processing duplicate payment events. How will you fix it? |
| 53 | Kafka broker goes down. What happens to producers and consumers? |
| 54 | Your consumer is stuck processing one particular message. How will you resolve it? |
| 55 | How do you ensure one consumer does not overload your database? |
| 56 | How do you replay messages from Kafka? |
| 57 | How do you handle a failed downstream microservice while consuming Kafka events? |
| 58 | How do you maintain ordering when multiple consumers process events? |
| 59 | How do you handle schema changes without breaking existing consumers? |
| 60 | How do you trace a Kafka event across multiple microservices? |
| 61 | What happens if a consumer commits the offset before processing completes? |
| 62 | What happens if a consumer processes a message but crashes before committing the offset? |
| 63 | How do you achieve reliable event publishing when a database and Kafka are involved? |
| 64 | How do you scale Kafka consumers without increasing database load excessively? |
| 65 | How do you handle a large message payload in Kafka? |

# Part 7: Most Important Kafka Concepts to Revise

## Kafka interview preparation checklist

0 of 24 completed

0%

Core concepts

[ ]Producer and Consumer

[ ]Topics and Partitions

[ ]Offsets

[ ]Consumer Groups

[ ]Replication and ISR

[ ]Leader and Follower

Reliability

[ ]At-least-once delivery

[ ]Idempotency

[ ]Retry and DLT

[ ]Manual acknowledgment

[ ]Producer idempotence

[ ]Kafka Transactions

Advanced architecture

[ ]Saga Pattern

[ ]Transactional Outbox

[ ]Event-driven architecture

[ ]Schema Registry

[ ]Ordering guarantees

[ ]Rebalancing

Spring Boot and production

[ ]KafkaTemplate

[ ]@KafkaListener

[ ]Consumer concurrency

[ ]Batch processing

[ ]Consumer lag monitoring

[ ]OpenTelemetry tracing

## My recommendation: Prepare these 10 questions first

If you have limited preparation time, prioritize these:

1. Consumer Groups and Partitions.
2. Consumer Lag and how to troubleshoot it.
3. Retry and Dead Letter Topics.
4. Idempotency and duplicate message handling.
5. Message ordering.
6. At-least-once vs exactly-once delivery.
7. Transactional Outbox Pattern.
8. Saga Pattern using Kafka.
9. Kafka consumer performance and backpressure.
10. Distributed tracing across Kafka microservices.

Next step: We can practice these as a real technical interview, starting with Q1 and progressing through scenario-based questions, with complete Spring Boot code for the important problems.

---
# Kafka Mock Interview – Q1: Consumer Groups and Partitions

## Q1. Suppose we have:

- One Kafka topic: `order-events`
- 3 partitions: P0, P1, P2
- 5 consumers: C1, C2, C3, C4, C5
- All consumers belong to the same consumer group.

### 1. How will Kafka distribute the three partitions among five consumers?

Kafka assigns one partition to each active consumer until all partitions are assigned.

Example:

Topic: order-events

P0

P1

P2

Consumer Group: payment-group

C1

P0Active

C2

P1Active

C3

P2Active

C4

Idle

C5

Idle

One possible assignment:

- C1 → P0
- C2 → P1
- C3 → P2
- C4 → Idle
- C5 → Idle

The exact assignment depends on the partition assignment strategy.

### 2. What happens to the remaining two consumers?

C4 and C5 remain idle because there are only three partitions available.

Kafka cannot assign the same partition to two consumers within the same consumer group simultaneously.

Important: Increasing consumers beyond the number of partitions does not increase parallel consumption capacity for that topic and group.

### 3. If one active consumer crashes, what happens?

Suppose C2 crashes.

Kafka detects the failure through consumer group coordination and triggers a rebalance.

The unassigned partition P1 is assigned to another available consumer.

Example:

Before failure

- C1 → P0
- C2 → P1 Crashed
- C3 → P2
- C4 → Idle
- C5 → Idle
  After rebalance (one possible assignment)
- C1 → P0
- C3 → P2
- C4 → P1
- C5 → Idle

This process is called Consumer Group Rebalancing.

Kafka resumes consumption from the last committed offset, so messages can be processed again if they were processed but not committed before the crash.

### 4. Can two consumers from the same consumer group read the same partition simultaneously?

No.

Kafka guarantees that a partition is assigned to only one consumer in a consumer group at a time.

However, consumers belonging to different consumer groups can independently read the same partition.

Example:

text

```text
Topic: order-events

Payment Group:
    C1 -> P0
    C2 -> P1
    C3 -> P2

Analytics Group:
    C4 -> P0
    C5 -> P1
    C6 -> P2
```

Both groups can consume the same messages independently.

## Bonus scenario: What happens if we increase partitions from 3 to 6?

Now we have:

- 6 partitions.
- 5 consumers.
- One consumer group.

One possible assignment:

| Consumer | Assigned partitions |
| --- | --- |
| C1 | P0, P1 |
| C2 | P2 |
| C3 | P3 |
| C4 | P4 |
| C5 | P5 |

All five consumers can now participate in consumption.

Important points:

- Increasing partitions can increase parallelism.
- Kafka triggers a rebalance when partition assignments change.
- Existing messages are not automatically redistributed between old and new partitions.
- Increasing partitions can affect key-based ordering because the key-to-partition mapping can change.

## Interview-ready answer

"Kafka distributes partitions among consumers within a consumer group. If a topic has three partitions and five consumers, only three consumers will actively consume messages, while the remaining two stay idle.

If one active consumer crashes, Kafka triggers a rebalance and assigns its partition to another available consumer.

Kafka ensures that one partition is assigned to only one consumer within the same group at a time. However, different consumer groups can independently consume the same partition.

If we increase the partition count to six, all five consumers can participate in processing, potentially improving parallelism."

## Q2. Next interview question – Consumer Lag

IntermediateSuppose your production Kafka system has the following situation:

- Producer sends 50,000 messages per minute.
- Consumer processes only 20,000 messages per minute.
- Consumer lag keeps increasing.
- The application is experiencing slow database responses.

Questions:

1. What is Consumer Lag?
2. Why is the lag increasing?
3. How would you troubleshoot this issue?
4. Would you increase the number of consumers?
5. How would you prevent the consumer from overloading the database?
6. What Kafka and Spring Boot configurations would you change?

I can also provide the complete Spring Boot code solution for this scenario.

---

