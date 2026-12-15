If Inventory Service is down and Product Service keeps calling it, Product Service can also become unhealthy or crash due to resource exhaustion.

This is called a Cascading Failure in microservices.

The solution is the Circuit Breaker Pattern using Resilience4j.

1. What happens without a Circuit Breaker?

Suppose Product Service receives 1,000 customer requests per second.

Every request calls Inventory Service.

But Inventory Service is down.

Product Service

1,000 requests/second

Inventory Service

DOWN

Repeated failures and retries

Threads occupied, connections consumed, requests queued

Product Service may also fail

Possible consequences:

- Threads get blocked waiting for responses.
- HTTP connection pools become exhausted.
- Memory usage increases.
- Requests become slower.
- Retry storms increase traffic.
- Other APIs in Product Service may also become unavailable.

This is called cascading failure.

2. Solution: Circuit Breaker Pattern

Circuit Breaker prevents Product Service from continuously calling an unhealthy Inventory Service.

It has three states.

CLOSEDNormal state

Product Service calls Inventory Service normally.

OPENFailure state

Once the failure threshold is reached, calls are rejected immediately without contacting Inventory Service.

HALF-OPENRecovery testing

A limited number of requests are allowed to check whether Inventory Service has recovered.

The System Design Principles Behind Netflix’s Architecture | by Noah Byteforge | Medium

medium.com (https://medium.com/%40noahblogwriter2025/the-system-design-principles-behind-netflixs-architecture-c2a308322658?utm_source=chatgpt.com)

3. Spring Boot implementation using Resilience4j

Step 1: Add dependency

xml

<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-circuitbreaker-resilience4j</artifactId>
</dependency>

Step 2: Configure Circuit Breaker

application.yml

yaml

resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 2
        automaticTransitionFromOpenToHalfOpenEnabled: true

Meaning:

Configuration | Meaning
slidingWindowSize | Consider last 10 calls
minimumNumberOfCalls | Evaluate after 5 calls
failureRateThreshold | Open at 50% failures
waitDurationInOpenState | Stay open for 10 seconds
permittedNumberOfCallsInHalfOpenState | Allow 2 test calls

Step 3: Inventory Client

java

@Component
public class InventoryClient {

    private final RestClient restClient;

    public InventoryClient(RestClient restClient) {
        this.restClient = restClient;
    }

    public String getInventory(Long productId) {

        return restClient.get()
            .uri("/inventory/{id}", productId)
            .retrieve()
            .body(String.class);
    }
}

Step 4: Product Service

java

@Service
public class ProductService {

    private final InventoryClient inventoryClient;

    private final CircuitBreaker circuitBreaker;

    public ProductService(
            InventoryClient inventoryClient,
            CircuitBreakerRegistry registry) {

        this.inventoryClient = inventoryClient;

        this.circuitBreaker =
            registry.circuitBreaker("inventoryService");
    }

    public String getProductInventory(Long productId) {

        Supplier<String> supplier = () ->
            inventoryClient.getInventory(productId);

        Supplier<String> protectedSupplier =
            CircuitBreaker.decorateSupplier(
                circuitBreaker,
                supplier
            );

        try {

            return protectedSupplier.get();

        } catch (Exception ex) {

            return inventoryFallback();
        }
    }

    private String inventoryFallback() {

        return "Inventory currently unavailable. "
             + "Please try again later.";
    }
}

Required import:

java

import io.github.resilience4j.circuitbreaker.*;
import java.util.function.Supplier;

Step 5: Controller

java

@RestController
@RequestMapping("/products")
public class ProductController {

    private final ProductService productService;

    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    @GetMapping("/{id}/inventory")
    public String getInventory(@PathVariable Long id) {
        return productService.getProductInventory(id);
    }
}

4. What happens now?

Suppose Inventory Service goes down.

Request | Circuit state | What happens
1 | Closed | Calls Inventory
2 | Closed | Calls Inventory
3 | Closed | Calls Inventory
4 | Closed | Calls Inventory
5 | Closed | Calls Inventory
Next | Open | Rejected immediately
After 10 sec | Half-open | Allows test requests
Recovery successful | Closed | Normal calls resume

The actual transition depends on the configured failure threshold and the outcomes of calls in the sliding window.

Main benefitProduct Service protects itself instead of continuously waiting for Inventory Service.

5. What if customers want to place orders while Inventory is down?

This is an important business-design decision.

I would not confirm an order without successfully reserving inventory.

Possible approaches:

- Return HTTP 503 and ask the customer to retry.
- Accept the order as PENDING_INVENTORY if the business supports asynchronous order processing.
- Process the reservation later when Inventory Service recovers.

Never assume stock is available just because the Inventory Service is unreachable.

6. Interview-ready answer

"If Inventory Service is down and Product Service continuously calls it, Product Service may experience thread exhaustion, connection pool exhaustion, increased latency and eventually cascading failures.

I would implement the Circuit Breaker Pattern using Resilience4j.

It has three states: CLOSED, OPEN and HALF-OPEN.

Initially, requests pass normally. When the failure threshold is reached, the circuit opens and rejects requests immediately without calling Inventory Service.

After a configured waiting period, it moves to HALF-OPEN and allows a few test requests.

If Inventory Service recovers, the circuit closes. Otherwise, it opens again.

I would combine Circuit Breaker with timeouts, bounded retries, and appropriate fallback handling."

7. Test your understanding

Circuit Breaker quiz

1. Inventory Service is continuously failing. What happens when the circuit is OPEN?

Requests keep going to Inventory

Requests are rejected immediately

All Product Service APIs stop

2. Why do we need HALF-OPEN?

To test whether the downstream service recovered

To restart Product Service

To retry every request immediately

3. Should Product Service confirm an order when Inventory Service is unreachable?

Always confirm

Confirm without checking stock

Keep it pending or reject it until reservation is confirmed

Submit answers

---
Complete Spring Boot Code: Circuit Breaker Pattern using Resilience4j

Let's build a working two-microservice example where:

- Product Service runs on port 8081.
- Inventory Service runs on port 8082.
- Product Service calls Inventory Service using REST.
- If Inventory Service goes down, Product Service detects failures.
- Circuit Breaker opens and stops unnecessary calls.
- Fallback returns a meaningful response.
- When Inventory Service recovers, Circuit Breaker tests it and resumes normal requests.

We'll use Java 17, Spring Boot 3.4.x, and Resilience4j.

1. Architecture

Client

GET /products/1/inventory

Product Service — 8081

Resilience4j Circuit Breaker

Closed → Open → Half-Open

Inventory Service — 8082

2. Create Product Service

Project structure:

text

product-service/
 └── src/main/java/com/demo/product/
      ├── ProductApplication.java
      ├── config/
      │    └── RestClientConfig.java
      ├── controller/
      │    └── ProductController.java
      ├── service/
      │    └── ProductService.java
      ├── client/
      │    └── InventoryClient.java
      └── dto/
           └── InventoryResponse.java
 └── src/main/resources/
      └── application.yml
 └── pom.xml

Step 1: pom.xml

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


Step 2: application.yml

yaml

server:
  port: 8081

inventory:
  service:
    url: http://localhost:8082

resilience4j:
  circuitbreaker:
    instances:
      inventoryService:
        registerHealthIndicator: true
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 2
        automaticTransitionFromOpenToHalfOpenEnabled: true

management:
  endpoints:
    web:
      exposure:
        include: health,metrics,circuitbreakers
  endpoint:
    health:
      show-details: always

Configuration explanation:

Property | Value | Meaning
slidingWindowSize | 10 | Last 10 calls
minimumNumberOfCalls | 5 | Minimum calls before evaluation
failureRateThreshold | 50% | Open when failure rate reaches 50%
waitDurationInOpenState | 10s | Wait before recovery testing
permittedNumberOfCallsInHalfOpenState | 2 | Allow two test calls

Step 3: Main application

ProductApplication.java

java

package com.demo.product;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ProductApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            ProductApplication.class,
            args
        );
    }
}

Step 4: DTO

InventoryResponse.java

java

package com.demo.product.dto;

public record InventoryResponse(
    Long productId,
    int availableQuantity,
    String status,
    String message
) {}

Step 5: RestClient configuration

RestClientConfig.java

java

package com.demo.product.config;

import java.net.http.HttpClient;
import java.time.Duration;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.http.client.JdkClientHttpRequestFactory;
import org.springframework.web.client.RestClient;

@Configuration
public class RestClientConfig {

    @Bean
    public RestClient inventoryRestClient(
            @Value("${inventory.service.url}") String url) {

        HttpClient httpClient = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(2))
            .build();

        JdkClientHttpRequestFactory factory =
            new JdkClientHttpRequestFactory(httpClient);

        factory.setReadTimeout(Duration.ofSeconds(3));

        return RestClient.builder()
            .baseUrl(url)
            .requestFactory(factory)
            .build();
    }
}

This prevents Product Service from waiting indefinitely for Inventory Service.

Step 6: Inventory Client

InventoryClient.java

java

package com.demo.product.client;

import com.demo.product.dto.InventoryResponse;

import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
public class InventoryClient {

    private final RestClient restClient;

    public InventoryClient(RestClient inventoryRestClient) {
        this.restClient = inventoryRestClient;
    }

    public InventoryResponse getInventory(Long productId) {

        return restClient.get()
            .uri("/inventory/{id}", productId)
            .retrieve()
            .body(InventoryResponse.class);
    }
}

Step 7: Product Service business logic

ProductService.java

This is the most important class.

java

package com.demo.product.service;

import com.demo.product.client.InventoryClient;
import com.demo.product.dto.InventoryResponse;

import org.springframework.stereotype.Service;

import io.github.resilience4j.circuitbreaker.CircuitBreaker;
import io.github.resilience4j.circuitbreaker.CircuitBreakerRegistry;

import java.util.function.Supplier;

@Service
public class ProductService {

    private final InventoryClient inventoryClient;

    private final CircuitBreaker circuitBreaker;

    public ProductService(
            InventoryClient inventoryClient,
            CircuitBreakerRegistry registry) {

        this.inventoryClient = inventoryClient;

        this.circuitBreaker =
            registry.circuitBreaker("inventoryService");
    }

    public InventoryResponse getInventory(Long productId) {

        Supplier<InventoryResponse> supplier = () ->
            inventoryClient.getInventory(productId);

        Supplier<InventoryResponse> protectedSupplier =
            CircuitBreaker.decorateSupplier(
                circuitBreaker,
                supplier
            );

        try {

            return protectedSupplier.get();

        } catch (Exception ex) {

            return inventoryFallback(productId);
        }
    }

    private InventoryResponse inventoryFallback(Long productId) {

        System.out.println(
            "Circuit Breaker State: "
            + circuitBreaker.getState()
        );

        return new InventoryResponse(
            productId,
            0,
            "UNAVAILABLE",
            "Inventory Service is temporarily unavailable. Please try again later."
        );
    }
}

What happens here?

- Product Service calls Inventory Service.
- Circuit Breaker monitors the result.
- If enough calls fail, the circuit opens.
- Further calls are rejected immediately.
- The fallback method returns a controlled response.

Step 8: Product Controller

ProductController.java

java

package com.demo.product.controller;

import com.demo.product.dto.InventoryResponse;
import com.demo.product.service.ProductService;

import org.springframework.http.ResponseEntity;
import org.springframework.http.HttpStatus;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/products")
public class ProductController {

    private final ProductService productService;

    public ProductController(ProductService productService) {
        this.productService = productService;
    }

    @GetMapping("/{id}/inventory")
    public ResponseEntity<InventoryResponse> getInventory(
            @PathVariable Long id) {

        InventoryResponse response =
            productService.getInventory(id);

        if ("UNAVAILABLE".equals(response.status())) {

            return ResponseEntity
                .status(HttpStatus.SERVICE_UNAVAILABLE)
                .body(response);
        }

        return ResponseEntity.ok(response);
    }
}

3. Create Inventory Service

Create another Spring Boot project.

Project structure:

text

inventory-service/
 └── src/main/java/com/demo/inventory/
      ├── InventoryApplication.java
      ├── InventoryController.java
      └── InventoryService.java
 └── src/main/resources/
      └── application.yml
 └── pom.xml

Step 1: Inventory pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>inventory-service</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.5</version>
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

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>


Step 2: application.yml

yaml

server:
  port: 8082

Step 3: Main application

InventoryApplication.java

java

package com.demo.inventory;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class InventoryApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            InventoryApplication.class,
            args
        );
    }
}

Step 4: Inventory Service

InventoryService.java

java

package com.demo.inventory;

import org.springframework.stereotype.Service;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Service
public class InventoryService {

    private final Map<Long, Integer> inventory =
        new ConcurrentHashMap<>();

    public InventoryService() {

        inventory.put(1L, 100);
        inventory.put(2L, 200);
        inventory.put(3L, 300);
    }

    public int getAvailableQuantity(Long productId) {

        return inventory.getOrDefault(productId, 0);
    }
}

Step 5: Inventory Controller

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

    @GetMapping("/{productId}")
    public Map<String, Object> getInventory(
            @PathVariable Long productId) {

        int quantity =
            inventoryService.getAvailableQuantity(productId);

        return Map.of(
            "productId", productId,
            "availableQuantity", quantity,
            "status", "SUCCESS",
            "message", "Inventory fetched successfully"
        );
    }
}

4. Run the applications

Start both projects separately.

bash

# Terminal 1
cd inventory-service
mvn spring-boot:run

bash

# Terminal 2
cd product-service
mvn spring-boot:run

Application status

Inventory Service

8082

Product Service

8081

5. Test using Postman

Test 1: Both services running

Request:

http

GET http://localhost:8081/products/1/inventory

Expected response:

json

{
  "productId": 1,
  "availableQuantity": 100,
  "status": "SUCCESS",
  "message": "Inventory fetched successfully"
}

HTTP 200 OKTest 2: Stop Inventory Service

Stop Inventory Service from your IDE or terminal.

Now send this request five or more times:

http

GET http://localhost:8081/products/1/inventory

The first five calls will fail at the downstream connection and count toward the configured failure threshold.

After the threshold is reached, Circuit Breaker opens.

Expected response:

json

{
  "productId": 1,
  "availableQuantity": 0,
  "status": "UNAVAILABLE",
  "message": "Inventory Service is temporarily unavailable. Please try again later."
}

HTTP 503 Service UnavailableNotice something important:

Product Service is still running even though Inventory Service is down.

It no longer attempts to call Inventory Service while the circuit is OPEN.

Test 3: Check Circuit Breaker state

Open:

http

GET http://localhost:8081/actuator/health

You can see the health information for the Circuit Breaker when its health indicator is enabled.

Test 4: Restart Inventory Service

Start Inventory Service again.

Wait 10 seconds.

Circuit Breaker moves to HALF-OPEN and allows two test requests.

If those requests succeed, it moves back to CLOSED.

Now call:

http

GET http://localhost:8081/products/1/inventory

Expected:

json

{
  "productId": 1,
  "availableQuantity": 100,
  "status": "SUCCESS",
  "message": "Inventory fetched successfully"
}

HTTP 200 OK6. Complete execution flow

Circuit Breaker lifecycle

1. Product Service starts
   CLOSEDAll requests go to Inventory Service.
2. Inventory Service crashes
   Requests start failing.
3. Failure threshold reached
   OPENProduct Service stops calling Inventory Service.
4. 10 seconds pass
   HALF-OPENTwo test requests are allowed.
5. Inventory Service recovers
   CLOSEDNormal communication resumes.

7. Important production considerations

The example uses an in-memory Inventory Service and is intended to demonstrate Circuit Breaker behavior.

For production:

- Configure timeouts and bounded retries.
- Do not retry validation errors or other permanent failures.
- Configure which exceptions count toward the Circuit Breaker failure rate.
- Use persistent databases for business data.
- Avoid treating an unavailable inventory response as zero actual stock.
- Use monitoring and alerts for circuit state changes.
- Consider Bulkhead to isolate resources consumed by downstream calls.

8. Interview question

What is the difference between Retry and Circuit Breaker?

Retry | Circuit Breaker
Attempts failed requests again | Stops calling an unhealthy service
Useful for temporary failures | Useful for sustained failures
Can increase traffic | Reduces unnecessary traffic
Uses retry limits and backoff | Uses failure thresholds and states

Best interview answer:

"Retry handles temporary failures, while Circuit Breaker prevents cascading failures. In Spring Boot microservices, I use Resilience4j to combine timeouts, limited retries and Circuit Breaker. If the downstream service is continuously unavailable, the circuit opens and the calling service returns a controlled fallback response. Once the downstream service recovers, HALF-OPEN tests it before allowing normal traffic again."
