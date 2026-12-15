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

---
Complete Spring Boot Code: Retry + Circuit Breaker + Timeout

Let's implement a real-world scenario:

Product Service calls Inventory Service. Inventory Service sometimes returns HTTP 500 or becomes unavailable.

We will implement:

1. Spring Boot REST API.
2. RestClient for communication.
3. Resilience4j Retry.
4. Exponential backoff.
5. Circuit Breaker.
6. Timeout.
7. Fallback response.
8. Idempotency key for safe inventory reservation retries.

1. Architecture

Client

POST /products/1/reserve

Product Service

Retry + Circuit Breaker + Timeout

Resilience4j

Controls retries and circuit state

Inventory Service

Stock reservation API

We'll use two separate Spring Boot applications.

- Product Service: port 8081
- Inventory Service: port 8082

2. Project dependencies

For Product Service, use Spring Boot 3.x and a compatible Spring Cloud release train.

pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>product-service</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.5</version>
    </parent>

    <properties>
        <java.version>17</java.version>
        <spring-cloud.version>2024.0.1</spring-cloud.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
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


3. Product Service configuration

application.yml

yaml


server:
  port: 8081

inventory:
  service:
    url: http://localhost:8082

resilience4j:
  retry:
    instances:
      inventoryRetry:
        maxAttempts: 3
        waitDuration: 1s
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        enableRandomizedWait: true
        retryExceptions:
          - org.springframework.web.client.HttpServerErrorException
          - org.springframework.web.client.ResourceAccessException

  circuitbreaker:
    instances:
      inventoryCircuitBreaker:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 5
        minimumNumberOfCalls: 3
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 2
        automaticTransitionFromOpenToHalfOpenEnabled: true


This configuration means:

- Maximum 3 attempts, including the original request.
- Exponential backoff with randomized delay.
- Circuit breaker opens when the failure threshold is reached.
- Circuit breaker stays open for 10 seconds before testing recovery.

4. Create Product Service classes

A. Main application

ProductApplication.java

java

package com.demo.product;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProductApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            ProductApplication.class, args
        );
    }
}

B. DTO classes

ReserveRequest.java

java

package com.demo.product;

public record ReserveRequest(
    Long productId,
    int quantity
) {}

InventoryResponse.java

java

package com.demo.product;

public record InventoryResponse(
    Long productId,
    int quantity,
    String status,
    String message
) {}

C. Configure HTTP timeout

RestClientConfig.java

java

package com.demo.product;

import java.time.Duration;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.JdkClientHttpRequestFactory;
import org.springframework.web.client.RestClient;

import java.net.http.HttpClient;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient inventoryRestClient() {

        HttpClient httpClient = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(2))
            .build();

        JdkClientHttpRequestFactory factory =
            new JdkClientHttpRequestFactory(httpClient);

        factory.setReadTimeout(Duration.ofSeconds(3));

        return RestClient.builder()
            .baseUrl("http://localhost:8082")
            .requestFactory(factory)
            .build();
    }
}

This gives us:

- 2-second connection timeout.
- 3-second response timeout.

D. Inventory Client

InventoryClient.java

java

package com.demo.product;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
public class InventoryClient {

    private final RestClient restClient;

    public InventoryClient(
        RestClient inventoryRestClient) {

        this.restClient = inventoryRestClient;
    }

    public InventoryResponse reserveStock(
            ReserveRequest request,
            String idempotencyKey) {

        return restClient.post()
            .uri("/inventory/reserve")
            .header("Idempotency-Key", idempotencyKey)
            .contentType(MediaType.APPLICATION_JSON)
            .body(request)
            .retrieve()
            .body(InventoryResponse.class);
    }
}

The same idempotency key will be used on every retry.

E. Resilience configuration

ResilienceConfig.java

java

package com.demo.product;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import io.github.resilience4j.retry.Retry;
import io.github.resilience4j.retry.RetryRegistry;

import io.github.resilience4j.circuitbreaker.CircuitBreaker;
import io.github.resilience4j.circuitbreaker.CircuitBreakerRegistry;

@Configuration
public class ResilienceConfig {

    @Bean
    public Retry inventoryRetry(
            RetryRegistry registry) {

        return registry.retry("inventoryRetry");
    }

    @Bean
    public CircuitBreaker inventoryCircuitBreaker(
            CircuitBreakerRegistry registry) {

        return registry.circuitBreaker(
            "inventoryCircuitBreaker"
        );
    }
}

F. Product Service – Main business logic

ProductService.java

java

package com.demo.product;

import java.util.function.Supplier;

import org.springframework.stereotype.Service;

import io.github.resilience4j.retry.Retry;
import io.github.resilience4j.circuitbreaker.CircuitBreaker;

import io.github.resilience4j.decorators.Decorators;

@Service
public class ProductService {

    private final InventoryClient inventoryClient;
    private final Retry retry;
    private final CircuitBreaker circuitBreaker;

    public ProductService(
            InventoryClient inventoryClient,
            Retry inventoryRetry,
            CircuitBreaker inventoryCircuitBreaker) {

        this.inventoryClient = inventoryClient;
        this.retry = inventoryRetry;
        this.circuitBreaker = inventoryCircuitBreaker;
    }

    public InventoryResponse reserveStock(
            ReserveRequest request,
            String idempotencyKey) {

        Supplier<InventoryResponse> operation =
            () -> inventoryClient.reserveStock(
                request,
                idempotencyKey
            );

        // Circuit Breaker surrounds the retry operation.
        Supplier<InventoryResponse> protectedOperation =
            Decorators.ofSupplier(operation)
                .withRetry(retry)
                .withCircuitBreaker(circuitBreaker)
                .decorate();

        try {

            return protectedOperation.get();

        } catch (Exception exception) {

            System.out.println(
                "Inventory Service unavailable: "
                + exception.getMessage()
            );

            return new InventoryResponse(
                request.productId(),
                request.quantity(),
                "PENDING",
                "Inventory reservation could not be confirmed"
            );
        }
    }
}

Notice the order:

Retry → Circuit Breaker

The circuit breaker wraps the entire retry operation. Therefore, one exhausted retry sequence counts as one failed call to the circuit breaker.

We return PENDING rather than claiming that stock was reserved or that it is unavailable. In a production order workflow, this outcome should be persisted and reconciled.

G. Product Controller

ProductController.java

java

package com.demo.product;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

import org.springframework.web.bind.annotation.*;

import java.util.UUID;

@RestController
@RequestMapping("/products")
public class ProductController {

    private final ProductService productService;

    public ProductController(
            ProductService productService) {

        this.productService = productService;
    }

    @PostMapping("/{productId}/reserve")
    public ResponseEntity<InventoryResponse> reserveStock(

            @PathVariable Long productId,

            @RequestHeader("Idempotency-Key")
            String idempotencyKey,

            @RequestBody ReserveRequest request) {

        if (!productId.equals(request.productId())
                || request.quantity() <= 0
                || idempotencyKey.isBlank()) {

            return ResponseEntity.badRequest().build();
        }

        InventoryResponse response =
            productService.reserveStock(
                request,
                idempotencyKey
            );

        if ("PENDING".equals(response.status())) {
            return ResponseEntity
                .status(HttpStatus.SERVICE_UNAVAILABLE)
                .body(response);
        }

        return ResponseEntity.ok(response);
    }
}

For this endpoint, the client must generate an idempotency key once per logical reservation and reuse it when retrying.

5. Create Inventory Service

Now create a second Spring Boot application.

pom.xml needs only:

xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

application.yml

yaml

server:
  port: 8082

A. Inventory DTO

InventoryResponse.java

java

package com.demo.inventory;

public record InventoryResponse(
    Long productId,
    int quantity,
    String status,
    String message
) {}

ReserveRequest.java

java

package com.demo.inventory;

public record ReserveRequest(
    Long productId,
    int quantity
) {}

B. Inventory Service

For this demonstration, use an in-memory stock store and idempotency store. In production, both must be persisted in a database.

InventoryService.java

java

package com.demo.inventory;

import java.util.concurrent.ConcurrentHashMap;
import java.util.Map;

import org.springframework.stereotype.Service;

@Service
public class InventoryService {

    private final Map<Long, Integer> stock =
        new ConcurrentHashMap<>();

    private final Map<String, InventoryResponse> processed =
        new ConcurrentHashMap<>();

    public InventoryService() {
        stock.put(1L, 100);
    }

    public synchronized InventoryResponse reserve(
            String key,
            ReserveRequest request) {

        // Check duplicate request
        if (processed.containsKey(key)) {
            return processed.get(key);
        }

        int available = stock.getOrDefault(
            request.productId(), 0
        );

        InventoryResponse response;

        if (available < request.quantity()) {

            response = new InventoryResponse(
                request.productId(),
                request.quantity(),
                "FAILED",
                "Insufficient stock"
            );

        } else {

            stock.put(
                request.productId(),
                available - request.quantity()
            );

            response = new InventoryResponse(
                request.productId(),
                request.quantity(),
                "SUCCESS",
                "Stock reserved successfully"
            );
        }

        // Store result for future duplicate requests
        processed.put(key, response);

        return response;
    }
}

C. Inventory Controller

InventoryController.java

java

package com.demo.inventory;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/inventory")
public class InventoryController {

    private final InventoryService inventoryService;

    public InventoryController(
            InventoryService inventoryService) {

        this.inventoryService = inventoryService;
    }

    @PostMapping("/reserve")
    public InventoryResponse reserve(

            @RequestHeader("Idempotency-Key")
            String key,

            @RequestBody ReserveRequest request) {

        return inventoryService.reserve(key, request);
    }
}

The synchronized method makes the demonstration safe for concurrent requests within one JVM. For multiple Inventory Service instances, use a database unique constraint and transactional stock updates instead.

Also, a production implementation must reject reuse of an idempotency key with a different request payload.

6. Test the complete application

Start both applications.

Product Service

Port 8081

Inventory Service

Port 8082

Send this request using Postman:

http

POST http://localhost:8081/products/1/reserve

Headers:

http

Content-Type: application/json
Idempotency-Key: order-101-reservation

Body:

json

{
    "productId": 1,
    "quantity": 2
}

Expected response:

json

{
    "productId": 1,
    "quantity": 2,
    "status": "SUCCESS",
    "message": "Stock reserved successfully"
}

Success Stock reduced from 100 to 98.

Test retry behavior

Stop Inventory Service and send the same request.

Product Service will:

1. Attempt the HTTP request.
2. Retry after increasing delays.
3. Stop after three total attempts.
4. Return a pending response with HTTP 503.

Example:

json

{
    "productId": 1,
    "quantity": 2,
    "status": "PENDING",
    "message": "Inventory reservation could not be confirmed"
}

Start Inventory Service again. The client can safely retry with the same idempotency key, provided the reservation operation is durably idempotent.

7. Important production improvements

The above code demonstrates the main patterns. Before production, add:

Requirement | Implementation
Durable idempotency | Database unique constraint
Safe stock reduction | Conditional SQL update
Retry | Resilience4j
Circuit breaker | Resilience4j
Timeout | HTTP client configuration
Unknown reservation outcome | Reservation status API
Multiple service instances | Shared database and distributed coordination
Monitoring | Spring Boot Actuator and metrics
Recovery | Persistent pending reservations and reconciliation

For example, stock reduction should be atomic at the database level:

sql

UPDATE inventory
SET quantity = quantity - :requested
WHERE product_id = :productId
AND quantity >= :requested;

If the affected row count is zero, there is insufficient stock.

8. Final interview explanation

If the interviewer asks, "How do you handle HTTP 500 from another microservice?", you can say:

"I use Resilience4j Retry with exponential backoff and jitter for transient failures. I configure connection and response timeouts so requests don't wait indefinitely.

If the downstream service continues failing, I use Circuit Breaker to stop sending unnecessary requests.

For operations such as payment or inventory reservation, I also implement idempotency keys to prevent duplicate execution when retrying.

If the operation's outcome is unknown, I don't assume it failed. I check its status or reconcile it before confirming the business operation."

Remember these four patterns:

- Retry → Try again.
- Timeout → Don't wait forever.
- Circuit Breaker → Stop calling an unhealthy service.
- Idempotency → Don't execute the same business operation twice.

This combination is one of the most important resilience strategies in Spring Boot microservices.
