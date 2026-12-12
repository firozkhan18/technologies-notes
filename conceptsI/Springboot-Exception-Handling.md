Complete Spring Boot Microservices Project – Order Service & Inventory Service

We will implement a practical microservices architecture using Java 21, Spring Boot, Spring Cloud OpenFeign, Resilience4j, Spring Data JPA, and PostgreSQL.

The main interview scenario:

- Product Service is UP.
- Order Service is UP.
- Inventory Service is DOWN.
- Customer sends POST /orders.
- The system should not crash or make the entire application unavailable.
- The order should be saved as PENDING_INVENTORY.
- Once Inventory Service recovers, the order should be retried and processed.

1. Architecture

Customer

POST /orders

API Gateway

Order Service

Order state machine · Idempotency · Saga orchestration

Reserve inventory

Inventory Service

UPReserve / Release stock

Payment Service

Next stepPayment authorization

PostgreSQL

Orders · Inventory · Idempotency records

Order processing flow

text

Customer
   |
   v
POST /orders
   |
   v
Order Service
   |
   | Save order
   v
PENDING_INVENTORY
   |
   | Call Inventory Service
   |
   +-----------------------+
   |                       |
   v                       v
Inventory UP          Inventory DOWN
   |                       |
   v                       v
Reserve Stock          Timeout
   |                       |
   v                       v
Payment              Circuit Breaker
   |                       |
   v                       v
CONFIRMED           PENDING_INVENTORY
                           |
                           v
                    Background Retry
                           |
                           v
                    Inventory UP
                           |
                           v
                       CONFIRMED

2. Project structure

We will create two independent Spring Boot applications.

text

microservices-demo/
│
├── inventory-service/
│   ├── src/main/java/com/demo/inventory/
│   │   ├── InventoryApplication.java
│   │   ├── controller/
│   │   │   └── InventoryController.java
│   │   ├── service/
│   │   │   └── InventoryService.java
│   │   ├── entity/
│   │   │   └── Inventory.java
│   │   ├── repository/
│   │   │   └── InventoryRepository.java
│   │   └── dto/
│   │       └── ReserveRequest.java
│   └── pom.xml
│
└── order-service/
    ├── src/main/java/com/demo/order/
    │   ├── OrderApplication.java
    │   ├── controller/
    │   │   └── OrderController.java
    │   ├── service/
    │   │   └── OrderService.java
    │   ├── service/
    │   │   └── InventoryClient.java
    │   ├── service/
    │   │   └── PendingOrderScheduler.java
    │   ├── entity/
    │   │   └── Order.java
    │   ├── repository/
    │   │   └── OrderRepository.java
    │   ├── dto/
    │   │   └── CreateOrderRequest.java
    │   └── enums/
    │       └── OrderStatus.java
    └── pom.xml

3. Inventory Service

This service manages available stock and reservations.

3.1 pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>inventory-service</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.5</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
    </dependencies>
</project>


3.2 InventoryApplication.java

java


package com.demo.inventory;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class InventoryApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            InventoryApplication.class, args
        );
    }
}


3.3 Inventory.java

java


package com.demo.inventory.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "inventory")
public class Inventory {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(unique = true, nullable = false)
    private Long productId;

    private int availableQuantity;

    private int reservedQuantity;

    public Long getId() {
        return id;
    }

    public Long getProductId() {
        return productId;
    }

    public void setProductId(Long productId) {
        this.productId = productId;
    }

    public int getAvailableQuantity() {
        return availableQuantity;
    }

    public void setAvailableQuantity(int quantity) {
        this.availableQuantity = quantity;
    }

    public int getReservedQuantity() {
        return reservedQuantity;
    }

    public void setReservedQuantity(int quantity) {
        this.reservedQuantity = quantity;
    }
}


3.4 InventoryRepository.java

Use a database lock so concurrent orders cannot reserve the same stock.

java


package com.demo.inventory.repository;

import com.demo.inventory.entity.Inventory;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import jakarta.persistence.LockModeType;

import java.util.Optional;

public interface InventoryRepository
        extends JpaRepository<Inventory, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT i FROM Inventory i
        WHERE i.productId = :productId
    """)
    Optional<Inventory> findByProductIdForUpdate(
        @Param("productId") Long productId
    );
}


3.5 ReserveRequest.java

java


package com.demo.inventory.dto;

public record ReserveRequest(
    Long orderId,
    Long productId,
    int quantity
) {}


3.6 InventoryService.java

java


package com.demo.inventory.service;

import com.demo.inventory.entity.Inventory;
import com.demo.inventory.repository.InventoryRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class InventoryService {

    private final InventoryRepository repository;

    public InventoryService(InventoryRepository repository) {
        this.repository = repository;
    }

    @Transactional
    public synchronized String reserve(
            Long productId, int quantity) {

        Inventory inventory = repository
            .findByProductIdForUpdate(productId)
            .orElseThrow(() ->
                new RuntimeException("Product not found"));

        if (quantity <= 0) {
            throw new IllegalArgumentException(
                "Quantity must be positive");
        }

        if (inventory.getAvailableQuantity() < quantity) {
            throw new RuntimeException("OUT_OF_STOCK");
        }

        inventory.setAvailableQuantity(
            inventory.getAvailableQuantity() - quantity
        );

        inventory.setReservedQuantity(
            inventory.getReservedQuantity() + quantity
        );

        repository.save(inventory);

        return "STOCK_RESERVED";
    }
}


Important: For a production implementation, reservation must also be idempotent by orderId. We will add that below in the production-hardening section.

3.7 InventoryController.java

java


package com.demo.inventory.controller;

import com.demo.inventory.dto.ReserveRequest;
import com.demo.inventory.service.InventoryService;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/inventory")
public class InventoryController {

    private final InventoryService service;

    public InventoryController(InventoryService service) {
        this.service = service;
    }

    @PostMapping("/reserve")
    public String reserve(
            @RequestBody ReserveRequest request) {

        return service.reserve(
            request.productId(),
            request.quantity()
        );
    }

    @GetMapping("/health")
    public String health() {
        return "Inventory Service UP";
    }
}


3.8 application.properties

properties

server.port=8082

spring.datasource.url=jdbc:h2:mem:inventorydb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.h2.console.enabled=true

4. Order Service

This is the main service responsible for:

- Creating orders.
- Calling Inventory Service.
- Handling timeouts.
- Applying retry and circuit breaker.
- Saving pending orders.
- Processing pending orders after Inventory Service recovers.

4.1 pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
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
        <java.version>21</java.version>
        <resilience4j.version>2.2.0</resilience4j.version>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <dependency>
            <groupId>io.github.resilience4j</groupId>
            <artifactId>resilience4j-spring-boot3</artifactId>
            <version>${resilience4j.version}</version>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aop</artifactId>
        </dependency>

    </dependencies>

</project>


4.2 OrderApplication.java

java


package com.demo.order;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableScheduling;

@SpringBootApplication
@EnableScheduling
public class OrderApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            OrderApplication.class, args
        );
    }
}


4.3 OrderStatus.java

We use an enum to implement the order state machine.

java


package com.demo.order.enums;

public enum OrderStatus {

    PENDING_INVENTORY,

    INVENTORY_RESERVED,

    CONFIRMED,

    FAILED
}


4.4 Order.java

java


package com.demo.order.entity;

import com.demo.order.enums.OrderStatus;

import jakarta.persistence.*;

import java.time.LocalDateTime;

@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private Long productId;

    private int quantity;

    @Column(unique = true, nullable = false)
    private String idempotencyKey;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    private LocalDateTime createdAt;

    public Long getId() {
        return id;
    }

    public Long getProductId() {
        return productId;
    }

    public void setProductId(Long productId) {
        this.productId = productId;
    }

    public int getQuantity() {
        return quantity;
    }

    public void setQuantity(int quantity) {
        this.quantity = quantity;
    }

    public String getIdempotencyKey() {
        return idempotencyKey;
    }

    public void setIdempotencyKey(String key) {
        this.idempotencyKey = key;
    }

    public OrderStatus getStatus() {
        return status;
    }

    public void setStatus(OrderStatus status) {
        this.status = status;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }
}


4.5 OrderRepository.java

java


package com.demo.order.repository;

import com.demo.order.entity.Order;
import com.demo.order.enums.OrderStatus;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;
import java.util.Optional;

public interface OrderRepository
        extends JpaRepository<Order, Long> {

    Optional<Order> findByIdempotencyKey(String key);

    List<Order> findTop100ByStatusOrderByCreatedAtAsc(
        OrderStatus status
    );
}


4.6 CreateOrderRequest.java

java


package com.demo.order.dto;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;

public record CreateOrderRequest(

    @NotNull
    Long productId,

    @Min(1)
    int quantity

) {}


4.7 InventoryClient.java

This class communicates with Inventory Service.

We use Spring RestClient with a connection/read timeout.

java


package com.demo.order.service;

import com.demo.order.dto.ReserveRequest;

import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
public class InventoryClient {

    private final RestClient restClient;

    public InventoryClient(RestClient restClient) {
        this.restClient = restClient;
    }

    public boolean reserve(
            Long orderId,
            Long productId,
            int quantity) {

        String response = restClient.post()
            .uri("/inventory/reserve")
            .body(new ReserveRequest(
                orderId, productId, quantity
            ))
            .retrieve()
            .body(String.class);

        return "STOCK_RESERVED".equals(response);
    }
}


Create the request DTO:

java


package com.demo.order.dto;

public record ReserveRequest(
    Long orderId,
    Long productId,
    int quantity
) {}


4.8 RestClientConfig.java

java


package com.demo.order.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.client.SimpleClientHttpRequestFactory;
import org.springframework.web.client.RestClient;

import java.time.Duration;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient restClient() {

        SimpleClientHttpRequestFactory factory =
            new SimpleClientHttpRequestFactory();

        factory.setConnectTimeout(
            Duration.ofMillis(1000)
        );

        factory.setReadTimeout(
            Duration.ofMillis(2000)
        );

        return RestClient.builder()
            .baseUrl("http://localhost:8082")
            .requestFactory(factory)
            .build();
    }
}


4.9 OrderService.java

This is the most important class.

java


package com.demo.order.service;

import com.demo.order.dto.CreateOrderRequest;
import com.demo.order.entity.Order;
import com.demo.order.enums.OrderStatus;
import com.demo.order.repository.OrderRepository;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;

@Service
public class OrderService {

    private final OrderRepository repository;
    private final InventoryClient inventoryClient;

    public OrderService(
            OrderRepository repository,
            InventoryClient inventoryClient) {

        this.repository = repository;
        this.inventoryClient = inventoryClient;
    }

    @Transactional
    public Order createOrder(
            CreateOrderRequest request,
            String idempotencyKey) {

        // Check duplicate request
        var existing = repository
            .findByIdempotencyKey(idempotencyKey);

        if (existing.isPresent()) {
            Order oldOrder = existing.get();

            if (!oldOrder.getProductId().equals(
                    request.productId())
                || oldOrder.getQuantity() != request.quantity()) {
                throw new IllegalArgumentException(
                    "Idempotency key reused with different request"
                );
            }

            return oldOrder;
        }

        // Create order first
        Order order = new Order();

        order.setProductId(request.productId());
        order.setQuantity(request.quantity());
        order.setIdempotencyKey(idempotencyKey);
        order.setStatus(OrderStatus.PENDING_INVENTORY);
        order.setCreatedAt(LocalDateTime.now());

        repository.saveAndFlush(order);

        // Attempt inventory reservation
        tryInventory(order);

        return order;
    }

    @CircuitBreaker(
        name = "inventoryService",
        fallbackMethod = "inventoryFallback"
    )
    @Retry(name = "inventoryService")
    public boolean reserveInventory(Order order) {

        return inventoryClient.reserve(
            order.getId(),
            order.getProductId(),
            order.getQuantity()
        );
    }

    public boolean inventoryFallback(
            Order order,
            Throwable exception) {

        // Inventory is unavailable.
        // Keep order pending.
        return false;
    }

    @Transactional
    public void tryInventory(Order order) {

        boolean reserved = reserveInventory(order);

        if (reserved) {
            order.setStatus(
                OrderStatus.INVENTORY_RESERVED
            );

            // In this simplified example, payment is
            // assumed successful after stock reservation.
            order.setStatus(OrderStatus.CONFIRMED);

        } else {
            order.setStatus(
                OrderStatus.PENDING_INVENTORY
            );
        }

        repository.save(order);
    }
}


What happens when Inventory Service is down?

- The call times out.
- Resilience4j retries according to the configured policy.
- The circuit breaker opens after enough failures.
- The fallback method executes.
- The order remains PENDING_INVENTORY.
- The API still returns the saved order.

4.10 Important: Separate Resilience4j proxy

Spring AOP annotations such as @Retry and @CircuitBreaker should be called through another Spring bean. Calling an annotated method from another method in the same class bypasses the Spring proxy.

Therefore, move the reservation logic into a separate service.

InventoryReservationService.java

java


package com.demo.order.service;

import com.demo.order.entity.Order;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;

import org.springframework.stereotype.Service;

@Service
public class InventoryReservationService {

    private final InventoryClient inventoryClient;

    public InventoryReservationService(
            InventoryClient inventoryClient) {
        this.inventoryClient = inventoryClient;
    }

    @CircuitBreaker(
        name = "inventoryService",
        fallbackMethod = "inventoryFallback"
    )
    @Retry(name = "inventoryService")
    public boolean reserve(Order order) {

        return inventoryClient.reserve(
            order.getId(),
            order.getProductId(),
            order.getQuantity()
        );
    }

    public boolean inventoryFallback(
            Order order,
            Throwable exception) {

        return false;
    }
}


Now update OrderService.java to inject InventoryReservationService and replace:

java

private final InventoryClient inventoryClient;

with:

java

private final InventoryReservationService reservationService;

Update its constructor accordingly and replace:

java

boolean reserved = reserveInventory(order);

with:

java

boolean reserved = reservationService.reserve(order);

Remove the old reserveInventory() and inventoryFallback() methods from OrderService.

4.11 PendingOrderScheduler.java

This is important.

Suppose Inventory Service is down for five minutes. The customer has already received a pending order response.

How will the order get processed after Inventory Service comes back?

We use a scheduled background process.

java


package com.demo.order.service;

import com.demo.order.entity.Order;
import com.demo.order.enums.OrderStatus;
import com.demo.order.repository.OrderRepository;

import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class PendingOrderScheduler {

    private final OrderRepository repository;
    private final OrderService orderService;

    public PendingOrderScheduler(
            OrderRepository repository,
            OrderService orderService) {

        this.repository = repository;
        this.orderService = orderService;
    }

    @Scheduled(fixedDelay = 10000)
    public void retryPendingOrders() {

        List<Order> pendingOrders =
            repository.findTop100ByStatusOrderByCreatedAtAsc(
                OrderStatus.PENDING_INVENTORY
            );

        for (Order order : pendingOrders) {

            try {
                orderService.tryInventory(order);

            } catch (Exception exception) {
                System.out.println(
                    "Retry failed for order: "
                    + order.getId()
                );
            }
        }
    }
}


This is a basic single-instance scheduler. A production deployment needs distributed scheduling or database-based claiming/locking so multiple Order Service instances do not process the same pending order simultaneously.

4.12 OrderController.java

java


package com.demo.order.controller;

import com.demo.order.dto.CreateOrderRequest;
import com.demo.order.entity.Order;
import com.demo.order.service.OrderService;

import jakarta.validation.Valid;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService service;

    public OrderController(OrderService service) {
        this.service = service;
    }

    @PostMapping
    public Order createOrder(
            @Valid @RequestBody CreateOrderRequest request,
            @RequestHeader("Idempotency-Key") String key) {

        return service.createOrder(request, key);
    }

    @GetMapping("/{id}")
    public Order getOrder(@PathVariable Long id) {
        return service.getOrder(id);
    }
}


Add this method to OrderService.java:

java

@Transactional(readOnly = true)
public Order getOrder(Long id) {
    return repository.findById(id)
        .orElseThrow(() ->
            new RuntimeException("Order not found"));
}

4.13 application.properties

properties

server.port=8081

spring.datasource.url=jdbc:h2:mem:orderdb
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.h2.console.enabled=true

# Circuit breaker configuration
resilience4j.circuitbreaker.instances.inventoryService.sliding-window-type=COUNT_BASED

resilience4j.circuitbreaker.instances.inventoryService.sliding-window-size=5

resilience4j.circuitbreaker.instances.inventoryService.minimum-number-of-calls=3

resilience4j.circuitbreaker.instances.inventoryService.failure-rate-threshold=50

resilience4j.circuitbreaker.instances.inventoryService.wait-duration-in-open-state=10s

resilience4j.circuitbreaker.instances.inventoryService.permitted-number-of-calls-in-half-open-state=2

# Retry configuration
resilience4j.retry.instances.inventoryService.max-attempts=3

resilience4j.retry.instances.inventoryService.wait-duration=1s

# Disable retries for business errors if using
# a dedicated exception type for those errors.

The effective retry policy should be tuned to your request timeout and overall API latency budget. Avoid retrying business failures such as OUT_OF_STOCK.

5. Sample API testing

Start Inventory Service:

bash

cd inventory-service
mvn spring-boot:run

Start Order Service:

bash

cd order-service
mvn spring-boot:run

Create an inventory record for product 101.

For this demo, use the H2 console at:

http://localhost:8082/h2-console

Execute:

sql

INSERT INTO inventory
(product_id, available_quantity, reserved_quantity)
VALUES (101, 100, 0);

Test 1: Inventory Service is UP

Request:

http

POST http://localhost:8081/orders
Content-Type: application/json
Idempotency-Key: order-1001

json

{
  "productId": 101,
  "quantity": 2
}

Expected response (simplified):

json

{
  "id": 1,
  "productId": 101,
  "quantity": 2,
  "idempotencyKey": "order-1001",
  "status": "CONFIRMED"
}

Test 2: Inventory Service is DOWN

Stop Inventory Service.

Send:

http

POST http://localhost:8081/orders
Content-Type: application/json
Idempotency-Key: order-1002

json

{
  "productId": 101,
  "quantity": 2
}

Expected response:

json

{
  "id": 2,
  "productId": 101,
  "quantity": 2,
  "idempotencyKey": "order-1002",
  "status": "PENDING_INVENTORY"
}

Expected behaviorOrder Service continues working even though Inventory Service is unavailable.

Test 3: Inventory Service recovers

1. Restart Inventory Service.
2. Wait for the background scheduler.
3. Scheduler finds pending orders.
4. Inventory Service reserves stock.
5. Order status changes to CONFIRMED.

Check:

http

GET http://localhost:8081/orders/2

Expected:

json

{
  "id": 2,
  "productId": 101,
  "quantity": 2,
  "status": "CONFIRMED"
}

6. Order state transitions

mermaid


stateDiagram-v2
    [*] --> PENDING_INVENTORY
    PENDING_INVENTORY --> INVENTORY_RESERVED: Stock available
    PENDING_INVENTORY --> FAILED: Business rejection
    INVENTORY_RESERVED --> CONFIRMED: Payment successful
    INVENTORY_RESERVED --> PENDING_INVENTORY: Temporary processing recovery
    INVENTORY_RESERVED --> FAILED: Payment failed
    CONFIRMED --> [*]
    FAILED --> [*]


7. How to implement the remaining production patterns

The preceding code is a runnable learning baseline. A few important changes are needed before treating it as a production-ready distributed system.

Pattern | Implementation
Timeout | RestClient connection/read timeout
Retry | Resilience4j Retry
Circuit Breaker | Resilience4j CircuitBreaker
Fallback | Keep order pending
Idempotency | Unique order request key
Inventory reservation | Unique reservation per order ID
Saga | Reserve stock → authorize payment → confirm
Compensation | Release stock if payment fails
Eventual consistency | Persist and publish order events
State Pattern | Explicit order state transitions

Important inventory idempotency fix

The Inventory Service must store reservation records with a unique orderId.

For example:

sql

CREATE TABLE inventory_reservation (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL UNIQUE,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    status VARCHAR(30) NOT NULL
);

Before reserving stock, check whether the order already has a reservation. If it does, return the existing result instead of deducting stock again.

This protects against a particularly important failure:

text

Order Service calls Inventory
          |
Inventory reserves stock
          |
Response gets lost
          |
Order Service retries
          |
Inventory receives same order again

Without idempotency, stock could be deducted twice.

Payment Service and Saga

For the complete business workflow, introduce a Payment Service:

text

CREATE ORDER
     |
     v
PENDING_INVENTORY
     |
     v
RESERVE INVENTORY
     |
     v
INVENTORY_RESERVED
     |
     v
AUTHORIZE PAYMENT
     |
     +-------------------+
     |                   |
  SUCCESS              FAILURE
     |                   |
     v                   v
 CONFIRMED          RELEASE STOCK
                         |
                         v
                       FAILED

For production event delivery, use the transactional outbox pattern with Kafka rather than relying on an in-memory event or scheduler alone.

8. Interview questions based on this implementation

1. What happens if Inventory Service takes 30 seconds to respond?
2. What happens if the circuit breaker opens?
3. How does the scheduler process pending orders?
4. How do you prevent duplicate inventory deductions?
5. What if payment succeeds but the response gets lost?
6. How do you release inventory when payment fails?
7. Why should we use Saga instead of a distributed database transaction?
8. How do multiple Order Service instances avoid processing the same pending order?
9. Why do we need eventual consistency?
10. How would you implement this using Kafka?

9. Final architecture to explain in an interview

Production microservices architecture

API Gateway

Product Service

Order Service

Inventory Service

Payment Service

Kafka / Event Bus

OrderCreated · InventoryReserved · PaymentCompleted · OrderFailed

Saga Orchestrator + Transactional Outbox

My recommendation: First run the two-service implementation and understand the failure scenarios. Then add Payment Service, Kafka, transactional outbox, and compensation logic. This gives you a strong end-to-end Spring Boot microservices project to explain in interviews.

One important distinction: the supplied code demonstrates timeout, retry, circuit breaker, fallback, and pending-order recovery. It does not yet implement the full Kafka-based Saga or payment workflow described in the production architecture.

---

Answers to all 10 Spring Boot Microservices Interview Questions

These answers are based on the Order Service, Inventory Service, Payment Service, Resilience4j, and Saga architecture we discussed.

Q1. What happens if Inventory Service takes 30 seconds to respond?

Answer:

We should not make the customer wait for 30 seconds.

We configure a timeout in Order Service using RestClient.

For example:

java

factory.setConnectTimeout(
    Duration.ofMillis(1000)
);

factory.setReadTimeout(
    Duration.ofSeconds(2)
);

Expected flow:

text

Customer
   |
   v
Order Service
   |
   v
Inventory Service
   |
   | No response within 2 seconds
   v
Timeout Exception
   |
   v
Resilience4j Retry
   |
   v
Retry attempts exhausted
   |
   v
Fallback Method
   |
   v
PENDING_INVENTORY

The customer receives a response such as:

json

{
  "orderId": 101,
  "status": "PENDING_INVENTORY",
  "message": "Inventory verification is pending"
}

Important: A timeout does not necessarily mean the inventory reservation failed. Inventory might have successfully reserved stock but the response was lost. Therefore, we must use idempotency before retrying.

Q2. What happens if the Circuit Breaker opens?

Answer:

Circuit Breaker protects Order Service from repeatedly calling an unhealthy Inventory Service.

Resilience4j has three states:

CLOSED

Normal

Requests are allowed to Inventory Service.

OPEN

Fail fast

Requests are rejected without calling Inventory Service. Fallback is executed.

HALF_OPEN

Testing recovery

A limited number of test requests are allowed.

Example:

java

@CircuitBreaker(
    name = "inventoryService",
    fallbackMethod = "fallback"
)
public boolean reserve(Order order) {
    return inventoryClient.reserve(
        order.getId(),
        order.getProductId(),
        order.getQuantity()
    );
}

public boolean fallback(
        Order order,
        Throwable exception) {

    return false;
}

Configuration:

properties

resilience4j.circuitbreaker.instances.inventoryService.failure-rate-threshold=50

resilience4j.circuitbreaker.instances.inventoryService.sliding-window-size=5

resilience4j.circuitbreaker.instances.inventoryService.wait-duration-in-open-state=10s

Interview point: Circuit Breaker prevents cascading failures and protects downstream services.

Q3. How does the scheduler process pending orders?

Answer:

When Inventory Service is down, we save the order with PENDING_INVENTORY.

A background scheduler periodically searches for pending orders.

Example:

java

@Scheduled(fixedDelay = 10000)
public void retryPendingOrders() {

    List<Order> orders =
        repository.findTop100ByStatusOrderByCreatedAtAsc(
            OrderStatus.PENDING_INVENTORY
        );

    for (Order order : orders) {
        try {
            orderService.tryInventory(order);
        } catch (Exception ex) {
            // Log failure and retry in a later cycle
        }
    }
}

Flow:

text

Order Created
     |
     v
PENDING_INVENTORY
     |
     v
Database
     |
     v
Scheduler (Every 10 seconds)
     |
     v
Find Pending Orders
     |
     v
Call Inventory Service
     |
     +----------------+
     |                |
   Success          Failure
     |                |
     v                v
 CONFIRMED      Remain Pending

In production, I would improve this with:

- Exponential backoff.
- Maximum retry attempts.
- Next retry timestamp.
- Distributed locking.
- Dead-letter handling for permanent failures.

I would also use database row locking or an atomic claim operation to prevent two scheduler instances from processing the same order.

Q4. How do you prevent duplicate inventory deductions?

Answer:

We use the Idempotency Pattern.

Suppose Order Service calls Inventory Service:

text

Order ID = 101
Product ID = 501
Quantity = 2

Inventory Service successfully deducts stock, but its response gets lost.

Order Service retries the same request.

Without idempotency, stock might be deducted twice.

Solution: Store the order ID as a unique reservation identifier.

Database:

sql

CREATE TABLE inventory_reservation (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL UNIQUE,
    product_id BIGINT NOT NULL,
    quantity INT NOT NULL,
    status VARCHAR(30)
);

Java logic:

java

@Transactional
public String reserve(
        Long orderId,
        Long productId,
        int quantity) {

    var existing =
        reservationRepository.findByOrderId(orderId);

    if (existing.isPresent()) {
        return existing.get().getStatus();
    }

    // Lock inventory row.
    Inventory inventory =
        inventoryRepository.findByProductIdForUpdate(
            productId
        ).orElseThrow();

    if (inventory.getAvailableQuantity() < quantity) {
        throw new RuntimeException("OUT_OF_STOCK");
    }

    inventory.setAvailableQuantity(
        inventory.getAvailableQuantity() - quantity
    );

    // Save inventory and reservation in the same DB transaction.
    reservationRepository.save(
        new InventoryReservation(
            orderId, productId, quantity, "RESERVED"
        )
    );

    return "RESERVED";
}

The unique database constraint is essential because two concurrent requests might both check for an existing reservation before either inserts it. The implementation must handle the unique-key conflict safely.

Interview point: Idempotency ensures that processing the same request multiple times produces the same business result.

Q5. What if Payment succeeds but the response gets lost?

Answer:

This is a distributed transaction problem.

Example:

text

Order Service
      |
      v
Payment Service
      |
      v
Payment SUCCESS
      |
      v
Response Lost
      |
      v
Order Service Timeout

Order Service does not know whether payment succeeded.

We should not blindly charge the customer again.

Solution:

1. Generate a unique payment idempotency key using the order ID.
2. Payment Service stores the payment transaction.
3. Retry using the same idempotency key.
4. Payment Service returns the existing transaction result.
5. Order Service updates its order state.

Example:

java

public PaymentResponse processPayment(
        Long orderId,
        BigDecimal amount) {

    String key = "ORDER-" + orderId;

    return paymentClient.pay(
        key,
        amount
    );
}

Payment database:

sql

CREATE TABLE payment (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    order_id BIGINT NOT NULL UNIQUE,
    amount DECIMAL(12,2),
    status VARCHAR(30)
);

Possible payment states:

- PAYMENT_PENDING
- PAYMENT_SUCCESS
- PAYMENT_FAILED
- PAYMENT_UNKNOWN

Interview point: We use idempotency and transaction status reconciliation to avoid duplicate payments.

Q6. How do you release inventory when payment fails?

Answer:

We use the Saga Pattern with Compensating Transactions.

Suppose:

1. Order is created.
2. Inventory is reserved.
3. Payment fails.

We must release the reserved inventory.

Flow:

text

CREATE ORDER
     |
     v
RESERVE INVENTORY
     |
     v
INVENTORY_RESERVED
     |
     v
PROCESS PAYMENT
     |
     v
PAYMENT FAILED
     |
     v
RELEASE INVENTORY
     |
     v
ORDER FAILED

Example:

java

public void processOrder(Order order) {

    inventoryClient.reserve(
        order.getId(),
        order.getProductId(),
        order.getQuantity()
    );

    try {

        paymentClient.pay(
            order.getId(),
            order.getAmount()
        );

        order.setStatus(OrderStatus.CONFIRMED);

    } catch (Exception exception) {

        inventoryClient.release(
            order.getId()
        );

        order.setStatus(OrderStatus.FAILED);
    }

    orderRepository.save(order);
}

This is simplified orchestration code. In production, compensation must be durable and independently retried. A payment timeout should first be reconciled because payment may have succeeded despite the missing response.

Interview point: Saga does not roll back a distributed database transaction. It executes compensating business operations.

Q7. Why should we use Saga instead of a distributed database transaction?

Answer:

In microservices, each service generally owns its own database.

For example:

Service | Database
Order Service | Order DB
Inventory Service | Inventory DB
Payment Service | Payment DB

A traditional database transaction cannot easily cover all three independent databases.

Saga solves this through a sequence of local transactions and compensating actions.

Two Saga approaches:

1. Choreography: Services communicate using events.
2. Orchestration: A central orchestrator controls the workflow.

Example of orchestration:

text

        Saga Orchestrator
                |
        Create Order
                |
                v
        Inventory Service
                |
        Reserve Stock
                |
                v
         Payment Service
                |
         Authorize Payment
                |
          +-----+-----+
          |           |
        Success     Failure
          |           |
          v           v
       Confirm      Release
        Order        Stock

I would choose orchestration for this order workflow because it makes the business process and compensation steps easier to track.

Q8. How do multiple Order Service instances avoid processing the same pending order?

Answer:

Suppose we deploy three Order Service instances:

text

       Load Balancer
             |
       +-----+-----+
       |     |     |
      OS1   OS2   OS3
       |     |     |
       +-----+-----+
             |
         Order DB

All three instances may execute the same scheduled job.

Without coordination, the same order could be processed multiple times.

Solutions:

- Database pessimistic locking.
- Atomic claiming using status and lease expiration.
- Distributed locks.
- Kafka consumer groups for partitioned event processing.

Example PostgreSQL approach:

sql

SELECT *
FROM orders
WHERE status = 'PENDING_INVENTORY'
FOR UPDATE SKIP LOCKED
LIMIT 100;

Inside a database transaction, the worker claims the rows, changes their processing state, and commits before doing remote work.

For production, use a lease or processing state with an expiration time so crashed workers do not leave orders permanently locked.

Interview point: We need distributed coordination, but we must also make the downstream reservation idempotent. A distributed lock alone is not sufficient.

Q9. Why do we need eventual consistency?

Answer:

In microservices, different services maintain their own databases.

When an order is created, all services might not update at exactly the same time.

For example:

text

Order Service
     |
     v
PENDING_INVENTORY
     |
     v
Inventory Service
     |
     v
INVENTORY_RESERVED
     |
     v
Payment Service
     |
     v
PAYMENT_SUCCESS
     |
     v
Order Service
     |
     v
CONFIRMED

For a short period, Order Service might show PENDING_INVENTORY, while Inventory Service has already reserved stock.

Eventually, all services reach a consistent business state.

Benefits:

- Services remain independent.
- No distributed database transaction is required.
- Better scalability.
- Better fault tolerance.

Interview point: Eventual consistency means that data across services may temporarily differ, but successful processing and reconciliation eventually bring the system to a consistent state.

Q10. How would you implement this using Kafka?

Answer:

I would use Kafka for asynchronous communication between services.

Instead of Order Service synchronously calling every service, it publishes events.

Architecture

Order Service

Create order → Save PENDING

Kafka: order-created

Inventory Service

Reserve stock

Payment Service

Authorize payment

Kafka: order-status-events

Order Service

Update order status

Step 1: Add Kafka dependency

xml

<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>

Step 2: Publish order-created event

java

@Service
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderCreatedEvent>
        kafkaTemplate;

    public OrderEventPublisher(
            KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(Order order) {

        OrderCreatedEvent event =
            new OrderCreatedEvent(
                order.getId(),
                order.getProductId(),
                order.getQuantity()
            );

        kafkaTemplate.send(
            "order-created",
            order.getId().toString(),
            event
        );
    }
}

Event class:

java

public record OrderCreatedEvent(
    Long orderId,
    Long productId,
    int quantity
) {}

Step 3: Inventory Service consumes event

java

@Component
public class InventoryEventConsumer {

    private final InventoryService inventoryService;

    public InventoryEventConsumer(
            InventoryService inventoryService) {
        this.inventoryService = inventoryService;
    }

    @KafkaListener(
        topics = "order-created",
        groupId = "inventory-group"
    )
    public void consume(OrderCreatedEvent event) {

        inventoryService.reserve(
            event.orderId(),
            event.productId(),
            event.quantity()
        );
    }
}

Step 4: Publish inventory-reserved event

After successfully reserving stock, Inventory Service publishes:

java

public record InventoryReservedEvent(
    Long orderId,
    String status
) {}

Step 5: Order Service consumes the event

java

@Component
public class OrderEventConsumer {

    private final OrderRepository repository;

    public OrderEventConsumer(
            OrderRepository repository) {
        this.repository = repository;
    }

    @KafkaListener(
        topics = "inventory-reserved",
        groupId = "order-group"
    )
    public void consume(InventoryReservedEvent event) {

        Order order = repository.findById(
            event.orderId()
        ).orElseThrow();

        order.setStatus(
            OrderStatus.INVENTORY_RESERVED
        );

        repository.save(order);
    }
}

The next Saga step is to initiate payment after inventory reservation.

Important Kafka production considerations

- Use transactional outbox to avoid saving an order but failing to publish its event.
- Use idempotent consumers to handle duplicate event delivery.
- Use retries and dead-letter topics for failed messages.
- Use the order ID as the Kafka message key when ordering per order matters.
- Commit consumer offsets only after successful processing.
- Use unique event IDs to prevent duplicate business operations.

11. Quick interview revision

Question | Key concept
Q1. Slow service | Timeout
Q2. Circuit opens | Circuit Breaker
Q3. Pending orders | Scheduler / Retry
Q4. Duplicate deduction | Idempotency
Q5. Payment response lost | Idempotency / Reconciliation
Q6. Payment failure | Saga Compensation
Q7. Distributed transaction | Saga Pattern
Q8. Multiple instances | Distributed Locking
Q9. Data consistency | Eventual Consistency
Q10. Async communication | Kafka

12. Most important interview answer

If the interviewer asks:

"Inventory Service is down. How will you make sure your Order Service continues working?"

You can answer:

"I will implement fault tolerance using Resilience4j. First, I will configure connection and read timeouts so Order Service does not wait indefinitely. I will use Retry with exponential backoff for transient failures and Circuit Breaker to prevent repeated calls to an unhealthy Inventory Service.

I will persist the order with PENDING_INVENTORY rather than losing the customer request. Once Inventory Service recovers, a background worker or Kafka-based event consumer will retry inventory reservation.

I will also implement idempotency to prevent duplicate stock deductions. For the complete order workflow, I will use Saga orchestration to coordinate inventory reservation and payment authorization, with compensating transactions to release stock if payment fails.

This provides fault tolerance, eventual consistency, and independent availability of microservices."

This is the key answer to understand deeply for a Spring Boot microservices interview.

