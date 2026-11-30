Throughput in microservices means the number of requests or transactions a microservice can successfully process within a given period of time.

It is generally measured in:

- Requests Per Second (RPS).
- Transactions Per Second (TPS).
- Messages Per Second (for message-based services).

In simple words, throughput tells us how much work a microservice can handle in a given amount of time.

## 1. Real-world example

Suppose you have an Order Service in an e-commerce application.

- 1 second: 100 requests processed.
- 1 minute: 6,000 requests processed.
- 1 hour: 360,000 requests processed.

Order Service throughput

# 100 RPS

Requests successfully processed per second

Per minute

6,000 requests

Per hour

360,000 requests

## 2. How do you calculate throughput?

The basic formula is:

$$
\text{Throughput} =
\frac{\text{Total successful requests}}
{\text{Total time}}
$$

Example:

Suppose your microservice successfully processes 5,000 requests in 10 seconds.

$$
\text{Throughput} = \frac{5000}{10}
$$

500 RPSYour microservice throughput is 500 requests per second.

## 3. Throughput vs Latency

These are two important performance concepts in microservices.

| Feature | Throughput | Latency |
| --- | --- | --- |
| Meaning | Amount of work processed | Time taken to process one request |
| Measurement | Requests/second | Milliseconds |
| Example | 500 RPS | 200 ms |
| Goal | Increase processing capacity | Reduce response time |

For example:

- Throughput = 500 requests per second.
- Average latency = 200 milliseconds.

This means the service processes 500 requests per second, with an average response time of 200 milliseconds.

Note: Throughput and latency are related, but they are not the same. Higher throughput does not automatically mean lower latency.

## 4. How does scaling affect throughput?

Suppose your Order Service initially has 2 Pods.

| Number of Pods | Throughput |
| --- | --- |
| 2 Pods | 200 RPS |
| 5 Pods | 500 RPS |
| 10 Pods | 1,000 RPS |
| 20 Pods | 2,000 RPS |

Throughput vs number of Pods

Illustrative example assuming linear scaling.

Expand chart

| | Throughput |
| --- | --- |
| 2 Pods | 200 RPS |
| 5 Pods | 500 RPS |
| 10 Pods | 1K RPS |
| 20 Pods | 2K RPS |

This is an idealized example. In production, throughput may stop increasing because of:

- Database limitations.
- CPU limitations.
- Connection pool exhaustion.
- Network bottlenecks.
- External API rate limits.

## 5. How do you monitor throughput in production?

Common tools include:

- Prometheus: Collects application metrics.
- Grafana: Displays throughput and performance dashboards.
- Micrometer: Exposes Spring Boot application metrics.
- Apache JMeter: Performs load testing.
- Gatling: Tests application performance under load.

For Spring Boot Actuator, you can use:

text

```text
/actuator/metrics/http.server.requests
```

This metric provides HTTP request measurements, including request counts and timing information.

## 6. Interview scenario

Question: Your microservice handles 500 RPS with 200 ms latency. After scaling from 5 Pods to 20 Pods, throughput increases to 600 RPS, but latency increases to 2 seconds. What could be the reason?

Answer:

I would investigate:

1. Database connection pool exhaustion.
2. Database query latency.
3. CPU throttling.
4. Thread pool exhaustion.
5. Network bottlenecks.
6. Downstream service performance.

Adding more Pods might have increased concurrent requests, putting more pressure on shared dependencies.

I would use Prometheus, Grafana, and distributed tracing to identify the bottleneck.

## 7. Test your understanding

Question:

A microservice processes 12,000 successful requests in 60 seconds. What is its throughput?

a 200 RPS

100 RPS

500 RPS

1,000 RPS

 Check answer

Remember for interviews:

- Throughput = How much work the service processes.
- Latency = How much time a request takes.
- Scalability = How well the service handles increased workload.

These three concepts are closely related and frequently asked together in microservices interviews.

---

In microservices performance and monitoring, Saturation and Congestion are two important concepts. They help identify why an application becomes slow when traffic increases.

## 1. Saturation

Saturation means a system resource is reaching or has reached its maximum capacity.

In simple words, the resource is becoming overloaded.

Examples:

- CPU utilization reaches 100%.
- Memory is almost exhausted.
- Database connection pool is fully occupied.
- Thread pool has no available threads.
- Disk I/O reaches its maximum capacity.

Real-world example:

Suppose your Order Service has a database connection pool of 100 connections.

- 100 connections are available.
- All 100 connections are occupied.
- Another request arrives.
- The new request must wait for a connection.

This is an example of resource saturation.

How Kubernetes Connection Pooling Works

[techopsexamples.com](<https://www.techopsexamples.com/p/how-kubernetes-connection-pooling-works?utm_source=chatgpt.com>)

How to solve saturation:

- Increase resource capacity where appropriate.
- Optimize database queries.
- Tune connection pools.
- Scale application instances if the bottleneck is application capacity.
- Introduce caching.

## 2. Congestion

Congestion occurs when too many requests or workloads compete for limited resources, causing queues, waiting, and increased response times.

In simple words, traffic is arriving faster than the system can process it.

Example:

Suppose your Order Service can process 500 requests per second, but it receives 1,000 requests per second.

- 500 requests are processed.
- Remaining requests wait in a queue.
- Queue size increases.
- Response time increases.
- Eventually, requests may time out.

Limit Work for Reliable Servers (with examples in Go/gRPC) | by Evan Jones | Bluecore Engineering | Medium

[medium.com](<https://medium.com/bluecore-engineering/limit-work-for-reliable-servers-with-examples-in-go-grpc-72d2c83fb0f3?utm_source=chatgpt.com>)

How to solve congestion:

- Increase processing capacity.
- Implement load balancing.
- Introduce backpressure.
- Use message queues such as Kafka.
- Apply rate limiting.
- Reject excess traffic when necessary.

## 3. Difference between Saturation and Congestion

| Feature | Saturation | Congestion |
| --- | --- | --- |
| Meaning | Resource reaches capacity | Workload exceeds processing capacity |
| Focus | Resource utilization | Queueing and waiting |
| Example | CPU at 100% | Requests waiting in queue |
| Impact | Resource cannot handle more work efficiently | Increased latency and timeouts |
| Solution | Increase or optimize resources | Manage traffic and processing capacity |

## 4. Real-world microservices example

Imagine an e-commerce application during a big sale.

The Only System Design Interview Framework You Need in 2026 | by Suresh Kumar Ariya Gowder | Think in AI Agents | Mar, 2026 | Medium

[medium.com](<https://medium.com/system-design-mastery-series/the-only-system-design-interview-framework-you-need-in-2026-931639038930?utm_source=chatgpt.com>)

Suppose:

- Incoming traffic = 10,000 requests/second.
- Order Service capacity = 5,000 requests/second.
- Database connection pool = 100 connections.

What happens?

1. Traffic exceeds the processing capacity.
2. Requests start accumulating in queues. This is congestion.
3. Database connections become fully occupied. This is saturation.
4. Latency increases.
5. Some requests time out.

Both problems can occur together.

## 5. How do you monitor these problems?

| Metric | Tool |
| --- | --- |
| CPU utilization | Prometheus |
| Memory utilization | Prometheus |
| Database connections | HikariCP metrics |
| Queue size | Kafka / RabbitMQ metrics |
| Request latency | Grafana |
| Thread pool utilization | Micrometer |
| Request throughput | Prometheus |

## 6. Interview-ready answer

If an interviewer asks, "What is saturation and congestion in microservices?", you can answer:

" S aturation means a system resource, such as CPU, memory, database connections, or thread pools, is reaching its maximum capacity.

Congestion occurs when incoming requests exceed the system's processing capacity, causing requests to wait in queues and increasing latency.

For example, if an Order Service can process 500 requests per second but receives 1,000 requests per second, congestion occurs. If its database connection pool reaches its maximum number of connections, that resource is saturated.

I would monitor resource utilization, queue depth, throughput, and latency using Prometheus and Grafana."

## 7. Remember these five performance concepts

| Concept | Meaning |
| --- | --- |
| Throughput | How much work is processed |
| Latency | How long processing takes |
| Concurrency | How many requests are in progress |
| Saturation | How fully a resource is utilized |
| Congestion | Excess workload causing queues and delays |

Interview tip: These five concepts are closely related and are useful when troubleshooting production performance issues in microservices and Kubernetes.

---


Firoz Khan <mr.firozkhan1980@gmail.com>
Mon, Nov 9, 6:26 AM
to me

I think you mean Memory Congestion in microservices and Kubernetes.

Memory congestion happens when an application or service experiences memory pressure because its memory consumption approaches or exceeds the available memory capacity.

Let's understand with a practical example.

## 1. What is memory congestion?

Suppose your Spring Boot Order Service runs inside a Kubernetes Pod.

Its memory limit is 1 GB.

Initially:

- Application uses 300 MB.
- Traffic increases.
- Application starts processing more requests.
- Memory usage increases to 900 MB.
- The application has very little memory available.

This can cause:

- Garbage Collection (GC) activity to increase.
- Application response time to increase.
- OutOfMemoryError.
- Kubernetes OOMKilled events.

Optimal JVM Heap Sizing in Kubernetes: Why You Shouldn’t Set -Xmx to Full Pod Memory. | by Sahoo Rabindra | Medium

[medium.com](<https://medium.com/%40sahoo.rabindra/optimal-jvm-heap-sizing-in-kubernetes-why-you-shouldnt-set-xmx-to-full-pod-memory-2091d454def6?utm_source=chatgpt.com>)

## 2. Real-world example

Imagine your application processes 10,000 requests per second.

Each request creates temporary Java objects.

As traffic increases:

1. More objects are created.
2. Heap memory consumption increases.
3. Garbage Collector tries to free unused objects.
4. GC pauses may increase.
5. Requests become slower.
6. Eventually, the application may run out of memory.

This can lead to memory-related performance degradation.

## 3. Common causes of memory congestion

| Cause | Explanation |
| --- | --- |
| Memory leak | Objects are retained unnecessarily |
| Large objects | Application loads huge datasets |
| High concurrency | Many requests allocate objects simultaneously |
| Improper caching | Too much data stored in memory |
| Large JVM heap | Heap configuration leaves insufficient container memory |
| Inefficient GC | Excessive garbage collection activity |

## 4\. How to troubleshoot memory congestion?

For a Java Spring Boot microservice, I would check:

1\. Kubernetes memory usage

bash

```bash
kubectl top pods
```

2\. Check Pod details

bash

```bash
kubectl describe pod <pod-name>
```

Look for:

- OOMKilled.
- Memory limits.
- Restart count.

3\. Check JVM memory

Use Spring Boot Actuator metrics:

text

```text
/actuator/metrics/jvm.memory.used
/actuator/metrics/jvm.gc.pause
```

4\. Analyze heap dump

If memory keeps increasing, capture a heap dump and analyze it using:

- Eclipse MAT.
- VisualVM.
- Java Flight Recorder.

## 5. How to solve memory congestion?

- Identify and fix memory leaks.
- Optimize object creation.
- Avoid loading large datasets into memory.
- Use pagination.
- Tune JVM heap settings.
- Optimize caching.
- Configure appropriate Kubernetes memory requests and limits.
- Investigate GC performance.

Example Kubernetes configuration:

yaml

```yaml
resources:
  requests:
    memory: "512Mi"
  limits:
    memory: "1Gi"
```

For Java applications, ensure the JVM heap leaves sufficient memory for non-heap allocations, thread stacks, and other native memory.

## 6\. Difference between CPU and memory saturation

| CPU Saturation | Memory Saturation |
| --- | --- |
| CPU reaches maximum capacity | Memory approaches its limit |
| Requests wait for CPU processing | Allocation and GC pressure increase |
| CPU throttling may occur | OOMKilled may occur |
| Optimize CPU-intensive operations | Optimize memory usage and JVM configuration |

## 7\. Interview scenario

Question: Your Spring Boot microservice runs perfectly initially, but after 2 hours, memory usage reaches 95%, and Kubernetes restarts the Pod. How would you troubleshoot it?

Interview answer:

"I would first check whether the Pod is getting OOMKilled using `kubectl describe pod`.

Then I would monitor JVM heap usage, garbage collection activity, and memory metrics.

If memory continuously increases even after garbage collection, I would suspect a memory leak.

I would capture a heap dump and analyze it using Eclipse MAT or VisualVM to identify objects that are unnecessarily retained.

After identifying the root cause, I would fix the memory leak, optimize object creation, and review JVM heap and Kubernetes memory configurations."

Important interview conceptRemember these relationships:

- Memory saturation: Memory resource is nearly exhausted.
- Memory leak: Application unnecessarily retains memory.
- High GC activity: JVM frequently tries to reclaim memory.
- OOMKilled: Kubernetes terminates a container because it exceeded its memory limit.

One important point: Increasing the Pod memory limit may temporarily help, but it does not fix an actual memory leak.

---
Contention in microservices occurs when multiple threads, requests, or processes compete for the same limited resource at the same time.

In simple words, multiple requests want to use the same resource, but only a limited number can access it simultaneously.

## 1\. Real-world example

Suppose your Order Service has 20 Pods running in Kubernetes.

All 20 Pods access the same database.

Imagine:

- 20 Pods try to update the same order record.
- The database allows only one transaction at a time to modify that record.
- Other transactions must wait for the lock to be released.

This is called database lock contention.

PostgreSQL Tutorial: Maintaining and Tuning Large Tables - Redrock Postgres

[rockdata.net](<https://www.rockdata.net/tutorial/tune-large-tables/?utm_source=chatgpt.com>)

## 2\. Types of contention in microservices

### 1\. Database contention

Multiple requests try to access or update the same database records.

Example:

- Two users update the same account balance.
- One transaction acquires a lock.
- The other transaction waits.

Solution:

- Optimize SQL queries.
- Reduce transaction duration.
- Use appropriate indexes.
- Use optimistic locking where suitable.

### 2\. Memory contention

Multiple threads compete for access to shared memory or synchronized objects.

Example:

java

```java
public synchronized void updateOrder() {
    // Only one thread can execute
    // this synchronized method at a time
}
```

If many threads call this method, they wait for the same lock.

Solution:

- Reduce synchronization.
- Minimize shared mutable state.
- Use concurrent data structures where appropriate.

### 3\. CPU contention

Multiple processes or threads compete for limited CPU resources.

Example:

- Kubernetes node has 4 CPU cores.
- Many Pods require CPU simultaneously.
- Some processes wait for CPU scheduling.

Solution:

- Optimize CPU-intensive code.
- Configure appropriate CPU requests and limits.
- Add cluster capacity when necessary.

### 4\. Connection pool contention

Multiple requests compete for a limited number of database connections.

Example:

- HikariCP maximum pool size = 10.
- 50 requests arrive simultaneously.
- 10 requests get connections.
- Remaining 40 requests wait.

Solution:

- Tune connection pool size.
- Optimize database operations.
- Reduce unnecessary connections.
- Monitor connection acquisition time.

## 3\. Contention vs Saturation vs Congestion

These concepts are related but different.

| Concept | Meaning | Example |
| --- | --- | --- |
| Contention | Multiple operations compete for a shared resource | Two transactions need the same row lock |
| Saturation | Resource reaches its capacity | CPU utilization reaches 100% |
| Congestion | Work accumulates because processing cannot keep up | Requests build up in a queue |

## 4\. Practical Java Spring Boot example

Consider this code:

java

```java
public class AccountService {

    private int balance = 1000;

    public synchronized void withdraw(int amount) {
        balance = balance - amount;
    }
}
```

Here, `synchronized` ensures that only one thread executes the method at a time.

If 100 requests call `withdraw()` simultaneously, they compete for the same object lock.

This creates lock contention.

One way to reduce contention is to redesign the code to minimize shared mutable state or use appropriate concurrency mechanisms.

## 5\. How to identify contention in production?

| Type | What to monitor |
| --- | --- |
| Database | Lock waits, deadlocks |
| CPU | CPU utilization, thread scheduling |
| Memory | GC pauses, allocation pressure |
| Connection pool | Active, idle, and pending connections |
| Java threads | Blocked threads, lock waiting time |

Useful tools:

- Prometheus and Grafana.
- Java Flight Recorder (JFR).
- VisualVM.
- Eclipse MAT.
- Database performance monitoring.

## 6\. Interview-ready answer

If an interviewer asks, "What is contention in microservices?", you can say:

"Contention occurs when multiple threads, requests, or processes compete for the same shared resource, such as database connections, CPU, memory locks, or database records.

For example, if multiple requests try to update the same database row, they may compete for a database lock, causing lock contention and increasing response time.

I would identify the bottleneck using monitoring tools, reduce lock duration, optimize database queries, and minimize shared resource usage."

## 7\. Test your understanding

Scenario:

Your Spring Boot application has 100 concurrent requests, but the HikariCP connection pool has only 10 connections.

What is happening?

Memory leak

b Connection pool contention

Horizontal scaling

Load balancing

 Check answer

Remember: Contention is particularly important in Java multithreading, database transactions, connection pooling, and distributed systems interviews.

Throughput, Latency, and Concurrency are three important performance concepts in microservices. They help us understand how efficiently an application handles incoming traffic.

The main difference is:

- Throughput: How much work the application processes.
- Latency: How much time the application takes to process a request.
- Concurrency: How many requests the application handles at the same time.

Let's understand with a real-world example.

## 1. Throughput

Throughput is the number of requests successfully processed by a microservice within a specific period.

Example:

Suppose your Order Service processes:

- 100 requests in 1 second.
- 6,000 requests in 1 minute.
- 360,000 requests in 1 hour.

Its throughput is 100 RPS (Requests Per Second).

Formula:

$$
Throughput = \frac{Successful\ Requests}{Time}
$$

Example throughput

# 100 RPS

100 successfully processed requests per second

## 2. Latency

Latency is the time taken to process a request and return a response.

Example:

A user sends a request to fetch order details.

- Request sent at 10:00:00.000.
- Response received at 10:00:00.200.

Latency = 200 milliseconds.

Application performance measurement: response time vs latency vs duration.

[andrewpakhomov.com](<https://andrewpakhomov.com/posts/response-time-vs-latency-vs-processing-time-vs-duration/?utm_source=chatgpt.com>)

Common latency measurements:

- Average latency.
- P50 latency (median).
- P95 latency.
- P99 latency.

In production, P95 and P99 are particularly useful because averages can hide slow requests.

## 3. Concurrency

Concurrency means the number of requests being processed or in progress at the same time.

Example:

Suppose your Order Service receives 100 requests simultaneously.

- 20 requests are being processed.
- 30 requests are waiting for database responses.
- 50 requests are waiting for available processing capacity.

The system has 100 concurrent requests in progress or waiting.

4 Reasons and Benefits of Using Multithreading in Java? Why Threads?

[javarevisited.blogspot.com](<https://javarevisited.blogspot.com/2017/03/why-we-use-threads-in-java.html?utm_source=chatgpt.com>)

Concurrency is important because it determines how many simultaneous operations your application can manage.

## 4. Key differences

| Feature | Throughput | Latency | Concurrency |
| --- | --- | --- | --- |
| Meaning | Work processed | Time taken | Simultaneous requests |
| Measurement | RPS / TPS | Milliseconds | Active requests |
| Indicates | Processing capacity | Responsiveness | Parallel workload |
| Higher value | Generally desirable | Generally undesirable | Depends on capacity |
| Example | 1,000 RPS | 200 ms | 100 requests |

## 5. Real-world microservices example

Imagine an e-commerce application with an Order Service.

Suppose:

- Throughput = 500 requests/second.
- Average latency = 200 milliseconds.
- Average concurrency = 100 requests.

These three metrics are related through Little's Law:

$$
L = \lambda \times W
$$

Where:

- $L$ = Average concurrency (requests in the system).
- $\lambda$ = Throughput (requests per second).
- $W$ = Average time in the system (seconds).

Calculation:

$$
L = 500 \times 0.2
$$

$$
\boxed{L = 100}
$$

So, approximately 100 requests are in the system at any given time, assuming a stable system and consistent measurement boundaries.

## 6. What happens when traffic increases?

Suppose your application experiences increased traffic.

| Metric | Normal traffic | High traffic |
| --- | --- | --- |
| Throughput | 500 RPS | 1,000 RPS |
| Average latency | 200 ms | 800 ms |
| Concurrency | 100 | 800 |

This indicates that although throughput increased, latency also increased significantly.

Possible reasons:

- Database bottleneck.
- CPU saturation.
- Thread pool exhaustion.
- Connection pool limitations.
- Downstream service delays.

You might need to scale your Kubernetes Pods or optimize the bottleneck.

## 7. How do you monitor these metrics?

For a Spring Boot microservice:

| Metric | Monitoring tool |
| --- | --- |
| Throughput | Prometheus + Micrometer |
| Latency | Prometheus + Grafana |
| Concurrency | Application metrics |
| Distributed request latency | OpenTelemetry + Jaeger |
| Load testing | JMeter / Gatling |

## 8. Interview-ready answer

If the interviewer asks, "What is the difference between throughput, latency, and concurrency?", answer:

"Throughput is the number of requests a microservice successfully processes per second. Latency is the time taken to process an individual request and return a response. Concurrency is the number of requests being handled or in progress simultaneously.

For example, if an Order Service processes 500 requests per second, has an average latency of 200 milliseconds, and maintains 100 concurrent requests, these metrics help us understand its performance and capacity.

I use Prometheus and Grafana to monitor these metrics and identify performance bottlenecks."

## 9\. Test your interview knowledge

Quick interview quiz

1 of 3

Your service processes 1,000 requests per second. What does this represent?

Latency

Throughput

Concurrency

Previous Next

Interview tip: Remember Little's Law: `Concurrency = Throughput × Latency`. It is especially useful when discussing microservices performance and capacity planning.
