Below is a complete working example using Spring Boot Microservices that handles the scenario:

- Product Service is running normally.
- Inventory Service is unavailable.
- Order Service checks inventory before confirming an order.
- If Inventory Service is down, the order is not confirmed.
- Circuit Breaker prevents repeated calls to the failing service.
- Retry and timeout provide resilience.
- The customer receives a meaningful error response.

1. Project architecture

We'll create three independent Spring Boot services.

Order Service

Port 8081 — Handles customer orders

UPProduct Service

Port 8082

DOWNInventory Service

Port 8083

Order Service calls both services before confirming an order.

2. Project structure

text

microservices-demo/
│
├── product-service/
│   └── src/main/java/com/demo/product/
│       ├── ProductApplication.java
│       └── ProductController.java
│
├── inventory-service/
│   └── src/main/java/com/demo/inventory/
│       ├── InventoryApplication.java
│       └── InventoryController.java
│
└── order-service/
    └── src/main/java/com/demo/order/
        ├── OrderApplication.java
        ├── OrderController.java
        ├── OrderService.java
        ├── ProductClient.java
        ├── InventoryClient.java
        └── GlobalExceptionHandler.java

3. Product Service

pom.xml

Use this Maven dependency file for Product Service, Inventory Service, and Order Service. For the Order Service, we'll add Resilience4j dependencies separately.

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>product-service</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.5</version>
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
    </dependencies>
</project>


ProductApplication.java

java


package com.demo.product;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProductApplication {

    public static void main(String[] args) {
        SpringApplication.run(ProductApplication.class, args);
    }
}


ProductController.java

java


package com.demo.product;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/products")
public class ProductController {

    @GetMapping("/{id}")
    public Product getProduct(@PathVariable Long id) {

        if (id != 1) {
            throw new RuntimeException("Product not found");
        }

        return new Product(1L, "Laptop", 50000);
    }

    record Product(Long id, String name, double price) {}
}


application.properties

properties

server.port=8082
spring.application.name=product-service

Product Service is now running on port 8082.

4. Inventory Service

Inventory Service will check and reserve stock.

pom.xml

Use the same Spring Boot Maven dependencies shown above, changing the artifact ID to inventory-service.

InventoryApplication.java

java


package com.demo.inventory;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class InventoryApplication {

    public static void main(String[] args) {
        SpringApplication.run(InventoryApplication.class, args);
    }
}


InventoryController.java

java


package com.demo.inventory;

import org.springframework.web.bind.annotation.*;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

@RestController
@RequestMapping("/inventory")
public class InventoryController {

    private final ConcurrentHashMap<Long, AtomicInteger> stock =
            new ConcurrentHashMap<>();

    public InventoryController() {
        stock.put(1L, new AtomicInteger(10));
    }

    @PostMapping("/reserve")
    public InventoryResponse reserve(
            @RequestBody InventoryRequest request) {

        AtomicInteger available = stock.get(request.productId());

        if (available == null) {
            return new InventoryResponse(false,
                    "Product inventory not found");
        }

        while (true) {
            int current = available.get();

            if (current < request.quantity()) {
                return new InventoryResponse(false,
                        "Insufficient stock");
            }

            if (available.compareAndSet(
                    current, current - request.quantity())) {

                return new InventoryResponse(true,
                        "Inventory reserved successfully");
            }
        }
    }

    record InventoryRequest(Long productId, int quantity) {}

    record InventoryResponse(boolean success, String message) {}
}


application.properties

properties

server.port=8083
spring.application.name=inventory-service

Inventory Service is running on port 8083.

5. Order Service (Main logic)

This is the most important part.

The Order Service:

1. Gets product details.
2. Calls Inventory Service to reserve stock.
3. Creates the order only if inventory reservation succeeds.
4. Returns HTTP 503 if Inventory Service is down.

pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xmlns:xs="http://www.w3.org/2001/XMLSchema"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>order-service</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.5</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>17</java.version>
        <resilience4j.version>2.3.0</resilience4j.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>

        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-spring-boot3</artifactId>
            <version>${resilience4j.version}</version>
        </dependency>
    </dependencies>
</project>


OrderApplication.java

java


package com.demo.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class OrderApplication {

    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}


ProductClient.java

java


package com.demo.order;

import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
public class ProductClient {

    private final RestClient restClient;

    public ProductClient() {
        this.restClient = RestClient.builder()
                .baseUrl("http://localhost:8082")
                .build();
    }

    public Product getProduct(Long id) {

        return restClient.get()
                .uri("/products/{id}", id)
                .retrieve()
                .body(Product.class);
    }

    public record Product(Long id, String name, double price) {}
}


InventoryClient.java

Here we implement Retry and Circuit Breaker.

java


package com.demo.order;

import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;

@Component
public class InventoryClient {

    private final RestClient restClient;

    public InventoryClient() {
        this.restClient = RestClient.builder()
                .baseUrl("http://localhost:8083")
                .build();
    }

    @Retry(name = "inventory")
    @CircuitBreaker(
        name = "inventory",
        fallbackMethod = "inventoryFallback"
    )
    public InventoryResponse reserve(
            Long productId, int quantity) {

        InventoryRequest request =
                new InventoryRequest(productId, quantity);

        return restClient.post()
                .uri("/inventory/reserve")
                .body(request)
                .retrieve()
                .body(InventoryResponse.class);
    }

    public InventoryResponse inventoryFallback(
            Long productId,
            int quantity,
            Throwable exception) {

        throw new InventoryUnavailableException(
                "Inventory Service is temporarily unavailable. "
                + "Please try again later."
        );
    }

    public record InventoryRequest(Long productId, int quantity) {}

    public record InventoryResponse(
            boolean success, String message) {}
}


InventoryUnavailableException.java

java


package com.demo.order;

public class InventoryUnavailableException
        extends RuntimeException {

    public InventoryUnavailableException(String message) {
        super(message);
    }
}


OrderService.java

java


package com.demo.order;

import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final ProductClient productClient;
    private final InventoryClient inventoryClient;

    public OrderService(
            ProductClient productClient,
            InventoryClient inventoryClient) {

        this.productClient = productClient;
        this.inventoryClient = inventoryClient;
    }

    public OrderResponse placeOrder(
            Long productId, int quantity) {

        // Step 1: Get product details
        ProductClient.Product product =
                productClient.getProduct(productId);

        if (quantity <= 0) {
            throw new IllegalArgumentException(
                    "Quantity must be greater than zero");
        }

        // Step 2: Reserve inventory
        InventoryClient.InventoryResponse inventory =
                inventoryClient.reserve(productId, quantity);

        // Step 3: Do not create order if reservation fails
        if (inventory == null || !inventory.success()) {
            throw new IllegalStateException(
                    inventory == null
                            ? "Inventory reservation failed"
                            : inventory.message());
        }

        // Step 4: Confirm order
        return new OrderResponse(
                "SUCCESS",
                "Order placed successfully",
                product.name(),
                quantity,
                product.price() * quantity
        );
    }

    public record OrderResponse(
            String status,
            String message,
            String productName,
            int quantity,
            double totalAmount) {}
}


OrderController.java

java


package com.demo.order;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public OrderService.OrderResponse createOrder(
            @RequestBody OrderRequest request) {

        return orderService.placeOrder(
                request.productId(),
                request.quantity()
        );
    }

    public record OrderRequest(Long productId, int quantity) {}
}


GlobalExceptionHandler.java

This ensures the customer receives a proper error instead of an internal server error.

java


package com.demo.order;

import org.springframework.http.*;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(InventoryUnavailableException.class)
    public ResponseEntity<ErrorResponse> handleInventoryDown(
            InventoryUnavailableException ex) {

        return ResponseEntity
                .status(HttpStatus.SERVICE_UNAVAILABLE)
                .body(new ErrorResponse(
                        "SERVICE_UNAVAILABLE",
                        ex.getMessage()
                ));
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<ErrorResponse> handleBadRequest(
            IllegalArgumentException ex) {

        return ResponseEntity.badRequest().body(
                new ErrorResponse("BAD_REQUEST", ex.getMessage())
        );
    }

    @ExceptionHandler(IllegalStateException.class)
    public ResponseEntity<ErrorResponse> handleConflict(
            IllegalStateException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT).body(
                new ErrorResponse("ORDER_FAILED", ex.getMessage())
        );
    }

    public record ErrorResponse(String error, String message) {}
}


6. Configure Retry, Circuit Breaker and Timeout

Create application.properties in Order Service.

application.properties

properties

server.port=8081
spring.application.name=order-service

# Circuit Breaker Configuration
resilience4j.circuitbreaker.instances.inventory.sliding-window-size=5
resilience4j.circuitbreaker.instances.inventory.minimum-number-of-calls=3
resilience4j.circuitbreaker.instances.inventory.failure-rate-threshold=50
resilience4j.circuitbreaker.instances.inventory.wait-duration-in-open-state=10s
resilience4j.circuitbreaker.instances.inventory.permitted-number-of-calls-in-half-open-state=2
resilience4j.circuitbreaker.instances.inventory.automatic-transition-from-open-to-half-open-enabled=true

# Retry Configuration
resilience4j.retry.instances.inventory.max-attempts=2
resilience4j.retry.instances.inventory.wait-duration=500ms

Add timeout to InventoryClient.java

Replace its constructor with this version:

java

import java.time.Duration;
import org.springframework.http.client.SimpleClientHttpRequestFactory;

// Inside InventoryClient:

public InventoryClient() {

    SimpleClientHttpRequestFactory factory =
            new SimpleClientHttpRequestFactory();

    factory.setConnectTimeout(Duration.ofSeconds(2));
    factory.setReadTimeout(Duration.ofSeconds(2));

    this.restClient = RestClient.builder()
            .baseUrl("http://localhost:8083")
            .requestFactory(factory)
            .build();
}

This prevents Order Service from waiting indefinitely when Inventory Service is unavailable.

7. Run the complete application

Start each service in a separate terminal.

Terminal 1 — Product Service

bash

cd product-service
mvn spring-boot:run

Terminal 2 — Inventory Service

bash

cd inventory-service
mvn spring-boot:run

Terminal 3 — Order Service

bash

cd order-service
mvn spring-boot:run

All three services should start successfully.

8. Test the application using Postman

Scenario A: Both services are running

Expected: Order successfulSend a POST request:

POSThttp://localhost:8081/orders

Body → raw → JSON:

json

{
    "productId": 1,
    "quantity": 2
}

Expected response:

json

{
    "status": "SUCCESS",
    "message": "Order placed successfully",
    "productName": "Laptop",
    "quantity": 2,
    "totalAmount": 100000.0
}

Scenario B: Inventory Service is down

Expected: Order rejected1. Stop Inventory Service.
2. Keep Product Service running.
3. Send the same POST request again.
4. Order Service attempts the inventory reservation.
5. After the configured retry attempts, the fallback executes.

Expected response:

json


{
    "error": "SERVICE_UNAVAILABLE",
    "message": "Inventory Service is temporarily unavailable. Please try again later."
}


HTTP status:

http

503 Service Unavailable

Important: The order is not confirmed and no successful order response is returned.

Scenario C: Inventory Service comes back up

1. Restart Inventory Service.
2. Wait for the circuit breaker to transition to half-open.
3. Make another order request.
4. If the inventory calls succeed, the circuit breaker closes.
5. The order can now be placed successfully.

9. Expected system behavior

Component | Inventory UP | Inventory DOWN
Product Service | Working | Working
Inventory Service | Working | Failed
Order Service | Accepts valid orders | Rejects new orders
Circuit Breaker | Closed | Opens after failures
Customer | Order confirmation | Temporary error

10. What concepts does this solution demonstrate?

Concept | Implementation
Microservices | Three independent services
Service-to-service communication | Spring RestClient
Fault tolerance | Circuit Breaker
Retry mechanism | Resilience4j Retry
Timeout | HTTP request timeout
Graceful degradation | Product browsing remains available
Exception handling | GlobalExceptionHandler
HTTP status handling | 503 Service Unavailable

11. Important production considerations

This is a runnable learning example, not a complete production order-management system.

For production, also implement:

- Database: Persist orders and inventory.
- Idempotency: Prevent duplicate orders when customers retry.
- Saga pattern: Compensate for inventory reservations if a later order-persistence step fails.
- Authentication: Secure service-to-service communication.
- Monitoring: Track service failures and circuit-breaker state.
- Distributed tracing: Track a request across all three services.

The main interview answer:

When Inventory Service is down, Order Service should fail gracefully rather than confirm an unverified order. It should use timeout, retry, and circuit breaker patterns, return HTTP 503 to the customer, and keep Product Service operational.

This demonstrates the core microservices principle of Fault Tolerance and Resilience.
