# Scenario-Based Interview Questions: Spring Boot, Kafka, Docker, Kubernetes, Design Patterns, Observability & Memory Management

Below is a practical collection of scenario-based interview questions for Java Backend Developers, Senior Java Developers, and Microservices Architects.

These questions focus on real-world production problems rather than theoretical definitions. They are particularly useful for interviews involving 5–12+ years of Java experience.

# 1. Spring Boot – Scenario-Based Questions

### Application architecture and performance

1. Your Spring Boot application is taking 10 seconds to respond to an API request, whereas it previously took 200 ms. How would you investigate and resolve the issue?

2. Your application receives 10,000 concurrent requests. How would you ensure that the application handles the load without running out of threads?

3. You have two REST APIs calling the same database. One API is fast, but the other is very slow. How would you troubleshoot?

4. Your Spring Boot application works perfectly in the local environment but fails after deployment. What would you investigate?

5. You have multiple implementations of the same interface. How would you inject the correct implementation dynamically using Spring?

6. Your application has circular dependencies between services. How would you resolve them without using `@Lazy` as a workaround?

7. You need to execute a task asynchronously without blocking the REST API response. How would you implement it?

8. Your application needs to call three downstream microservices. One service is slow, while the other two are fast. How would you handle this?

9. You have a REST API that should allow only 100 requests per minute per customer. How would you implement rate limiting?

10. How would you implement a global exception-handling mechanism across multiple REST controllers?

### Transactions and database

11. A method annotated with `@Transactional` is not rolling back even when an exception occurs. What could be the reason?

12. You have two database operations. The first succeeds, but the second fails. How would you ensure transaction consistency?

13. Your application is experiencing database connection pool exhaustion. How would you troubleshoot it?

14. Two users update the same customer record simultaneously. How would you prevent lost updates?

15. Your API is inserting duplicate records even though you have checked whether the record already exists. How would you solve this concurrency problem?

16. You need to execute a large batch operation involving one million records. How would you optimize it?

17. How would you implement optimistic locking and pessimistic locking in a Spring Boot application?

18. Your application has multiple databases, such as Oracle and PostgreSQL. How would you configure multiple data sources?

### Advanced Spring Boot questions

19. What happens internally when Spring Boot starts an application?

20. How does Spring's dependency injection work internally?

21. How would you implement a custom Spring Boot starter?

22. How would you implement caching using Redis and Spring Cache?

23. Your application needs configuration changes without restarting. How would you achieve this?

24. How would you implement graceful shutdown so that in-flight requests complete before the application stops?

# 2. Apache Kafka – Scenario-Based Questions

All things Kafka - DEV Community

Kafka Topics, Partitions & Replication Factor — A Beginner-Friendly Guide | by Rajat Gupta | Medium

ISR과 Replication에 대해서

Kafka is one of the most important areas for microservices interviews.

### Producer scenarios

1. Your producer sends a message to Kafka, but the consumer never receives it. How would you troubleshoot?

2. Your Kafka producer occasionally sends duplicate messages. How would you prevent duplicates?

3. Your application needs to publish messages in the correct order. How would you guarantee message ordering?

4. Your Kafka producer is experiencing high latency. What configurations would you investigate?

5. What happens if the Kafka broker goes down while the producer is publishing messages?

6. How would you handle message serialization failures?

7. Your application needs to publish 100,000 messages per second. How would you optimize the producer?

### Consumer scenarios

8. Your Kafka consumer is processing messages very slowly, and lag is continuously increasing. How would you troubleshoot?

9. A consumer processes a message successfully but crashes before committing the offset. What happens when it restarts?

10. Your consumer receives the same message multiple times. How would you make the consumer idempotent?

11. One Kafka partition is receiving significantly more messages than other partitions. How would you resolve this partition skew?

12. You have 10 partitions and 15 consumers in a single consumer group. What happens?

13. Your consumer takes 10 minutes to process a message, and Kafka triggers a rebalance. How would you handle this?

14. How would you implement retry logic for failed Kafka messages?

15. What is a Dead Letter Topic (DLT), and when would you use it?

16. A poison message continuously fails and blocks processing. How would you prevent this?

17. How would you implement manual acknowledgment in Spring Kafka?

### Kafka architecture and advanced scenarios

18. What is the difference between at-most-once, at-least-once, and exactly-once processing?

19. Your payment service updates a database and publishes an event to Kafka. The database transaction succeeds, but Kafka publishing fails. How would you solve this?

20. How would you implement the Transactional Outbox Pattern?

21. What happens when a Kafka leader partition goes down?

22. How do replication factor and `min.insync.replicas` affect message durability?

23. How would you handle Kafka consumer lag in production?

24. How would you migrate from one Kafka cluster to another without losing messages?

25. How would you implement event-driven communication between Order, Payment, and Inventory microservices?

Important interview scenario:

An order is placed successfully, but the payment service is unavailable. What happens next?

Expected discussion:

- Order service publishes an OrderCreated event.
- Payment service processes the event asynchronously.
- Failed processing triggers retry.
- After configured retries, the event goes to a DLT or another recovery workflow.
- Order status remains pending until payment is confirmed.
- Idempotency prevents duplicate payment processing.
- A Saga or compensating transaction handles business failure.

# 3. Docker – Scenario-Based Questions

Understanding Docker Image Layers: Optimizing Build Performance - DEV Community

Optimizing Docker Image Size for Java Applications: Multi-Stage Builds & JLink Explained - DEV Community

Webエンジニアなら知っておきたい！Dockerコンテナを支える技術 〜ネットワーク・リソース・ファイルシステムから見る仕組み〜 - Fenrir Engineers

Developing Java Applications with Docker | by Vikas Taank | Medium

Docker Network — Part-1. What is Docker network | by Rashmika Nethsarani | Medium

Docker Introduction — Techologies for Advanced Programming

Docker Compose Networking Deep Dive — Docker Kubernetes Lab 0.1 documentation

Optimizing Docker Images for Spring Boot Apps with Multi-Stage Builds | by Aymen FARHANI | Medium

1. Your Spring Boot application works locally but fails inside a Docker container. How would you debug it?

2. Your Docker image size is 1.5 GB. How would you reduce it?

3. Your application requires Java 17, but the Docker container has Java 11. How would you resolve this?

4. Your container keeps restarting after deployment. How would you investigate?

5. Your application container cannot connect to another container. What could be wrong?

6. How would you pass environment-specific configurations into a Docker container?

7. How would you manage database passwords and API credentials securely in Docker?

8. What is the difference between `CMD` and `ENTRYPOINT`?

9. What happens when a Docker container exits?

10. How would you persist application data when a container is deleted?

11. How would you implement a multi-stage Docker build for a Spring Boot application?

12. Your application is consuming too much memory inside Docker. How would you investigate?

13. How would you implement Docker health checks?

14. What is the difference between Docker image, container, volume, and network?

15. How would you ensure that a Docker container runs as a non-root user?

# 4. Kubernetes – Scenario-Based Questions

Kubernetes — Actual Working Flow. Kubernetes Basics — Part 1 | by Pranav Bakare | Mar, 2026 | Medium

Running Rails on a Kubernetes Cluster: Part 2 - Honeybadger Developer Blog

Manage scale-to-zero scenarios with Karpenter and Serverless | Containers

Kubernetes Architecture and Components with Diagram

Overview of Kubernetes GPU Scheduling, Device Plugin, CDI, NFD, and GPU Operator | by Rifewang | Medium

A Complete Guide to Production-Grade Kubernetes Autoscaling | by Md Toriqul Islam | Medium

Horizontal Pod Autoscaler (HPA) in Kubernetes | by Bhargav Shah | Medium

Do You Know… How does the Web Request Arrive at Your Kubernetes Pod? | by Rohit Dixit | Javarevisited | Medium

### Pods and deployments

1. Your Kubernetes pod is continuously restarting. How would you troubleshoot?

2. Your pod status is `CrashLoopBackOff`. What are the possible reasons?

3. Your pod is in `Pending` state for a long time. How would you investigate?

4. Your application is running inside a pod, but the API is not accessible externally. What would you check?

5. Your application works when accessed through a pod IP but fails through a Kubernetes Service. How would you debug it?

6. What is the difference between Deployment, StatefulSet, and DaemonSet?

7. How would you deploy a new application version without downtime?

8. How would you roll back a failed deployment?

### Resource management and scaling

9. Your pod is getting killed with `OOMKilled`. How would you investigate and resolve it?

10. Your application CPU utilization suddenly increases from 20% to 95%. How would you troubleshoot?

11. Your application has CPU and memory requests and limits. What happens when the application exceeds these limits?

12. How would you configure Horizontal Pod Autoscaler (HPA)?

13. Your application has 3 replicas, but all incoming requests are going to one pod. How would you troubleshoot?

14. How would you perform graceful shutdown in Kubernetes?

15. How would you implement readiness, liveness, and startup probes?

### Production scenarios

16. During deployment, some users receive HTTP 503 errors. What could be the reason?

17. One Kubernetes node goes down. What happens to the pods running on that node?

18. How would you securely manage application secrets in Kubernetes?

19. How would you troubleshoot DNS resolution failures between microservices?

20. How would you implement rolling updates and blue-green deployments?

21. How would you configure resource quotas and limit ranges?

22. Your application is experiencing intermittent latency after scaling from 3 pods to 15 pods. How would you investigate?

# 5. Design Patterns – Real-World Scenarios

This section is particularly important for senior developer interviews.

Strategia / Strategy

1. Strategy Pattern

You have different payment methods: Credit Card, UPI, Net Banking, and Wallet. How would you design the application so that adding a new payment method does not require modifying existing business logic?

Développons en Java - Les motifs de conception (design patterns)

2. Factory Pattern

Your application supports multiple notification channels such as Email, SMS, and WhatsApp. How would you create the appropriate notification service dynamically?

1\. Design Pattern — Singleton. 🧾 Singleton Pattern — Table of… | by Aditya Harendra Mall | Medium

3. Singleton Pattern

You need a shared configuration manager throughout the application. How would you implement it safely in a multithreaded environment? Why is Spring's singleton scope different from a JVM-wide singleton?

The Observer Pattern in Java

4. Observer Pattern

When an order is placed, multiple services need to receive notifications. How would you implement this using Observer Pattern and Kafka?

Builder Design Pattern - Ajit Singh

5. Builder Pattern

You have a complex Customer object with 20 fields, of which only some are mandatory. How would you create immutable objects cleanly?

Decorator – albertprofe wiki

6. Decorator Pattern

You need to add logging, security, caching, and auditing around an existing service without modifying its implementation. How would you design it?

### More advanced design pattern scenarios

7. Circuit Breaker: Your Payment service is frequently unavailable. How would you prevent cascading failures?

8. Retry Pattern: Your downstream service occasionally returns HTTP 503. How would you implement retry with exponential backoff?

9. Saga Pattern: An order workflow involves Order, Payment, and Inventory services. Payment succeeds, but inventory reservation fails. How would you maintain business consistency?

10. Outbox Pattern: Your application needs to save data in a database and publish an event reliably. How would you solve the dual-write problem?

11. CQRS Pattern: Your application has millions of read requests but relatively fewer write requests. How would you separate read and write operations?

12. Repository Pattern: How would you isolate business logic from database implementation?

13. Adapter Pattern: Your application integrates with multiple third-party payment gateways having different APIs. How would you provide a common interface?

14. Template Method Pattern: Multiple services follow the same processing steps, but some steps differ. How would you avoid code duplication?

15. Chain of Responsibility: An API request must pass through validation, authentication, authorization, and business validation. How would you design the processing pipeline?

# 6. Observability – Logging, Metrics and Distributed Tracing

Demystifying Observability with OpenTelemetry and SigNoz | by Dilip Kumar | Mar, 2026 | Medium

[dilipkumar.medium.com](<https://dilipkumar.medium.com/demystifying-observability-with-opentelemetry-and-signoz-41f8032bb242?utm_source=chatgpt.com>)

### Logging scenarios

1. Your application is deployed across 20 Kubernetes pods. How would you collect logs centrally?

2. A customer reports a failed transaction, but you cannot identify which microservice caused the issue. How would you investigate?

3. How would you implement correlation IDs across multiple microservices?

4. Your application logs contain sensitive customer information. How would you prevent this?

5. How would you differentiate between DEBUG, INFO, WARN, and ERROR logs in production?

### Metrics scenarios

6. Your API response time suddenly increases. Which metrics would you monitor?

7. Your JVM heap usage increases continuously. How would you identify the cause?

8. Your Kafka consumer lag is increasing. Which metrics would you monitor?

9. How would you monitor CPU, memory, thread count, and GC activity?

10. How would you configure alerts when an API's error rate exceeds 5%?

### Distributed tracing scenarios

11. Your request passes through API Gateway, Order Service, Payment Service, and Inventory Service. How would you identify which service causes latency?

12. What is distributed tracing, and how does OpenTelemetry help?

13. What is the difference between logs, metrics, and traces?

14. How would you propagate trace IDs between REST APIs and Kafka messages?

15. Your application has a high number of distributed traces, increasing storage costs. How would you optimize trace sampling?

### Tools you should know

| Area | Tools |
| --- | --- |
| Application metrics | Micrometer, Prometheus |
| Dashboards | Grafana |
| Logging | ELK, EFK, Loki |
| Distributed tracing | OpenTelemetry, Jaeger, Tempo |
| JVM monitoring | JConsole, VisualVM, JFR |
| Spring monitoring | Spring Boot Actuator |

# 7. Java Memory Management – Scenario-Based Questions

Understanding JVM Memory architecture and guidelines and tools for troubleshooting | by Code Wiz | Javarevisited | Medium

[medium.com](<https://medium.com/javarevisited/understanding-jvm-memory-architecture-and-guidelines-and-tools-for-troubleshooting-f8b33d28d393?utm_source=chatgpt.com>)

This is a very important section for senior Java interviews.

### Heap and Garbage Collection

1. Your Spring Boot application runs successfully for a few hours, but eventually crashes with `OutOfMemoryError: Java heap space`. How would you investigate?
2. Your application memory usage continuously increases even when the traffic is low. How would you identify a memory leak?
3. Your application has frequent Full GC events, and API response time increases. How would you troubleshoot?
4. Your application has 8 GB heap memory, but only 2 GB is actively used. Why might the process still consume significant memory?
5. What happens when an object becomes eligible for garbage collection?
6. What is the difference between Young GC and Full GC?
7. What is the difference between G1 GC, ZGC, and Parallel GC?
8. What is the difference between heap memory and stack memory?
9. Your application throws `OutOfMemoryError: Metaspace`. What could be the reason?
10. Your application throws `OutOfMemoryError: unable to create native thread`. How would you troubleshoot it?

### Advanced memory scenarios

11. You have a static `HashMap` that continuously stores customer information. What memory-related problem could occur?
12. Your application uses `ThreadLocal` variables in a thread pool. Can they cause memory leaks? Explain.
13. You are loading a 5 GB file into memory using `Files.readAllBytes()`. What problem could occur, and how would you redesign it?
14. Your application creates millions of temporary objects inside a loop. How would you analyze the GC impact?
15. How would you analyze a heap dump?
16. What is the difference between a memory leak and high memory utilization?
17. How can an unclosed database connection or stream cause resource problems?
18. What happens if you create too many threads in a Java application?
19. How would you investigate memory consumption inside a Docker container?
20. Your Kubernetes pod is getting `OOMKilled`, but JVM heap utilization is only 60%. What could be the reason?

### Important JVM troubleshooting commands

bash

```bash
# Check JVM process
jps -l

# Check heap configuration
jcmd <pid> VM.flags

# Check heap utilization
jstat -gcutil <pid> 1000

# Generate heap dump
jcmd <pid> GC.heap_dump /tmp/heapdump.hprof

# Generate thread dump
jcmd <pid> Thread.print

# Native memory tracking
jcmd <pid> VM.native_memory summary
```

Useful tools:

- Eclipse MAT – Memory leak analysis.
- VisualVM – Heap and thread monitoring.
- JFR – Java Flight Recorder.
- JConsole – JVM monitoring.
- GC logs – Garbage collection analysis.

# 8. Combined Real-World Production Scenarios

These questions combine multiple technologies and are particularly useful for senior-level interviews.

## Scenario 1: E-commerce order processing

Chaos Testing Event-Driven Microservices System | Nilesh Chandgude posted on the topic | LinkedIn

[linkedin.com](<https://www.linkedin.com/posts/nileshchandgude_springboot-kafka-microservices-activity-7421032219047206912-v6ss?utm_source=chatgpt.com>)

You are designing an e-commerce platform.

When a customer places an order:

- Order Service creates the order.
- Payment Service processes the payment.
- Inventory Service reserves products.
- Notification Service sends confirmation.

Interview questions:

1. How would you design the overall architecture?
2. How would services communicate with each other?
3. What happens if Payment Service is unavailable?
4. What happens if payment succeeds but Inventory Service fails?
5. How would you prevent duplicate order processing?
6. How would you implement retries and DLT?
7. How would you maintain transaction consistency?
8. How would you monitor the complete order lifecycle?
9. How would you scale the system during a festival sale?
10. How would you troubleshoot increased Kafka consumer lag?

## Scenario 2: Production performance degradation

Your Spring Boot microservice is deployed on Kubernetes.

Suddenly:

- API response time increases from 200 ms to 5 seconds.
- CPU utilization reaches 90%.
- Memory utilization increases continuously.
- Kafka consumer lag increases.
- Database connections are exhausted.

Interview questions:

1. What would you investigate first?
2. How would you identify whether the issue is CPU-bound or I/O-bound?
3. How would you analyze thread dumps?
4. How would you analyze heap dumps?
5. How would you identify database connection leaks?
6. How would you check Kafka consumer processing?
7. Would increasing pod replicas solve the problem?
8. How would you use Prometheus and Grafana?
9. How would you identify the root cause using distributed tracing?
10. What permanent corrective actions would you take?

## Scenario 3: High traffic during a sale

Your application normally receives 1,000 requests per second, but during a festival sale, traffic increases to 50,000 requests per second.

Interview questions:

1. How would you scale Spring Boot microservices?
2. How would you configure Kubernetes HPA?
3. How would you optimize Kafka partitions and consumers?
4. How would you handle database bottlenecks?
5. How would you implement Redis caching?
6. How would you prevent duplicate payment requests?
7. How would you implement rate limiting?
8. How would you prevent cascading failures?
9. How would you monitor system health?
10. How would you design graceful degradation?

## Scenario 4: Memory leak in production

A Java microservice runs normally after deployment but crashes after 12 hours.

- Heap usage keeps increasing.
- Full GC happens frequently.
- CPU utilization increases.
- Kubernetes restarts the pod.

Interview questions:

1. How would you identify the memory leak?
2. How would you capture a heap dump?
3. How would you analyze retained objects?
4. How would you identify static collection memory leaks?
5. How would you investigate ThreadLocal memory leaks?
6. How would you distinguish JVM heap usage from native memory usage?
7. How would you correlate GC logs with API response time?
8. What immediate mitigation would you apply?
9. What permanent fix would you implement?
10. How would you prevent this issue from recurring?

# 9. Most Important Questions to Prepare First

If you have limited preparation time, prioritize these 20 questions.

| Priority | Topic | Question |
| --- | --- | --- |
| 1 | Spring Boot | Why does `@Transactional` sometimes fail? |
| 2 | Spring Boot | How do you handle concurrent requests? |
| 3 | Spring Boot | How do you implement graceful shutdown? |
| 4 | Kafka | How do you prevent duplicate message processing? |
| 5 | Kafka | How do you handle consumer lag? |
| 6 | Kafka | How do you implement retry and DLT? |
| 7 | Kafka | Explain the Outbox Pattern. |
| 8 | Docker | How do you reduce Docker image size? |
| 9 | Kubernetes | How do you troubleshoot CrashLoopBackOff? |
| 10 | Kubernetes | How do you resolve OOMKilled? |
| 11 | Kubernetes | Explain readiness vs liveness probes. |
| 12 | Design Patterns | Explain Strategy Pattern with a payment example. |
| 13 | Design Patterns | Explain Saga Pattern with an order example. |
| 14 | Design Patterns | Explain Circuit Breaker Pattern. |
| 15 | Observability | How do you trace a request across microservices? |
| 16 | Observability | How do you monitor Kafka consumer lag? |
| 17 | Memory | How do you investigate Java memory leaks? |
| 18 | Memory | Explain heap vs stack vs metaspace. |
| 19 | Memory | Why can Kubernetes kill a pod even when JVM heap is not full? |
| 20 | Architecture | Design a scalable e-commerce application. |

# 10\. Suggested Interview Preparation Roadmap

## 4-week preparation plan

1. Week 1 – Spring Boot + Java
   - Spring internals and transactions
   - Multithreading and concurrency
   - REST API performance
   - Java 8+ features
   - JVM fundamentals
2. Week 2 – Kafka + Design Patterns
   - Partitions, offsets, consumer groups
   - Retry, DLT, idempotency
   - Outbox and Saga patterns
   - Strategy, Factory, Observer
   - Circuit Breaker
3. Week 3 – Docker + Kubernetes
   - Dockerfile optimization
   - Container networking
   - Kubernetes deployments
   - HPA and resource limits
   - Probes and troubleshooting
4. Week 4 – Observability + Production Scenarios
   - Prometheus and Grafana
   - ELK and OpenTelemetry
   - Heap dumps and thread dumps
   - GC tuning
   - End-to-end system design

## What I recommend preparing next

Rather than only memorizing questions, prepare answers using this interview structure:

1. Problem understanding – What exactly is happening?
2. Root cause analysis – What could cause the problem?
3. Technical solution – Which Java/Spring/Kafka/Kubernetes feature would you use?
4. Implementation – Explain the actual code or configuration.
5. Production considerations – Monitoring, scalability, failures, and recovery.

I can also develop a complete 200-question Senior Java Developer interview preparation set with detailed answers, real-world examples, Spring Boot code snippets, Kafka configurations, Kubernetes YAML, architecture diagrams, and production troubleshooting approaches, organized topic by topic.
