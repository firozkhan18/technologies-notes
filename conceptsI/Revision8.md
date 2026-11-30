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

Two-Phase Commit vs Saga Pattern: Strong Consistency vs Eventual Consistency | Dilip Kumar posted on the topic | LinkedIn

[linkedin.com](<https://www.linkedin.com/posts/dilip35kumar_two-phase-commit-vs-saga-pattern-as-systems-activity-7428240115631808513-wKd6?utm_source=chatgpt.com>)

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
