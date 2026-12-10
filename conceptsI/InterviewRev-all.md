
Log in

Quarkus is a modern, open-source Java framework designed to build fast, lightweight, cloud-native applications, especially for Kubernetes and serverless environments.

Beyond Java
 
Our Cloud Native Journey to Red Hat OpenShift Using Quarkus | IBM
 
Developing serverless Applications with Quarkus | Niklas Heidloff

 
1. Why use Quarkus?
Key features:

Fast startup: Applications start quickly.

Low memory usage: Optimized for containers.

Developer productivity: Live coding and hot reload.

GraalVM native image: Compile Java applications into native executables.

Kubernetes support: Built-in Kubernetes and container integrations.

Microservices: Excellent for REST APIs and distributed applications.

2. Quarkus vs Spring Boot
Feature

Quarkus

Spring Boot

Startup time

Very fast

Generally slower

Memory usage

Low

Generally higher

Native compilation

Excellent

Supported

Developer experience

Live coding

DevTools

Ecosystem

Growing

Very mature

Cloud-native

Designed for it

Well supported

3. Basic Quarkus REST API
Example using Java:


java
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;

@Path("/hello")
public class GreetingResource {

    @GET
    @Produces(MediaType.TEXT_PLAIN)
    public String hello() {
        return "Hello from Quarkus!";
    }
}
Run the application:


bash
./mvnw quarkus:dev
Access:


text
http://localhost:8080/hello
4. Important Quarkus extensions
REST: quarkus-rest

Hibernate ORM: quarkus-hibernate-orm

Panache: quarkus-hibernate-orm-panache

PostgreSQL: quarkus-jdbc-postgresql

Security: quarkus-elytron-security

Kafka: quarkus-messaging-kafka

Kubernetes: quarkus-kubernetes

5. What would you like to learn?
Choose your Quarkus learning path


Complete Quarkus tutorial

Quarkus vs Spring Boot

Microservices with Quarkus

Quarkus with Hibernate and PostgreSQL

Quarkus REST APIs

Quarkus security and JWT

Quarkus with Kafka

Quarkus interview questions
Your experience level


Beginner

Intermediate

Advanced


Spring Boot Microservices – Real-Time Scenario-Based Interview Questions
Below are practical, production-oriented interview questions commonly encountered in Java Backend Developer, Senior Java Developer, and Microservices Architect interviews.

These questions focus on real-world problems, troubleshooting, system design, Java, Spring Boot, Kafka, databases, security, and distributed systems.

1. Microservices architecture scenarios
Q1. One microservice is down. How will you handle it?
Scenario: You have an e-commerce application with:

User Service

Product Service

Order Service

Payment Service

Notification Service

When a customer places an order, the Payment Service is unavailable.

Interview question: How will you ensure that the entire application doesn't fail?

Expected answer:

Implement Circuit Breaker using Resilience4j.

Configure retry with exponential backoff for transient failures.

Use timeouts to prevent thread blocking.

Implement fallback responses where appropriate.

Use Kafka for asynchronous communication when immediate processing isn't required.

Maintain order status as PAYMENT_PENDING or PAYMENT_FAILED.

Q2. How do you handle communication between microservices?
Scenario: Order Service needs customer information from User Service and product information from Product Service.

Questions:

Would you use REST API or Kafka?

How do you handle timeout?

What happens if User Service is unavailable?

How do you avoid multiple service calls?

Expected answer:

REST

Kafka

Synchronous

Asynchronous

Immediate response

Event-based

HTTP communication

Message-based

Service dependency

Loosely coupled

Use OpenFeign or WebClient for REST communication and Kafka for event-driven communication.

Q3. How do you maintain data consistency across microservices?
Scenario: Order Service saves an order successfully, but Payment Service fails.

Expected answer:

Use the Saga design pattern.

Maintain transaction states.

Implement compensating transactions.

Use Outbox Pattern to reliably publish events.

Avoid distributed database transactions wherever possible.

Example:


text

Order Created
     |
     v
Payment Processing
     |
     +---- Success ---> Order Confirmed
     |
     +---- Failure ---> Order Cancelled
                       |
                       v
                 Inventory Restored
Q4. How do you prevent duplicate order creation?
Scenario: Customer clicks the Place Order button twice because the first request takes too long.

Expected answer:

Implement an idempotency key.

Store the request key in the database.

Add a unique constraint.

Return the existing order response for duplicate requests.

Q5. How do you handle millions of requests?
Expected answer:

Load balancing.

Horizontal scaling.

Kubernetes replicas.

Redis caching.

Kafka asynchronous processing.

Database indexing and query optimization.

API Gateway.

Rate limiting.

2. Spring Boot and REST API scenarios
No.

Interview question

6

Your REST API takes 10 seconds to respond. How will you troubleshoot?

7

How do you handle global exceptions across microservices?

8

How do you implement pagination for millions of records?

9

How do you secure REST APIs using JWT?

10

How do you handle API versioning without breaking existing clients?

11

How do you prevent duplicate API requests?

12

How do you handle file uploads of large size?

13

How do you implement request validation?

14

How do you handle backward compatibility?

15

How do you implement rate limiting?

Example: Global exception handling


java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<String> handleException(
            RuntimeException ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ex.getMessage());
    }
}
3. Kafka real-time scenarios
These are particularly important for microservices interviews.

Q16. What happens if a Kafka consumer goes down?
Scenario: Order Service publishes 10,000 messages. Payment Service consumes them, but suddenly the consumer crashes.

Expected answer:

Kafka retains messages based on retention configuration.

Unprocessed messages can be consumed after restart.

Consumer offsets determine progress.

Configure appropriate offset commits.

Implement idempotent message processing.

Q17. How do you avoid duplicate Kafka message processing?
Use:

Idempotent consumers.

Unique event IDs.

Database constraints.

Transactional processing where appropriate.

Carefully designed offset commit strategy.

Q18. What happens if Kafka processes messages out of order?
Scenario: Order Created, Payment Completed, and Order Cancelled events arrive in an unexpected order.

Expected answer:

Use the same message key for related events.

Kafka guarantees ordering within a partition.

Include event timestamps or sequence numbers.

Validate the current business state before processing events.

Q19. What is a Dead Letter Queue?
Scenario: A consumer repeatedly fails to process a particular message.

Expected answer:

Configure retry handling.

After the retry policy is exhausted, route the message to a Dead Letter Topic.

Log the failure.

Monitor the DLQ.

Replay messages after correcting the issue.

Q20. How do you ensure no data loss between database updates and Kafka publishing?
Expected answer: Use the Transactional Outbox Pattern.

4. Database and performance scenarios
No.

Scenario-based question

21

Database CPU suddenly reaches 100%. How do you investigate?

22

How do you handle database connection pool exhaustion?

23

How do you optimize a slow SQL query?

24

How do you prevent concurrent updates to the same record?

25

What is optimistic locking vs pessimistic locking?

26

How do you handle database deadlocks?

27

How do you migrate database schemas without downtime?

28

How do you handle millions of records using Spring Batch?

29

How do you implement Redis caching?

30

How do you prevent stale cache data?

5. Resilience4j and fault tolerance
Q31. Explain Circuit Breaker with a real-time example.
Suppose Payment Service is taking 30 seconds to respond.

Circuit Breaker has three states:

CLOSED

Requests flow normally.

Failure threshold reached

OPEN

Requests are rejected or fallback is returned.

Wait duration expires

HALF-OPEN

Limited test requests are allowed.

If successful, it closes. If failures continue, it opens again.

Q32. What is the difference between Retry, Circuit Breaker, and Rate Limiter?
Retry: Attempts a failed operation again.

Circuit Breaker: Prevents calls to an unhealthy dependency.

Rate Limiter: Controls the number of requests allowed in a time period.

Bulkhead: Isolates resources to prevent one failure from affecting everything.

TimeLimiter: Limits how long an operation can take.

6. Security scenarios
33. How do you implement OAuth2 and JWT authentication?

34. How do you validate JWT tokens across multiple microservices?

35. How do you handle token expiration?

36. How do you implement role-based access control?

37. How do you secure communication between microservices?

38. Where do you store database passwords and API secrets?

39. How do you prevent SQL injection?

40. How do you implement API Gateway authentication?

7. Production troubleshooting scenarios
These are especially important for experienced candidates.

No.

Production problem

What interviewer expects

41

Application suddenly crashes

Logs, heap dump, thread dump

42

Memory usage continuously increases

Memory leak, GC analysis

43

API works locally but fails in production

Environment, network, configuration

44

One microservice is slow

Distributed tracing

45

Kafka consumer lag increases

Throughput, partitions, consumer capacity

46

Database connections exhausted

HikariCP, connection leaks

47

Application restarts frequently

Kubernetes events, probes, resource limits

48

Multiple services return inconsistent data

Eventual consistency, Saga

49

Requests fail intermittently

Network, timeout, retry, circuit breaker

50

Deployment causes downtime

Rolling deployment, readiness probes

8. Most important end-to-end system design scenario
Design an e-commerce application using Spring Boot microservices.
GPT Image 2 vs Nano Banana Pro: 10 Fields Tested
 
Requirements:

Customer places an order.

Inventory must be reserved.

Payment must be processed.

Order status must be updated.

Notification must be sent.

System should handle failures.

Expected architecture:


text
             Client
                |
                v
           API Gateway
                |
       -------------------
       |        |        |
     User    Product   Order
    Service  Service  Service
                         |
                         v
                       Kafka
                         |
                 ----------------
                 |              |
             Inventory       Payment
              Service        Service
                 |              |
                 ----------------
                         |
                    Notification
                      Service
Follow-up interview questions:

What if payment succeeds but Order Service crashes?

What if inventory is unavailable?

What if Kafka sends the same event twice?

How do you roll back an order?

How do you maintain transaction consistency?

How do you monitor all microservices?

How do you scale the Payment Service independently?

How do you deploy without downtime?

9. Test your interview preparation
Let's try an actual interview-style question.

Scenario-based interview test

Question 1 / 5
Your Order Service successfully saves an order in the database. However, while publishing the OrderCreated event to Kafka, the Kafka broker becomes unavailable.

What is the best approach to prevent data inconsistency?


A. Use the Transactional Outbox Pattern

B. Increase the REST API timeout

C. Restart Order Service

D. Use Thread.sleep()
My recommendation
For a Java/Spring Boot microservices interview, prioritize these topics:

Kafka and event-driven architecture.

Saga and distributed transactions.

Resilience4j.

Spring Security and JWT.

Database optimization and concurrency.

Docker and Kubernetes.

Production debugging and monitoring.

System design.

I can also conduct a 50-question Senior Java Developer mock interview, one real-world scenario at a time, with your answer evaluated and an ideal interview answer explained.



Great! Let's start your Senior Java Developer – Spring Boot Microservices Mock Interview.

I'll act as the interviewer and ask one real-time scenario-based question at a time.

Mock interview – Question 1 of 50
Beginner–Intermediate
Microservices + Kafka
Scenario: Order Service and Kafka failure
You are working on an e-commerce application with Spring Boot microservices.

When a customer places an order:

Order Service saves order details in PostgreSQL.

Order Service publishes an OrderCreated event to Kafka.

Payment Service consumes the event.

Payment Service processes the payment.

Production issue:

The order is successfully saved in PostgreSQL, but Kafka is down when Order Service tries to publish the event.

As a result:

Order is saved in the database.

Kafka event is not published.

Payment Service never receives the order event.

Customer's order remains stuck in pending status.

Interview questions
How will you solve this problem?

How will you ensure that no order event is lost?

Which design pattern would you use?

How will you handle duplicate Kafka messages?

Your answer

Answer as if you are explaining to a technical interviewer. You can use Java, Spring Boot, Kafka, or database concepts.

In my application, I will...
How I'll evaluate you:

Technical correctness

Real-time implementation knowledge

Spring Boot coding knowledge

Architecture and problem-solving

Communication during interviews

I'll rate each answer out of 10 and explain how to give a strong senior-level interview response.

Don't worry about giving a perfect answer. Try answering independently first!



Let's begin! I'll be your technical interviewer.

Question 1 of 50 – Kafka + Spring Boot
Real-time production scenario
You are working on an e-commerce application using Spring Boot microservices.

Scenario:

Order Service saves order details into PostgreSQL.

Order Service publishes an OrderCreated event to Kafka.

Payment Service consumes the event and processes payment.

Suddenly, Kafka becomes unavailable after the order is successfully saved in PostgreSQL.

Problem: The order is saved, but the Kafka event is lost. Payment Service never receives the event.

Interviewer asks:
How would you solve this problem?

How would you guarantee that the event is eventually published?

Which design pattern would you implement?

How would you prevent duplicate event processing?

Your turn
Explain your approach as if you are in a real technical interview.

You can answer in simple English. I'll evaluate it out of 10, correct your mistakes, and provide the ideal answer with practical Spring Boot code.

What is your answer?



Understood. You want a list of 50 real-time, scenario-based Spring Boot Microservices interview questions, not an interactive interview.

50 Senior Java Developer – Spring Boot Microservices Questions
1. Microservices architecture
Your Order Service is working, but Payment Service is down. How will you handle order processing?

Two microservices need to communicate with each other. When would you choose REST API over Kafka?

Your application has 20 microservices. How will you manage service-to-service communication?

One microservice is taking 30 seconds to respond. How will you prevent cascading failures?

How do you maintain data consistency when multiple microservices update different databases?

How would you migrate a monolithic Spring Boot application into microservices?

How do you implement service discovery using Eureka?

What happens if Eureka Server becomes unavailable?

How do you implement an API Gateway?

How do you handle centralized configuration across multiple microservices?

2. Kafka and event-driven architecture
Kafka is down when Order Service publishes an event. How do you prevent event loss?

A Kafka consumer processes the same message twice. How do you prevent duplicate processing?

Your Kafka consumer is slower than the producer. How do you handle consumer lag?

How do you maintain message ordering in Kafka?

What happens if a Kafka consumer crashes before committing the offset?

How do you implement retry mechanisms for failed Kafka messages?

What is a Dead Letter Topic, and when would you use it?

How do you implement Kafka message processing with database transactions?

What happens when you increase Kafka partitions?

How do you implement the Transactional Outbox Pattern using Spring Boot?

3. Spring Boot and REST APIs
Your REST API takes 15 seconds to respond. How will you identify the bottleneck?

How do you implement global exception handling across REST APIs?

How do you handle millions of records using pagination?

Two users update the same employee record simultaneously. How do you prevent data inconsistency?

How do you implement API versioning without affecting existing consumers?

How do you prevent duplicate requests from clients?

How do you implement request validation across multiple APIs?

How do you handle file uploads involving large files?

How do you implement asynchronous processing in Spring Boot?

How do you handle API timeout between two microservices?

4. Database and Hibernate
Your database CPU utilization suddenly reaches 100%. How will you troubleshoot?

Your application is getting a database connection pool exhaustion error. How do you resolve it?

How do you prevent N+1 query problems in Hibernate?

What is the difference between optimistic locking and pessimistic locking? Give a real-time example.

How do you handle database deadlocks?

How do you optimize a query that takes 20 seconds?

How do you implement Redis caching in Spring Boot?

Your Redis cache contains stale data. How will you solve it?

How do you migrate database schema without application downtime?

How do you process millions of records using Spring Batch?

5. Security, resilience and production issues
How do you implement JWT authentication across multiple microservices?

How do you implement role-based authorization using Spring Security?

How do you handle JWT expiration during an active user session?

Payment Service is failing continuously. How do you implement Circuit Breaker using Resilience4j?

What is the difference between Retry, Circuit Breaker, Rate Limiter and Bulkhead?

Your application suddenly throws OutOfMemoryError in production. How will you troubleshoot?

Your Spring Boot application restarts frequently in Kubernetes. How will you investigate?

How do you implement distributed tracing using Micrometer Tracing and Zipkin?

How do you deploy microservices without downtime?

Your application works perfectly in the local environment but fails in production. How will you debug it?

Important: Top 10 questions to prepare first
Priority

Topics

1

Saga Pattern

2

Transactional Outbox

3

Kafka consumer duplicate messages

4

Circuit Breaker

5

JWT authentication

6

Database connection pool

7

Redis caching

8

Distributed tracing

9

API Gateway and Eureka

10

Production troubleshooting

Interview preparation tip: For every question, prepare three things:

Real-time scenario and problem.

Technical solution and architecture.

Spring Boot implementation with code.

This will help you answer at a Senior Java Developer level rather than just giving theoretical definitions.



Complete Spring Boot Microservices Interview Preparation – Senior Java Developer
This is a comprehensive interview preparation guide covering real-time scenarios, architecture, design patterns, performance optimization, observability, JVM memory management, security, error handling, Kafka, databases, deployment, and production troubleshooting.

It is designed around the type of questions asked for Senior Java Developer, Technical Lead, and Backend Microservices Developer positions.

The focus is on:

What happens in real production applications?

Why do we use a particular design pattern?

How do we solve failures?

How do we implement solutions using Spring Boot?

What follow-up questions can an interviewer ask?

1. Microservices architecture and fundamentals
Important concepts
Monolithic vs Microservices architecture

Service decomposition

Domain-Driven Design (DDD)

Bounded Context

Database per service

API Gateway

Service Discovery

Load Balancing

Centralized Configuration

Synchronous vs Asynchronous communication

Event-driven architecture

Distributed systems

Eventual consistency

Fault tolerance

Scenario-based interview questions
Your application has 100 modules in a monolithic architecture. How would you break it into microservices?

How do you identify service boundaries?

How do you avoid creating too many microservices?

How do you handle communication between 20 microservices?

One microservice becomes unavailable. How do you prevent the entire application from failing?

How do you maintain data consistency when each service has its own database?

How do you manage API changes when multiple services depend on the same API?

How do you implement service discovery?

What happens if the service registry goes down?

How do you handle distributed transactions?

Important architectural patterns
Pattern

Purpose

API Gateway

Single entry point for clients

Database per Service

Independent data ownership

Backend for Frontend

Client-specific API composition

Service Discovery

Find service instances dynamically

Strangler Fig

Gradual monolith migration

Sidecar

Supporting functionality alongside services

Ambassador

Proxy for external communication

Event-Driven Architecture

Asynchronous service communication

CQRS

Separate read and write models

Event Sourcing

Store state changes as events

2. Microservices design patterns
This is one of the most important interview sections.

2.1 Saga Pattern
Scenario: Order Service creates an order, Inventory Service reserves stock, and Payment Service processes payment.

If payment fails, the reserved inventory must be released.

text

Order Created
     |
     v
Inventory Reserved
     |
     v
Payment Processing
     |
     +---- Success ---> Order Confirmed
     |
     +---- Failure ---> Refund / Cancel Payment
                              |
                              v
                       Release Inventory
Interview questions:

What is Saga Pattern?

What is the difference between choreography and orchestration?

How do you implement compensating transactions?

What happens if compensation itself fails?

How do you prevent duplicate Saga execution?

2.2 Circuit Breaker Pattern
Scenario: Payment Service is continuously failing.

Questions:

What is Circuit Breaker?

Explain CLOSED, OPEN and HALF-OPEN states.

How do you configure Resilience4j?

What is the difference between Circuit Breaker and Retry?

How do you configure fallback methods?

How do you avoid retry storms?

2.3 Retry Pattern
Questions:

When should you retry an API call?

What is exponential backoff?

Why should we avoid retrying non-idempotent operations blindly?

How do you configure maximum retry attempts?

How do you handle retries when the downstream service is unavailable?

2.4 Bulkhead Pattern
Scenario: Notification Service receives thousands of requests and consumes all available threads.

Questions:

What is Bulkhead?

How does thread-pool isolation work?

How does it prevent cascading failures?

How do you configure Resilience4j Bulkhead?

2.5 Other important patterns
Pattern

Real-world use

Outbox Pattern

Reliable database-to-Kafka publishing

CQRS

Separate read/write operations

Event Sourcing

Maintain historical state changes

Strangler Fig

Migrate legacy applications

Ambassador

External service proxy

Anti-Corruption Layer

Protect domain from external models

Cache-Aside

Redis caching

Leader Election

Coordinate distributed workers

Idempotency

Prevent duplicate operations

Rate Limiting

Protect APIs

Token Bucket

Control request rate

Leaky Bucket

Smooth request traffic

Dead Letter Queue

Store failed messages

3. Microservices communication
3.1 Synchronous communication
Technologies:

RestTemplate (legacy applications)

OpenFeign

WebClient

RestClient (modern Spring applications)

gRPC

Interview questions:

What is the difference between RestTemplate, WebClient and OpenFeign?

When would you use WebClient instead of Feign?

How do you configure connection timeout and read timeout?

How do you handle downstream service failures?

How do you propagate authentication tokens between services?

How do you avoid multiple REST calls to different services?

How do you implement request correlation IDs?

What happens when an API call times out but the downstream service has already processed the request?

3.2 Asynchronous communication
Technologies:

Apache Kafka

RabbitMQ

Spring Cloud Stream

Message queues

Event-driven architecture

Interview questions:

What is the difference between Kafka and RabbitMQ?

When should you choose synchronous vs asynchronous communication?

How do you ensure message delivery?

How do you handle duplicate messages?

How do you maintain event ordering?

How do you handle poison messages?

What is at-most-once, at-least-once and effectively-once processing?

How do you implement event versioning?

How do you handle consumer lag?

How do you replay historical events?

4. Performance optimization
Very important for senior-level interviews
Performance optimization is about identifying bottlenecks instead of randomly increasing server resources.

4.1 API performance
Real-time scenarios:

An API takes 10 seconds to return a response. How do you investigate?

One endpoint receives 10,000 requests per second. How do you optimize it?

Your REST API response size is 50 MB. How do you optimize it?

Multiple downstream APIs are called sequentially. How do you improve response time?

How do you implement asynchronous processing?

How do you reduce unnecessary object creation?

How do you implement pagination and sorting efficiently?

How do you optimize JSON serialization and deserialization?

How do you identify slow endpoints?

How do you perform load testing?

4.2 Database performance
Questions:

How do you optimize slow SQL queries?

How do database indexes improve performance?

What is the difference between clustered and non-clustered indexes?

What is the N+1 query problem in Hibernate?

How do you use lazy loading and eager loading?

How do you configure HikariCP connection pooling?

What causes connection pool exhaustion?

How do you optimize batch inserts?

How do you handle database locking?

How do you handle millions of database records?

4.3 Caching strategies
redis-visual-diagrams-explained-briefly.pptx
 
Important caching patterns:

Pattern

Explanation

Cache Aside

Application loads data into cache

Read Through

Cache loads missing data

Write Through

Update cache and database synchronously

Write Behind

Cache updates database asynchronously

Refresh Ahead

Refresh before expiration

Interview questions:

How do you implement Redis caching in Spring Boot?

What is cache eviction?

What is cache invalidation?

How do you prevent cache stampede?

What is cache penetration?

What is cache avalanche?

How do you handle stale cache data?

How do you configure TTL?

What happens if Redis goes down?

How do you decide what should be cached?

4.4 Thread and concurrency performance
What happens when all Tomcat threads are occupied?

How do you configure Tomcat maximum threads?

What is the difference between platform threads and virtual threads?

How do you handle thread starvation?

What is deadlock?

How do you identify thread contention?

What is the difference between synchronized and ReentrantLock?

How do CompletableFuture and parallel processing improve performance?

How do you configure a custom ExecutorService?

When should you avoid asynchronous processing?

5. Observability and monitoring
Observability is essential in distributed systems because a request may travel through multiple microservices.

There are three primary pillars:

Logs

What happened?

Metrics

How much / how often?

Traces

Where did it happen?

5.1 Logging
Technologies:

SLF4J

Logback

Log4j2

ELK Stack

EFK Stack

Fluent Bit

Interview questions:

How do you implement centralized logging?

What is structured JSON logging?

What is the difference between INFO, DEBUG, WARN and ERROR?

How do you trace one request across multiple services?

How do you implement correlation IDs?

How do you avoid logging sensitive information?

How do you investigate intermittent production errors?

How do you configure log rotation?

Example:

java
private static final Logger log =
        LoggerFactory.getLogger(OrderService.class);

public void createOrder() {
    log.info("Creating new order");
    try {
        // Business logic
    } catch (Exception ex) {
        log.error("Order creation failed", ex);
        throw ex;
    }
}
5.2 Metrics and monitoring
Technologies:

Spring Boot Actuator

Micrometer

Prometheus

Grafana

Interview questions:

What is Spring Boot Actuator?

How do you expose health endpoints?

What is Micrometer?

How do you integrate Prometheus with Spring Boot?

How do you create Grafana dashboards?

What is the difference between counter, gauge and timer?

How do you monitor JVM memory?

How do you monitor database connection pools?

How do you monitor Kafka consumer lag?

How do you create alerts for API failures?

Important metrics:

Metric

What it tells you

Request rate

Incoming traffic

Error rate

Failed requests

Latency p95/p99

Slow requests

CPU usage

Processor consumption

Heap usage

Java heap consumption

GC pause

Garbage collection impact

Thread count

Thread utilization

DB pool active

Active connections

Kafka lag

Consumer backlog

5.3 Distributed tracing
Technologies:

Micrometer Tracing

OpenTelemetry

Zipkin

Jaeger

Tempo

Interview questions:

What is distributed tracing?

What are Trace ID and Span ID?

How do you trace requests across 10 microservices?

How do you identify which service causes latency?

What is trace propagation?

How do you integrate OpenTelemetry?

What is sampling?

What is the difference between logging and tracing?

Example flow:

text

Client
  |
  v
API Gateway
  |
  v
Order Service ---- Span 1
  |
  v
Inventory Service - Span 2
  |
  v
Payment Service --- Span 3
  |
  v
Notification ------ Span 4

All spans belong to one Trace ID.
6. JVM memory management and garbage collection
Frequently asked in experienced Java interviews
This section is particularly important when an interviewer asks about production memory issues.

6.1 JVM memory areas
Understanding JVM Memory architecture and guidelines and tools for troubleshooting | by Code Wiz | Javarevisited | Medium
 
Memory area

Purpose

Heap

Stores objects

Young Generation

New object allocation

Eden Space

Initial object allocation

Survivor Space

Objects surviving young GC

Old Generation

Long-lived objects

Metaspace

Class metadata

Java Stack

Method frames and local variables

Code Cache

JIT compiled code

Direct Memory

Off-heap buffers

Interview questions:

Explain JVM memory architecture.

What is the difference between Stack and Heap?

What is Metaspace?

What happens when Heap memory is full?

What is OutOfMemoryError?

What is StackOverflowError?

What causes memory leaks in Java?

How do you identify memory leaks?

What is object retention?

What is the difference between strong, weak and soft references?

6.2 Garbage collection
Important collectors:

Serial GC

Parallel GC

G1 GC

ZGC

Shenandoah GC

Interview questions:

What is garbage collection?

What is Minor GC and Major/Old GC?

What is Full GC?

What is Stop-The-World?

How does G1 GC work?

When would you consider ZGC?

How do you analyze GC logs?

How do you reduce long GC pauses?

What happens when an object is no longer referenced?

How do you choose JVM heap size?

6.3 Production memory troubleshooting scenarios
Scenario

Investigation

Heap usage continuously increases

Heap dump analysis

Full GC happens repeatedly

GC logs

Application throws OOM

Heap dump and allocation profiling

Thread count increases

Thread dump

Native memory increases

Native Memory Tracking

Direct buffer OOM

Direct buffer usage

Metaspace increases

Classloader and class metadata

CPU reaches 100%

Thread dump and profiler

Useful commands:

bash
jcmd <pid> GC.heap_info

jcmd <pid> GC.class_histogram

jcmd <pid> Thread.print

jcmd <pid> GC.heap_dump heap.hprof

jstat -gcutil <pid> 1000
Tools:

Eclipse MAT

VisualVM

Java Flight Recorder

Java Mission Control

async-profiler

6.4 Real-time memory interview questions
Your Spring Boot application runs for three days and suddenly crashes with OutOfMemoryError. How will you investigate?

Your application uses 80% heap even with low traffic. What could be the reason?

Why can static collections cause memory leaks?

How can ThreadLocal cause memory leaks in thread pools?

How do you investigate memory leaks caused by Hibernate?

How do you handle large file processing without loading the entire file into memory?

Why can unbounded queues create memory issues?

How do you identify objects retained unexpectedly?

How do you distinguish heap memory problems from native memory problems?

How do you tune JVM memory in Kubernetes?

7. Security in microservices
Security should be implemented at the API Gateway and service level, with clear authentication and authorization boundaries.

7.1 Authentication and authorization
Technologies:

Spring Security

OAuth 2.0

OpenID Connect

JWT

Keycloak

Identity providers

Interview questions:

How do you implement JWT authentication in Spring Boot?

What is the difference between authentication and authorization?

How do you validate JWT in multiple microservices?

What happens when JWT expires?

What is the refresh token?

How do you implement role-based authorization?

What is method-level security?

What is OAuth2 Client Credentials Flow?

What is OpenID Connect?

How do you implement single sign-on?

7.2 Advanced security scenarios
How do you secure service-to-service communication?

How do you prevent token leakage?

How do you manage secrets and database credentials?

What is mTLS?

How do you prevent SQL injection?

How do you prevent CSRF?

How do you configure CORS?

How do you implement rate limiting against abusive clients?

How do you secure Kafka communication?

How do you rotate signing keys without downtime?

7.3 Important security practices
Never store passwords in plain text.

Use BCrypt or Argon2 for password hashing.

Keep secrets outside source code.

Use HTTPS.

Validate authorization at the resource level.

Avoid exposing internal exception details.

Apply least-privilege access.

Secure actuator endpoints.

Use short-lived access tokens where appropriate.

Audit sensitive operations.

8. Error handling and exception management
Critical production interview topic
Error handling is one of the most important aspects of a production-ready Spring Boot microservice.

8.1 Exception handling in Spring Boot
Important concepts:

@ControllerAdvice

@RestControllerAdvice

@ExceptionHandler

Custom exceptions

ResponseEntity

ProblemDetail

Validation exceptions

Business exceptions

Global exception handling

Interview questions:

How do you implement global exception handling?

What is the difference between @ControllerAdvice and @RestControllerAdvice?

How do you handle validation exceptions?

How do you create custom business exceptions?

How do you return a standard error response?

How do you handle exceptions in asynchronous methods?

How do you handle exceptions in CompletableFuture?

How do you propagate errors between microservices?

How do you avoid exposing internal stack traces?

How do you distinguish business exceptions from technical exceptions?

Example: Standard error response
java
public record ApiError(
    int status,
    String message,
    String errorCode,
    String path,
    LocalDateTime timestamp
) {}
Global exception handler
java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiError> handleNotFound(
            ResourceNotFoundException ex,
            HttpServletRequest request) {

        ApiError error = new ApiError(
            404,
            ex.getMessage(),
            "RESOURCE_NOT_FOUND",
            request.getRequestURI(),
            LocalDateTime.now()
        );

        return ResponseEntity.status(404).body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleGeneral(
            Exception ex,
            HttpServletRequest request) {

        ApiError error = new ApiError(
            500,
            "Internal server error",
            "INTERNAL_ERROR",
            request.getRequestURI(),
            LocalDateTime.now()
        );

        return ResponseEntity.internalServerError().body(error);
    }
}
8.2 HTTP status codes
Status

Meaning

Example

200

OK

Successful GET

201

Created

Order created

204

No Content

Successful deletion

400

Bad Request

Invalid input

401

Unauthorized

Missing/invalid authentication

403

Forbidden

Insufficient permissions

404

Not Found

Order not found

409

Conflict

Duplicate order

422

Unprocessable Content

Business validation failure

429

Too Many Requests

Rate limit exceeded

500

Internal Server Error

Unexpected application error

502

Bad Gateway

Invalid downstream response

503

Service Unavailable

Dependency unavailable

504

Gateway Timeout

Downstream timeout

8.3 Distributed error-handling scenarios
Payment Service returns HTTP 500. Should Order Service retry?

Payment Service returns HTTP 400. Should you retry?

Downstream service returns HTTP 504. How do you recover?

How do you propagate trace IDs in error responses?

How do you handle partial failures?

How do you implement fallback responses?

How do you prevent exception loops between microservices?

How do you handle errors in Kafka consumers?

How do you handle failed scheduled jobs?

How do you distinguish retryable and non-retryable exceptions?

Important senior-level concept: Never retry every exception. Retry transient failures selectively, and make sure repeated requests are safe through idempotency.

9. Database management and distributed transactions
9.1 Database architecture
Topics:

Database per service

Database normalization

Database denormalization

Read replicas

Sharding

Partitioning

Replication

Connection pooling

Optimistic locking

Pessimistic locking

Questions:

Why should each microservice own its database?

How do you query data across multiple microservices?

How do you handle cross-service joins?

How do you maintain consistency across databases?

What is eventual consistency?

How do you implement read replicas?

How do you handle database schema migrations?

How do you prevent concurrent update problems?

What is database sharding?

How do you handle database failover?

9.2 Spring Data JPA and Hibernate
What is the difference between save() and saveAndFlush()?

What is the Persistence Context?

What is the first-level cache?

What is the second-level cache?

What is dirty checking?

What is the difference between persist(), merge() and flush()?

What is the N+1 problem?

How do you use EntityGraph?

How do you implement batch processing?

How do you handle lazy initialization exceptions?

9.3 Transaction management
How does @Transactional work internally?

What are transaction propagation types?

What is transaction isolation?

Why does @Transactional sometimes not work during self-invocation?

What is rollback-only?

Does Spring roll back transactions for checked exceptions by default?

What happens when an exception is caught inside a transactional method?

How do you handle long-running transactions?

How do you implement optimistic locking using @Version?

How do you manage distributed transactions without two-phase commit?

10. Spring Boot internals and advanced concepts
This section is useful for interviews that go beyond basic REST API development.

10.1 Spring Core
What is Dependency Injection?

What is Inversion of Control?

How does the Spring IoC container work?

What is BeanFactory vs ApplicationContext?

What are bean scopes?

How does @Autowired work internally?

What is constructor injection vs field injection?

How does Spring resolve circular dependencies?

What is the bean lifecycle?

What are BeanPostProcessors?

10.2 Spring Boot internals
How does Spring Boot auto-configuration work?

What is @SpringBootApplication?

What is the purpose of spring.factories in older Spring Boot versions?

How does AutoConfiguration.imports work in modern Spring Boot?

What is conditional bean creation?

How do Spring Boot profiles work?

How does externalized configuration work?

What is the difference between @Value and @ConfigurationProperties?

How do you implement a custom Spring Boot starter?

How do you debug application startup failures?

10.3 Spring AOP and proxies
What is Aspect-Oriented Programming?

What are Spring proxies?

What is the difference between JDK dynamic proxy and CGLIB?

How does @Transactional use AOP?

Why does self-invocation bypass transactional behavior?

What is a pointcut?

What is an advice?

How do you implement custom logging aspects?

11. API Gateway and service discovery
Technologies:

Spring Cloud Gateway

Eureka

Consul

Kubernetes Service Discovery

Interview questions:

What is an API Gateway?

How do you implement routing in Spring Cloud Gateway?

How do you implement authentication at the gateway?

How do you configure rate limiting?

What is the difference between Gateway and Load Balancer?

What is Eureka Server?

What happens when Eureka Server is unavailable?

How does service registration work?

What is client-side load balancing?

How do you implement fallback at the gateway?

Example routing configuration:

yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://ORDER-SERVICE
          predicates:
            - Path=/api/orders/**
12. Configuration management
Topics:

Spring Cloud Config

Environment variables

Profiles

Kubernetes ConfigMaps

Kubernetes Secrets

Vault

Dynamic configuration refresh

Interview questions:

How do you manage different configurations for DEV, QA and PROD?

How do you avoid hardcoding database credentials?

What happens if the Config Server becomes unavailable?

How do you refresh configuration without restarting services?

How do you manage secrets securely?

How do you handle configuration versioning?

How do you prevent sensitive information from appearing in logs?

How do you handle configuration differences across Kubernetes environments?

13. Docker, Kubernetes and deployment
[Kubernetes] 마이크로서비스 배포 (1) : 개요 및 리소스 구성 : Deployment & Service
 
13.1 Docker
What is Docker?

What is a Docker image vs container?

How do you create a Dockerfile for Spring Boot?

What is a multi-stage Docker build?

How do you reduce Docker image size?

How do you configure environment variables?

How do you persist data using Docker volumes?

How do you debug a container that exits immediately?

Example Dockerfile:

dockerfile
FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/app.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
13.2 Kubernetes
What is a Pod?

What is a Deployment?

What is a Service?

What is Ingress?

What is ConfigMap?

What is Secret?

What is Horizontal Pod Autoscaler?

What is the difference between readiness and liveness probes?

How do you handle rolling deployments?

How do you scale a microservice independently?

13.3 Production deployment scenarios
Your new deployment causes 500 errors. How do you roll back?

One pod is repeatedly restarting. How do you investigate?

How do you avoid downtime during deployment?

How do you handle database schema compatibility during deployment?

How do you implement blue-green deployment?

What is canary deployment?

How do you handle graceful shutdown?

How do you configure JVM memory inside Kubernetes containers?

How do you monitor pod CPU and memory?

What happens when a pod gets OOMKilled?

14. Testing microservices
Topics:

JUnit 5

Mockito

Spring Boot Test

MockMvc

WebTestClient

Testcontainers

WireMock

Pact

Embedded Kafka

Interview questions:

What is unit testing vs integration testing?

How do you mock dependencies using Mockito?

What is @SpringBootTest?

What is the difference between MockMvc and WebTestClient?

How do you test REST APIs?

How do you test Kafka consumers?

How do you test database integration?

What is Testcontainers?

What is contract testing?

How do you test communication between microservices?

How do you simulate downstream service failure?

How do you test Circuit Breaker behavior?

How do you perform load testing?

What is the difference between smoke, sanity and regression testing?

How do you test distributed transactions and Saga compensation?

15. CI/CD and DevOps
Technologies:

Jenkins

GitHub Actions

GitLab CI/CD

Maven

SonarQube

Nexus

Artifactory

Helm

Argo CD

Interview questions:

Explain your end-to-end CI/CD pipeline.

How do you build and deploy Spring Boot microservices automatically?

How do you integrate SonarQube?

How do you handle failed deployments?

How do you manage multiple application versions?

How do you implement automated testing in CI/CD?

How do you scan Docker images for vulnerabilities?

How do you implement rollback?

What is Infrastructure as Code?

What is GitOps?

16. Advanced production troubleshooting
These scenarios are particularly valuable for senior and lead developer interviews.

No.

Production scenario

Investigation area

1

API response time suddenly increases

Latency, traces, DB

2

Application CPU reaches 100%

Thread dump, profiler

3

Application crashes with OOM

Heap dump, GC

4

Kafka consumer lag increases

Partitions, throughput

5

Database pool exhaustion

HikariCP

6

Multiple duplicate orders created

Idempotency

7

Payment processed twice

Transaction safety

8

Redis becomes unavailable

Cache fallback

9

One service causes cascading failures

Circuit Breaker

10

Application restarts frequently

Kubernetes events

11

API works locally but not in production

Environment configuration

12

Intermittent 504 errors

Network and timeouts

13

High GC pause time

JVM tuning

14

Slow Hibernate queries

SQL optimization

15

Missing Kafka events

Outbox and offset handling

16

Inconsistent order status

Saga and event ordering

17

High thread count

Thread pool management

18

JWT works in one service but not another

Token validation

19

Logs cannot identify a failing request

Correlation and trace IDs

20

Deployment creates temporary downtime

Readiness and rolling updates

17. Real-time microservices system design questions
These are end-to-end architecture questions where interviewers expect you to explain components, communication, databases, patterns, failure handling and scaling.

Design an e-commerce application using Spring Boot microservices.

Design a payment processing system.

Design an online banking application.

Design an employee management application.

Design a food delivery application like Swiggy.

Design an online ticket booking system.

Design an inventory management system.

Design a notification system using Kafka.

Design a real-time order tracking system.

Design a high-volume transaction processing application.

Design a distributed logging platform.

Design a URL shortening service.

Design a centralized authentication system.

Design a banking transaction reconciliation system.

Design a system supporting millions of concurrent users.

For every system design question, prepare:

Architecture diagram.

Microservice responsibilities.

Database design.

REST API design.

Kafka event design.

Design patterns.

Security.

Caching.

Error handling.

Monitoring.

Scaling and deployment.

18. Important Java coding questions for microservices
No.

Coding question

1

Find duplicate elements using Java Streams

2

Find the second-highest salary using Streams

3

Group employees by department

4

Convert List into Map

5

Find frequency of characters

6

Implement LRU Cache

7

Implement thread-safe Singleton

8

Implement Producer-Consumer

9

Implement CompletableFuture

10

Implement custom exception handling

11

Implement REST API with pagination

12

Implement global exception handler

13

Implement JWT authentication

14

Implement Redis caching

15

Implement Kafka producer and consumer

16

Implement retry using Resilience4j

17

Implement Circuit Breaker

18

Implement idempotency

19

Implement transactional outbox

20

Implement optimistic locking

19. Complete preparation roadmap
Here is a suggested 8-week preparation sequence.

8-week study plan
1

Week 1

Java 8–21, Collections, Streams, Multithreading, JVM

2

Week 2

Spring Core, Spring Boot internals, REST APIs, JPA

3

Week 3

Microservices architecture and design patterns

4

Week 4

Kafka, RabbitMQ, Saga, Outbox, CQRS

5

Week 5

Performance, Redis, SQL optimization, JVM memory

6

Week 6

Security, JWT, OAuth2, Observability, Error handling

7

Week 7

Docker, Kubernetes, CI/CD, Production troubleshooting

8

Week 8

System design, coding exercises and mock interviews

20. Final interview preparation checklist
Use this checklist to track your preparation.

Your preparation progress

0%
This may take a while...

ChatGPT is AI and can make mistakes.



Chat with ChatGPT
Ask ChatGPT
