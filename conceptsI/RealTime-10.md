Yes, but not blindly. Whether you should retry depends on the cause of HTTP 500, the operation being performed, and whether it is safe to execute again.

In microservices, this is called Retry Pattern.

Let's understand with an e-commerce example.

1. Real-world scenario

Product Service calls Inventory Service to reserve stock.

http

POST /inventory/reserve

Inventory Service returns:

http

HTTP 500 Internal Server Error

What should Product Service do?

There are three possibilities:

1. Inventory Service temporarily crashed.
2. Database connection temporarily failed.
3. Inventory Service processed the request but failed while returning the response.

The third possibility is particularly dangerous.

The stock might already have been reserved even though Product Service received HTTP 500.

If Product Service retries blindly, stock could be reserved twice.

2. When should you retry?

HTTP status | Retry? | Reason
400 Bad Request | No | Invalid request
401 Unauthorized | No | Authentication issue
403 Forbidden | No | Permission issue
404 Not Found | Usually no | Resource not found
429 Too Many Requests | Yes | Respect Retry-After
500 Internal Server Error | Sometimes | Depends on the failure
502 Bad Gateway | Usually | Temporary upstream failure
503 Service Unavailable | Usually | Service temporarily unavailable
504 Gateway Timeout | Carefully | Operation may have completed

A 500 does not tell you whether the operation was performed. Check the operation's outcome before repeating a potentially non-idempotent operation.

3. Implement Retry with Exponential Backoff

Suppose Inventory Service is temporarily unavailable.

Instead of continuously retrying, gradually increase the waiting time.

Retry strategy

1. First attempt
   Immediately → HTTP 500
2. First retry
   Wait 1 second
3. Second retry
   Wait 2 seconds
4. Third retry
   Wait 4 seconds
5. Stop
   Retry exhaustedReturn an appropriate error or initiate recovery.

This is called exponential backoff.

Add random jitter to avoid multiple services retrying simultaneously.

4. Spring Boot implementation using Resilience4j

Add dependencies:

xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>

Step 1: Configure retry

application.yml

yaml

resilience4j:
  retry:
    instances:
      inventoryRetry:
        maxAttempts: 3
        waitDuration: 1s
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        retryExceptions:
          - java.io.IOException
          - org.springframework.web.client.HttpServerErrorException

Step 2: Apply retry

java

@Service
public class ProductService {

    private final InventoryClient inventoryClient;

    public ProductService(InventoryClient inventoryClient) {
        this.inventoryClient = inventoryClient;
    }

    @Retry(name = "inventoryRetry")
    public InventoryResponse checkInventory(Long productId) {

        return inventoryClient.checkStock(productId);
    }
}

This is a basic example. In production, configure retryable exceptions carefully, use timeouts, and ensure the HTTP client converts relevant HTTP responses into exceptions.

For stock reservation, use an idempotency key so retries cannot reserve the same stock twice.

5. What if all retries fail?

This is where the Circuit Breaker Pattern comes in.

Imagine Inventory Service is down for 10 minutes.

Without a circuit breaker, Product Service keeps calling it and wastes resources.

With a circuit breaker:

CLOSEDNormal operation

Requests flow to Inventory Service.

OPENFailure threshold reached

Requests are rejected immediately.

HALF-OPENRecovery check

Allow a limited number of test requests.

CLOSEDService recovered

Normal traffic resumes.

6. What should happen in our e-commerce application?

Suppose Product Service calls Inventory Service to reserve stock.

My recommended strategy:

1. Set a connection and response timeout.
2. Retry transient failures with exponential backoff and jitter.
3. Use the same idempotency key for every retry of the same reservation.
4. Apply a circuit breaker if Inventory Service continues failing.
5. If reservation outcome is unknown, check its status before initiating another reservation.
6. If the operation cannot complete, return an appropriate pending or unavailable response rather than falsely confirming the order.

Important: Don't return a successful order just because retries are exhausted. The business operation must have a confirmed outcome.

7. Retry vs Circuit Breaker vs Timeout

Pattern | Purpose
Retry | Try a failed operation again
Timeout | Stop waiting indefinitely
Circuit Breaker | Stop calling an unhealthy service
Bulkhead | Isolate resources between operations
Fallback | Provide an alternative response or workflow

These patterns are commonly used together.

8. Interview-ready answer

"I would not blindly retry every HTTP 500 response.

First, I would determine whether the error is transient and whether the operation is safe to retry.

For temporary failures, I would use Resilience4j Retry with exponential backoff and jitter, limited attempts, and appropriate timeouts.

For operations like inventory reservation or payment processing, I would implement idempotency to prevent duplicate execution.

If the downstream service continues failing, I would use a Circuit Breaker to prevent repeated calls and protect the calling service.

If the outcome of an operation is unknown, I would check its status before retrying."

9. Test your understanding

Microservices resilience quiz

1. Inventory Service returns HTTP 500 after possibly reserving stock. What should Product Service do?

Immediately retry with a new request ID

Check reservation status or retry with the same idempotency key

Ignore the error

2. Inventory Service is continuously down. Which pattern protects Product Service?

Circuit Breaker

Database normalization

Load balancing only

3. Why use exponential backoff?

To send more requests quickly

To gradually increase retry intervals and reduce load

To guarantee the request succeeds

Submit answers
