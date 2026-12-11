# Kafka Architecture and Advanced Scenarios (18–22)

These are important Kafka interview questions, especially for Senior Java Developer, Backend Developer, and Microservices Architect roles.

## 18. What is the difference between At-Most-Once, At-Least-Once, and Exactly-Once processing?

These three delivery semantics define how many times a message can be processed.

### Comparison

| Semantics | Meaning | Message loss | Duplicate processing |
| --- | --- | --- | --- |
| At-most-once | Process message zero or one time | Possible | No |
| At-least-once | Process message one or more times | Avoided under normal retry assumptions | Possible |
| Exactly-once | Effectively process the result once | Prevented within supported transaction boundaries | No duplicate committed result |

### 1. At-Most-Once

- Consumer commits the offset before processing the message.
- If the application crashes after committing the offset but before processing, the message is lost.

Example:

java

```java
consumer.commitSync();

processMessage(record);
```

Use case: Metrics, logs, or non-critical events where occasional data loss is acceptable.

### 2. At-Least-Once

- Consumer processes the message first.
- After successful processing, it commits the offset.
- If the consumer crashes before committing, Kafka delivers the message again.

java

```java
processMessage(record);

consumer.commitSync();
```

Problem: Duplicate processing can happen.

Solution: Make consumers idempotent.

For example, before processing a payment event, check whether its transaction ID has already been processed.

### 3. Exactly-Once

Exactly-once processing ensures that a message's result is committed only once within the supported transactional boundary.

Kafka supports this using:

- Idempotent producer.
- Kafka transactions.
- Transactional producer IDs.
- Consumer isolation level `read_committed`.

Example:

java

```java
producer.initTransactions();

try {
    producer.beginTransaction();

    producer.send(new ProducerRecord<>(
        "orders",
        "order-101",
        "Order Created"
    ));

    producer.commitTransaction();

} catch (Exception e) {
    producer.abortTransaction();
}
```

For consuming and producing Kafka messages atomically:

java

```java
producer.initTransactions();

while (true) {
    ConsumerRecords<String, String> records =
        consumer.poll(Duration.ofMillis(100));

    producer.beginTransaction();

    try {
        for (ConsumerRecord<String, String> record : records) {
            producer.send(new ProducerRecord<>(
                "processed-orders",
                record.key(),
                record.value()
            ));
        }

        producer.sendOffsetsToTransaction(
            getOffsets(records),
            consumer.groupMetadata()
        );

        producer.commitTransaction();

    } catch (Exception e) {
        producer.abortTransaction();
    }
}
```

Important interview point: Kafka exactly-once semantics do not automatically guarantee exactly-once updates to an external database. External systems need their own transaction coordination or idempotency mechanism.

## 19. Payment service updates a database and publishes an event to Kafka. Database transaction succeeds, but Kafka publishing fails. How would you solve this?

This is a classic Dual Write Problem.

Consider this flow:

Payment Service

1. Update Database

Success

2. Publish Kafka Event

Failure

Database updated, but Kafka event is missing.

### Why does this happen?

Because the database and Kafka maintain separate transactions.

A successful database transaction does not guarantee a successful Kafka publish.

### Solution: Transactional Outbox Pattern

Instead of publishing directly to Kafka, save the event in an outbox table as part of the same database transaction.

The flow becomes:

Payment Service

Single Database Transaction

Payment TableOutbox Table

Outbox Publisher / CDC

Kafka Topic

Downstream Consumers

Even if Kafka is unavailable, the event remains safely stored in the database and can be published later.

Interview answer: I would use the Transactional Outbox Pattern to avoid inconsistencies between database updates and Kafka publishing.

## 20. How would you implement the Transactional Outbox Pattern?

Let's understand with a practical Spring Boot example.

### Step 1: Create an Outbox Table

sql

```sql
CREATE TABLE outbox_events (
    id UUID PRIMARY KEY,
    aggregate_id VARCHAR(100),
    event_type VARCHAR(100),
    payload JSON,
    status VARCHAR(20),
    created_at TIMESTAMP,
    published_at TIMESTAMP
);
```

### Step 2: Update Payment and Save Event Together

Both operations must execute in the same database transaction.

java

```java
@Service
@RequiredArgsConstructor
public class PaymentService {

    private final PaymentRepository paymentRepository;
    private final OutboxRepository outboxRepository;

    @Transactional
    public void processPayment(Payment payment) {

        payment.setStatus("SUCCESS");

        paymentRepository.save(payment);

        OutboxEvent event = new OutboxEvent();

        event.setId(UUID.randomUUID());
        event.setAggregateId(payment.getId());
        event.setEventType("PAYMENT_SUCCESS");
        event.setPayload(
            "{\"paymentId\":\"" + payment.getId() + "\"}"
        );
        event.setStatus("PENDING");

        outboxRepository.save(event);
    }
}
```

Now:

- If the transaction succeeds, both payment and outbox records are saved.
- If the transaction fails, both are rolled back.
- Kafka availability does not affect the database transaction.

### Step 3: Publish Outbox Events to Kafka

A background publisher periodically reads pending events.

java

```java
@Component
@RequiredArgsConstructor
public class OutboxPublisher {

    private final OutboxRepository repository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    @Scheduled(fixedDelay = 5000)
    public void publishEvents() {

        List<OutboxEvent> events =
            repository.findByStatus("PENDING");

        for (OutboxEvent event : events) {

            try {
                kafkaTemplate.send(
                    "payment-events",
                    event.getAggregateId(),
                    event.getPayload()
                ).get();

                event.setStatus("PUBLISHED");
                event.setPublishedAt(LocalDateTime.now());

                repository.save(event);

            } catch (Exception e) {
                // Keep event pending for retry
            }
        }
    }
}
```

Simplified demonstration. Production implementations need concurrency control, efficient batching, retries, monitoring, and appropriate transaction handling.

### Step 4: Handle Duplicate Events

Consider this scenario:

1. Publisher sends the event successfully to Kafka.
2. Application crashes before marking the outbox record as published.
3. Application restarts.
4. The same event gets published again.

Therefore, outbox publishing normally provides at-least-once delivery, not automatically exactly-once delivery.

Solution:

- Assign a unique event ID.
- Consumers maintain processed event IDs.
- Ignore events that have already been processed.
- Use database constraints to enforce idempotency.

### Step 5: Consider CDC with Debezium

For large-scale applications, use Change Data Capture (CDC).

Debezium meets Quarkus

[debezium.io](<https://debezium.io/blog/2019/03/14/debezium-meets-quarkus/?utm_source=chatgpt.com>)

Instead of polling the outbox table:

- Debezium monitors database transaction logs.
- It detects newly inserted outbox records.
- Kafka Connect publishes those events to Kafka.
- Events are delivered without continuously polling the database.

Interview point: For production microservices, I would consider the Outbox Pattern with Debezium because it reduces polling overhead and provides reliable event publishing.

## 21. What happens when a Kafka leader partition goes down?

Kafka partitions have:

- One leader replica.
- One or more follower replicas.

All reads and writes normally go through the leader.

Example: Replication factor = 3.

Before leader failure

LeaderBroker 1

Partition 0

FollowerBroker 2

Partition 0

FollowerBroker 3

Partition 0

After Broker 1 fails

DownBroker 1

New LeaderBroker 2

FollowerBroker 3

### What happens internally?

1. Kafka detects that the broker hosting the leader is unavailable.
2. The Kafka controller detects the failure.
3. It elects a new leader from eligible in-sync replicas (ISR).
4. Producers and consumers discover the new leader through metadata updates.
5. Processing resumes after the partition becomes available.

### What is ISR?

ISR stands for In-Sync Replicas.

These are replicas that are sufficiently caught up with the leader according to Kafka's replication rules.

Example:

properties

```properties
replication.factor=3
```

Suppose:

- Broker 1 = Leader
- Broker 2 = Follower (ISR)
- Broker 3 = Follower (ISR)

If Broker 1 fails, Broker 2 or Broker 3 can become the new leader.

### What if no ISR replica is available?

If unclean leader election is disabled (the safe default), Kafka may leave the partition unavailable rather than electing an out-of-sync replica.

If unclean leader election is enabled, an out-of-sync replica may become leader, potentially causing data loss.

Interview answer: Kafka provides fault tolerance through replication and leader election. If the leader fails, an eligible ISR replica becomes the new leader, allowing the partition to resume operations.

## 22. How do replication factor and min.insync.replicas affect message durability?

These two configurations are important for preventing data loss.

### 1. Replication Factor

Replication factor defines how many copies of a partition Kafka maintains across brokers.

Example:

properties

```properties
replication.factor=3
```

This means:

- One leader replica.
- Two follower replicas.
- Three total copies of partition data.

Higher replication improves fault tolerance but requires more storage and replication traffic.

### 2. min.insync.replicas

Defines the minimum number of replicas that must be in sync for a producer write to be accepted when using `acks=all`.

Example:

properties

```properties
min.insync.replicas=2
```

If replication factor is 3 and minimum ISR is 2:

- At least two replicas must be in sync.
- If only one replica remains in ISR, the broker rejects writes with `NotEnoughReplicasException` or a related replication error.

### 3. How acks affects durability

Producer configuration:

properties

```properties
acks=all
```

This means the producer waits for acknowledgment from all currently in-sync replicas, subject to the configured minimum ISR requirement.

Let's compare:

| Configuration | Behavior |
| --- | --- |
| `acks=0` | No broker acknowledgment |
| `acks=1` | Leader acknowledges the write |
| `acks=all` | Waits for all current ISR replicas |

### 4. Practical Example

Suppose:

properties

```properties
replication.factor=3
min.insync.replicas=2
```

Producer:

properties

```properties
acks=all
```

Consider the following scenarios:

| Available ISR | Result |
| --- | --- |
| 3 replicas | Write succeeds |
| 2 replicas | Write succeeds |
| 1 replica | Write rejected |

Durability scenario

Scenario A: 3 ISR

Write accepted

Scenario B: 2 ISR

Write accepted

Scenario C: 1 ISR

Write rejected

### Recommended production configuration

For critical payment and order events:

Broker/topic configuration:

properties

```properties
replication.factor=3
min.insync.replicas=2
```

Producer configuration:

properties

```properties
acks=all
enable.idempotence=true
retries=2147483647
```

This provides:

- Replication across brokers.
- Protection against acknowledging writes with insufficient in-sync replicas.
- Producer retry support.
- Protection against duplicate writes caused by producer retries.

Note that replication and ISR settings improve durability but do not guarantee protection against every possible correlated broker or infrastructure failure.

## Final Interview Revision

| Question | Key concept to remember |
| --- | --- |
| 18\. Delivery semantics | At-most-once, at-least-once, exactly-once |
| 19\. DB success, Kafka failure | Dual Write Problem |
| 20\. Reliable event publishing | Transactional Outbox + CDC |
| 21\. Leader failure | ISR + Leader Election |
| 22\. Message durability | Replication Factor + min.insync.replicas + acks=all |

## Five important follow-up questions interviewers may ask

1. What is the difference between Kafka idempotent producer and transactional producer?
2. What happens if the Outbox Publisher crashes after publishing but before updating the outbox status?
3. What is the difference between ISR and OSR?
4. What happens if all Kafka replicas go down?
5. How would you prevent duplicate payment processing when Kafka delivers the same event multiple times?

My recommendation: Pay particular attention to questions 19 and 20. Explaining the Dual Write Problem, Transactional Outbox, CDC, retries, and idempotent consumers with a real payment-service example demonstrates strong microservices architecture knowledge.

---

