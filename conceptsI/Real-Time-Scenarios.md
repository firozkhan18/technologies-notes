Absolutely. For a **senior Java/Spring Boot microservices interview**, scenario-based questions are much more valuable than "what is `@Autowired`?" questions. Interviewers typically test whether you can **design, debug, scale, secure, and evolve a distributed system**.

Below is a deep interview set organized from architecture → Spring Boot → data → resilience → messaging → security → observability → design patterns.

# 1\. Microservices Architecture — Scenario Questions

### Q1. Your Product Service is working, but Inventory Service is down. A customer tries to place an order. What should happen?

A strong answer should discuss:

```
Order
  ↓
Inventory
  ↓
Payment
```

You should **not** make the entire system unavailable simply because Inventory is temporarily unavailable.

Discuss:

- timeout
- retry
- circuit breaker
- fallback
- idempotency
- reservation
- eventual consistency
- order states

A good design:

```
POST /orders

        Order Service
             |
             | reserve stock
             ↓
       Inventory Service
             |
       ┌─────┴─────┐
       |           |
    success      timeout
       |           |
       ↓           ↓
   CONFIRMED    PENDING
```

The order could initially become:

```
PENDING_INVENTORY
```

rather than immediately returning failure.

**Patterns:**

- Circuit Breaker
- Saga
- State Pattern
- Retry Pattern

---

### Q2. Product Service has 10 million products. Your API currently returns all products. What would you change?

Expected discussion:

```
GET /products
```

should become something like:

```
GET /products?page=0&size=20&sort=price,asc
```

Use:

- pagination
- sorting
- filtering
- database indexes
- projections
- caching
- cursor pagination for very large datasets

Spring Data:

```
Page<Product> findAll(Pageable pageable);
```

For search-heavy systems:

```
Product DB
    ↓
Search indexing
    ↓
Elasticsearch/OpenSearch
```

Patterns:

- Repository
- CQRS
- Cache-Aside

---

# 2\. Service-to-Service Communication

### Q3. Product Service needs category information. Should Product Service call Category Service every time?

Naive architecture:

```
GET product
    ↓
Product Service
    ↓
Category Service
    ↓
return product
```

This creates:

- network dependency
- latency
- cascading failures
- availability problems

Better alternatives:

### Option 1 — Store category ID

```
Product
---------
id
name
categoryId
```

Fetch category only when required.

### Option 2 — Local read model

```
Category Service
      |
      | CategoryUpdated
      ↓
 Message Broker
      ↓
Product read model
```

### Option 3 — API composition

An API Gateway/BFF combines responses.

Patterns:

- API Gateway
- CQRS
- Event-Driven Architecture
- Local Read Model

---

# 3\. REST vs Messaging

### Q4. When would you use REST and when Kafka/RabbitMQ?

Use REST when you need immediate response:

```
GET Product
GET Category
```

Use messaging when immediate coupling isn't necessary:

```
OrderCreated
ProductCreated
PaymentCompleted
InventoryReserved
```

Example:

```
Order Service
      |
      | OrderCreated
      ↓
    Kafka
      |
 ┌────┼─────────┐
 ↓    ↓         ↓
Inventory Payment Notification
```

Advantages:

- loose coupling
- asynchronous processing
- replay
- scalability

But discuss:

- duplicate messages
- ordering
- consumer failures
- idempotency
- dead-letter queues
- eventual consistency

---

# 4\. Saga Pattern

### Q5. Explain a real-world Saga scenario.

Suppose checkout requires:

```
Order
Inventory
Payment
```

Successful flow:

```
Order Created
     ↓
Inventory Reserved
     ↓
Payment Completed
     ↓
Order Confirmed
```

What if payment fails?

You need compensation:

```
Order Created
     ↓
Inventory Reserved
     ↓
Payment FAILED
     ↓
Release Inventory
     ↓
Cancel Order
```

This is a Saga.

## Choreography

Services react to events:

```
OrderCreated
     ↓
Inventory
     ↓
InventoryReserved
     ↓
Payment
     ↓
PaymentFailed
     ↓
InventoryReleased
```

## Orchestration

A central orchestrator controls the workflow:

```
        Order Saga
            |
     ┌──────┼──────┐
     ↓      ↓      ↓
Inventory Payment Notification
```

For complex business processes, **orchestration is often easier to reason about**.

---

# 5\. Database Per Service

### Q6. Why shouldn't multiple microservices share the same database?

Bad:

```
Product Service ──┐
Inventory Service ├──→ ecommerce DB
Order Service ────┘
```

Problems:

- tight coupling
- schema dependency
- difficult deployments
- transaction coupling
- ownership ambiguity

Better:

```
Product ───→ product_db
Inventory ─→ inventory_db
Order ─────→ order_db
Payment ───→ payment_db
```

Each service owns its data.

---

# 6\. Distributed Transactions

### Q7. You need to update Order DB and Inventory DB atomically. Can `@Transactional` do this?

Normally:

```
@Transactional
public void placeOrder() {
    orderRepository.save(order);
    inventoryRepository.save(inventory);
}
```

doesn't magically create one transaction across independent service databases.

Discuss:

- distributed transactions
- 2PC
- Saga
- eventual consistency

In modern microservices, Saga is generally preferred over tightly coupled distributed transactions.

---

# 7\. Outbox Pattern

### Q8. You save an Order successfully, but publishing `OrderCreated` to Kafka fails. What happens?

Bad implementation:

```
orderRepository.save(order);

kafkaTemplate.send("order-created", event);
```

Possible result:

```
DB = success
Kafka = failure
```

Now other services don't know the order exists.

Use **Transactional Outbox**:

```
Order DB
----------------
orders
outbox_events
```

Same DB transaction:

```
BEGIN

INSERT order
INSERT outbox_event

COMMIT
```

Then a publisher reads:

```
outbox_events
       ↓
Kafka
```

This is one of the most important senior-level microservices patterns.

---

# 8\. Idempotency

### Q9. Payment API receives the same request twice. How do you prevent duplicate payment?

Client sends:

```
Idempotency-Key: abc-123
```

Store:

```
idempotency_key
----------------
abc-123
```

Before processing:

```
Does abc-123 already exist?
       |
   ┌───┴───┐
  yes      no
   |        |
return    process
existing
result
```

Patterns:

- Idempotent Consumer
- Idempotency Key
- Unique database constraint

---

# 9\. Retry

### Q10. Your Product Service calls Inventory Service and receives 500\. Should you retry?

Not blindly.

Retry appropriate transient failures:

```
timeout
connection failure
503
```

Avoid retrying:

```
400
401
403
404
```

Also use:

```
exponential backoff
+
jitter
+
maximum attempts
```

Example:

```
1 sec
2 sec
4 sec
8 sec
```

Without limits, retry storms can make the outage worse.

---

Yes, but not blindly. Whether you should retry depends on the reason for the HTTP 500 and whether the operation is idempotent.

In microservices, an HTTP 500 does not necessarily mean the operation failed completely.

## 1\. Real-world scenario

Suppose Product Service calls Inventory Service to reserve 5 items.

text

```text
Product Service
      |
      | POST /inventory/reserve
      v
Inventory Service
      |
      | Updates inventory successfully
      |
      X Server crashes before response
      |
Product Service receives HTTP 500
```

Now Product Service doesn't know whether inventory was reserved or not.

If Product Service retries blindly, inventory might be deducted twice.

This is called a duplicate operation problem.

## 2. Should you retry?

| Situation | Retry? |
| --- | --- |
| HTTP 400 Bad Request | No |
| HTTP 401 Unauthorized | No, fix authentication |
| HTTP 403 Forbidden | No |
| HTTP 404 Not Found | Usually no |
| HTTP 409 Conflict | Usually no; handle business conflict |
| HTTP 429 Too Many Requests | Yes, respect Retry-After |
| HTTP 500 Internal Server Error | Depends |
| HTTP 502 Bad Gateway | Usually yes |
| HTTP 503 Service Unavailable | Yes |
| HTTP 504 Gateway Timeout | Yes, with idempotency |

Important: Even HTTP 500 can happen after the business operation has successfully completed.

## 3\. How to implement safe retry in Spring Boot?

Use Spring Retry or Resilience4j.

Example using Resilience4j:

java

```java
@Retry(name = "inventoryService")
public InventoryResponse reserveStock(
        ReserveRequest request) {

    return inventoryClient.reserveStock(request);
}
```

Configuration:

yaml

```yaml
resilience4j:
  retry:
    instances:
      inventoryService:
        maxAttempts: 3
        waitDuration: 1s
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
```

This configuration is illustrative; production code should also configure which exceptions and response statuses are retryable.

## 4\. Most important: Use Idempotency Key

Generate a unique request ID for every inventory reservation operation.

Product Service:

java

```java
String idempotencyKey = UUID.randomUUID().toString();

InventoryResponse response =
    inventoryClient.reserveStock(
        idempotencyKey,
        request
    );
```

Feign client:

java

```java
@PostMapping("/inventory/reserve")
InventoryResponse reserveStock(
    @RequestHeader("Idempotency-Key") String key,
    @RequestBody ReserveRequest request
);
```

Inventory Service:

java

```java
@Transactional
public InventoryResponse reserveStock(
        String key,
        ReserveRequest request) {

    return idempotencyRepository.findById(key)
        .map(IdempotencyRecord::getResponse)
        .orElseGet(() -> {

            // Reserve inventory

            InventoryResponse response =
                performReservation(request);

            // Save key and response in same transaction

            return response;
        });
}
```

This is simplified pseudocode: production implementation must enforce a unique key constraint, handle concurrent requests with the same key, and persist the reservation result atomically with the idempotency record.

Now, even if Product Service retries the same request, Inventory Service returns the previous result instead of deducting stock again.

## 5. What if Inventory Service is completely down?

Use the Circuit Breaker pattern.

With Resilience4j:

java

```java
@CircuitBreaker(
    name = "inventoryService",
    fallbackMethod = "inventoryFallback"
)
public InventoryResponse reserveStock(
        ReserveRequest request) {

    return inventoryClient.reserveStock(request);
}
```

Fallback:

java

```java
public InventoryResponse inventoryFallback(
        ReserveRequest request,
        Exception ex) {

    throw new ServiceUnavailableException(
        "Inventory service temporarily unavailable"
    );
}
```

The circuit breaker prevents continuously calling an unhealthy service.

## 6\. Ideal architecture

Product Service

Resilience4j

Retry + Circuit Breaker + Timeout

Inventory Service

Idempotency Key + Database Transaction

Inventory Database

## 7\. Strong Interview Answer

You can answer the interviewer like this:

"Yes, I would retry transient failures, but I would not blindly retry every HTTP 500 response.

First, I would consider whether the failure is transient and whether the operation might already have been executed.

For inventory reservation, I would implement an idempotency key so that duplicate requests do not reserve stock multiple times.

I would use Resilience4j Retry with exponential backoff, configure timeouts, and use a Circuit Breaker to prevent cascading failures.

For non-retryable business errors, such as insufficient inventory, I would return the appropriate error instead of retrying.

If the outcome is uncertain even after retries, I would reconcile the reservation status rather than assume it failed."

Senior-level interview takeawayRemember this golden rule:

Retry handles transient failures. Idempotency handles duplicate execution. Circuit Breaker handles unhealthy services.

All three solve different problems.

# 10\. Circuit Breaker

### Q11. Inventory Service is down and Product Service keeps calling it. What happens?

Without circuit breaker:

```
Product
 ↓
Inventory ❌
 ↓
timeout
 ↓
retry
 ↓
timeout
 ↓
retry
```

Eventually Product becomes unhealthy too.

Circuit breaker:

```
CLOSED
  ↓ failures
OPEN
  ↓ timeout period
HALF_OPEN
  ↓ successful
CLOSED
```

With Resilience4j in Spring Boot:

```
@CircuitBreaker(
    name = "inventory",
    fallbackMethod = "inventoryFallback"
)
public InventoryResponse checkInventory(...) {
    ...
}
```

Know the three states very well.

If Inventory Service is down and Product Service keeps calling it, this can cause a Cascading Failure in a microservices architecture.

The solution is the Circuit Breaker Pattern, commonly implemented using Resilience4j in Spring Boot.

## 1. What happens without a Circuit Breaker?

Suppose Product Service continuously calls Inventory Service.

Product Service

1,000 requests per second

Inventory Service

DOWNRequests keep failing

Product Service resources

Threads waiting, connection pools occupied, retries increasing

Problems:

1. Product Service threads become blocked.
2. HTTP connections remain occupied until timeout.
3. Retry attempts increase traffic.
4. Memory and CPU consumption can increase.
5. Product Service may also become unavailable.
6. Other services depending on Product Service may fail.

This is called Cascading Failure.

## 2. Solution: Circuit Breaker Pattern

Circuit Breaker prevents Product Service from continuously calling an unhealthy Inventory Service.

It has three states:

1. CLOSED

Normal

Requests are allowed to reach Inventory Service.

If failures exceed the configured threshold, the circuit opens.

2. OPEN

Fail fast

Requests are rejected immediately without calling Inventory Service.

Product Service can return a fallback response.

3. HALF-OPEN

Testing recovery

Allows a limited number of test requests.

If successful, circuit closes. If failures continue, it opens again.

## 3. Spring Boot Implementation using Resilience4j

Step 1: Add dependency

xml

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
    <version>${resilience4j.version}</version>
</dependency>
```

Step 2: Configure Circuit Breaker

yaml

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3
```

Meaning:

- Check the last 10 calls.
- Start calculating failure rate after 5 calls.
- Open circuit when failure rate reaches 50%.
- Wait 10 seconds before testing recovery.
- Allow 3 test calls in half-open state.

Step 3: Product Service

java

```java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final InventoryClient inventoryClient;

    @CircuitBreaker(
        name = "inventoryService",
        fallbackMethod = "inventoryFallback"
    )
    public InventoryResponse getInventory(Long productId) {

        return inventoryClient.getInventory(productId);
    }

    public InventoryResponse inventoryFallback(
            Long productId,
            Throwable ex) {

        return new InventoryResponse(
            productId,
            null,
            "INVENTORY_TEMPORARILY_UNAVAILABLE"
        );
    }
}
```

Here, `null` means stock is unknown, not zero. The API should not claim the product is out of stock when Inventory Service is unavailable.

## 4. What happens after implementation?

Suppose Inventory Service goes down.

| Request | Circuit state | Result |
| --- | --- | --- |
| 1 | Closed | Request fails |
| 2 | Closed | Request fails |
| 3 | Closed | Request fails |
| 4 | Closed | Request fails |
| 5 | Closed | Circuit opens if threshold is met |
| 6 | Open | Immediately rejected |
| 7 | Open | Immediately rejected |
| After 10 sec | Half-open | Test requests allowed |
| Test succeeds | Closed | Normal requests resume |

The exact transition depends on the configured failure rate and sliding window.

## 5\. Retry vs Circuit Breaker vs Rate Limiter vs Bulkhead

This is a very common interview question.

| Pattern | Purpose |
| --- | --- |
| Retry | Retry temporary failures |
| Circuit Breaker | Stop calls to unhealthy services |
| Rate Limiter | Limit incoming request frequency |
| Bulkhead | Isolate resources between dependencies |
| Timeout | Stop waiting too long for a response |
| Fallback | Provide an alternative response |

These patterns solve different problems and are often combined.

## 6\. Real-world scenario: Amazon-style e-commerce

Suppose Inventory Service is down, but Product Service is healthy.

What should happen?

- Product details should still be available.
- Product images and descriptions should load.
- Inventory availability should show temporarily unavailable.
- New orders requiring stock reservation should not be confirmed without successful reservation.
- Product Service should not continuously overload Inventory Service.

This is called Graceful Degradation.

## 7\. Interview-ready answer

"If Inventory Service goes down and Product Service keeps calling it, Product Service can exhaust its threads, connection pool and other resources. This may eventually cause cascading failures.

To prevent this, I would implement the Circuit Breaker pattern using Resilience4j.

Initially, the circuit is CLOSED. When the failure threshold is reached, it transitions to OPEN and rejects further calls immediately.

After a configured wait duration, it moves to HALF-OPEN and allows a few test requests.

If Inventory Service recovers, the circuit closes. Otherwise, it opens again.

I would combine Circuit Breaker with timeout, limited retries with exponential backoff, and Bulkhead isolation.

For business-critical operations like stock reservation, I would fail safely rather than assume inventory is available."

Remember for interviewsRetry prevents temporary failures. Circuit Breaker prevents cascading failures. Bulkhead prevents resource exhaustion. Timeout prevents indefinite waiting.

Together, these are fundamental patterns for building resilient Spring Boot microservices.

---

# 11\. Rate Limiting

### Q12. Your login API is receiving 50,000 requests/minute. What do you do?

Possible architecture:

```
Client
  ↓
API Gateway
  ↓
Rate Limiter
  ↓
Auth Service
```

Algorithms:

- Token Bucket
- Leaky Bucket
- Fixed Window
- Sliding Window

Redis is commonly used for distributed rate limiting.

---

# 12\. API Gateway

### Q13. Why use an API Gateway?

Instead of:

```
Frontend
 ↓
Product
Inventory
Order
Payment
```

use:

```
Frontend
    ↓
API Gateway
 ┌──┼───────┐
 ↓  ↓       ↓
Product Inventory Order
```

Gateway responsibilities:

- routing
- authentication
- authorization
- rate limiting
- request correlation
- TLS termination
- aggregation
- CORS

Pattern:

**API Gateway Pattern**

---

# 13\. Authentication vs Authorization

### Q14. JWT is valid, but user gets 403. Why?

Authentication:

```
Who are you?
```

Authorization:

```
Are you allowed?
```

For example:

```
JWT valid
        ↓
ROLE_USER
        ↓
POST /products
        ↓
403 Forbidden
```

because endpoint requires:

```
ROLE_ADMIN
```

Know the difference between:

```
401 Unauthorized
403 Forbidden
```

---

# 14\. JWT / Keycloak

### Q15. Your Spring Boot service receives a JWT. How does it validate it?

With:

```
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8180/realms/ecommerce
```

Spring Security obtains issuer metadata/JWK information and validates:

- signature. Inventory responds in 30 seconds. Your HTTP client timeout is 60 seconds. What happens under 1,000 concurrent
- expiration
- issuer
- claims

Request:

```
Authorization: Bearer <JWT>
```

Flow:

```
Client
  ↓
JWT
  ↓
Spring Security
  ↓
JWT validation
  ↓
SecurityContext
  ↓
Controller
```

---

# 15\. Swagger OAuth2

### Q16. Swagger's Authorize button asks for `bearerAuth`. Why doesn't it automatically authenticate with Keycloak?

Because a simple HTTP Bearer security scheme only means:

```
Enter a token manually
```

For OAuth2 login, your OpenAPI definition must declare an OAuth2 security scheme with authorization-code flow.

Conceptually:

```
Swagger UI
    ↓
Keycloak Authorization Endpoint
    ↓
Login
    ↓
Authorization Code
    ↓
Token Endpoint
    ↓
Access Token
    ↓
Swagger API calls
```

This is different from simply defining:

```
type: http
scheme: bearer
```

---

# 16\. Global Exception Handling

### Q17. Every microservice returns different error structures. How would you standardize them?

Create a common error contract:

```
{
  "success": false,
  "code": "PRODUCT_NOT_FOUND",
  "message": "Product not found",
  "path": "/api/products/10",
  "traceId": "abc-123",
  "timestamp": "2026-10-04T10:00:00Z"
}
```

Spring:

```
@RestControllerAdvice
public class GlobalExceptionHandler {
}
```

Patterns:

- Exception Translation
- Adapter
- Template Method

---

# 17\. Correlation ID

### Q18. A request passes through five services and fails. How do you trace it?

Generate:

```
X-Correlation-Id
```

at the edge.

Then:

```
Gateway
 correlationId=ABC
      ↓
Product
 correlationId=ABC
      ↓
Inventory
 correlationId=ABC
      ↓
Order
 correlationId=ABC
```

Logs:

```
2026-10-04 INFO Product request corrId=ABC
2026-10-04 INFO Inventory request corrId=ABC
2026-10-04 ERROR Order failure corrId=ABC
```

This is essential for distributed debugging.

---

# 18\. Distributed Tracing

### Q19. Correlation ID and distributed tracing — what's the difference?

Correlation ID:

```
One identifier across logs
```

Distributed tracing:

```
Trace
 ├── Gateway span
 ├── Product span
 ├── Inventory span
 └── Order span
```

Technologies:

- OpenTelemetry
- Micrometer Tracing
- Zipkin
- Jaeger

Know:

```
traceId
spanId
parentSpanId
```

---

# 19\. Caching

### Q20. Product catalog receives 10,000 reads/sec but changes rarely. What do you do?

Use Redis:

```
Client
 ↓
Product Service
 ↓
Redis
 ↓ cache miss
Database
```

Cache-aside:

```
@Cacheable("products")
public Product findById(Long id) {
    return repository.findById(id);
}
```

On update:

```
@CacheEvict(
    value = "products",
    key = "#product.id"
)
```

Discuss:

- TTL
- invalidation
- stale data
- cache stampede
- distributed cache

---

# 20\. Cache Stampede

### Q21. Redis cache expires for a highly popular product. Suddenly 10,000 requests hit PostgreSQL. How do you handle it?

Possible solutions:

- locking
- request coalescing
- randomized TTL
- cache warming
- stale-while-revalidate

This is a good senior-level question.

---

# 21\. Optimistic Locking

### Q22. Two users buy the last product simultaneously. How do you prevent overselling?

Use optimistic locking:

```
@Version
private Long version;
```

Example:

```
Stock = 1

Transaction A reads 1
Transaction B reads 1

A updates → success
B updates → OptimisticLockException
```

Alternative:

```
UPDATE inventory
SET quantity = quantity - 1
WHERE sku = ?
AND quantity > 0;
```

Check affected rows:

```
1 → success
0 → insufficient stock
```

This is often an excellent practical solution.

---

# 22\. Pessimistic Locking

### Q23. When would you use pessimistic locking?

For example:

```
@Lock(LockModeType.PESSIMISTIC_WRITE)
Optional<Inventory> findBySku(String sku);
```

Database locks the row while transaction runs.

But discuss:

- contention
- deadlocks
- reduced concurrency

Don't blindly use pessimistic locking everywhere.

---

# 23\. N+1 Query Problem

### Q24. Your `/products` API executes 1 \+ 100 SQL queries. Why?

Example:

```
SELECT * FROM products;

SELECT * FROM categories WHERE id=1;
SELECT * FROM categories WHERE id=2;
...
```

This is N+1.

Solutions:

- fetch join
- EntityGraph
- DTO projection
- batch fetching

Avoid blindly changing everything to `EAGER`.

---

# 24\. Lazy vs Eager

### Q25. Why can `FetchType.EAGER` be dangerous?

Because loading:

```
@ManyToOne(fetch = FetchType.EAGER)
private Category category;
```

may cause unnecessary database queries and larger object graphs.

In microservices, DTO projections are often better than returning entities directly.

---

# 25\. JPA Entity vs DTO

### Q26. Why shouldn't controllers return JPA entities?

Because entities contain:

- persistence relationships
- lazy collections
- internal fields
- implementation details

Returning entities can cause:

```
serialization problems
N+1
recursive relationships
data leakage
```

Use:

```
Entity
 ↓
Mapper
 ↓
DTO
 ↓
Controller
```

This is the **Data Transfer Object Pattern**.

---

# 26\. Your Category Problem

You actually encountered a classic Hibernate issue:

```
object references an unsaved transient instance
Category.parentCategory
```

Because you were doing effectively:

```
Category.builder()
    .parentCategory(
        Category.builder()
            .categoryId(parentCategoryDto.getCategoryId())
            .build()
    )
    .build();
```

You're constructing a new transient `Category` instead of referencing an existing managed entity.

A better approach:

```
Category parent = null;

if (dto.getParentCategoryDto() != null &&
    dto.getParentCategoryDto().getCategoryId() != null) {

    parent = categoryRepository
        .findById(dto.getParentCategoryDto().getCategoryId())
        .orElseThrow(...);
}

category.setParentCategory(parent);
```

This is a very realistic interview scenario.

---

# 27\. Design Patterns You Should Know

For Spring Boot microservices, focus on these.

| Pattern | Where you'd use it |
| --- | --- |
| Repository | Database access |
| Service Layer | Business logic |
| DTO | API contracts |
| Factory | Object creation |
| Strategy | Multiple business algorithms |
| Builder | Complex object construction |
| Adapter | External APIs |
| Facade | Simplify complex subsystem |
| Proxy | Spring AOP/security/transactions |
| Template Method | Common workflow |
| Chain of Responsibility | Filters/security |
| Observer | Events |
| State | Order/payment states |
| Saga | Distributed transactions |
| Circuit Breaker | Service failures |
| Retry | Transient failures |
| Outbox | Reliable event publishing |
| CQRS | Separate read/write models |
| API Gateway | Central entry point |
| Cache-Aside | Redis caching |

---

# 28\. Strategy Pattern Scenario

### Q27. Your payment service supports Stripe, PayPal and Razorpay. How do you avoid a giant `if/else`?

Bad:

```
if (type.equals("STRIPE")) {
   ...
} else if (type.equals("PAYPAL")) {
   ...
} else if (type.equals("RAZORPAY")) {
   ...
}
```

Use Strategy:

```
public interface PaymentStrategy {

    PaymentResponse pay(PaymentRequest request);
}
```

Implement:

```
StripePaymentStrategy
PaypalPaymentStrategy
RazorpayPaymentStrategy
```

Then:

```
@Service
public class PaymentService {

    private final Map<String, PaymentStrategy> strategies;
}
```

This demonstrates **Open/Closed Principle**.

---

# 29\. Factory Pattern Scenario

### Q28. How do you select the correct payment strategy?

Factory:

```
@Component
public class PaymentStrategyFactory {

    private final Map<String, PaymentStrategy> strategies;

    public PaymentStrategy getStrategy(String type) {
        return strategies.get(type);
    }
}
```

Flow:

```
Payment Request
      ↓
Payment Factory
      ↓
Stripe Strategy
      ↓
Stripe API
```

---

# 30\. Adapter Pattern

### Q29. Stripe returns one response format and PayPal returns another. How does your service expose one common response?

External:

```
StripeResponse
PayPalResponse
```

Your application:

```
PaymentResponse
```

Adapters:

```
StripeAdapter
PayPalAdapter
```

```
External API
    ↓
Adapter
    ↓
Common domain model
```

---

# 31\. State Pattern

### Q30. Your Order can have 10 different statuses. How do you avoid hundreds of `if` statements?

States:

```
CREATED
 ↓
PAYMENT_PENDING
 ↓
PAID
 ↓
INVENTORY_RESERVED
 ↓
CONFIRMED
 ↓
SHIPPED
 ↓
DELIVERED
```

Invalid transitions should be rejected.

Example:

```
DELIVERED → PAYMENT_PENDING
```

should not be possible.

State Pattern can encapsulate transition rules.

---

# 32\. SOLID Interview Scenario

### Q31. A ProductService class has 2,000 lines and handles:

```
validation
database
pricing
inventory
notification
payment
logging
```

What's wrong?

Multiple violations of:

**Single Responsibility Principle**

Refactor:

```
ProductService
ProductValidator
ProductRepository
PricingService
InventoryClient
NotificationService
```

Also discuss:

- Dependency Inversion
- Open/Closed
- Interface Segregation
- Liskov Substitution

---

# 33\. Failure Scenario

### Q32. Inventory responds in 30 seconds. Your HTTP client timeout is 60 seconds. What happens under 1,000 concurrent requests?

You potentially exhaust:

```
Tomcat threads
HTTP connection pool
memory
database connections
```

Eventually:

```
Inventory slow
 ↓
Product slow
 ↓
Gateway slow
 ↓
Entire system degraded
```

Solution:

```
short timeout
+
bulkhead
+
circuit breaker
+
bounded connection pool
```

This is a very important distributed-systems concept.

---

# 34\. Bulkhead Pattern

Separate resources:

```
Product calls
 ├── connection pool A
 │
Payment calls
 ├── connection pool B
 │
Inventory calls
 └── connection pool C
```

If Inventory becomes slow, it shouldn't consume all resources needed by Payment.

This is the **Bulkhead Pattern**.

---

# 35\. Dead Letter Queue

### Q33. Kafka consumer keeps failing to process an event. What happens?

Don't retry forever.

```
Kafka
 ↓
Consumer
 ↓ failure
Retry
 ↓
Retry
 ↓
Retry
 ↓
DLQ
```

DLQ allows operators to inspect and replay failed messages.

---

# 36\. Exactly Once

### Q34. Does Kafka guarantee your business operation executes exactly once?

Be careful.

Messaging systems can provide various delivery guarantees, but your **business operation** still needs idempotency.

Assume:

```
at-least-once delivery
```

and design consumers to tolerate duplicates.

---

# 37\. Kubernetes Scenario

### Q35. Product Service has three replicas. Where should session state be stored?

Avoid:

```
Pod A
 └── session
```

because next request may hit:

```
Pod B
```

Use:

- stateless JWT
- Redis/session store if server-side sessions are necessary

This is why stateless microservices scale more easily.

---

# 38\. Health Checks

### Q36. What's the difference between liveness and readiness?

**Liveness:**

```
Is the application alive?
```

**Readiness:**

```
Can this instance receive traffic?
```

For example:

```
Application running
Database unavailable
```

The application may be alive but should potentially be marked **not ready** depending on the dependency and architecture.

Spring Boot Actuator is commonly used.

---

# 39\. Graceful Shutdown

You already have:

```
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

Interview question:

### Q37. What happens when Kubernetes sends SIGTERM?

A good answer:

```
SIGTERM
  ↓
Pod stops accepting new traffic
  ↓
Existing requests complete
  ↓
Grace period
  ↓
Application terminates
```

This prevents requests from being abruptly terminated during deployment.

---

# 40\. Database Migration

### Q38. Why Liquibase/Flyway instead of `ddl-auto=update` in production?

`ddl-auto=update` is convenient during development but dangerous as the primary production migration strategy.

Prefer:

```
Liquibase/Flyway
      ↓
Versioned schema changes
      ↓
CI/CD
      ↓
Production
```

Example:

```
001-create-product
002-add-sku-index
003-add-category
004-add-price
```

Every environment gets controlled schema evolution.

---

# 41\. Your Current Liquibase Issue

Your Product Service had:

```
liquibase:
  enabled: true
  change-log: classpath:db/changelog/db.changelog-master.yaml
```

but the master file only contained:

```
databaseChangeLog:
  - changeSet:
      id: product-service-0001-bootstrap
      author: codex
      changes:
        - sql:
            sql: SELECT 1;
```

So Liquibase was successfully running but **wasn't creating `categories` or `products`**.

That's an excellent interview scenario:

> "Liquibase is healthy and application starts, but tables don't exist. How do you debug it?"

Answer:

1. Verify datasource URL.
2. Verify active profile.
3. Verify Liquibase master path.
4. Inspect changelog includes.
5. Check `databasechangelog`.
6. Check actual schema.
7. Check migration logs.
8. Check whether migrations are being executed against the expected database.

---

# 42\. Senior-Level System Design Question

## Design an E-commerce Checkout System

You could be asked:

> Design Product, Inventory, Cart, Order, Payment and Notification microservices.

A strong architecture:

```
                         ┌───────────────┐
                         │   Frontend    │
                         └───────┬───────┘
                                 │
                                 ↓
                         ┌───────────────┐
                         │ API Gateway   │
                         └───────┬───────┘
                                 │
             ┌───────────────────┼───────────────────┐
             ↓                   ↓                   ↓
       Product Service      Cart Service       Order Service
             │                   │                   │
       product_db             cart_db             order_db
                                                     │
                              ┌──────────────────────┼─────────────┐
                              ↓                      ↓             ↓
                       Inventory Service       Payment Service Notification
                              │                      │
                        inventory_db            payment_db
                              │
                              └────────── Kafka ─────┘
```

Important flows:

### Product creation

```
POST /products
      ↓
Product Service
      ↓
product_db
      ↓
ProductCreated
      ↓
Kafka
      ↓
Inventory Service
      ↓
inventory_db
```

### Checkout

```
POST /orders
      ↓
Order Service
      ↓
Inventory reservation
      ↓
Payment
      ↓
Order confirmation
      ↓
OrderConfirmed event
      ↓
Notification
```

Failure:

```
Payment FAILED
      ↓
Release inventory
      ↓
Cancel order
```

Patterns involved:

```
API Gateway
Repository
DTO
Strategy
Factory
Adapter
Circuit Breaker
Retry
Bulkhead
Saga
Outbox
Idempotency
CQRS
Event-Driven Architecture
Cache-Aside
State
Observer
```

---

# 43\. Questions You Should Be Able to Answer Without Preparation

For a senior Spring Boot microservices interview, make sure you can explain these deeply:

### Spring Boot

- How does Spring Boot auto-configuration work?
- What happens during application startup?
- `@Component` vs `@Service` vs `@Repository`
- `@Bean` vs `@Component`
- Spring profiles
- Configuration properties
- Actuator
- graceful shutdown
- virtual threads
- Spring Security filter chain
- `@Transactional`
- transaction propagation
- isolation levels

### Microservices

- Database-per-service
- API Gateway
- Service Discovery
- REST vs Kafka
- synchronous vs asynchronous communication
- Saga
- Outbox
- CQRS
- eventual consistency
- idempotency
- distributed transactions
- circuit breaker
- retry
- timeout
- bulkhead
- rate limiting

### Database

- indexing
- composite indexes
- optimistic locking
- pessimistic locking
- N+1
- pagination
- connection pools
- transaction isolation
- deadlocks
- database migrations

### Security

- OAuth2
- JWT
- Keycloak
- access token vs refresh token
- authentication vs authorization
- 401 vs 403
- RBAC
- CORS
- CSRF
- service-to-service authentication

### Messaging

- Kafka partitions
- consumer groups
- offsets
- ordering
- retries
- DLQ
- idempotent consumers
- at-most-once
- at-least-once
- exactly-once semantics
- schema evolution

### Design Patterns

Prioritize:

```
Strategy
Factory
Builder
Adapter
Facade
Proxy
Template Method
Observer
State
Repository
DTO
Saga
Outbox
Circuit Breaker
Bulkhead
CQRS
API Gateway
```

The biggest difference between a **mid-level** and **senior** answer is usually not knowing the names of these patterns. It's being able to explain **why you chose one, what failure it prevents, what trade-off it introduces, and what happens when the dependency/database/message broker fails**.

---
Certainly! Below is a set of interview questions and answers tailored to the job description of a Lead Java Engineer,
focusing on the key skills and responsibilities mentioned.

---

### **1. Question:**

**Can you explain the core principles of microservices architecture and how it differs from a monolithic architecture?**

**Answer:**
Microservices architecture breaks down an application into small, independent services that are loosely coupled and can
be developed, deployed, and scaled independently. Each service typically handles a specific business function and
communicates with other services via APIs.

**Key Differences from Monolithic Architecture:**

- **Modularity:** Microservices are modular and can be developed and deployed independently, whereas monolithic
  applications are tightly coupled, making them harder to manage and scale.
- **Scalability:** Microservices allow individual components to be scaled independently based on their needs, while in a
  monolithic architecture, scaling requires scaling the entire application.
- **Development Speed:** Microservices enable teams to work on different services simultaneously, potentially speeding
  up development, while monolithic applications often require coordination across the whole codebase.
- **Technology Diversity:** Different microservices can use different technologies and languages, whereas monolithic
  applications are usually built with a single technology stack.

---

### **2. Question:**

**Describe your experience with creating a streaming data pipeline using Kafka. What are the key considerations when
designing such a pipeline?**

**Answer:**
In my experience with Kafka, I've implemented streaming data pipelines that handle real-time data ingestion, processing,
and delivery. The key considerations for designing a Kafka-based streaming data pipeline include:

- **Topic Design:** Properly design topics based on data types and consumer needs to ensure efficient data processing
  and retrieval.
- **Partitioning:** Use partitioning to enable parallel processing and ensure high throughput. The number of partitions
  should be based on the volume of data and the need for parallelism.
- **Replication:** Configure replication to ensure fault tolerance and high availability. Ensure that replication
  factors are set to meet the desired level of durability.
- **Consumer Groups:** Use consumer groups to distribute the workload and achieve horizontal scaling. Ensure proper
  handling of offsets to avoid data loss or duplication.
- **Data Schema:** Implement a consistent schema for data to ensure compatibility and ease of processing across
  different services.
- **Error Handling:** Design mechanisms for handling errors and retries to ensure reliability and robustness of the
  pipeline.

---

### **3. Question:**

**How do you implement and manage CI/CD pipelines in your projects? What tools and practices do you use?**

**Answer:**
In my projects, I implement CI/CD pipelines to automate the build, test, and deployment processes. The tools and
practices I use include:

- **CI/CD Tools:** Jenkins, GitLab CI, or GitHub Actions for orchestrating the CI/CD processes.
- **Version Control Integration:** Integrate with version control systems (e.g., Git) to trigger builds on code commits.
- **Automated Testing:** Incorporate unit, integration, and end-to-end tests to ensure code quality before deployment.
- **Build Automation:** Use build tools like Maven or Gradle to automate the build process.
- **Deployment Automation:** Deploy applications using tools like Docker, Kubernetes, or cloud-native solutions such as
  AWS CodeDeploy.
- **Configuration Management:** Use configuration management tools like Ansible or Terraform for environment setup and
  management.
- **Monitoring and Alerts:** Implement monitoring and alerting to track the health of deployments and quickly address
  issues.

---

### **4. Question:**

**Explain the key concepts of Spring Boot and how it facilitates microservices development.**

**Answer:**
Spring Boot simplifies the development of Spring-based applications by providing:

- **Auto-Configuration:** Automatically configures Spring application context based on the dependencies in the
  classpath, reducing boilerplate configuration.
- **Standalone Applications:** Allows creating standalone applications that can be run independently with an embedded
  server (e.g., Tomcat, Jetty).
- **Production-Ready Features:** Provides features such as health checks, metrics, and application monitoring
  out-of-the-box.
- **Spring Initializr:** A web-based tool to generate Spring Boot projects with pre-configured dependencies.
- **Microservices Support:** Facilitates the development of microservices with support for building RESTful APIs,
  integrating with databases, and configuring service discovery and load balancing (e.g., via Spring Cloud).

---

### **5. Question:**

**Can you discuss your approach to handling multi-threading and concurrency issues in Java applications?**

**Answer:**
Handling multi-threading and concurrency in Java involves understanding and using various concurrency utilities provided
by the Java standard library. My approach includes:

- **Using Concurrent Collections:** Utilize thread-safe collections like `ConcurrentHashMap` and `CopyOnWriteArrayList`
  to manage shared data.
- **Executor Framework:** Use `ExecutorService` to manage and control thread pools and task execution, avoiding manual
  thread management.
- **Synchronization:** Apply synchronization techniques (e.g., `synchronized` blocks or methods) to protect shared
  resources and avoid race conditions.
- **Locks and Conditions:** Use `ReentrantLock` and `Condition` objects for more fine-grained control over thread
  synchronization compared to synchronized blocks.
- **Avoiding Deadlocks:** Be cautious of potential deadlocks by ensuring proper ordering of lock acquisitions and
  avoiding nested locks.
- **Atomic Operations:** Use `AtomicInteger`, `AtomicLong`, and other atomic classes to perform lock-free thread-safe
  operations on single variables.

---

### **6. Question:**

**What are some best practices for designing RESTful APIs, and how do you ensure that they are both effective and
efficient?**

**Answer:**
Best practices for designing RESTful APIs include:

- **Resource-Oriented Design:** Focus on resources (e.g., `/users`, `/orders`) and use HTTP methods (GET, POST, PUT,
  DELETE) to represent actions on these resources.
- **Statelessness:** Ensure that each API request contains all necessary information for processing, and avoid
  maintaining server-side state between requests.
- **Use of HTTP Status Codes:** Return appropriate HTTP status codes to indicate the result of the request (e.g., 200
  OK, 201 Created, 404 Not Found).
- **Versioning:** Include versioning in the API (e.g., `/api/v1/resources`) to handle changes and backward
  compatibility.
- **Pagination and Filtering:** Implement pagination and filtering for endpoints that return large datasets to improve
  performance and usability.
- **Documentation:** Provide clear and comprehensive API documentation (e.g., using Swagger/OpenAPI) to help consumers
  understand and use the API effectively.
- **Security:** Implement security measures such as authentication (OAuth, JWT) and authorization to protect sensitive
  data and operations.

---

### **7. Question:**

**How do you approach performance tuning in a Java application? What tools and techniques do you use?**

**Answer:**
Performance tuning in Java involves identifying and resolving performance bottlenecks. My approach includes:

- **Profiling:** Use profiling tools (e.g., VisualVM, JProfiler) to identify performance issues and hotspots in the
  code.
- **Heap Dump Analysis:** Analyze heap dumps to detect memory leaks and inefficient memory usage using tools like
  Eclipse MAT.
- **Monitoring:** Implement application monitoring and logging (e.g., using ELK stack) to track performance metrics and
  identify anomalies.
- **Code Optimization:** Refactor code to improve efficiency, reduce complexity, and optimize algorithms and data
  structures.
- **Concurrency Optimization:** Tune thread pool sizes and use concurrent data structures to improve multi-threading
  performance.
- **Caching:** Implement caching strategies (e.g., using Ehcache, Redis) to reduce redundant computations and database
  access.

---

### **8. Question:**

**Describe your experience with Agile development and Scrum. How do you ensure successful implementation in a team?**

**Answer:**
My experience with Agile and Scrum includes:

- **Sprint Planning:** Participate in sprint planning meetings to define and prioritize user stories and tasks for the
  upcoming sprint.
- **Daily Stand-ups:** Facilitate or attend daily stand-ups to track progress, address roadblocks, and ensure team
  alignment.
- **Retrospectives:** Conduct retrospectives at the end of each sprint to review performance, discuss what went well,
  and identify areas for improvement.
- **Backlog Management:** Maintain and refine the product backlog to ensure that it reflects current priorities and
  project needs.
- **Collaboration:** Foster a collaborative environment where team members can share knowledge, work together, and
  address challenges proactively.

---

### **9. Question:**

**Can you provide an example of a challenging problem you solved in a distributed system?**

**Answer:**
One challenging problem I encountered was managing data consistency in a distributed microservices architecture. We had
multiple services that needed to update shared data while ensuring eventual consistency.

**Solution:**

- **Event Sourcing:** Implemented an event sourcing pattern where changes to the system state were stored as a sequence
  of events, allowing us to reconstruct the state if needed.
- **CQRS:** Used Command Query Responsibility Segregation (CQRS) to separate read and write operations, improving
  performance and consistency.
- **Distributed Transactions:** Implemented the Saga pattern to manage distributed transactions across microservices,
  ensuring that each service could participate in a long-running transaction with compensating actions for rollback.
- **Monitoring and Alerts:** Set up monitoring and alerts to detect and respond to inconsistencies or failures in
  real-time.

---

# Spring Boot Microservices: Real-Time Scenario-Based Interview Questions and Solutions

**Post Category:** Interview Preparation / Java / Spring Boot / Microservices\
**Level:** Intermediate to Advanced\
**Focus:** Real-world production scenarios, system design, debugging, coding, and senior developer interviews\
**Technology Stack:** Java 17+, Spring Boot 3.x, Spring Cloud, REST APIs, Kafka, PostgreSQL, Redis, Docker, Kubernetes, and Resilience4j

---

## Table of Contents

1. Microservices Fundamentals
2. Service Communication and API Gateway
3. Service Discovery and Load Balancing
4. Resilience and Fault Tolerance
5. Distributed Transactions and Data Consistency
6. Kafka and Event-Driven Architecture
7. Database and Performance Optimization
8. Security and Authentication
9. Monitoring, Logging, and Distributed Tracing
10. Deployment and Kubernetes
11. Real-World Coding Scenarios
12. Production Troubleshooting Scenarios
13. Advanced System Design Questions
14. Senior-Level Interview Questions
15. Common Interview Traps
16. Quick Revision Cheat Sheet

---

# 1\. Microservices Fundamentals

## Q1. Your Spring Boot application is becoming difficult to maintain. How would you decide whether to migrate it to microservices?

### Scenario

You have a monolithic application containing:

- User management
- Product catalog
- Order processing
- Payment processing
- Inventory management

A small change in the payment module requires redeploying the entire application.

### Solution

First, identify whether the monolith has genuine scaling, deployment, ownership, or maintainability problems. Microservices are not automatically better than a modular monolith.

If independent deployment and scaling are justified, divide the system into business capabilities.

text

```
                    API Gateway
                         |
          +--------------+--------------+
          |              |              |
     User Service   Product Service  Order Service
                                         |
                                  +------+------+
                                  |             |
                            Payment Service  Inventory Service
```

Each service should ideally:

- Own a clearly defined business capability.
- Have its own data ownership and persistence boundary.
- Be independently deployable.
- Communicate through explicit contracts.
- Handle failures from dependent services.
- Expose health and observability information.

### Interview Answer

"I would start by identifying bounded contexts and business capabilities. I would extract services incrementally rather than rewriting the entire application. I would also establish service contracts, monitoring, deployment automation, and failure-handling mechanisms before increasing the number of services."

**Important:** Do not create a separate microservice for every entity or database table.

## Q2. How do you design an Order Service that depends on Payment and Inventory services?

### Scenario

A customer places an order. The application must reserve inventory, process payment, and confirm the order.

### Solution

Use an explicit order state machine and a saga-style workflow.

text

```
Order Created
     |
     v
Inventory Reserved
     |
     v
Payment Processed
     |
     v
Order Confirmed
```

If payment fails:

text

```
Payment Failed
      |
      v
Release Inventory
      |
      v
Mark Order Failed
```

A possible order state model is:

java

```
public enum OrderStatus {
    PENDING,
    INVENTORY_RESERVED,
    PAYMENT_PENDING,
    CONFIRMED,
    FAILED,
    CANCELLED
}
```

The Order Service should persist state transitions and coordinate the workflow. For long-running workflows, consider a durable orchestration engine or a saga orchestrator backed by persistent storage.

### Production Considerations

- Use idempotency keys for payment requests.
- Make inventory reservation and release operations idempotent.
- Persist workflow state before acknowledging important transitions.
- Define timeouts and recovery for each step.
- Reconcile orders stuck in intermediate states.
- Never assume that a timeout means the payment failed; the payment provider may have completed the operation without returning a response.

---

# 2\. Service Communication and API Gateway

## Q3. One microservice needs to call another microservice. Would you use REST or Kafka?

### Scenario

The Order Service needs information from the Product Service and also needs to notify other services when an order is placed.

### Solution

Use synchronous communication when the caller needs an immediate response. Use asynchronous messaging when work can happen independently.

| Requirement | Recommended Approach |
| --- | --- |
| Fetch product details | REST |
| Check a current shipping quote | REST or another request-response API |
| Notify downstream services about an order | Kafka |
| Trigger email notifications | Kafka or another asynchronous mechanism |
| Process large event streams | Kafka |
| Coordinate a long-running business workflow | Saga or workflow engine |

### Example REST Client Using Spring's RestClient

java

```
@Service
public class ProductClient {

    private final RestClient restClient;

    public ProductClient(RestClient.Builder builder) {
        this.restClient = builder
                .baseUrl("http://product-service")
                .build();
    }

    public ProductDto getProduct(Long productId) {
        return restClient.get()
                .uri("/api/products/{id}", productId)
                .retrieve()
                .body(ProductDto.class);
    }
}
```

This example assumes the hostname can be resolved through your deployment environment or configured service discovery.

### Interview Answer

"I use REST when an immediate response is required and asynchronous messaging when the producer and consumer should be decoupled. I also define timeouts, error handling, retries, and idempotency for either approach."

## Q4. The API Gateway becomes a single point of failure. How would you solve it?

### Scenario

All client requests pass through Spring Cloud Gateway. When the gateway becomes unavailable, every microservice appears unavailable to clients.

### Solution

Deploy multiple gateway instances behind a load balancer.

text

```
                  Clients
                     |
                Load Balancer
                     |
             +-------+-------+
             |               |
         Gateway 1        Gateway 2
             |               |
       +-----+---------------+-----+
       |             |             |
   User Service  Order Service  Product Service
```

Recommended measures:

- Run multiple gateway replicas.
- Use health checks and readiness probes.
- Configure connection and response timeouts.
- Apply rate limiting and request-size limits.
- Avoid storing critical session state only in gateway memory.
- Monitor gateway latency, error rate, and saturation.
- Configure graceful shutdown and rolling deployments.

### Spring Cloud Gateway Example

yaml

```
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: http://order-service:8080
          predicates:
            - Path=/api/orders/**
```

The destination shown here is a logical service address in a suitable network or service-discovery environment.

**Interview Trap:** An API Gateway is not automatically highly available merely because it routes traffic to multiple backend services.

## Q5. A REST call between services is taking too long. What would you investigate?

### Scenario

The frontend calls the Order Service, which calls Inventory, Payment, and Shipping sequentially.

Each downstream call takes approximately 500 ms.

### Solution

Start with tracing and latency measurements rather than immediately adding threads.

Investigate:

- DNS and service discovery latency.
- Connection pool exhaustion.
- Database query time.
- Network latency.
- Downstream service saturation.
- Serialization overhead.
- Retry amplification.
- Sequential dependencies that could safely run in parallel.

If independent calls are involved, asynchronous composition may reduce latency.

java

```
CompletableFuture<InventoryDto> inventory =
        CompletableFuture.supplyAsync(
                () -> inventoryClient.getInventory(productId),
                ioExecutor
        );

CompletableFuture<ShippingDto> shipping =
        CompletableFuture.supplyAsync(
                () -> shippingClient.getShippingEstimate(address),
                ioExecutor
        );

CompletableFuture.allOf(inventory, shipping).join();
```

Here, `ioExecutor` is a configured executor appropriate for the workload. In production, also configure timeouts, exception handling, cancellation where appropriate, and a policy for partial failures.

Do not parallelize operations with business dependencies, such as charging a payment before the required order validation has completed.

## Q6. How do you handle API versioning when one service changes its response format?

### Scenario

The Product Service changes its response:

Old response:

json

```
{
  "productId": 10,
  "price": 100
}
```

New response:

json

```
{
  "id": 10,
  "pricing": {
    "amount": 100,
    "currency": "INR"
  }
}
```

Older consumers still expect the original format.

### Solution

Prefer backward-compatible evolution whenever possible.

- Add optional fields before removing old fields.
- Avoid renaming or changing the meaning of existing fields unexpectedly.
- Maintain contract tests for consumers.
- Use an explicit versioning strategy for breaking changes.
- Migrate consumers before removing the old contract.
- Use a compatibility period and monitor remaining old-version traffic.

Possible URL versioning:

text

```
/api/v1/products/10
/api/v2/products/10
```

Alternatively, teams may use media-type or header-based versioning.

### Interview Answer

"I prefer additive, backward-compatible changes. For breaking changes, I introduce a new contract, migrate consumers gradually, and remove the old version only after verifying that it is no longer used."

---

# 3\. Service Discovery and Load Balancing

## Q7. A service's IP address changes after deployment. How do other services find it?

### Scenario

The Order Service uses a hardcoded address:

java

```
http://192.168.1.20:8080
```

After redeployment, the Product Service gets a new IP address.

### Solution

Avoid hardcoded instance addresses.

Depending on the environment, use:

- Kubernetes Services and DNS.
- Spring Cloud service discovery, such as Eureka.
- A platform load balancer.
- DNS-based service routing.

In Kubernetes, a client can call a stable service name:

text

```
http://product-service:8080
```

Kubernetes routes traffic to ready endpoints behind that Service.

In a Spring Cloud deployment with discovery configured, a load-balanced client may use a logical service name:

java

```
RestClient client = restClientBuilder
        .baseUrl("http://product-service")
        .build();
```

This requires the appropriate Spring Cloud LoadBalancer and discovery configuration.

**Key Point:** Service discovery and load balancing solve related but different problems. Discovery identifies available instances; load balancing distributes requests among them.

## Q8. One service instance is unhealthy, but requests are still routed to it. Why?

### Scenario

The application process is running, but its database connection pool is exhausted. Clients continue receiving errors.

### Solution

Distinguish between process liveness and application readiness.

- **Liveness:** Should the process be restarted?
- **Readiness:** Can the instance safely receive traffic?
- **Startup probe:** Has the application completed startup?

Spring Boot Actuator can expose health endpoints:

text

```
/actuator/health
/actuator/health/liveness
/actuator/health/readiness
```

Example dependency:

xml

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Example Kubernetes configuration:

yaml

```
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5

livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 20
  periodSeconds: 10
```

Configure Spring Boot health groups and availability-state integration as needed. Do not make every transient dependency failure trigger an immediate restart.

---

# 4\. Resilience and Fault Tolerance

## Q9. Payment Service is down. How do you prevent the Order Service from failing completely?

### Scenario

Every order request synchronously calls Payment Service. Payment becomes unavailable, causing requests to accumulate and threads to become exhausted.

### Solution

Apply several complementary controls.

- Connection and response timeouts.
- Bounded retries for transient errors.
- Circuit breaker.
- Bulkhead isolation.
- Graceful degradation where business rules permit it.
- Durable queuing or a saga for workflows that can continue asynchronously.

### Example Resilience4j Configuration

yaml

```
resilience4j:
  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 20
        minimumNumberOfCalls: 10
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
  retry:
    instances:
      paymentService:
        maxAttempts: 3
        waitDuration: 200ms
```

Example service:

java

```
@Service
public class PaymentServiceClient {

    @CircuitBreaker(name = "paymentService")
    @Retry(name = "paymentService")
    public PaymentResponse charge(PaymentRequest request) {
        return callPaymentProvider(request);
    }

    private PaymentResponse callPaymentProvider(
            PaymentRequest request) {
        // Call the payment provider using a configured HTTP client.
        throw new UnsupportedOperationException(
                "Implement the actual provider integration");
    }
}
```

The example assumes the relevant Resilience4j Spring integration is installed and configured.

### Important Production Detail

Retrying a payment operation can accidentally charge a customer twice. Use provider-supported idempotency keys and distinguish retryable failures from permanent failures.

Do not blindly retry every HTTP 4xx or 5xx response.

## Q10. What is the difference between a timeout, retry, circuit breaker, and bulkhead?

| Mechanism | Purpose | Example |
| --- | --- | --- |
| Timeout | Limits how long a request may wait | Stop waiting after 2 seconds |
| Retry | Reattempts eligible transient failures | Retry a temporary network error |
| Circuit breaker | Temporarily blocks calls to an unhealthy dependency | Fail fast when payment repeatedly fails |
| Bulkhead | Limits resource consumption by one workload | Restrict concurrent payment calls |

These mechanisms complement each other.

A retry without a timeout may wait too long. A retry without a circuit breaker can amplify an outage. A circuit breaker without appropriate monitoring may open too aggressively or remain open longer than necessary.

## Q11. A downstream service is slow, and your retry mechanism makes the problem worse. Why?

### Scenario

An Inventory Service normally responds in 100 ms. During an incident, it takes 5 seconds. The Order Service retries each failed request three times.

### Solution

Retries multiply traffic precisely when the dependency is overloaded.

Use:

- Strict request deadlines.
- Exponential backoff.
- Randomized jitter.
- Limited retry attempts.
- Retry budgets.
- Circuit breakers.
- Separate concurrency limits.
- Monitoring for retry rate and downstream saturation.

For example, a retry policy might use increasing delays rather than immediately repeating the request.

text

```
Initial attempt
      |
      v
Failure
      |
      v
Wait 200 ms + jitter
      |
      v
Retry
      |
      v
Wait 400 ms + jitter
      |
      v
Final attempt
```

The exact delay and retry count should depend on the remaining request deadline and the operation's idempotency.

---

# 5\. Distributed Transactions and Data Consistency

## Q12. Order Service and Payment Service have separate databases. How do you maintain consistency?

### Scenario

The Order Service saves an order successfully, but Payment Service fails before recording payment.

### Solution

A traditional local database transaction cannot atomically commit changes across independently managed databases.

Use a saga or another explicit distributed workflow.

text

```
Order Service
    |
    | Create pending order
    v
Inventory Service
    |
    | Reserve stock
    v
Payment Service
    |
    | Charge payment
    v
Order confirmed
```

If payment fails, execute a compensating action to release stock and update the order status.

### Two Saga Approaches

**Orchestration**

A coordinator explicitly directs the workflow and records progress.

**Choreography**

Services publish and react to domain events.

For a complex workflow with multiple branches, timeouts, and compensation steps, orchestration is often easier to observe and manage.

### Interview Answer

"I would not attempt to share a database transaction across services. I would model the workflow as a saga, persist its state, use idempotent commands, and add recovery and reconciliation for incomplete transactions."

## Q13. What is the Transactional Outbox Pattern, and when would you use it?

### Scenario

The Order Service commits an order to its database, then publishes an OrderCreated event to Kafka.

The database commit succeeds, but Kafka is unavailable. Other services never receive the event.

### Problem

Writing to a database and publishing to Kafka are two independent operations. A crash between them can cause inconsistency.

### Solution

Write the business record and event to the same database transaction.

text

```
Database Transaction
    |
    +-- Insert Order
    |
    +-- Insert Outbox Event
    |
    +-- Commit
             |
             v
      Outbox Publisher
             |
             v
           Kafka
             |
             v
       Event Consumers
```

Simplified schema:

sql

```
CREATE TABLE outbox_event (
    id UUID PRIMARY KEY,
    aggregate_id VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    published_at TIMESTAMP NULL
);
```

The application writes the order and outbox event in one local transaction. A separate publisher or CDC-based mechanism forwards the event to Kafka.

### Production Considerations

- Publish events with stable IDs.
- Make consumers idempotent.
- Track publication failures.
- Handle duplicate delivery.
- Monitor outbox backlog.
- Define retention and cleanup policies.

**Important:** The outbox pattern does not automatically guarantee exactly-once business processing. It closes the database/event dual-write gap, while delivery and consumer processing still need appropriate guarantees.

## Q14. A Kafka consumer receives the same event twice. How do you prevent duplicate business operations?

### Scenario

The Payment Service receives OrderCreated twice and attempts to charge the customer twice.

### Solution

Implement idempotent consumption.

sql

```
CREATE TABLE processed_events (
    event_id UUID PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

Simplified transaction logic:

java

```
@Transactional
public void process(OrderCreatedEvent event) {
    boolean firstDelivery = eventRepository
            .insertIfAbsent(event.eventId());

    if (!firstDelivery) {
        return;
    }

    paymentRepository.createPaymentIfAbsent(
            event.orderId(),
            event.amount()
    );
}
```

Here, `insertIfAbsent` represents a database operation backed by a unique constraint. The event record and business update must commit in the same transaction for this pattern to work reliably.

For an external payment provider, also use a stable idempotency key at the provider boundary.

### Interview Answer

"Kafka consumers can receive duplicate messages. I use a stable event ID, a unique database constraint, transactional processing, and idempotent business operations. I do not rely on the consumer alone to guarantee that a payment happens exactly once."

---

# 6\. Kafka and Event-Driven Architecture

## Q15. A Kafka consumer is slower than the producer. What would you do?

### Scenario

The producer publishes 10,000 messages per second, while consumers process only 5,000 messages per second.

The consumer lag keeps increasing.

### Solution

Investigate before increasing the number of consumers.

Check:

- Consumer lag per partition.
- Processing time per message.
- Database or external API latency.
- Number of partitions.
- Consumer concurrency.
- Rebalances and failed messages.
- Batch size and polling configuration.
- Serialization and deserialization overhead.

Potential improvements include:

- Increasing partition count when appropriate.
- Scaling consumers up to the useful partition parallelism.
- Batching database writes.
- Reducing expensive downstream calls.
- Using asynchronous processing carefully.
- Separating slow event types into different topics.
- Implementing bounded retries and dead-letter handling.

**Important:** A consumer group cannot actively consume more partitions in parallel than the topic has available partitions. Adding consumers beyond useful partition parallelism may leave some consumers idle.

## Q16. What happens when a Kafka consumer fails while processing a message?

### Scenario

The consumer reads a message, updates a database, and crashes before committing its offset.

### Solution

The message may be delivered again after restart.

That is why message handling should be idempotent.

text

```
Read message
    |
    v
Begin database transaction
    |
    v
Check event ID
    |
    v
Apply business update
    |
    v
Record event as processed
    |
    v
Commit database transaction
    |
    v
Acknowledge/commit Kafka offset
```

The database transaction and Kafka offset commit are not automatically one atomic transaction. A crash between them can cause reprocessing, so the business update must tolerate duplicates.

### Additional Considerations

- Use manual acknowledgments or carefully configured acknowledgment modes where appropriate.
- Configure retries for transient failures.
- Send poison messages to a dead-letter topic after a defined policy.
- Monitor consumer lag and dead-letter volume.
- Preserve ordering where the business requires it, usually by keying events appropriately.

## Q17. How do you handle a poison message that always fails?

### Scenario

A malformed event causes the same consumer to fail repeatedly, preventing progress.

### Solution

Use a bounded retry strategy and a dead-letter topic.

text

```
Main Topic
    |
    v
Consumer
    |
    +---- Success
    |
    +---- Retryable Failure
    |          |
    |          v
    |     Retry Policy
    |
    +---- Permanent / Exhausted Failure
               |
               v
          Dead-Letter Topic
```

Include enough metadata to diagnose the failure:

- Original topic and partition.
- Original offset.
- Event ID.
- Failure reason.
- Number of attempts.
- Timestamp.

Avoid putting credentials, payment data, or unnecessary personal information in dead-letter records.

A dead-letter topic should have an operational replay procedure, not simply become a permanent dumping ground.

---

# 7\. Database and Performance Optimization

## Q18. Two services need the same customer data. Should they share one database?

### Scenario

Order Service and Notification Service both need customer email addresses.

### Solution

Prefer clear data ownership.

- Customer Service owns the authoritative customer record.
- Order Service stores only the customer information it needs for its own business workflow.
- Notification Service may maintain a projection or consume customer update events.
- Services communicate through APIs or events when current authoritative information is required.

Sharing a database can introduce schema coupling, coordinated deployments, and accidental cross-service transactions.

However, duplicating selected data for read performance is often appropriate when ownership and synchronization rules are explicit.

### Interview Answer

"I prefer database ownership per service. If another service needs the data, I use an API or event-driven projection. I accept controlled duplication when it improves resilience or performance, with a clear consistency strategy."

## Q19. An API is slow because it executes too many database queries. How do you fix it?

### Scenario

The Order Service retrieves 100 orders. For each order, it separately queries the customer and product tables.

This is the N+1 query problem.

### Solution

Use:

- Appropriate joins or projections.
- Batch fetching.
- Bulk repository methods.
- Query-specific DTOs.
- Database indexes.
- Query-plan analysis.

Example:

java

```
public interface OrderRepository
        extends JpaRepository<Order, Long> {

    @Query("""
        select new com.example.api.OrderSummary(
            o.id, o.status, o.totalAmount
        )
        from Order o
        where o.customerId = :customerId
        """)
    List<OrderSummary> findSummaries(
            Long customerId);
}
```

For cross-service data, do not assume a JPA join can fetch data from another service's database. Use a suitable API, event-driven read model, or aggregation strategy.

Measure query count and latency before and after the change.

## Q20. Your service's memory usage grows continuously. What would you investigate?

### Scenario

A Spring Boot service starts with 300 MB of memory usage, then grows to several gigabytes over several hours.

### Solution

Investigate:

- Heap usage after garbage collection.
- Object allocation rate.
- Large collections or unbounded caches.
- Thread-local data.
- Retained references.
- Thread count and thread stacks.
- Direct buffers and native memory.
- Metaspace usage.
- Request and connection accumulation.

Useful tools include:

- Java Flight Recorder.
- Java Mission Control.
- VisualVM.
- Heap dumps.
- `jcmd`.
- Garbage-collection logs.
- Micrometer and application metrics.

Useful diagnostic commands:

bash

```
jcmd <pid> GC.heap_info
jcmd <pid> Thread.print
jcmd <pid> GC.class_histogram
```

Run diagnostic commands according to your environment's permissions and operational policies.

### Interview Answer

"I would compare heap occupancy after garbage collection over time, capture a heap dump if appropriate, and inspect retained objects. I would also check native memory, thread growth, caches, and connection pools rather than assuming every memory problem is a Java heap leak."

---

# 8\. Security and Authentication

## Q21. How do you secure communication between microservices?

### Scenario

The API Gateway authenticates a user, but internal services are accessible directly.

An attacker who can reach the internal network may bypass the gateway.

### Solution

Apply defense in depth.

- Authenticate external requests.
- Enforce authorization at the service that owns the resource.
- Use TLS for service-to-service traffic when required by the security model.
- Use service identities or OAuth 2.0 client credentials for machine-to-machine access.
- Restrict network access with firewall or network policies.
- Validate token issuer, audience, expiration, and required scopes.
- Keep secrets in a dedicated secret-management system.

### Example Spring Security Resource-Server Configuration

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
                        .requestMatchers("/actuator/health")
                        .permitAll()
                        .requestMatchers("/api/admin/**")
                        .hasRole("ADMIN")
                        .anyRequest()
                        .authenticated()
                )
                .oauth2ResourceServer(oauth2 ->
                        oauth2.jwt()
                )
                .build();
    }
}
```

This example assumes JWT resource-server dependencies and issuer or decoder configuration are supplied. Production health endpoints should expose only the information appropriate for their intended audience.

## Q22. A JWT token is valid, but a user can access another user's order. What is wrong?

### Scenario

The request is authenticated, but the application checks only whether the user has a valid token.

text

```
GET /api/orders/123
```

The order belongs to another customer.

### Solution

Authentication establishes identity. Authorization determines whether that identity can access a specific resource.

java

```
public OrderDto getOrder(
        Long orderId,
        String authenticatedCustomerId) {

    Order order = orderRepository
            .findById(orderId)
            .orElseThrow(OrderNotFoundException::new);

    if (!order.getCustomerId()
            .equals(authenticatedCustomerId)) {
        throw new AccessDeniedException(
                "Not authorized to access this order");
    }

    return mapToDto(order);
}
```

In real applications, derive the customer identity from the validated security context rather than trusting a client-supplied identity parameter.

Also consider tenant isolation, administrative roles, and resource-level authorization.

---

# 9\. Monitoring, Logging, and Distributed Tracing

## Q23. A customer reports that an order failed, but every service log looks normal. How would you debug it?

### Scenario

The request passes through API Gateway, Order Service, Inventory Service, and Payment Service.

Each service has a separate log file.

### Solution

Use distributed tracing and structured logging.

text

```
Client
  |
  | traceId = abc123
  v
API Gateway
  |
  v
Order Service
  |
  +---- Inventory Service
  |
  +---- Payment Service
```

Propagate trace context across supported HTTP and messaging boundaries.

Record useful fields such as:

- Trace ID and span ID.
- Order ID or another safe correlation identifier.
- Service name.
- HTTP status.
- Latency.
- Error category.
- Retry count.

Use Micrometer Observation and tracing integrations with an exporter such as OpenTelemetry.

Do not log access tokens, passwords, full payment details, or sensitive personal data.

## Q24. Which metrics should you monitor for a Spring Boot microservice?

### Solution

Start with four broad categories.

| Category | Useful Metrics |
| --- | --- |
| Traffic | Request count, throughput, message rate |
| Errors | HTTP 5xx rate, failed jobs, exceptions |
| Latency | p50, p95, p99 response time |
| Saturation | CPU, memory, thread pools, connection pools |

Also monitor business and dependency-specific metrics:

- Orders created and completed.
- Payment success and failure rate.
- Kafka consumer lag.
- Database connection acquisition latency.
- Circuit breaker state.
- Retry volume.
- Outbox backlog.
- Dead-letter message count.

Example Actuator configuration:

yaml

```
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      probes:
        enabled: true
```

Expose endpoints only through an appropriate security and network policy. Add a Prometheus registry dependency if Prometheus metrics are required.

---

# 10\. Deployment and Kubernetes

## Q25. Your application works locally but fails in Docker. How do you investigate?

### Scenario

The application connects successfully to PostgreSQL on a developer's machine but fails in a container.

### Common Causes

- Using localhost to refer to another container.
- Incorrect environment variables.
- Missing configuration files.
- Wrong container port.
- DNS or network configuration issues.
- File-system permission problems.
- Java version mismatch.
- Insufficient container memory.

### Solution

Check the effective configuration and container logs.

bash

```
docker logs <container-name>
docker inspect <container-name>
docker ps
```

Inside a container, localhost refers to that container itself. Use the appropriate service name when communicating with another container on the same Docker network.

For example:

yaml

```
spring:
  datasource:
    url: jdbc:postgresql://postgres:5432/orders
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
```

Here, `postgres` must resolve to the database container or service in the deployment environment.

Never commit production database passwords into the repository.

## Q26. A Kubernetes pod keeps restarting. What steps would you take?

### Solution

Start with pod status and events.

bash

```
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl get events --sort-by=.metadata.creationTimestamp
```

Investigate likely causes:

- OOMKilled: memory limit exceeded.
- CrashLoopBackOff: repeated application failures.
- ImagePullBackOff: image or registry access problem.
- Failed startup or liveness probes.
- Invalid environment variables or secrets.
- Database connectivity failures.
- Incorrect command or entry point.
- Permission or volume-mount problems.

Do not simply increase memory limits without checking heap, native memory, allocation rate, and container limits.

### Interview Answer

"I inspect pod events, current and previous logs, termination reasons, resource usage, and probe failures. I identify the underlying failure before changing resource limits or restarting the workload."

## Q27. How do you deploy a new microservice version without downtime?

### Solution

Use a deployment strategy appropriate for the platform and application.

For a typical Kubernetes rolling update:

- Run multiple replicas.
- Define readiness probes.
- Set suitable rolling-update parameters.
- Handle graceful shutdown.
- Keep API and event contracts backward-compatible.
- Use database changes that support old and new versions during rollout.
- Monitor error rate and latency during deployment.
- Have a rollback strategy.

A safe database migration commonly follows an expand-and-contract approach:

text

```
Release 1: Add new nullable column
       |
       v
Release 2: Write old and new representations
       |
       v
Release 3: Migrate existing data
       |
       v
Release 4: Read new representation
       |
       v
Release 5: Remove old column after validation
```

The exact sequence depends on the schema and compatibility requirements.

**Important:** Rolling deployments alone do not guarantee zero downtime. Database compatibility, readiness, connection draining, and request handling also matter.

---

# 11\. Real-World Coding Scenarios

## Q28. How would you prevent duplicate order creation when a client retries a request?

### Scenario

The client submits an order, but the network connection times out before receiving the response. The client retries and accidentally creates a second order.

### Solution

Use an idempotency key.

Request:

http

```
POST /api/orders
Idempotency-Key: 8b20e5c1-example
Content-Type: application/json
```

Store the key with a unique constraint and associate it with the resulting order or response.

Conceptual database schema:

sql

```
CREATE TABLE idempotency_record (
    idempotency_key VARCHAR(100) PRIMARY KEY,
    request_hash VARCHAR(64) NOT NULL,
    order_id BIGINT,
    status VARCHAR(30) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);
```

### Processing Flow

1. Validate the request.
2. Look up the idempotency key.
3. If already completed with the same request, return the original result.
4. If the key exists with a different request payload, reject the request.
5. Otherwise, create the order and record the outcome transaction.

---


Additional Spring Boot Microservices Interview Questions and Solutions
The existing document covers Q1–Q28. Below is the continuation, designed to fill the missing sections and prepare you for Intermediate, Advanced, and Senior Java Developer interviews.

The additional material focuses on production incidents, coding exercises, distributed systems, architecture decisions, and questions frequently asked in senior-level interviews.

Technology assumptions:

Java 17+

Spring Boot 3.x

Spring Cloud

Spring Security 6

Kafka

PostgreSQL

Redis

Docker and Kubernetes

Resilience4j

Micrometer and OpenTelemetry

## 11. Real-World Coding Scenarios (Continued)
    
### Q29. How would you implement pagination and sorting for millions of records?
    Scenario
    An Order Service contains 10 million records. Returning all orders in one API response causes high memory usage and slow response times.

Solution
Use database-level pagination and sorting.

Spring Data JPA example:


java
public interface OrderRepository
extends JpaRepository<Order, Long> {

    Page<Order> findByCustomerId(
            Long customerId,
            Pageable pageable
    );
}
Service:


java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository repository;

    public Page<Order> getOrders(
            Long customerId,
            int page,
            int size) {

        Pageable pageable = PageRequest.of(
                page,
                size,
                Sort.by("createdAt").descending()
        );

        return repository.findByCustomerId(
                customerId,
                pageable
        );
    }
}
API:


text
GET /api/orders?page=0&size=20
Production Considerations
Set a maximum page size.

Index frequently filtered and sorted columns.

Avoid fetching unnecessary entity relationships.

Use DTO projections.

Consider keyset pagination for very large datasets.

Avoid expensive count queries when totals are not required.

For keyset pagination, use a stable ordering such as (created_at, id) and fetch records after the last returned key.

### Q30. How would you implement caching using Redis in Spring Boot?
Scenario
The Product Service receives 50,000 requests per minute for frequently accessed product details.

Repeated database queries increase database CPU utilization.

Solution
Use Redis caching with an appropriate expiration policy.

Dependency:


xml
<dependency>
<groupId>org.springframework.boot</groupId>
<artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
Enable caching:


java
@Configuration
@EnableCaching
public class CacheConfig {
}
Service:


java
@Service
public class ProductService {

    @Cacheable(
        value = "products",
        key = "#productId"
    )
    public ProductDto getProduct(Long productId) {
        return fetchFromDatabase(productId);
    }

    @CacheEvict(
        value = "products",
        key = "#productId"
    )
    public void updateProduct(Long productId) {
        updateDatabase(productId);
    }

    private ProductDto fetchFromDatabase(Long id) {
        // Database implementation
        return null;
    }

    private void updateDatabase(Long id) {
        // Database implementation
    }
}
Production Considerations
Configure TTL.

Prevent cache stampedes.

Consider cache penetration and hot keys.

Define cache invalidation rules.

Avoid caching sensitive data unnecessarily.

Monitor cache hit ratio and Redis memory usage.

Interview trap: Redis caching does not automatically guarantee consistency between the cache and database.

### Q31. How do you prevent race conditions when two customers purchase the last available product?
Scenario
Inventory shows one item available.

Two customers place orders simultaneously.

Both requests read the inventory value as one and attempt to reserve it.

Solution
Use atomic database operations rather than a separate read followed by an update.

PostgreSQL example:


sql
UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE product_id = :productId
AND available_quantity >= 1;
Check the affected row count:

One row updated: reservation succeeded.

Zero rows updated: insufficient inventory or missing product.

Java:


java
@Transactional
public void reserveInventory(Long productId) {

    int updated = inventoryRepository
            .reserveOneItem(productId);

    if (updated == 0) {
        throw new InsufficientInventoryException(
                "Product unavailable"
        );
    }
}
Repository:


java
@Modifying
@Query(value = """
UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE product_id = :productId
AND available_quantity >= 1
""", nativeQuery = true)
int reserveOneItem(Long productId);
Alternative Approaches
Optimistic locking using @Version.

Pessimistic locking using SELECT FOR UPDATE.

Atomic Redis operations, with a durable database consistency strategy.

For critical inventory operations, the database should remain the authoritative source of truth.

### Q32. How would you implement global exception handling in Spring Boot?
Solution
Use @RestControllerAdvice.


java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ResourceNotFoundException.class
    )
    public ResponseEntity<ProblemDetail> handleNotFound(
            ResourceNotFoundException ex) {

        ProblemDetail problem =
                ProblemDetail.forStatus(
                        HttpStatus.NOT_FOUND
                );

        problem.setTitle("Resource Not Found");
        problem.setDetail(ex.getMessage());

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(problem);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ProblemDetail> handleGeneral(
            Exception ex) {

        ProblemDetail problem =
                ProblemDetail.forStatus(
                        HttpStatus.INTERNAL_SERVER_ERROR
                );

        problem.setTitle("Internal Server Error");
        problem.setDetail(
                "An unexpected error occurred"
        );

        return ResponseEntity
                .internalServerError()
                .body(problem);
    }
}
Best Practices
Use consistent error response formats.

Include correlation or trace IDs.

Do not expose stack traces to clients.

Map validation failures to HTTP 400.

Map unauthorized access to HTTP 401 or 403 appropriately.

Log unexpected exceptions with sufficient diagnostic context.

Avoid logging sensitive information.

### Q33. How do you handle multiple downstream API calls efficiently?
Scenario
The Dashboard Service needs information from:

Customer Service

Order Service

Payment Service

Notification Service

Calling them sequentially creates high latency.

Solution
Use parallel execution for independent operations.


java
CompletableFuture<CustomerDto> customerFuture =
CompletableFuture.supplyAsync(
() -> customerClient.getCustomer(customerId),
ioExecutor
);

CompletableFuture<List<OrderDto>> ordersFuture =
CompletableFuture.supplyAsync(
() -> orderClient.getOrders(customerId),
ioExecutor
);

CompletableFuture<PaymentSummary> paymentFuture =
CompletableFuture.supplyAsync(
() -> paymentClient.getSummary(customerId),
ioExecutor
);

CompletableFuture.allOf(
customerFuture,
ordersFuture,
paymentFuture
).join();

CustomerDto customer = customerFuture.join();
List<OrderDto> orders = ordersFuture.join();
PaymentSummary payments = paymentFuture.join();
Production Considerations
Use a bounded executor.

Configure per-service timeouts.

Handle partial failures.

Avoid unbounded thread creation.

Consider bulkheads for individual dependencies.

Define a fallback or partial-response policy.

For Java 21 deployments, virtual threads can also be evaluated for suitable blocking workloads. They do not eliminate the need for downstream concurrency limits.

### Q34. How would you implement optimistic locking in Spring Boot?
Scenario
Two administrators update the same product simultaneously.

The second administrator accidentally overwrites the first administrator's changes.

Solution
Use JPA optimistic locking.


java
@Entity
public class Product {

    @Id
    private Long id;

    private String name;

    private BigDecimal price;

    @Version
    private Long version;
}
When updating, JPA checks the version.

If another transaction has already modified the record, the update fails with an optimistic locking exception.

Handle the conflict:


java
try {
productRepository.save(product);
} catch (OptimisticLockingFailureException ex) {
throw new ConcurrentUpdateException(
"Product was modified by another user"
);
}
Use optimistic locking when conflicts are relatively uncommon.

Use pessimistic locking when concurrent modifications need stronger serialization and the resulting lock contention is acceptable.

## 12. Production Troubleshooting Scenarios
### Q35. Your Spring Boot application suddenly starts returning HTTP 503. How do you investigate?
    Scenario
    The application was working normally, but users suddenly receive:


text
503 Service Unavailable
Investigation Steps
Check API Gateway health.

Check Kubernetes pod readiness.

Check downstream service availability.

Inspect connection pool utilization.

Check circuit breaker states.

Investigate thread pool exhaustion.

Check database availability.

Review recent deployments.

Examine distributed traces.

Check infrastructure and network events.

Useful commands:


bash
kubectl get pods
kubectl get services
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
Possible Root Causes
All application replicas are unhealthy.

Readiness probes are failing.

Database connection pool is exhausted.

Downstream dependencies are unavailable.

API Gateway cannot reach backend instances.

Thread pools are saturated.

Network policies prevent communication.

Senior-level answer: Identify whether the failure is caused by the application, infrastructure, or a dependency before applying a mitigation.

### Q36. Database connections are exhausted. What would you do?
Scenario
Your application logs show:


text
HikariPool - Connection is not available,
request timed out after 30000ms
Solution
Investigate:

Connection pool size.

Long-running SQL queries.

Transactions that remain open.

Missing indexes.

Connection leaks.

Excessive concurrent requests.

Database maximum connection settings.

Example configuration:


yaml
spring:
datasource:
hikari:
maximum-pool-size: 20
minimum-idle: 5
connection-timeout: 30000
idle-timeout: 600000
max-lifetime: 1800000
The correct pool size depends on database capacity, application replica count, query workload, and concurrency.

Important
If Kubernetes runs 10 replicas, each with a maximum pool size of 20, the application may attempt to use up to 200 database connections.

Increasing pool size blindly can make database overload worse.

### Q37. Kafka messages are published successfully, but consumers are not receiving them. What could be wrong?
Possible Causes
Incorrect topic name.

Consumer subscribed to the wrong topic.

Consumer group configuration problems.

Deserialization errors.

Authentication or authorization failures.

Incorrect bootstrap server configuration.

Consumer group rebalancing.

Offset management problems.

Topic partition or retention configuration.

Debugging Commands

bash
kafka-topics.sh \
--bootstrap-server localhost:9092 \
--list
Describe topic:


bash
kafka-topics.sh \
--bootstrap-server localhost:9092 \
--describe \
--topic orders
Check consumer groups:


bash
kafka-consumer-groups.sh \
--bootstrap-server localhost:9092 \
--describe \
--group order-consumer-group
Senior-Level Consideration
Differentiate between messages not being produced, messages being produced to the wrong topic, and messages being consumed but failing during processing.

### Q38. Your service is experiencing high CPU utilization. How do you debug it?
Solution
Investigate:

CPU utilization per pod.

Thread count.

Excessive garbage collection.

Infinite loops.

High request volume.

Expensive serialization.

Inefficient database processing.

Regular expression performance.

Lock contention.

Useful commands:


bash
top -H -p <pid>
jcmd <pid> Thread.print
jcmd <pid> JFR.start
Use Java Flight Recorder to identify expensive methods and CPU hotspots.

Do not assume high CPU is caused by insufficient Kubernetes CPU limits.

Q39. A service is responding slowly even though CPU utilization is low. Why?
Possible Reasons
Database connection pool exhaustion.

Network latency.

Downstream API delays.

Thread pool starvation.

Lock contention.

DNS resolution problems.

Slow disk I/O.

Excessive garbage collection pauses.

Connection pool waiting.

Solution
Use distributed tracing and thread dumps to determine where requests are spending time.

A low CPU metric does not necessarily mean that an application is healthy.

### Q40. How would you investigate a memory leak in production without restarting the service?
Solution
Start with non-invasive diagnostics.


bash
jcmd <pid> GC.heap_info
jcmd <pid> Thread.print
jcmd <pid> GC.class_histogram
Then:

Examine memory trends.

Check heap occupancy after garbage collection.

Identify classes with growing object counts.

Review cache sizes.

Inspect thread-local variables.

Examine direct memory and native allocations.

Capture a heap dump when operationally safe.

Compare heap dumps to identify retained objects.

Use Java Flight Recorder and Java Mission Control for additional evidence.

Interview answer: A memory leak is usually demonstrated by objects remaining reachable when they should have been released, not simply by high memory usage.

## 13. Advanced System Design Questions
### Q41. Design an e-commerce microservices architecture.
    Requirements
    User registration and authentication.

Product catalog.

Shopping cart.

Order processing.

Inventory management.

Payment processing.

Notifications.

Order tracking.

Proposed Architecture

text
Web / Mobile Clients
|
v
API Gateway
|
+-------------------+-------------------+
|                   |                   |
v                   v                   v
User Service       Product Service       Cart Service
|                   |                   |
Database             Database            Redis
|
v
Order Service
|
+----------+----------+
|                     |
v                     v
Inventory Service     Payment Service
|                     |
Database              Database
|                     |
+----------+----------+
|
v
Kafka
|
+------------+------------+
|            |            |
v            v            v
Notification     Analytics   Shipping
Service        Service     Service
Important Design Decisions
1. Data ownership

Each service owns its business data.

2. Communication

REST for immediate queries.

Kafka for asynchronous business events.

3. Order processing

Use a saga for inventory reservation, payment, and order confirmation.

4. Caching

Use Redis for appropriate high-read workloads such as product information and shopping carts.

5. Reliability

Use timeouts, circuit breakers, retries, idempotency, and bulkheads.

6. Observability

Use centralized logging, metrics, and distributed tracing.

7. Security

Use OAuth 2.0/OIDC, JWT validation, service identities, and resource-level authorization.

8. Deployment

Deploy services as independently managed Kubernetes workloads.

### Q42. Design a highly scalable notification service.
Requirements
Send email, SMS, and push notifications.

Handle millions of notification requests.

Retry temporary failures.

Avoid duplicate notifications.

Track delivery status.

Architecture

text
Order Service
|
v
Kafka
|
v
Notification Service
|
+----------------+
|        |       |
v        v       v
Email     SMS    Push
Provider Provider Provider
Solution
Publish notification requests to Kafka.

Partition messages using an appropriate key.

Use multiple consumer instances.

Implement provider-specific adapters.

Track delivery attempts.

Use idempotency keys.

Apply exponential backoff.

Route exhausted failures to dead-letter topics.

Monitor delivery success rate and lag.

Important Consideration
Do not block the Order Service while waiting for an email or SMS provider to respond.

### Q43. Design a URL shortening system using Spring Boot microservices.
Functional Requirements
Generate short URLs.

Redirect users.

Support expiration.

Track clicks.

Provide basic analytics.

Architecture

text
Client
|
v
API Gateway
|
v
URL Service
|
+----------+
|          |
v          v
PostgreSQL  Redis
|
v
Kafka
|
v
Analytics Service
Design Decisions
Short code generation

Use a unique ID and encode it using Base62, or use another collision-safe generation strategy.

Storage

Store short code and original URL in PostgreSQL.

Caching

Cache frequently accessed short codes in Redis.

Analytics

Publish click events asynchronously to Kafka.

Scaling

Scale redirect instances independently from analytics processing.

Security

Validate submitted URLs and protect against malicious redirects.

### Q44. How would you design an inventory system that supports high concurrency?
Solution
Use:

Atomic database updates.

Optimistic locking where suitable.

Pessimistic locking for selected critical workflows.

Inventory reservations with expiration.

Idempotent reservation commands.

Saga-based order processing.

Reconciliation jobs.

Example reservation table:


sql
CREATE TABLE inventory_reservation (
id UUID PRIMARY KEY,
order_id BIGINT NOT NULL,
product_id BIGINT NOT NULL,
quantity INTEGER NOT NULL,
status VARCHAR(30) NOT NULL,
expires_at TIMESTAMP NOT NULL,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
Important Design Decision
A reservation is not necessarily a completed sale.

If payment fails or the reservation expires, the system must release the reserved inventory safely.

### Q45. How would you implement rate limiting in Spring Cloud Gateway?
Scenario
An external client sends 10,000 requests per second and overloads your services.

Solution
Use gateway-level rate limiting, backed by Redis when distributed rate-limit state is required.

Example configuration:


yaml
spring:
cloud:
gateway:
routes:
- id: product-route
uri: http://product-service
predicates:
- Path=/api/products/**
filters:
- name: RequestRateLimiter
args:
redis-rate-limiter.replenishRate: 10
redis-rate-limiter.burstCapacity: 20
A key resolver must also be configured to identify the client, such as by authenticated user or API key.

Production Considerations
Apply different limits to different clients.

Use a trusted identity rather than an arbitrary forwarded header.

Return HTTP 429 when appropriate.

Monitor rejected requests.

Protect internal services as well as the public gateway.

### Q46. What is CQRS, and when would you use it?
CQRS stands for Command Query Responsibility Segregation.

It separates write operations from read operations.

Traditional Approach

text
Client
|
v
Single Service
|
v
Single Database
CQRS Approach

text
Client
|
v
API Layer
/     \
v       v
Command Side  Query Side
|       |
v       v
Write DB   Read Model
|
v
Events
|
v
Projection
When to Use It
Read and write workloads have significantly different requirements.

Read models need different structures from write models.

Complex queries are difficult to support efficiently.

Event-driven projections are appropriate.

Disadvantages
More architectural complexity.

Eventual consistency.

More operational components.

Projection rebuilding and reconciliation requirements.

Do not introduce CQRS into every CRUD application.

### Q47. What is eventual consistency?
Eventual consistency means that different parts of a distributed system may temporarily have different views of data, but they are expected to converge if updates stop and processing succeeds.

Example
Customer places an order.

Order Service publishes OrderCreated.

Notification Service receives the event.

Analytics Service updates its projection.

Both services eventually reflect the new order.

Interview Question
What if the user immediately checks analytics after placing the order?

Answer:

"I would define the consistency requirements explicitly. If immediate confirmation is required, I would return the authoritative order result from the Order Service. Analytics can remain eventually consistent."

### Q48. How would you handle database schema changes across multiple microservices?
Solution
Use backward-compatible database migrations.

Recommended practices:

Use Flyway or Liquibase.

Version database migrations.

Avoid destructive changes during the first deployment.

Support old and new application versions during rollout.

Use expand-and-contract migrations.

Test migrations against production-like datasets.

Have a backup and recovery strategy.

Example Flyway migration:


sql
ALTER TABLE orders
ADD COLUMN order_reference VARCHAR(100);
Do not make application deployment depend on all services upgrading simultaneously.

## 14. Senior-Level Interview Questions
### Q49. How do you decide between a monolith, modular monolith, and microservices?
    Factor

Monolith

Modular Monolith

Microservices

Deployment

Single unit

Single unit

Independent services

Complexity

Lower initially

Moderate

Higher

Scaling

Whole application

Whole application

Per service

Data management

Shared

Explicit module boundaries

Service ownership

Team organization

Small teams

Multiple collaborating teams

Autonomous teams

Operations

Simpler

Moderate

More demanding

Senior-Level Answer
"I would choose the architecture based on business requirements, team structure, deployment frequency, scaling needs, and operational maturity. I would avoid microservices when the organization cannot support distributed observability, automation, and independent ownership."

### Q50. How do you manage backward compatibility in event-driven systems?
Solution
Use schema evolution.

Add optional fields rather than removing existing fields.

Avoid changing field meanings.

Version event schemas where necessary.

Use schema registries when appropriate.

Test producers and consumers together through contract testing.

Support older consumers during migration.

Example
Old event:


json
{
"orderId": 1001,
"amount": 500
}
New event:


json
{
"orderId": 1001,
"amount": 500,
"currency": "INR"
}
Adding an optional field is generally safer than changing an existing field's type.

### Q51. How would you handle a distributed system outage?
Senior-Level Answer
I would follow a structured incident-management process.

Establish incident severity and customer impact.

Identify affected services and dependencies.

Stop further damage through containment.

Check recent deployments and configuration changes.

Examine metrics, logs, and traces.

Restore critical functionality.

Validate data consistency.

Communicate status to stakeholders.

Perform root-cause analysis.

Implement preventive actions.

Important
Restoring service availability and correcting data inconsistency are separate responsibilities. Both must be addressed.

### Q52. How do you handle a distributed deadlock?
A distributed deadlock can occur when services or workflows wait on each other in a dependency cycle.

Example:


text
Order Service
|
v
Payment Service
|
v
Inventory Service
|
v
Order Service
Prevention
Avoid circular synchronous dependencies.

Define clear ownership boundaries.

Use asynchronous communication where appropriate.

Establish request deadlines.

Avoid holding database locks while calling remote services.

Monitor long-running workflows.

A dependency graph can help identify circular dependencies before they reach production.

### Q53. How do you improve the performance of a Spring Boot application under heavy traffic?
Solution
Investigate and optimize systematically.

Application layer

Reduce unnecessary object creation.

Optimize serialization.

Use efficient data structures.

Avoid blocking operations on inappropriate thread pools.

Database layer

Add appropriate indexes.

Optimize query plans.

Use pagination.

Avoid N+1 queries.

Tune connection pools.

Caching layer

Cache frequently accessed data.

Use suitable TTLs.

Prevent cache stampedes.

Infrastructure

Scale horizontally.

Configure Kubernetes resource requests and limits.

Use load balancing.

Monitor CPU and memory.

Architecture

Reduce synchronous dependencies.

Use asynchronous processing for suitable workloads.

Apply bulkheads and rate limiting.

### Q54. What is the difference between horizontal and vertical scaling?
Horizontal Scaling

Vertical Scaling

Add more application instances

Increase CPU and RAM

Improves distributed capacity

Improves capacity of one machine

Requires load balancing

Usually simpler initially

Requires stateless or shared state management

Has hardware limits

Supports resilient deployments when designed correctly

Can preserve existing architecture

Example:


text
Horizontal:
2 Pods -> 5 Pods -> 10 Pods

Vertical:
2 CPU / 4 GB -> 4 CPU / 8 GB
For stateless Spring Boot services, horizontal scaling is often preferred.

### Q55. What is the difference between Kubernetes Service, Deployment, and Ingress?
Resource

Responsibility

Deployment

Manages application replicas and rollout

Service

Provides stable networking and access to selected pods

Ingress

Defines HTTP/HTTPS routing from outside the cluster through an ingress controller

Example Deployment

yaml
apiVersion: apps/v1
kind: Deployment
metadata:
name: order-service
spec:
replicas: 3
selector:
matchLabels:
app: order-service
template:
metadata:
labels:
app: order-service
spec:
containers:
- name: order-service
image: order-service:1.0
ports:
- containerPort: 8080
Example Service

yaml
apiVersion: v1
kind: Service
metadata:
name: order-service
spec:
selector:
app: order-service
ports:
- port: 8080
targetPort: 8080
type: ClusterIP
### Q56. What is the difference between OAuth 2.0 and OpenID Connect?
OAuth 2.0 is an authorization framework.

It enables applications to obtain limited access to protected resources.

OpenID Connect (OIDC) is an identity layer built on OAuth 2.0.

It provides authentication and identity information, commonly through an ID token.

Common Interview Trap
A JWT is a token format. OAuth 2.0 and OIDC are protocols/frameworks. They are not interchangeable terms.

### Q57. How do you ensure that one microservice cannot overload another?
Solution
Use multiple protective mechanisms:

Rate limiting.

Bulkheads.

Connection pool limits.

Request timeouts.

Circuit breakers.

Bounded queues.

Backpressure.

Consumer concurrency controls.

Kubernetes resource limits.

The objective is to prevent one overloaded component from causing cascading failures throughout the system.

---
# Q57. Complete Code Example: Prevent One Microservice from Overloading Another

Let's implement a practical Spring Boot microservices example using:

- Service A: Order Service (caller).
- Service B: Payment Service (downstream service).
- Resilience4j: Circuit Breaker, Rate Limiter, and Bulkhead.
- TimeLimiter: Prevents requests from waiting indefinitely.
- Retry: Retries temporary failures.
- Actuator: Monitors application health and circuit-breaker metrics.

### 1. Architecture

Client

Sends order requests

Order Service (Service A)

Rate Limiter · Circuit Breaker · Bulkhead · Timeout

HTTP request

Payment Service (Service B)

Processes payment requests

Payment Response

Success / Failure / Timeout

If Payment Service becomes slow or unavailable, Order Service protects itself instead of continuously sending requests.

## 2. Project dependencies

Use Spring Boot 3.x and Java 17 or later.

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
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-aop</artifactId>
    </dependency>
</dependencies>
```

Important: For the annotations used below, use the Resilience4j Spring Boot starter rather than the Spring Cloud CircuitBreaker starter.

Use this dependency instead:

xml

```xml

<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
    <version>2.2.0</version>
</dependency>
```

## 3. Order Service configuration

`application.yml`

yaml

```yaml

server:
  port: 8081

spring:
  application:
    name: order-service

payment:
  service:
    url: http://localhost:8082

resilience4j:

  circuitbreaker:
    instances:
      paymentService:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 3

  ratelimiter:
    instances:
      paymentService:
        limitForPeriod: 10
        limitRefreshPeriod: 1s
        timeoutDuration: 0

  bulkhead:
    instances:
      paymentService:
        maxConcurrentCalls: 5
        maxWaitDuration: 0

  retry:
    instances:
      paymentService:
        maxAttempts: 2
        waitDuration: 500ms
```

This configuration means:

- Maximum 10 calls per second through the rate limiter.
- Maximum 5 concurrent calls through the bulkhead.
- Circuit breaker opens when the configured failure threshold is reached.
- Retry allows one additional attempt.

## 4. Order Service main class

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

## 5. Create DTO

`PaymentRequest.java`

java

```java

package com.example.order;

public record PaymentRequest(
    String orderId,
    double amount
) {}
```

`PaymentResponse.java`

java

```java

package com.example.order;

public record PaymentResponse(
    String status,
    String message
) {}
```

## 6. Create Payment Client

This class communicates with Payment Service.

`PaymentClient.java`

java

```java

package com.example.order;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Configuration
class PaymentClientConfig {

    @Bean
    RestClient paymentRestClient(
        @Value("${payment.service.url}") String url) {

        return RestClient.builder()
            .baseUrl(url)
            .build();
    }
}

@Component
class PaymentClient {

    private final RestClient restClient;

    PaymentClient(RestClient paymentRestClient) {
        this.restClient = paymentRestClient;
    }

    public PaymentResponse processPayment(
        PaymentRequest request) {

        return restClient.post()
            .uri("/payments")
            .body(request)
            .retrieve()
            .body(PaymentResponse.class);
    }
}
```

## 7. Implement Resilience4j protections

This is the most important part.

`OrderService.java`

java

```java

package com.example.order;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.ratelimiter.annotation.RateLimiter;
import io.github.resilience4j.bulkhead.annotation.Bulkhead;
import io.github.resilience4j.retry.annotation.Retry;

import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final PaymentClient paymentClient;

    public OrderService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }

    @RateLimiter(name = "paymentService")
    @Bulkhead(name = "paymentService")
    @CircuitBreaker(
        name = "paymentService",
        fallbackMethod = "paymentFallback"
    )
    @Retry(name = "paymentService")
    public PaymentResponse placeOrder(
        PaymentRequest request) {

        System.out.println(
            "Calling Payment Service for: "
            + request.orderId()
        );

        return paymentClient.processPayment(request);
    }

    public PaymentResponse paymentFallback(
        PaymentRequest request,
        Throwable exception) {

        System.out.println(
            "Payment Service unavailable: "
            + exception.getMessage()
        );

        return new PaymentResponse(
            "PENDING",
            "Payment service is busy. Please try again later."
        );
    }
}
```

How this works:

- RateLimiter rejects requests exceeding the configured rate.
- Bulkhead limits concurrent requests.
- CircuitBreaker stops calls when the downstream service is unhealthy.
- Retry attempts to recover from temporary failures.
- Fallback returns a controlled response instead of propagating the failure directly to the client.

Note: These annotations use Spring AOP proxies. Call the protected method through the injected Spring bean, not through self-invocation.

## 8. Create Order Controller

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
    public PaymentResponse createOrder(
        @RequestBody PaymentRequest request) {

        return orderService.placeOrder(request);
    }
}
```

## 9. Create Payment Service

Now implement the downstream service.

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

`application.yml`

yaml

```yaml

server:
  port: 8082

spring:
  application:
    name: payment-service
```

`PaymentController.java`

java

```java

package com.example.payment;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/payments")
public class PaymentController {

    @PostMapping
    public PaymentResponse processPayment(
        @RequestBody PaymentRequest request)
        throws InterruptedException {

        // Simulate a slow payment service
        Thread.sleep(3000);

        System.out.println(
            "Processing payment for order: "
            + request.orderId()
        );

        return new PaymentResponse(
            "SUCCESS",
            "Payment completed successfully"
        );
    }
}

record PaymentRequest(String orderId, double amount) {}

record PaymentResponse(String status, String message) {}
```

## 10. Configure request timeouts

A timeout prevents Order Service from waiting indefinitely for Payment Service.

Update `PaymentClientConfig` in Order Service:

java

```java

@Configuration
class PaymentClientConfig {

    @Bean
    RestClient paymentRestClient(
        @Value("${payment.service.url}") String url) {

        var httpClient = java.net.http.HttpClient
            .newBuilder()
            .connectTimeout(
                java.time.Duration.ofSeconds(2)
            )
            .build();

        var factory =
            new org.springframework.http.client
                .JdkClientHttpRequestFactory(httpClient);

        factory.setReadTimeout(
            java.time.Duration.ofSeconds(2)
        );

        return RestClient.builder()
            .baseUrl(url)
            .requestFactory(factory)
            .build();
    }
}
```

Now, if Payment Service takes longer than two seconds to respond, the HTTP request times out.

## 11. Test the application

Start both applications:

- Order Service: `localhost:8081`
- Payment Service: `localhost:8082`

Send this request using Postman:

POST `http://localhost:8081/orders`

Request body:

json

```json
{
  "orderId": "ORD101",
  "amount": 5000
}
```

Expected response when Payment Service is healthy:

json

```json
{
  "status": "SUCCESS",
  "message": "Payment completed successfully"
}
```

When Payment Service is slow or unavailable, the request can time out and the resilience mechanisms can prevent excessive calls.

A possible fallback response is:

json

```json
{
  "status": "PENDING",
  "message": "Payment service is busy. Please try again later."
}
```

The exact fallback behavior depends on which resilience mechanism rejects the request and the configured aspect order. For production, configure and test fallback handling for rate-limit and bulkhead exceptions separately as well.

## 12. What happens when Payment Service is overloaded?

1. Client sends 1,000 requests
   Order Service receives a large volume of requests.
2. Rate Limiter
   Allows only the configured number of calls per second.
3. Bulkhead
   Allows at most five concurrent calls to Payment Service.
4. Timeout
   Stops waiting for slow responses after two seconds.
5. Circuit Breaker
   Opens when the configured failure threshold is reached, preventing further calls temporarily.
6. Fallback
   Returns a controlled response when the configured fallback handles the failure.

## 13. Production considerations

For a real payment system, also consider:

- Use idempotency keys to prevent duplicate payments during retries.
- Do not blindly retry payment operations that might already have succeeded.
- Use Kafka or RabbitMQ if asynchronous processing and durable buffering are required.
- Configure connection pool limits and thread pool limits.
- Monitor circuit-breaker state, request latency, error rate, and rejected calls using Actuator and Micrometer.
- Use a durable payment status such as `PENDING` and reconcile uncertain payment outcomes.

## 14. Interview-ready explanation

If the interviewer asks, "How do you ensure one microservice cannot overload another?", you can answer:

"In my Spring Boot microservices architecture, I use Resilience4j to protect downstream services.

For example, when Order Service calls Payment Service:

1. Rate Limiter controls the number of requests.
2. Bulkhead limits concurrent requests.
3. Timeout prevents indefinite waiting.
4. Circuit Breaker stops calls when Payment Service repeatedly fails.
5. Retry handles temporary failures carefully.
6. Fallback provides controlled failure handling.

For high-volume asynchronous communication, I also use Kafka to buffer messages.

This prevents cascading failures and improves the availability and stability of the overall microservices architecture."

Important distinction: Resilience4j protects synchronous service-to-service calls; Kafka provides asynchronous buffering. Together, these techniques help build resilient microservices.

### Q58. What is the difference between orchestration and choreography in microservices?
Orchestration

Choreography

Central coordinator controls workflow

Services react to events

Workflow is explicitly defined

Workflow emerges from event interactions

Easier centralized visibility

More distributed visibility

Coordinator can become a complexity point

Event dependencies can become difficult to understand

Orchestration Example

text
Order Orchestrator
|
+---- Reserve Inventory
|
+---- Process Payment
|
+---- Confirm Order
Choreography Example

text
OrderCreated
|
v
Inventory Service
|
v
InventoryReserved
|
v
Payment Service
|
v
PaymentCompleted
Choose based on workflow complexity, ownership, observability, and recovery requirements.

---
# Q58. What is the difference between Orchestration and Choreography in Microservices?

Answer:

Orchestration and Choreography are two different approaches to managing communication and coordination between multiple microservices in a distributed system.

## 1. Orchestration

In orchestration, a central controller (Orchestrator) manages the entire workflow and tells individual microservices what actions to perform.

Each microservice executes its assigned task and sends the response back to the orchestrator.

Example: Order Processing

Suppose a customer places an order.

1. Order Service receives the order.
2. Order Orchestrator calls Payment Service.
3. After successful payment, it calls Inventory Service.
4. Then it calls Shipping Service.
5. Finally, it updates the order status.

Orchestrating in Microservices : Centralized & Decentralized | by Nikhil Jha | Oct, 2023 | Medium | Embracing Microservices

[medium.com](<https://medium.com/embracing-microservices/orchestrating-in-microservices-centralized-decentralized-856019899ad7?utm_source=chatgpt.com>)

Example using Spring Boot:

java

```java
@Service
public class OrderOrchestrator {

    public void processOrder(Order order) {

        paymentService.processPayment(order);

        inventoryService.updateInventory(order);

        shippingService.createShipment(order);

        orderService.updateStatus(
            order.getId(), "COMPLETED"
        );
    }
}
```

Here, Order Orchestrator controls the complete business workflow.

## 2. Choreography

In choreography, there is no central controller managing the complete workflow.

Each microservice independently listens for events and performs its responsibility.

Services communicate through an event broker such as Kafka or RabbitMQ.

Example: Order Processing

1. Order Service creates an order and publishes `OrderCreated`.
2. Payment Service listens for `OrderCreated` and processes payment.
3. Payment Service publishes `PaymentCompleted`.
4. Inventory Service listens for `PaymentCompleted` and updates inventory.
5. Inventory Service publishes `InventoryUpdated`.
6. Shipping Service listens for `InventoryUpdated` and creates a shipment.

Event-Driven Microservices Architecture | Conduktor

[conduktor.io](<https://www.conduktor.io/glossary/event-driven-microservices-architecture?utm_source=chatgpt.com>)

Example using Spring Boot and Kafka:

Order Service publishes an event:

java

```java
kafkaTemplate.send(
    "order-events",
    new OrderCreated(orderId)
);
```

Payment Service listens:

java

```java
@KafkaListener(topics = "order-events")
public void processPayment(OrderCreated event) {

    paymentService.process(event.orderId());

    kafkaTemplate.send(
        "payment-events",
        new PaymentCompleted(event.orderId())
    );
}
```

Inventory Service listens:

java

```java
@KafkaListener(topics = "payment-events")
public void updateInventory(PaymentCompleted event) {

    inventoryService.update(event.orderId());

    kafkaTemplate.send(
        "inventory-events",
        new InventoryUpdated(event.orderId())
    );
}
```

Each service independently reacts to events without a central orchestrator.

## 3. Key Differences

| Feature | Orchestration | Choreography |
| --- | --- | --- |
| Controller | Central orchestrator | No central controller |
| Communication | Command-based | Event-based |
| Coupling | More centralized coordination | Usually more decentralized |
| Complexity | Easier to understand initially | Can become complex with many events |
| Scalability | Depends on orchestrator design | Services can scale independently |
| Failure handling | Managed through workflow | Managed through events and consumers |
| Monitoring | Central workflow visibility | Requires distributed event tracing |
| Best suited for | Complex workflows | Event-driven systems |

## 4. Real-World Example

Consider an e-commerce application.

Orchestration flow

Order Orchestrator

Controls the workflow

Payment

Inventory

Shipping

Choreography flow

Order Service

Publishes OrderCreated

Kafka Event

Payment Service

Publishes PaymentCompleted

Kafka Event

Inventory Service

Publishes InventoryUpdated

Kafka Event

Shipping Service

Creates shipment

## 5. What happens if Payment Service fails?

In Orchestration:

- The orchestrator detects the payment failure.
- It can retry the payment operation.
- It can execute a compensating transaction if necessary.
- It can update the order status to FAILED.

In Choreography:

- Payment Service publishes a payment failure event.
- Other interested services consume that event.
- Order Service can update the order status.
- Compensation is coordinated through additional events.

Both approaches can implement the Saga pattern to manage distributed transactions.

## 6. When should we use each approach?

| Scenario | Recommended approach |
| --- | --- |
| Complex business workflow | Orchestration |
| Many independent event consumers | Choreography |
| Centralized workflow monitoring | Orchestration |
| Loosely coupled event-driven architecture | Choreography |
| Complex compensation logic | Often orchestration |
| Asynchronous event processing | Often choreography |

## 7. Interview Conclusion

"Orchestration uses a central controller to coordinate multiple microservices, whereas choreography uses events where each microservice independently reacts to events published by other services.

For example, in an e-commerce application, we can use orchestration to control the complete order-processing workflow, or choreography using Kafka events to coordinate Order, Payment, Inventory, and Shipping services.

Both approaches are useful depending on business complexity, scalability, and coupling requirements."

Easy way to remember:

- Orchestration = One leader controls everyone.
- Choreography = Everyone reacts to events independently.

---
# Q58. What is the difference between Orchestration and Choreography in Microservices?

Answer:

Orchestration and Choreography are two different approaches to managing communication and coordination between multiple microservices in a distributed system.

## 1. Orchestration

In orchestration, a central controller (Orchestrator) manages the entire workflow and tells individual microservices what actions to perform.

Each microservice executes its assigned task and sends the response back to the orchestrator.

Example: Order Processing

Suppose a customer places an order.

1. Order Service receives the order.
2. Order Orchestrator calls Payment Service.
3. After successful payment, it calls Inventory Service.
4. Then it calls Shipping Service.
5. Finally, it updates the order status.

Orchestrating in Microservices : Centralized & Decentralized | by Nikhil Jha | Oct, 2023 | Medium | Embracing Microservices

[medium.com](<https://medium.com/embracing-microservices/orchestrating-in-microservices-centralized-decentralized-856019899ad7?utm_source=chatgpt.com>)

Example using Spring Boot:

java

```java
@Service
public class OrderOrchestrator {

    public void processOrder(Order order) {

        paymentService.processPayment(order);

        inventoryService.updateInventory(order);

        shippingService.createShipment(order);

        orderService.updateStatus(
            order.getId(), "COMPLETED"
        );
    }
}
```

Here, Order Orchestrator controls the complete business workflow.

## 2. Choreography

In choreography, there is no central controller managing the complete workflow.

Each microservice independently listens for events and performs its responsibility.

Services communicate through an event broker such as Kafka or RabbitMQ.

Example: Order Processing

1. Order Service creates an order and publishes `OrderCreated`.
2. Payment Service listens for `OrderCreated` and processes payment.
3. Payment Service publishes `PaymentCompleted`.
4. Inventory Service listens for `PaymentCompleted` and updates inventory.
5. Inventory Service publishes `InventoryUpdated`.
6. Shipping Service listens for `InventoryUpdated` and creates a shipment.

Event-Driven Microservices Architecture | Conduktor

[conduktor.io](<https://www.conduktor.io/glossary/event-driven-microservices-architecture?utm_source=chatgpt.com>)

Example using Spring Boot and Kafka:

Order Service publishes an event:

java

```java
kafkaTemplate.send(
    "order-events",
    new OrderCreated(orderId)
);
```

Payment Service listens:

java

```java
@KafkaListener(topics = "order-events")
public void processPayment(OrderCreated event) {

    paymentService.process(event.orderId());

    kafkaTemplate.send(
        "payment-events",
        new PaymentCompleted(event.orderId())
    );
}
```

Inventory Service listens:

java

```java
@KafkaListener(topics = "payment-events")
public void updateInventory(PaymentCompleted event) {

    inventoryService.update(event.orderId());

    kafkaTemplate.send(
        "inventory-events",
        new InventoryUpdated(event.orderId())
    );
}
```

Each service independently reacts to events without a central orchestrator.

## 3. Key Differences

| Feature | Orchestration | Choreography |
| --- | --- | --- |
| Controller | Central orchestrator | No central controller |
| Communication | Command-based | Event-based |
| Coupling | More centralized coordination | Usually more decentralized |
| Complexity | Easier to understand initially | Can become complex with many events |
| Scalability | Depends on orchestrator design | Services can scale independently |
| Failure handling | Managed through workflow | Managed through events and consumers |
| Monitoring | Central workflow visibility | Requires distributed event tracing |
| Best suited for | Complex workflows | Event-driven systems |

## 4. Real-World Example

Consider an e-commerce application.

Orchestration flow

Order Orchestrator

Controls the workflow

Payment

Inventory

Shipping

Choreography flow

Order Service

Publishes OrderCreated

Kafka Event

Payment Service

Publishes PaymentCompleted

Kafka Event

Inventory Service

Publishes InventoryUpdated

Kafka Event

Shipping Service

Creates shipment

## 5. What happens if Payment Service fails?

In Orchestration:

- The orchestrator detects the payment failure.
- It can retry the payment operation.
- It can execute a compensating transaction if necessary.
- It can update the order status to FAILED.

In Choreography:

- Payment Service publishes a payment failure event.
- Other interested services consume that event.
- Order Service can update the order status.
- Compensation is coordinated through additional events.

Both approaches can implement the Saga pattern to manage distributed transactions.

## 6. When should we use each approach?

| Scenario | Recommended approach |
| --- | --- |
| Complex business workflow | Orchestration |
| Many independent event consumers | Choreography |
| Centralized workflow monitoring | Orchestration |
| Loosely coupled event-driven architecture | Choreography |
| Complex compensation logic | Often orchestration |
| Asynchronous event processing | Often choreography |

## 7. Interview Conclusion

"Orchestration uses a central controller to coordinate multiple microservices, whereas choreography uses events where each microservice independently reacts to events published by other services.

For example, in an e-commerce application, we can use orchestration to control the complete order-processing workflow, or choreography using Kafka events to coordinate Order, Payment, Inventory, and Shipping services.

Both approaches are useful depending on business complexity, scalability, and coupling requirements."

Easy way to remember:

- Orchestration = One leader controls everyone.
- Choreography = Everyone reacts to events independently.
  
## 15. Common Interview Traps
    These are common questions where technically correct but incomplete answers can hurt an interview.

Interview Question

Common Wrong Answer

Better Answer

Are microservices always better?

Yes

Depends on business and operational needs

Does Kafka guarantee exactly-once business execution?

Yes

Processing guarantees require careful design

Does JWT provide authorization automatically?

Yes

Authentication and authorization are different

Should every service have its own database server?

Yes

Each service needs clear data ownership; physical infrastructure can be shared

Should all failures be retried?

Yes

Retry only eligible failures

Does a circuit breaker replace timeouts?

Yes

They solve different problems

Does Kubernetes restart every unhealthy application?

Yes

Liveness and readiness have different responsibilities

Does Redis guarantee database consistency?

Yes

Cache consistency needs explicit design

Does an API Gateway eliminate the need for security inside services?

Yes

Resource services must enforce authorization

Does adding more Kafka consumers always increase throughput?

Yes

Partition count and processing bottlenecks matter

Does a rolling deployment guarantee zero downtime?

Yes

Compatibility, readiness, and graceful shutdown matter

Is a timeout proof that a remote operation failed?

Yes

The operation may have succeeded without a response

### 16. Quick Revision Cheat Sheet
    Spring Boot
    Concept

Key Point

Dependency Injection

IoC container manages dependencies

@Component

Generic Spring-managed component

@Service

Service-layer component

@Repository

Persistence-layer component

@RestController

REST controller

@Configuration

Java-based configuration

@Bean

Registers a bean

@Transactional

Defines transaction boundaries

@ControllerAdvice

Centralized exception handling

Actuator

Application health and metrics

Microservices
Concept

Key Point

API Gateway

Central routing and cross-cutting policies

Service Discovery

Identifies service instances

Load Balancing

Distributes traffic

Circuit Breaker

Prevents repeated calls to failing dependencies

Bulkhead

Isolates resource usage

Saga

Manages distributed workflows

Outbox

Addresses the database/event dual-write problem

CQRS

Separates command and query responsibilities

Eventual Consistency

Data converges asynchronously

Idempotency

Repeated requests do not repeat business effects

Kafka
Concept

Key Point

Producer

Publishes records

Consumer

Reads records

Topic

Logical event stream

Partition

Unit of ordering and parallelism

Offset

Position in a partition

Consumer Group

Coordinates consumer processing

Consumer Lag

Difference between produced and consumed positions

Dead-Letter Topic

Stores messages that exhaust failure handling

Retention

Controls how long records are stored

Replication

Improves availability and durability

Database
Concept

Key Point

Index

Improves suitable lookup operations

Composite Index

Supports queries using multiple columns

Optimistic Locking

Detects conflicting updates

Pessimistic Locking

Acquires locks before modification

Connection Pool

Reuses database connections

N+1 Problem

Excessive queries caused by relationship loading

Pagination

Retrieves data in bounded portions

Keyset Pagination

Uses ordered key values to continue through records

ACID

Atomicity, Consistency, Isolation, Durability

Flyway

Database migration tool

Redis
Concept

Key Point

Cache-Aside

Application loads cache on demand

TTL

Time to live

Cache Invalidation

Removing or updating stale entries

Cache Stampede

Many requests regenerate the same missing entry

Distributed Lock

Coordinates access across processes

Pub/Sub

Message distribution without durable queue semantics

Kubernetes
Concept

Key Point

Pod

Smallest deployable workload unit

Deployment

Manages replicas and rollouts

Service

Stable networking

Ingress

External HTTP/HTTPS routing

ConfigMap

Non-sensitive configuration

Secret

Sensitive configuration data

Readiness Probe

Controls traffic eligibility

Liveness Probe

Controls restart decisions

Startup Probe

Allows time for application startup

HPA

Horizontal Pod Autoscaler

---

## 17. Advanced Spring Boot and Spring Cloud Questions
### Q59. What is the difference between Spring Cloud Config Server and Kubernetes ConfigMap?
    Spring Cloud Config

Kubernetes ConfigMap

Centralized external configuration

Kubernetes-native configuration

Supports Git-backed configuration

Stores cluster configuration

Supports configuration management across environments

Supports pod configuration

Can integrate with refresh mechanisms

Changes require suitable application reload or restart behavior

Interview Answer
"Spring Cloud Config is useful when multiple applications need centralized configuration management. Kubernetes ConfigMaps are useful for environment-specific configuration within Kubernetes. The choice depends on deployment architecture and operational requirements."

### Q60. What is the difference between Feign Client, RestClient, and WebClient?
Client

Use Case

OpenFeign

Declarative HTTP clients

RestClient

Synchronous HTTP communication

WebClient

Non-blocking reactive HTTP communication

OpenFeign Example

java
@FeignClient(name = "product-service")
public interface ProductClient {

    @GetMapping("/api/products/{id}")
    ProductDto getProduct(@PathVariable Long id);
}
RestClient Example

java
@Service
public class ProductClient {

    private final RestClient client;

    public ProductClient(RestClient.Builder builder) {
        this.client = builder
                .baseUrl("http://product-service")
                .build();
    }

    public ProductDto getProduct(Long id) {
        return client.get()
                .uri("/api/products/{id}", id)
                .retrieve()
                .body(ProductDto.class);
    }
}
Interview Trap
WebClient is not automatically faster for every application. Its non-blocking model is particularly useful when the application is designed to use reactive processing end to end.

### Q61. What is the difference between @Async and CompletableFuture?
@Async allows Spring-managed methods to execute asynchronously through a configured executor.

CompletableFuture provides an API for composing asynchronous operations.

Both require appropriate executor configuration.

Exceptions must


---
