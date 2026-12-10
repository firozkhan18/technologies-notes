# Spring Boot Microservices Interview Questions and Answers

Here is a comprehensive collection of Spring Boot Microservices interview questions, covering beginner to advanced levels. These are useful for Java developers with around 2–8 years of experience.

## 1. Microservices Fundamentals

1. What are microservices?

Microservices are an architectural style in which an application is divided into small, independent services. Each service:

- Handles a specific business capability.
- Can be developed and deployed independently.
- Can have its own database.
- Communicates with other services using REST, messaging, etc.

2\. What is the difference between monolithic and microservices architecture?

| Monolithic | Microservices |
| --- | --- |
| Single application | Multiple independent services |
| Usually one deployment | Independent deployments |
| Shared codebase | Separate codebases possible |
| Scaling entire application | Scale individual services |
| Simpler initially | More distributed complexity |

3\. What are the advantages of microservices?

- Independent deployment.
- Better scalability.
- Technology flexibility.
- Fault isolation.
- Easier ownership by separate teams.

4\. What are the challenges of microservices?

- Network latency.
- Distributed transactions.
- Service discovery.
- Monitoring and logging.
- Data consistency.
- Security between services.

5\. How do microservices communicate with each other?

Two major approaches:

- Synchronous: REST API, OpenFeign, gRPC.
- Asynchronous: Apache Kafka, RabbitMQ.

## 2\. Spring Boot Microservices

6\. What is Spring Boot?

Spring Boot simplifies Spring application development by providing:

- Auto-configuration.
- Starter dependencies.
- Embedded servers.
- Production-ready monitoring through Actuator.

7. What is Spring Cloud?

Spring Cloud provides tools for implementing distributed systems and microservices.

Examples:

- Spring Cloud Gateway.
- Eureka Service Discovery.
- OpenFeign.
- Spring Cloud Config.
- Resilience4j integration.

8\. What is service discovery?

Service discovery allows microservices to find each other dynamically without hardcoding IP addresses.

For example, Eureka Server maintains a registry of available services.

9\. What is Eureka Server?

Eureka Server acts as a service registry where microservices register themselves.

10\. What is Eureka Client?

Eureka Client registers a microservice with Eureka Server and discovers other registered services.

11\. What is API Gateway?

API Gateway acts as a single entry point for client requests.

Responsibilities:

- Request routing.
- Authentication and authorization.
- Load balancing.
- Rate limiting.
- Logging.

12\. What is Spring Cloud Gateway?

Spring Cloud Gateway is a reactive API Gateway built on Spring WebFlux.

13\. What is OpenFeign?

OpenFeign is a declarative REST client that simplifies communication between microservices.

Example:

java

```java
@FeignClient(name = "ORDER-SERVICE")
public interface OrderClient {

    @GetMapping("/orders/{id}")
    Order getOrder(@PathVariable Long id);
}
```

14\. Difference between RestTemplate, WebClient and Feign Client?

| RestTemplate | WebClient | Feign Client |
| --- | --- | --- |
| Synchronous | Supports reactive and non-blocking calls | Declarative client |
| Older approach | Modern Spring client | Interface-based |
| Blocking | Can be non-blocking | Usually blocking by default |

## 3\. Resilience and Fault Tolerance

15\. What is a Circuit Breaker pattern?

Circuit Breaker prevents repeated calls to a failing service.

It has three main states:

- CLOSED: Requests are allowed.
- OPEN: Requests are blocked.
- HALF\_OPEN: A limited number of requests are tested.

16\. What is Resilience4j?

Resilience4j is a fault-tolerance library used in Spring Boot applications.

It provides:

- Circuit Breaker.
- Retry.
- Rate Limiter.
- Bulkhead.
- Time Limiter.

Example:

java

```java
@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "fallback"
)
public String makePayment() {
    return paymentClient.pay();
}

public String fallback(Exception ex) {
    return "Payment service unavailable";
}
```

17\. What is the Retry pattern?

Retry automatically attempts a failed operation again based on configured retry policies.

18\. What is Rate Limiting?

Rate limiting restricts the number of requests a client can make within a specific time period.

19\. What is Bulkhead pattern?

Bulkhead isolates resources so that failure in one component does not affect the entire application.

20\. What is the difference between Retry and Circuit Breaker?

- Retry attempts a failed operation again.
- Circuit Breaker temporarily stops calls to an unhealthy service.

## 4\. Database and Distributed Transactions

21. What is database per microservice?

Each microservice owns its own database and controls access to its data.

This ensures loose coupling between services.

22\. What is the Saga pattern?

Saga manages distributed transactions through a sequence of local transactions.

If one transaction fails, compensating transactions can undo previous business operations.

23\. What is the difference between choreography and orchestration?

- Choreography: Services communicate through events without a central coordinator.
- Orchestration: A central component coordinates the transaction workflow.

24. How do you maintain data consistency in microservices?

Common approaches:

- Saga pattern.
- Event-driven architecture.
- Transactional Outbox pattern.
- Eventual consistency.
- Idempotent operations.

25\. What is eventual consistency?

Eventual consistency means distributed services may temporarily have different data, but their data becomes consistent after updates propagate.

## 5\. Kafka and Event-Driven Architecture

26. What is Apache Kafka?

Kafka is a distributed event-streaming platform used for asynchronous communication between microservices.

27\. What are Kafka topics and partitions?

- Topic: Logical category where messages are stored.
- Partition: A topic's ordered message stream, enabling parallel processing.

28\. What is a Kafka consumer group?

A consumer group consists of multiple consumers that share the work of consuming messages from topic partitions.

29\. What is the difference between Kafka and RabbitMQ?

| Kafka | RabbitMQ |
| --- | --- |
| Distributed event streaming | Message broker |
| Messages retained based on configuration | Messages typically removed after acknowledgment |
| High-throughput event processing | Flexible routing and messaging |
| Partition-based scaling | Queue/consumer-based scaling |

30\. How do you prevent duplicate message processing?

Use:

- Idempotent consumers.
- Unique transaction or event IDs.
- Deduplication records.
- Appropriate Kafka producer and consumer configurations.

## 6\. Spring Security and Microservices

31. How do you secure microservices?

Common approaches:

- Spring Security.
- OAuth 2.0.
- JWT.
- HTTPS.
- Role-based access control.
- API Gateway authentication.

32\. What is JWT?

JWT (JSON Web Token) is a compact token format used to securely transmit claims between parties.

It contains three parts:

- Header.
- Payload.
- Signature.

33\. How does JWT authentication work in microservices?

1. User sends login credentials.
2. Authentication service validates credentials.
3. JWT token is generated.
4. Client sends the token with subsequent requests.
5. Services validate the token and authorize access.

34. What is OAuth 2.0?

OAuth 2.0 is an authorization framework that allows applications to access protected resources using access tokens.

35\. What is the difference between authentication and authorization?

- Authentication: Who are you?
- Authorization: What are you allowed to access?

## 7\. Monitoring, Logging and Deployment

36\. What is Spring Boot Actuator?

Actuator provides production-ready endpoints for monitoring applications.

Examples:

text

```text
/actuator/health
/actuator/info
/actuator/metrics
/actuator/prometheus
```

37\. What is centralized logging?

Centralized logging collects logs from multiple microservices in one location.

Common tools:

- ELK Stack.
- Grafana Loki.
- Splunk.

38\. What is distributed tracing?

Distributed tracing tracks a request as it travels across multiple microservices.

Tools include:

- Zipkin.
- Jaeger.
- OpenTelemetry.

39. What is Docker?

Docker packages applications and their dependencies into containers for consistent deployment.

40\. What is Kubernetes?

Kubernetes is a container orchestration platform used to deploy, scale and manage containerized applications.

## 8\. Scenario-Based Interview Questions

These are particularly important for experienced Java developers.

| Question | What interviewer expects |
| --- | --- |
| What happens if a downstream service is down? | Circuit Breaker, fallback, timeout |
| How do you handle slow API responses? | Profiling, caching, async processing |
| How do you avoid duplicate payments? | Idempotency key, unique transaction ID |
| How do you handle distributed transactions? | Saga pattern |
| How do you manage configuration across services? | Spring Cloud Config |
| How do you handle service-to-service authentication? | OAuth2, JWT, mTLS |
| How do you trace a request across services? | Correlation ID, distributed tracing |
| How do you prevent one service from overloading another? | Rate Limiter, Bulkhead |
| How do you deploy services without downtime? | Rolling or blue-green deployment |
| How do you handle Kafka message failures? | Retry, dead-letter topic, idempotency |

## 9\. Important Spring Boot Microservices Coding Questions

Practice implementing these:

1. Create two microservices and communicate using OpenFeign.
2. Implement Eureka Server and Eureka Client.
3. Create an API Gateway with route configuration.
4. Implement JWT authentication using Spring Security.
5. Implement Circuit Breaker using Resilience4j.
6. Implement Retry and Rate Limiter.
7. Create Kafka producer and consumer.
8. Implement centralized exception handling.
9. Implement Spring Cloud Config Server.
10. Implement a Saga transaction for Order and Payment services.
11. Implement Redis caching.
12. Implement centralized logging and distributed tracing.

## 10\. Most Important Topics to Prepare

## Microservices interview preparation checklist

Your preparation progress

# 0%

0 of 12 topics completed

[ ]Spring Boot fundamentals and REST APIs

[ ]Microservices architecture

[ ]Eureka Service Discovery

[ ]Spring Cloud Gateway

[ ]OpenFeign and WebClient

[ ]Resilience4j and Circuit Breaker

[ ]Kafka and RabbitMQ

[ ]Saga and distributed transactions

[ ]JWT and Spring Security

[ ]Docker and Kubernetes basics

[ ]Redis caching

[ ]Actuator, logging and distributed tracing

## 11\. Real-World Project Questions

Interviewers often ask you to explain your actual project architecture.

Prepare answers to these questions:

1. Explain your microservices project architecture.
2. How many microservices have you developed?
3. How does one microservice communicate with another?
4. How do you handle exceptions between services?
5. How do you secure REST APIs?
6. How do you handle database transactions?
7. How do you implement logging?
8. How do you handle production issues?
9. How do you manage different environments such as DEV, QA and PROD?
10. Explain one challenging production issue you solved.

## What would you like to prepare next?

I can provide a more focused interview preparation set:

- Spring Boot Microservices – 100 interview questions with detailed answers
- Scenario-based questions for 5+ years of experience
- Real-time project architecture and interview questions
- Microservices coding questions with Java 8/17 solutions
- Spring Boot + Kafka + Eureka + Feign + Resilience4j complete interview preparation

My recommendation: Start with scenario-based questions and real-time project architecture, because these help demonstrate practical microservices experience in interviews.
