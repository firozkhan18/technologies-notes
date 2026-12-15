# Microservices Interview Questions and Answers

This guide covers scaling, throughput, latency, performance optimization, and distributed tracing, with practical answers and real-world production scenarios. The examples are particularly relevant to Java/Spring Boot microservices, Kubernetes, Kafka, databases, and observability tools.

## 1. Scaling in Microservices — Questions and Answers

### Q1. What is scaling in microservices?

Answer: Scaling is the process of increasing a service's capacity to handle more requests, users, or data while maintaining acceptable latency and reliability.

There are two main types:

- Vertical scaling: Increase the CPU, RAM, or other resources of an existing instance.
- Horizontal scaling: Add more instances of a service and distribute requests between them.

For example, if a product service cannot handle increased traffic on two instances, we could increase the number of instances to eight behind a load balancer.

Horizontal scaling is generally preferred for cloud-native microservices because it supports elasticity and fault tolerance.

### Q2. What is the difference between horizontal and vertical scaling?

| Feature | Horizontal scaling | Vertical scaling |
| --- | --- | --- |
| Approach | Add instances | Increase resources |
| Availability | Can improve resilience | Still depends on one instance |
| Upper limit | Depends on architecture and dependencies | Limited by machine capacity |
| Complexity | Requires distributed coordination in some cases | Often simpler |
| Example | 3 pods → 10 pods | 4 CPU cores → 16 cores |

Interview tip: Horizontal scaling does not automatically solve bottlenecks in a shared database, distributed locks, or external APIs.

### Q3. How do you scale a microservice in Kubernetes?

Answer: A typical approach is:

1. Containerize the service.
2. Deploy multiple replicas.
3. Expose the service through Kubernetes networking or a load balancer.
4. Configure a Horizontal Pod Autoscaler (HPA).
5. Set appropriate CPU and memory requests and limits.
6. Monitor latency, error rates, throughput, and resource utilization.

Example HPA configuration:

yaml
```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: product-service
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: product-service
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

This example targets average CPU utilization of 70%, subject to the configured resource requests and the HPA's control behavior.

Important: CPU-based scaling may not help if the service is blocked on database queries or downstream network calls. For those cases, consider suitable custom metrics, such as request queue depth or consumer lag.

### Q4. A service scales from 5 pods to 20 pods, but throughput does not improve. Why?

Answer: Adding pods helps only when the application instances are the limiting resource.

Possible bottlenecks include:

- Database connection limits or slow SQL queries.
- A shared cache or distributed lock.
- Rate limits imposed by an external API.
- Thread pool or connection pool exhaustion.
- Kafka partition limits.
- Network bandwidth or CPU throttling.
- Uneven load distribution.

How I would troubleshoot:

1. Compare throughput before and after scaling.
2. Check CPU, memory, thread counts, and connection pool metrics.
3. Inspect database wait events and query latency.
4. Review distributed traces to identify slow dependencies.
5. Check whether the new instances are receiving traffic evenly.
6. Scale or optimize the actual bottleneck rather than adding instances blindly.

### Q5. How do you scale a service that depends on a single database?

Answer: First, determine whether the database is CPU-bound, I/O-bound, connection-bound, or limited by query execution.

Potential solutions include:

- Add indexes and optimize expensive queries.
- Reduce unnecessary database calls through caching.
- Tune connection pools and transaction duration.
- Use read replicas for suitable read-heavy workloads.
- Batch writes where consistency requirements permit.
- Partition or shard data when justified by workload and architecture.
- Use queues to smooth traffic bursts.
- Apply admission control or backpressure when the database reaches capacity.

Adding more application instances without protecting the database can make the outage worse by creating more concurrent queries and connections.

### Q6. What is a stateless microservice, and why is it important?

Answer: A stateless service does not rely on in-memory instance state to process the next request. Each request contains the required context, or the context is stored in an external system.

For example, instead of keeping a user's session in the memory of one Spring Boot instance, we can use a signed token or a shared session store.

Benefits include:

- Easier horizontal scaling.
- Better recovery after instance failure.
- Flexible load balancing.
- Simpler rolling deployments.

Note that stateless application instances may still depend on stateful databases, caches, or message brokers.

### Q7. How do you calculate how many instances are needed?

Suppose one instance sustainably handles 400 requests per second, and the expected load is 4,000 requests per second.

$$
N_{\text{theoretical}}=\frac{4000}{400}=10
$$

So, ten instances are required under the measured conditions.

However, ten instances leave no headroom if 400 RPS is the practical limit of each instance. If we target 70% of that capacity:

$$
N=\left\lceil\frac{4000}{400\times0.7}\right\rceil=15
$$

We would start with 15 instances as a capacity-planning estimate, then validate using load tests, failure scenarios, and real production metrics.

## 2. Throughput — Questions and Answers

### Q8. What is throughput in microservices?

Answer: Throughput is the amount of work a system completes per unit of time.

Common measurements include:

- RPS: requests per second.
- TPS: transactions per second.
- Messages per second: messages processed by a consumer.
- MB/s: data processed per second.

For example, if a payment service successfully completes 2,000 payment operations per second, its successful transaction throughput is 2,000 TPS.

Be careful to distinguish offered traffic, accepted requests, completed requests, and successful business transactions.

### Q9. What is the difference between throughput, latency, and concurrency?

- Throughput: How much work is completed per second.
- Latency: How long an individual operation takes.
- Concurrency: How many operations are in progress at the same time.

A system can have high throughput and high latency if it processes many requests concurrently. Conversely, it can have low latency but low throughput if it processes requests serially.

These metrics should be evaluated together.

### Q10. What is Little's Law, and how is it used?

Little's Law describes the relationship between average concurrency, throughput, and average time in a stable system:

$$
L=\lambda W
$$

Where:

- $L$ = average number of requests in the system.
- $\lambda$ = average throughput.
- $W$ = average time spent in the system.

Example: A service processes 2,000 requests per second, with an average response time of 100 milliseconds.

$$
L=2000\times0.1=200
$$

The service has approximately 200 requests in progress on average.

This is useful for capacity planning and reasoning about concurrency, but it does not tell you the exact number of threads required.

### Q11. Why can increasing the thread pool size reduce throughput?

Answer: More threads can improve concurrency when requests spend time waiting for I/O. However, too many threads introduce overhead:

- Context switching.
- Increased memory consumption.
- Lock contention.
- More concurrent database queries.
- Connection pool contention.
- CPU saturation.

For CPU-bound work, excessive threads usually do not improve throughput beyond what the available CPU resources can support.

For I/O-bound work, thread pool sizing should reflect wait time, resource limits, and the concurrency model. Measure before changing it.

### Q12. How do database connection pools affect throughput?

Answer: A connection pool reuses database connections instead of repeatedly opening and closing them.

An undersized pool can cause requests to wait for available connections. An oversized pool can overwhelm the database with concurrent work.

For example, if ten pods each have a pool size of 50, they can collectively attempt to maintain up to 500 database connections.

Therefore, pool sizing must consider the database's connection budget across all application instances, background workers, and administrative clients.

### Q13. How does caching improve throughput?

Answer: Caching avoids repeating expensive operations, especially database queries or remote API calls.

For example, if a product service receives 10,000 requests per second and 80% can be served from a cache, the database may avoid a substantial portion of the corresponding read workload.

Common approaches include:

- In-memory caching, such as Caffeine.
- Distributed caching, such as Redis.
- HTTP caching.
- CDN caching for suitable content.

Trade-offs include stale data, cache invalidation, memory limits, and cache stampedes. Caching is most useful when the data access pattern and freshness requirements justify it.

### Q14. A service receives 10,000 RPS but processes only 6,000 RPS. How do you troubleshoot?

Answer:

1. Confirm whether the figures represent offered requests, accepted requests, or completed requests.
2. Check CPU utilization, throttling, memory, and garbage collection.
3. Inspect application thread pools and connection pool wait times.
4. Review database query latency and connection usage.
5. Inspect downstream API latency and error rates.
6. Examine queue depth, Kafka lag, and rejected requests.
7. Use distributed tracing and profiling to locate expensive operations.
8. Run a controlled load test to identify the saturation point.

If incoming traffic continuously exceeds completed throughput, queues or waiting requests may grow until the service begins timing out or rejecting traffic. Introduce backpressure, load shedding, or rate limiting rather than allowing unbounded queues.

## 3. Latency in Microservices — Questions and Answers

### Q15. What is latency, and how is it different from response time?

Answer: Latency is the time taken for an operation or request to reach a specified point or complete a specified action. Response time usually refers to the elapsed time from sending a request until receiving its response.

In API monitoring, these terms are sometimes used interchangeably, so clarify what the metric measures.

For example, an API may take 300 ms end to end, including 20 ms of network overhead, 80 ms in application processing, and 200 ms waiting for a database response.

### Q16. What are p50, p95, and p99 latency?

Answer: These are latency percentiles.

- p50: 50% of requests complete at or below this latency; the median.
- p95: 95% complete at or below this latency.
- p99: 99% complete at or below this latency.

Example:

| Metric | Latency |
| --- | --- |
| p50 | 40 ms |
| p95 | 180 ms |
| p99 | 900 ms |

Most requests are fast, but a small percentage take much longer.

The average alone might hide these slow requests. High p99 latency can indicate database contention, garbage collection pauses, overloaded dependencies, connection establishment overhead, or other tail-latency problems.

### Q17. Why can p99 latency increase while average latency remains stable?

Answer: A small proportion of slow requests may have little impact on the average while dramatically affecting p99.

Possible causes include:

- Occasional slow database queries.
- Garbage collection pauses.
- Lock contention.
- Thread pool exhaustion.
- Network retransmissions.
- Slow downstream services.
- Cold cache misses.
- Uneven load distribution.

I would compare latency distributions over time, segment requests by endpoint and dependency, and inspect traces for slow requests. I would also compare error rates and resource utilization to determine whether the problem is capacity-related or isolated to a particular operation.

### Q18. What is tail latency amplification?

Answer: Tail latency amplification occurs when a request depends on multiple operations and the slow behavior of one or more operations disproportionately increases the total request latency.

Consider a service that calls five downstream services in parallel. If the overall request can complete only when all five responses arrive, the slowest response determines completion time.

If each dependency independently has a 99% probability of completing within a particular latency threshold, the probability that all five meet that threshold is:

$$
P(\text{all five})=0.99^5\approx95.1\%
$$

Thus, the combined operation meets the threshold only about 95.1% of the time under these assumptions.

Ways to reduce the impact include:

- Reducing unnecessary dependencies.
- Optimizing slow downstream calls.
- Using bounded concurrency.
- Applying timeouts and bulkheads.
- Returning partial results when the business operation permits it.
- Caching suitable data.

### Q19. How do retries affect latency?

Answer: Retries can recover from transient failures, but they can also increase latency and amplify load.

Suppose a downstream request has a 500 ms timeout. If the caller retries twice, the operation could spend up to approximately 1.5 seconds waiting on three attempts, excluding other overhead and backoff.

To use retries safely:

- Retry only transient failures.
- Use bounded attempts.
- Apply exponential backoff with jitter.
- Set an overall deadline for the operation.
- Avoid retrying simultaneously at every layer.
- Ensure that non-idempotent operations are protected against duplicate execution.

Retries should be part of a deliberate resilience strategy, not a default response to every failure.

### Q20. What is a timeout budget in a microservices architecture?

Answer: A timeout budget is the maximum time allocated to complete a request across its dependency chain.

Suppose an API gateway allows 2 seconds for an entire request. The upstream service might allocate 1.5 seconds to its own processing and downstream operations, preserving time for response generation and network overhead.

The key principles are:

1. Establish an end-to-end deadline.
2. Propagate or derive remaining time for downstream calls.
3. Configure connection, read, and overall request timeouts appropriately.
4. Avoid allowing each dependency to consume the full upstream timeout independently.
5. Cancel work when possible after the caller's deadline expires.

This prevents requests from continuing to consume resources long after they can provide a useful response.

### Q21. An API has p50 latency of 50 ms but p99 latency of 2 seconds. How would you troubleshoot it?

Answer:

1. Compare slow and fast requests using distributed traces.
2. Determine whether the delay occurs in application processing, database access, network communication, or a downstream API.
3. Check thread pool queues, connection acquisition time, and timeout counts.
4. Inspect JVM garbage collection and CPU throttling.
5. Compare cache hits and misses.
6. Identify whether the problem occurs at specific traffic levels or with specific request types.
7. Fix the identified bottleneck and validate the result with a repeatable load test.

I would not immediately increase pod count because the issue could be caused by a slow dependency or resource contention rather than insufficient application instances.

## 4. Performance Optimization — Questions and Answers

### Q22. What metrics would you monitor for a Spring Boot microservice?

Answer: I would monitor four main categories.

| Category | Key metrics |
| --- | --- |
| Traffic | Request rate, requests by endpoint, active requests |
| Latency | p50, p95, p99 response times |
| Errors | HTTP 5xx rate, exceptions, timeouts, failed transactions |
| Saturation | CPU, memory, GC pauses, thread pools, connection pools, queue depth |

I would also monitor dependency-specific metrics, such as database query duration, Kafka consumer lag, cache hit ratio, and downstream HTTP latency.

Spring Boot Actuator and Micrometer can expose application metrics. Prometheus can collect them, and Grafana can visualize them.

### In Details

For a Spring Boot microservice, I would monitor metrics across several layers: application performance, JVM health, API performance, database health, infrastructure, and business functionality.

The goal is to answer five questions:

1. Is the service available?
2. Is it responding quickly?
3. Is it processing requests successfully?
4. Is it running efficiently?
5. Are downstream dependencies healthy?

## 1. Application / API metrics

These are the most important metrics for understanding microservice behavior.

| Metric | What it tells you |
| --- | --- |
| Request Count | Number of incoming API requests |
| Request Rate (RPS) | Requests processed per second |
| Response Time | Time taken to process requests |
| P50 Latency | Median response time |
| P95 Latency | 95% of requests complete within this time |
| P99 Latency | Identifies slow requests and tail latency |
| HTTP 2xx Count | Successful requests |
| HTTP 4xx Count | Client-side errors |
| HTTP 5xx Count | Server-side errors |
| Error Rate | Percentage of failed requests |
| Active Requests | Requests currently being processed |

Example:

Suppose your service has the following metrics:

- Request rate: 1,000 requests/sec
- P95 latency: 200 ms
- P99 latency: 800 ms
- Error rate: 2%
- HTTP 5xx: 1.5%

This indicates that some requests are taking significantly longer and the service is experiencing server-side failures.

## 2. JVM metrics

Since Spring Boot typically runs on the JVM, monitoring JVM health is essential.

| Metric | Why monitor it? |
| --- | --- |
| Heap Memory Used | Detect memory pressure |
| Heap Memory Max | Understand available heap capacity |
| Non-Heap Memory | Monitor Metaspace and other memory |
| Garbage Collection Count | Detect frequent GC |
| GC Pause Time | Identify application pauses |
| Thread Count | Monitor application threads |
| Deadlocked Threads | Detect thread deadlocks |
| CPU Usage | Detect CPU bottlenecks |
| JVM Uptime | Track application uptime |

Important warning signs:

- Heap usage continuously increasing.
- Frequent Full GC.
- Long GC pause times.
- Thread count growing continuously.
- CPU usage consistently above 80%.

## 3. Database metrics

If your Spring Boot service uses MySQL, PostgreSQL, Oracle, etc., monitor:

| Metric | Why monitor it? |
| --- | --- |
| Active DB Connections | Current database connections |
| Idle Connections | Available connections |
| Connection Pool Usage | Detect pool exhaustion |
| Connection Acquisition Time | Time to acquire a connection |
| Query Execution Time | Identify slow queries |
| Slow Query Count | Detect database performance issues |
| DB Connection Errors | Detect connectivity problems |
| Transaction Rollbacks | Identify failed transactions |
| Lock Wait Time | Identify database contention |

For Spring Boot applications using HikariCP, particularly monitor:

- `hikaricp.connections.active`
- `hikaricp.connections.idle`
- `hikaricp.connections.pending`
- `hikaricp.connections.max`
- `hikaricp.connections.timeout`

## 4. Thread pool and executor metrics

Spring Boot applications frequently use asynchronous processing and thread pools.

Monitor:

- Active thread count.
- Current pool size.
- Maximum pool size.
- Queue size.
- Rejected task count.
- Task execution time.
- Thread pool utilization.

For example, if your executor has 50 threads and all 50 are busy while the queue keeps growing, your service might eventually stop accepting new tasks.

## 5. External dependency metrics

Microservices communicate with other services, so monitor downstream dependencies.

For each dependent service, track:

| Metric | Description |
| --- | --- |
| Request Count | Number of outgoing calls |
| Response Time | Downstream response latency |
| Error Rate | Failed downstream calls |
| Timeout Count | Number of timed-out requests |
| Retry Count | Number of retries |
| Circuit Breaker State | Closed, Open, Half-Open |
| Connection Failures | Failed connections |

If you use Resilience4j, monitor its circuit breaker, retry, rate limiter, and bulkhead metrics.

## 6. Infrastructure metrics

Monitor the infrastructure where your Spring Boot application runs.

- CPU utilization.
- Memory utilization.
- Disk usage.
- Disk I/O.
- Network traffic.
- Network errors.
- Container restarts.
- Container memory limits.
- Kubernetes pod health.
- Pod CPU throttling.

If deployed on Kubernetes, also monitor:

- Pod restarts.
- CrashLoopBackOff events.
- OOMKilled events.
- Readiness probe failures.
- Liveness probe failures.
- Replica availability.

## 7. Business metrics

Technical metrics alone don't tell you whether the business functionality is working.

For example, if you have an e-commerce microservice, monitor:

- Orders created per minute.
- Orders successfully processed.
- Payment success rate.
- Payment failure rate.
- Order cancellation rate.
- Average order processing time.
- Pending orders.
- Failed transactions.

These metrics help detect business-level failures even when APIs return HTTP 200.

## 8. Recommended monitoring stack for Spring Boot

A common production monitoring architecture looks like this:

Spring Boot Microservice

REST APIs · JVM · Database · Thread Pools

Spring Boot Actuator + Micrometer

Expose application and JVM metrics

Prometheus

Scrapes and stores metrics

Grafana

Dashboards · Alerts · Visualization

Alertmanager

Alert notifications

Distributed Tracing

OpenTelemetry / Tempo / Jaeger

### Useful Spring Boot dependencies

For Maven:

xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Configuration:

yaml

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus

  endpoint:
    health:
      show-details: when-authorized

  metrics:
    tags:
      application: order-service
```

Prometheus can scrape:

text

```text
http://localhost:8080/actuator/prometheus
```

Secure actuator endpoints appropriately in production.

## 9. My top 15 metrics for production monitoring

If I had to build a production dashboard for a Spring Boot microservice, I would prioritize these:

| Priority | Metric | Alert condition (example) |
| --- | --- | --- |
| 1 | Request rate | Sudden unexpected drop |
| 2 | P95 response time | Above 500 ms |
| 3 | P99 response time | Above 1 second |
| 4 | HTTP 5xx error rate | Above 1% |
| 5 | CPU utilization | Above 80% |
| 6 | JVM heap usage | Above 85% |
| 7 | GC pause time | Sustained high pauses |
| 8 | Thread pool utilization | Above 85% |
| 9 | DB active connections | Near maximum pool size |
| 10 | DB connection pending | Sustained pending requests |
| 11 | Slow query count | Unexpected increase |
| 12 | Downstream latency | Above service-specific SLO |
| 13 | Downstream error rate | Above threshold |
| 14 | Pod restart count | Unexpected restarts |
| 15 | Business transaction success rate | Below target |

These are illustrative starting thresholds, not universal production limits. Tune them according to your traffic patterns and SLOs.

## 10. One important concept: RED and USE methodologies

Two useful monitoring methodologies:

RED methodology (for microservices):

- Rate – How many requests per second?
- Errors – How many requests are failing?
- Duration – How long do requests take?

USE methodology (for infrastructure):

- Utilization – How much of the resource is being used?
- Saturation – How overloaded is the resource?
- Errors – How many resource-related errors occur?

Combining RED and USE gives you a strong foundation for production observability.

## Interview perspective

If an interviewer asks, "What metrics would you monitor for a Spring Boot microservice?", a good concise answer would be:

"I would monitor four major areas: application metrics, JVM metrics, infrastructure metrics, and dependency metrics. At the application level, I track request rate, P95/P99 latency, HTTP error rate, and throughput. At the JVM level, I track heap usage, GC pauses, CPU, and thread counts. For database and downstream dependencies, I monitor connection pool utilization, query latency, timeout rates, and circuit breaker status. Finally, I monitor business KPIs and use distributed tracing to troubleshoot requests across microservices. I would implement this using Spring Boot Actuator, Micrometer, Prometheus, and Grafana."

One additional recommendation: Don't just collect metrics. Connect them to distributed tracing and centralized logging using correlation or trace IDs. Metrics tell you something is wrong, logs and traces help you understand why it is wrong.

### Q23. How would you diagnose high CPU utilization in a Java microservice?

Answer:

1. Check whether the CPU usage is sustained or occurs in short bursts.
2. Determine whether the JVM is CPU-bound or waiting on external resources.
3. Capture a CPU profile using an appropriate profiler.
4. Inspect hot methods, tight loops, serialization, regular expressions, and excessive object processing.
5. Examine garbage collection activity.
6. Check synchronization and lock contention.
7. Review recent deployments and traffic changes.
8. Optimize the identified hot path and compare results under the same workload.

A thread dump can help identify blocked or runnable threads, but CPU profiling is generally more useful for finding methods consuming the most CPU.

### Q24. How would you investigate a memory leak?

Answer: A memory leak occurs when objects remain reachable even though the application no longer needs them.

Symptoms may include continuously increasing heap usage, more frequent garbage collection, degraded latency, and eventual out-of-memory errors.

My approach would be:

1. Monitor heap usage after garbage collection.
2. Compare heap usage across repeated workload cycles.
3. Capture heap dumps safely.
4. Compare heap dumps to identify growing object populations.
5. Inspect GC roots and object references.
6. Check unbounded caches, static collections, retained request objects, and listener registrations.
7. Fix the retention issue and verify that memory stabilizes under a sustained test.

High memory usage alone does not prove a leak. The JVM may legitimately retain allocated heap space for reuse.

### Q25. What is the difference between CPU-bound and I/O-bound workloads?

Answer:

- CPU-bound: Most time is spent performing computation. Examples include encryption, compression, and intensive data transformation.
- I/O-bound: Most time is spent waiting for operations such as database queries, HTTP calls, or file access.

CPU-bound workloads often benefit from efficient algorithms and careful CPU parallelism. I/O-bound workloads may benefit from connection reuse, asynchronous I/O, concurrency improvements, and reduced waiting.

However, increasing concurrency is useful only while downstream capacity and resource limits can support it.

### Q26. How do you identify slow SQL queries?

Answer:

- Measure query duration and frequency.
- Use the database's query statistics and slow-query logs.
- Inspect execution plans using tools such as `EXPLAIN`.
- Check index usage, row counts, join strategies, and full table scans.
- Look for N+1 queries and excessive data retrieval.
- Examine locks, blocking transactions, and connection wait times.
- Validate any index or query changes under representative workloads.

For example, a query that retrieves a customer's orders might scan an entire orders table. A suitable index on the filtering columns may significantly reduce execution time, depending on selectivity and the query plan.

### Q27. What is the N+1 query problem?

Answer: The N+1 problem occurs when an application executes one query to retrieve a collection and then issues an additional query for each item in that collection.

For example, fetching 100 orders and separately querying the customer for every order may result in 101 database queries.

Possible solutions include:

- Fetch joins where appropriate.
- Batch fetching.
- Explicitly retrieving related entities in one query.
- DTO projections that retrieve only the required fields.
- Carefully designed caching.

In JPA/Hibernate, avoid blindly switching everything to eager fetching because it can create large joins, duplicate rows, and excessive memory consumption.

### Q28. A service performs well at 100 concurrent users but fails at 2,000. How would you investigate?

Answer:

I would increase load gradually and record throughput, latency percentiles, error rates, and resource utilization at each stage.

Then I would look for the saturation point:

- Does CPU reach its limit?
- Does the database connection pool become exhausted?
- Do thread queues grow?
- Does garbage collection become more frequent?
- Does a downstream API impose rate limits?
- Does queue depth grow faster than consumers can process work?
- Are requests rejected, queued indefinitely, or timing out?

I would optimize the bottleneck, establish safe concurrency limits, and rerun the same load test. The goal is to find the maximum sustainable throughput within the latency and error-rate targets, not merely the highest request rate the service can briefly accept.

### Q29. What is the difference between load testing, stress testing, spike testing, and soak testing?

| Test | Purpose |
| --- | --- |
| Load testing | Validate behavior under expected traffic |
| Stress testing | Find the breaking point beyond normal capacity |
| Spike testing | Observe response to sudden traffic increases |
| Soak testing | Detect long-running issues such as leaks and resource exhaustion |

For a production-ready microservice, I would establish a baseline with load testing, investigate capacity limits with stress testing, validate autoscaling with spike testing, and examine memory stability with soak testing.

## 5. Distributed Tracing — Questions and Answers

API Development Series Part 12: Monitoring & Analytics - Wasil Zafar

System Design Series Part 10: Monitoring & Observability - Wasil Zafar

What is Distributed Tracing and How to implement it with Open Source? | SigNoz

### Q30. What is distributed tracing?

Answer: Distributed tracing follows a request as it travels through multiple services and dependencies.

Consider an e-commerce request:

`API Gateway → Order Service → Inventory Service → Payment Service → Database`

A distributed trace provides a view of the work performed at each stage, including timing, errors, and relationships between operations.

It helps answer:

- Which service caused the delay?
- Where did the request fail?
- How much time was spent in each dependency?
- Did retries occur?
- Did the request cross asynchronous boundaries?

Common technologies include OpenTelemetry for instrumentation and context propagation, and Jaeger or Grafana Tempo for trace storage and visualization.

### Q31. What is the difference between a trace ID and a span ID?

Answer:

- Trace ID: Identifies the entire distributed operation.
- Span ID: Identifies one individual operation within the trace.

Example:

Trace ID: `abc123`

Entire checkout request

Span 1 — Order Service

Span ID: `span001`

Span 2 — Inventory Service

Span ID: `span002`

Span 3 — Payment Service

Span ID: `span003`

All three spans belong to the same trace, but each span has its own identifier. Parent-child relationships indicate how the operations are connected.

### Q32. What is the difference between logs, metrics, and traces?

Answer:

| Signal | Answers | Example |
| --- | --- | --- |
| Logs | What happened? | `Payment request timed out` |
| Metrics | How often, how much, or how long? | 5% payment timeout rate |
| Traces | Where did the time go? | Payment service consumed 1.2 seconds |

These signals complement each other.

For example, a latency dashboard reveals that p99 response time increased. Distributed traces identify the slow downstream service, while logs show the relevant exception or timeout details.

Correlating them through trace IDs, timestamps, and service metadata helps accelerate troubleshooting.

### Q33. How does trace context propagate between microservices?

Answer: The calling service injects tracing context into outgoing requests. The receiving service extracts that context and creates a related span.

For HTTP requests, a common standard is W3C Trace Context, which uses the `traceparent` header.

Conceptually:

1. Service A starts a trace.
2. Service A creates a client span and injects its context into the HTTP request.
3. Service B extracts the context and creates a server span.
4. Service B propagates context to Service C.
5. The tracing backend assembles the spans into a trace.

If a service does not propagate context correctly, a trace may appear broken into separate traces or may omit parts of the request path.

### Q34. How do you implement distributed tracing in Spring Boot?

Answer: A typical implementation uses OpenTelemetry instrumentation or supported Spring Boot observability integrations, depending on the application's version and requirements.

A common setup involves:

1. Instrument incoming HTTP requests.
2. Instrument outgoing HTTP clients.
3. Configure the OpenTelemetry SDK or a compatible agent.
4. Export traces using OTLP to a collector or supported backend.
5. Configure trace sampling and resource attributes.
6. Verify context propagation across synchronous and asynchronous calls.
7. Correlate trace IDs with application logs.

Illustrative configuration for an OpenTelemetry Java agent deployment:

bash
```
java \
  -javaagent:/opt/opentelemetry-javaagent.jar \
  -Dotel.service.name=order-service \
  -Dotel.exporter.otlp.endpoint=http://otel-collector:4317 \
  -Dotel.traces.exporter=otlp \
  -jar app.jar
```

This is an illustrative starting point. Actual configuration depends on the agent version, exporter protocol, TLS requirements, and deployment environment.

The Java agent can instrument many common frameworks automatically, reducing the need to create spans manually. Custom spans are useful for important business operations that automatic instrumentation does not capture.

---
Q34. How do you implement distributed tracing in Spring Boot?

Distributed tracing in Spring Boot is implemented using OpenTelemetry or Micrometer Tracing to track a single request as it travels across multiple microservices.

It helps identify performance bottlenecks, troubleshoot failures, and understand request flow across distributed applications.

## 1. Add dependencies

For Spring Boot 3.x, we can use Micrometer Tracing with OpenTelemetry.

For Maven, add these dependencies:

xml

```xml
<dependencies>
    <!-- Micrometer Tracing -->
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>

    <!-- OTLP exporter -->
    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>

    <!-- Actuator -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
</dependencies>
```

## 2. Configure application properties

Configure the tracing sampling probability and OTLP endpoint.

properties

```properties
management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

- Sampling probability `1.0` means 100% of requests are sampled.
- OTLP endpoint sends tracing data to an OpenTelemetry Collector.

Note: The exact configuration properties depend on the Spring Boot version. For Spring Boot 3.5, the following configuration is suitable.

properties

```properties
management.tracing.sampling.probability=1.0

management.opentelemetry.tracing.export.otlp.endpoint=http://localhost:4318/v1/traces
```

Spring Boot's current documentation also provides a dedicated OpenTelemetry starter for newer versions.

Spring Docs

+2

## 3. Propagate trace context between microservices

Suppose we have three microservices:

Order Service

Payment Service

Notification Service

Same trace ID propagated across services

When Order Service calls Payment Service, the trace context is propagated through HTTP headers, typically using the W3C `traceparent` header.

Use Spring Boot's auto-configured `RestClient.Builder` or `WebClient.Builder` to ensure automatic trace propagation.

Example:

java

```java
@Service
public class PaymentService {

    private final RestClient restClient;

    public PaymentService(RestClient.Builder builder) {
        this.restClient = builder
                .baseUrl("http://payment-service")
                .build();
    }

    public String makePayment() {
        return restClient.get()
                .uri("/payment")
                .retrieve()
                .body(String.class);
    }
}
```

## 4. Add custom tracing (optional)

We can create custom spans using Micrometer's `Observation` API.

java

```java
@Service
public class OrderService {

    private final ObservationRegistry registry;

    public OrderService(ObservationRegistry registry) {
        this.registry = registry;
    }

    public void createOrder() {

        Observation.createNotStarted(
                "create-order",
                registry
        ).observe(() -> {
            System.out.println("Creating order...");
        });
    }
}
```

This creates a custom observation that can contribute a trace span.

## 5. Visualize traces

The OpenTelemetry Collector receives the tracing data and exports it to an observability backend, such as Jaeger or Grafana Tempo.

You can visualize:

- Trace ID
- Span ID
- Request execution time
- Service-to-service calls
- Errors and latency

## Real-world example

Suppose a customer places an order:

| Microservice | Execution time |
| --- | --- |
| Order Service | 100 ms |
| Payment Service | 500 ms |
| Notification Service | 200 ms |
| Total | 800 ms |

Distributed tracing helps identify that Payment Service is taking the maximum time.

## Interview-ready answer

"I implement distributed tracing in Spring Boot using Micrometer Tracing integrated with OpenTelemetry.

First, I add the required tracing dependencies and configure the OTLP exporter. Then I configure sampling and use auto-configured RestClient or WebClient builders to propagate trace context between microservices.

I also create custom spans where required and export the tracing data to an OpenTelemetry Collector. Finally, I visualize traces using Jaeger or Grafana Tempo to identify performance bottlenecks, failures, and latency across microservices."

Important interview points:

- Trace ID identifies the complete request.
- Span ID identifies an individual operation.
- Context propagation connects spans across services.
- OpenTelemetry standardizes telemetry collection.
- Jaeger and Grafana Tempo help visualize distributed traces.

For more details: [Spring Boot official tracing documentation](<https://docs.spring.io/spring-boot/reference/actuator/tracing.html?utm_source=chatgpt.com>).

---

# Distributed tracing using Spring Boot + Docker + OpenTelemetry + Jaeger

Let's build a practical example with two Spring Boot microservices, Docker Compose, OpenTelemetry Collector, and Jaeger.

We will simulate an e-commerce application:

- Order Service: receives customer orders.
- Payment Service: processes payments.
- OpenTelemetry Collector: collects tracing data.
- Jaeger: displays distributed traces.

## 1. Architecture

Client / Postman

POST /orders

Order Service

Spring Boot · Port 8081

Payment Service

Spring Boot · Port 8082

OpenTelemetry Collector

OTLP HTTP · Port 4318

Jaeger UI

View traces · Port 16686

We will use Spring Boot 3.5.x and Micrometer Tracing with the OpenTelemetry bridge. This is a supported Spring Boot integration.

Spring Docs

+1

## 2. Project structure

Create the following project:

text

```text
distributed-tracing/
│
├── docker-compose.yml
├── otel-collector-config.yml
│
├── order-service/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/order/
│       │   └── OrderApplication.java
│       └── resources/
│           └── application.properties
│
└── payment-service/
    ├── Dockerfile
    ├── pom.xml
    └── src/main/
        ├── java/com/example/payment/
        │   └── PaymentApplication.java
        └── resources/
            └── application.properties
```

## 3. Order Service

pom.xml

Use Spring Boot 3.5.x and Java 17 or later.

xml

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>

    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>
</dependencies>
```

The parent POM should use the Spring Boot 3.5.x version so dependency versions are managed by Spring Boot.

application.properties

properties

```properties
spring.application.name=order-service
server.port=8081

management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

For Docker, we will override the endpoint using an environment variable.

OrderApplication.java

java

```java
package com.example.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.client.RestClient;

@SpringBootApplication
@RestController
public class OrderApplication {

    private final RestClient restClient;

    public OrderApplication(RestClient.Builder builder) {
        this.restClient = builder
                .baseUrl("http://payment-service:8082")
                .build();
    }

    public static void main(String[] args) {
        SpringApplication.run(
                OrderApplication.class, args);
    }

    @PostMapping("/orders")
    public String createOrder() {

        System.out.println("Order created");

        String payment = restClient.get()
                .uri("/payment")
                .retrieve()
                .body(String.class);

        return "Order successful: " + payment;
    }
}
```

Notice that we use the auto-configured `RestClient.Builder`. This allows Spring Boot to propagate trace context automatically.

Spring Docs

## 4. Payment Service

pom.xml

Use the same dependencies as Order Service.

application.properties

properties

```properties
spring.application.name=payment-service
server.port=8082

management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

PaymentApplication.java

java

```java
package com.example.payment;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
public class PaymentApplication {

    public static void main(String[] args) {
        SpringApplication.run(
                PaymentApplication.class, args);
    }

    @GetMapping("/payment")
    public String processPayment() throws InterruptedException {

        System.out.println("Payment processing");

        Thread.sleep(500);

        return "Payment completed";
    }
}
```

Now both services generate tracing information.

## 5. Dockerfile for both services

Create the following Dockerfile inside each service directory.

order-service/Dockerfile

dockerfile

```dockerfile
FROM maven:3.9-eclipse-temurin-17 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 8081

ENTRYPOINT ["java", "-jar", "app.jar"]
```

payment-service/Dockerfile

Use the same Dockerfile, changing `EXPOSE 8081` to `EXPOSE 8082`.

## 6. OpenTelemetry Collector configuration

Create `otel-collector-config.yml`.

yaml

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:

exporters:
  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/jaeger]
```

Explanation:

- Receiver: accepts trace data from Spring Boot.
- Processor: batches telemetry data.
- Exporter: sends traces to Jaeger.

## 7. Docker Compose configuration

Create `docker-compose.yml` in the root directory.

yaml

```yaml
services:

  order-service:
    build: ./order-service
    container_name: order-service
    ports:
      - "8081:8081"
    environment:
      MANAGEMENT_OTLP_TRACING_ENDPOINT: http://otel-collector:4318/v1/traces
    depends_on:
      - payment-service
      - otel-collector

  payment-service:
    build: ./payment-service
    container_name: payment-service
    ports:
      - "8082:8082"
    environment:
      MANAGEMENT_OTLP_TRACING_ENDPOINT: http://otel-collector:4318/v1/traces
    depends_on:
      - otel-collector

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.143.0
    container_name: otel-collector
    command: ["--config=/etc/otelcol-contrib/config.yaml"]
    volumes:
      - ./otel-collector-config.yml:/etc/otelcol-contrib/config.yaml:ro
    ports:
      - "4317:4317"
      - "4318:4318"
    depends_on:
      - jaeger

  jaeger:
    image: jaegertracing/jaeger:2.14.0
    container_name: jaeger
    ports:
      - "16686:16686"
      - "4317:4317"
      - "4318:4318"
```

The collector uses OTLP gRPC internally to send traces to Jaeger.

## 8. Run the application

Open a terminal in the root project directory.

Step 1: Build and start containers

bash

```bash
docker compose up --build -d
```

Step 2: Check running containers

bash

```bash
docker ps
```

You should see:

- order-service
- payment-service
- otel-collector
- jaeger

Step 3: Test using Postman or curl

bash

```bash
curl -X POST http://localhost:8081/orders
```

Expected response:

text

```text
Order successful: Payment completed
```

## 9. View distributed traces in Jaeger

Open the browser:

Jaeger Dashboard

Local

# [http://localhost:16686](<http://localhost:16686?utm_source=chatgpt.com>)

 Open Jaeger UI

In Jaeger:

1. Select the `order-service` service.
2. Click Find Traces.
3. Open the latest trace.
4. You should see the request flow across both services.

Observability: An Introduction

[confluent.io](<https://www.confluent.io/learn/observability/?utm_source=chatgpt.com>)

Expected trace structure:

text

```text
Trace ID: abc123

Order Service
    |
    |---- POST /orders
    |
    |---- Payment Service
              |
              |---- GET /payment
              |
              |---- Payment processing
```

## 10. What happens internally?

When a customer places an order:

1. Order Service receives the request and creates a trace.
2. It creates a span for the HTTP request.
3. The trace context is propagated to Payment Service through HTTP headers.
4. Payment Service creates a child span belonging to the same trace.
5. Both services export trace data using OTLP.
6. OpenTelemetry Collector receives the data and forwards it to Jaeger.
7. Jaeger displays the complete request timeline.

## 11. Important interview questions

| Question | Answer |
| --- | --- |
| What is Trace ID? | Unique ID for the complete request |
| What is Span ID? | Unique ID for an individual operation |
| What is OTLP? | OpenTelemetry Protocol |
| What is Collector? | Receives, processes and exports telemetry |
| What is Jaeger? | Distributed tracing visualization tool |
| What is context propagation? | Passing trace context between services |
| Why use sampling? | To control the amount of tracing data collected |

Useful troubleshooting commands:

bash

```bash
docker compose logs -f order-service

docker compose logs -f payment-service

docker compose logs -f otel-collector
```

For production, configure sampling appropriately, secure the collector endpoints, and add health checks and retry policies.

Documentation: [Spring Boot 3.5 tracing documentation](<https://docs.spring.io/spring-boot/3.5/reference/actuator/tracing.html?utm_source=chatgpt.com>) · [Spring Boot observability documentation](<https://docs.spring.io/spring-boot/reference/actuator/observability.html?utm_source=chatgpt.com>).

Interview takeaway: Spring Boot + Micrometer Tracing + OpenTelemetry Collector + Jaeger is a practical combination for implementing and visualizing distributed tracing in Docker-based microservices.

### Q35. What is OpenTelemetry?

Answer: OpenTelemetry is an open-source observability framework for generating, collecting, and exporting telemetry data.

Its core signals include:

- Traces.
- Metrics.
- Logs.

It provides APIs, SDKs, instrumentation libraries, and a Collector.

The Collector can receive telemetry from applications, process or transform it, and export it to compatible observability backends. OpenTelemetry is not itself a trace-storage database or visualization platform.

OpenTelemetry (OTel) is an open-source, vendor-neutral observability framework used to collect, generate, process, and export telemetry data from applications and infrastructure.

It helps developers and DevOps engineers understand application performance, troubleshoot issues, and monitor distributed systems.

### Three main types of telemetry data

1. Traces: Track a request as it travels across multiple services. They help identify where delays or failures occur.
2. Metrics: Numerical measurements such as CPU usage, memory consumption, request count, and response time.
3. Logs: Records of events generated by an application, useful for debugging and troubleshooting.

### Key components of OpenTelemetry

- Instrumentation: Adds telemetry collection to applications.
- SDK: Generates and manages telemetry data.
- Collector: Receives, processes, and exports telemetry data.
- Exporters: Send telemetry data to monitoring platforms such as Jaeger, Prometheus, Grafana, and other observability backends.

### How OpenTelemetry works

Application / Microservices

OpenTelemetry SDK

Collects traces, metrics, and logs

OpenTelemetry Collector

Receives, processes, and exports data

Observability Tools

Jaeger, Prometheus, Grafana, etc.

### Benefits of OpenTelemetry

- Vendor-neutral and open-source.
- Supports distributed tracing.
- Helps identify application bottlenecks.
- Provides centralized telemetry collection.
- Supports multiple programming languages.
- Integrates with different monitoring and observability tools.

### Real-world example

Suppose an e-commerce application has three microservices:

- User Service
- Order Service
- Payment Service

When a customer places an order, OpenTelemetry tracks the request across all three services. If the Payment Service takes 5 seconds to respond, distributed tracing helps identify that service as the source of the delay.

Interview one-line answer:

OpenTelemetry is an open-source, vendor-neutral observability framework that provides APIs, SDKs, and a Collector to generate, collect, process, and export traces, metrics, and logs for monitoring and troubleshooting distributed applications.

### Q36. What is the difference between head-based and tail-based sampling?

Answer:

- Head-based sampling: The sampling decision is made near the beginning of the trace. It is relatively simple and can reduce instrumentation export volume early.
- Tail-based sampling: The decision is made after spans have been collected, allowing policies based on trace characteristics such as errors or duration.

For example, a head-based policy might sample 10% of traces. A tail-based policy might retain all traces with errors or unusually high latency, subject to its configuration and resource limits.

Tail-based sampling can preserve diagnostically valuable traces, but it requires infrastructure capable of collecting and evaluating trace data before making the final sampling decision.

### Q37. How would you troubleshoot a trace that is missing spans?

Answer:

I would investigate in this order:

1. Confirm that all relevant services are instrumented.
2. Verify that the incoming trace context is extracted correctly.
3. Check whether outgoing HTTP or messaging clients propagate context.
4. Inspect sampling configuration.
5. Check exporter errors, Collector logs, and backend ingestion limits.
6. Verify that asynchronous execution preserves context.
7. Confirm that the spans fall within the same trace and expected time window.

The cause may be missing instrumentation, broken propagation, sampling, dropped telemetry, or a backend query issue. Missing spans do not necessarily mean that the underlying operation never happened.

---
# Q37. How would you troubleshoot a trace that is missing spans? Complete Code Example

Answer:

When a distributed trace is missing spans, I troubleshoot the complete observability pipeline, starting from instrumentation and ending with the tracing backend.

For example, suppose an application has three microservices:

- Order Service
- Payment Service
- Inventory Service

The expected trace is:

text

```text
Order Service
    |
    |---- Payment Service
    |         |
    |         |---- Database
    |
    |---- Inventory Service
              |
              |---- Database
```

But in Jaeger or Grafana Tempo, I can see only Order Service and Payment Service.

This means some spans might not have been created, propagated, recorded, exported, or stored.

## 1. Common reasons for missing spans

| Possible issue | What to check |
| --- | --- |
| Missing instrumentation | OpenTelemetry agent or SDK configuration |
| Context propagation failure | Trace ID and Span ID in HTTP headers |
| Sampling | Head-based or tail-based sampling configuration |
| Exporter failure | OTLP endpoint and exporter logs |
| Collector drops data | Collector memory, queues and batch processor |
| Async execution | Context propagation across threads |
| Incorrect configuration | Service name and endpoint |
| Backend issues | Jaeger or Tempo ingestion and retention |

## 2. Architecture for troubleshooting

Order Service

OpenTelemetry instrumentation

W3C Trace Context headers

Payment Service

HTTP server and client spans

OpenTelemetry Collector

Receive → Process → Export

Jaeger / Grafana Tempo

Visualize complete distributed traces

Let's implement a working Spring Boot example to identify missing spans.

## 3. Create the Spring Boot project

We will use:

- Java 17+
- Spring Boot 3.x
- Micrometer Tracing
- OpenTelemetry
- OpenTelemetry Collector
- Jaeger

### Maven dependencies

Add these dependencies to both Order Service and Payment Service.

`pom.xml`

xml

```xml

<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <!-- Micrometer tracing with OpenTelemetry -->
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>

    <!-- Export traces using OTLP -->
    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>

</dependencies>
```

## 4. Configure OpenTelemetry in Order Service

`application.yml`

yaml

```yaml

server:
  port: 8081

spring:
  application:
    name: order-service

management:
  tracing:
    sampling:
      probability: 1.0

  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces

  endpoints:
    web:
      exposure:
        include: health,info,metrics

logging:
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

Important configurations:

- `sampling.probability: 1.0` means sample 100% of traces for this troubleshooting example.
- OTLP endpoint sends trace data to the OpenTelemetry Collector.
- Logging pattern includes trace ID and span ID.

For production, use an appropriate sampling strategy rather than sampling every trace.

## 5. Create Order Service

`OrderServiceApplication.java`

java

```java

package com.example.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrderServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            OrderServiceApplication.class, args
        );
    }
}
```

### Create Order Controller

`OrderController.java`

java

```java

package com.example.order;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public String createOrder() {

        orderService.processOrder();

        return "Order created successfully";
    }
}
```

### Create Order Service with custom spans

`OrderService.java`

java

```java

package com.example.order;

import io.micrometer.tracing.Span;
import io.micrometer.tracing.Tracer;

import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class OrderService {

    private final Tracer tracer;
    private final RestClient restClient;

    public OrderService(
        Tracer tracer,
        RestClient.Builder builder) {

        this.tracer = tracer;

        this.restClient = builder
            .baseUrl("http://localhost:8082")
            .build();
    }

    public void processOrder() {

        Span span = tracer.nextSpan()
            .name("process-order")
            .start();

        try (Tracer.SpanInScope scope =
                 tracer.withSpan(span)) {

            span.tag("order.id", "ORD101");

            System.out.println(
                "Processing order..."
            );

            // Call Payment Service
            String paymentResponse = restClient
                .post()
                .uri("/payments")
                .retrieve()
                .body(String.class);

            System.out.println(paymentResponse);

        } catch (Exception exception) {

            span.error(exception);
            throw exception;

        } finally {

            span.end();
        }
    }
}
```

Important: We inject Spring Boot's auto-configured `RestClient.Builder`. This allows Micrometer's HTTP observation instrumentation to create client spans and propagate trace context.

## 6. Create Payment Service

`application.yml`

yaml

```yaml

server:
  port: 8082

spring:
  application:
    name: payment-service

management:
  tracing:
    sampling:
      probability: 1.0

  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces

logging:
  pattern:
    level: "%5p [${spring.application.name:},%X{traceId:-},%X{spanId:-}]"
```

`PaymentServiceApplication.java`

java

```java

package com.example.payment;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class PaymentServiceApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            PaymentServiceApplication.class, args
        );
    }
}
```

### Create Payment Controller

`PaymentController.java`

java

```java

package com.example.payment;

import io.micrometer.tracing.Span;
import io.micrometer.tracing.Tracer;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/payments")
public class PaymentController {

    private final Tracer tracer;

    public PaymentController(Tracer tracer) {
        this.tracer = tracer;
    }

    @PostMapping
    public String processPayment() {

        Span span = tracer.nextSpan()
            .name("process-payment")
            .start();

        try (Tracer.SpanInScope scope =
                 tracer.withSpan(span)) {

            span.tag("payment.method", "CARD");

            System.out.println(
                "Processing payment..."
            );

            // Simulate payment processing
            Thread.sleep(500);

            return "Payment successful";

        } catch (Exception exception) {

            span.error(exception);

            throw new RuntimeException(exception);

        } finally {

            span.end();
        }
    }
}
```

The HTTP server instrumentation creates the incoming server span, and our custom code creates an additional `process-payment` span.

## 7. Configure OpenTelemetry Collector

The Collector receives spans from both services, processes them and exports them to Jaeger.

`otel-collector-config.yaml`

yaml

```yaml

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
    spike_limit_mib: 128

  batch:
    timeout: 5s
    send_batch_size: 512

exporters:
  debug:
    verbosity: detailed

  otlp/jaeger:
    endpoint: jaeger:4317
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug, otlp/jaeger]
```

This configuration helps us inspect spans at the Collector before they reach Jaeger.

## 8. Run Jaeger and OpenTelemetry Collector using Docker

`docker-compose.yml`

yaml

```yaml

services:

  jaeger:
    image: jaegertracing/all-in-one:1.65
    container_name: jaeger
    ports:
      - "16686:16686"
      - "4317:4317"
    environment:
      COLLECTOR_OTLP_ENABLED: "true"

  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.120.0
    container_name: otel-collector
    command:
      - "--config=/etc/otelcol-contrib/config.yaml"
    volumes:
      - ./otel-collector-config.yaml:/etc/otelcol-contrib/config.yaml
    ports:
      - "4317:4317"
      - "4318:4318"
    depends_on:
      - jaeger
```

Start the infrastructure:

bash

```bash
docker compose up -d
```

Start both Spring Boot applications.

- Order Service: port 8081
- Payment Service: port 8082
- OpenTelemetry Collector: port 4318
- Jaeger UI: port 16686

## 9. Test the distributed trace

Send a request using Postman or curl.

bash

```bash
curl -X POST http://localhost:8081/orders
```

Expected response:

text

```text
Order created successfully
```

Open Jaeger:

[Open Jaeger UI](<http://localhost:16686?utm_source=chatgpt.com>)

Select `order-service` and click Find Traces.

You should see a trace similar to this:

Expected distributed trace

Expected

order-service

HTTP POST /orders — server span

process-order

Custom span

HTTP POST /payments

HTTP client span

payment-service

HTTP POST /payments — server span

process-payment

Custom span

All spans should share the same trace ID, while each span has its own span ID.

## 10. How to troubleshoot missing spans

Now let's deliberately investigate some common problems.

### Problem 1: Trace ID is different between services

Reason: Trace context is not being propagated.

For W3C Trace Context, the HTTP request should contain a header like:

http

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

Check:

- Is the traceparent header present?
- Is the HTTP client instrumented?
- Are you using Spring's auto-configured RestClient.Builder?
- Is a proxy or gateway removing tracing headers?

If the trace ID changes between services, investigate context propagation.

### Problem 2: Custom spans are missing

Reason: Span creation or lifecycle management may be incorrect.

Check that:

- The span is started.
- The span is ended.
- The span is created using the configured tracer.
- The span is not accidentally created with an unrelated trace context.

Example:

java

```java
Span span = tracer.nextSpan()
    .name("payment-processing")
    .start();

try (Tracer.SpanInScope scope =
         tracer.withSpan(span)) {

    // Business logic

} finally {
    span.end();
}
```

### Problem 3: Spans disappear during asynchronous execution

Reason: Trace context may not propagate across manually created threads.

For example, this is problematic:

java

```java
new Thread(() -> {
    paymentService.processPayment();
}).start();
```

The new thread may not inherit the current tracing context.

Use Spring's context-propagating task executor instead.

For example:

java

```java
@Configuration
public class AsyncConfig {

    @Bean
    public ContextPropagatingTaskDecorator
        contextPropagatingTaskDecorator() {

        return new ContextPropagatingTaskDecorator();
    }

    @Bean
    public ThreadPoolTaskExecutor taskExecutor(
        ContextPropagatingTaskDecorator decorator) {

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);

        executor.setTaskDecorator(decorator);

        executor.initialize();

        return executor;
    }
}
```

Required import:

java

```java
import org.springframework.core.task.support
    .ContextPropagatingTaskDecorator;
```

This requires Micrometer Context Propagation support and proper task-executor configuration.

### Problem 4: Collector is dropping spans

Check Collector logs:

bash

```bash
docker logs otel-collector
```

Look for:

- Export failures.
- Queue capacity issues.
- Memory limiter activation.
- Receiver errors.
- Network connectivity problems.

Also inspect Collector internal telemetry, especially receiver accepted/refused spans, processor dropped spans, and exporter sent/failed spans.

### Problem 5: Sampling is dropping spans

For troubleshooting, temporarily configure:

yaml

```yaml
management:
  tracing:
    sampling:
      probability: 1.0
```

This helps determine whether sampling is responsible.

Remember that tail-based sampling can also discard an entire trace at the Collector, depending on its policy.

## 11. Check whether spans are being dropped

The most useful troubleshooting technique is to check each stage independently.

| Pipeline stage | What to verify |
| --- | --- |
| Application | Are spans being created? |
| Instrumentation | Is context propagation working? |
| Exporter | Are spans successfully exported? |
| Collector receiver | Are spans accepted? |
| Collector processor | Are spans dropped or filtered? |
| Collector exporter | Are spans successfully sent? |
| Jaeger | Are traces stored and displayed? |

Useful commands:

bash

```bash
# Check Collector logs
docker logs otel-collector

# Check Jaeger logs
docker logs jaeger

# Check running containers
docker ps

# Check Order Service health
curl http://localhost:8081/actuator/health
```

Docker configuration correction: In the Compose example, publish port 4317 only if needed. Both Jaeger and Collector cannot bind the same host port. Since the applications use OTLP HTTP on 4318, you can remove the Collector's `4317:4317` mapping.

## 12. Production troubleshooting checklist

When I encounter missing spans in production, I follow this sequence:

- [ ]Verify OpenTelemetry instrumentation.
- [ ]Check trace ID propagation between microservices.
- [ ]Verify sampling configuration.
- [ ]Check HTTP client and server instrumentation.
- [ ]Verify asynchronous context propagation.
- [ ]Check OTLP exporter endpoint and connectivity.
- [ ]Inspect Collector receiver and processor metrics.
- [ ]Check Collector memory and queue utilization.
- [ ]Inspect exporter failures.
- [ ]Verify Jaeger or Tempo ingestion.

## 13. Interview-ready answer

If the interviewer asks, "How would you troubleshoot a trace that is missing spans?", you can answer:

"First, I identify which service or operation is missing from the distributed trace.

Then I troubleshoot the OpenTelemetry pipeline step by step.

1. I verify that instrumentation is enabled in the missing microservice.
2. I check whether trace context, such as trace ID and span ID, is propagated through HTTP headers.
3. I verify sampling configuration to ensure spans are not being discarded.
4. I check asynchronous execution because context propagation can fail across threads.
5. I inspect the OTLP exporter configuration and application logs.
6. I check OpenTelemetry Collector metrics to identify dropped spans or export failures.
7. Finally, I verify whether Jaeger or Grafana Tempo successfully receives and stores the spans.

I also use 100% sampling temporarily in a controlled troubleshooting environment to identify sampling-related issues.

This approach helps me identify whether the problem is in instrumentation, context propagation, sampling, exporting, Collector processing, or the tracing backend."

Remember this troubleshooting sequence:

Application → Propagation → Sampling → Exporter → Collector → Jaeger / Tempo

---

# Q37. How would you troubleshoot a trace that is missing spans? – Complete Code Example

Let's understand this with a practical example using Java, Spring Boot, OpenTelemetry, and Jaeger.

Imagine we have three microservices:

1. Order Service – receives an order request.
2. Payment Service – processes payment.
3. Inventory Service – checks product availability.

Expected trace:

## Expected distributed trace

Order Service

`POST /orders`

Span 1

Payment Service

`POST /payments`

Span 2

Inventory Service

`GET /inventory`

Span 3

Suppose Jaeger displays only the Order Service and Payment Service spans. The Inventory Service span is missing.

Let's troubleshoot it step by step.

## 1. Project structure

text

```text
distributed-tracing/
│
├── order-service/
│   ├── pom.xml
│   └── src/main/java/com/example/order/
│       └── OrderApplication.java
│
├── payment-service/
│   ├── pom.xml
│   └── src/main/java/com/example/payment/
│       └── PaymentApplication.java
│
├── inventory-service/
│   ├── pom.xml
│   └── src/main/java/com/example/inventory/
│       └── InventoryApplication.java
│
└── docker-compose.yml
```

## 2. Maven dependencies

Add these dependencies to all three services.

pom.xml

xml

```xml
<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>

    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

</dependencies>
```

Use compatible Spring Boot and Micrometer versions in your project.

## 3. Order Service code

The Order Service calls Payment Service.

OrderApplication.java

java

```java
package com.example.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.client.RestClient;

@SpringBootApplication
@RestController
public class OrderApplication {

    private final RestClient restClient;

    public OrderApplication(RestClient.Builder builder) {
        this.restClient = builder.build();
    }

    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }

    @GetMapping("/orders")
    public String createOrder() {

        System.out.println("Order processing started");

        String response = restClient.get()
                .uri("http://localhost:8082/payments")
                .retrieve()
                .body(String.class);

        return "Order completed: " + response;
    }
}
```

## 4. Payment Service code

Payment Service calls Inventory Service.

PaymentApplication.java

java

```java
package com.example.payment;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.client.RestClient;

@SpringBootApplication
@RestController
public class PaymentApplication {

    private final RestClient restClient;

    public PaymentApplication(RestClient.Builder builder) {
        this.restClient = builder.build();
    }

    public static void main(String[] args) {
        SpringApplication.run(PaymentApplication.class, args);
    }

    @GetMapping("/payments")
    public String processPayment() {

        System.out.println("Payment processing started");

        String response = restClient.get()
                .uri("http://localhost:8083/inventory")
                .retrieve()
                .body(String.class);

        return "Payment successful. " + response;
    }
}
```

## 5. Inventory Service code

InventoryApplication.java

java

```java
package com.example.inventory;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.*;

@SpringBootApplication
@RestController
public class InventoryApplication {

    public static void main(String[] args) {
        SpringApplication.run(
                InventoryApplication.class, args);
    }

    @GetMapping("/inventory")
    public String checkInventory() {

        System.out.println("Inventory checking started");

        return "Inventory available";
    }
}
```

## 6. Configure distributed tracing

Add the following configuration to each service.

application.properties – Order Service

properties

```properties
spring.application.name=order-service
server.port=8081

management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

Payment Service

properties

```properties
spring.application.name=payment-service
server.port=8082

management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

Inventory Service

properties

```properties
spring.application.name=inventory-service
server.port=8083

management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

Here:

- `sampling.probability=1.0` means all traces are sampled.
- OTLP endpoint sends trace data to the OpenTelemetry Collector.
- Spring Boot's instrumented HTTP client propagates trace context automatically when configured correctly.

## 7. Run Jaeger using Docker

For a simple local demonstration, use Jaeger's all-in-one image with OTLP enabled.

docker-compose.yml

yaml

```yaml
services:
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"
      - "4317:4317"
      - "4318:4318"
    environment:
      - COLLECTOR_OTLP_ENABLED=true
```

Start Jaeger:

bash

```bash
docker compose up -d
```

Start all three Spring Boot services.

## 8. Test the application

Execute:

bash

```bash
curl http://localhost:8081/orders
```

Expected response:

text

```text
Order completed: Payment successful. Inventory available
```

Open Jaeger:

`http://localhost:16686`

Select the service `order-service` and find the trace.

Expected spans:

text

```text
order-service
    |
    |---- GET /orders
             |
             |---- payment-service
                       |
                       |---- GET /payments
                                  |
                                  |---- inventory-service
                                             |
                                             |---- GET /inventory
```

## 9. Simulate a missing span and troubleshoot

Suppose the Inventory Service span is missing.

Here is how I would investigate:

| Troubleshooting step | What I check |
| --- | --- |
| 1. Instrumentation | Is Inventory Service instrumented? |
| 2. Context extraction | Does it receive the `traceparent` header? |
| 3. Context propagation | Does Payment Service send the trace context? |
| 4. Sampling | Is the trace being sampled? |
| 5. Exporter | Are there OTLP export errors? |
| 6. Collector | Are spans being dropped? |
| 7. Backend | Is Jaeger ingesting and displaying the spans? |

### Important: Check trace context propagation

For W3C Trace Context, the HTTP request should contain a header similar to:

http

```http
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The same trace ID should be propagated across all three services.

If Payment Service does not propagate this header, Inventory Service might create a separate trace instead of appearing under the original trace.

### Check exporter errors

Look for errors such as:

text

```text
Failed to export spans

Connection refused

OTLP exporter timeout

Failed to send telemetry
```

These indicate that spans may not be reaching the Collector or backend.

### Check asynchronous execution

If the application uses `@Async`, executors, or message queues, verify that trace context is propagated across thread or messaging boundaries.

## 10. Interview-ready answer

If the interviewer asks this question, you can explain it like this:

"I would troubleshoot missing spans systematically.

First, I would verify that all microservices are instrumented correctly.

Second, I would check distributed trace context propagation using the W3C Trace Context header, especially the traceparent header.

Third, I would verify that outgoing HTTP clients and messaging clients propagate the context correctly.

Fourth, I would inspect sampling configuration to ensure spans are not being discarded.

Fifth, I would check exporter errors, OpenTelemetry Collector logs, and backend ingestion limits.

I would also investigate asynchronous execution to ensure context is maintained across threads.

Finally, I would verify that all spans belong to the same trace ID and check the time range and backend queries.

For example, if Order Service and Payment Service spans are visible but Inventory Service is missing, I would first check whether Payment Service propagates the trace context to Inventory Service.

The important point is that missing spans do not necessarily mean the operation never happened. They may have been lost because of instrumentation, propagation, sampling, exporting, or backend ingestion issues."

Key interview takeaway: Always troubleshoot from application instrumentation → context propagation → sampling → exporter → Collector → tracing backend.

---

Instrumented means adding monitoring/tracing code or libraries to an application so that we can observe what is happening inside it.

In distributed tracing (OpenTelemetry), instrumentation allows us to automatically or manually create spans for operations performed by an application.

### Simple example

Suppose we have three microservices:

- Order Service
- Payment Service
- Inventory Service

Without instrumentation, we can see only application logs:

text

```text
Order processing started
Payment processing started
Inventory checking started
```

But we don't know:

- How much time each service took.
- Which service called another service.
- Where an error occurred.
- Which request caused the problem.

### With OpenTelemetry instrumentation

We add the OpenTelemetry libraries to our Spring Boot application.

xml

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
```

Now Spring Boot can automatically create tracing spans for supported operations, such as incoming HTTP requests and instrumented outgoing HTTP calls.

For example:

text

```text
Trace ID: abc123

Order Service
   Span: POST /orders
   Duration: 100 ms

      Payment Service
         Span: GET /payments
         Duration: 60 ms

            Inventory Service
               Span: GET /inventory
               Duration: 20 ms
```

### Types of instrumentation

| Type | Meaning |
| --- | --- |
| Automatic instrumentation | Library automatically creates spans without manually writing tracing code. |
| Manual instrumentation | Developer writes code to create custom spans for specific business operations. |

### Manual instrumentation example

java

```java
@Autowired
private io.micrometer.tracing.Tracer tracer;

public void processOrder() {

    var span = tracer.nextSpan()
            .name("process-order")
            .start();

    try (var scope = tracer.withSpan(span)) {

        System.out.println("Processing order");

        // Business logic

    } finally {
        span.end();
    }
}
```

This manually creates a span named `process-order`.

### Real-life analogy

Think of instrumentation like installing CCTV cameras in different rooms of an office.

- Without instrumentation: You know the office is working, but cannot see what happens inside each room.
- With instrumentation: You can observe activities, time taken, and where problems occur.

Interview one-line answer:

"Instrumentation means adding tracing libraries or custom tracing code to an application so that we can capture telemetry data such as traces, spans, execution time, errors, and service dependencies using tools like OpenTelemetry."

---

# Correlation ID, MDC, Trace ID, Span ID, and Distributed Tracing using Spring Boot

These concepts are very important in microservices interviews, especially when troubleshooting production issues across multiple services.

Let's understand each concept with a practical Spring Boot example.

## 1. Understand the difference

| Concept | Meaning | Example |
| --- | --- | --- |
| Correlation ID | Identifies a complete business request across services | `CORR-101` |
| Trace ID | Identifies one distributed trace | `abc123...` |
| Span ID | Identifies one operation within a trace | `span001` |
| Parent Span ID | Identifies the parent operation | `span000` |
| MDC | Stores diagnostic information in logging context | traceId, correlationId |
| Log | Records an application event | Payment processed |

### Simple explanation

- Correlation ID: Helps identify all logs belonging to the same business request.
- Trace ID: Connects all spans belonging to one distributed transaction.
- Span ID: Identifies an individual operation inside that transaction.
- MDC: Makes these IDs automatically available in application logs.

## 2. Real-world microservices example

Suppose a customer places an order.

The request travels through three microservices:

1. Order Service
2. Payment Service
3. Inventory Service

Client

Correlation ID: CORR-101

Order Service

Span ID: SPAN-001Trace ID: TRACE-ABC

Correlation ID: CORR-101

Payment Service

Span ID: SPAN-002Trace ID: TRACE-ABC

Correlation ID: CORR-101

Inventory Service

Span ID: SPAN-003Trace ID: TRACE-ABC

Correlation ID: CORR-101

Notice:

- Correlation ID remains the same.
- Trace ID remains the same.
- Span ID changes for each operation.

This makes it easy to find the complete request across multiple microservices.

## 3. How MDC works in Spring Boot

MDC stands for Mapped Diagnostic Context.

It is provided by logging frameworks such as SLF4J with Logback.

MDC allows us to store values such as:

java

```java
MDC.put("correlationId", "CORR-101");
MDC.put("traceId", "TRACE-ABC");
MDC.put("spanId", "SPAN-001");
```

Then we can use these values automatically in logs.

Example:

java

```java
log.info("Order processing started");
log.info("Payment processing started");
log.info("Order processing completed");
```

Output:

text

```text
[CORR-101] [TRACE-ABC] [SPAN-001]
Order processing started

[CORR-101] [TRACE-ABC] [SPAN-002]
Payment processing started
```

We do not need to pass these IDs manually into every log statement.

Important: MDC is generally thread-local. It does not automatically propagate to arbitrary asynchronous threads. Use context propagation or explicitly manage and restore MDC when moving work between threads.

## 4. Complete Spring Boot implementation

Let's implement two microservices:

- Order Service – port 8081
- Payment Service – port 8082

We will implement:

- Correlation ID generation.
- MDC logging.
- Automatic Trace ID and Span ID.
- HTTP header propagation.
- Distributed tracing using Micrometer and OpenTelemetry.

### Step 1: Add dependencies

Add these dependencies to both services.

`pom.xml`

xml

```xml

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>

    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>
</dependencies>
```

Spring Boot's dependency management should manage compatible versions.

### Step 2: Configure application.yml

Order Service:

yaml

```yaml
server:
  port: 8081

spring:
  application:
    name: order-service

management:
  tracing:
    sampling:
      probability: 1.0

  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
```

Payment Service:

yaml

```yaml
server:
  port: 8082

spring:
  application:
    name: payment-service

management:
  tracing:
    sampling:
      probability: 1.0

  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
```

### Step 3: Create Correlation ID Filter

This filter generates a correlation ID for every incoming request.

If a valid correlation ID already exists, it reuses that ID.

`CorrelationIdFilter.java`

java

```java

package com.example.common;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;

import org.slf4j.MDC;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.UUID;

@Component
public class CorrelationIdFilter
        extends OncePerRequestFilter {

    private static final String HEADER =
        "X-Correlation-ID";

    private static final String MDC_KEY =
        "correlationId";

    @Override
    protected void doFilterInternal(
        HttpServletRequest request,
        HttpServletResponse response,
        FilterChain filterChain)
        throws ServletException, IOException {

        String correlationId =
            request.getHeader(HEADER);

        // Validate incoming ID
        if (correlationId == null ||
            !correlationId.matches("[a-zA-Z0-9_-]{1,64}")) {

            correlationId = UUID.randomUUID().toString();
        }

        try {
            MDC.put(MDC_KEY, correlationId);

            response.setHeader(
                HEADER, correlationId
            );

            filterChain.doFilter(request, response);

        } finally {
            MDC.remove(MDC_KEY);
        }
    }
}
```

What happens here?

1. Request comes into Order Service.
2. Filter checks `X-Correlation-ID`.
3. If missing or invalid, a new UUID is generated.
4. Correlation ID is stored in MDC.
5. All logs within the request can access it.
6. MDC is cleaned up after request processing.

### Step 4: Configure logging pattern

`logback-spring.xml`

xml

```xml

<configuration>

    <include resource=
        "org/springframework/boot/logging/logback/defaults.xml"/>

    <include resource=
        "org/springframework/boot/logging/logback/console-appender.xml"/>

    <property name="CONSOLE_LOG_PATTERN"
        value="%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level [%X{correlationId:-}] [%X{traceId:-}] [%X{spanId:-}] %logger{36} - %msg%n"/>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>

</configuration>
```

Now our logs automatically display:

- Correlation ID
- Trace ID
- Span ID

Micrometer Tracing populates `traceId` and `spanId` in MDC when a tracing span is active. Our custom filter populates `correlationId`.

### Step 5: Propagate Correlation ID to downstream services

We must forward the correlation ID from Order Service to Payment Service.

Create a `RestClient` configuration.

`RestClientConfig.java`

java

```java

package com.example.order.config;

import org.slf4j.MDC;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient paymentRestClient(
        RestClient.Builder builder) {

        return builder
            .baseUrl("http://localhost:8082")
            .requestInterceptor(
                (request, body, execution) -> {

                    String correlationId =
                        MDC.get("correlationId");

                    if (correlationId != null) {
                        request.getHeaders().set(
                            "X-Correlation-ID",
                            correlationId
                        );
                    }

                    return execution.execute(
                        request, body
                    );
                }
            )
            .build();
    }
}
```

Important: We use Spring Boot's auto-configured `RestClient.Builder`. Its Micrometer HTTP observation instrumentation propagates the W3C `traceparent` header automatically. Our interceptor separately propagates the business correlation ID.

### Step 6: Create Order Service

`OrderService.java`

java

```java

package com.example.order.service;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class OrderService {

    private static final Logger log =
        LoggerFactory.getLogger(OrderService.class);

    private final RestClient paymentRestClient;

    public OrderService(RestClient paymentRestClient) {
        this.paymentRestClient = paymentRestClient;
    }

    public String processOrder() {

        log.info("Order processing started");

        String response = paymentRestClient
            .post()
            .uri("/payments")
            .retrieve()
            .body(String.class);

        log.info("Payment response received");

        log.info("Order processing completed");

        return response;
    }
}
```

`OrderController.java`

java

```java

package com.example.order.controller;

import com.example.order.service.OrderService;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public String createOrder() {
        return orderService.processOrder();
    }
}
```

### Step 7: Create Payment Service

`PaymentController.java`

java

```java

package com.example.payment;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/payments")
public class PaymentController {

    private static final Logger log =
        LoggerFactory.getLogger(PaymentController.class);

    @PostMapping
    public String processPayment() {

        log.info("Payment processing started");

        log.info("Payment validation completed");

        log.info("Payment completed successfully");

        return "Payment successful";
    }
}
```

Payment Service also uses the same `CorrelationIdFilter` implementation. Put it in a shared module or copy it into both services.

## 5. Expected log output

Call Order Service:

bash

```bash
curl -X POST http://localhost:8081/orders \
-H "X-Correlation-ID: CORR-101"
```

Response:

text

```text
Payment successful
```

Order Service logs:

text

```text
INFO [CORR-101] [abc123] [span001]
Order processing started

INFO [CORR-101] [abc123] [span001]
Payment response received

INFO [CORR-101] [abc123] [span001]
Order processing completed
```

Payment Service logs:

text

```text
INFO [CORR-101] [abc123] [span002]
Payment processing started

INFO [CORR-101] [abc123] [span002]
Payment validation completed

INFO [CORR-101] [abc123] [span002]
Payment completed successfully
```

Notice:

| Field | Order Service | Payment Service |
| --- | --- | --- |
| Correlation ID | CORR-101 | CORR-101 |
| Trace ID | abc123 | abc123 |
| Span ID | span001 | span002 |

The IDs above are illustrative.

## 6. How everything works together

## Request lifecycle

1. Client sends request
   `X-Correlation-ID: CORR-101`
2. Correlation ID Filter
   Reads or generates the correlation ID and puts it in MDC.
3. Micrometer Tracing
   Creates the server span and trace context.
4. Order Service calls Payment Service
   Sends both `X-Correlation-ID` and `traceparent`.
5. Payment Service receives request
   Continues the distributed trace and adds the correlation ID to MDC.
6. Logs and traces are exported
   Logs contain correlation information, while spans are exported to Jaeger or Tempo.

## 7. Difference between Correlation ID and Trace ID

This is a very common interview question.

| Correlation ID | Trace ID |
| --- | --- |
| Business-level request identifier | Distributed tracing identifier |
| Can be generated by application | Generated by tracing instrumentation |
| Usually passed through custom HTTP headers | Propagated using `traceparent` |
| Helps search related logs | Helps visualize distributed execution |
| Can span multiple traces if designed that way | Identifies one trace |

Important: Correlation ID and Trace ID are not necessarily the same. A single business operation can even involve multiple distributed traces.

## 8. Important interview questions

Q1. Why do we use MDC?

MDC stores contextual information such as correlation ID, trace ID and span ID, allowing us to include them automatically in logs.

Q2. Does MDC automatically propagate between microservices?

No. MDC is local to the application execution context. We must propagate correlation IDs through HTTP headers. Distributed tracing instrumentation propagates trace context through headers such as `traceparent`.

Q3. Does MDC work with multithreading?

Not automatically. MDC is generally thread-local. For asynchronous execution, use Micrometer Context Propagation or an appropriate context-aware executor.

Q4. Who generates Trace ID and Span ID?

OpenTelemetry instrumentation or the tracing implementation generates them. Micrometer Tracing integrates with the instrumentation and exposes them to Spring Boot applications.

Q5. Can we use Correlation ID without OpenTelemetry?

Yes. We can implement correlation IDs using a servlet filter, MDC and HTTP headers without any distributed tracing framework.

Q6. Where can we visualize Trace ID and Span ID?

- Jaeger
- Grafana Tempo
- Zipkin
- Grafana with a supported tracing backend

## 9. Final interview answer

You can explain it like this:

"In my Spring Boot microservices architecture, I use Correlation ID, MDC and Micrometer Tracing for end-to-end request tracking.

When a request enters the application, a servlet filter generates or reads the correlation ID and stores it in MDC.

Micrometer Tracing automatically generates Trace ID and Span ID and adds them to the logging context.

When one microservice calls another, the correlation ID is propagated through a custom HTTP header, while trace context is automatically propagated using W3C Trace Context.

As a result, I can search logs using the correlation ID and visualize the complete distributed request using the Trace ID in Jaeger or Grafana Tempo.

This helps us troubleshoot production issues, identify slow services, and debug failures across multiple microservices."

One important production note: Always clear MDC in a `finally` block, as shown in the filter. Otherwise, pooled threads can accidentally retain information from previous requests.

### Q38. How do you trace asynchronous Kafka communication?

Answer: The producer creates or continues a trace and injects the appropriate tracing context into Kafka message headers. The consumer extracts that context and creates a related processing span.

The trace can then connect:

`HTTP Request → Order Service → Kafka Publish → Kafka Consumer → Inventory Update`

Depending on the messaging pattern and tracing implementation, the relationship may be represented through parent-child spans or span links.

I would verify that the Kafka instrumentation supports the client library and that context propagation works across the producer and consumer boundaries. Retries and dead-letter queues should also be instrumented so that failed processing can be investigated.

---
# Q38. How do you trace asynchronous Kafka communication in Spring Boot?

Answer:

To trace asynchronous Kafka communication, I use distributed tracing with OpenTelemetry or Micrometer Tracing.

In synchronous communication, trace context is generally propagated through HTTP headers.

In asynchronous Kafka communication, trace context must be propagated through Kafka message headers.

For example, suppose we have three microservices:

1. Order Service publishes an order event to Kafka.
2. Payment Service consumes the event and processes payment.
3. Inventory Service consumes the payment event and updates inventory.

We need to maintain trace context across these asynchronous operations.

## 1. Architecture

Order Service

Creates order and publishes OrderCreated

Kafka message headers: traceparent

Kafka: order-events

Message broker

Payment Service

Consumes event and processes payment

Kafka message headers: traceparent

Kafka: payment-events

Inventory Service

Consumes event and updates inventory

All services export their spans to OpenTelemetry Collector and Jaeger/Tempo.

## 2. How trace context travels through Kafka

Suppose Order Service generates:

text

```text
Trace ID: abc123
Span ID: span001
```

When it publishes a Kafka message, tracing instrumentation injects trace context into Kafka headers.

Example:

text

```text
Kafka Message Headers:

traceparent:
00-abc123...-span001-01
```

When Payment Service consumes the message, tracing instrumentation extracts the context and creates a consumer span.

The trace ID is preserved, but the consumer span gets a new span ID.

Important: Kafka does not automatically propagate tracing context by itself. The producer and consumer must have compatible instrumentation or explicit context propagation configured.

## 3. Add Maven dependencies

We will use Spring Boot 3.x, Java 17+, Spring Kafka and Micrometer Tracing.

Add these dependencies to all three microservices.

`pom.xml`

xml

```xml

<dependencies>

    <!-- REST API -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Kafka -->
    <dependency>
        <groupId>org.springframework.kafka</groupId>
        <artifactId>spring-kafka</artifactId>
    </dependency>

    <!-- Monitoring -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <!-- Micrometer Tracing -->
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>

    <!-- OTLP Exporter -->
    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>

</dependencies>
```

## 4. Configure Kafka and tracing

For this example, enable automatic Kafka producer and consumer observations.

`application.yml` – Order Service

yaml

```yaml

server:
  port: 8081

spring:
  application:
    name: order-service

  kafka:
    bootstrap-servers: localhost:9092

    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer

    template:
      observation-enabled: true

management:
  tracing:
    sampling:
      probability: 1.0

  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
```

`application.yml` – Payment Service

yaml

```yaml

server:
  port: 8082

spring:
  application:
    name: payment-service

  kafka:
    bootstrap-servers: localhost:9092

    consumer:
      group-id: payment-group
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.example.events"
        spring.json.value.default.type: com.example.events.OrderCreated

    listener:
      observation-enabled: true

    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer

    template:
      observation-enabled: true

management:
  tracing:
    sampling:
      probability: 1.0

  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
```

`application.yml` – Inventory Service

yaml

```yaml

server:
  port: 8083

spring:
  application:
    name: inventory-service

  kafka:
    bootstrap-servers: localhost:9092

    consumer:
      group-id: inventory-group
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.example.events"
        spring.json.value.default.type: com.example.events.PaymentCompleted

    listener:
      observation-enabled: true

management:
  tracing:
    sampling:
      probability: 1.0

  otlp:
    tracing:
      endpoint: http://localhost:4318/v1/traces
```

Important: Use a compatible Spring Boot 3.x and Spring Kafka version. The above observation properties are supported by modern Spring Kafka versions.

## 5. Create event classes

We need two Kafka events.

`OrderCreated.java`

java

```java

package com.example.events;

public record OrderCreated(
    String orderId,
    double amount
) {}
```

`PaymentCompleted.java`

java

```java

package com.example.events;

public record PaymentCompleted(
    String orderId,
    String paymentStatus
) {}
```

For simplicity, these DTOs are shared between services through a common events module.

## 6. Order Service – Kafka Producer

When an order is created, Order Service publishes an event to Kafka.

`OrderProducer.java`

java

```java

package com.example.order;

import com.example.events.OrderCreated;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class OrderProducer {

    private static final Logger log =
        LoggerFactory.getLogger(OrderProducer.class);

    private final KafkaTemplate<String, OrderCreated>
        kafkaTemplate;

    public OrderProducer(
        KafkaTemplate<String, OrderCreated> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;
    }

    public void publishOrder(OrderCreated event) {

        log.info("Publishing order event: {}",
            event.orderId());

        kafkaTemplate.send(
            "order-events",
            event.orderId(),
            event
        ).whenComplete((result, exception) -> {

            if (exception != null) {
                log.error("Failed to publish order event",
                    exception);
            } else {
                log.info("Order event published successfully");
            }
        });
    }
}
```

Notice that we are using `KafkaTemplate`.

Because producer observation is enabled, Spring Kafka creates a producer observation and propagates the trace context into Kafka headers.

### Create Order Controller

`OrderController.java`

java

```java

package com.example.order;

import com.example.events.OrderCreated;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderProducer producer;

    public OrderController(OrderProducer producer) {
        this.producer = producer;
    }

    @PostMapping
    public String createOrder(
        @RequestBody OrderCreated order) {

        producer.publishOrder(order);

        return "Order event submitted to Kafka";
    }
}
```

## 7. Payment Service – Kafka Consumer and Producer

Payment Service consumes the order event, processes payment and publishes another event.

`PaymentConsumer.java`

java

```java

package com.example.payment;

import com.example.events.OrderCreated;
import com.example.events.PaymentCompleted;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class PaymentConsumer {

    private static final Logger log =
        LoggerFactory.getLogger(PaymentConsumer.class);

    private final KafkaTemplate<String, PaymentCompleted>
        kafkaTemplate;

    public PaymentConsumer(
        KafkaTemplate<String, PaymentCompleted> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;
    }

    @KafkaListener(topics = "order-events")
    public void processOrder(OrderCreated event) {

        log.info("Received order: {}", event.orderId());

        // Business logic
        log.info("Processing payment");

        PaymentCompleted paymentEvent =
            new PaymentCompleted(
                event.orderId(),
                "SUCCESS"
            );

        log.info("Publishing payment completed event");

        kafkaTemplate.send(
            "payment-events",
            event.orderId(),
            paymentEvent
        );
    }
}
```

Here:

- Kafka listener observation creates a consumer span.
- The consumer extracts the incoming trace context.
- KafkaTemplate creates a producer span for the outgoing payment event.
- The outgoing event carries the trace context automatically.

## 8. Inventory Service – Kafka Consumer

`InventoryConsumer.java`

java

```java

package com.example.inventory;

import com.example.events.PaymentCompleted;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

@Service
public class InventoryConsumer {

    private static final Logger log =
        LoggerFactory.getLogger(InventoryConsumer.class);

    @KafkaListener(topics = "payment-events")
    public void updateInventory(
        PaymentCompleted event) {

        log.info(
            "Received payment event for order: {}",
            event.orderId()
        );

        if ("SUCCESS".equals(event.paymentStatus())) {

            log.info("Updating inventory");

            // Inventory update business logic

            log.info("Inventory updated successfully");
        }
    }
}
```

Now our complete Kafka communication flow is implemented.

## 9. How does automatic trace propagation work?

This is the most important part.

When Order Service publishes an event, Spring Kafka instrumentation injects trace context into the Kafka message headers.

Conceptually, headers contain:

text

```text
traceparent:
00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01

tracestate:
(optional vendor-specific tracing information)
```

When Payment Service receives the event:

1. Kafka listener instrumentation reads the headers.
2. It extracts the parent trace context.
3. It creates a new consumer span.
4. The consumer span is associated with the distributed trace.
5. When Payment Service publishes another event, its producer span context is injected into the next Kafka message.

You do not need to manually create `traceparent` headers when using correctly configured Spring Kafka and Micrometer Tracing instrumentation.

## 10. Expected distributed trace

In Jaeger or Grafana Tempo, you should be able to inspect a trace containing operations similar to these:

Distributed Kafka trace

Expected flow

Illustrative trace structure

order-service

HTTP POST /orders — server span

Kafka producer

Send order-events

payment-service

Consume order-events

Kafka producer

Send payment-events

inventory-service

Consume payment-events

The exact parent-child or link relationships depend on the instrumentation and messaging semantic conventions. The important thing is that trace context is propagated and the operations can be correlated.

## 11. How to verify Kafka trace headers

You can inspect the Kafka message headers inside a consumer.

For debugging, add this code:

java

```java
@KafkaListener(topics = "order-events")
public void processOrder(
    OrderCreated event,
    @Headers Map<String, Object> headers) {

    log.info("Order ID: {}", event.orderId());

    headers.forEach((key, value) ->
        log.info("Kafka Header: {}", key)
    );
}
```

Required imports:

java

```java
import org.springframework.messaging.handler.annotation.Headers;
import java.util.Map;
```

You should be able to find headers such as:

- `traceparent`
- `tracestate`, when applicable
- Other application-specific headers

Avoid logging sensitive message-header values in production.

## 12. Run the application

Start Kafka and your three microservices.

Send a request:

bash

```bash
curl -X POST http://localhost:8081/orders \
-H "Content-Type: application/json" \
-d '{
  "orderId": "ORD101",
  "amount": 5000
}'
```

Expected response:

text

```text
Order event submitted to Kafka
```

Open Jaeger:

[Open Jaeger tracing dashboard](<http://localhost:16686?utm_source=chatgpt.com>)

Select the service and find the trace.

For a complete local setup, make sure the Kafka broker, OpenTelemetry Collector and Jaeger are running, and create the `order-events` and `payment-events` topics or enable broker topic auto-creation.

## 13. Common problems when Kafka traces are missing

| Problem | Solution |
| --- | --- |
| Trace ID changes | Check Kafka header propagation |
| Producer span missing | Enable template observation |
| Consumer span missing | Enable listener observation |
| Trace not visible | Check sampling configuration |
| Async trace disconnected | Check context propagation |
| Export failure | Check OTLP endpoint and Collector |
| Duplicate spans | Check for overlapping instrumentation |

Important production considerations:

- Use a consistent tracing propagation format, such as W3C Trace Context.
- Ensure producer and consumer use compatible instrumentation.
- Configure retries and dead-letter topics for failed messages.
- Preserve correlation IDs as business metadata separately from trace context.
- Use idempotent consumers because Kafka may deliver messages more than once.
- For long-running asynchronous workflows, use span links where appropriate rather than assuming every operation must be a direct child of the original HTTP span.

## 14. Interview-ready answer

If the interviewer asks, "How do you trace asynchronous Kafka communication?", answer:

"In my Spring Boot microservices architecture, I use Micrometer Tracing with OpenTelemetry to trace Kafka communication.

For example, when Order Service publishes an OrderCreated event, Spring Kafka instrumentation automatically injects trace context into Kafka message headers.

When Payment Service consumes that message, the tracing instrumentation extracts the context and creates a consumer span.

After payment processing, Payment Service publishes a PaymentCompleted event. The trace context is propagated again to Inventory Service.

I enable producer and consumer observations using Spring Kafka configuration.

Finally, all spans are exported through the OpenTelemetry Collector to Jaeger or Grafana Tempo.

This allows me to troubleshoot asynchronous communication, identify processing delays, and correlate operations across multiple microservices."

### Quick revision

| Component | Responsibility |
| --- | --- |
| Kafka Producer | Publishes events and propagates context |
| Kafka Consumer | Extracts context and creates consumer spans |
| Micrometer Tracing | Manages trace and span context |
| OpenTelemetry | Provides tracing instrumentation and export |
| Kafka Headers | Carry trace propagation information |
| MDC | Adds trace information to application logs |
| Jaeger / Tempo | Visualizes distributed traces |

Remember: HTTP tracing propagates context through HTTP headers; Kafka tracing propagates context through Kafka message headers.

---
# Q38. How do you trace asynchronous Kafka communication?

Answer:

To trace asynchronous Kafka communication, I use distributed tracing with OpenTelemetry and Kafka instrumentation.

In Kafka-based communication, the producer and consumer execute independently. Therefore, we need to propagate trace context through Kafka message headers.

I follow these steps:

1. Instrument the Kafka producer to create a span when publishing a message.
2. Inject trace context into Kafka message headers.
3. The Kafka consumer extracts the trace context from message headers.
4. Create a consumer span linked to the producer's trace context.
5. Export spans to Jaeger or another tracing backend.
6. Verify that producer and consumer operations are correctly correlated.

## 1. Understand the architecture

Suppose we have two microservices:

- Order Service: Publishes an order event to Kafka.
- Payment Service: Consumes the order event and processes payment.

Order Service

Producer span

`publishOrder()`

Kafka message + traceparent header

Kafka Topic: orders

Asynchronous message broker

Payment Service

Consumer span

`consumeOrder()`

Jaeger

Displays distributed trace

## 2. Maven dependencies

For Spring Boot with Micrometer Tracing and OpenTelemetry, add these dependencies.

xml

```xml
<dependencies>

    <!-- Spring Kafka -->
    <dependency>
        <groupId>org.springframework.kafka</groupId>
        <artifactId>spring-kafka</artifactId>
    </dependency>

    <!-- OpenTelemetry tracing bridge -->
    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>

    <!-- OTLP exporter -->
    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>

    <!-- Actuator -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

</dependencies>
```

## 3. Configure application.properties

Order Service

properties

```properties
spring.application.name=order-service

management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces

spring.kafka.bootstrap-servers=localhost:9092
```

Payment Service

properties

```properties
spring.application.name=payment-service

management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces

spring.kafka.bootstrap-servers=localhost:9092
```

## 4. Producer code – Order Service

The producer sends an order event to Kafka.

OrderProducer.java

java

```java
package com.example.order;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class OrderProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public OrderProducer(
            KafkaTemplate<String, String> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;
    }

    public void publishOrder(String orderId) {

        System.out.println(
            "Publishing order: " + orderId
        );

        kafkaTemplate.send(
            "orders-topic",
            orderId,
            "Order created: " + orderId
        );
    }
}
```

Spring Kafka integration with Micrometer Tracing can automatically create producer spans and propagate trace context when the appropriate instrumentation and observation configuration are enabled.

For Spring Kafka, enable observations:

properties

```properties
spring.kafka.template.observation-enabled=true
```

## 5. Consumer code – Payment Service

The consumer receives the Kafka message and processes payment.

PaymentConsumer.java

java

```java
package com.example.payment;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

@Service
public class PaymentConsumer {

    @KafkaListener(
        topics = "orders-topic",
        groupId = "payment-group"
    )
    public void consumeOrder(String message) {

        System.out.println(
            "Received Kafka message: " + message
        );

        processPayment(message);
    }

    private void processPayment(String message) {

        System.out.println(
            "Processing payment for: " + message
        );
    }
}
```

Enable consumer observations:

properties

```properties
spring.kafka.listener.observation-enabled=true
```

With compatible Micrometer Tracing and Spring Kafka instrumentation, the producer's trace context is propagated through Kafka headers and extracted by the consumer instrumentation.

## 6. How does trace context travel through Kafka?

This is the most important interview concept.

When the producer sends a Kafka message, the tracing instrumentation adds headers such as:

text

```text
Kafka Message Headers:

traceparent:
00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The consumer reads the trace context from the message headers.

It uses this context to correlate its processing span with the producer's trace.

The message payload does not need to contain the trace ID. Trace context travels in Kafka headers.

## 7. Expected trace in Jaeger

Distributed Kafka trace

order-service

`POST /orders`

HTTP server span

Kafka producer

`orders-topic publish`

Producer span

Kafka asynchronous delivery

payment-service

`orders-topic process`

Consumer span

The producer and consumer operations can be correlated using trace context.

Important: Depending on the messaging tracing convention and instrumentation, the consumer span can be a child span or a span linked to the producer span. Do not assume every Kafka trace must appear as a simple parent-child tree.

## 8. What if the Kafka consumer span is missing?

I troubleshoot in this order:

| Step | What I check |
| --- | --- |
| 1 | Is Kafka producer instrumentation enabled? |
| 2 | Are trace headers added to Kafka messages? |
| 3 | Is consumer instrumentation enabled? |
| 4 | Is trace context extracted correctly? |
| 5 | Are sampling configurations correct? |
| 6 | Are exporter and Collector logs showing errors? |
| 7 | Is the consumer processing messages successfully? |

Also, I check whether custom Kafka producers or consumers bypass the instrumented Spring Kafka APIs.

## 9. Important interview follow-up: What is the difference between synchronous and asynchronous tracing?

| Synchronous HTTP | Asynchronous Kafka |
| --- | --- |
| Service calls another service directly. | Producer publishes a message. |
| Caller waits for response. | Producer does not wait for consumer processing. |
| Context propagates through HTTP headers. | Context propagates through Kafka headers. |
| Request-response flow. | Event-driven flow. |

## 10. Interview-ready answer

You can explain it like this:

"In asynchronous Kafka communication, I use OpenTelemetry with Micrometer Tracing to maintain distributed trace context.

For example, when Order Service publishes an event to Kafka, the producer instrumentation creates a span and injects the trace context into Kafka message headers using the W3C Trace Context format.

When Payment Service consumes the message, the consumer instrumentation extracts the trace context from those headers and creates a consumer span associated with the original trace.

I enable producer and consumer observations in Spring Kafka and export the spans using OTLP to Jaeger.

This helps me trace the complete flow across microservices, even though producer and consumer execute asynchronously."

Key interview pointKafka message headers are important because they carry trace context from the producer to the consumer. Without proper context propagation, producer and consumer operations may appear as separate traces.

---
# Q38. Complete working code – Distributed tracing with Kafka and OpenTelemetry

Let's build a complete Spring Boot example with two microservices and Kafka.

Scenario: When a customer places an order, Order Service publishes an event to Kafka. Payment Service consumes that event and processes the payment. We want to see both services in one correlated distributed trace in Jaeger.

## 1. Architecture

Order Service

`POST /orders`

Creates order and publishes event

Kafka producer + trace context headers

Kafka

`orders-topic`

Consumer extracts trace context

Payment Service

`@KafkaListener`

Processes payment

OpenTelemetry → Jaeger

Distributed trace visualization

## 2. Project structure

text

```text
kafka-tracing-demo/
│
├── docker-compose.yml
│
├── order-service/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/order/
│       │   ├── OrderApplication.java
│       │   ├── OrderController.java
│       │   └── OrderProducer.java
│       └── resources/
│           └── application.properties
│
└── payment-service/
    ├── pom.xml
    └── src/main/
        ├── java/com/example/payment/
        │   ├── PaymentApplication.java
        │   └── PaymentConsumer.java
        └── resources/
            └── application.properties
```

## 3. Docker Compose – Kafka and Jaeger

We will use Kafka in KRaft mode and Jaeger with OTLP support.

docker-compose.yml

yaml

```yaml
services:

  kafka:
    image: apache/kafka:3.8.0
    container_name: kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0

  jaeger:
    image: jaegertracing/all-in-one:1.62
    container_name: jaeger
    ports:
      - "16686:16686"
      - "4317:4317"
      - "4318:4318"
    environment:
      COLLECTOR_OTLP_ENABLED: "true"
```

## 4. Order Service – Maven dependencies

order-service/pom.xml

xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>order-service</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>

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
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-tracing-bridge-otel</artifactId>
        </dependency>

        <dependency>
            <groupId>io.opentelemetry</groupId>
            <artifactId>opentelemetry-exporter-otlp</artifactId>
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

## 5. Order Service configuration

application.properties

properties

```properties
spring.application.name=order-service

server.port=8081

# Kafka configuration
spring.kafka.bootstrap-servers=localhost:9092

spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer

spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer

# Enable Kafka producer tracing
spring.kafka.template.observation-enabled=true

# OpenTelemetry configuration
management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

## 6. OrderApplication.java

java

```java
package com.example.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrderApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            OrderApplication.class, args
        );
    }
}
```

## 7. OrderProducer.java

This class publishes an order event to Kafka.

java

```java
package com.example.order;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;

@Service
public class OrderProducer {

    private final KafkaTemplate<String, String>
            kafkaTemplate;

    public OrderProducer(
            KafkaTemplate<String, String> kafkaTemplate) {

        this.kafkaTemplate = kafkaTemplate;
    }

    public void publishOrder(String orderId) {

        String message = "ORDER_CREATED:" + orderId;

        System.out.println(
            "Publishing order: " + orderId
        );

        kafkaTemplate.send(
            "orders-topic",
            orderId,
            message
        ).whenComplete((result, exception) -> {

            if (exception != null) {

                System.err.println(
                    "Kafka publishing failed: "
                    + exception.getMessage()
                );

            } else {

                System.out.println(
                    "Order published successfully: "
                    + orderId
                );
            }
        });
    }
}
```

## 8. OrderController.java

This is the REST API that starts the tracing flow.

java

```java
package com.example.order;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderProducer orderProducer;

    public OrderController(
            OrderProducer orderProducer) {

        this.orderProducer = orderProducer;
    }

    @PostMapping("/{orderId}")
    public String createOrder(
            @PathVariable String orderId) {

        System.out.println(
            "Creating order: " + orderId
        );

        orderProducer.publishOrder(orderId);

        return "Order event submitted: " + orderId;
    }
}
```

## 9. Payment Service – Maven dependencies

payment-service/pom.xml

Use the same Maven dependencies and parent version as Order Service, but change the artifact ID:

xml

```xml
<groupId>com.example</groupId>
<artifactId>payment-service</artifactId>
<version>1.0.0</version>
```

The complete dependencies are:

xml

```xml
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
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-tracing-bridge-otel</artifactId>
    </dependency>

    <dependency>
        <groupId>io.opentelemetry</groupId>
        <artifactId>opentelemetry-exporter-otlp</artifactId>
    </dependency>

</dependencies>
```

## 10. Payment Service configuration

application.properties

properties

```properties
spring.application.name=payment-service

server.port=8082

# Kafka configuration
spring.kafka.bootstrap-servers=localhost:9092

spring.kafka.consumer.group-id=payment-group

spring.kafka.consumer.auto-offset-reset=earliest

spring.kafka.consumer.key-deserializer=org.apache.kafka.common.serialization.StringDeserializer

spring.kafka.consumer.value-deserializer=org.apache.kafka.common.serialization.StringDeserializer

# Enable Kafka consumer tracing
spring.kafka.listener.observation-enabled=true

# OpenTelemetry configuration
management.tracing.sampling.probability=1.0

management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

## 11. PaymentApplication.java

java

```java
package com.example.payment;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class PaymentApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            PaymentApplication.class, args
        );
    }
}
```

## 12. PaymentConsumer.java

This class receives the Kafka message and processes payment.

java

```java
package com.example.payment;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Service;

@Service
public class PaymentConsumer {

    @KafkaListener(
        topics = "orders-topic",
        groupId = "payment-group"
    )
    public void consumeOrder(String message) {

        System.out.println(
            "Received Kafka event: " + message
        );

        processPayment(message);
    }

    private void processPayment(String message) {

        System.out.println(
            "Payment processing started for: "
            + message
        );

        // Simulate business processing
        try {
            Thread.sleep(500);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(
                "Payment processing interrupted", e
            );
        }

        System.out.println(
            "Payment completed for: " + message
        );
    }
}
```

## 13. Run the complete application

Step 1: Start Kafka and Jaeger

From the root folder:

bash

```bash
docker compose up -d
```

Step 2: Build Order Service

bash

```bash
cd order-service

mvn clean install
```

Step 3: Start Order Service

bash

```bash
mvn spring-boot:run
```

Step 4: Build and start Payment Service

Open another terminal:

bash

```bash
cd payment-service

mvn clean install

mvn spring-boot:run
```

Step 5: Send an order request

bash

```bash
curl -X POST http://localhost:8081/orders/101
```

Expected response:

text

```text
Order event submitted: 101
```

## 14. Expected console output

Order Service:

text

```text
Creating order: 101

Publishing order: 101

Order published successfully: 101
```

Payment Service:

text

```text
Received Kafka event: ORDER_CREATED:101

Payment processing started for: ORDER_CREATED:101

Payment completed for: ORDER_CREATED:101
```

## 15. Verify distributed tracing in Jaeger

Open:

[Jaeger UI – localhost:16686](<http://localhost:16686?utm_source=chatgpt.com>)

Select the `order-service` or `payment-service` and search for traces.

Expected trace structure:

Distributed trace

Expected

order-service

`POST /orders/101`

HTTP server span

Kafka producer

`orders-topic`

Producer span

Trace context propagated in Kafka headers

payment-service

`orders-topic process`

Consumer span

You should be able to correlate the producer and consumer spans through the propagated trace context.

## 16. Important: How to verify Kafka trace headers?

Kafka messages should contain a `traceparent` header similar to:

text

```text
traceparent:
00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

This header contains:

- Trace ID: identifies the complete distributed trace.
- Parent ID: identifies the operation that created the context.
- Trace flags: contain sampling information.

The producer instrumentation injects this header, and consumer instrumentation extracts it.

Note: This example uses Spring Kafka observations rather than manually creating spans. The Micrometer Tracing bridge provides the OpenTelemetry integration. If you customize Kafka clients or disable observations, automatic context propagation may not work.

## 17. Common interview troubleshooting scenarios

| Problem | What I investigate |
| --- | --- |
| Producer span missing | Producer observation configuration |
| Consumer span missing | Listener observation configuration |
| Separate traces | `traceparent` propagation |
| Trace ID missing | Context injection/extraction |
| Spans missing in Jaeger | OTLP exporter and backend |
| Consumer processing errors | Kafka listener logs |
| Only some traces visible | Sampling configuration |

## 18. Complete Payment Service pom.xml

For completeness, here is the full Maven file for Payment Service.

xml

```xml

<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>payment-service</artifactId>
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
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-tracing-bridge-otel</artifactId>
        </dependency>

        <dependency>
            <groupId>io.opentelemetry</groupId>
            <artifactId>opentelemetry-exporter-otlp</artifactId>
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

## Final interview answer

"I use OpenTelemetry with Micrometer Tracing to trace asynchronous Kafka communication.

For example, when Order Service publishes an event, the Kafka producer creates a span and injects trace context into Kafka message headers.

When Payment Service consumes the event, the consumer extracts the trace context and creates its own span.

I enable producer and consumer observations in Spring Kafka and export the tracing data to Jaeger using OTLP.

This allows me to follow the complete transaction across asynchronous microservices and troubleshoot issues such as missing spans, broken context propagation, and consumer processing failures."

Remember these three important concepts for interviews:

1. `spring.kafka.template.observation-enabled=true` – enables producer observations.
2. `spring.kafka.listener.observation-enabled=true` – enables consumer observations.
3. `traceparent` – propagates distributed trace context through Kafka headers.
---
### Q39. How do you reduce distributed tracing overhead?

Answer:

- Use appropriate sampling policies.
- Avoid creating excessive custom spans for trivial operations.
- Use bounded queues and sensible batch-export settings.
- Set limits on attributes, events, and span counts.
- Avoid attaching large request or response payloads.
- Filter sensitive data.
- Monitor Collector resource utilization and dropped telemetry.
- Use trace retention policies suited to diagnostic needs.

Never include passwords, access tokens, payment card data, or other sensitive payloads in span attributes.

---

# Q39. How do you reduce distributed tracing overhead?

Answer:

Distributed tracing introduces some performance overhead because applications need to create spans, collect telemetry data, propagate trace context, and export spans to a tracing backend.

To reduce this overhead without losing important debugging information, I follow these approaches:

1. Sampling: Capture only a percentage of traces instead of recording every request.
2. Avoid unnecessary spans: Create spans only for important business operations.
3. Use asynchronous exporting: Export spans in the background instead of blocking application threads.
4. Batch span exports: Send multiple spans together instead of sending every span individually.
5. Avoid high-cardinality attributes: Do not add unnecessary unique values such as customer IDs, email addresses, or order IDs as metric labels.
6. Reduce payload size: Avoid attaching large request or response bodies to spans.
7. Use efficient instrumentation: Prefer automatic instrumentation for supported operations and add manual spans only when required.
8. Configure retention: Keep trace data only for the required duration.

Let's understand with a practical Spring Boot and OpenTelemetry example.

## 1\. Sampling – Most important technique

Suppose our application receives 10,000 requests per minute.

If we trace every request, we generate a large number of spans.

Instead, we can configure sampling to capture only 10% of traces.

application.properties

properties

```properties
# Capture 10% of traces
management.tracing.sampling.probability=0.1
```

Example: 10,000 incoming requests

Total requests

10,000

Traces sampled (10%)

1,000

Illustrative example assuming one trace per request.

This reduces the number of traces sent to Jaeger.

## 2\. Use asynchronous span exporting

Do not make application request threads wait for trace exports.

OpenTelemetry SDK exporters generally use batch processing, where spans are collected and exported in the background.

For a custom OpenTelemetry SDK configuration, the idea looks like this:

java

```java
SdkTracerProvider tracerProvider =
    SdkTracerProvider.builder()

        .addSpanProcessor(
            BatchSpanProcessor.builder(exporter)
                .setMaxQueueSize(2048)
                .setMaxExportBatchSize(512)
                .setScheduleDelay(
                    5000,
                    TimeUnit.MILLISECONDS
                )
                .build()
        )

        .build();
```

Here:

- `BatchSpanProcessor` exports spans in batches.
- `maxQueueSize` controls the maximum queued spans.
- `maxExportBatchSize` controls the batch size.
- `scheduleDelay` controls the export scheduling interval.

This helps reduce frequent network calls.

## 3\. Avoid unnecessary spans

Consider this example:

Bad approach:

java

```java
public void createOrder() {

    validateOrder();

    checkCustomer();

    calculatePrice();

    generateOrderId();

    saveOrder();

}
```

Creating separate spans for every small operation can generate unnecessary telemetry.

Better approach:

Create spans around important business operations.

java

```java
public void createOrder() {

    // Main business operation

    validateOrder();

    calculatePrice();

    saveOrder();

}
```

For example, create spans for:

- Order processing.
- Payment processing.
- Database operations.
- External API calls.

The objective is to capture useful information without generating excessive spans.

## 4. Avoid high-cardinality attributes

Do not attach unnecessary unique values to every span.

For example:

java

```java
// Avoid unnecessarily adding sensitive or
// high-cardinality information.

span.setAttribute(
    "customer.email",
    "customer123@gmail.com"
);
```

Instead, prefer useful operational attributes:

java

```java
span.setAttribute(
    "payment.method",
    "CREDIT_CARD"
);

span.setAttribute(
    "payment.status",
    "SUCCESS"
);
```

Never expose passwords, authentication tokens, or sensitive personal information in tracing data.

Note: High cardinality is particularly problematic for metric labels. Unique span attributes also increase trace storage and indexing costs.

## 5\. Configure sampling and exporter settings

For Spring Boot, a simple configuration could be:

application.properties

properties

```properties
spring.application.name=order-service

# Sample only 10% of traces
management.tracing.sampling.probability=0.1

# OTLP exporter endpoint
management.otlp.tracing.endpoint=http://localhost:4318/v1/traces
```

For a production environment, use an appropriate sampling strategy rather than automatically selecting 10% for every workload.

## 6\. Head sampling vs tail sampling

This is another important interview question.

| Head sampling | Tail sampling |
| --- | --- |
| Decision happens when the trace starts. | Decision happens after collecting trace data. |
| Lower processing and storage overhead. | Requires buffering and additional Collector resources. |
| Cannot reliably retain every error trace based on its final outcome. | Can retain traces based on errors, latency, and other conditions. |
| Good for reducing overall volume. | Good for preserving important traces. |

Example:

- Head sampling: Capture 10% of incoming traces.
- Tail sampling: Keep all traces containing errors and traces taking more than 2 seconds.

## 7. Real-world example

Suppose we have an e-commerce application:

E-commerce distributed tracing

Order Service

Payment Service

Inventory Service

Sampling strategy

- Normal successful requests: Sample a percentage.
- Failed requests: Retain for investigation.
- Slow requests: Retain for performance analysis.
- Unnecessary internal operations: Avoid creating extra spans.

This approach helps reduce telemetry costs while preserving useful diagnostic information.

## 8\. Interview-ready answer

If the interviewer asks, you can explain:

"Distributed tracing creates overhead because every request may generate multiple spans, and those spans need to be processed, exported, and stored.

To reduce this overhead, I use sampling to capture only a percentage of traces.

I use BatchSpanProcessor to export spans asynchronously in batches instead of sending each span individually.

I also avoid creating unnecessary spans, reduce large span attributes and payloads, and avoid high-cardinality metric labels.

For production applications, I can use head-based sampling to reduce overall trace volume and tail-based sampling to retain important traces, such as failed or slow requests.

My goal is to minimize tracing overhead without losing important debugging information."

## 9\. Important interview follow-up questions

| Question | Key concept |
| --- | --- |
| What is sampling? | Selecting which traces to record |
| What is BatchSpanProcessor? | Background batch export |
| What is head sampling? | Sampling decision at trace start |
| What is tail sampling? | Sampling decision after trace collection |
| Why avoid unnecessary spans? | Reduce telemetry volume |
| What is high cardinality? | Too many unique attribute or label values |

RememberThe three most important techniques are sampling, asynchronous batch exporting, and avoiding unnecessary spans. These help reduce CPU usage, network traffic, storage requirements, and tracing costs while maintaining useful observability.

---
## 6. Real-World Microservices Troubleshooting Scenarios

These are common senior-level interview questions. Use the symptom → investigation → root cause → solution → validation approach when answering.

### Q40. API latency increases from 200 ms to 2 seconds, but CPU utilization is normal. What would you do?

Answer:

Normal CPU usage does not mean the service is healthy. It may be waiting for I/O or blocked on a dependency.

My troubleshooting steps would be:

1. Check p95 and p99 latency, request rate, and error rate.
2. Inspect distributed traces to determine where the extra time is spent.
3. Check database connection acquisition time and query execution time.
4. Examine downstream API latency and timeout rates.
5. Check thread pool queues and blocked threads.
6. Inspect recent deployments and configuration changes.
7. Fix the identified bottleneck and verify the result through load testing.

For example, if the trace shows that database connection acquisition takes 1.5 seconds, I would investigate connection pool exhaustion and database capacity rather than increase CPU resources.

### Q41. A downstream service is slow, and upstream services start failing. How do you prevent cascading failures?

Answer:

I would combine several resilience mechanisms:

- Timeouts: Prevent requests from waiting indefinitely.
- Circuit breakers: Temporarily stop calls to an unhealthy dependency.
- Bulkheads: Isolate resources so one dependency cannot consume all available capacity.
- Bounded retries: Retry eligible transient failures with backoff and jitter.
- Rate limiting: Restrict incoming traffic to a sustainable rate.
- Backpressure: Prevent queues and waiting work from growing without bound.
- Graceful degradation: Return partial or reduced functionality when the business permits it.

For example, if a recommendation service is slow, the product page might display the product without recommendations. The checkout path, however, must preserve essential inventory and payment correctness.

### Q42. Kafka consumer lag keeps increasing. How would you troubleshoot it?

Answer: Consumer lag is the difference between the latest available offsets and the offsets processed or committed by consumers, interpreted according to the monitoring system's convention.

I would check:

1. Incoming message rate versus processing rate.
2. Consumer processing duration and error rate.
3. Database or HTTP calls performed by consumers.
4. Number of topic partitions and active consumers.
5. Consumer rebalances and repeated failures.
6. Batch size, polling configuration, and commit behavior.
7. Whether downstream services are throttling consumers.

If a topic has 12 partitions, a consumer group generally cannot have more than 12 consumers actively assigned partitions at the same time. Adding more consumers beyond that does not increase parallelism for that group unless the partition count or consumption design changes.

### Q43. A service receives 5,000 RPS and needs to handle 50,000 RPS. How would you approach the design?

Answer:

I would not simply multiply the number of pods by ten without testing.

My approach would be:

1. Establish the current sustainable throughput and latency SLOs.
2. Load-test representative traffic to identify bottlenecks.
3. Profile CPU, memory, database, network, and downstream calls.
4. Optimize inefficient queries and application hot paths.
5. Introduce caching where freshness requirements permit.
6. Scale stateless instances horizontally.
7. Protect databases and dependencies with concurrency limits and backpressure.
8. Scale Kafka consumers according to partition and processing constraints.
9. Configure autoscaling and test sudden traffic spikes.
10. Validate 50,000 RPS under failure scenarios, not only under ideal conditions.

The objective is to sustain the target traffic while meeting latency, availability, and error-rate requirements.

### Q44. How would you investigate a production performance regression after deployment?

Answer:

I would compare the new deployment with the previous known-good version.

- Compare throughput, p95/p99 latency, and error rates.
- Review changes to code, configuration, dependencies, and resource limits.
- Examine traces to identify operations whose duration increased.
- Compare CPU profiles and allocation patterns if necessary.
- Inspect database query plans and connection pool behavior.
- Check garbage collection, thread pool saturation, and downstream behavior.
- Roll back if the regression threatens reliability, following the deployment and incident-management procedures.

After remediation, I would repeat the performance test and add regression checks to the deployment pipeline.

## 7. Numerical Interview Questions with Answers

### Q45. A service processes 2,000 RPS with 100 ms average latency. How many requests are in progress on average?

Using Little's Law:

$$
L=\lambda W
$$

$$
L=2000\times0.1=\boxed{200}
$$

Answer: Approximately 200 requests are in progress on average, assuming a stable system and consistent measurement boundaries.

### Q46. Three services take 20 ms, 80 ms, and 150 ms sequentially. What is the total latency?

$$
T=20+80+150=\boxed{250\text{ ms}}
$$

Answer: 250 ms, excluding network overhead, queuing, and other processing.

If the services execute in parallel and all results are required, the idealized execution time is approximately the slowest duration, 150 ms, plus orchestration and communication overhead.

### Q47. Incoming traffic is 800 messages/sec, but consumers process 500 messages/sec. How fast does lag grow?

$$
\Delta Q=800-500=\boxed{300\text{ messages/sec}}
$$

Answer: Lag grows by approximately 300 messages per second if both rates remain constant.

After 10 minutes:

$$
Q=300\times600=\boxed{180,000\text{ messages}}
$$

This assumes no initial lag reduction, no change in processing capacity, and no message loss or traffic fluctuation.

### Q48. One instance handles 400 RPS. How many instances are required for 4,000 RPS?

At the measured capacity:

$$
N=\frac{4000}{400}=\boxed{10}
$$

Answer: Ten instances theoretically meet the target. More may be needed for headroom, uneven load distribution, failures, and peak demand.

At a 70% target utilization of the measured per-instance capacity:

$$
N=\left\lceil\frac{4000}{400(0.7)}\right\rceil
=\boxed{15}
$$

This is a starting estimate, not a substitute for testing.

### Q49. A downstream dependency has a 500 ms timeout, but the API gateway times out after 300 ms. What happens?

Answer: The gateway can terminate the request before the downstream call reaches its own timeout. The backend may continue processing after the caller has given up, consuming resources unnecessarily.

A better design aligns timeouts with an end-to-end deadline and gives downstream operations less time than their callers have remaining. Cancellation should be propagated where supported.

### Q50. A service has a 99.9% availability SLO. How much downtime is allowed in a 30-day month?

A 30-day month contains:

$$
30\times24\times60=43,200\text{ minutes}
$$

The allowed downtime at 0.1% is:

$$
43,200\times0.001=\boxed{43.2\text{ minutes}}
$$

Answer: Approximately 43 minutes and 12 seconds, assuming the SLO is measured continuously over that 30-day window. Actual error-budget calculations depend on the service's SLO definition and measurement method.

## 8. Quick Revision: The Most Important Concepts

| Topic | Interview-ready takeaway |
| --- | --- |
| Scaling | Add capacity only after identifying the bottleneck. |
| Throughput | Measure completed work, not just incoming requests. |
| Latency | Track p95/p99, not just averages. |
| Performance | Profile and measure before optimizing. |
| Thread pools | More threads do not always mean more throughput. |
| Database | Application scaling can overwhelm shared data stores. |
| Caching | Improves efficiency but introduces freshness and invalidation concerns. |
| Retries | Use bounded retries, backoff, jitter, and idempotency. |
| Distributed tracing | Use traces to locate where time is spent across services. |
| OpenTelemetry | Provides vendor-neutral telemetry instrumentation and collection. |
| Kafka | Consumer parallelism is constrained by partition assignment. |
| Resilience | Use timeouts, circuit breakers, bulkheads, and backpressure together. |
| SLOs | Optimize against measurable reliability and latency targets. |

## 9. Recommended interview preparation order

1. Fundamentals: Scaling, throughput, concurrency, latency percentiles, and trace/span IDs.
2. Implementation: Spring Boot metrics, connection pools, caching, OpenTelemetry, and Kafka context propagation.
3. Troubleshooting: High p99 latency, database bottlenecks, consumer lag, CPU spikes, and memory leaks.
4. System design: Capacity planning, autoscaling, resilience, distributed tracing, and SLOs.
5. Hands-on practice: Load-test a Spring Boot service, inspect metrics and traces, introduce a slow dependency, and diagnose the resulting latency increase.

Interview tip: For every scenario, explain not just what tool you would use, but which metric or trace evidence would confirm your hypothesis, what trade-offs your fix introduces, and how you would verify the improvement.

---
# Microservices Scaling: Interview Questions with Code Examples

These eight questions cover scaling fundamentals, load balancing, stateless services, Docker, Kubernetes, and autoscaling. The examples use Java with Spring Boot, Docker, and Kubernetes, which are common technologies in microservices architectures.

## 1. What is scaling in microservices, and why is it required?

Answer: Scaling is the process of increasing or decreasing the resources available to a microservice so that it can handle changes in traffic, workload, and data volume while meeting performance and availability requirements.

There are two main approaches:

- Vertical scaling: Increase the CPU or memory of an existing instance.
- Horizontal scaling: Add or remove instances of the service.

### Example: Spring Boot microservice

Suppose we have a product service that returns product information.

java
```
@RestController
@RequestMapping("/products")
public class ProductController {

    @GetMapping("/{id}")
    public Map<String, Object> getProduct(
            @PathVariable Long id) {

        return Map.of(
            "id", id,
            "name", "Laptop",
            "price", 75000
        );
    }
}
```

Initially, we run one instance:

Incoming requests

Product Service — 1 instance

If traffic increases, a single instance may reach its CPU, memory, thread, or connection limits.

We can run multiple instances:

Incoming requests

Load balancer

Instance 1

Instance 2

Instance 3

### Why is scaling required?

1. Handle increased user traffic.
2. Maintain acceptable response times.
3. Improve availability if an instance fails.
4. Handle seasonal or sudden traffic spikes.
5. Use infrastructure resources efficiently.
6. Support business growth without redesigning the entire application.

Interview example: An e-commerce product service handles 1,000 requests per second, but traffic increases to 5,000 requests per second during a sale. We can add more instances, provided the database and other dependencies can support the additional load.

## 2. What is the difference between horizontal scaling and vertical scaling?

### Horizontal scaling

Add more instances of the same service.

Example:

- Initially: 1 instance with 2 CPU cores and 4 GB RAM.
- After scaling: 4 instances, each with 2 CPU cores and 4 GB RAM.

### Vertical scaling

Increase the resources of an existing instance.

Example:

- Initially: 1 instance with 2 CPU cores and 4 GB RAM.
- After scaling: 1 instance with 8 CPU cores and 16 GB RAM.

Server Rack

Vertical scaling

One larger server

2 CPU → 8 CPU

4 GB → 16 GB RAM

network workstation servers 3d illustration

Horizontal scaling

Multiple servers

1 instance → 4 instances

Requests distributed across instances

### Comparison

| Feature | Horizontal | Vertical |
| --- | --- | --- |
| Method | Add instances | Increase machine resources |
| Capacity | Grows across instances | Limited by machine capacity |
| Fault tolerance | Can survive individual instance failures if designed correctly | One instance may remain a single point of failure |
| Complexity | Requires load balancing and distributed-state considerations | Often simpler |
| Cost | Can grow incrementally | Larger machines can become expensive |
| Best suited for | Cloud-native, distributed services | Workloads that benefit from larger machines or are harder to distribute |

### Code/configuration example

Vertical scaling in Docker Compose:

yaml
```
services:
  product-service:
    image: product-service:1.0
    cpus: "4.0"
    mem_limit: 4g
```

This sets resource limits for one container, subject to host capacity and Docker's resource controls.

Horizontal scaling with Docker Compose:

bash
```
docker compose up -d --scale product-service=4
```

This requests four service containers. It does not automatically configure a load balancer or guarantee that all four instances are reachable through one published port.

Interview takeaway: Vertical scaling makes an instance bigger; horizontal scaling adds more instances to distribute work.

## 3. What are the advantages of horizontal scaling over vertical scaling?

Answer: Horizontal scaling is useful because it lets us distribute traffic across multiple instances and increase capacity incrementally.

The main advantages are:

- Improved resilience: Requests can continue through healthy instances if another instance fails, provided routing and dependencies remain available.
- Elasticity: Instances can be added or removed as demand changes.
- Incremental capacity: We can increase capacity in smaller steps.
- Cloud-native compatibility: It works naturally with containers and Kubernetes.
- Workload isolation: Separate instances can process requests independently.
- Maintenance flexibility: Instances can be replaced or updated gradually.

### Example: Spring Boot and Kubernetes

Suppose our application starts with three replicas:

yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
        - name: product-service
          image: product-service:1.0
          ports:
            - containerPort: 8080
```

If traffic increases, we can scale to six replicas:

bash
```
kubectl scale deployment product-service --replicas=6
```

Kubernetes attempts to maintain six replicas, subject to available cluster resources and scheduling constraints.

### Important limitation

Horizontal scaling is not always better. It may introduce:

- Network communication overhead.
- Distributed consistency challenges.
- More database connections.
- Additional operational complexity.
- Shared dependency bottlenecks.

For example, if all six instances connect to a database that can handle only 100 concurrent connections, increasing the number of instances may worsen database contention.

Interview takeaway: Horizontal scaling improves elasticity and can improve fault tolerance, but only when shared dependencies and distributed-state requirements are designed appropriately.

## 4. How does a load balancer distribute requests across multiple service instances?

Answer: A load balancer receives incoming requests and forwards them to healthy service instances according to a routing algorithm.

Common algorithms include:

- Round robin: Distributes requests sequentially across instances.
- Least connections: Prefers the instance with fewer active connections.
- Weighted round robin: Sends more traffic to instances with higher assigned weights.
- IP hash: Uses the client's IP address to select an instance.
- Least response time: Prefers instances based on observed response times and active connections, depending on the implementation.

### Architecture

Client / Browser

Load Balancer

Routing + health checks

Instance A

Healthy

Instance B

Healthy

Instance C

Healthy

### Example 1: NGINX load balancer

Suppose three Spring Boot instances listen on ports 8081, 8082, and 8083.

nginx
```
http {
    upstream product_backend {
        least_conn;

        server product-1:8081;
        server product-2:8082;
        server product-3:8083;
    }

    server {
        listen 80;

        location /products/ {
            proxy_pass http://product_backend;
        }
    }
}
```

NGINX distributes requests to the configured upstream servers using the `least_conn` method.

The hostnames in this example must resolve to the actual instances, such as through Docker networking. Production configurations should also include appropriate timeouts and health-check or service-discovery mechanisms.

### Example 2: Kubernetes Service

In Kubernetes, a Service provides a stable network endpoint for a group of matching Pods.

yaml
```
apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  selector:
    app: product-service
  ports:
    - port: 80
      targetPort: 8080
  type: ClusterIP
```

When the Deployment creates multiple Pods with the label `app: product-service`, Kubernetes networking directs traffic to eligible endpoints.

Check the available endpoints using:

bash
```
kubectl get endpointslice \
  -l kubernetes.io/service-name=product-service
```

Important distinction: A Kubernetes Service distributes traffic within the cluster. External traffic may require an Ingress controller, Gateway, cloud load balancer, or another entry point.

### What happens if an instance fails?

A properly configured load-balancing system can stop routing new requests to an unhealthy instance after health checks or endpoint updates identify the failure.

For Spring Boot, a readiness endpoint can be exposed through Actuator:

properties
```
management.endpoints.web.exposure.include=health
management.endpoint.health.probes.enabled=true
```

The readiness endpoint is typically available at `/actuator/health/readiness` when the relevant Actuator health probes are enabled.

A readiness check indicates whether an instance should receive traffic. A liveness check indicates whether it should be restarted. These checks serve different purposes.

## 5. What is the difference between scaling a monolith and scaling microservices?

Answer: In a traditional monolith, multiple application instances typically run the entire application. In a microservices architecture, each independently deployed service can be scaled according to its own workload.

### Monolithic architecture

Suppose an e-commerce application contains:

- Product management
- Order management
- Payment processing
- Notifications

All components are deployed together.

Monolithic Application

Products

Orders

Payments

Notifications

Scaling the deployment generally duplicates all modules.

If product browsing receives heavy traffic, we may need to add entire monolith instances even if order and notification processing need little additional capacity.

### Microservices architecture

Each service is deployed and scaled independently.

Product Service

6 replicas

Order Service

3 replicas

Payment Service

2 replicas

Notification Service

1 replica

The replica counts above are illustrative, not universal recommendations.

### Comparison

| Factor | Monolith | Microservices |
| --- | --- | --- |
| Scaling unit | Usually the whole application | Individual services |
| Independent deployment | Usually limited | Supported by service boundaries |
| Resource efficiency | May allocate resources to lightly used modules | Can allocate resources according to service demand |
| Operational complexity | Generally simpler | Higher due to networking, monitoring, and coordination |
| Shared dependencies | Often internal components and shared databases | Network calls and shared or service-owned dependencies |
| Failure modes | A failure can affect the whole process | Failures can be isolated, but may propagate through dependencies |

### Example

Suppose product browsing receives 10 times more traffic than notifications.

With microservices, we can scale only the product service:

bash
```
kubectl scale deployment product-service --replicas=10
```

We do not necessarily need to scale the notification service at the same rate.

Interview takeaway: Microservices enable independent scaling, but this benefit depends on sensible service boundaries, capacity planning, and control of shared dependencies. A well-designed monolith can also scale horizontally.

## 6. What is a stateless service, and why is statelessness important for scaling?

Answer: A stateless service does not depend on information stored only in a particular application instance's memory to process the next request.

Each request carries the required information, or the service retrieves that information from an external state store.

### Example of a stateful service

java
```
@RestController
public class CounterController {

    private int counter = 0;

    @GetMapping("/counter")
    public int increment() {
        return ++counter;
    }
}
```

Here, `counter` is stored in the memory of one application instance.

If a load balancer sends requests to three instances, each instance has its own counter. The values can diverge, and restarting an instance resets its counter.

This is a simple illustration of instance-local state; a shared counter would require appropriate synchronization or atomic operations.

### Example of a stateless service

java
```
@RestController
@RequestMapping("/products")
public class ProductController {

    @GetMapping("/{id}")
    public Map<String, Object> getProduct(
            @PathVariable Long id) {

        return Map.of(
            "id", id,
            "name", "Laptop"
        );
    }
}
```

The response depends on the request and application logic, not on a counter held in the particular instance's memory.

For real product data, the service would usually retrieve the product from a database or cache.

### What about user sessions?

Avoid storing the only copy of a session in the memory of one application instance if requests must be routed freely across instances.

Common alternatives include:

- Signed access tokens, such as JWTs, when appropriate.
- A shared session store such as Redis.
- Database-backed sessions.

For example, a signed JWT can carry user identity and expiry information, allowing multiple instances to validate it without sharing a local session object. Token revocation and authorization still require deliberate design.

### Benefits of statelessness

1. Requests can be sent to any healthy instance.
2. New instances can join without session migration.
3. Failed instances can be replaced more easily.
4. Load balancing is simpler.
5. Rolling deployments become easier.

Interview takeaway: Statelessness makes horizontal scaling easier, but it does not mean the entire system is stateless. Databases, caches, and message brokers can still maintain state.

## 7. How do Docker and Kubernetes help scale microservices?

Answer: Docker packages a microservice and its runtime dependencies into a container image. Kubernetes manages containerized workloads across a cluster, including replicas, scheduling, networking, health checks, and scaling.

### Docker's role

Docker helps provide consistent environments across development, testing, and production.

Example `Dockerfile` for a Spring Boot application:

dockerfile
```
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/product-service.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Build and run the image:

bash
```
docker build -t product-service:1.0 .
docker run -p 8080:8080 product-service:1.0
```

Docker can run multiple containers, but running multiple containers does not by itself provide automatic traffic distribution, health-based routing, or autoscaling.

### Kubernetes' role

Kubernetes manages multiple replicas and attempts to maintain the desired number of running Pods.

Example Deployment:

yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: product-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: product-service
  template:
    metadata:
      labels:
        app: product-service
    spec:
      containers:
        - name: product-service
          image: product-service:1.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "250m"
              memory: "256Mi"
            limits:
              cpu: "1"
              memory: "512Mi"
```

This declares three desired replicas and specifies resource requests and limits for each container.

Deploy it with:

bash
```
kubectl apply -f deployment.yaml
```

Check the Pods:

bash
```
kubectl get pods -l app=product-service
```

Scale the Deployment:

bash
```
kubectl scale deployment product-service --replicas=5
```

Kubernetes attempts to maintain five replicas. Actual availability depends on cluster capacity, image availability, scheduling, and application health.

### Docker vs. Kubernetes

| Feature | Docker | Kubernetes |
| --- | --- | --- |
| Primary role | Build and run containers | Orchestrate containerized workloads |
| Container images | Builds or runs images | Deploys workloads using images |
| Replicas | Can run multiple containers manually | Maintains desired replica counts |
| Service discovery | Available through configured networking | Built-in Service and DNS mechanisms |
| Self-healing | Limited to configured runtime behavior | Reconciles Pods and supports health-based restarts |
| Autoscaling | Not a complete orchestration autoscaler | Supports HPA and other scaling mechanisms |

Interview takeaway: Docker packages the application; Kubernetes orchestrates, distributes, and scales its instances.

## 8. What is auto-scaling, and which metrics can trigger it?

Answer: Auto-scaling automatically increases or decreases application capacity based on workload, resource utilization, or other configured metrics.

For example, when product-service CPU utilization rises, Kubernetes may increase its replicas. When demand falls, it may reduce them, subject to the configured minimum and maximum.

### Common autoscaling metrics

| Metric | When it is useful |
| --- | --- |
| CPU utilization | CPU-intensive services |
| Memory utilization | Memory-sensitive workloads, with careful consideration of whether scaling reduces memory pressure |
| Requests per second | Traffic-heavy APIs |
| Active requests or queue depth | Services accumulating concurrent work |
| Kafka consumer lag | Asynchronous event processing |
| Custom business metrics | Workloads whose demand is not well represented by CPU |

CPU and memory are resource metrics. RPS, queue depth, and consumer lag often require an appropriate metrics adapter or monitoring integration.

### Example 1: Kubernetes HPA using CPU

First, the Deployment should define CPU requests so Kubernetes can calculate CPU utilization relative to requested CPU.

The following HPA scales between 2 and 10 replicas:

yaml
```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: product-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: product-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Apply the configuration:

bash
```
kubectl apply -f hpa.yaml
```

Check the scaling status:

bash
```
kubectl get hpa
kubectl describe hpa product-service-hpa
```

If the average CPU utilization exceeds the target, the HPA can increase replicas, subject to its control algorithm, stabilization behavior, available metrics, and cluster resources.

Important: The HPA does not guarantee that CPU will remain at exactly 70%. It continuously adjusts toward a target.

### Example 2: Scaling with requests per second

CPU is not always a good indicator of load. An I/O-bound service might have high latency and increasing requests while CPU usage remains low.

For such workloads, we can use a custom metric, such as requests per second per Pod, if it is exposed through a compatible metrics adapter.

Conceptually:

yaml
```
metrics:
  - type: Pods
    pods:
      metric:
        name: http_requests_per_second
      target:
        type: AverageValue
        averageValue: "200"
```

This is a partial HPA metric configuration, not a complete standalone manifest. It requires the `http_requests_per_second` metric to be available through the Kubernetes custom metrics API.

The target means approximately 200 requests per second per Pod, averaged according to the metric's semantics. It should be selected using load testing rather than assumed to be universally safe.

### Example 3: Scaling Kafka consumers

A Kafka consumer service may be better scaled using consumer lag than CPU utilization.

Suppose incoming traffic increases while each consumer is waiting on database calls. CPU utilization may remain low even though lag grows.

A suitable autoscaling system can use Kafka lag to increase consumer replicas. However, active consumption within a consumer group is constrained by the number of topic partitions.

For example, if the topic has 12 partitions, increasing a consumer group from 12 to 20 consumers will not give all 20 consumers active partition assignments simultaneously.

### What are the risks of autoscaling?

- Scaling too slowly during sudden traffic spikes.
- Scaling too aggressively and increasing database load.
- Repeated scale-up and scale-down oscillations.
- Insufficient cluster capacity to schedule new Pods.
- Using CPU metrics when the actual bottleneck is I/O.
- Scaling consumers beyond useful partition parallelism.

A production setup should consider minimum and maximum replicas, stabilization windows, resource requests, startup times, downstream capacity, and meaningful scaling metrics.

## Final interview revision

The most important distinction is:

- Scaling: Increasing or decreasing capacity.
- Horizontal scaling: Adding or removing instances.
- Vertical scaling: Increasing or decreasing resources per instance.
- Load balancing: Distributing requests among eligible instances.
- Statelessness: Allowing requests to be handled by different instances without depending on instance-local state.
- Docker: Packaging and running containers.
- Kubernetes: Orchestrating workloads and maintaining desired replicas.
- Autoscaling: Adjusting capacity automatically based on measured demand.

In an interview, connect these concepts rather than treating them separately: a stateless Spring Boot service runs in Docker, Kubernetes manages its replicas, a Service or load balancer routes requests, and an HPA adjusts replica counts based on suitable metrics. The database and other dependencies must also be able to handle the resulting load.

---
# Microservices Scaling: 8 Interview Questions with Answers and Code Examples

These questions focus on real-world scaling challenges in Java/Spring Boot microservices, databases, caching, session management, and Kubernetes.

The key principle is: identify the bottleneck before adding more instances. Low CPU utilization does not necessarily mean a service has spare capacity; it may be waiting for a database, an external API, a connection, or a lock.

## 1. How do you scale a service when CPU utilization is low but response times are high?

Answer: First, identify where requests are spending their time. Low CPU utilization combined with high latency often indicates an I/O bottleneck, connection pool exhaustion, lock contention, or an overloaded downstream dependency.

### Example scenario

Suppose a Spring Boot order service has these metrics:

| Metric | Observed value |
| --- | --- |
| CPU utilization | 20% |
| Average API latency | 2 seconds |
| Database query latency | 1.5 seconds |
| Database connection pool | 50 connections |
| Waiting requests for connections | Increasing |

Adding more CPU resources will probably not solve the problem. The service is spending most of its time waiting for database access.

### How would you troubleshoot it?

1. Check p95 and p99 latency.
2. Inspect distributed traces to identify slow spans.
3. Measure database connection acquisition time separately from query execution time.
4. Check thread pool queues and blocked threads.
5. Inspect downstream API latency and database locks.
6. Optimize the actual bottleneck before increasing replicas.

### Code example: Measure API latency in Spring Boot

java
```
@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Order> getOrder(
            @PathVariable Long id) {

        long start = System.nanoTime();

        try {
            return ResponseEntity.ok(
                orderService.getOrder(id)
            );
        } finally {
            long elapsedMs =
                (System.nanoTime() - start) / 1_000_000;

            // Illustrative only; prefer metrics for production.
            System.out.println(
                "getOrder latency: " + elapsedMs + " ms"
            );
        }
    }
}
```

For production, use Micrometer timers or distributed tracing rather than logging every request synchronously. Record latency distributions and avoid high-cardinality metric labels.

### Kubernetes consideration

CPU-based autoscaling may not react to a service that is waiting on database calls. A custom metric such as active requests, queue depth, or requests per second may be more appropriate.

However, increasing replicas is safe only if the database can handle the additional concurrent requests.

Interview takeaway: Low CPU and high latency usually call for bottleneck analysis first, not automatic scale-out.

## 2. How would you scale a microservice that depends on a single database?

Answer: I would identify the database bottleneck, optimize the workload, and introduce appropriate controls before increasing application replicas.

A typical progression is:

1. Optimize SQL queries and indexes.
2. Reduce unnecessary database calls.
3. Cache frequently accessed data.
4. Tune database connection pools.
5. Use read replicas for suitable read-heavy workloads.
6. Batch writes where appropriate.
7. Partition or shard data if workload and scale justify the added complexity.
8. Apply backpressure and admission control to protect the database.

### Example architecture

Load Balancer

Order Pod 1

Order Pod 2

Order Pod 3

Shared database

Potential bottleneck

Adding more order-service Pods increases potential concurrency against the same database. This can make database saturation worse.

### Code example: Cache frequently accessed data

Using Spring's caching abstraction:

java
```
@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Cacheable(
        cacheNames = "products",
        key = "#id"
    )
    public Product getProduct(Long id) {
        return repository.findById(id)
            .orElseThrow(() ->
                new RuntimeException("Product not found")
            );
    }
}
```

Enable caching:

java
```
@Configuration
@EnableCaching
public class CacheConfig {
}
```

This avoids repeated database reads for cache hits. The cache provider must be configured separately, and the cache needs an appropriate expiry and invalidation strategy.

### When should you use read replicas?

Read replicas can help when read traffic dominates and the application can tolerate the replica's consistency characteristics.

For example:

- Product catalog reads → potentially served by replicas.
- Payment writes → typically require the authoritative write database.
- Inventory reservations → need careful consistency and concurrency control.

Interview takeaway: Scale the application and database as one capacity-planning problem. Application replicas alone cannot eliminate a single database bottleneck.

## 3. How do you handle session management when scaling service instances horizontally?

Answer: When an application scales horizontally, requests from the same user can reach different service instances. If a user's session exists only in one instance's memory, another instance may not recognize that session.

Three common approaches are:

- Stateless authentication with JWT: Each request carries a signed token containing the required identity and claims.
- Shared session storage: Store sessions in Redis or another shared data store.
- Sticky sessions: Configure the load balancer to route a user to the same instance when possible.

### Option A: Stateless authentication using JWT

The client sends a token with each request:

http
```
GET /profile
Authorization: Bearer <access-token>
```

Each service instance validates the token using the appropriate signing key or public key.

Client with access token

Load balancer

Instance A

Instance B

Both instances validate the same token independently.

Illustrative Spring Security configuration for an API that accepts JWTs:

java
```
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth -> oauth
                .jwt(Customizer.withDefaults())
            )
            .build();
    }
}
```

This configures JWT resource-server authentication; the application's issuer or public-key configuration must also be supplied.

Advantages: No server-local session is required, and any healthy instance can validate a request.

Trade-offs: Revocation, logout, token expiry, key rotation, and changes to user permissions need deliberate handling.

### Option B: Shared sessions using Redis

If the application needs server-side session state, store it centrally so every instance can access it.

Spring Boot can use Spring Session with Redis:

xml
```
<dependency>
    <groupId>org.springframework.session</groupId>
    <artifactId>spring-session-data-redis</artifactId>
</dependency>
```

Example configuration:

properties
```
spring.session.store-type=redis
spring.data.redis.host=redis
spring.data.redis.port=6379
```

This is a configuration fragment; Redis connectivity, Spring Session integration, and compatible Spring Boot dependencies must be in place.

### Option C: Sticky sessions

Sticky sessions try to route the same client to the same instance.

They can help legacy applications that depend on local session state, but they have disadvantages:

- Uneven load distribution.
- Session loss when an instance fails.
- Reduced flexibility during scaling and deployments.

Interview takeaway: Prefer stateless authentication or shared session storage when possible. Sticky sessions are a workaround, not a substitute for reliable session-state design.

## 4. What challenges arise when scaling services that maintain local caches?

Answer: A local cache exists in the memory of an individual service instance. When the service scales to multiple instances, each instance has its own cache, which can lead to inconsistent values, duplicated memory usage, and cache stampedes.

### Example scenario

Suppose three product-service instances cache the price of product 101.

- Instance A caches price = ₹1,000.
- Instance B caches price = ₹1,000.
- Instance C caches price = ₹1,000.

The price changes in the database to ₹1,200. If only instance A invalidates its cache, instances B and C may continue returning ₹1,000.

### Challenge 1: Cache inconsistency

Different instances can return different values.

### Challenge 2: Cold caches after scale-out

A newly created instance has an empty cache and may send a large number of requests to the database.

### Challenge 3: Duplicate memory consumption

If each Pod caches the same 100,000 products, the same data is stored multiple times.

### Challenge 4: Cache stampede

When a popular cache entry expires, many concurrent requests may try to reload it simultaneously.

### Code example: Local caching with Caffeine

java
```
@Configuration
@EnableCaching
public class CacheConfiguration {

    @Bean
    public CacheManager cacheManager() {
        CaffeineCacheManager manager =
            new CaffeineCacheManager("products");

        manager.setCaffeine(
            Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(
                    Duration.ofMinutes(5)
                )
        );

        return manager;
    }
}
```

Service:

java
```
@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Cacheable(
        cacheNames = "products",
        key = "#id"
    )
    public Product getProduct(Long id) {
        return repository.findById(id)
            .orElseThrow();
    }

    @CacheEvict(
        cacheNames = "products",
        key = "#product.id"
    )
    public Product updateProduct(Product product) {
        return repository.save(product);
    }
}
```

The example uses Caffeine as an in-process cache. The eviction method shown is illustrative; a production update method should ensure the cache key and saved entity match, and the cache must be updated or invalidated consistently with the persistence operation.

### How do you solve the challenges?

- Use expiration times to limit how long values remain stale.
- Invalidate or refresh caches after relevant data changes.
- Use distributed cache invalidation events when multiple local caches exist.
- Use Redis when a shared cache is more appropriate.
- Apply request coalescing or single-flight mechanisms for expensive cache misses.
- Add jitter to expiration times to reduce synchronized expirations.
- Monitor cache hit rate, miss rate, eviction rate, and load on the backing database.

Interview takeaway: Local caches are fast, but horizontal scaling introduces cache-coherence and cold-start problems. Choose between local and distributed caching based on latency, freshness, and consistency requirements.

## 5. How do you prevent a thundering herd problem during scale-out?

Answer: A thundering herd occurs when many instances or requests simultaneously attempt the same expensive operation, overwhelming a shared resource.

This often happens when new Pods start with empty caches, when popular cache entries expire simultaneously, or when many requests retry after a dependency recovers.

### Example scenario

A product service scales from 3 Pods to 20 Pods during a traffic spike. All new Pods have empty local caches and query the database for the same popular products.

The database receives a burst of duplicate queries just when the application is already under pressure.

### Common solutions

1. Request coalescing: Combine concurrent requests for the same key into one database fetch per instance.
2. Cache warming: Preload frequently requested data before directing full traffic to new instances.
3. Jittered expiration: Randomize cache expiry to avoid simultaneous misses.
4. Distributed caching: Let instances reuse the same cached data.
5. Rate limiting and backpressure: Limit the load on the database.
6. Exponential backoff with jitter: Spread retries over time.
7. Controlled scale-out: Avoid launching too many instances simultaneously when startup causes heavy shared-resource load.

### Code example: Single-flight cache loading

The following Java example ensures that concurrent calls for the same key share an in-progress load within a single application instance.

java
```
@Service
public class ProductLoader {

    private final ProductRepository repository;

    private final ConcurrentHashMap<
        Long, CompletableFuture<Product>
    > inFlight = new ConcurrentHashMap<>();

    public ProductLoader(ProductRepository repository) {
        this.repository = repository;
    }

    public Product load(Long id) {
        CompletableFuture<Product> future =
            inFlight.computeIfAbsent(id, key ->
                CompletableFuture.supplyAsync(() ->
                    repository.findById(key)
                        .orElseThrow()
                ).whenComplete((value, error) ->
                    inFlight.remove(key)
                )
            );

        return future.join();
    }
}
```

This is an illustrative pattern, not a complete production implementation. The default `CompletableFuture` executor may be unsuitable for blocking database calls. A bounded executor, explicit timeout policy, exception handling, and careful removal of failed loads are important in production.

Also, the map is local to one instance. It does not coordinate requests across multiple Pods. A shared cache, distributed coordination, or database-side controls may be needed for cross-instance protection.

### How does jitter help?

Instead of expiring every cache entry exactly five minutes after insertion, vary the expiry duration slightly.

For example:

java
```
long ttlMinutes =
    ThreadLocalRandom.current().nextLong(4, 7);
```

This produces a TTL of 4, 5, or 6 minutes. In a real cache configuration, the chosen TTL must actually be applied to the entry; merely calculating it does not change cache behavior.

Interview takeaway: Prevent synchronized work, coalesce duplicate requests, and protect downstream dependencies. Autoscaling without these controls can amplify an outage.

## 6. How do Kubernetes Horizontal Pod Autoscaler (HPA) and Vertical Pod Autoscaler (VPA) differ?

Answer: HPA adjusts the number of Pod replicas, whereas VPA adjusts the CPU and memory requests assigned to containers.

### HPA: Horizontal Pod Autoscaler

HPA adds or removes replicas according to configured metrics.

For example:

- Minimum replicas: 2.
- Maximum replicas: 10.
- CPU utilization target: 70%.

When utilization rises, HPA may increase the number of Pods.

yaml
```
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: product-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: product-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

The Deployment must define CPU requests for CPU utilization-based scaling to work as intended.

### VPA: Vertical Pod Autoscaler

VPA recommends or adjusts the CPU and memory requests for containers based on observed resource usage and its configured update policy.

For example, a Pod that consistently needs more memory than its configured request may receive a higher recommendation.

An illustrative VPA resource:

yaml
```
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: product-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: product-service
  updatePolicy:
    updateMode: "Off"
```

Here, `updateMode: "Off"` is intended for recommendation-only use; it does not automatically apply resource changes. VPA must be installed in the cluster, and the supported configuration depends on its version.

### Comparison

| Feature | HPA | VPA |
| --- | --- | --- |
| What changes? | Number of replicas | CPU and memory requests |
| Example | 3 Pods → 8 Pods | 250m CPU → 500m CPU request |
| Best suited for | Variable traffic and parallel workloads | Right-sizing resource requirements |
| Typical limitation | More Pods may not solve a shared bottleneck | Applying updates may restart or recreate Pods |
| Scaling dimension | Horizontal | Vertical |

### Can HPA and VPA be used together?

Yes, but their interaction requires care.

For example, HPA based on CPU utilization calculates utilization relative to CPU requests. If VPA changes those requests, the utilization percentage can change even when actual CPU consumption remains the same.

A common approach is to use HPA for scaling replicas and VPA in recommendation-only mode to guide resource sizing. Other combinations can work, but should be validated for the specific metrics, update policy, and workload.

Interview takeaway: HPA changes how many instances run; VPA changes how much CPU and memory each instance requests.

## 7. How would you scale a service with uneven traffic across different endpoints?

Answer: I would first measure traffic, latency, and resource consumption by endpoint. If different endpoints have substantially different workloads, I would consider separating the high-demand functionality into independently scalable services.

### Example scenario

Suppose one Spring Boot application exposes three endpoints:

| Endpoint | Traffic | Resource demand |
| --- | --- | --- |
| `GET /products` | 8,000 RPS | High database reads |
| `POST /orders` | 1,000 RPS | High database writes |
| `GET /health` | 100 RPS | Very low |

Scaling the entire application to handle product reads also creates more order-processing instances and potentially more database connections.

### Option A: Optimize and cache the high-traffic endpoint

For product browsing, caching may reduce repeated database reads:

java
```
@RestController
@RequestMapping("/products")
public class ProductController {

    private final ProductService productService;

    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {
        return productService.getProduct(id);
    }
}
```

The service can use `@Cacheable` for appropriate product data, as demonstrated earlier.

### Option B: Separate services by workload

A possible architecture is:

API Gateway

Product Service

8 replicasRead-heavy traffic

Order Service

3 replicasWrite-heavy traffic

Illustrative replica counts. Each service scales according to measured capacity.

Now the product and order services can be deployed and scaled independently.

### Kubernetes implementation

Each service can have its own Deployment and HPA:

bash
```
kubectl scale deployment product-service --replicas=8
kubectl scale deployment order-service --replicas=3
```

For fully automated scaling, configure separate HPAs with appropriate metrics for each Deployment.

### Important considerations

- Avoid splitting a service into microservices solely because one endpoint has more traffic.
- Consider caching and query optimization before introducing new services.
- Monitor database connections across both services.
- Use suitable routing and security policies at the gateway.
- Consider data ownership and transaction boundaries when separating services.

Interview takeaway: Measure endpoint-level demand first. Optimize hot endpoints, then separate independently scalable workloads when the benefits justify the additional distributed-system complexity.

## 8. How do you handle database connection pool limits when increasing the number of service instances?

Answer: Every application instance may maintain its own database connection pool. When the number of instances increases, the total number of database connections can exceed the database's capacity.

This is a common reason why horizontal scaling can make an application slower rather than faster.

### Example scenario

Suppose a Spring Boot application uses HikariCP with a maximum of 50 connections per instance.

Initially:

- 3 Pods.
- 50 maximum connections per Pod.
- Maximum potential connections: $3 \times 50 = 150$.

After scaling to 10 Pods:

- 10 Pods.
- 50 maximum connections per Pod.
- Maximum potential connections: $10 \times 50 = 500$.

If the database can safely support only 200 application connections, the new configuration may cause connection failures or excessive database contention.

### Calculate the connection budget

Use the following formula:

$$
C_{\text{total}}=N_{\text{pods}}\times C_{\text{pool}}
$$

Where:

- $N_{\text{pods}}$ = number of application instances.
- $C_{\text{pool}}$ = maximum connections per instance.

Assume:

- Database connection budget for this application: 180.
- Maximum application Pods: 10.

The theoretical upper bound per Pod is:

$$
C_{\text{pool}}=\frac{180}{10}=18
$$

This assumes the entire 180-connection budget is available to these Pods. In production, reserve capacity for administrative connections, migrations, background jobs, other applications, and operational headroom.

### Code example: Configure HikariCP in Spring Boot

properties
```
spring.datasource.url=jdbc:postgresql://db:5432/orders
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}

spring.datasource.hikari.maximum-pool-size=15
spring.datasource.hikari.minimum-idle=3
spring.datasource.hikari.connection-timeout=2000
spring.datasource.hikari.idle-timeout=300000
spring.datasource.hikari.max-lifetime=1500000
```

What these settings mean:

- `maximum-pool-size=15`: Each application instance can use up to 15 pooled connections.
- `minimum-idle=3`: HikariCP aims to maintain three idle connections.
- `connection-timeout=2000`: A caller waits up to 2 seconds to obtain a connection before failing.
- `idle-timeout=300000`: An idle connection can be removed when pool settings permit.
- `max-lifetime=1500000`: Connections are retired after their configured lifetime, subject to HikariCP's behavior.

With 10 Pods and a pool maximum of 15, the application can potentially maintain up to 150 pooled connections.

Important: These values are examples, not universal recommendations. Pool sizing should be based on database capacity, query duration, measured concurrency, and peak workload.

### How would you monitor connection pool exhaustion?

Monitor:

- Active connections.
- Idle connections.
- Pending threads waiting for connections.
- Connection acquisition latency.
- Connection timeout counts.
- Database CPU, query latency, and lock waits.

Spring Boot Actuator and Micrometer can expose HikariCP pool metrics for monitoring systems such as Prometheus.

### What if the application needs more connections than the database can support?

Consider these options:

1. Reduce unnecessary database queries.
2. Shorten transaction duration so connections are released sooner.
3. Reduce per-Pod pool sizes and establish concurrency limits.
4. Cache appropriate read-heavy data.
5. Optimize slow queries and indexes.
6. Use read replicas for suitable read workloads.
7. Introduce a database connection proxy or pooler, such as PgBouncer for PostgreSQL, where appropriate.
8. Scale or reconfigure the database if its resources are the actual bottleneck.

A connection pooler can reduce the number of backend connections in some configurations, but transaction pooling has compatibility considerations, including session-level database features.

### Interview scenario: Why does the application fail after scaling from 5 Pods to 20 Pods?

Sample answer:

"I would first calculate the aggregate database connection limit across all Pods. Then I would inspect HikariCP active, idle, and pending connection metrics alongside database CPU and query latency. If connection exhaustion is the cause, I would right-size the pools, optimize query and transaction duration, and ensure the aggregate connection budget stays within database capacity. I would then load-test the scaled deployment to verify throughput, p99 latency, and error rates."

## Final revision: How the eight topics connect

| Problem | Recommended first step |
| --- | --- |
| Low CPU, high latency | Identify waiting time and slow dependencies |
| Single database bottleneck | Optimize queries and protect database capacity |
| Sessions break after scaling | Use stateless authentication or shared sessions |
| Inconsistent local caches | Define expiration and invalidation strategies |
| Thundering herd | Coalesce requests and spread cache refreshes |
| Incorrect resource sizing | Choose HPA, VPA, or a carefully validated combination |
| Uneven endpoint traffic | Measure endpoint demand and isolate workloads when justified |
| Database connection exhaustion | Calculate aggregate pool capacity and tune concurrency |

The most important senior-level interview principle: Scaling is not simply adding more Pods. You must ensure that the entire request path—including caches, databases, connection pools, message brokers, and downstream services—can handle the additional load while meeting latency and reliability targets.

---
# Throughput in Microservices Architecture (with Spring Boot Examples)

## 1. What is throughput in a microservices architecture?

Throughput is the amount of work a microservice successfully processes within a given period of time.

It is commonly measured in:

- Requests per second (RPS): Number of HTTP requests handled per second.
- Transactions per second (TPS): Number of business transactions completed per second.
- Messages per second: Number of messages consumed or processed per second.

For example, imagine an Order Service built using Spring Boot.

- It receives 1,000 order requests per second.
- It successfully processes 800 orders per second.
- The remaining 200 requests are rejected, delayed, or still being processed.

Its successful order-processing throughput is 800 orders per second, assuming each successfully processed order represents one business transaction.

### Visualizing throughput

1,000 incoming requests/second

Spring Boot Order Service

Processes requests using CPU, threads, database connections and downstream services

## 800/sec

Successfully completed

## 200/sec

Not yet completed or unsuccessful

Illustrative numbers only. A proper measurement distinguishes successful completions, errors, and requests still in flight.

### Why is throughput important?

In a microservices system, throughput helps you understand:

- How much traffic a service can handle.
- Whether the service can support growing user demand.
- Whether a database, thread pool, or downstream service is a bottleneck.
- How many application instances you may need.
- Whether a performance improvement actually increases completed work.

For example, an e-commerce application may have an API Gateway, Order Service, Payment Service, Inventory Service, and Notification Service. Even if the Order Service can handle 2,000 requests per second, the entire order workflow may only complete 500 orders per second if the Payment Service is the bottleneck.

Important: The throughput of an individual microservice is not necessarily the throughput of the complete business workflow.

## 2. Difference between throughput, latency, and response time

These three metrics are related, but they measure different things.

| Metric | Meaning | Example |
| --- | --- | --- |
| Throughput | How much work is completed per unit of time | 800 requests/sec |
| Latency | Time taken for an operation or request to travel from its start to its completion, depending on the measurement boundary | 100 ms |
| Response time | Time between sending a request and receiving the response, typically including server processing and relevant network delays | 150 ms |

Latency and response time are sometimes used interchangeably in everyday engineering discussions. More precisely, latency usually refers to a particular delay or elapsed operation time, whereas response time is the full request-response duration. Always define the measurement boundaries.

### Example

Suppose a client calls an Order Service.

text
```
Client sends request
       |
       v
Network: 20 ms
       |
       v
Order Service processing: 80 ms
       |
       v
Response travels back: 20 ms
       |
       v
Client receives response
```

The response time is approximately:

$$
20 + 80 + 20 = 120\text{ ms}
$$

Suppose the service completes 800 requests per second at the same time. Then:

- Throughput: 800 requests/second.
- Response time: approximately 120 ms.
- Internal processing duration: approximately 80 ms.

A service can have high throughput and still have high response time. For example, it might process thousands of concurrent requests while each request waits a long time for a database response.

### How are throughput and response time related?

For a stable system, Little's Law gives:

$$
L = \lambda W
$$

Where:

- $L$ = average number of requests in the system.
- $\lambda$ = throughput, in requests per second.
- $W$ = average time spent in the system, in seconds.

For example, if a service completes 500 requests/sec and each request spends an average of 0.2 seconds in the system:

$$
L = 500 \times 0.2 = 100
$$

On average, approximately 100 requests are in progress or waiting within the measured system boundary.

This relationship is useful when diagnosing concurrency and queueing problems.

## 3. Difference between RPS and TPS

RPS and TPS are related, but they measure different units of work.

- RPS (Requests Per Second): How many requests an application or endpoint receives or handles per second.
- TPS (Transactions Per Second): How many business transactions are completed per second.

A transaction may consist of multiple HTTP requests and database operations.

### Example: Placing an order

Consider an order workflow that performs these operations:

1. Create an order.
2. Check inventory.
3. Process payment.
4. Update the order status.

One business transaction may invoke several services and generate multiple HTTP requests.

1 business transaction

Customer places an order

4 internal API calls

Order → Inventory → Payment → Order update

## 400 RPS

## 100 TPS

Illustrative example: four counted requests per completed transaction, with no additional requests included in the calculation.

If 100 orders are completed per second and each order generates four counted API requests:

$$
RPS = 100 \times 4 = 400
$$

$$
TPS = 100
$$

The exact RPS depends on which services and endpoints are included in the measurement.

### Spring Boot example: Measuring RPS and TPS

Use Micrometer to count incoming HTTP requests and completed business transactions separately.

Business transaction counter:

java
```
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final Counter completedOrders;

    public OrderService(MeterRegistry registry) {
        this.completedOrders = Counter.builder(
                "orders.completed")
            .description("Successfully completed orders")
            .register(registry);
    }

    public void placeOrder() {
        // 1. Validate the order
        // 2. Check inventory
        // 3. Process payment
        // 4. Save the order

        completedOrders.increment();
    }
}
```

The counter increases only when execution reaches the successful completion point.

If the service completes 6,000 orders over 60 seconds:

$$
TPS = \frac{6000}{60} = 100
$$

For HTTP RPS, Spring Boot Actuator and Micrometer can automatically record server request metrics. We'll configure them in section 5.

Interview takeaway: RPS measures API traffic; TPS measures completed business transactions. They may be equal, but they often are not.

## 4. What factors affect the throughput of a microservice?

Throughput depends on application code, infrastructure, configuration, and downstream dependencies.

Closeup detail of CPU Chip over socket of a modern computer black motherboard. Electronic small component details. Select focus

1. CPU and memory

CPU-intensive tasks such as encryption, serialization, and complex calculations can limit how many requests a service completes. Garbage collection and memory pressure can also reduce throughput.

Cấu tạo, hoạt động và lưu ý khi sử dụng tủ rack

2. Database performance

Slow SQL queries, missing indexes, database locks, limited connection pools, and transaction contention can cause requests to wait.

Threading - In a language independent context - DEV Community

3. Thread pools and concurrency

Too few worker threads can leave requests waiting. Too many can cause excessive context switching, memory usage, and resource contention.

Monolith vs Microservices vs Modular Monoliths

4. Downstream services

An Order Service that calls a slow Payment Service may be limited by payment processing, network delays, connection pools, or downstream rate limits.

CADD Arabia | Connecting Tech, Delivering Excellence

5. Network and serialization

Network latency, bandwidth limits, large JSON payloads, TLS overhead, and repeated remote calls affect how much work can be completed.

Real-Time App Performance Monitoring with Apache Pinot

6. Application and deployment configuration

Inefficient code, logging overhead, retries, rate limiting, container CPU limits, autoscaling settings, and the number of service replicas can all affect throughput.

### Example: Finding the bottleneck

Suppose your Order Service has the following approximate results under a load test:

| Configuration | Completed orders/sec |
| --- | --- |
| Initial implementation | 200 |
| Optimize database queries | 350 |
| Tune connection pools | 450 |
| Add two more replicas | 900 |

These are illustrative results, not guaranteed improvements. Adding replicas only helps if the database, downstream services, and other shared resources can handle the additional load.

Key principle: Optimize the actual bottleneck rather than increasing thread counts or server replicas blindly.

## 5. How do you measure throughput in a Spring Boot application?

A practical approach combines Spring Boot Actuator, Micrometer, and a load-testing tool such as Apache JMeter, Gatling, or k6.

### Step 1: Add dependencies

For a Maven-based Spring Boot application, add Actuator and Prometheus registry support.

xml
```
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>

    <dependency>
        <groupId>io.micrometer</groupId>
        <artifactId>micrometer-registry-prometheus</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>
```

Use dependency versions managed by your Spring Boot parent or BOM.

### Step 2: Configure the metrics endpoint

In `application.properties`:

properties
```
management.endpoints.web.exposure.include=health,metrics,prometheus

management.endpoint.health.show-details=never
```

In a production environment, secure management endpoints and restrict access to trusted monitoring systems.

### Step 3: Create a sample REST endpoint

java
```
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ProductController {

    @GetMapping("/products")
    public String getProducts() {
        return "Products retrieved successfully";
    }
}
```

Spring Boot's web instrumentation can record HTTP request counts and timing metrics automatically when the standard Actuator/Micrometer setup is active.

### Step 4: Inspect the metrics

Start the application, then access:

text
```
http://localhost:8080/actuator/metrics/http.server.requests
```

This shows the HTTP server request metric and its available measurements and tags.

For Prometheus-format metrics, access:

text
```
http://localhost:8080/actuator/prometheus
```

Look for metrics such as:

text
```
http_server_requests_seconds_count
http_server_requests_seconds_sum
http_server_requests_seconds_max
```

Exact names and available labels can vary with the Spring Boot and Micrometer versions.

The `_count` value indicates the number of recorded HTTP server request events for the selected metric series.

### Step 5: Calculate throughput

Suppose the request count changes as follows:

- Count at the beginning: 10,000
- Count after 60 seconds: 40,000

Then:

$$
RPS = \frac{40,000 - 10,000}{60}
$$

$$
\boxed{RPS = 500}
$$

This represents an average of 500 recorded requests per second over that interval for the selected metric series.

To measure only a particular endpoint, select the appropriate URI tag or filter in Prometheus. Also distinguish successful responses from errors, because a high total request rate does not necessarily mean high successful throughput.

### Step 6: Use Prometheus to calculate the rate

A common PromQL query is:

promql
```
sum(
  rate(http_server_requests_seconds_count[1m])
)
```

This estimates the average recorded HTTP requests per second over the previous minute across the selected series.

To measure only successful responses, a typical query is:

promql
```
sum(
  rate(http_server_requests_seconds_count{
    status=~"2.."
  }[1m])
)
```

To measure successful requests for a particular endpoint, filter on its actual `uri` label as well. Be careful with high-cardinality labels, and don't include raw user IDs or request IDs as metric labels.

### Step 7: Perform a load test

For example, using k6:

javascript
```
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 100,
  duration: '60s',
};

export default function () {
  const response = http.get(
    'http://localhost:8080/products'
  );

  check(response, {
    'status is 200': (r) => r.status === 200,
  });
}
```

Run the test with:

bash
```
k6 run load-test.js
```

k6 reports metrics such as request rate, duration, and failed requests. Compare those results with server-side metrics.

For a meaningful throughput test:

- Warm up the application before measuring.
- Run a steady load for a defined period.
- Track successful requests and errors separately.
- Monitor CPU, memory, garbage collection, database connections, and thread pools.
- Increase load gradually until throughput stops increasing or response times and errors become unacceptable.

Important distinction: A load generator's offered request rate is not the same as the service's successful completion rate. Measure both.

## 6. What is concurrency, and how does it affect throughput?

Concurrency is the number of operations that can be in progress during overlapping periods of time. It does not necessarily mean they are executing simultaneously on different CPU cores; that is parallelism.

For example, an Order Service may process 100 requests concurrently. Some requests might be executing Java code while others wait for a database or an external API.

### Java example: Sequential versus concurrent requests

Suppose each request takes 200 ms.

Sequential processing

java
```
for (int i = 0; i < 10; i++) {
    processOrder(); // Takes 200 ms
}
```

Approximate total duration:

$$
10 \times 200\text{ ms} = 2\text{ seconds}
$$

Throughput over this short batch is approximately 5 orders/sec.

Concurrent processing

If all 10 independent operations can run concurrently and each takes 200 ms, the batch might finish in approximately 200 ms, ignoring overhead.

That gives a potential batch throughput of:

$$
\frac{10}{0.2} = 50\text{ orders/sec}
$$

These calculations assume independent work and enough resources. A shared database or a downstream API could prevent this improvement.

### How concurrency affects throughput

- Too little concurrency: Resources may remain idle while requests wait for I/O.
- Appropriate concurrency: Multiple requests make progress while waiting on different resources.
- Too much concurrency: Threads compete for CPU, database connections become saturated, queues grow, and response times increase.

Consider this illustrative example:

Concurrency versus throughput

Illustrative performance measurements, not benchmark results.

|  | Throughput |
| --- | --- |
| 1 | 50 req/s |
| 10 | 300 req/s |
| 25 | 600 req/s |
| 50 | 750 req/s |
| 100 | 760 req/s |
| 200 | 740 req/s |

Throughput increases as concurrency rises, then plateaus and may decline. The optimal point depends on the workload and available resources.

### How to control concurrency in Spring Boot

For a blocking Spring MVC application, you can configure the embedded Tomcat worker pool:

properties
```
server.tomcat.threads.max=200
server.tomcat.threads.min-spare=10
```

These properties configure the maximum and minimum spare Tomcat worker threads, respectively, for supported Spring Boot/Tomcat versions.

They do not mean the application can successfully process 200 requests at once without bottlenecks. Database pools, downstream connection limits, CPU capacity, and other resources also matter.

## 7. Synchronous versus asynchronous processing in terms of throughput

The main difference is what happens while a request waits for a slower operation to finish.

### Synchronous processing

In synchronous, blocking processing, a thread typically waits for each operation to complete before continuing.

Example:

java
```
@GetMapping("/orders/{id}")
public Order getOrder(@PathVariable Long id) {
    Order order = orderClient.fetchOrder(id);
    Payment payment = paymentClient.fetchPayment(id);

    return order;
}
```

Assume both remote calls take 100 ms and execute sequentially. Ignoring other overhead, the request takes approximately 200 ms.

Advantages

- Simple programming model.
- Straightforward exception handling and debugging.
- Appropriate for many ordinary request-response APIs.

Disadvantages

- Worker threads can remain occupied while waiting for I/O.
- High concurrency may require more threads and resources.
- Slow downstream services can reduce throughput.

### Asynchronous processing

Asynchronous processing allows work to be scheduled or continued without requiring the initiating thread to wait synchronously for the entire operation.

For example, an order may be accepted immediately, while inventory updates and notification delivery happen through a message queue.

### Synchronous order flow

Client request

Order Service

Wait for inventory and payment responses

Return final result

### Asynchronous order flow

Client request

Validate and accept order

Publish order event to a message broker

Inventory Consumer

Notification Consumer

The API can respond before all downstream work finishes, provided the business contract permits this.

### Spring Boot asynchronous example

For simple background execution, Spring supports `@Async`.

java
```
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

@Service
public class NotificationService {

    @Async("notificationExecutor")
    public void sendNotification(Long orderId) {
        // Send email, SMS, or push notification
    }
}
```

Enable asynchronous execution and configure a bounded executor:

java
```
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent
    .ThreadPoolTaskExecutor;

import java.util.concurrent.Executor;

@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean("notificationExecutor")
    public Executor notificationExecutor() {
        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(500);
        executor.setThreadNamePrefix("notification-");

        executor.initialize();
        return executor;
    }
}
```

Invoke the service from another Spring-managed bean:

java
```
notificationService.sendNotification(orderId);
return ResponseEntity.accepted().build();
```

This illustrates returning an accepted response while notification work is scheduled separately. It does not guarantee that the notification has been delivered or durably queued.

For critical order events, a durable broker such as Kafka or RabbitMQ, retries, idempotency, and appropriate delivery guarantees are usually more suitable than relying solely on an in-memory task executor.

### Comparison

| Feature | Synchronous | Asynchronous |
| --- | --- | --- |
| Client response | Often waits for the operation | May return before background work finishes |
| Thread behavior | May block while waiting for I/O | Can free or reuse execution resources while work is pending |
| Throughput | Can be limited by blocked threads | Can improve resource utilization for I/O-heavy workloads |
| Complexity | Generally simpler | Requires careful error handling and lifecycle management |
| Result availability | Often immediate | May be eventually available |
| Best suited for | Immediate results and simple workflows | Background jobs, event processing, independent tasks |

Interview takeaway: Asynchronous processing can increase throughput by reducing blocking and separating workloads, but it does not automatically make the underlying work faster. If the database is already saturated, asynchronous execution may simply create a larger queue.

## 8. How do thread pools affect throughput?

A thread pool is a collection of reusable threads that execute submitted tasks. It avoids creating a new thread for every task and provides a way to control concurrency.

In a Spring Boot microservice, several pools may exist independently:

- Tomcat request-processing threads.
- Application task-execution threads.
- JDBC database connections, which are not threads but another constrained resource.
- HTTP client connection pools.
- Message consumer threads.

These resources must be tuned together.

### Example: Thread pool and throughput

Suppose requests spend 20 ms doing CPU work and 180 ms waiting for a database. The average request duration is 200 ms.

With only 10 blocking worker threads, the theoretical maximum throughput implied by thread occupancy is approximately:

$$
\frac{10}{0.2} = 50\text{ requests/sec}
$$

With 40 threads, the corresponding theoretical upper bound is:

$$
\frac{40}{0.2} = 200\text{ requests/sec}
$$

These are simplified thread-capacity estimates, not predictions of actual throughput. The database must be able to sustain the additional work, and real systems incur other overheads.

If the database can handle only 100 requests/sec, increasing the worker pool to 100 threads will not make the database process 200 requests/sec. It may instead increase waiting, connection contention, and response times.

### How a thread pool works

Incoming tasks

Task queue

Tasks wait if no worker is available

Worker 1

Worker 2

Worker N

Completed tasks

### What happens when you change pool size?

| Configuration | Likely effect |
| --- | --- |
| Too few threads | Tasks wait in the queue; throughput may be unnecessarily low |
| Appropriate pool size | Good utilization without excessive contention |
| Too many threads | More memory use, context switching, and resource contention |
| Queue too small | Tasks may be rejected quickly during traffic spikes |
| Queue too large | Long waiting times, memory pressure, and delayed responses |

### Spring Boot example: Measuring executor throughput

You can use a custom executor for background jobs and record completed tasks using Micrometer.

java
```
import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.scheduling.concurrent
    .ThreadPoolTaskExecutor;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.Executor;

@Configuration
public class WorkerConfig {

    @Bean("workerExecutor")
    public Executor workerExecutor(
            MeterRegistry registry) {

        Counter completed = Counter.builder(
                "worker.tasks.completed")
            .register(registry);

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("worker-");

        executor.setTaskDecorator(task -> () -> {
            try {
                task.run();
            } finally {
                // Counts task execution, including failures.
                completed.increment();
            }
        });

        executor.initialize();
        return executor;
    }
}
```

Here, `worker.tasks.completed` is a counter of tasks whose execution has finished, including tasks that threw exceptions. For successful task throughput, increment a separate counter only after the business operation succeeds.

You can calculate the task execution rate in Prometheus:

promql
```
sum(rate(worker_tasks_completed_total[1m]))
```

The exact exported metric name depends on Micrometer's naming conventions and configuration.

For real production monitoring, also track queue size, active threads, rejected tasks, task failures, execution duration, and downstream resource utilization. A completed-task counter alone does not show whether the pool is overloaded.

## 9. Quick interview revision

| Question | Short answer |
| --- | --- |
| What is throughput? | The amount of work completed per unit of time. |
| What is latency? | A delay or elapsed time associated with an operation; its measurement boundary must be defined. |
| What is response time? | The time from sending a request until receiving its response. |
| RPS versus TPS? | Requests per second versus completed business transactions per second. |
| What limits throughput? | CPU, memory, database performance, downstream services, networks, concurrency, and configuration. |
| How do you measure Spring Boot throughput? | Use Actuator, Micrometer, Prometheus, and a load-testing tool. |
| What is concurrency? | The number of operations in progress over overlapping periods. |
| Does asynchronous processing improve throughput? | It can improve resource utilization, particularly for I/O-bound workloads, but is not guaranteed to. |
| How do thread pools affect throughput? | They control task concurrency; both undersizing and oversizing can hurt performance. |

### Final practical example

Imagine your Spring Boot Order Service has these measurements under a steady load test:

- Incoming requests: 1,000 RPS.
- Successful API responses: 950 RPS.
- Completed business orders: 300 TPS.
- Average response time: 120 ms.
- 95th-percentile response time: 400 ms.
- Database connection pool: 30 connections.

These metrics tell different parts of the story. The service receives 1,000 requests/sec but returns successful responses at 950/sec, while business workflows complete at 300 orders/sec. The average and p95 response times show how long requests take, and the database pool provides one clue to investigate if requests spend substantial time waiting for connections.

The most important performance objective is not simply maximizing RPS. It is maximizing successful business throughput while meeting your latency, reliability, and resource-utilization targets.

---
Below is a practical Spring Boot 3 + Spring Security 6 example demonstrating OAuth 2.0, JWT, and mTLS in a microservices architecture.

We'll implement:

1. OAuth 2.0 – Secure API authorization.
2. JWT – Validate access tokens.
3. mTLS – Secure communication between two microservices.

## 1. OAuth 2.0 + JWT using Spring Security

Imagine an Order Management System:

- Auth Server: Issues JWT access tokens.
- Order Service: Validates JWT tokens.
- Client: Calls the Order Service with a Bearer token.

Client Application

Requests access token

OAuth 2.0 Authorization Server

Authenticates client/user and issues JWT

Authorization: Bearer JWT

Spring Boot Order Service

Validates JWT and checks authorities

Order Controller

Returns authorized order data

### Step 1: Maven dependencies

xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
```

### Step 2: Configure Spring Security

`SecurityConfig.java`

java

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .csrf(csrf -> csrf.disable())

            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/api/orders/**")
                    .hasAuthority("SCOPE_orders.read")
                .anyRequest().authenticated()
            )

            .oauth2ResourceServer(oauth -> oauth
                .jwt(Customizer.withDefaults())
            );

        return http.build();
    }
}
```

### Step 3: Configure JWT validation

`application.yml`

yaml

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://auth.example.com
```

Spring Security validates:

- JWT signature.
- Token expiration.
- Issuer.
- Token claims and authorities.

The authorization server must expose compatible issuer metadata and signing keys.

### Step 4: Create REST API

`OrderController.java`

java

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    @GetMapping
    public ResponseEntity<String> getOrders() {

        return ResponseEntity.ok(
            "Orders retrieved successfully"
        );
    }

    @GetMapping("/{id}")
    public ResponseEntity<String> getOrder(
            @PathVariable Long id) {

        return ResponseEntity.ok(
            "Order ID: " + id
        );
    }
}
```

### Step 5: Call API with JWT

bash

```bash
curl -X GET \
  http://localhost:8080/api/orders \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

If the token is valid and has the required authority, the request succeeds.

## 2. mTLS between microservices

Now imagine two services:

- Order Service
- Payment Service

Normally, HTTPS verifies the server certificate. With mTLS, both services authenticate each other using certificates.

Setup &amp; verify Mutual TLS Authentication (MTLS) with OpenSSL | GoLinuxCloud

[golinuxcloud.com](<https://www.golinuxcloud.com/mutual-tls-authentication-mtls/?utm_source=chatgpt.com>)

### Step 1: Configure server-side TLS

`application.yml` for Payment Service:

yaml

```yaml
server:
  port: 8443
  ssl:
    enabled: true
    key-store: classpath:payment-server.p12
    key-store-password: ${KEYSTORE_PASSWORD}
    key-store-type: PKCS12

    trust-store: classpath:payment-truststore.p12
    trust-store-password: ${TRUSTSTORE_PASSWORD}
    trust-store-type: PKCS12

    client-auth: need
```

`client-auth: need` means the server requires a valid client certificate.

### Step 2: Configure client-side TLS

Order Service needs:

- Its own client certificate and private key.
- A truststore containing the Payment Service's trusted CA certificate.

Configure an SSL-enabled HTTP client using Spring's SSL support or an appropriately configured HTTP client.

For example, with Apache HttpClient 5:

java

```java
SSLContext sslContext = SSLContexts.custom()
    .loadKeyMaterial(
        clientKeyStore,
        keyStorePassword.toCharArray()
    )
    .loadTrustMaterial(
        trustStore,
        null
    )
    .build();

CloseableHttpClient httpClient =
    HttpClients.custom()
        .setConnectionManager(
            PoolingHttpClientConnectionManagerBuilder.create()
                .setSSLSocketFactory(
                    SSLConnectionSocketFactoryBuilder.create()
                        .setSslContext(sslContext)
                        .build()
                )
                .build()
        )
        .build();
```

The client keystore provides the client identity. The truststore verifies the server identity.

## 3. OAuth 2.0 vs JWT vs mTLS

| Feature | OAuth 2.0 | JWT | mTLS |
| --- | --- | --- | --- |
| Purpose | Authorization | Token format | Mutual authentication |
| Main use | API access | Identity/claims representation | Service-to-service security |
| Authentication | Depends on flow | Not inherently authentication | Certificates |
| Stateless | Depends on implementation | Usually | Not applicable |
| Example | Access token issuance | Bearer token | Client certificate |

## 4. How these work together in a real enterprise application

Consider an e-commerce microservices architecture:

1. User logs in through the OAuth 2.0 authorization server.
2. Authorization server issues a JWT access token.
3. Client calls Order Service with the JWT.
4. Order Service validates the JWT.
5. Order Service communicates with Payment Service over mTLS.
6. Payment Service validates the client certificate before processing payment.

This gives you two security layers:

- JWT/OAuth 2.0: Application-level authorization.
- mTLS: Transport-level mutual authentication.

## 5. Interview questions you should prepare

| Interview question | Key concept |
| --- | --- |
| What is OAuth 2.0? | Authorization framework |
| What is JWT? | Header, payload, signature |
| How does Spring validate JWT? | JwtDecoder and signing keys |
| What is the difference between authentication and authorization? | Identity vs permissions |
| What is mTLS? | Client and server certificate verification |
| How do you secure microservice communication? | OAuth 2.0 + mTLS |
| What happens when JWT expires? | Token renewal or re-authentication |
| How do you prevent token tampering? | Signature verification |

My recommendation: For a Java/Spring Boot microservices interview, focus especially on implementing a JWT Resource Server, understanding OAuth 2.0 Client Credentials flow for service-to-service access, and configuring mTLS with certificate-based authentication.

These three topics together are very useful in enterprise architecture discussions.


---

Complete Spring Boot Microservices Project – Real-Time Production Scenarios

We'll build a complete, runnable microservices reference application covering all 56 real-world interview scenarios in your list.

This will be an actual project with Java source files, Maven dependencies, database schemas, Kafka configuration, Redis caching, Docker, Kubernetes manifests, monitoring, and automated tests.

I'll use the following architecture and make the services independently deployable.

1. Technology stack

Technology | Version
Java | 21
Spring Boot | 3.4.5
Spring Cloud | 2024.0.x
Spring Data JPA | Spring Boot managed
PostgreSQL | 16
Redis | 7
Apache Kafka | 3.8+
Resilience4j | 2.2.0
Micrometer | Spring Boot managed
Prometheus | 2.x
Grafana | 11.x
OpenTelemetry | Java agent
Docker | Compose
Kubernetes | Deployment + HPA
Testing | JUnit 5 + Mockito + Testcontainers
Load testing | k6

2. Microservices architecture

Client / Load Generator

10,000 RPS load-testing scenario

Spring Cloud API Gateway

Routing · Authentication · Rate limiting

Product Service

CRUD · Redis · JPA

Order Service

Transactions · Saga

Inventory Service

Stock · Concurrency

Notification Service

Kafka consumers · DLQ

Kafka

Event communication

Redis

Distributed caching

PostgreSQL

Separate service databases

Observability

Prometheus · Grafana · Tracing

Service responsibilities

Service | Port | Database
API Gateway | 8080 | None
Product Service | 8081 | product_db
Order Service | 8082 | order_db
Inventory Service | 8083 | inventory_db
Notification Service | 8084 | notification_db

Each service owns its database. Other services communicate through APIs or Kafka events, not by directly querying another service's tables.

3. Complete project folder structure

text

realtime-microservices/
│
├── docker-compose.yml
├── pom.xml
├── README.md
│
├── api-gateway/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/gateway/
│       │   ├── GatewayApplication.java
│       │   ├── config/
│       │   ├── filter/
│       │   └── exception/
│       └── resources/application.yml
│
├── product-service/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/product/
│       │   ├── ProductApplication.java
│       │   ├── controller/
│       │   ├── service/
│       │   ├── repository/
│       │   ├── entity/
│       │   ├── dto/
│       │   ├── config/
│       │   ├── exception/
│       │   └── cache/
│       └── resources/application.yml
│
├── order-service/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/order/
│       │   ├── OrderApplication.java
│       │   ├── controller/
│       │   ├── service/
│       │   ├── entity/
│       │   ├── repository/
│       │   ├── client/
│       │   ├── saga/
│       │   ├── event/
│       │   └── config/
│       └── resources/application.yml
│
├── inventory-service/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/inventory/
│       │   ├── InventoryApplication.java
│       │   ├── controller/
│       │   ├── service/
│       │   ├── entity/
│       │   ├── repository/
│       │   ├── consumer/
│       │   └── config/
│       └── resources/application.yml
│
├── notification-service/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/notification/
│       │   ├── NotificationApplication.java
│       │   ├── consumer/
│       │   ├── service/
│       │   └── config/
│       └── resources/application.yml
│
├── monitoring/
│   ├── prometheus.yml
│   └── grafana/
│
├── load-test/
│   └── product-load-test.js
│
└── k8s/
    ├── namespace.yml
    ├── deployments.yml
    ├── services.yml
    ├── hpa.yml
    └── configmap.yml

PART 1 – Project foundation and infrastructure

4. Root Maven configuration

realtime-microservices/pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>realtime-microservices</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>

    <modules>
        <module>api-gateway</module>
        <module>product-service</module>
        <module>order-service</module>
        <module>inventory-service</module>
        <module>notification-service</module>
    </modules>

    <properties>
        <java.version>21</java.version>
        <spring-boot.version>3.4.5</spring-boot.version>
        <spring-cloud.version>2024.0.1</spring-cloud.version>
        <resilience4j.version>2.2.0</resilience4j.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>

            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-maven-plugin</artifactId>
                    <version>${spring-boot.version}</version>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>

</project>


5. Docker infrastructure

This starts PostgreSQL databases, Redis, Kafka, Prometheus and Grafana.

docker-compose.yml

yaml


services:

  product-db:
    image: postgres:16
    environment:
      POSTGRES_DB: product_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5433:5432"
    volumes:
      - product-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 10

  order-db:
    image: postgres:16
    environment:
      POSTGRES_DB: order_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5434:5432"
    volumes:
      - order-data:/var/lib/postgresql/data

  inventory-db:
    image: postgres:16
    environment:
      POSTGRES_DB: inventory_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5435:5432"
    volumes:
      - inventory-data:/var/lib/postgresql/data

  notification-db:
    image: postgres:16
    environment:
      POSTGRES_DB: notification_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5436:5432"
    volumes:
      - notification-data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"
    command: redis-server --maxmemory 256mb --maxmemory-policy allkeys-lru

  kafka:
    image: apache/kafka:3.9.0
    hostname: kafka
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0

  prometheus:
    image: prom/prometheus:v2.54.1
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro

  grafana:
    image: grafana/grafana:11.2.0
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin

volumes:
  product-data:
  order-data:
  inventory-data:
  notification-data:


monitoring/prometheus.yml

yaml


global:
  scrape_interval: 5s

scrape_configs:
  - job_name: product-service
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['product-service:8081']

  - job_name: order-service
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['order-service:8082']

  - job_name: inventory-service
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['inventory-service:8083']

  - job_name: notification-service
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['notification-service:8084']


The service hostnames above are intended for a shared Docker network when the applications are containerized. For local IDE execution, use localhost and the mapped database/Redis/Kafka ports.

PART 2 – Product Service

This service demonstrates:

- High-throughput REST APIs.
- Redis distributed caching.
- Database indexing.
- HikariCP tuning.
- Pagination.
- Optimized JPA queries.
- Async execution.
- Circuit breaker.
- API latency metrics.

6. Product Service pom.xml

product-service/pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.example</groupId>
        <artifactId>realtime-microservices</artifactId>
        <version>1.0.0</version>
    </parent>

    <artifactId>product-service</artifactId>

    <dependencies>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-redis</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-cache</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>

        <dependency>
            <groupId>org.postgresql</groupId>
            <artifactId>postgresql</artifactId>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-spring-boot3</artifactId>
            <version>${resilience4j.version}</version>
        </dependency>

        <dependency>
            <groupId>io.micrometer</groupId>
            <artifactId>micrometer-registry-prometheus</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>

        <dependency>
            <groupId>org.testcontainers</groupId>
            <artifactId>postgresql</artifactId>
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


7. Product application

ProductApplication.java

java


package com.example.product;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.scheduling.annotation.EnableAsync;

@SpringBootApplication
@EnableCaching
@EnableAsync
public class ProductApplication {

    public static void main(String[] args) {
        SpringApplication.run(ProductApplication.class, args);
    }
}


8. Product entity

entity/Product.java

java


package com.example.product.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.Instant;

@Entity
@Table(name = "products",
       indexes = {
           @Index(name = "idx_product_category",
                  columnList = "category"),
           @Index(name = "idx_product_name",
                  columnList = "name")
       })
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 150)
    private String name;

    @Column(nullable = false, length = 100)
    private String category;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal price;

    @Column(nullable = false)
    private Integer stock;

    @Version
    private Long version;

    private Instant createdAt;

    @PrePersist
    public void prePersist() {
        createdAt = Instant.now();
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public String getCategory() { return category; }
    public BigDecimal getPrice() { return price; }
    public Integer getStock() { return stock; }
    public Long getVersion() { return version; }
    public Instant getCreatedAt() { return createdAt; }

    public void setName(String name) {
        this.name = name;
    }

    public void setCategory(String category) {
        this.category = category;
    }

    public void setPrice(BigDecimal price) {
        this.price = price;
    }

    public void setStock(Integer stock) {
        this.stock = stock;
    }
}


@Version implements optimistic locking. It prevents two concurrent updates from silently overwriting each other.

9. DTO classes

dto/ProductRequest.java

java


package com.example.product.dto;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;

public record ProductRequest(
    @NotBlank
    @Size(max = 150)
    String name,

    @NotBlank
    @Size(max = 100)
    String category,

    @NotNull
    @DecimalMin("0.01")
    BigDecimal price,

    @NotNull
    @Min(0)
    Integer stock
) {}


dto/ProductResponse.java

java


package com.example.product.dto;

import java.math.BigDecimal;
import java.time.Instant;

public record ProductResponse(
    Long id,
    String name,
    String category,
    BigDecimal price,
    Integer stock,
    Instant createdAt
) {}


10. Product repository

repository/ProductRepository.java

java


package com.example.product.repository;

import com.example.product.entity.Product;
import org.springframework.data.jpa.repository.*;
import org.springframework.data.repository.query.Param;
import org.springframework.data.domain.*;

public interface ProductRepository
        extends JpaRepository<Product, Long> {

    Page<Product> findByCategory(
        String category,
        Pageable pageable
    );

    @Query("""
        SELECT p FROM Product p
        WHERE p.price BETWEEN :min AND :max
        """)
    Page<Product> findByPriceRange(
        @Param("min") java.math.BigDecimal min,
        @Param("max") java.math.BigDecimal max,
        Pageable pageable
    );

    @Modifying
    @Query("""
        UPDATE Product p
        SET p.stock = p.stock + :quantity
        WHERE p.id = :id
        """)
    int updateStock(
        @Param("id") Long id,
        @Param("quantity") int quantity
    );
}


11. Product exception

exception/ProductNotFoundException.java

java


package com.example.product.exception;

public class ProductNotFoundException
        extends RuntimeException {

    public ProductNotFoundException(Long id) {
        super("Product not found: " + id);
    }
}


exception/GlobalExceptionHandler.java

java


package com.example.product.exception;

import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.http.*;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ProductNotFoundException.class)
    public ResponseEntity<?> notFound(Exception ex) {
        return ResponseEntity.status(404).body(
            Map.of("error", ex.getMessage())
        );
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<?> validation(
            MethodArgumentNotValidException ex) {

        return ResponseEntity.badRequest().body(
            Map.of(
                "error", "Validation failed",
                "details", ex.getBindingResult()
                    .getFieldErrors()
                    .stream()
                    .map(e -> e.getField() + ": "
                        + e.getDefaultMessage())
                    .toList()
            )
        );
    }

    @ExceptionHandler(OptimisticLockingFailureException.class)
    public ResponseEntity<?> conflict(Exception ex) {
        return ResponseEntity.status(409).body(
            Map.of("error", "Concurrent modification. Retry.")
        );
    }
}


12. Redis configuration

config/CacheConfig.java

java


package com.example.product.config;

import org.springframework.cache.CacheManager;
import org.springframework.context.annotation.*;
import org.springframework.data.redis.cache.*;
import org.springframework.data.redis.connection.RedisConnectionFactory;

import java.time.Duration;

@Configuration
public class CacheConfig {

    @Bean
    public CacheManager cacheManager(
            RedisConnectionFactory factory) {

        RedisCacheConfiguration defaults =
            RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(5))
                .disableCachingNullValues();

        return RedisCacheManager.builder(factory)
            .cacheDefaults(defaults)
            .withCacheConfiguration(
                "products",
                defaults.entryTtl(Duration.ofMinutes(10))
            )
            .withCacheConfiguration(
                "productPages",
                defaults.entryTtl(Duration.ofMinutes(2))
            )
            .build();
    }
}


13. Async thread pool

config/AsyncConfig.java

java


package com.example.product.config;

import org.springframework.context.annotation.*;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

import java.util.concurrent.Executor;
import java.util.concurrent.ThreadPoolExecutor;

@Configuration
public class AsyncConfig {

    @Bean("productExecutor")
    public Executor productExecutor() {

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(30);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("product-worker-");

        executor.setRejectedExecutionHandler(
            new ThreadPoolExecutor.AbortPolicy()
        );

        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(30);

        executor.initialize();
        return executor;
    }
}


These values are starting points, not universal production settings. Tune them against CPU, downstream capacity, queue wait time and load-test results.

14. Product service

service/ProductService.java

java


package com.example.product.service;

import com.example.product.dto.*;
import com.example.product.entity.Product;
import com.example.product.exception.ProductNotFoundException;
import com.example.product.repository.ProductRepository;

import org.springframework.cache.annotation.*;
import org.springframework.data.domain.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    @Transactional
    @CacheEvict(
        value = {"products", "productPages"},
        allEntries = true
    )
    public ProductResponse create(ProductRequest request) {

        Product product = new Product();
        product.setName(request.name());
        product.setCategory(request.category());
        product.setPrice(request.price());
        product.setStock(request.stock());

        return toResponse(repository.save(product));
    }

    @Cacheable(value = "products", key = "#id")
    public ProductResponse getById(Long id) {

        Product product = repository.findById(id)
            .orElseThrow(() ->
                new ProductNotFoundException(id));

        return toResponse(product);
    }

    @Cacheable(
        value = "productPages",
        key = "#page + '-' + #size + '-' + #category"
    )
    public Page<ProductResponse> getAll(
            int page, int size, String category) {

        Pageable pageable = PageRequest.of(
            page,
            size,
            Sort.by("id").descending()
        );

        Page<Product> result =
            category == null || category.isBlank()
                ? repository.findAll(pageable)
                : repository.findByCategory(category, pageable);

        return result.map(this::toResponse);
    }

    @Transactional
    @CacheEvict(
        value = {"products", "productPages"},
        allEntries = true
    )
    public ProductResponse update(
            Long id, ProductRequest request) {

        Product product = repository.findById(id)
            .orElseThrow(() ->
                new ProductNotFoundException(id));

        product.setName(request.name());
        product.setCategory(request.category());
        product.setPrice(request.price());
        product.setStock(request.stock());

        return toResponse(repository.save(product));
    }

    @Transactional
    @CacheEvict(
        value = {"products", "productPages"},
        allEntries = true
    )
    public void delete(Long id) {

        if (!repository.existsById(id)) {
            throw new ProductNotFoundException(id);
        }

        repository.deleteById(id);
    }

    private ProductResponse toResponse(Product p) {
        return new ProductResponse(
            p.getId(),
            p.getName(),
            p.getCategory(),
            p.getPrice(),
            p.getStock(),
            p.getCreatedAt()
        );
    }
}


15. Product REST controller

controller/ProductController.java

java


package com.example.product.controller;

import com.example.product.dto.*;
import com.example.product.service.ProductService;

import jakarta.validation.Valid;
import org.springframework.data.domain.Page;
import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductService service;

    public ProductController(ProductService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<ProductResponse> create(
            @Valid @RequestBody ProductRequest request) {

        return ResponseEntity.status(HttpStatus.CREATED)
            .body(service.create(request));
    }

    @GetMapping("/{id}")
    public ProductResponse getById(@PathVariable Long id) {
        return service.getById(id);
    }

    @GetMapping
    public Page<ProductResponse> getAll(
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size,
            @RequestParam(required = false) String category) {

        if (page < 0 || size < 1 || size > 100) {
            throw new IllegalArgumentException(
                "Invalid pagination parameters"
            );
        }

        return service.getAll(page, size, category);
    }

    @PutMapping("/{id}")
    public ProductResponse update(
            @PathVariable Long id,
            @Valid @RequestBody ProductRequest request) {

        return service.update(id, request);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(
            @PathVariable Long id) {

        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}


16. Product service application configuration

product-service/src/main/resources/application.yml

yaml


server:
  port: 8081

spring:
  application:
    name: product-service

  datasource:
    url: ${DB_URL:jdbc:postgresql://localhost:5433/product_db}
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:postgres}

    hikari:
      pool-name: ProductPool
      minimum-idle: 5
      maximum-pool-size: 20
      connection-timeout: 3000
      validation-timeout: 1000
      idle-timeout: 600000
      max-lifetime: 1800000

  jpa:
    open-in-view: false
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        jdbc:
          batch_size: 50
        order_inserts: true
        order_updates: true

  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: 6379
      timeout: 2s

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus

  endpoint:
    health:
      probes:
        enabled: true

  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      percentiles:
        http.server.requests: 0.50,0.95,0.99

    tags:
      application: ${spring.application.name}

logging:
  level:
    root: INFO
    com.example.product: DEBUG
    org.hibernate.SQL: WARN


17. Product API testing

Start the infrastructure:

bash

docker compose up -d

Build the product service:

bash

mvn -pl product-service -am clean package

Run it:

bash

mvn -pl product-service spring-boot:run

Test the APIs:

Create product

http

POST http://localhost:8081/api/products
Content-Type: application/json

json

{
  "name": "Laptop",
  "category": "Electronics",
  "price": 75000,
  "stock": 100
}

Get product

http

GET http://localhost:8081/api/products/1

Get paginated products

http

GET http://localhost:8081/api/products?page=0&size=20

Filter by category

http

GET http://localhost:8081/api/products?category=Electronics

Update product

http

PUT http://localhost:8081/api/products/1

Delete product

http

DELETE http://localhost:8081/api/products/1

Prometheus metrics

http

GET http://localhost:8081/actuator/prometheus

18. Mapping the 56 questions to implementations

This is how the complete codebase will address your original question list.

Question numbers | Implementation
1–8 | Load balancing, caching, profiling, metrics, k6
9–16 | ExecutorService, bounded pools, locking, optimistic locking
17–24 | HikariCP, Hibernate, SQL indexes, batch processing
25–30 | Redis TTL, eviction, distributed cache, stampede protection
31–38 | OpenFeign/WebClient, Resilience4j, Saga
39–44 | Kafka idempotency, retry, DLQ, ordering, consumer lag
45–51 | Actuator, Prometheus, Grafana, tracing, profiling
52–56 | Docker, Kubernetes, HPA, probes, rolling deployments

19. Remaining code delivery

The following implementations are still required to complete the five-service repository. They are not included in the source above yet.

Implementation checklist

In progress

API Gateway

Routing, rate limiting, authentication, load balancing

Order Service

Order CRUD, Feign client, transaction management

Inventory Service

Pessimistic locking, optimistic locking, stock reservation

Kafka integration

Producer, consumer, retry topics, DLQ, idempotency

Saga pattern

Order, inventory and payment compensation

Resilience

Circuit breaker, retry, timeout, bulkhead

Performance

10K RPS load testing, p95/p99, profiling

Monitoring

Prometheus, Grafana dashboards, tracing

Testing

JUnit, Mockito, Testcontainers, concurrency tests

Deployment

Dockerfiles, Kubernetes, HPA, rolling updates

Important: The source above is the Product Service installment, not yet the complete five-service application. The root Maven build will become runnable after the remaining module directories and their POMs are added. Production deployment also requires externalized secrets, secured endpoints, and appropriately configured Kafka replication.

My recommended implementation order is:

1. API Gateway
2. Order Service
3. Inventory Service
4. Kafka event-driven communication
5. Saga distributed transaction
6. Resilience4j
7. Performance and concurrency testing
8. Prometheus, Grafana and tracing
9. Docker and Kubernetes
10. Complete integration testing

The final goal is one complete Maven multi-module repository that can be started using Docker Compose and tested end-to-end, rather than separate disconnected examples.
