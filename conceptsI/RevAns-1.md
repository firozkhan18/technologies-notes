# Spring Boot – Application Architecture and Performance Interview Questions

Below are practical, interview-ready answers to all 10 scenarios, with investigation steps, Spring Boot solutions, code examples, and best practices.

## 1. Spring Boot API response time increased from 200 ms to 10 seconds. How would you investigate and resolve it?

I would follow a systematic performance troubleshooting approach rather than immediately changing the code.

### Step 1: Identify where the time is being spent

Check the complete request lifecycle:

- API/controller execution time.
- Service-layer execution time.
- Database query execution time.
- External API calls.
- Network latency.
- Thread waiting or connection pool exhaustion.

Use tools such as:

- Spring Boot Actuator.
- Micrometer and Prometheus.
- Grafana.
- Distributed tracing using Zipkin or Jaeger.
- Java Flight Recorder (JFR).

### Step 2: Check application logs

Look for:

- Increased response times.
- Database timeout exceptions.
- Connection pool exhaustion.
- Thread pool exhaustion.
- Frequent garbage collection.

### Step 3: Investigate database performance

Check:

- Slow SQL queries.
- Missing database indexes.
- Full table scans.
- N+1 query problems in Hibernate.
- Database connection pool utilization.

For example:

sql

```sql
EXPLAIN ANALYZE
SELECT * FROM orders
WHERE customer_id = 101;
```

### Step 4: Check JVM performance

Investigate:

- Heap memory utilization.
- Frequent Full GC.
- Memory leaks.
- CPU utilization.
- Thread dumps for blocked threads.

### Step 5: Apply optimizations

Depending on the root cause:

- Add appropriate database indexes.
- Optimize SQL queries.
- Introduce caching using Redis.
- Increase connection pool capacity if justified.
- Optimize expensive business logic.
- Use asynchronous processing for independent operations.
- Fix unnecessary external API calls.

Interview conclusion: I would first identify the bottleneck using metrics and distributed tracing, then fix the actual root cause rather than blindly increasing server resources.

## 2. Application receives 10,000 concurrent requests. How would you prevent thread exhaustion?

The main problem is that creating one thread per request can exhaust application resources.

I would use controlled concurrency and resource management.

### Solution 1: Configure a bounded thread pool

Spring Boot provides `ThreadPoolTaskExecutor`.

java

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean
    public Executor taskExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(20);
        executor.setMaxPoolSize(100);
        executor.setQueueCapacity(500);

        executor.setThreadNamePrefix("async-");

        executor.initialize();

        return executor;
    }
}
```

This prevents unlimited thread creation.

### Solution 2: Use a non-blocking architecture

For applications with a large number of concurrent I/O-bound requests, consider:

- Spring WebFlux.
- Project Reactor.
- Non-blocking database and HTTP clients.
- Reactive Redis clients.

Example:

java

```java
@GetMapping("/users")
public Mono<User> getUser() {
    return webClient.get()
            .uri("/external/users/1")
            .retrieve()
            .bodyToMono(User.class);
}
```

### Solution 3: Apply additional protections

- API rate limiting.
- Load balancing.
- Database connection pooling.
- Request timeouts.
- Circuit breakers.
- Backpressure.
- Kubernetes horizontal scaling.

Important: 10,000 concurrent requests do not necessarily require 10,000 threads. The architecture should control concurrency and avoid blocking threads unnecessarily.

## 3. Two REST APIs use the same database. One is fast, the other is slow. How would you troubleshoot?

Even though both APIs use the same database, their execution paths may be different.

I would compare both APIs.

### Step 1: Compare SQL queries

For example:

Fast API:

sql

```sql
SELECT *
FROM users
WHERE id = 101;
```

Slow API:

sql

```sql
SELECT *
FROM orders
WHERE customer_id = 101;
```

The second query might be slow because `customer_id` does not have an appropriate index.

### Step 2: Check execution plans

sql

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE customer_id = 101;
```

Check whether the database is performing a full table scan.

### Step 3: Check Hibernate behavior

Potential problems:

- N+1 query problem.
- Lazy loading.
- Eager loading unnecessary relationships.
- Fetching thousands of records.
- Missing pagination.
- Unnecessary entity-to-DTO mapping.

### Step 4: Check connection pooling

For example, with HikariCP:

properties

```properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
```

Check whether the slow API is waiting for a database connection.

### Step 5: Check locking and transactions

Investigate:

- Long-running transactions.
- Database locks.
- Deadlocks.
- Transaction isolation levels.
- Excessive database writes.

Interview conclusion: I would compare SQL execution plans, query counts, transaction behavior, and database connection acquisition times to identify why one API is slower.

## 4. Spring Boot application works locally but fails after deployment. What would you investigate?

I would investigate differences between local and deployed environments.

### Important areas to check

| Area | What to investigate |
| --- | --- |
| Configuration | Environment variables and properties |
| Database | Credentials, connectivity, firewall |
| Java version | JDK compatibility |
| Profiles | Active Spring profile |
| Dependencies | Missing dependencies or incompatible versions |
| Network | DNS, firewall, proxy |
| Security | Permissions, certificates, secrets |
| Resources | CPU and memory limits |
| Container | Docker image and startup command |
| Kubernetes | Pod status, probes, events |

### Step 1: Check active profiles

properties

```properties
spring.profiles.active=prod
```

Make sure production configuration is loaded.

### Step 2: Check application logs

Use:

bash

```bash
kubectl logs <pod-name>
```

For Docker:

bash

```bash
docker logs <container-id>
```

### Step 3: Verify database connectivity

Check whether the deployed application can connect to the database.

### Step 4: Check environment variables

For example:

properties

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

Ensure the deployment environment provides these variables.

### Step 5: Check infrastructure

Investigate:

- Container memory limits.
- Kubernetes readiness and liveness probes.
- Load balancer configuration.
- Network connectivity.
- Application port configuration.

Interview conclusion: I would compare the local and production environments, inspect startup logs, validate configuration and dependencies, and then investigate infrastructure-related problems.

## 5. Multiple implementations of the same interface. How would you inject the correct implementation dynamically?

Spring provides `@Qualifier`, `@Primary`, and dependency injection through `Map` or `List`.

### Example

Interface:

java

```java
public interface PaymentService {
    void pay();
}
```

Implementation 1:

java

```java
@Service("creditCard")
public class CreditCardPaymentService
        implements PaymentService {

    public void pay() {
        System.out.println("Credit card payment");
    }
}
```

Implementation 2:

java

```java
@Service("upi")
public class UpiPaymentService
        implements PaymentService {

    public void pay() {
        System.out.println("UPI payment");
    }
}
```

### Option 1: Use @Qualifier

java

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
        @Qualifier("upi") PaymentService paymentService) {

        this.paymentService = paymentService;
    }
}
```

### Option 2: Dynamic selection using Map

This is useful when the implementation depends on a runtime value.

java

```java
@Service
public class PaymentFactory {

    private final Map<String, PaymentService> services;

    public PaymentFactory(
        Map<String, PaymentService> services) {

        this.services = services;
    }

    public PaymentService getService(String type) {

        PaymentService service = services.get(type);

        if (service == null) {
            throw new IllegalArgumentException(
                "Unsupported payment type: " + type);
        }

        return service;
    }
}
```

Usage:

java

```java
PaymentService service =
        paymentFactory.getService("upi");

service.pay();
```

Interview conclusion: For a fixed implementation, I would use `@Qualifier`. For runtime-based selection, I would use a factory pattern with a map of Spring-managed implementations.

## 6. Circular dependencies between services. How would you resolve them without @Lazy?

Circular dependency occurs when two services depend on each other.

For example:

- OrderService depends on PaymentService.
- PaymentService depends on OrderService.

This creates a dependency cycle.

### Problematic implementation

java

```java
@Service
public class OrderService {

    @Autowired
    private PaymentService paymentService;
}
```

java

```java
@Service
public class PaymentService {

    @Autowired
    private OrderService orderService;
}
```

### Solution 1: Introduce a third service

Extract common business logic into a separate service.

For example:

OrderService

OrderPaymentCoordinator

PaymentService

A coordinator orchestrates the workflow instead of services directly depending on each other.

### Solution 2: Use event-driven communication

Instead of calling another service directly, publish an event.

java

```java
@Service
public class OrderService {

    private final ApplicationEventPublisher publisher;

    public OrderService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    public void createOrder() {

        // Save order

        publisher.publishEvent(
            new OrderCreatedEvent(101L)
        );
    }
}
```

Listen to the event:

java

```java
@Component
public class PaymentEventListener {

    @EventListener
    public void handle(OrderCreatedEvent event) {

        // Process payment
    }
}
```

For reliable cross-service communication, consider transactional outbox and message brokers such as Kafka or RabbitMQ.

### Solution 3: Review service responsibilities

Sometimes circular dependencies indicate poor separation of responsibilities.

Apply:

- Single Responsibility Principle.
- Dependency Inversion Principle.
- Clean architecture.
- Domain events.

Interview conclusion: I would first redesign the service responsibilities. Depending on the business flow, I would introduce a coordinator, extract common functionality, or use event-driven communication.

## 7. Execute a task asynchronously without blocking the REST API response.

Spring Boot provides `@Async`.

### Step 1: Enable asynchronous processing

java

```java
@Configuration
@EnableAsync
public class AsyncConfig {
}
```

### Step 2: Create an asynchronous service

java

```java
@Service
public class EmailService {

    @Async
    public CompletableFuture<Void> sendEmail() {

        System.out.println(
            "Email thread: " +
            Thread.currentThread().getName()
        );

        // Simulate email processing

        return CompletableFuture.completedFuture(null);
    }
}
```

### Step 3: Call it from the REST controller

java

```java
@RestController
@RequestMapping("/orders")
public class OrderController {

    private final EmailService emailService;

    public OrderController(EmailService emailService) {
        this.emailService = emailService;
    }

    @PostMapping
    public ResponseEntity<String> createOrder() {

        // Save order

        emailService.sendEmail();

        return ResponseEntity.accepted()
                .body("Order created successfully");
    }
}
```

The API returns without waiting for email processing.

### Important considerations

- Configure a bounded thread pool.
- Handle asynchronous exceptions.
- Avoid calling an `@Async` method through self-invocation in the same Spring bean.
- Consider Kafka or RabbitMQ for reliable background processing.
- Use a persistent job queue if tasks must survive application restarts.

Interview conclusion: For simple background tasks, I would use `@Async` with a configured executor. For critical business operations, I would prefer a message broker.

## 8. Application calls three downstream microservices. One is slow, while the other two are fast. How would you handle this?

I would avoid allowing one slow downstream service to unnecessarily delay the entire application.

### Solution 1: Parallel API calls

Use `CompletableFuture` to call independent services concurrently.

java

```java
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(
        () -> userClient.getUser()
    );

CompletableFuture<Order> orderFuture =
    CompletableFuture.supplyAsync(
        () -> orderClient.getOrder()
    );

CompletableFuture<Payment> paymentFuture =
    CompletableFuture.supplyAsync(
        () -> paymentClient.getPayment()
    );

CompletableFuture.allOf(
    userFuture,
    orderFuture,
    paymentFuture
).join();
```

In production, provide a dedicated bounded executor rather than relying on the common ForkJoinPool.

### Solution 2: Configure timeouts

Using `WebClient`:

java

```java
WebClient webClient =
    WebClient.builder()
        .baseUrl("http://payment-service")
        .build();
```

Configure connection and response timeouts through the underlying HTTP client.

### Solution 3: Implement Circuit Breaker

Use Resilience4j.

java

```java
@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "paymentFallback"
)
public Payment getPayment() {
    return paymentClient.getPayment();
}

public Payment paymentFallback(Exception ex) {
    return new Payment("PENDING");
}
```

### Solution 4: Use additional resilience patterns

- Retry with exponential backoff for transient failures.
- Circuit breaker to prevent repeated calls to failing services.
- Bulkhead to isolate downstream workloads.
- Fallback responses where business rules permit.
- Separate thread pools for different dependencies.

Interview conclusion: I would call independent services in parallel, configure appropriate timeouts, isolate their resources, and use circuit breakers and fallbacks for the slow service.

One important point: parallel execution reduces total latency, but if the API must wait for all three responses, the slowest service still determines the total response time.

## 9. REST API should allow only 100 requests per minute per customer. How would you implement rate limiting?

I would implement rate limiting based on the authenticated customer ID.

### Recommended approach: Redis + Bucket4j

Bucket4j provides token-bucket-based rate limiting.

Conceptually:

- Each customer receives a bucket.
- The bucket has 100 tokens.
- Every API request consumes one token.
- Tokens are replenished according to the configured time window.
- If no tokens are available, return HTTP 429.

### Example using Bucket4j

java

```java
Bandwidth limit = Bandwidth.builder()
    .capacity(100)
    .refillIntervally(
        100,
        Duration.ofMinutes(1)
    )
    .build();

Bucket bucket = Bucket.builder()
    .addLimit(limit)
    .build();

if (bucket.tryConsume(1)) {

    return ResponseEntity.ok("Request successful");

} else {

    return ResponseEntity
        .status(HttpStatus.TOO_MANY_REQUESTS)
        .body("Rate limit exceeded");
}
```

This is a simplified example with an in-memory bucket.

### Production implementation

For distributed applications:

- Store bucket state in Redis.
- Use customer ID as the bucket key.
- Ensure token consumption is atomic.
- Apply rate limiting through an API gateway or servlet filter.
- Return HTTP 429 when the limit is exceeded.

Example Redis key:

text

```text
rate_limit:customer_101
```

### Other options

- Spring Cloud Gateway RequestRateLimiter.
- Redis Lua scripts.
- Bucket4j with distributed storage.

Interview conclusion: I would use a token bucket algorithm with Redis-backed distributed state so that the 100 requests per minute limit is enforced consistently across multiple application instances.

## 10. How would you implement global exception handling across multiple REST controllers?

Spring Boot provides `@RestControllerAdvice` and `@ExceptionHandler`.

This allows centralized exception handling without writing try-catch blocks in every controller.

### Step 1: Create a standard error response

java

```java
public class ErrorResponse {

    private int status;
    private String message;
    private LocalDateTime timestamp;

    public ErrorResponse(
        int status,
        String message,
        LocalDateTime timestamp) {

        this.status = status;
        this.message = message;
        this.timestamp = timestamp;
    }

    // Getters
}
```

### Step 2: Create custom exceptions

java

```java
public class ResourceNotFoundException
        extends RuntimeException {

    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

### Step 3: Implement global exception handling

java

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ResourceNotFoundException.class
    )
    public ResponseEntity<ErrorResponse>
    handleNotFound(ResourceNotFoundException ex) {

        ErrorResponse error = new ErrorResponse(
            404,
            ex.getMessage(),
            LocalDateTime.now()
        );

        return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse>
    handleGenericException(Exception ex) {

        ErrorResponse error = new ErrorResponse(
            500,
            "Internal server error",
            LocalDateTime.now()
        );

        return ResponseEntity
            .status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(error);
    }
}
```

### Step 4: Use it in the controller

java

```java
@GetMapping("/{id}")
public User getUser(@PathVariable Long id) {

    return userService.findById(id)
        .orElseThrow(() ->
            new ResourceNotFoundException(
                "User not found: " + id
            )
        );
}
```

### Example API response

json

```json
{
  "status": 404,
  "message": "User not found: 101",
  "timestamp": "2026-12-11T10:30:00"
}
```

### Additional best practices

- Handle validation exceptions such as `MethodArgumentNotValidException`.
- Handle malformed JSON.
- Handle database-specific exceptions appropriately.
- Include correlation IDs for distributed tracing.
- Never expose internal stack traces or sensitive information.
- Log unexpected errors with appropriate severity.
- Use `ProblemDetail` in Spring Framework 6+ for standardized API error responses.

Interview conclusion: I would implement a centralized `@RestControllerAdvice` with specific exception handlers and a consistent error response structure.

# Quick revision: Which Spring Boot feature should you use?

| Scenario | Recommended solution |
| --- | --- |
| API performance issue | Actuator, Micrometer, tracing, JFR |
| High concurrent requests | Bounded thread pool, WebFlux |
| Slow database API | Query optimization, indexing |
| Deployment failure | Profiles, logs, environment configuration |
| Multiple implementations | `@Qualifier`, Factory Pattern |
| Circular dependencies | Refactoring, events, coordinator |
| Background processing | `@Async`, CompletableFuture |
| Slow downstream service | Timeout, Circuit Breaker, Bulkhead |
| API rate limiting | Redis, Bucket4j |
| Global exception handling | `@RestControllerAdvice` |

# Important Spring Boot concepts to prepare alongside these questions

These concepts frequently appear as follow-up questions in senior Java/Spring Boot interviews.

1. Concurrency: Thread pools, ExecutorService, CompletableFuture, virtual threads.
2. Performance: JVM memory, garbage collection, heap dumps, thread dumps.
3. Microservices: Circuit breaker, retry, bulkhead, service discovery.
4. Database: Indexing, connection pooling, transactions, isolation levels.
5. Spring Core: Bean lifecycle, dependency injection, bean scopes, circular dependencies.
6. Spring Security: JWT, OAuth2, authentication and authorization.
7. Messaging: Kafka, RabbitMQ, asynchronous communication.
8. Distributed systems: Idempotency, distributed locks, eventual consistency.
9. Caching: Redis, cache eviction, TTL, cache stampede.
10. Deployment: Docker, Kubernetes, health checks, rolling deployments.

My interview tip: For scenario-based questions, structure every answer in this order:

1. Identify the root cause.
2. Explain how you would investigate.
3. Explain the Spring Boot implementation.
4. Discuss production-level considerations.
5. Explain trade-offs and possible failure scenarios.

This demonstrates that you understand not just Spring Boot annotations, but also how to build and troubleshoot production-grade applications.
