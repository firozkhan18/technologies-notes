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
# Q2. Kafka Consumer Lag – Intermediate Interview Answer

This is a very common Kafka production scenario. The interviewer wants to understand whether you can identify a consumer performance bottleneck, troubleshoot database slowness, and scale consumers without overloading downstream systems.

Let's understand it step by step.

## 1. What is Consumer Lag?

Consumer Lag is the difference between the latest offset produced by Kafka and the offset that a consumer has processed or committed.

In simple terms, it means how many messages are waiting to be consumed.

Formula:

$$
Consumer\ Lag = Latest\ Offset - Consumer\ Offset
$$

Example:

- Producer sends 50,000 messages/minute.
- Consumer processes 20,000 messages/minute.
- 30,000 messages/minute remain unprocessed.

Kafka consumer lag

Incoming messages

50,000/min

Processed

20,000/min

Unprocessed growth

30,000/min

# +30,000/min

Assuming constant throughput and no other consumers.

## 2. Why is Consumer Lag Increasing?

The producer is generating messages faster than the consumer can process them.

In this scenario, the primary suspect is slow database responses.

Possible reasons:

1. Slow database queries: Queries take longer due to missing indexes or inefficient SQL.
2. Database connection pool exhaustion: All available connections are occupied.
3. Insufficient consumer instances: Not enough processing capacity.
4. Slow business logic: Heavy calculations or external API calls.
5. Synchronous processing: Each message waits for the previous database operation.
6. Insufficient Kafka partitions: Limits the maximum number of active consumers in a consumer group.

For example:

If processing one message takes 3 milliseconds, processing 50,000 messages per minute may require significantly more parallel processing capacity than currently available.

## 3. How Would You Troubleshoot This Issue?

I would follow a systematic approach.

Step 1: Check consumer lag

Use Kafka consumer group monitoring:

bash

```bash
kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 \
  --describe \
  --group order-consumer-group
```

Check:

- Current offset
- Log end offset
- Consumer lag
- Partition-wise lag

Step 2: Check application performance

Use Spring Boot Actuator and Micrometer.

Monitor:

- Message processing time
- Messages consumed per second
- Consumer error rate
- JVM heap usage
- CPU utilization
- Thread utilization

Step 3: Check database performance

I would investigate:

- Slow SQL queries.
- Missing database indexes.
- Connection pool exhaustion.
- Database CPU and memory.
- Database lock contention.
- Query execution time.

Step 4: Check Kafka infrastructure

Verify:

- Number of partitions.
- Number of consumers.
- Consumer rebalancing.
- Broker health.
- Consumer failures and retries.

Step 5: Identify the bottleneck

If Kafka is healthy but database operations are slow, increasing consumers alone may make the problem worse.

## 4. Would You Increase the Number of Consumers?

Yes, but only after checking Kafka partitions and database capacity.

Kafka has an important rule:

One partition can be assigned to only one consumer within a consumer group at a time.

For example:

Example: 6 Kafka partitions

## P1

Assigned

## P2

Assigned

## P3

Assigned

## P4

Assigned

## P5

Assigned

## P6

Assigned

3 consumers

2 partitions each

6 consumers

1 partition each

8 consumers

2 idle

I would increase consumers gradually and monitor database performance.

For example:

- Start with 3 consumers.
- Increase to 4 or 5.
- Monitor database connections and query latency.
- Continue only if throughput improves without overloading the database.

Adding consumers beyond the partition count will not increase parallelism within that consumer group.

## 5. How Would You Prevent Consumers from Overloading the Database?

This is one of the most important parts of the interview question.

I would implement the following strategies.

### A. Batch database operations

Instead of inserting one record at a time, process messages in batches.

For example:

java

```java
List<Order> orders = new ArrayList<>();

for (ConsumerRecord<String, String> record : records) {
    orders.add(convertToOrder(record.value()));
}

orderRepository.saveAll(orders);
```

This can reduce database round trips, although the optimal batch size depends on the database and transaction cost.

### B. Configure connection pooling

Use HikariCP to control the number of database connections.

properties

```properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
```

This prevents too many concurrent connections from overwhelming the database.

### C. Implement rate limiting

Control how many messages are processed within a given time.

For example, if the database can safely handle 300 inserts per second, limit consumer processing accordingly.

### D. Implement retry with exponential backoff

If the database temporarily fails, retry after increasing intervals.

Example:

- First retry: 1 second.
- Second retry: 2 seconds.
- Third retry: 4 seconds.

Avoid infinite retries and use a Dead Letter Topic (DLT) for messages that cannot be processed.

### E. Use circuit breaker

Using Resilience4j, temporarily stop sending requests to the database when it becomes unhealthy.

This prevents cascading failures.

## 6. What Kafka and Spring Boot Configurations Would You Change?

### Kafka consumer configuration

properties

```properties
spring.kafka.consumer.bootstrap-servers=localhost:9092

spring.kafka.consumer.group-id=order-consumer-group

spring.kafka.consumer.enable-auto-commit=false

spring.kafka.consumer.auto-offset-reset=earliest

spring.kafka.consumer.max-poll-records=100

spring.kafka.listener.ack-mode=manual

spring.kafka.consumer.properties.max.poll.interval.ms=300000

spring.kafka.consumer.properties.session.timeout.ms=45000

spring.kafka.consumer.properties.heartbeat.interval.ms=15000
```

Why these configurations?

| Configuration | Purpose |
| --- | --- |
| enable-auto-commit=false | Control offset commits |
| max-poll-records=100 | Limit records returned per poll |
| max.poll.interval.ms | Allow sufficient processing time |
| ack-mode=manual | Commit after successful processing |
| session.timeout.ms | Detect failed consumers |
| heartbeat.interval.ms | Maintain consumer group membership |

Note: The batch size should be tuned based on processing time and memory. The poll interval must accommodate the longest expected processing cycle.

### Spring Boot listener concurrency

java

```java
@KafkaListener(
    topics = "orders",
    groupId = "order-consumer-group",
    concurrency = "3"
)
public void consume(String message) {

    // Process message
    // Validate order
    // Save to database
}
```

Here, concurrency is set to 3.

I would increase this gradually after checking partition count and database capacity.

### Configure batch listener

properties

```properties
spring.kafka.listener.type=batch
spring.kafka.consumer.max-poll-records=100
```

Example:

java

```java
@KafkaListener(
    topics = "orders",
    groupId = "order-consumer-group"
)
public void consumeBatch(List<String> messages) {

    List<Order> orders = messages.stream()
            .map(this::convertToOrder)
            .toList();

    orderRepository.saveAll(orders);
}
```

This allows multiple messages to be processed together.

Remember to configure appropriate batch acknowledgement and error handling so that failed records are not accidentally lost.

## 7. How Would You Handle Continuous Consumer Lag?

I would implement a combination of:

| Strategy | Benefit |
| --- | --- |
| Increase partitions | More parallelism |
| Increase consumers | Higher processing capacity |
| Batch processing | Fewer database round trips |
| Connection pooling | Controlled DB connections |
| Rate limiting | Protect database |
| Retry with backoff | Handle temporary failures |
| Dead Letter Topic | Isolate failed messages |
| Monitoring and alerts | Detect lag early |

I would also make database writes idempotent to prevent duplicate records when messages are retried.

## 8. Final Interview Answer (What You Should Actually Say)

Here is a concise answer you can give directly in an interview:

"Consumer lag occurs when Kafka consumers are unable to process messages at the same speed at which producers publish them.

In this scenario, the producer generates 50,000 messages per minute, while the consumer processes only 20,000. Therefore, lag increases by approximately 30,000 messages per minute.

First, I would monitor consumer lag using Kafka consumer group commands and identify whether the bottleneck is Kafka, application processing, or the database.

Since the database is responding slowly, I would check slow queries, missing indexes, connection pool exhaustion, and database CPU utilization.

I would not blindly increase the number of consumers because additional consumers could overload the database further.

Instead, I would check the partition count, optimize database queries, implement batch processing, configure HikariCP connection pooling, and introduce rate limiting.

I would also configure manual offset commits, retry with exponential backoff, and a Dead Letter Topic for failed messages.

Finally, I would gradually increase consumer concurrency while monitoring throughput, database performance, and consumer lag.

My goal would be to balance Kafka consumption speed with the database's processing capacity."

## 9. Important Follow-up Interview Questions

Practice these because interviewers frequently ask them after this scenario.

1. What happens if a consumer crashes before committing the offset?
2. What is the difference between `max.poll.records` and `fetch.max.bytes`?
3. What happens if consumer concurrency is greater than the partition count?
4. How do you avoid duplicate database inserts when Kafka retries a message?
5. What is the difference between manual and automatic offset commits?
6. How do you implement a Dead Letter Topic in Spring Kafka?
7. What happens if database processing takes longer than `max.poll.interval.ms`?
8. How would you scale Kafka consumers in Kubernetes?

My recommendation: Pay special attention to questions 3, 4, 6, and 7. They test practical Kafka and Spring Boot production knowledge.

I can also walk you through a complete Spring Boot Kafka Consumer implementation with batch processing, HikariCP, manual acknowledgement, retry, DLT, and database protection for this exact 50,000 messages/minute scenario.

---

# Kafka Consumer Lag – Follow-up Answers + Complete Spring Boot Code

Let's build this as a practical production-style Spring Boot application.

We'll cover two things:

1. Answers to all 8 follow-up interview questions.
2. Complete Spring Boot Kafka consumer implementation with PostgreSQL, batch processing, manual acknowledgement, retry, Dead Letter Topic (DLT), and database connection pooling.

Scenario:

- Producer throughput: 50,000 messages/minute.
- Consumer throughput: 20,000 messages/minute.
- Incoming messages: approximately 833/second.
- Current processing capacity: approximately 333/second.
- Lag growth: approximately 500 messages/second.

The objective is to increase processing capacity while protecting the database.

# Part 1. Answers to follow-up interview questions

## Q1. What happens if a consumer crashes before committing the offset?

Kafka tracks the consumer's committed offset.

Suppose:

- Consumer reads messages 101–110.
- It successfully processes messages 101–105.
- Consumer crashes before committing the offset.
- The last committed offset was 101.

When another consumer takes over the partition, it starts reading from the last committed offset.

Some messages may be processed again.

This creates a possibility of duplicate processing.

How do you solve it?

- Disable automatic offset commits.
- Commit offsets only after successful processing.
- Make database operations idempotent.
- Use a unique message ID or business key.
- Use database constraints to prevent duplicate inserts.

Example:

java

```java
@Transactional
public void saveOrder(Order order) {
    if (!repository.existsById(order.getOrderId())) {
        repository.save(order);
    }
}
```

For stronger protection, enforce a unique database constraint and use an atomic insert/upsert rather than relying only on the existence check.

Interview answer: Kafka generally provides at-least-once processing when using manual commits appropriately. Therefore, I make database operations idempotent to handle duplicate messages.

## Q2. Difference between max.poll.records and fetch.max.bytes?

| Configuration | Purpose |
| --- | --- |
| max.poll.records | Maximum number of records returned by one poll |
| fetch.max.bytes | Maximum amount of data fetched across partitions per fetch request |

Example:

properties

```properties
spring.kafka.consumer.max-poll-records=100
spring.kafka.consumer.properties.fetch.max.bytes=52428800
```

Here:

- A poll returns at most 100 records.
- The fetch response target is 50 MB.

Important: `fetch.max.bytes` is not an absolute guarantee that the broker will never return a larger response. Kafka can return an oversized first record batch to ensure progress.

Interview answer: `max.poll.records` controls record count, while `fetch.max.bytes` controls the fetch response size in bytes.

## Q3. What happens if consumer concurrency is greater than partition count?

Suppose:

- Kafka partitions = 3.
- Consumer concurrency = 6.

Only three consumers can actively receive partitions in that consumer group. The remaining three consumers will be idle.

Example: 3 partitions and 6 consumers

P1

Active

C1

P2

Active

C2

P3

Active

C3

C4

Idle

C5

Idle

C6

Idle

Solution: Increase partition count if more parallelism is required, while considering ordering requirements and database capacity.

## Q4. How do you avoid duplicate database inserts when Kafka retries a message?

Use idempotency.

For example, every order message contains a unique `orderId`.

Database table:

sql

```sql
CREATE TABLE orders (
    order_id VARCHAR(100) PRIMARY KEY,
    customer_name VARCHAR(150),
    amount DECIMAL(12,2)
);
```

Use PostgreSQL upsert:

sql

```sql
INSERT INTO orders(order_id, customer_name, amount)
VALUES (?, ?, ?)
ON CONFLICT (order_id) DO NOTHING;
```

This ensures the same order ID is not inserted twice.

Interview answer: I use a unique business key, database constraints, and idempotent operations to handle Kafka's at-least-once delivery behavior.

## Q5. Difference between manual and automatic offset commits?

| Automatic commit | Manual commit |
| --- | --- |
| Kafka commits offsets automatically | Application controls acknowledgement |
| Easier to configure | More control |
| Risk of committing before processing completes | Can acknowledge after successful processing |
| Less suitable for critical database workflows | Useful for controlled processing |

Configuration:

properties

```properties
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.listener.ack-mode=manual
```

Example:

java

```java
@KafkaListener(topics = "orders")
public void consume(
        String message,
        Acknowledgment acknowledgment) {

    orderService.process(message);

    acknowledgment.acknowledge();
}
```

If processing fails, do not acknowledge the message.

## Q6. How do you implement Dead Letter Topic (DLT) in Spring Kafka?

A DLT stores messages that could not be processed successfully after the configured retry attempts.

Example flow:

orders topic

Kafka consumer

Process database operation

SuccessCommit offset

FailureRetry

DLT

Spring Kafka provides `DefaultErrorHandler` and `DeadLetterPublishingRecoverer`.

We'll implement this in the complete code below.

## Q7. What happens if database processing takes longer than max.poll.interval.ms?

Kafka considers the consumer unresponsive if it does not call `poll()` within the configured maximum poll interval.

For example:

properties

```properties
spring.kafka.consumer.properties.max.poll.interval.ms=300000
```

This is five minutes.

If processing takes longer than five minutes:

- Consumer can leave the consumer group.
- Kafka may trigger a rebalance.
- Partitions may be assigned to other consumers.
- Duplicate processing may occur.

Solution:

- Reduce processing time.
- Use batch database operations.
- Tune `max.poll.records`.
- Configure `max.poll.interval.ms` based on worst-case processing time.
- Avoid unbounded processing inside the listener.

## Q8. How would you scale Kafka consumers in Kubernetes?

I would scale consumers using:

1. Multiple application replicas.
2. Kafka partitions.
3. Consumer lag monitoring.
4. Horizontal Pod Autoscaler (HPA) or Kafka-lag-based autoscaling.
5. Database connection limits.

Example:

yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-consumer
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-consumer
  template:
    metadata:
      labels:
        app: order-consumer
    spec:
      containers:
        - name: consumer
          image: order-consumer:latest
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              cpu: "2"
              memory: "1Gi"
```

Important: More pods do not automatically mean higher throughput. Total active consumers are still constrained by partition count, and database capacity must be considered.

# Part 2. Complete Spring Boot Kafka Consumer Code

## 1. Technology stack

We'll use:

| Technology | Purpose |
| --- | --- |
| Java 17 | Programming language |
| Spring Boot 3.4 | Application framework |
| Spring Kafka | Kafka integration |
| PostgreSQL | Database |
| HikariCP | Database connection pooling |
| JdbcTemplate | Batch database inserts |
| Jackson | JSON conversion |
| Kafka DLT | Failed message handling |
| Micrometer | Monitoring |

### Project structure

kafka-consumer-app

src/main/java/com/example/kafka

config/KafkaConsumerConfig.java

config/KafkaErrorConfig.java

controller/OrderController.java

dto/OrderMessage.java

entity/Order.java

listener/OrderConsumer.java

service/OrderService.java

repository/OrderRepository.java

KafkaConsumerApplication.java

src/main/resources

application.properties

pom.xml

docker-compose.yml

## 2. Maven dependencies

pom.xml

xml

```xml

<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.12</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>kafka-consumer-app</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>

        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.kafka</groupId>
            <artifactId>spring-kafka-test</artifactId>
            <scope>test</scope>
        </dependency>

    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>
```

## 3. Application configuration

application.properties

properties

```properties

spring.application.name=kafka-consumer-app

# Kafka configuration
spring.kafka.bootstrap-servers=localhost:9092

spring.kafka.consumer.group-id=order-consumer-group
spring.kafka.consumer.enable-auto-commit=false
spring.kafka.consumer.auto-offset-reset=earliest

# Batch processing
spring.kafka.consumer.max-poll-records=100

spring.kafka.consumer.properties.max.poll.interval.ms=300000
spring.kafka.consumer.properties.session.timeout.ms=45000
spring.kafka.consumer.properties.heartbeat.interval.ms=15000

spring.kafka.listener.type=batch
spring.kafka.listener.ack-mode=manual_immediate
spring.kafka.listener.concurrency=3

# Producer configuration for DLT
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer

# Database configuration
spring.datasource.url=jdbc:postgresql://localhost:5432/orderdb
spring.datasource.username=postgres
spring.datasource.password=postgres
spring.datasource.driver-class-name=org.postgresql.Driver

# Hikari connection pool
spring.datasource.hikari.maximum-pool-size=15
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1800000

# Actuator
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=always
```

Important: We use 3 consumer threads and a maximum database pool size of 15.

The pool size is shared across all threads in the application. It must also account for other database users and application workloads.

## 4. Main application class

KafkaConsumerApplication.java

java

```java

package com.example.kafka;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class KafkaConsumerApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            KafkaConsumerApplication.class, args
        );
    }
}
```

## 5. Create Order DTO

dto/OrderMessage.java

java

```java

package com.example.kafka.dto;

import java.math.BigDecimal;

public record OrderMessage(
    String orderId,
    String customerName,
    BigDecimal amount
) {}
```

Example Kafka message:

json

```json
{
  "orderId": "ORD101",
  "customerName": "Rahul",
  "amount": 2500.00
}
```

## 6. Create database table

PostgreSQL SQL

sql

```sql

CREATE DATABASE orderdb;

CREATE TABLE orders (
    order_id VARCHAR(100) PRIMARY KEY,
    customer_name VARCHAR(150) NOT NULL,
    amount DECIMAL(12,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

The primary key ensures duplicate order IDs cannot be inserted.

## 7. Repository layer

repository/OrderRepository.java

We'll use `JdbcTemplate` for efficient batch insertion.

java

```java

package com.example.kafka.repository;

import com.example.kafka.dto.OrderMessage;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public class OrderRepository {

    private final JdbcTemplate jdbcTemplate;

    public OrderRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void saveAll(List<OrderMessage> orders) {

        String sql = """
            INSERT INTO orders
            (order_id, customer_name, amount)
            VALUES (?, ?, ?)
            ON CONFLICT (order_id) DO NOTHING
            """;

        jdbcTemplate.batchUpdate(
            sql,
            orders,
            100,
            (ps, order) -> {
                ps.setString(1, order.orderId());
                ps.setString(2, order.customerName());
                ps.setBigDecimal(3, order.amount());
            }
        );
    }
}
```

Why JdbcTemplate batchUpdate?

Instead of making 100 individual database calls, we execute a batch of records.

This reduces database round trips and improves throughput.

## 8. Service layer

service/OrderService.java

java

```java

package com.example.kafka.service;

import com.example.kafka.dto.OrderMessage;
import com.example.kafka.repository.OrderRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Transactional
    public void processOrders(List<OrderMessage> orders) {

        if (orders == null || orders.isEmpty()) {
            return;
        }

        orderRepository.saveAll(orders);

        System.out.println(
            "Successfully processed batch: " + orders.size()
        );
    }
}
```

The transaction ensures the batch is committed as a unit.

If a database operation fails, the transaction rolls back and the listener can retry the batch.

## 9. Kafka consumer configuration

config/KafkaConsumerConfig.java

java

```java

package com.example.kafka.config;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.common.serialization.StringDeserializer;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.ConcurrentKafkaListenerContainerFactory;
import org.springframework.kafka.core.ConsumerFactory;
import org.springframework.kafka.core.DefaultKafkaConsumerFactory;
import org.springframework.boot.autoconfigure.kafka.KafkaProperties;

import java.util.Map;

@Configuration
public class KafkaConsumerConfig {

    @Bean
    public ConsumerFactory<String, String> consumerFactory(
            KafkaProperties kafkaProperties) {

        Map<String, Object> props =
                kafkaProperties.buildConsumerProperties();

        props.put(
            ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class
        );

        props.put(
            ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG,
            StringDeserializer.class
        );

        props.put(
            ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG,
            false
        );

        return new DefaultKafkaConsumerFactory<>(props);
    }

    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, String>
            kafkaListenerContainerFactory(
                ConsumerFactory<String, String> consumerFactory) {

        ConcurrentKafkaListenerContainerFactory<String, String>
                factory =
                new ConcurrentKafkaListenerContainerFactory<>();

        factory.setConsumerFactory(consumerFactory);

        factory.setBatchListener(true);

        factory.setConcurrency(3);

        factory.getContainerProperties()
                .setAckMode(
                    org.springframework.kafka.listener
                        .ContainerProperties.AckMode.MANUAL_IMMEDIATE
                );

        return factory;
    }
}
```

This configuration creates three concurrent consumer threads, with batch consumption enabled.

## 10. Kafka consumer listener

listener/OrderConsumer.java

java

```java

package com.example.kafka.listener;

import com.example.kafka.dto.OrderMessage;
import com.example.kafka.service.OrderService;

import com.fasterxml.jackson.databind.ObjectMapper;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.support.Acknowledgment;

import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class OrderConsumer {

    private final OrderService orderService;
    private final ObjectMapper objectMapper;

    public OrderConsumer(
            OrderService orderService,
            ObjectMapper objectMapper) {

        this.orderService = orderService;
        this.objectMapper = objectMapper;
    }

    @KafkaListener(
        topics = "orders",
        groupId = "order-consumer-group",
        containerFactory = "kafkaListenerContainerFactory"
    )
    public void consume(
            List<String> messages,
            Acknowledgment acknowledgment) throws Exception {

        List<OrderMessage> orders = messages.stream()
            .map(this::convertMessage)
            .toList();

        // Process the complete batch
        orderService.processOrders(orders);

        // Acknowledge only after successful DB transaction
        acknowledgment.acknowledge();

        System.out.println(
            "Batch acknowledged: " + orders.size()
        );
    }

    private OrderMessage convertMessage(String message) {

        try {
            return objectMapper.readValue(
                message,
                OrderMessage.class
            );
        } catch (Exception ex) {
            throw new IllegalArgumentException(
                "Invalid order message", ex
            );
        }
    }
}
```

Important production behavior:

- If all records are processed successfully, acknowledge the batch.
- If database processing fails, the exception propagates to Kafka's error handler.
- If the consumer crashes before acknowledgement, records may be delivered again.
- The database's unique constraint and idempotent insert protect against duplicate orders.

This simple batch implementation retries the batch as a unit. For high-volume production systems, you can refine it with per-record failure handling to avoid retrying already successful records.

## 11. Retry and Dead Letter Topic configuration

config/KafkaErrorConfig.java

This is where we handle temporary database failures and permanently failed messages.

java

```java

package com.example.kafka.config;

import org.apache.kafka.clients.consumer.ConsumerRecord;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.listener.DefaultErrorHandler;
import org.springframework.kafka.listener.DeadLetterPublishingRecoverer;

import org.springframework.util.backoff.ExponentialBackOffWithMaxRetries;

@Configuration
public class KafkaErrorConfig {

    @Bean
    public DefaultErrorHandler errorHandler(
            KafkaTemplate<String, String> kafkaTemplate) {

        DeadLetterPublishingRecoverer recoverer =
            new DeadLetterPublishingRecoverer(
                kafkaTemplate,
                (record, exception) ->
                    new org.apache.kafka.common.TopicPartition(
                        record.topic() + ".DLT",
                        record.partition()
                    )
            );

        ExponentialBackOffWithMaxRetries backOff =
            new ExponentialBackOffWithMaxRetries(3);

        backOff.setInitialInterval(1000);
        backOff.setMultiplier(2.0);
        backOff.setMaxInterval(10000);

        DefaultErrorHandler handler =
            new DefaultErrorHandler(recoverer, backOff);

        // Commit recovered records after successful DLT publishing
        handler.setCommitRecovered(true);

        // Required when using MANUAL_IMMEDIATE acknowledgement
        handler.setAckAfterHandle(true);

        return handler;
    }
}
```

Spring Kafka's listener container detects this `DefaultErrorHandler` bean and uses it as its error handler.

Retry behavior:

Initial processing

Failed

1. Retry 1
   Wait approximately 1 second.
2. Retry 2
   Wait approximately 2 seconds.
3. Retry 3
   Wait approximately 4 seconds.
4. Retries exhausted
   Send to orders.DLT

This configuration retries the batch as a unit for ordinary batch-listener exceptions. For production, use record-aware batch failure handling if you need to isolate only the failed record.

Also, create the DLT with at least as many partitions as the source topic because this recoverer routes a failed record to the corresponding partition.

## 12. Create Kafka topics

You need two topics:

- `orders`
- `orders.DLT`

You can create them with Kafka commands:

bash

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic orders \
  --partitions 6 \
  --replication-factor 1
```

bash

```bash
kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic orders.DLT \
  --partitions 6 \
  --replication-factor 1
```

For a real production cluster, use an appropriate replication factor, commonly 3, depending on broker count and availability requirements.

## 13. Producer API for testing

Let's create a REST API to publish orders into Kafka.

controller/OrderController.java

java

```java

package com.example.kafka.controller;

import com.example.kafka.dto.OrderMessage;
import com.fasterxml.jackson.databind.ObjectMapper;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final KafkaTemplate<String, String> kafkaTemplate;
    private final ObjectMapper objectMapper;

    public OrderController(
            KafkaTemplate<String, String> kafkaTemplate,
            ObjectMapper objectMapper) {

        this.kafkaTemplate = kafkaTemplate;
        this.objectMapper = objectMapper;
    }

    @PostMapping
    public String publishOrder(
            @RequestBody OrderMessage order) throws Exception {

        String message = objectMapper.writeValueAsString(order);

        kafkaTemplate.send(
            "orders",
            order.orderId(),
            message
        );

        return "Order sent to Kafka: " + order.orderId();
    }
}
```

## 14. Docker Compose

You can run Kafka and PostgreSQL locally using Docker Compose.

docker-compose.yml

yaml

```yaml

services:

  kafka:
    image: apache/kafka:3.9.1
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk

  postgres:
    image: postgres:16
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: orderdb
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Start the infrastructure:

bash

```bash
docker compose up -d
```

The Kafka and PostgreSQL services will be available on localhost.

## 15. How to test the complete application

Step 1: Start the application

bash

```bash
mvn clean install
mvn spring-boot:run
```

Step 2: Publish an order

bash

```bash
curl -X POST http://localhost:8080/orders \
-H "Content-Type: application/json" \
-d '{
  "orderId": "ORD101",
  "customerName": "Rahul",
  "amount": 2500.00
}'
```

Step 3: Check database records

sql

```sql
SELECT * FROM orders;
```

Step 4: Check consumer group lag

bash

```bash
kafka-consumer-groups.sh \
--bootstrap-server localhost:9092 \
--describe \
--group order-consumer-group
```

Step 5: Check the DLT

bash

```bash
kafka-console-consumer.sh \
--bootstrap-server localhost:9092 \
--topic orders.DLT \
--from-beginning
```

Step 6: Check Spring Boot health

Open:

`http://localhost:8080/actuator/health`

You can also inspect metrics at:

`http://localhost:8080/actuator/metrics`

## 16. Important production correction

Because we created our own `ConcurrentKafkaListenerContainerFactory`, explicitly attach the error handler to it.

Update the factory method in `KafkaConsumerConfig.java`:

java

```java
@Bean
public ConcurrentKafkaListenerContainerFactory<String, String>
        kafkaListenerContainerFactory(
            ConsumerFactory<String, String> consumerFactory,
            DefaultErrorHandler errorHandler) {

    var factory =
        new ConcurrentKafkaListenerContainerFactory<String, String>();

    factory.setConsumerFactory(consumerFactory);
    factory.setBatchListener(true);
    factory.setConcurrency(3);

    factory.setCommonErrorHandler(errorHandler);

    factory.getContainerProperties().setAckMode(
        org.springframework.kafka.listener.ContainerProperties
            .AckMode.MANUAL_IMMEDIATE
    );

    return factory;
}
```

Without this connection, the custom listener factory would not use the error handler we created.

Also, for production:

- Configure Kafka producer delivery acknowledgements and retries for reliable DLT publishing.
- Monitor DLT publishing failures.
- Use a dedicated strategy for poison messages rather than retrying them indefinitely.
- Consider per-record batch failure handling.
- Ensure the database transaction completes before acknowledging Kafka.

# Part 3. How would you handle 50,000 messages per minute?

Now let's discuss the actual capacity problem.

Our target is:

Producer throughput

# 833/s

Current consumer throughput

# 333/s

Required improvement

# 2.5×

Lag growth

# 500/s

My optimization strategy:

| Optimization | Objective |
| --- | --- |
| 6 Kafka partitions | Enable parallel consumption |
| 3–6 consumer threads | Increase processing capacity |
| Batch size 100 | Reduce database round trips |
| HikariCP pool 15 | Control DB connections |
| Idempotent inserts | Avoid duplicates |
| Retry + DLT | Handle failures |
| Rate limiting | Protect database |

These are starting values, not guaranteed capacity settings. Benchmark them against actual database performance.

Important: If the database can safely process only 500 records/second, increasing consumers to achieve 833 records/second will simply move the bottleneck to the database. You must either optimize the database or reduce incoming work through controlled buffering and backpressure.

## Part 4. Monitoring in production

I would monitor these metrics:

| Metric | What it tells us |
| --- | --- |
| Kafka consumer lag | Backlog size |
| Records consumed/sec | Consumer throughput |
| DB query latency | Database performance |
| Hikari active connections | Connection utilization |
| Hikari pending threads | Connection pool pressure |
| Consumer errors | Processing failures |
| DLT message count | Failed messages |

Useful Spring Boot endpoints:

- `/actuator/health`
- `/actuator/metrics`
- `/actuator/prometheus` (with the Prometheus registry dependency)

# Part 5. Interview preparation – Test yourself

Kafka interview quiz

0/5 answered

1. Producer sends 50,000 messages/minute and consumer processes 20,000. How much does lag increase per minute?

20,000

30,000

50,000

70,000

2. You have 6 partitions and 10 consumers in one group. How many consumers can actively consume partitions?

10

6

4

16

3. Why use enable-auto-commit=false?

Increase producer speed

Control offset commits after processing

Increase partitions

Disable retries

4. What protects the database from duplicate Kafka deliveries?

More consumers

Unique key and idempotent writes

Increasing poll interval

Increasing partitions

5. What happens after retries are exhausted?

Delete the message

Restart Kafka

Send it to a DLT

Increase database pool

 Submit answers

My final interview advice: Don't say that you will simply increase the number of Kafka consumers. Explain that you will first identify the bottleneck, measure database capacity, optimize batch processing, and then scale consumers according to partition count and downstream capacity.

That answer demonstrates practical production-level Kafka and Spring Boot knowledge.

---
# Real-Time Scenario-Based Interview Questions – Java, Spring Boot, Microservices & Kafka

Let's move from theoretical questions to real production problems.

These are the types of questions asked in intermediate to senior Java Developer interviews, especially when interviewers want to know how you handle production incidents, performance issues, failures, and system design.

I'll structure this like an actual technical interview.

## 1. Kafka – Real-time production scenarios

High priority| No. | Interview scenario | Difficulty |
| --- | --- | --- |
| 1 | Consumer lag continuously increases in production. | Intermediate |
| 2 | Kafka consumer processes the same message multiple times. | Intermediate |
| 3 | Consumer crashes after database insert but before offset commit. | Advanced |
| 4 | One Kafka partition has significantly more messages than others. | Advanced |
| 5 | Kafka broker goes down while producers are publishing messages. | Advanced |
| 6 | Database is down but Kafka continues receiving messages. | Intermediate |
| 7 | Consumer is processing messages slowly after deployment. | Intermediate |
| 8 | Messages are coming out of order. How do you fix this? | Advanced |
| 9 | DLT is continuously receiving failed messages. | Advanced |
| 10 | Kafka consumer group keeps rebalancing. | Advanced |

## 2. Spring Boot – Real-time production scenarios

| No. | Interview scenario | Difficulty |
| --- | --- | --- |
| 11 | Spring Boot API suddenly takes 10 seconds to respond. | Intermediate |
| 12 | Application memory keeps increasing and eventually crashes. | Advanced |
| 13 | HikariCP connection pool is exhausted. | Intermediate |
| 14 | Multiple requests create duplicate database records. | Intermediate |
| 15 | Application works locally but fails in production. | Intermediate |
| 16 | API receives 10,000 requests per second. | Advanced |
| 17 | One REST API is calling multiple downstream services, and one service is slow. | Advanced |
| 18 | Spring Boot application suddenly starts returning HTTP 500 errors. | Intermediate |
| 19 | How do you prevent multiple threads from updating the same record? | Advanced |
| 20 | How do you implement retry without creating duplicate transactions? | Advanced |

## 3. Microservices – Real-time production scenarios

| No. | Interview scenario | Difficulty |
| --- | --- | --- |
| 21 | Payment service succeeds but order service fails. | Advanced |
| 22 | One microservice is unavailable. How does the system continue working? | Intermediate |
| 23 | Two microservices need to update related databases. | Advanced |
| 24 | How do you handle distributed transactions? | Advanced |
| 25 | API Gateway becomes unavailable. | Advanced |
| 26 | How do you trace one request across five microservices? | Intermediate |
| 27 | One downstream service responds slowly and causes cascading failures. | Advanced |
| 28 | How do you prevent duplicate payment processing? | Advanced |
| 29 | How do you implement service-to-service authentication? | Advanced |
| 30 | How do you deploy a new version without downtime? | Advanced |

## 4. Database and performance scenarios

| No. | Interview scenario | Difficulty |
| --- | --- | --- |
| 31 | SQL query takes 15 seconds in production. | Intermediate |
| 32 | Database CPU suddenly reaches 100%. | Advanced |
| 33 | Deadlock occurs between two transactions. | Advanced |
| 34 | Millions of records need to be processed efficiently. | Advanced |
| 35 | Database connection pool is exhausted during peak traffic. | Intermediate |
| 36 | How do you implement pagination for millions of records? | Intermediate |
| 37 | One table has 100 million records. How do you improve query performance? | Advanced |
| 38 | Two users update the same order simultaneously. | Advanced |

# Part 2. Let's start a real interview simulation

I'll give you one production scenario at a time. You answer as if you're sitting in front of an interviewer.

I'll evaluate your answer based on:

- Technical correctness.
- Real-world troubleshooting.
- Java and Spring Boot implementation.
- Kafka and database understanding.
- Production-level problem-solving.

## Scenario 1 – Payment Processing Failure

Intermediate to AdvancedPayment Infrastructure Scalability Case Study: 99.99% Uptime in 6 Weeks | SAMFA Digital

[samfa.online](<https://samfa.online/case-studies?utm_source=chatgpt.com>)

You are working on an e-commerce application with the following microservices:

- Order Service
- Payment Service
- Inventory Service
- Notification Service
- Kafka

Production situation:

A customer places an order for ₹5,000.

The following happens:

1. Order Service creates the order successfully.
2. Payment Service deducts ₹5,000 from the customer's account.
3. Payment Service publishes a success event to Kafka.
4. Kafka message is not consumed by Order Service because the consumer crashes.
5. Order Service still shows the payment status as PENDING.
6. The customer retries the payment because the UI shows a pending status.

Now the customer may get charged twice.

### Interview questions

Q1. What is the root cause of this problem?

Q2. How would you prevent duplicate payment processing?

Q3. How would you ensure that a payment success event is not lost?

Q4. What happens if Payment Service succeeds but Kafka publishing fails?

Q5. How would you implement idempotency in Spring Boot?

Q6. Would you use Saga Pattern or distributed transactions? Why?

Q7. How would you reconcile payment status if Kafka consumer crashes?

Your interview answer

Try answering all seven questions as if explaining your production solution to a technical interviewer.

Show hint  Submit answer

## 5\. Recommended preparation order

I recommend this sequence:

1. Kafka Consumer Lag and performance.
2. Duplicate message and idempotency.
3. Payment failure and Saga Pattern.
4. Database connection pool exhaustion.
5. REST API performance degradation.
6. Microservice failure and circuit breaker.
7. Kafka retry and DLT.
8. Distributed transaction and Outbox Pattern.
9. Memory leak and JVM troubleshooting.
10. Production deployment and zero downtime.

Our approach: For every scenario, we'll cover the problem, root cause, troubleshooting steps, architecture, Spring Boot code, and the exact answer you should give in an interview.
