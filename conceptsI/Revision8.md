## System Design Interview Questions (19–30) – Answers

### 19. What happens if Redis goes down?

Key concept: Cache Resilience

If Redis goes down, the application should continue working using the primary database instead of depending entirely on the cache.

- Implement cache fallback to the database.
- Use cache timeouts to avoid waiting indefinitely.
- Apply circuit breakers to prevent excessive Redis calls.
- Use Redis Sentinel or Redis Cluster for high availability.
- Implement cache warming after recovery.
- Protect the database from sudden traffic spikes using rate limiting and connection pooling.

Interview answer: Redis is a cache, not the source of truth. If it becomes unavailable, requests should fall back to the database with appropriate load protection.

### 20. How do you prevent cascading failures?

Key concept: Circuit Breaker Pattern

Cascading failures occur when one failing service causes other dependent services to fail.

Use:

- Circuit Breaker: Temporarily stops requests to an unhealthy service.
- Timeout: Prevents requests from waiting indefinitely.
- Retry with exponential backoff: Retries temporary failures carefully.
- Bulkhead: Isolates resources between services.
- Rate Limiting: Controls incoming traffic.
- Fallback: Returns cached or default responses.

Circuit breaker states:

Closed

Normal

Requests flow normally.Open

Failing

Requests are blocked temporarily.Half-Open

Testing

A few test requests are allowed.

Interview answer: I use circuit breakers, timeouts, bulkheads, retries with backoff, and fallbacks to isolate failures and prevent them from spreading.

### 21. How do you handle distributed transactions?

Key concept: Saga Pattern

A distributed transaction involves multiple microservices where each service maintains its own database.

Example: Order → Payment → Inventory.

- Order Service creates an order.
- Payment Service processes payment.
- Inventory Service reserves stock.
- If inventory reservation fails, a compensating transaction refunds the payment and cancels the order.

Two Saga approaches:

1. Choreography: Services communicate through events.
2. Orchestration: A central orchestrator controls the workflow.

Two-Phase Commit vs Saga Pattern: Strong Consistency vs Eventual Consistency 

# Two-Phase Commit (2PC) vs Saga Pattern

Strong Consistency vs Eventual Consistency – Microservices Interview Question

Both Two-Phase Commit (2PC) and Saga Pattern are approaches for managing transactions across multiple services or databases.

The major difference is:

- 2PC: Ensures strong consistency by coordinating all participating services in a single distributed transaction.
- Saga: Ensures eventual consistency through a sequence of local transactions and compensating transactions.

## 1. Two-Phase Commit (2PC)

2PC is a distributed transaction protocol in which a central coordinator manages transactions across multiple services or databases.

It has two phases:

### Phase 1: Prepare

- Transaction coordinator sends a PREPARE request to all participants.
- Each participant executes its work tentatively.
- Participants prepare their changes and hold necessary locks.
- Each participant responds with YES (ready) or NO (failed).

### Phase 2: Commit or Rollback

- If all participants respond YES, the coordinator sends COMMIT.
- If any participant responds NO, the coordinator sends ROLLBACK.
- All participants follow the coordinator's decision.

Exploring Two-Phase Commit Protocol: Advantages, Pitfalls, and Alterna

[subhajit-d.hashnode.dev](<https://subhajit-d.hashnode.dev/microservice-communication-2pc?utm_source=chatgpt.com>)

Example: Bank money transfer

Suppose we transfer ₹1,000 from Account A to Account B.

1. Account A prepares to deduct ₹1,000.
2. Account B prepares to receive ₹1,000.
3. Both databases confirm readiness.
4. Coordinator sends COMMIT.
5. Both account updates are committed.

If either participant fails during preparation, the transaction is aborted.

Advantages

- Strong transactional consistency.
- Atomic commit or rollback across participants.
- Useful when all participants support distributed transactions.

Disadvantages

- Blocking protocol.
- Locks may be held for a long time.
- Coordinator failure can interrupt transaction progress.
- Higher latency and reduced availability.
- Not ideal for loosely coupled microservices.

## 2. Saga Pattern

Saga is a distributed transaction management pattern in which a business transaction is divided into multiple independent local transactions.

Each service commits its own database transaction.

If a later transaction fails, previously completed transactions are compensated using business-level reversal operations.

How to use Saga Pattern with Spring Boot? by C. Barkin Ozer | CodeX

[medium.com](<https://medium.com/codex/how-to-use-saga-pattern-with-spring-boot-67c3428810f1?utm_source=chatgpt.com>)

Example: E-commerce order processing

Suppose a customer places an order.

| Step | Service | Operation |
| --- | --- | --- |
| 1 | Order | Create order |
| 2 | Payment | Deduct payment |
| 3 | Inventory | Reserve stock |
| 4 | Shipping | Create shipment |

What happens if the Inventory Service fails?

The Saga executes compensating transactions:

| Original transaction | Compensation |
| --- | --- |
| Create order | Cancel order |
| Deduct payment | Refund payment |
| Reserve inventory | Release inventory |

The system eventually reaches a consistent business state.

### Two Saga implementation approaches

1. Choreography

Services communicate using events without a central coordinator.

Example:

text

```text
Order Service
     |
     | OrderCreated
     v
Payment Service
     |
     | PaymentCompleted
     v
Inventory Service
     |
     | InventoryReserved
     v
Shipping Service
```

- Event-driven communication.
- Loose coupling.
- Suitable for relatively simple workflows.
- Complex workflows can become difficult to manage.

2. Orchestration

A central Saga orchestrator controls the transaction sequence.

text

```text
       Saga Orchestrator
          /    |    \
         /     |     \
        v      v      v
      Order  Payment Inventory
      Service Service Service
```

- Centralized workflow management.
- Easier to monitor and debug complex transactions.
- Orchestrator manages compensating actions.
- Introduces an additional component.

## 3. 2PC vs Saga: Key Differences

| Feature | Two-Phase Commit | Saga Pattern |
| --- | --- | --- |
| Consistency | Strong consistency | Eventual consistency |
| Transaction | Distributed transaction | Local transactions |
| Coordination | Central coordinator | Choreography or orchestrator |
| Locking | May hold locks | No global transaction locks |
| Rollback | Database rollback | Compensating transaction |
| Availability | Can block during failures | Better service autonomy |
| Performance | Higher coordination overhead | Generally more scalable |
| Coupling | Tighter coordination | Looser coupling |
| Failure handling | Commit or abort | Retry and compensation |
| Microservices suitability | Limited | High |

## 4. Strong Consistency vs Eventual Consistency

2PCStrong Consistency

All participating resources agree on a single commit or abort decision. A successful transaction is committed atomically across participants.

Your Transaction Just Committed — But Is It Really Safe? | by Abhinav Thakur | Medium

[medium.com](<https://medium.com/%40abhi.strike/your-transaction-just-committed-but-is-it-really-safe-99e878f04fc8?utm_source=chatgpt.com>)

SagaEventual Consistency

Services can temporarily have different states. Through successful processing, retries, or compensation, the system eventually reaches a consistent business state.

Data Sharing Between Microservices - ByteByteGo Newsletter

[blog.bytebytego.com](<https://blog.bytebytego.com/p/data-sharing-between-microservices?utm_source=chatgpt.com>)

For example:

Consider an order where payment succeeds but inventory reservation is still pending.

- In a Saga, the order may temporarily be in `PAYMENT_COMPLETED`.
- Once inventory succeeds, the order becomes `CONFIRMED`.
- If inventory permanently fails, the payment is refunded and the order is cancelled.

This temporary inconsistency is acceptable if the business workflow eventually reaches the correct state.

## 5. How to Implement in Java Spring Boot?

2PC:

Possible technologies:

- JTA
- Narayana
- Atomikos
- XA-compatible databases and transaction resources

Example:

java

```java
@Transactional
public void transferMoney() {
    accountService.debit(1000);
    accountService.credit(1000);
}
```

Important: This code alone does not implement 2PC. Actual distributed coordination requires a transaction manager and XA-capable participants.

Saga:

Possible technologies:

- Spring Boot
- Apache Kafka
- RabbitMQ
- Orchestration-based workflow
- Choreography-based event handling

Example:

java

```java
public void processOrder(Order order) {
    try {
        orderService.create(order);
        paymentService.pay(order);
        inventoryService.reserve(order);
    } catch (Exception ex) {
        paymentService.refund(order);
        orderService.cancel(order);
    }
}
```

This is simplified illustrative code. In production, each step should be independently persisted, retries should be controlled, and compensation should be durable and idempotent. A process crash must not leave the Saga without recovery.

## 6. When Should You Use Which?

| Scenario | Recommended approach |
| --- | --- |
| Banking transactions requiring atomic updates | 2PC, where supported |
| E-commerce order processing | Saga |
| Payment and inventory workflows | Saga |
| Multiple XA-compatible databases | 2PC |
| Large-scale microservices | Saga |
| Long-running business processes | Saga |
| Tightly coordinated database transactions | 2PC |

One important nuance: 2PC provides atomic commit, but it does not automatically guarantee that every application-level read across all services observes a globally synchronized snapshot.

## 7. Common Senior-Level Interview Follow-up Questions

Q1. Why is 2PC not preferred in microservices?

Because it introduces tight coordination, blocking behavior, lock management, and dependency on distributed transaction infrastructure. This reduces service autonomy and can affect availability.

Q2. Does Saga guarantee strong consistency?

No. Saga provides eventual consistency. Intermediate states can be visible, and compensating transactions are business operations rather than true database rollbacks.

Q3. What happens if a compensation transaction fails?

- Retry with exponential backoff.
- Make compensation idempotent.
- Persist Saga execution state.
- Send unrecoverable failures to a dead-letter queue or manual recovery workflow.
- Monitor and alert on stuck transactions.

Q4. Can Saga handle payment failures?

Yes. If payment fails, the Saga can cancel the order. If payment succeeds but a later operation fails, it can initiate a refund.

Q5. Can we use Kafka for Saga?

Yes. Kafka can coordinate event-driven Saga workflows using choreography or support communication with an orchestration service.

## 8. Final Interview Answer (60-second version)

"Two-Phase Commit and Saga are two different approaches to distributed transaction management.

In Two-Phase Commit, a central coordinator manages all participating databases using Prepare and Commit/Rollback phases. It provides atomic commit but can introduce blocking, locking, and availability issues.

In the Saga pattern, we divide a distributed transaction into multiple local transactions. Each service commits independently and publishes events. If any step fails, we execute compensating transactions to reverse previously completed business operations.

For example, in e-commerce, if payment succeeds but inventory reservation fails, we refund the payment and cancel the order.

In microservices architecture, I generally prefer Saga with Kafka because it provides loose coupling, scalability, and better service autonomy. I would consider 2PC when strict atomic transactions across compatible resources are genuinely required."

Copy answer

Remember this one-line distinction for interviews:

- 2PC = All participants commit together or abort together.
- Saga = Each service commits locally; failures are handled through compensation.

Interview answer: I use the Saga pattern with compensating transactions to maintain business consistency without requiring a distributed database transaction.

### 22. How do you ensure Kafka messages aren't lost?

Key concept: Durability

Kafka provides durability through replication, acknowledgments, and persistent storage.

Important configurations:

- `acks=all`: Wait for acknowledgment from all in-sync replicas.
- `replication.factor=3`: Maintain multiple copies of partitions.
- `min.insync.replicas=2`: Require at least two in-sync replicas.
- Enable producer retries.
- Use idempotent producers to prevent duplicate writes during retries.
- Disable unclean leader election where appropriate.
- Commit consumer offsets only after successful processing.

Interview answer: I configure Kafka replication, `acks=all`, minimum in-sync replicas, idempotent producers, and proper consumer offset management to minimize message loss.

### 23. How do you handle out-of-order Kafka events?

Key concept: Event Ordering

Kafka guarantees ordering within a partition, not across multiple partitions.

Solutions:

- Use the same message key for related events.
- Partition events by entity ID, such as `orderId`.
- Include event timestamps or sequence numbers.
- Reject or buffer events that arrive out of sequence.
- Make consumers idempotent.
- Use event versioning to detect stale events.

Example:

text

```text
Order ID: 101

Event 1: ORDER_CREATED
Event 2: PAYMENT_COMPLETED
Event 3: ORDER_SHIPPED
```

All events with `orderId=101` should use the same partition.

Interview answer: I maintain ordering using Kafka partition keys and sequence numbers. For critical workflows, consumers validate event versions before processing.

### 24. How do you secure communication between services?

Key concept: OAuth2 and mTLS

Use multiple security layers:

- OAuth2: Authorization between services using access tokens.
- JWT: Carries identity and authorization claims.
- mTLS: Both client and server authenticate using certificates.
- TLS: Encrypts network communication.
- API Gateway: Centralizes authentication and authorization.
- Secret Management: Stores credentials securely.
- RBAC: Provides role-based access control.

Interview answer: I use OAuth2 client credentials for service-to-service authorization and mTLS for mutual authentication and encrypted communication.

### 25. How do you manage API versioning?

Key concept: Backward Compatibility

API versioning allows new functionality without breaking existing clients.

Common approaches:

1. URI versioning

http

```http
/api/v1/users
/api/v2/users
```

2. Header versioning

http

```http
Accept: application/vnd.company.v2+json
```

3. Query parameter

http

```http
/api/users?version=2
```

Best practices:

- Avoid breaking changes.
- Support old versions during migration.
- Communicate deprecation timelines.
- Maintain API documentation using OpenAPI.
- Monitor usage of older versions.

Interview answer: I prefer URI versioning for simplicity, maintain backward compatibility, and gradually migrate clients before deprecating older APIs.

### 26. How do you handle a sudden traffic spike?

Key concept: Autoscaling

Use horizontal scaling and load management.

- Configure Kubernetes Horizontal Pod Autoscaler (HPA).
- Use load balancers to distribute traffic.
- Enable caching using Redis or CDN.
- Apply rate limiting and throttling.
- Use message queues for asynchronous processing.
- Optimize database queries and connection pools.
- Use auto-scaling policies based on CPU, memory, or custom metrics.

Kubernetes Architecture - by Neo Kim and Ayaan

[newsletter.systemdesign.one](<https://newsletter.systemdesign.one/p/kubernetes-architecture?utm_source=chatgpt.com>)

Interview answer: I handle traffic spikes using horizontal autoscaling, load balancing, caching, rate limiting, and asynchronous processing to maintain application availability.

### 27. What happens if Kubernetes nodes fail?

Key concept: High Availability

If a Kubernetes node fails, Kubernetes attempts to reschedule affected pods onto healthy nodes.

Important mechanisms:

- Multiple worker nodes across availability zones.
- ReplicaSets maintain the desired number of pods.
- Deployments recreate failed pods.
- Pod anti-affinity spreads replicas across nodes.
- Pod Disruption Budgets protect availability during voluntary disruptions.
- Readiness and liveness probes detect unhealthy containers.
- Persistent volumes protect application data.

Interview answer: I design Kubernetes clusters with multiple nodes, multiple replicas, health probes, anti-affinity rules, and appropriate storage configurations to ensure high availability.

### 28. How do you debug memory leaks?

Key concept: Heap Dump and Profiling

A memory leak occurs when objects are no longer needed but remain referenced and cannot be garbage-collected.

Debugging process:

1. Monitor JVM heap usage.
2. Check garbage collection metrics.
3. Capture a heap dump.
4. Analyze the heap dump using Eclipse MAT or VisualVM.
5. Identify objects consuming excessive memory.
6. Inspect references and retained heap.
7. Fix the leak and verify with load testing.

Useful commands:

bash

```bash
# Generate heap dump
jmap -dump:live,format=b,file=heap.hprof <PID>

# Monitor JVM
jstat -gcutil <PID> 1000

# Check memory usage
jcmd <PID> GC.heap_info
```

Useful tools:

- Eclipse MAT
- VisualVM
- JProfiler
- Java Flight Recorder

Interview answer: I monitor heap and GC metrics, capture heap dumps, analyze retained objects, and use profiling tools to identify memory leaks.

### 29. How do you handle graceful shutdown?

Key concept: Lifecycle Management

Graceful shutdown ensures an application stops accepting new requests while completing existing requests safely.

Typical sequence:

1. Receive SIGTERM.
2. Mark the application as not ready.
3. Stop accepting new requests.
4. Finish in-flight HTTP requests.
5. Stop consuming new Kafka messages.
6. Complete or safely release ongoing processing.
7. Commit offsets after successful processing.
8. Close database and messaging connections.
9. Terminate the application.

In Kubernetes, configure:

- `terminationGracePeriodSeconds`
- Readiness probes
- `preStop` hooks when needed
- Proper SIGTERM handling

Example Spring Boot configuration:

yaml

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

Interview answer: I implement graceful shutdown by stopping new traffic, completing in-flight requests, safely handling Kafka consumers, and releasing resources before termination.

### 30. How do you ensure eventual consistency?

Key concept: Event-Driven Architecture

Eventual consistency means distributed services may temporarily have different data, but they eventually converge to a consistent state.

Approach:

- Use Kafka or RabbitMQ for asynchronous communication.
- Publish domain events after successful business operations.
- Implement the Transactional Outbox pattern to avoid database/event publishing inconsistencies.
- Use idempotent consumers.
- Implement retries and dead-letter queues.
- Monitor event processing delays.
- Use reconciliation jobs to correct inconsistencies.

Example:

text

```text
Order Service
     |
     v
Order Created Event
     |
     v
    Kafka
     |
     +------> Payment Service
     |
     +------> Inventory Service
     |
     +------> Notification Service
```

Interview answer: I use event-driven architecture with Kafka, the transactional outbox pattern, idempotent consumers, retries, and reconciliation to achieve eventual consistency.

## Quick Revision Cheat Sheet

| No. | Interview question | Key concept |
| --- | --- | --- |
| 19 | Redis goes down | Cache fallback |
| 20 | Cascading failures | Circuit breaker |
| 21 | Distributed transactions | Saga pattern |
| 22 | Kafka message loss | Durability |
| 23 | Out-of-order events | Partition ordering |
| 24 | Secure service communication | OAuth2, mTLS |
| 25 | API versioning | Backward compatibility |
| 26 | Sudden traffic spike | Autoscaling |
| 27 | Kubernetes node failure | High availability |
| 28 | Memory leaks | Heap dump, profiling |
| 29 | Graceful shutdown | Lifecycle management |
| 30 | Eventual consistency | Event-driven architecture |

## Important interview tip

For senior Java/Spring Boot microservices interviews, prepare each topic in this sequence:

1. What is the problem?
2. Why does it happen?
3. What design pattern solves it?
4. How would you implement it in Spring Boot/Kafka/Kubernetes?
5. What happens when the solution itself fails?

The fifth point is especially important: interviewers often use it to distinguish theoretical knowledge from real production experience.
