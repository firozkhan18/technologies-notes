Spring Boot – Scenario-Based Interview Questions and Answers

Below are practical, interview-ready answers to all 10 scenarios. Each answer covers how to investigate, the recommended solution, relevant Spring Boot concepts, and example code.

1. API response time increased from 200 ms to 10 seconds. How would you investigate and resolve it?

Approach: Follow the request execution flow and identify the bottleneck.

I would investigate the issue layer by layer rather than immediately changing the code.

Step 1: Check application metrics

Use:

- Spring Boot Actuator.
- Micrometer.
- Prometheus and Grafana.
- APM tools such as New Relic, Dynatrace, or Datadog.

Check:

- CPU and memory utilization.
- JVM heap usage and garbage collection.
- Thread pool utilization.
- Database connection pool usage.
- API response time (p95, p99).
- Error rates.

Step 2: Check database performance

Look for:

- Slow SQL queries.
- Missing database indexes.
- Full table scans.
- Database connection pool exhaustion.
- Locking and deadlocks.

Enable Hibernate SQL statistics or use database query execution plans.

Step 3: Check external API calls

If the API calls downstream services, investigate:

- Network latency.
- API response time.
- Connection timeouts.
- Retry mechanisms.

Step 4: Analyze JVM performance

Take a thread dump and heap dump if required.

Check for:

- Memory leaks.
- Excessive garbage collection.
- Thread blocking.
- Deadlocks.

Step 5: Resolve the bottleneck

Possible solutions:

Problem | Solution
Slow SQL queries | Optimize queries and indexes
Connection pool exhaustion | Tune HikariCP
High GC activity | Optimize memory usage
External API latency | Timeout, caching, circuit breaker
Repeated DB calls | Implement caching
CPU bottleneck | Optimize expensive processing

Interview example:

Suppose an API was taking 10 seconds because it was executing an unindexed database query. After adding the appropriate index and optimizing the query, response time decreased significantly.

Important: I would measure performance before and after every change instead of guessing the root cause.

2. Application receives 10,000 concurrent requests. How would you prevent thread exhaustion?

The first thing I would consider is that Spring Boot applications using Spring MVC generally use a thread-per-request execution model.

If every request occupies a thread while waiting for a database or external API, the application can run out of available threads.

Solutions

1. Configure the Tomcat thread pool

yaml

server:
  tomcat:
    threads:
      max: 200
      min-spare: 20
    accept-count: 100
    max-connections: 8192

These values are examples and should be tuned according to load testing and available resources.

2. Use connection pooling

Spring Boot uses HikariCP by default in typical JDBC configurations.

yaml

spring:
  datasource:
    hikari:
      maximum-pool-size: 30
      minimum-idle: 10
      connection-timeout: 3000

Avoid creating too many database connections because the database itself has limited capacity.

3. Use asynchronous processing

For suitable workloads, use:

- @Async
- CompletableFuture
- Message queues such as Kafka or RabbitMQ.

4. Consider Spring WebFlux

WebFlux uses a non-blocking event-loop architecture and is useful when handling many concurrent I/O-bound operations.

However, blocking JDBC or other blocking operations should not run directly on event-loop threads.

5. Introduce load balancing

Deploy multiple application instances behind a load balancer.

For example:

10,000 concurrent requests

Load Balancer

Instance 1

Instance 2

Instance 3

Shared Database / Cache

Interview conclusion: I would combine load balancing, connection pooling, bounded thread pools, timeouts, backpressure, and load testing. Simply increasing the maximum thread count is not a complete solution.

3. Two REST APIs call the same database. One is fast, the other is slow. How would you troubleshoot?

I would compare both APIs at the database and application levels.

Investigation steps

1. Compare SQL queries

Check whether both APIs execute different queries.

Example:

Fast API:

sql

SELECT * FROM employee WHERE id = 101;

Slow API:

sql

SELECT * FROM employee
WHERE department_name = 'IT';

The second query might scan a large table if there is no suitable index.

2. Check database execution plans

Use:

sql

EXPLAIN ANALYZE
SELECT * FROM employee
WHERE department_name = 'IT';

Look for:

- Full table scans.
- Missing indexes.
- Expensive joins.
- Sorting operations.
- Large result sets.

3. Check Hibernate behavior

Investigate:

- N+1 query problems.
- Lazy loading.
- Eager loading.
- Unnecessary entity relationships.
- Excessive object mapping.

Example of an N+1 problem:

java

List<Employee> employees = employeeRepository.findAll();

for (Employee employee : employees) {
    employee.getDepartment().getName();
}

This might trigger additional database queries for each employee.

A possible solution is:

java

@Query("""
    SELECT e FROM Employee e
    JOIN FETCH e.department
""")
List<Employee> findAllWithDepartment();

4. Check connection pool usage

Check whether one API is waiting for an available database connection.

5. Check transaction management

Long-running transactions can hold database connections and locks unnecessarily.

Interview conclusion: I would identify whether the delay comes from SQL execution, Hibernate behavior, connection acquisition, or application processing before optimizing the API.

4. Application works locally but fails after deployment. What would you investigate?

I would compare the local and deployed environments systematically.

Important areas to investigate

Area | What to check
Environment variables | Missing configuration
Spring profiles | Incorrect active profile
Database | Credentials, URL, network access
Java version | JDK/JRE compatibility
Dependencies | Missing or incompatible libraries
Ports | Port conflicts or blocked ports
Security | Authentication and authorization
Docker | Incorrect image or environment variables
File system | Permissions and file paths
Network | Firewall, DNS, service connectivity

Step 1: Check application logs

bash

docker logs -f container_name

Or, for a Linux deployment:

bash

tail -f application.log

Step 2: Check active Spring profile

yaml

spring:
  profiles:
    active: prod

Alternatively:

bash

java -jar application.jar \
  --spring.profiles.active=prod

Step 3: Check configuration

For example:

yaml

spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

Verify that all required environment variables exist.

Step 4: Verify Java compatibility

bash

java -version

Step 5: Check deployment infrastructure

If deployed on Kubernetes, inspect:

bash

kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>

Look for:

- CrashLoopBackOff.
- ImagePullBackOff.
- Out-of-memory errors.
- Failed health checks.
- Incorrect readiness or liveness probes.

Interview conclusion: I would first identify whether it is a configuration, dependency, infrastructure, network, or application-level issue.

5. Multiple implementations of the same interface. How do you inject the correct implementation dynamically?

Spring provides @Qualifier, @Primary, and dependency injection using Map or List.

Example

Create an interface:

java

public interface PaymentService {
    void pay();
}

Implementation 1:

java

@Service("creditCard")
public class CreditCardPaymentService
        implements PaymentService {

    @Override
    public void pay() {
        System.out.println("Credit Card Payment");
    }
}

Implementation 2:

java

@Service("upi")
public class UpiPaymentService
        implements PaymentService {

    @Override
    public void pay() {
        System.out.println("UPI Payment");
    }
}

Approach 1: Using @Qualifier

java

@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
        @Qualifier("upi") PaymentService paymentService) {

        this.paymentService = paymentService;
    }
}

Approach 2: Dynamic selection using Map

This is particularly useful when the implementation depends on runtime input.

java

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

Usage:

java

PaymentService service =
        paymentFactory.getService("upi");

service.pay();

Spring automatically injects beans into the map using their bean names as keys.

When to use what?

Annotation / Approach | Use case
@Primary | Default implementation
@Qualifier | Explicit implementation
Map<String, Interface> | Runtime selection
List<Interface> | Execute multiple implementations

Interview conclusion: For runtime selection, I prefer the Strategy Pattern with a Spring-injected Map because it avoids large if-else or switch statements.

6. Circular dependencies between services. How would you resolve them without @Lazy?

A circular dependency happens when two or more services depend on each other.

Example:

OrderService

PaymentService

Each service depends on the other.

Problematic implementation

java

@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}

java

@Service
public class PaymentService {

    private final OrderService orderService;

    public PaymentService(OrderService orderService) {
        this.orderService = orderService;
    }
}

This creates a circular dependency during bean initialization.

Solution 1: Introduce a third service

Move common responsibilities into a separate service.

java

@Service
public class OrderPaymentCoordinator {

    public void processPayment() {
        // Coordinate order and payment operations
    }
}

Both services can depend on this coordinator instead of depending on each other.

Solution 2: Use an event-driven architecture

Instead of directly calling another service, publish an event.

java

public record OrderCreatedEvent(Long orderId) {}

Publish event:

java

@Service
public class OrderService {

    private final ApplicationEventPublisher publisher;

    public OrderService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    public void createOrder(Long orderId) {
        publisher.publishEvent(
            new OrderCreatedEvent(orderId));
    }
}

Listen to event:

java

@Component
public class PaymentEventListener {

    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {
        System.out.println(
            "Processing payment for order: "
            + event.orderId());
    }
}

For asynchronous processing, use @Async with an appropriately configured executor.

Solution 3: Apply dependency inversion

Introduce an interface or abstraction between the services and move orchestration into a higher-level component.

Interview conclusion: I would first review the responsibilities of both services and redesign the dependency flow. Usually, circular dependencies indicate poor separation of responsibilities.

7. Execute a task asynchronously without blocking the REST API response. How?

Spring Boot provides @Async.

Step 1: Enable asynchronous processing

java

@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "taskExecutor")
    public Executor taskExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);

        executor.setThreadNamePrefix("Async-");

        executor.initialize();

        return executor;
    }
}

Step 2: Create an asynchronous service

java

@Service
public class NotificationService {

    @Async("taskExecutor")
    public CompletableFuture<Void> sendEmail() {

        System.out.println("Sending email...");

        // Simulate email processing

        return CompletableFuture.completedFuture(null);
    }
}

Step 3: Call it from REST API

java

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final NotificationService notificationService;

    public OrderController(
        NotificationService notificationService) {
        this.notificationService = notificationService;
    }

    @PostMapping
    public ResponseEntity<String> createOrder() {

        // Save order

        notificationService.sendEmail();

        return ResponseEntity.accepted()
                .body("Order created successfully");
    }
}

Execution flow

REST API Request

Order Creation

HTTP Response

202 AcceptedReturned immediately

Async Executor

Email processing continues

Important interview points

- @EnableAsync enables asynchronous execution.
- @Async runs the method using a separate executor.
- Configure thread pool size and queue capacity.
- Handle exceptions from asynchronous tasks.
- Avoid calling an @Async method through this, because Spring's proxy mechanism will be bypassed.
- For critical background jobs that must survive application restarts, consider Kafka, RabbitMQ, or a persistent job queue.

8. Three downstream microservices: one is slow, two are fast. How would you handle this?

I would avoid allowing one slow downstream service to unnecessarily delay all other operations.

Approach 1: Parallel API calls

Use CompletableFuture to call the services concurrently.

java

@Service
public class AggregationService {

    private final WebClient webClient;

    public AggregationService(WebClient.Builder builder) {
        this.webClient = builder.build();
    }

    public CompletableFuture<String> callService(String url) {

        return webClient.get()
                .uri(url)
                .retrieve()
                .bodyToMono(String.class)
                .timeout(Duration.ofSeconds(3))
                .toFuture();
    }
}

Call all three services:

java

CompletableFuture<String> service1 =
        callService("http://service1/api");

CompletableFuture<String> service2 =
        callService("http://service2/api");

CompletableFuture<String> service3 =
        callService("http://service3/api");

Collect results independently:

java

CompletableFuture<String> result1 =
        service1.exceptionally(ex -> "Service 1 unavailable");

CompletableFuture<String> result2 =
        service2.exceptionally(ex -> "Service 2 unavailable");

CompletableFuture<String> result3 =
        service3.exceptionally(ex -> "Service 3 unavailable");

CompletableFuture.allOf(
        result1, result2, result3
).join();

String response1 = result1.join();
String response2 = result2.join();
String response3 = result3.join();

Approach 2: Circuit Breaker

Use Resilience4j to prevent repeated calls to an unhealthy service.

java

@CircuitBreaker(
    name = "service1",
    fallbackMethod = "fallback"
)
public String callService1() {
    return restTemplate.getForObject(
        "http://service1/api",
        String.class
    );
}

public String fallback(Exception ex) {
    return "Service temporarily unavailable";
}

Approach 3: Timeout and retry

Set appropriate timeouts.

Retry only when:

- The failure is transient.
- The operation is safe to retry.
- The retry budget has not been exhausted.

Avoid aggressive retries because they can increase downstream load.

Recommended architecture

- Parallel calls instead of sequential calls.
- Individual timeouts.
- Circuit breaker.
- Controlled retries with backoff.
- Fallback responses.
- Bulkhead isolation.

Interview conclusion: If one service is slow, I would isolate its failure and allow the other two services to return their results independently whenever the business requirements permit partial responses.

9. REST API should allow only 100 requests per minute per customer. How would you implement rate limiting?

I would implement rate limiting based on a unique customer identifier.

For a distributed Spring Boot application, Redis is a good choice because all application instances can share the same rate-limit state.

Approach: Bucket4j + Redis

Bucket4j provides token-bucket-based rate limiting.

The basic token bucket concept:

100 requests / minute

Customer request allowance

100 tokens

Each accepted request consumes one token. Tokens refill according to the configured policy.

Example using Bucket4j

Dependency versions and Redis integration APIs depend on the selected Bucket4j release.

java

Bandwidth limit = Bandwidth.builder()
        .capacity(100)
        .refillIntervally(100, Duration.ofMinutes(1))
        .build();

Bucket bucket = Bucket.builder()
        .addLimit(limit)
        .build();

Check the request:

java

if (bucket.tryConsume(1)) {

    return ResponseEntity.ok("Request allowed");

} else {

    return ResponseEntity.status(429)
            .body("Rate limit exceeded");
}

For a production implementation, create or retrieve buckets using a customer-specific key, such as:

java

String customerId = authenticatedCustomer.getId();

String bucketKey = "rate_limit:" + customerId;

Store bucket state in Redis so that multiple application instances enforce the same limit.

Alternative approaches

Algorithm | Description
Fixed Window | 100 requests within a fixed minute
Sliding Window | More accurate rolling time window
Token Bucket | Allows controlled bursts
Leaky Bucket | Processes requests at a controlled rate

HTTP response

When the customer exceeds the limit:

http

HTTP/1.1 429 Too Many Requests
Retry-After: 30

Important: Identify customers through authenticated identity or API keys, not simply IP addresses. Also consider atomic Redis operations to prevent race conditions.

10. Implement global exception handling across multiple REST controllers.

Spring Boot provides @RestControllerAdvice and @ExceptionHandler.

This avoids writing try-catch blocks in every controller.

Step 1: Create a standard error response

java

public record ApiError(
        LocalDateTime timestamp,
        int status,
        String error,
        String message,
        String path
) {}

Step 2: Create global exception handler

java

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ResourceNotFoundException.class
    )
    public ResponseEntity<ApiError> handleNotFound(
            ResourceNotFoundException ex,
            HttpServletRequest request) {

        ApiError error = new ApiError(
                LocalDateTime.now(),
                404,
                "NOT_FOUND",
                ex.getMessage(),
                request.getRequestURI()
        );

        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(error);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiError> handleGeneric(
            Exception ex,
            HttpServletRequest request) {

        ApiError error = new ApiError(
                LocalDateTime.now(),
                500,
                "INTERNAL_SERVER_ERROR",
                "Something went wrong",
                request.getRequestURI()
        );

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(error);
    }
}

Step 3: Create custom exception

java

public class ResourceNotFoundException
        extends RuntimeException {

    public ResourceNotFoundException(String message) {
        super(message);
    }
}

Step 4: Throw exception from service

java

@Service
public class EmployeeService {

    public Employee getEmployee(Long id) {

        return employeeRepository.findById(id)
                .orElseThrow(() ->
                    new ResourceNotFoundException(
                        "Employee not found: " + id
                    )
                );
    }
}

Example API error response

json

{
  "timestamp": "2026-12-11T12:30:00",
  "status": 404,
  "error": "NOT_FOUND",
  "message": "Employee not found: 101",
  "path": "/employees/101"
}

Additional best practices

- Handle validation errors using MethodArgumentNotValidException.
- Handle business exceptions separately.
- Handle malformed JSON requests.
- Return consistent error response structures.
- Log internal exceptions with correlation IDs.
- Never expose stack traces, SQL queries, passwords, or internal implementation details in API responses.

Interview conclusion: I prefer @RestControllerAdvice because it centralizes exception handling, improves maintainability, and ensures consistent API responses.

Important Spring Boot concepts to revise for interviews

These are the concepts interviewers are likely to ask as follow-up questions based on the 10 scenarios.

Topic | Important concepts
Performance | JVM, GC, profiling, caching
Concurrency | Thread pools, synchronization, ExecutorService
Database | Indexing, N+1, transactions, HikariCP
Deployment | Profiles, Docker, Kubernetes
Dependency Injection | @Qualifier, @Primary, Strategy Pattern
Circular Dependency | Dependency inversion, events
Asynchronous | @Async, CompletableFuture, Kafka
Microservices | WebClient, timeout, retry, circuit breaker
Rate Limiting | Redis, Bucket4j, token bucket
Exception Handling | @ControllerAdvice, @ExceptionHandler

10 quick follow-up questions interviewers may ask

1. What is the difference between @Async and CompletableFuture?
2. What happens if the Tomcat thread pool reaches its maximum size?
3. What is the difference between @Primary and @Qualifier?
4. What is the N+1 query problem in Hibernate?
5. Why should we not increase the database connection pool size blindly?
6. What is the difference between Spring MVC and Spring WebFlux?
7. What are the three states of a circuit breaker?
8. What is the difference between fixed-window and sliding-window rate limiting?
9. Why is constructor injection preferred over field injection?
10. What is the difference between @ControllerAdvice and @RestControllerAdvice?

My recommendation for interview preparation

Don't memorize only the code. For every scenario, prepare your answer in this sequence:

1. Identify the problem: Explain what could be causing it.
2. Investigate: Mention logs, metrics, debugging, and profiling.
3. Solution: Explain the Spring Boot feature or design pattern.
4. Trade-offs: Explain why your solution is appropriate and what limitations it has.
5. Real-world example: Explain how you would apply it in a production application.

This approach demonstrates practical backend engineering knowledge rather than just familiarity with Spring Boot annotations.

---
Spring Boot – Answers to 10 Important Follow-up Interview Questions

Below are interview-ready answers with practical explanations and Java examples. These are commonly asked as follow-up questions in Java Developer and Spring Boot Microservices interviews.

1. What is the difference between @Async and CompletableFuture?

Both are used for asynchronous programming, but they serve different purposes.

@Async

- Spring annotation used to execute a method in a separate thread.
- Requires @EnableAsync.
- Uses Spring's configured task executor.
- Simplifies asynchronous method execution.

Example:

java

@Configuration
@EnableAsync
public class AsyncConfig {
}

java

@Service
public class EmailService {

    @Async
    public void sendEmail() {
        System.out.println("Email sent");
    }
}

CompletableFuture

- Java concurrency API introduced in Java 8.
- Supports asynchronous execution and result handling.
- Allows combining multiple asynchronous operations.
- Supports chaining, callbacks, exception handling, and parallel execution.

Example:

java

CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        return "Hello";
    });

future.thenAccept(System.out::println);

Difference

@Async | CompletableFuture
Spring annotation | Java API
Executes methods asynchronously | Manages asynchronous computations
Uses Spring executor | Can use a specified executor
Simple async execution | Supports chaining and combining
Can return CompletableFuture | Is itself a future abstraction

Interview answer: I use @Async when I want to execute a Spring service method asynchronously. I use CompletableFuture when I need to combine multiple asynchronous operations or process their results.

2. What happens if the Tomcat thread pool reaches its maximum size?

Spring Boot applications using embedded Tomcat generally process incoming requests using a thread pool.

For example:

yaml

server:
  tomcat:
    threads:
      max: 200
      min-spare: 20
    accept-count: 100

Suppose:

- Maximum worker threads = 200.
- All 200 threads are busy.
- Another 100 requests can wait in the configured connection backlog, subject to Tomcat's connection handling and operating-system limits.

What happens next?

1. Existing requests continue executing.
2. New connections may wait in the connection backlog.
3. When a worker thread becomes available, a waiting request can be processed.
4. When the backlog is full, new connections may be refused or experience connection timeouts.

How would you resolve it?

- Identify slow API endpoints.
- Optimize database queries.
- Configure connection pooling properly.
- Introduce request timeouts.
- Use asynchronous processing where appropriate.
- Scale application instances horizontally.
- Consider WebFlux for suitable I/O-heavy workloads.

Interview answer: I would not blindly increase Tomcat's maximum threads. First, I would identify why existing threads are occupied for so long. Increasing threads without considering CPU, memory, and database capacity can make the situation worse.

3. What is the difference between @Primary and @Qualifier?

Both annotations resolve ambiguity when multiple implementations of the same interface exist.

Suppose we have:

java

public interface PaymentService {
    void pay();
}

Two implementations:

java

@Service
@Primary
public class CreditCardService
        implements PaymentService {

    public void pay() {
        System.out.println("Credit Card");
    }
}

java

@Service("upiService")
public class UpiService
        implements PaymentService {

    public void pay() {
        System.out.println("UPI");
    }
}

Using @Primary

java

@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}

Spring injects CreditCardService because it is marked as @Primary.

Using @Qualifier

java

@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
        @Qualifier("upiService")
        PaymentService paymentService) {

        this.paymentService = paymentService;
    }
}

Spring injects UpiService.

Difference

@Primary | @Qualifier
Defines default implementation | Selects a specific implementation
Applied to bean | Commonly applied at injection point
Used when no explicit qualifier overrides it | Provides explicit selection
One default can be defined | Different injection points can select different beans

Interview answer: I use @Primary when one implementation should be the default across the application. I use @Qualifier when I need a particular implementation at a specific injection point.

4. What is the N+1 query problem in Hibernate?

The N+1 query problem occurs when Hibernate executes one query to fetch parent records and then executes additional queries for each parent record to fetch associated entities.

Example

Suppose we have:

- Employee table.
- Department table.

One department can have multiple employees.

java

@Entity
public class Employee {

    @Id
    private Long id;

    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    private Department department;
}

Consider:

java

List<Employee> employees =
        employeeRepository.findAll();

for (Employee employee : employees) {
    System.out.println(
        employee.getDepartment().getName()
    );
}

Suppose there are 100 employees.

Hibernate might execute:

- 1 query to fetch all employees.
- 100 additional queries to fetch departments, depending on the association and persistence context.

Total = 101 queries.

N+1 query execution

1. Fetch all employees (1 query)

2. Fetch department for each employee (up to 100 queries)

101 queries

How to solve it?

Solution 1: JOIN FETCH

java

@Query("""
    SELECT e FROM Employee e
    JOIN FETCH e.department
""")
List<Employee> findAllWithDepartment();

This fetches employees and their departments together.

Solution 2: EntityGraph

java

@EntityGraph(attributePaths = {"department"})
List<Employee> findAll();

Solution 3: Batch fetching

properties

spring.jpa.properties.hibernate.default_batch_fetch_size=50

This can reduce the number of additional queries by fetching associated entities in batches.

Interview answer: I generally prefer JOIN FETCH or EntityGraph when I know which relationships are required. I use batch fetching when loading multiple associated entities is more appropriate. I also check generated SQL rather than assuming the problem is solved.

5. Why should we not increase the database connection pool size blindly?

Spring Boot commonly uses HikariCP as its database connection pool.

Example:

yaml

spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5

Suppose:

- Application instance 1 has 20 connections.
- Application instance 2 has 20 connections.
- Application instance 3 has 20 connections.

Total database connections = 60.

If we increase each pool to 100, the database could receive 300 connections.

Why is this dangerous?

1. The database has limited connection capacity.
2. More concurrent queries can increase CPU and memory usage.
3. Context switching and locking overhead can increase.
4. Database performance may degrade.
5. More connections do not necessarily mean more throughput.

How would you determine the correct pool size?

Monitor:

- Active connections.
- Idle connections.
- Pending connection requests.
- Connection acquisition time.
- Query execution time.
- Database CPU and memory.

Example:

yaml

spring:
  datasource:
    hikari:
      maximum-pool-size: 30
      connection-timeout: 3000

The correct value depends on database capacity, query duration, application instance count, and workload.

Interview answer: I would tune HikariCP based on actual workload and database capacity. Increasing connection pool size blindly can overload the database instead of improving application performance.

6. What is the difference between Spring MVC and Spring WebFlux?

Both are web frameworks provided by the Spring ecosystem.

Spring MVC

- Based on Servlet API.
- Typically uses a thread-per-request execution model.
- Commonly used with Tomcat.
- Works naturally with JDBC and JPA.
- Suitable for traditional blocking applications.

Example:

java

@RestController
public class EmployeeController {

    @GetMapping("/employees")
    public List<Employee> getEmployees() {
        return employeeService.getEmployees();
    }
}

Spring WebFlux

- Supports non-blocking and reactive programming.
- Uses event-loop-based processing.
- Commonly used with Reactor Netty.
- Uses Mono and Flux.
- Suitable for high-concurrency I/O-bound applications when the full processing chain is non-blocking.

Example:

java

@RestController
public class EmployeeController {

    @GetMapping("/employees")
    public Flux<Employee> getEmployees() {
        return employeeService.getEmployees();
    }
}

Difference

Spring MVC | Spring WebFlux
Servlet-based | Reactive and non-blocking
Typically thread per request | Event-loop-based
Uses List and ResponseEntity | Uses Mono and Flux
Blocking JDBC/JPA works naturally | Reactive database drivers preferred
Tomcat commonly used | Netty commonly used

Interview answer: I choose Spring MVC for traditional enterprise applications using JPA and JDBC. I consider WebFlux when the application has high I/O concurrency and uses non-blocking downstream clients and data access.

Important: WebFlux does not automatically make blocking JDBC operations non-blocking.

7. What are the three states of a Circuit Breaker?

A Circuit Breaker is used in microservices to prevent repeated calls to an unhealthy downstream service.

Resilience4j provides circuit breaker functionality.

There are three main states:

1. CLOSED

Normal

Requests are allowed to reach the downstream service. Failures are monitored.

Failure threshold exceeded

2. OPEN

Blocked

Requests are rejected immediately without calling the unhealthy service.

Wait duration expires

3. HALF_OPEN

Testing

A limited number of test requests are allowed to check whether the service has recovered.

If the tests succeed, the circuit closes. If they fail, it opens again.

Example using Resilience4j

java

@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "paymentFallback"
)
public String callPaymentService() {

    return restTemplate.getForObject(
        "http://payment-service/pay",
        String.class
    );
}

public String paymentFallback(Exception ex) {
    return "Payment service temporarily unavailable";
}

Configuration:

yaml

resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3

Interview answer: Circuit Breaker prevents cascading failures. When a downstream service becomes unhealthy, it temporarily stops sending requests and periodically checks whether the service has recovered.

8. What is the difference between Fixed Window and Sliding Window Rate Limiting?

Both approaches control the number of requests a customer can make.

Fixed Window

The request count resets after a fixed time interval.

Example: 100 requests per minute.

- 12:00–12:01: 100 requests.
- 12:01–12:02: Counter resets.

Problem: A customer might send 100 requests just before the minute ends and another 100 immediately after the reset.

This can result in 200 requests within a very short period.

Sliding Window

It tracks requests over a rolling time interval.

For example, at 12:00:45, the system checks the number of requests during the previous 60 seconds.

This provides smoother and more accurate rate limiting.

Difference

Fixed Window | Sliding Window
Simple implementation | More complex
Lower storage requirements | Potentially higher storage requirements
Can allow boundary bursts | Handles boundary bursts better
Fixed time intervals | Rolling time interval

Interview answer: Fixed Window is suitable for simple rate-limiting requirements. Sliding Window is preferable when we need more accurate control over requests in a rolling time period.

9. Why is constructor injection preferred over field injection?

Spring supports three common dependency injection approaches:

- Constructor injection.
- Setter injection.
- Field injection.

Field injection

java

@Service
public class OrderService {

    @Autowired
    private PaymentService paymentService;
}

Problems:

- Difficult to unit test without Spring.
- Dependencies are hidden.
- Fields cannot be declared final.
- Makes dependencies less explicit.

Constructor injection

java

@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}

Advantages:

1. Dependencies are clearly visible.
2. Supports immutable fields using final.
3. Easier unit testing.
4. Makes required dependencies explicit.
5. Helps identify circular dependencies.
6. No need for @Autowired when there is only one constructor.

Unit testing example

java

@Test
void testOrder() {

    PaymentService paymentService =
            Mockito.mock(PaymentService.class);

    OrderService orderService =
            new OrderService(paymentService);

    // Test business logic
}

Interview answer: I prefer constructor injection because it makes dependencies explicit, supports immutability, and improves testability. I use setter injection for optional dependencies or dependencies that need to be changed after construction.

10. What is the difference between @ControllerAdvice and @RestControllerAdvice?

Both annotations are used for centralized exception handling across controllers.

@ControllerAdvice

It provides centralized exception handling, model attributes, and data binding support across controllers.

It is commonly used in traditional Spring MVC applications that return views.

Example:

java

@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public String handleException(Exception ex) {
        return "error";
    }
}

Here, the returned string can represent a view name.

@RestControllerAdvice

It is a specialized version of @ControllerAdvice.

It combines:

- @ControllerAdvice
- @ResponseBody

It automatically serializes returned objects into the HTTP response body.

Example:

java

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleException(
            Exception ex) {

        return ResponseEntity
                .status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Something went wrong");
    }
}

Difference

@ControllerAdvice | @RestControllerAdvice
Centralized controller advice | Centralized REST controller advice
Does not automatically apply @ResponseBody | Automatically applies @ResponseBody
Commonly used with MVC views | Commonly used with REST APIs
Returned strings can represent view names | Returned objects become response bodies

Interview answer: For REST APIs, I generally use @RestControllerAdvice because it automatically serializes exception responses into JSON rather than treating returned values as view names.

Final interview revision sheet

1

@Async vs CompletableFuture

Spring asynchronous execution vs Java asynchronous composition

2

Tomcat thread exhaustion

Thread pool, backlog, timeouts, scaling

3

@Primary vs @Qualifier

Default bean vs explicitly selected bean

4

N+1 query problem

JOIN FETCH, EntityGraph, batch fetching

5

HikariCP pool sizing

Database capacity and connection management

6

MVC vs WebFlux

Blocking vs non-blocking processing

7

Circuit Breaker

CLOSED, OPEN, HALF_OPEN

8

Rate limiting

Fixed Window vs Sliding Window

9

Constructor injection

Immutability and testability

10

ControllerAdvice

Centralized REST exception handling

Practice tip

For a 3–5 year Java/Spring Boot developer interview, prepare to explain each topic with:

- One real-world scenario.
- One working code example.
- One advantage and one limitation.
- One production issue you might encounter.

Most important topics to practice deeply: N+1 queries, CompletableFuture, thread pools, HikariCP, Circuit Breaker, Redis rate limiting, and global exception handling. These are especially useful for scenario-based microservices interviews.

