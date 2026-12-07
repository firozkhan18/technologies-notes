# Complete Java CompletableFuture Project – All Concepts with Working Code

Below is a practical, end-to-end Java project covering all the requested CompletableFuture concepts using one common example: an E-commerce Order Management System.

We'll use the same business domain throughout the examples:

- Customer
- Product
- Inventory
- Order
- Payment
- Dashboard

This makes it easier to understand how CompletableFuture works in real-world Java applications and Spring Boot microservices.

## 1. Technology stack

| Technology | Version |
| --- | --- |
| Java | 17 |
| Spring Boot | 3.x |
| Maven | 3.x |
| Spring Web | 3.x |
| CompletableFuture | Java standard library |
| ExecutorService | Java standard library |

## 2. Project structure

text

```text
com.example.completablefuture
│
├── CompletableFutureApplication.java
│
├── config
│   └── AsyncConfig.java
│
├── model
│   ├── Customer.java
│   ├── Product.java
│   ├── Inventory.java
│   ├── Order.java
│   ├── Payment.java
│   └── Dashboard.java
│
├── service
│   ├── CustomerService.java
│   ├── ProductService.java
│   ├── InventoryService.java
│   ├── OrderService.java
│   ├── PaymentService.java
│   └── CompletableFutureDemoService.java
│
└── controller
    └── OrderController.java
```

## 3. Maven dependencies

Create `pom.xml`.

xml

```xml

<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>completablefuture-demo</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.5</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <!-- REST APIs -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <!-- Testing -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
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
```

## 4. Main Spring Boot application

File: `CompletableFutureApplication.java`

java

```java

package com.example.completablefuture;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class CompletableFutureApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            CompletableFutureApplication.class,
            args
        );
    }
}
```

## 5. ExecutorService configuration

File: `config/AsyncConfig.java`

This configuration creates a dedicated thread pool for API calls.

java

```java

package com.example.completablefuture.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

@Configuration
public class AsyncConfig {

    @Bean(name = "apiExecutor", destroyMethod = "shutdown")
    public ExecutorService apiExecutor() {

        AtomicInteger counter = new AtomicInteger(1);

        ThreadFactory threadFactory = task -> {
            Thread thread = new Thread(
                task,
                "api-worker-" + counter.getAndIncrement()
            );

            thread.setDaemon(false);

            return thread;
        };

        return new ThreadPoolExecutor(
            10,
            20,
            60,
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(200),
            threadFactory,
            new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
```

Why this configuration?

- Core threads: 10.
- Maximum threads: 20.
- Queue capacity: 200.
- Thread names: `api-worker-1`, `api-worker-2`, etc.
- Rejected tasks receive a rejection exception when the pool and queue are full.
- Spring shuts down the executor when the application context closes.

## 6. Create model classes

For simplicity, we use Java 17 records.

File: `model/Customer.java`

java

```java

package com.example.completablefuture.model;

public record Customer(
    Long id,
    String name,
    String email
) {}
```

File: `model/Product.java`

java

```java

package com.example.completablefuture.model;

import java.math.BigDecimal;

public record Product(
    Long id,
    String name,
    BigDecimal price
) {}
```

File: `model/Inventory.java`

java

```java

package com.example.completablefuture.model;

public record Inventory(
    Long productId,
    int availableQuantity
) {}
```

File: `model/Order.java`

java

```java

package com.example.completablefuture.model;

import java.math.BigDecimal;

public record Order(
    Long orderId,
    Long customerId,
    Long productId,
    int quantity,
    BigDecimal totalAmount
) {}
```

File: `model/Payment.java`

java

```java

package com.example.completablefuture.model;

import java.math.BigDecimal;

public record Payment(
    Long orderId,
    BigDecimal amount,
    String status
) {}
```

File: `model/Dashboard.java`

java

```java

package com.example.completablefuture.model;

public record Dashboard(
    Customer customer,
    Product product,
    Inventory inventory,
    Payment payment
) {}
```

## 7. Create service classes

These services simulate independent REST API calls using delays. In a real application, you would replace the simulated work with HTTP client or database calls.

File: `service/CustomerService.java`

java

```java

package com.example.completablefuture.service;

import com.example.completablefuture.model.Customer;
import org.springframework.stereotype.Service;

import java.util.concurrent.*;

@Service
public class CustomerService {

    private final ExecutorService executor;

    public CustomerService(
        @org.springframework.beans.factory.annotation.Qualifier("apiExecutor")
        ExecutorService executor
    ) {
        this.executor = executor;
    }

    public CompletableFuture<Customer> getCustomer(Long id) {

        return CompletableFuture.supplyAsync(() -> {

            sleep(2000);

            System.out.println(
                "Customer API: " +
                Thread.currentThread().getName()
            );

            return new Customer(
                id,
                "Rahul Sharma",
                "rahul@example.com"
            );

        }, executor);
    }

    private void sleep(long millis) {

        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CompletionException(e);
        }
    }
}
```

File: `service/ProductService.java`

java

```java

package com.example.completablefuture.service;

import com.example.completablefuture.model.Product;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.util.concurrent.*;

@Service
public class ProductService {

    private final ExecutorService executor;

    public ProductService(
        @org.springframework.beans.factory.annotation.Qualifier("apiExecutor")
        ExecutorService executor
    ) {
        this.executor = executor;
    }

    public CompletableFuture<Product> getProduct(Long id) {

        return CompletableFuture.supplyAsync(() -> {

            sleep(3000);

            System.out.println(
                "Product API: " +
                Thread.currentThread().getName()
            );

            return new Product(
                id,
                "Laptop",
                new BigDecimal("55000.00")
            );

        }, executor);
    }

    private void sleep(long millis) {

        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CompletionException(e);
        }
    }
}
```

File: `service/InventoryService.java`

java

```java

package com.example.completablefuture.service;

import com.example.completablefuture.model.Inventory;
import org.springframework.stereotype.Service;

import java.util.concurrent.*;

@Service
public class InventoryService {

    private final ExecutorService executor;

    public InventoryService(
        @org.springframework.beans.factory.annotation.Qualifier("apiExecutor")
        ExecutorService executor
    ) {
        this.executor = executor;
    }

    public CompletableFuture<Inventory> getInventory(Long productId) {

        return CompletableFuture.supplyAsync(() -> {

            sleep(2000);

            System.out.println(
                "Inventory API: " +
                Thread.currentThread().getName()
            );

            return new Inventory(productId, 100);

        }, executor);
    }

    private void sleep(long millis) {

        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CompletionException(e);
        }
    }
}
```

File: `service/PaymentService.java`

java

```java

package com.example.completablefuture.service;

import com.example.completablefuture.model.Payment;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.util.concurrent.*;

@Service
public class PaymentService {

    private final ExecutorService executor;

    public PaymentService(
        @org.springframework.beans.factory.annotation.Qualifier("apiExecutor")
        ExecutorService executor
    ) {
        this.executor = executor;
    }

    public CompletableFuture<Payment> getPayment(
        Long orderId,
        BigDecimal amount
    ) {

        return CompletableFuture.supplyAsync(() -> {

            sleep(1500);

            return new Payment(
                orderId,
                amount,
                "SUCCESS"
            );

        }, executor);
    }

    private void sleep(long millis) {

        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CompletionException(e);
        }
    }
}
```

## 8. CompletableFuture concepts – complete implementation

We'll create one service demonstrating all the concepts.

File: `service/CompletableFutureDemoService.java`

### A. Fundamentals – Future vs CompletableFuture, runAsync(), supplyAsync()

java

```java

package com.example.completablefuture.service;

import org.springframework.stereotype.Service;

import java.util.concurrent.*;
import java.util.*;

@Service
public class CompletableFutureDemoService {

    private final ExecutorService executor;

    public CompletableFutureDemoService(
        @org.springframework.beans.factory.annotation.Qualifier("apiExecutor")
        ExecutorService executor
    ) {
        this.executor = executor;
    }

    // 1. Traditional Future
    public String futureExample() throws Exception {

        Future<String> future = executor.submit(() -> {

            Thread.sleep(2000);

            return "Result from Future";

        });

        System.out.println("Main thread continues...");

        return future.get();
    }

    // 2. runAsync - No return value
    public CompletableFuture<Void> runAsyncExample() {

        return CompletableFuture.runAsync(() -> {

            System.out.println(
                "Background task running: " +
                Thread.currentThread().getName()
            );

        }, executor);
    }

    // 3. supplyAsync - Returns a value
    public CompletableFuture<String> supplyAsyncExample() {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println(
                "Supply task running: " +
                Thread.currentThread().getName()
            );

            return "Order processed successfully";

        }, executor);
    }

    // 4. Already completed future
    public CompletableFuture<String> completedFutureExample() {

        return CompletableFuture.completedFuture("SUCCESS");
    }

    // 5. Already failed future (Java 9+)
    public CompletableFuture<String> failedFutureExample() {

        return CompletableFuture.failedFuture(
            new RuntimeException("Payment failed")
        );
    }
}
```

Expected results

| Method | Result |
| --- | --- |
| futureExample() | Result from Future |
| runAsyncExample() | Background task executes |
| supplyAsyncExample() | Order processed successfully |
| completedFutureExample() | SUCCESS |
| failedFutureExample() | Exceptional completion |

### B. Chaining – thenApply(), thenCompose(), thenAccept(), thenRun()

Add these methods to `CompletableFutureDemoService`.

java

```java

    // 6. thenApply - Transform the result
    public CompletableFuture<Integer> thenApplyExample() {

        return CompletableFuture.supplyAsync(
            () -> 10, executor
        )
        .thenApply(number -> number * 2)
        .thenApply(number -> number + 5);
    }

    // 7. thenCompose - Chain dependent operations
    public CompletableFuture<String> thenComposeExample() {

        return getCustomerId()
            .thenCompose(this::getCustomerOrders);
    }

    private CompletableFuture<String> getCustomerId() {

        return CompletableFuture.supplyAsync(
            () -> "C101", executor
        );
    }

    private CompletableFuture<String> getCustomerOrders(
        String customerId
    ) {

        return CompletableFuture.supplyAsync(
            () -> "Orders for " + customerId,
            executor
        );
    }

    // 8. thenAccept - Consume the result
    public CompletableFuture<Void> thenAcceptExample() {

        return CompletableFuture.supplyAsync(
            () -> "Java CompletableFuture",
            executor
        )
        .thenAccept(result ->
            System.out.println("Result: " + result)
        );
    }

    // 9. thenRun - Execute without receiving result
    public CompletableFuture<Void> thenRunExample() {

        return CompletableFuture.supplyAsync(
            () -> "Java",
            executor
        )
        .thenRun(() ->
            System.out.println("Previous task completed")
        );
    }
```

Expected results

| Method | Expected output |
| --- | --- |
| thenApply() | 25 |
| thenCompose() | Orders for C101 |
| thenAccept() | Result: Java CompletableFuture |
| thenRun() | Previous task completed |

### C. Combining – thenCombine(), allOf(), anyOf()

java

```java

    // 10. thenCombine - Combine two independent futures
    public CompletableFuture<String> thenCombineExample() {

        CompletableFuture<String> customer =
            CompletableFuture.supplyAsync(() -> {
                sleep(2000);
                return "Customer: Rahul";
            }, executor);

        CompletableFuture<String> account =
            CompletableFuture.supplyAsync(() -> {
                sleep(3000);
                return "Account: Savings";
            }, executor);

        return customer.thenCombine(
            account,
            (c, a) -> c + " | " + a
        );
    }

    // 11. allOf - Wait for all futures
    public CompletableFuture<List<String>> allOfExample() {

        CompletableFuture<String> f1 =
            CompletableFuture.supplyAsync(
                () -> "Customer", executor
            );

        CompletableFuture<String> f2 =
            CompletableFuture.supplyAsync(
                () -> "Product", executor
            );

        CompletableFuture<String> f3 =
            CompletableFuture.supplyAsync(
                () -> "Payment", executor
            );

        List<CompletableFuture<String>> futures =
            List.of(f1, f2, f3);

        return CompletableFuture.allOf(
            futures.toArray(new CompletableFuture<?>[0])
        ).thenApply(v ->
            futures.stream()
                .map(CompletableFuture::join)
                .toList()
        );
    }

    // 12. anyOf - First completed future
    public CompletableFuture<Object> anyOfExample() {

        CompletableFuture<String> f1 =
            CompletableFuture.supplyAsync(() -> {
                sleep(3000);
                return "Service 1";
            }, executor);

        CompletableFuture<String> f2 =
            CompletableFuture.supplyAsync(() -> {
                sleep(1000);
                return "Service 2";
            }, executor);

        CompletableFuture<String> f3 =
            CompletableFuture.supplyAsync(() -> {
                sleep(2000);
                return "Service 3";
            }, executor);

        return CompletableFuture.anyOf(f1, f2, f3);
    }
```

Expected results

| Method | Expected output |
| --- | --- |
| thenCombine() | Customer: Rahul \| Account: Savings |
| allOf() | \[Customer, Product, Payment\] |
| anyOf() | Service 2 (normally) |

Note: `anyOf()` returns the first completed future, not necessarily the first successful response.

### D. Exception handling – exceptionally(), handle(), whenComplete()

java

```java

    // 13. exceptionally - Recover from failure
    public CompletableFuture<String> exceptionallyExample() {

        return CompletableFuture.supplyAsync(() -> {

            throw new RuntimeException("Service unavailable");

        }, executor)
        .exceptionally(ex -> {
            System.out.println(
                "Exception: " + ex.getMessage()
            );

            return "Fallback response";
        });
    }

    // 14. handle - Process success and failure
    public CompletableFuture<String> handleExample() {

        return CompletableFuture.supplyAsync(() -> {

            if (true) {
                throw new RuntimeException("Payment failed");
            }

            return "SUCCESS";

        }, executor)
        .handle((result, exception) -> {

            if (exception != null) {
                return "FAILED";
            }

            return result;
        });
    }

    // 15. whenComplete - Observe completion
    public CompletableFuture<String> whenCompleteExample() {

        return CompletableFuture.supplyAsync(
            () -> "ORDER SUCCESS",
            executor
        )
        .whenComplete((result, exception) -> {

            if (exception != null) {
                System.out.println(
                    "Error: " + exception
                );
            } else {
                System.out.println(
                    "Completed: " + result
                );
            }
        });
    }
```

Expected results

| Method | Expected output |
| --- | --- |
| exceptionally() | Fallback response |
| handle() | FAILED |
| whenComplete() | ORDER SUCCESS, logged |

### E. Thread management – thenApplyAsync(), ExecutorService, ForkJoinPool

java

```java

    // 16. thenApply - Continuation execution
    public CompletableFuture<String> thenApplyThreadExample() {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println(
                "First: " + Thread.currentThread().getName()
            );

            return "hello";

        }, executor)
        .thenApply(value -> {

            System.out.println(
                "ThenApply: " +
                Thread.currentThread().getName()
            );

            return value.toUpperCase();
        });
    }

    // 17. thenApplyAsync - Asynchronous continuation
    public CompletableFuture<String> thenApplyAsyncExample() {

        return CompletableFuture.supplyAsync(
            () -> "hello",
            executor
        )
        .thenApplyAsync(value -> {

            System.out.println(
                "Async thread: " +
                Thread.currentThread().getName()
            );

            return value.toUpperCase();

        }, executor);
    }

    // 18. ForkJoinPool common pool
    public CompletableFuture<String> forkJoinExample() {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println(
                "ForkJoin thread: " +
                Thread.currentThread().getName()
            );

            return "Executed using common pool";

        });
    }

    // 19. Custom ExecutorService
    public CompletableFuture<String> executorExample() {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println(
                "Custom executor: " +
                Thread.currentThread().getName()
            );

            return "Executed using custom executor";

        }, executor);
    }
```

Important interview point:

- `thenApply()` does not guarantee a new thread.
- `thenApplyAsync()` schedules through an executor.
- `ForkJoinPool.commonPool()` is the default for most async methods without an explicit executor.
- A custom executor provides greater control over application workloads.

### F. Advanced features – Timeout, cancellation, manual completion

java

```java

    // 20. orTimeout - Exceptional timeout
    public CompletableFuture<String> orTimeoutExample() {

        return CompletableFuture.supplyAsync(() -> {

            sleep(5000);

            return "API Response";

        }, executor)
        .orTimeout(2, TimeUnit.SECONDS);
    }

    // 21. completeOnTimeout - Fallback timeout
    public CompletableFuture<String> completeOnTimeoutExample() {

        return CompletableFuture.supplyAsync(() -> {

            sleep(5000);

            return "Actual response";

        }, executor)
        .completeOnTimeout(
            "Default response",
            2,
            TimeUnit.SECONDS
        );
    }

    // 22. Cancellation
    public CompletableFuture<String> cancelExample() {

        CompletableFuture<String> future =
            CompletableFuture.supplyAsync(() -> {

                sleep(5000);

                return "Task completed";

            }, executor);

        future.cancel(true);

        return future;
    }

    // 23. Manual completion
    public CompletableFuture<String> manualCompletionExample() {

        CompletableFuture<String> future =
            new CompletableFuture<>();

        executor.execute(() -> {

            sleep(1000);

            future.complete("Manually completed");

        });

        return future;
    }

    // 24. Manual exceptional completion
    public CompletableFuture<String> manualExceptionExample() {

        CompletableFuture<String> future =
            new CompletableFuture<>();

        future.completeExceptionally(
            new RuntimeException("Manual failure")
        );

        return future;
    }

    // Common helper method
    private void sleep(long millis) {

        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new CompletionException(e);
        }
    }
```

Important details:

1. `orTimeout()` completes the same future exceptionally.
2. `completeOnTimeout()` completes the same future with a fallback value.
3. `cancel(true)` does not guarantee interruption of the underlying task.
4. `complete()` succeeds only if the future has not already completed.
5. `completeExceptionally()` manually completes a future with an exception.

Add the closing brace to `CompletableFutureDemoService.java` after the helper method:

java

```java
}
```

## 9. Real-world application – Parallel REST API calls using Spring Boot

Now we'll implement the most important interview scenario.

### Business requirement

When a client requests an order dashboard, the application must retrieve:

1. Customer details.
2. Product details.
3. Inventory details.
4. Payment details.

Execution flow:

GET /api/orders/dashboard

Dashboard API request

Customer

2 seconds

Product

3 seconds

Inventory

2 seconds

allOf()

Payment API

Triggered after product details are available

Dashboard response

Combined Customer + Product + Inventory + Payment

The first three operations execute independently. Payment is dependent on product information, so we use `thenCompose()` to trigger it.

### Step 1. Create OrderService

File: `service/OrderService.java`

java

```java

package com.example.completablefuture.service;

import com.example.completablefuture.model.*;
import org.springframework.stereotype.Service;

import java.util.concurrent.*;

@Service
public class OrderService {

    private final CustomerService customerService;
    private final ProductService productService;
    private final InventoryService inventoryService;
    private final PaymentService paymentService;

    public OrderService(
        CustomerService customerService,
        ProductService productService,
        InventoryService inventoryService,
        PaymentService paymentService
    ) {
        this.customerService = customerService;
        this.productService = productService;
        this.inventoryService = inventoryService;
        this.paymentService = paymentService;
    }

    public CompletableFuture<Dashboard> getDashboard(
        Long customerId,
        Long productId
    ) {

        // Call 1: Customer API
        CompletableFuture<Customer> customerFuture =
            customerService.getCustomer(customerId);

        // Call 2: Product API
        CompletableFuture<Product> productFuture =
            productService.getProduct(productId);

        // Call 3: Inventory API
        CompletableFuture<Inventory> inventoryFuture =
            inventoryService.getInventory(productId);

        // Call 4: Payment API
        // Depends on product information
        CompletableFuture<Payment> paymentFuture =
            productFuture.thenCompose(product ->
                paymentService.getPayment(
                    1001L,
                    product.price()
                )
            );

        // Wait for all operations
        return CompletableFuture.allOf(
            customerFuture,
            productFuture,
            inventoryFuture,
            paymentFuture
        )
        .thenApply(v -> {

            Customer customer = customerFuture.join();

            Product product = productFuture.join();

            Inventory inventory = inventoryFuture.join();

            Payment payment = paymentFuture.join();

            return new Dashboard(
                customer,
                product,
                inventory,
                payment
            );
        });
    }
}
```

### Step 2. Create REST Controller

File: `controller/OrderController.java`

java

```java

package com.example.completablefuture.controller;

import com.example.completablefuture.model.Dashboard;
import com.example.completablefuture.service.OrderService;
import com.example.completablefuture.service.CompletableFutureDemoService;

import org.springframework.web.bind.annotation.*;

import java.util.concurrent.*;
import java.util.List;

@RestController
@RequestMapping("/api")
public class OrderController {

    private final OrderService orderService;

    private final CompletableFutureDemoService demoService;

    public OrderController(
        OrderService orderService,
        CompletableFutureDemoService demoService
    ) {
        this.orderService = orderService;
        this.demoService = demoService;
    }

    // Real-world parallel API example
    @GetMapping("/orders/dashboard")
    public CompletableFuture<Dashboard> getDashboard(
        @RequestParam Long customerId,
        @RequestParam Long productId
    ) {

        return orderService.getDashboard(
            customerId,
            productId
        );
    }

    // Fundamentals
    @GetMapping("/demo/future")
    public String future() throws Exception {
        return demoService.futureExample();
    }

    @GetMapping("/demo/run-async")
    public CompletableFuture<Void> runAsync() {
        return demoService.runAsyncExample();
    }

    @GetMapping("/demo/supply-async")
    public CompletableFuture<String> supplyAsync() {
        return demoService.supplyAsyncExample();
    }

    @GetMapping("/demo/completed-future")
    public CompletableFuture<String> completedFuture() {
        return demoService.completedFutureExample();
    }

    // Chaining
    @GetMapping("/demo/then-apply")
    public CompletableFuture<Integer> thenApply() {
        return demoService.thenApplyExample();
    }

    @GetMapping("/demo/then-compose")
    public CompletableFuture<String> thenCompose() {
        return demoService.thenComposeExample();
    }

    @GetMapping("/demo/then-accept")
    public CompletableFuture<Void> thenAccept() {
        return demoService.thenAcceptExample();
    }

    @GetMapping("/demo/then-run")
    public CompletableFuture<Void> thenRun() {
        return demoService.thenRunExample();
    }

    // Combining
    @GetMapping("/demo/then-combine")
    public CompletableFuture<String> thenCombine() {
        return demoService.thenCombineExample();
    }

    @GetMapping("/demo/all-of")
    public CompletableFuture<List<String>> allOf() {
        return demoService.allOfExample();
    }

    @GetMapping("/demo/any-of")
    public CompletableFuture<Object> anyOf() {
        return demoService.anyOfExample();
    }

    // Exception handling
    @GetMapping("/demo/exceptionally")
    public CompletableFuture<String> exceptionally() {
        return demoService.exceptionallyExample();
    }

    @GetMapping("/demo/handle")
    public CompletableFuture<String> handle() {
        return demoService.handleExample();
    }

    @GetMapping("/demo/when-complete")
    public CompletableFuture<String> whenComplete() {
        return demoService.whenCompleteExample();
    }

    // Thread management
    @GetMapping("/demo/then-apply-async")
    public CompletableFuture<String> thenApplyAsync() {
        return demoService.thenApplyAsyncExample();
    }

    @GetMapping("/demo/fork-join")
    public CompletableFuture<String> forkJoin() {
        return demoService.forkJoinExample();
    }

    @GetMapping("/demo/executor")
    public CompletableFuture<String> executor() {
        return demoService.executorExample();
    }

    // Advanced
    @GetMapping("/demo/timeout")
    public CompletableFuture<String> timeout() {
        return demoService.orTimeoutExample();
    }

    @GetMapping("/demo/fallback-timeout")
    public CompletableFuture<String> fallbackTimeout() {
        return demoService.completeOnTimeoutExample();
    }

    @GetMapping("/demo/manual-completion")
    public CompletableFuture<String> manualCompletion() {
        return demoService.manualCompletionExample();
    }

    @GetMapping("/demo/manual-exception")
    public CompletableFuture<String> manualException() {
        return demoService.manualExceptionExample();
    }
}
```

## 10. Test the application

Start the application:

bash

```bash
mvn spring-boot:run
```

Use Postman or a browser to execute these endpoints.

### API testing reference

| Concept | HTTP endpoint |
| --- | --- |
| Future | `/api/demo/future` |
| runAsync | `/api/demo/run-async` |
| supplyAsync | `/api/demo/supply-async` |
| completedFuture | `/api/demo/completed-future` |
| thenApply | `/api/demo/then-apply` |
| thenCompose | `/api/demo/then-compose` |
| thenAccept | `/api/demo/then-accept` |
| thenRun | `/api/demo/then-run` |
| thenCombine | `/api/demo/then-combine` |
| allOf | `/api/demo/all-of` |
| anyOf | `/api/demo/any-of` |
| exceptionally | `/api/demo/exceptionally` |
| handle | `/api/demo/handle` |
| whenComplete | `/api/demo/when-complete` |
| thenApplyAsync | `/api/demo/then-apply-async` |
| ForkJoinPool | `/api/demo/fork-join` |
| ExecutorService | `/api/demo/executor` |
| orTimeout | `/api/demo/timeout` |
| completeOnTimeout | `/api/demo/fallback-timeout` |
| Manual completion | `/api/demo/manual-completion` |
| Manual exception | `/api/demo/manual-exception` |

### Real-world dashboard API

Main project endpointhttp

```http
GET http://localhost:8080/api/orders/dashboard?customerId=101&productId=501
```

Expected JSON response:

json

```json
{
  "customer": {
    "id": 101,
    "name": "Rahul Sharma",
    "email": "rahul@example.com"
  },
  "product": {
    "id": 501,
    "name": "Laptop",
    "price": 55000.00
  },
  "inventory": {
    "productId": 501,
    "availableQuantity": 100
  },
  "payment": {
    "orderId": 1001,
    "amount": 55000.00,
    "status": "SUCCESS"
  }
}
```

## 11. Expected execution time

For the dashboard:

| Operation | Execution time | Dependency |
| --- | --- | --- |
| Customer | 2 seconds | Independent |
| Product | 3 seconds | Independent |
| Inventory | 2 seconds | Independent |
| Payment | 1.5 seconds | Depends on Product |

Approximately 4.5 secondsSequential execution would take approximately 8.5 seconds.

This assumes sufficient executor capacity and excludes additional network and framework overhead.

## 12. Important production considerations

The example uses simulated API calls. In a real Spring Boot application:

- Use `WebClient` or another suitable HTTP client to call external services.
- Configure connection timeouts and response timeouts at the HTTP-client level.
- Use a bounded executor and monitor its queue.
- Handle exceptions from individual services according to business requirements.
- Avoid unnecessary `join()` and `get()` calls before the required futures complete.
- Remember that `orTimeout()` doesn't necessarily stop the underlying HTTP request or task.
- Consider circuit breakers and bulkheads for external microservices.

Important: The dashboard endpoint returns `CompletableFuture` directly, allowing Spring MVC to process the request asynchronously. It does not mean the entire application is automatically non-blocking.

## 13. Final concept-to-code mapping

| Area | Method | Implemented in |
| --- | --- | --- |
| Fundamentals | Future | futureExample() |
| Fundamentals | runAsync() | runAsyncExample() |
| Fundamentals | supplyAsync() | supplyAsyncExample() |
| Chaining | thenApply() | thenApplyExample() |
| Chaining | thenCompose() | thenComposeExample() |
| Chaining | thenAccept() | thenAcceptExample() |
| Chaining | thenRun() | thenRunExample() |
| Combining | thenCombine() | thenCombineExample() |
| Combining | allOf() | allOfExample() |
| Combining | anyOf() | anyOfExample() |
| Exceptions | exceptionally() | exceptionallyExample() |
| Exceptions | handle() | handleExample() |
| Exceptions | whenComplete() | whenCompleteExample() |
| Threads | thenApplyAsync() | thenApplyAsyncExample() |
| Threads | ExecutorService | executorExample() |
| Threads | ForkJoinPool | forkJoinExample() |
| Advanced | Timeout | orTimeoutExample() |
| Advanced | Fallback | completeOnTimeoutExample() |
| Advanced | Cancellation | cancelExample() |
| Advanced | Manual completion | manualCompletionExample() |
| Advanced | Exceptional completion | manualExceptionExample() |
| Real-world | Parallel REST calls | getDashboard() |

## 14. How to prepare using this project

I recommend following this sequence:

1. Run each demo endpoint individually.
2. Put breakpoints inside every lambda expression.
3. Observe thread names in the console.
4. Change execution delays and observe completion order.
5. Introduce failures and test exception handling.
6. Experiment with timeout and cancellation.
7. Understand the dashboard implementation thoroughly.

The most important real-world interview question:

"How would you call multiple independent microservices concurrently, combine their responses, handle failures, and return a single response from a Spring Boot REST API?"

The `OrderService.getDashboard()` implementation demonstrates the fundamental solution.

This project gives you a foundation for Java 17, Spring Boot, asynchronous programming, and CompletableFuture interview preparation.

---
# Java CompletableFuture – 8 Practical Coding Exercises with Solutions

These eight exercises cover Easy, Medium, and Advanced interview scenarios using Java 17 and Spring Boot.

We'll use a common User, Order, Product, Inventory, Payment, and Delivery microservices example.

## Exercise overview

| # | Difficulty | Concept |
| --- | --- | --- |
| 1 | Easy | `thenApply()` |
| 2 | Medium | `thenCompose()` |
| 3 | Medium | `thenCombine()` |
| 4 | Medium | `allOf()` |
| 5 | Medium | `exceptionally()` |
| 6 | Advanced | Custom Executor |
| 7 | Advanced | `completeOnTimeout()` |
| 8 | Advanced | Real-world Order Dashboard |

# 1. Fetch user details and transform username into uppercase

EasyRequirement: Fetch user details asynchronously and convert the username into uppercase using `thenApply()`.

### User model

java

```java
public record User(Long id, String username) {}
```

### Service implementation

java

```java
@Service
public class UserService {

    public CompletableFuture<User> getUser(Long id) {

        return CompletableFuture.supplyAsync(() ->
            new User(id, "rahul")
        );
    }

    public CompletableFuture<String> getUppercaseUsername(Long id) {

        return getUser(id)
            .thenApply(user ->
                user.username().toUpperCase()
            );
    }
}
```

### Controller

java

```java
@RestController
@RequestMapping("/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}/uppercase")
    public CompletableFuture<String> getUsername(
        @PathVariable Long id
    ) {
        return userService.getUppercaseUsername(id);
    }
}
```

### API request

http

```http
GET /users/101/uppercase
```

Output:

text

```text
RAHUL
```

### Execution flow

supplyAsync()

Fetch User: rahul

thenApply()RAHUL

Transformed result

Interview takeaway: `thenApply()` transforms the result of the previous stage.

# 2. Call User API and then Order API using returned User ID

MediumRequirement: First fetch the user. Once the user is available, call the Order API using the returned user ID.

This is a dependent asynchronous operation.

### Models

java

```java
public record User(Long id, String username) {}

public record Order(Long orderId, Long userId, String item) {}
```

### Service implementation

java

```java
@Service
public class UserOrderService {

    public CompletableFuture<User> getUser(Long id) {

        return CompletableFuture.supplyAsync(() -> {
            System.out.println("Fetching User API");

            return new User(id, "Rahul");
        });
    }

    public CompletableFuture<List<Order>> getOrders(Long userId) {

        return CompletableFuture.supplyAsync(() -> {
            System.out.println("Fetching Order API");

            return List.of(
                new Order(1001L, userId, "Laptop"),
                new Order(1002L, userId, "Mobile")
            );
        });
    }

    public CompletableFuture<List<Order>> getUserOrders(Long id) {

        return getUser(id)
            .thenCompose(user ->
                getOrders(user.id())
            );
    }
}
```

### Controller

java

```java
@RestController
@RequestMapping("/user-orders")
public class UserOrderController {

    private final UserOrderService service;

    public UserOrderController(UserOrderService service) {
        this.service = service;
    }

    @GetMapping("/{userId}")
    public CompletableFuture<List<Order>> getOrders(
        @PathVariable Long userId
    ) {
        return service.getUserOrders(userId);
    }
}
```

### API request

http

```http
GET /user-orders/101
```

Output:

json

```json
[
  {
    "orderId": 1001,
    "userId": 101,
    "item": "Laptop"
  },
  {
    "orderId": 1002,
    "userId": 101,
    "item": "Mobile"
  }
]
```

### Execution flow

text

```text
User API
   |
   v
Fetch User ID = 101
   |
   v
thenCompose()
   |
   v
Order API (userId = 101)
   |
   v
Return Orders
```

Interview takeaway: `thenCompose()` is used when the next asynchronous operation depends on the previous result.

# 3. Call Product API and Inventory API independently and combine responses

MediumRequirement: Fetch product details and inventory details independently. Combine both responses into one object.

### Models

java

```java
public record Product(
    Long id,
    String name,
    double price
) {}

public record Inventory(
    Long productId,
    int quantity
) {}

public record ProductDetails(
    Product product,
    Inventory inventory
) {}
```

### Service implementation

java

```java
@Service
public class ProductInventoryService {

    public CompletableFuture<Product> getProduct(Long id) {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println("Fetching Product API");

            return new Product(id, "Laptop", 55000);
        });
    }

    public CompletableFuture<Inventory> getInventory(Long id) {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println("Fetching Inventory API");

            return new Inventory(id, 100);
        });
    }

    public CompletableFuture<ProductDetails> getProductDetails(
        Long id
    ) {

        CompletableFuture<Product> productFuture =
            getProduct(id);

        CompletableFuture<Inventory> inventoryFuture =
            getInventory(id);

        return productFuture.thenCombine(
            inventoryFuture,
            ProductDetails::new
        );
    }
}
```

### API request

http

```http
GET /products/501/details
```

Output:

json

```json
{
  "product": {
    "id": 501,
    "name": "Laptop",
    "price": 55000.0
  },
  "inventory": {
    "productId": 501,
    "quantity": 100
  }
}
```

### Execution flow

Product API

Inventory API

thenCombine()ProductDetails

Product + Inventory

Interview takeaway: `thenCombine()` is used for independent asynchronous operations that produce two results.

# 4. Call three microservices in parallel using allOf()

MediumRequirement: Fetch Customer, Product, and Payment details concurrently and return all three responses.

### Models

java

```java
public record Customer(Long id, String name) {}

public record Product(Long id, String name) {}

public record Payment(Long id, String status) {}

public record OrderSummary(
    Customer customer,
    Product product,
    Payment payment
) {}
```

### Service implementation

java

```java
@Service
public class OrderSummaryService {

    public CompletableFuture<Customer> getCustomer() {

        return CompletableFuture.supplyAsync(() ->
            new Customer(101L, "Rahul")
        );
    }

    public CompletableFuture<Product> getProduct() {

        return CompletableFuture.supplyAsync(() ->
            new Product(501L, "Laptop")
        );
    }

    public CompletableFuture<Payment> getPayment() {

        return CompletableFuture.supplyAsync(() ->
            new Payment(9001L, "SUCCESS")
        );
    }

    public CompletableFuture<OrderSummary> getSummary() {

        CompletableFuture<Customer> customerFuture =
            getCustomer();

        CompletableFuture<Product> productFuture =
            getProduct();

        CompletableFuture<Payment> paymentFuture =
            getPayment();

        return CompletableFuture.allOf(
            customerFuture,
            productFuture,
            paymentFuture
        )
        .thenApply(v -> new OrderSummary(
            customerFuture.join(),
            productFuture.join(),
            paymentFuture.join()
        ));
    }
}
```

### Execution flow

text

```text
             API Request
                  |
       +----------+----------+
       |          |          |
       v          v          v
    Customer   Product    Payment
       |          |          |
       +----------+----------+
                  |
                allOf()
                  |
                  v
             OrderSummary
```

Output:

json

```json
{
  "customer": {
    "id": 101,
    "name": "Rahul"
  },
  "product": {
    "id": 501,
    "name": "Laptop"
  },
  "payment": {
    "id": 9001,
    "status": "SUCCESS"
  }
}
```

Important interview points:

- `allOf()` returns `CompletableFuture<Void>`.
- It completes when all supplied futures complete.
- If any supplied future fails, the combined future completes exceptionally.
- It does not automatically cancel the remaining operations.
- The individual results must be retrieved separately.

# 5. Implement fallback when a third-party API fails using exceptionally()

MediumRequirement: Fetch exchange rates from a third-party service. If the service fails, return a default exchange rate.

### Model

java

```java
public record ExchangeRate(
    String currency,
    double rate,
    String source
) {}
```

### Service implementation

java

```java
@Service
public class ExchangeRateService {

    public CompletableFuture<ExchangeRate> getExchangeRate() {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println("Calling third-party API");

            // Simulate external API failure
            throw new RuntimeException(
                "Exchange rate service unavailable"
            );

        })
        .exceptionally(exception -> {

            System.out.println(
                "API failed: " + exception.getMessage()
            );

            return new ExchangeRate(
                "USD-INR",
                85.0,
                "DEFAULT"
            );
        });
    }
}
```

### API request

http

```http
GET /exchange-rate
```

Output:

json

```json
{
  "currency": "USD-INR",
  "rate": 85.0,
  "source": "DEFAULT"
}
```

### Execution flow

text

```text
Third-party API
       |
       v
   API Failure
       |
       v
 exceptionally()
       |
       v
 Default Exchange Rate
       |
       v
    Response
```

Interview takeaway: `exceptionally()` recovers from an exceptional completion by providing an alternative result.

Production note: Use a properly configured fallback value, log the original cause, and distinguish a fallback response from a genuine successful API response.

# 6. Configure custom Executor for blocking API calls

AdvancedRequirement: Configure a dedicated thread pool for blocking operations such as database calls, external REST calls, or legacy API integrations.

### Step 1. Configure Executor

java

```java
@Configuration
public class ExecutorConfig {

    @Bean(name = "blockingExecutor",
          destroyMethod = "shutdown")
    public ExecutorService blockingExecutor() {

        return new ThreadPoolExecutor(
            10,
            20,
            60,
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(100),
            new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
```

### Step 2. Inject Executor into service

java

```java
@Service
public class BlockingApiService {

    private final ExecutorService executor;

    public BlockingApiService(
        @Qualifier("blockingExecutor")
        ExecutorService executor
    ) {
        this.executor = executor;
    }

    public CompletableFuture<String> callExternalApi() {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println(
                "Thread: " +
                Thread.currentThread().getName()
            );

            // Simulate blocking API call
            try {
                Thread.sleep(3000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new CompletionException(e);
            }

            return "External API response";

        }, executor);
    }
}
```

### Step 3. Controller

java

```java
@RestController
@RequestMapping("/blocking")
public class BlockingApiController {

    private final BlockingApiService service;

    public BlockingApiController(BlockingApiService service) {
        this.service = service;
    }

    @GetMapping("/call")
    public CompletableFuture<String> call() {
        return service.callExternalApi();
    }
}
```

### Why custom Executor?

| Common ForkJoinPool | Custom Executor |
| --- | --- |
| Shared common pool | Dedicated thread pool |
| Default async execution | Application-controlled execution |
| Can be affected by unrelated workloads | Isolates blocking workloads |
| Limited application-specific configuration | Configurable pool and queue |

Interview takeaway: Use separate executors for CPU-intensive and blocking I/O operations. Configure pool sizes according to actual workload, connection limits, and resource availability.

# 7. Implement timeout and fallback using completeOnTimeout()

AdvancedRequirement: Call a payment service. If it doesn't respond within two seconds, return a default payment status.

### Model

java

```java
public record PaymentResponse(
    Long orderId,
    String status
) {}
```

### Service implementation

java

```java
@Service
public class PaymentTimeoutService {

    private final ExecutorService executor;

    public PaymentTimeoutService(
        @Qualifier("blockingExecutor")
        ExecutorService executor
    ) {
        this.executor = executor;
    }

    public CompletableFuture<PaymentResponse> getPayment() {

        return CompletableFuture.supplyAsync(() -> {

            try {
                // Simulate slow payment API
                Thread.sleep(5000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new CompletionException(e);
            }

            return new PaymentResponse(
                1001L,
                "SUCCESS"
            );

        }, executor)
        .completeOnTimeout(
            new PaymentResponse(
                1001L,
                "PAYMENT_PENDING"
            ),
            2,
            TimeUnit.SECONDS
        );
    }
}
```

### API request

http

```http
GET /payment/timeout
```

Expected response if the timeout wins:

json

```json
{
  "orderId": 1001,
  "status": "PAYMENT_PENDING"
}
```

### Execution flow

text

```text
Payment API starts
       |
       v
 Wait for response
       |
       v
 2-second timeout
       |
       v
completeOnTimeout()
       |
       v
PAYMENT_PENDING
```

Important:

- `completeOnTimeout()` modifies the same future.
- If the original operation completes first, its result is used.
- The underlying blocking operation may continue after the future times out.
- A timeout fallback must not be confused with confirmed payment failure.
- In actual payment processing, check payment status before retrying to avoid duplicate transactions.

Interview takeaway: `completeOnTimeout()` returns a fallback result, whereas `orTimeout()` completes exceptionally.

# 8. Advanced real-world project: Order Dashboard

Most important interview scenarioRequirement: Build an Order Dashboard that retrieves four independent microservice responses concurrently.

- User API
- Product API
- Payment API
- Delivery API

The dashboard should combine all responses into one JSON object.

## Step 1. Create model classes

java

```java
public record User(
    Long id,
    String username
) {}

public record Product(
    Long id,
    String name,
    double price
) {}

public record Payment(
    Long orderId,
    String status,
    double amount
) {}

public record Delivery(
    Long orderId,
    String trackingStatus,
    String trackingId
) {}

public record OrderDashboard(
    User user,
    Product product,
    Payment payment,
    Delivery delivery
) {}
```

## Step 2. Create DashboardService

java

```java
@Service
public class OrderDashboardService {

    private final ExecutorService executor;

    public OrderDashboardService(
        @Qualifier("blockingExecutor")
        ExecutorService executor
    ) {
        this.executor = executor;
    }

    public CompletableFuture<OrderDashboard> getDashboard(
        Long userId,
        Long orderId
    ) {

        // 1. User API
        CompletableFuture<User> userFuture =
            CompletableFuture.supplyAsync(() -> {

                System.out.println("User API");

                return new User(
                    userId,
                    "Rahul"
                );

            }, executor);

        // 2. Product API
        CompletableFuture<Product> productFuture =
            CompletableFuture.supplyAsync(() -> {

                System.out.println("Product API");

                return new Product(
                    501L,
                    "Laptop",
                    55000
                );

            }, executor);

        // 3. Payment API
        CompletableFuture<Payment> paymentFuture =
            CompletableFuture.supplyAsync(() -> {

                System.out.println("Payment API");

                return new Payment(
                    orderId,
                    "SUCCESS",
                    55000
                );

            }, executor);

        // 4. Delivery API
        CompletableFuture<Delivery> deliveryFuture =
            CompletableFuture.supplyAsync(() -> {

                System.out.println("Delivery API");

                return new Delivery(
                    orderId,
                    "SHIPPED",
                    "TRACK123"
                );

            }, executor);

        // Wait for all four operations
        return CompletableFuture.allOf(
            userFuture,
            productFuture,
            paymentFuture,
            deliveryFuture
        )
        .thenApply(v -> {

            User user = userFuture.join();

            Product product = productFuture.join();

            Payment payment = paymentFuture.join();

            Delivery delivery = deliveryFuture.join();

            return new OrderDashboard(
                user,
                product,
                payment,
                delivery
            );
        });
    }
}
```

## Step 3. Create DashboardController

java

```java
@RestController
@RequestMapping("/dashboard")
public class OrderDashboardController {

    private final OrderDashboardService dashboardService;

    public OrderDashboardController(
        OrderDashboardService dashboardService
    ) {
        this.dashboardService = dashboardService;
    }

    @GetMapping("/{userId}/{orderId}")
    public CompletableFuture<OrderDashboard> getDashboard(
        @PathVariable Long userId,
        @PathVariable Long orderId
    ) {

        return dashboardService.getDashboard(
            userId,
            orderId
        );
    }
}
```

## Step 4. Test the API

Request:

http

```http
GET http://localhost:8080/dashboard/101/1001
```

Response:

json

```json
{
  "user": {
    "id": 101,
    "username": "Rahul"
  },
  "product": {
    "id": 501,
    "name": "Laptop",
    "price": 55000.0
  },
  "payment": {
    "orderId": 1001,
    "status": "SUCCESS",
    "amount": 55000.0
  },
  "delivery": {
    "orderId": 1001,
    "trackingStatus": "SHIPPED",
    "trackingId": "TRACK123"
  }
}
```

## Step 5. Understand execution flow

Client requests Order Dashboard

User API

Independent

Product API

Independent

Payment API

Independent

Delivery API

Independent

CompletableFuture.allOf()

Combine all responses

thenApply()

OrderDashboard JSON

### Why is this implementation efficient?

Suppose the four API calls take:

| Microservice | Time |
| --- | --- |
| User | 2 seconds |
| Product | 3 seconds |
| Payment | 2 seconds |
| Delivery | 4 seconds |

Sequential execution:

$$
2+3+2+4=11\text{ seconds}
$$

Parallel execution:

$$
\max(2,3,2,4)=4\text{ seconds}
$$

This assumes independent calls, sufficient threads, and no shared bottleneck.

# 9. Interview revision: Which method should you use?

| Requirement | CompletableFuture method |
| --- | --- |
| Transform username | `thenApply()` |
| Call dependent API | `thenCompose()` |
| Combine two independent APIs | `thenCombine()` |
| Wait for multiple APIs | `allOf()` |
| Get first completed response | `anyOf()` |
| Recover from API failure | `exceptionally()` |
| Handle success and failure | `handle()` |
| Log completion | `whenComplete()` |
| Execute continuation asynchronously | `thenApplyAsync()` |
| Configure dedicated threads | `ExecutorService` |
| Return fallback after timeout | `completeOnTimeout()` |
| Fail after timeout | `orTimeout()` |

## 10. Practice these interview variations

After implementing the eight exercises, try these additional scenarios:

1. What happens if the Product API fails in the Order Dashboard?
2. How would you return partial dashboard data if the Delivery API fails?
3. How would you apply different timeouts to different microservices?
4. How would you prevent too many concurrent API calls?
5. How would you implement retry with exponential backoff?
6. How would you distinguish an actual payment failure from a timeout?
7. What happens if the Executor queue becomes full?
8. How would you propagate request correlation IDs across asynchronous tasks?

My recommendation: Master exercises 2, 3, 4, 5, and especially 8. These represent common patterns in Java backend and Spring Boot microservices interviews.

---

# Java CompletableFuture – Advanced Interview Questions and Answers

These are important scenario-based questions for Java, Spring Boot, and microservices interviews. Below are practical answers with implementation approaches and code examples.

## 1. What happens if the Product API fails in the Order Dashboard?

Scenario: The dashboard fetches four independent services:

- User API
- Product API
- Payment API
- Delivery API

Suppose the Product API throws an exception.

If we use `CompletableFuture.allOf()` directly, the combined future completes exceptionally when all supplied futures have completed and at least one has failed.

Example:

java

```java
CompletableFuture<String> user =
    getUser();

CompletableFuture<String> product =
    getProduct();

CompletableFuture<String> payment =
    getPayment();

CompletableFuture<String> delivery =
    getDelivery();

CompletableFuture<Void> all =
    CompletableFuture.allOf(
        user, product, payment, delivery
    );

all.join();
```

If Product API fails, `all.join()` throws a `CompletionException`.

The other operations are not automatically cancelled.

Solution: Handle failures individually if the dashboard should continue working.

java

```java
CompletableFuture<String> product =
    getProduct()
        .exceptionally(ex -> "Product unavailable");
```

Now the dashboard can still return other service responses.

Interview answer: `allOf()` does not automatically provide partial results. I would handle individual service failures before combining the futures.

## 2. How would you return partial dashboard data if the Delivery API fails?

Scenario: User, Product, and Payment APIs succeed, but Delivery API fails.

Instead of failing the entire dashboard, return the available information and a fallback delivery status.

### Step 1: Create a Dashboard DTO

java

```java
public class DashboardResponse {

    private String user;
    private String product;
    private String payment;
    private String delivery;

    // Getters and setters
}
```

### Step 2: Implement the service

java

```java
public CompletableFuture<DashboardResponse> getDashboard() {

    CompletableFuture<String> user =
        getUser();

    CompletableFuture<String> product =
        getProduct();

    CompletableFuture<String> payment =
        getPayment();

    CompletableFuture<String> delivery =
        getDelivery()
            .exceptionally(ex -> "Delivery unavailable");

    return CompletableFuture.allOf(
        user, product, payment, delivery
    ).thenApply(v -> {

        DashboardResponse response =
            new DashboardResponse();

        response.setUser(user.join());
        response.setProduct(product.join());
        response.setPayment(payment.join());
        response.setDelivery(delivery.join());

        return response;
    });
}
```

### Expected response

json

```json
{
  "user": "Rahul",
  "product": "Laptop",
  "payment": "Payment successful",
  "delivery": "Delivery unavailable"
}
```

Partial response returnedInterview answer: I would use `exceptionally()` or `handle()` on individual futures to provide fallback values. This allows `allOf()` to complete normally while preserving successful responses.

For production, I would also return explicit status information rather than mixing error messages with normal business data.

## 3. How would you apply different timeouts to different microservices?

Different microservices can have different response times.

For example:

| Microservice | Timeout |
| --- | --- |
| User API | 2 seconds |
| Product API | 3 seconds |
| Payment API | 5 seconds |
| Delivery API | 4 seconds |

Use `orTimeout()` individually.

java

```java
public CompletableFuture<String> getUser() {

    return callUserApi()
        .orTimeout(2, TimeUnit.SECONDS);
}

public CompletableFuture<String> getProduct() {

    return callProductApi()
        .orTimeout(3, TimeUnit.SECONDS);
}

public CompletableFuture<String> getPayment() {

    return callPaymentApi()
        .orTimeout(5, TimeUnit.SECONDS);
}

public CompletableFuture<String> getDelivery() {

    return callDeliveryApi()
        .orTimeout(4, TimeUnit.SECONDS);
}
```

Then combine them:

java

```java
CompletableFuture.allOf(
    getUser(),
    getProduct(),
    getPayment(),
    getDelivery()
);
```

### What if Delivery API times out?

Use a fallback:

java

```java
public CompletableFuture<String> getDelivery() {

    return callDeliveryApi()
        .completeOnTimeout(
            "Delivery temporarily unavailable",
            4,
            TimeUnit.SECONDS
        );
}
```

Interview answer: I would configure service-specific timeouts based on each service's SLA and business requirements.

Important: `orTimeout()` and `completeOnTimeout()` do not necessarily stop the underlying HTTP request. I would also configure connection and response timeouts in the HTTP client.

## 4. How would you prevent too many concurrent API calls?

Problem: Suppose 10,000 users access the dashboard simultaneously.

Each dashboard makes four microservice calls.

That could generate up to 40,000 downstream requests.

Uncontrolled concurrency can overload:

- Thread pools.
- Database connections.
- External APIs.
- HTTP connection pools.
- Microservices.

### Solution 1: Use a bounded ThreadPoolExecutor

java

```java
ExecutorService executor =
    new ThreadPoolExecutor(
        10,
        20,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100),
        new ThreadPoolExecutor.AbortPolicy()
    );
```

This provides:

- 10 core threads.
- Maximum 20 threads.
- Queue capacity of 100.
- Explicit rejection when capacity is exhausted.

### Solution 2: Use Semaphore

A semaphore limits concurrent access to a particular resource.

java

```java
private final Semaphore semaphore =
    new Semaphore(20);

public CompletableFuture<String> callApi() {

    return CompletableFuture.supplyAsync(() -> {

        try {
            semaphore.acquire();

            return callExternalApi();

        } catch (InterruptedException ex) {

            Thread.currentThread().interrupt();

            throw new CompletionException(ex);

        } finally {

            // Release only if acquire succeeded.
        }

    }, executor);
}
```

A safer implementation uses an acquisition flag:

java

```java
public CompletableFuture<String> callApi() {

    return CompletableFuture.supplyAsync(() -> {

        boolean acquired = false;

        try {
            semaphore.acquire();
            acquired = true;

            return callExternalApi();

        } catch (InterruptedException ex) {

            Thread.currentThread().interrupt();
            throw new CompletionException(ex);

        } finally {

            if (acquired) {
                semaphore.release();
            }
        }

    }, executor);
}
```

Interview answer: I would use bounded thread pools, connection pool limits, and bulkheads to control concurrency. For downstream services, I would consider Resilience4j Bulkhead and RateLimiter.

## 5. How would you implement retry with exponential backoff?

Scenario: Product API occasionally returns HTTP 503.

Instead of failing immediately, we retry the request.

Exponential backoff increases the delay between attempts.

Example retry strategy

1. First attempt
   Immediately
2. First retry
   Wait 1 second
3. Second retry
   Wait 2 seconds
4. Third retry
   Wait 4 seconds

### Recommended production approach: Resilience4j

Maven dependency:

xml

```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
</dependency>
```

Configuration:

yaml

```yaml
resilience4j:
  retry:
    instances:
      productApi:
        maxAttempts: 3
        waitDuration: 1s
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        retryExceptions:
          - java.io.IOException
```

Service:

java

```java
@Service
public class ProductService {

    @Retry(name = "productApi")
    public String getProduct() {

        return callProductApi();
    }
}
```

### Important considerations

- Retry only transient failures.
- Don't retry validation errors.
- Don't blindly retry payment operations.
- Configure maximum attempts.
- Add jitter to avoid synchronized retries.
- Ensure an overall request deadline.

Interview answer: I would use Resilience4j Retry with exponential backoff and jitter. I would retry transient failures such as connection errors and selected 5xx responses, not permanent business failures.

## 6. How would you distinguish an actual payment failure from a timeout?

This is a particularly important microservices interview question.

Consider two scenarios.

Scenario A: Actual payment failure

Payment gateway responds:

json

```json
{
  "status": "FAILED",
  "reason": "INSUFFICIENT_FUNDS"
}
```

This is a confirmed business failure.

Scenario B: Payment timeout

Your application sends a payment request, but the gateway doesn't respond before the timeout.

The payment might have succeeded even though your application didn't receive the response.

Unknown payment outcomeThis is not necessarily a failed payment.

### Recommended implementation

Define payment statuses:

java

```java
public enum PaymentStatus {

    SUCCESS,
    FAILED,
    PENDING,
    UNKNOWN
}
```

Handle the response:

java

```java
public PaymentStatus processPayment() {

    try {

        PaymentResponse response =
            paymentGateway.charge();

        if (response.isSuccessful()) {
            return PaymentStatus.SUCCESS;
        }

        return PaymentStatus.FAILED;

    } catch (HttpTimeoutException ex) {

        return PaymentStatus.UNKNOWN;
    }
}
```

### Production approach

1. Generate a unique payment transaction ID.
2. Use an idempotency key for payment requests.
3. If a timeout occurs, mark the transaction as UNKNOWN or PENDING.
4. Query the gateway using the transaction ID.
5. Use a webhook or reconciliation process to determine the final status.
6. Never blindly charge the customer again.

Interview answer: A payment timeout means we don't know whether the payment succeeded. An actual payment failure is a confirmed business response. I would use idempotency keys, transaction tracking, gateway status queries, and reconciliation to avoid duplicate charges.

## 7. What happens if the Executor queue becomes full?

Consider:

java

```java
ExecutorService executor =
    new ThreadPoolExecutor(
        5,
        10,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100)
    );
```

Suppose:

- 5 core threads are busy.
- The queue contains 100 tasks.
- The executor reaches 10 active threads.
- Another task arrives while the queue is full.

The executor cannot accept the task.

With the default `AbortPolicy`, it throws:

java

```java
RejectedExecutionException
```

### Rejection policies

| Policy | Behavior |
| --- | --- |
| AbortPolicy | Throws RejectedExecutionException |
| CallerRunsPolicy | Executes task on submitting thread |
| DiscardPolicy | Silently discards task |
| DiscardOldestPolicy | Discards oldest queued task |

### Recommended approach

For business-critical operations, avoid silently discarding tasks.

java

```java
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        5,
        10,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100),
        new ThreadPoolExecutor.AbortPolicy()
    );
```

Handle rejection:

java

```java
try {

    CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
            () -> callExternalApi(),
            executor
        );

} catch (RejectedExecutionException ex) {

    log.error("Executor capacity exceeded", ex);
}
```

Interview answer: When the queue is full and the executor cannot create more threads, the configured rejection policy is applied. With AbortPolicy, `RejectedExecutionException` is thrown. I would use bounded queues, monitoring, backpressure, and graceful overload responses.

## 8. How would you propagate request correlation IDs across asynchronous tasks?

This is important in distributed microservices.

Imagine one incoming request triggers:

text

```text
API Gateway
    |
    v
Order Service
    |
    +---- User Service
    |
    +---- Product Service
    |
    +---- Payment Service
    |
    +---- Delivery Service
```

All logs should contain the same correlation ID.

Example:

text

```text
correlationId=REQ-101 User API started
correlationId=REQ-101 Product API started
correlationId=REQ-101 Payment API started
correlationId=REQ-101 Delivery API started
```

### Problem

Many applications use SLF4J MDC to store request-specific logging information.

However, MDC is thread-local.

When CompletableFuture switches threads, the MDC context might not automatically propagate.

### Solution: Spring TaskDecorator

Create a custom TaskDecorator.

java

```java
@Component
public class MdcTaskDecorator implements TaskDecorator {

    @Override
    public Runnable decorate(Runnable runnable) {

        Map<String, String> contextMap =
            MDC.getCopyOfContextMap();

        return () -> {

            Map<String, String> previous =
                MDC.getCopyOfContextMap();

            try {

                if (contextMap != null) {
                    MDC.setContextMap(contextMap);
                } else {
                    MDC.clear();
                }

                runnable.run();

            } finally {

                if (previous != null) {
                    MDC.setContextMap(previous);
                } else {
                    MDC.clear();
                }
            }
        };
    }
}
```

Configure the executor:

java

```java
@Configuration
public class AsyncConfig {

    @Bean(name = "apiExecutor")
    public ThreadPoolTaskExecutor apiExecutor(
        MdcTaskDecorator decorator
    ) {

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("api-worker-");

        executor.setTaskDecorator(decorator);

        executor.initialize();

        return executor;
    }
}
```

Use it:

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(
        () -> {

            log.info("Calling Product API");

            return callProductApi();

        },
        apiExecutor
    );
```

For distributed propagation, also pass the correlation or trace ID in outgoing HTTP headers. In production, Micrometer Tracing with OpenTelemetry is preferable for distributed trace propagation.

Interview answer: MDC is thread-local, so it does not automatically propagate across asynchronous execution. I would use a TaskDecorator to copy and restore MDC context, and use distributed tracing to propagate trace context between microservices.

# Final Interview Revision – All 8 Scenarios

| Interview question | Main concept |
| --- | --- |
| Product API fails | `exceptionally()`, `handle()` |
| Delivery API partial response | Fallback and `allOf()` |
| Different microservice timeouts | `orTimeout()` |
| Prevent excessive API calls | Semaphore, Bulkhead, RateLimiter |
| Retry with exponential backoff | Resilience4j Retry |
| Payment failure vs timeout | Idempotency, reconciliation |
| Executor queue becomes full | RejectedExecutionException |
| Correlation ID propagation | MDC, TaskDecorator, tracing |

## Most important concepts to master

## Advanced Java interview checklist

- [ ]Future vs CompletableFuture
- [ ]thenApply() vs thenCompose()
- [ ]thenCombine() vs allOf()
- [ ]exceptionally() vs handle()
- [ ]thenApply() vs thenApplyAsync()
- [ ]Custom ExecutorService
- [ ]Partial response handling
- [ ]Timeout and fallback
- [ ]Retry with exponential backoff
- [ ]Bulkhead and RateLimiter
- [ ]Payment idempotency
- [ ]MDC context propagation
- [ ]Distributed tracing

My recommendation: For a senior Java/Spring Boot interview, pay particular attention to partial failure handling, thread pool saturation, retry strategies, payment idempotency, and distributed tracing. These demonstrate that you understand not just CompletableFuture syntax, but also how asynchronous microservices behave in production.

---
Let's learn CompletableFuture in Java with real-world Spring Boot microservices examples, from basic concepts to advanced interview questions.

I'll use practical scenarios, Java code, expected outputs, and interview explanations.

## 1. Understanding CompletableFuture

Imagine an e-commerce application.

You need to fetch:

- Customer information.
- Customer orders.
- Payment information.

A traditional sequential approach:

java

```java
User user = userService.getUser(userId);
List<Order> orders = orderService.getOrders(userId);
Payment payment = paymentService.getPayment(userId);
```

If each API takes 2 seconds, total execution time could be approximately 6 seconds.

Using `CompletableFuture`, you can execute independent calls concurrently.

Sequential execution

2 sec + 2 sec + 2 sec = approximately 6 sec

Parallel execution

All start together = approximately 2 sec

Actual execution time depends on thread scheduling, network latency, and service response times.

## 2. thenApply() vs thenApplyAsync()

This is a frequently asked interview question.

java

```java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApply(number -> number * 2);
```

`thenApply()`:

- Transforms the previous result.
- May execute on the thread that completes the previous stage.
- Can execute immediately on the calling thread if the previous stage has already completed.

`thenApplyAsync()`:

java

```java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApplyAsync(number -> number * 2);
```

- Schedules the next stage asynchronously.
- Uses the default asynchronous execution facility (normally ForkJoinPool.commonPool()) unless an executor is supplied.

Interview answer: `thenApply()` does not guarantee a separate thread, whereas `thenApplyAsync()` schedules execution through an executor.

## 3. thenCompose() vs thenCombine()

| thenCompose() | thenCombine() |
| --- | --- |
| Dependent operations | Independent operations |
| Uses the first result to start the second | Combines two completed results |
| Avoids nested futures | Combines two futures |

Example:

java

```java
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(
        () -> userService.getUser(101)
    );

CompletableFuture<List<Order>> orderFuture =
    userFuture.thenCompose(user ->
        CompletableFuture.supplyAsync(
            () -> orderService.getOrders(user.getId())
        )
    );
```

Here, order fetching depends on the user result.

## 4. Exception handling

Three important methods:

| Method | Purpose |
| --- | --- |
| `exceptionally()` | Provides a fallback when an exception occurs |
| `handle()` | Processes both success and failure, returning a result |
| `whenComplete()` | Observes success or failure without replacing the result |

Example:

java

```java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 100 / 0)
        .handle((result, exception) -> {
            if (exception != null) {
                return 0;
            }
            return result;
        });
```

Output:

text

```text
0
```

Remember: `whenComplete()` is primarily for logging or side effects. If it throws an exception, the resulting future can become exceptional.

## 5. Custom Thread Pool in Spring Boot

In production applications, avoid blindly relying on the common ForkJoinPool for blocking service calls.

Create a dedicated executor:

java

```java
@Configuration
public class AsyncConfig {

    @Bean
    public ExecutorService taskExecutor() {
        return Executors.newFixedThreadPool(10);
    }
}
```

Use it:

java

```java
@Autowired
private ExecutorService taskExecutor;

public CompletableFuture<User> getUser() {

    return CompletableFuture.supplyAsync(
        () -> userService.getUser(101),
        taskExecutor
    );
}
```

For production, configure a bounded queue, appropriate thread limits, rejection handling, and graceful shutdown. In Spring, a managed `ThreadPoolTaskExecutor` is often preferable to manually managing an `ExecutorService`.

## 6. Important interview questions and answers

Q1. What is ForkJoinPool.commonPool()?

It is a shared thread pool used by many asynchronous operations when no custom executor is provided.

Q2. Does CompletableFuture create a new thread for every task?

No. It uses an executor. Without a specified executor, asynchronous methods generally use the common pool.

Q3. What is the difference between get() and join()?

- `get()` throws checked exceptions such as `InterruptedException` and `ExecutionException`.
- `join()` throws unchecked `CompletionException` for exceptional completion.

Q4. What is allOf() vs anyOf()?

- `allOf()` completes when all supplied futures complete.
- `anyOf()` completes when any supplied future completes.

Q5. Can we manually complete a CompletableFuture?

Yes.

java

```java
CompletableFuture<String> future =
    new CompletableFuture<>();

future.complete("Success");

System.out.println(future.join());
```

Output:

text

```text
Success
```

Q6. Does CompletableFuture guarantee non-blocking execution?

No. It supports asynchronous composition, but operations can still block, particularly when calling blocking APIs or using `get()` and `join()`.

## 7. Practice interview question

Let's check your understanding before moving to advanced Spring Boot scenarios.

Java interview quiz

0/3 answered

1. What happens when you use thenApplyAsync() without specifying an executor?

It creates a new thread every time

It uses the default asynchronous execution facility

It executes only on the main thread

It blocks until the previous task finishes

2. Which method is best when the second asynchronous operation depends on the first result?

thenApply()

thenCombine()

thenCompose()

allOf()

3. Which method handles both successful and exceptional completion?

exceptionally()

handle()

thenRun()

runAsync()

Submit answers

Next, an especially valuable interview topic is implementing a complete Spring Boot REST API that calls three microservices concurrently, handles failures with fallback responses, applies timeouts, and combines everything into one response.


---

Your content covers the first 9 questions. The last section appears to be incomplete, and question 10 is missing.

Here is the completion:

## 9. Difference between allOf() and anyOf()?

| Feature | allOf() | anyOf() |
| --- | --- | --- |
| Purpose | Waits for all futures | Completes when any future completes |
| Return type | `CompletableFuture<Void>` | `CompletableFuture<Object>` |
| Result | Does not directly return individual results | Returns the result of the first completed future |
| Exception | Can complete exceptionally if a supplied future fails | Can complete exceptionally if the first completed future fails |

Important: `allOf()` does not automatically collect individual results. You need to retrieve them separately.

Example:

java

```java
CompletableFuture<String> f1 =
    CompletableFuture.supplyAsync(() -> "Java");

CompletableFuture<String> f2 =
    CompletableFuture.supplyAsync(() -> "Spring");

CompletableFuture<String> f3 =
    CompletableFuture.supplyAsync(() -> "Microservices");

CompletableFuture<Void> all =
    CompletableFuture.allOf(f1, f2, f3);

CompletableFuture<List<String>> result =
    all.thenApply(v -> Arrays.asList(
        f1.join(),
        f2.join(),
        f3.join()
    ));

System.out.println(result.join());
```

Output:

text

```text
[Java, Spring, Microservices]
```

## 10. Difference between join() and get()?

Both methods wait for a CompletableFuture to complete and retrieve its result.

However, their exception-handling behavior is different.

get():

- Inherited from the `Future` interface.
- Throws checked exceptions.
- Throws `InterruptedException` if the waiting thread is interrupted.
- Throws `ExecutionException` when the computation completes exceptionally.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Hello");

try {
    String result = future.get();
    System.out.println(result);
} catch (InterruptedException | ExecutionException e) {
    Thread.currentThread().interrupt();
    e.printStackTrace();
}
```

join():

- Specific to CompletableFuture.
- Does not throw checked exceptions.
- Throws `CompletionException` when the computation completes exceptionally.
- Convenient when working with asynchronous pipelines.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Hello");

String result = future.join();

System.out.println(result);
```

| Feature | get() | join() |
| --- | --- | --- |
| Waiting | Blocking | Blocking |
| Exception | ExecutionException | CompletionException |
| InterruptedException | Yes | No |
| Checked exception | Yes | No |
| Usage | Traditional Future handling | CompletableFuture pipelines |

Interview tip: Prefer `join()` when you want simpler exception handling in CompletableFuture pipelines. Use `get()` when you need to handle interruption explicitly.

## Bonus: 5 important advanced CompletableFuture interview questions

These are also worth preparing for Java developer interviews.

1. What is the difference between `thenAccept()` and `thenRun()`?
2. What is the difference between `supplyAsync()` and `runAsync()`?
3. Can we manually complete a CompletableFuture using `complete()`?
4. How do you implement a timeout using `orTimeout()`?
5. How do you use a custom ExecutorService with CompletableFuture?

One important real-world interview point: CompletableFuture does not automatically make every operation non-blocking. Calling `get()` or `join()` blocks the calling thread, and blocking operations inside asynchronous tasks can also consume executor threads.

---
This is a good start for senior-level Java interviews. The first four scenarios cover thread pool management, downstream timeouts, circuit breakers, and partial failures.

Below are 8 additional production-level scenarios that build on your list and are particularly relevant to Java 8+, Spring Boot, microservices, and distributed systems.

# Production-Level Scenario-Based Questions – Continued

## 5. How do you prevent blocking operations from affecting CompletableFuture performance?

Interview answer:

I separate CPU-intensive tasks and I/O-intensive tasks using dedicated thread pools.

By default, asynchronous CompletableFuture methods without an explicitly supplied executor generally use `ForkJoinPool.commonPool()`.

If blocking database or HTTP calls consume all available workers, other asynchronous tasks can experience delays.

Example:

java

```java
ExecutorService ioExecutor =
    Executors.newFixedThreadPool(20);

ExecutorService cpuExecutor =
    Executors.newFixedThreadPool(8);

CompletableFuture<String> result =
    CompletableFuture.supplyAsync(
        () -> userService.getUser(),
        ioExecutor
    ).thenApplyAsync(
        user -> processUser(user),
        cpuExecutor
    );
```

Production scenario:

Suppose an application performs:

- Database calls.
- External REST API calls.
- CPU-intensive calculations.

I use separate executors to isolate workloads and prevent blocking I/O operations from starving CPU-intensive tasks.

## 6. How do you prevent duplicate API calls during concurrent execution?

Interview answer:

I use an in-flight request deduplication mechanism when multiple requests need the same resource simultaneously.

For example, multiple requests might try to fetch the same customer information.

Instead of calling the downstream service repeatedly, I maintain a map of ongoing CompletableFuture instances.

Example:

java

```java
private final ConcurrentHashMap<String,
        CompletableFuture<String>> cache =
        new ConcurrentHashMap<>();

public CompletableFuture<String> getCustomer(String id) {

    return cache.computeIfAbsent(id, key ->
        CompletableFuture.supplyAsync(
            () -> customerService.fetchCustomer(key),
            customExecutor
        ).whenComplete((result, ex) -> {
            if (ex != null) {
                cache.remove(key);
            }
        })
    );
}
```

Production scenario:

Suppose 100 concurrent requests ask for the same customer.

Without deduplication, the application might make 100 downstream API calls.

With in-flight request deduplication, those requests can share one ongoing operation.

Important: This is an in-memory solution. It works within one JVM instance and needs additional considerations for cache expiration and distributed deployments.

## 7. How do you handle CompletableFuture cancellation?

Interview answer:

CompletableFuture supports cancellation through `cancel()`.

However, cancellation does not necessarily interrupt the underlying computation.

Example:

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(
        () -> paymentService.processPayment(),
        customExecutor
    );

boolean cancelled = future.cancel(true);
```

Production scenario:

Suppose a user cancels a request while an external API call is running.

I cancel the future when appropriate, but also configure HTTP client-level cancellation and request timeouts.

Important interview point:

`CompletableFuture.cancel(true)` does not guarantee interruption of the executing task.

Also, cancellation is not the same as rolling back a payment or other external side effect.

## 8. How do you handle timeout propagation across multiple microservices?

Interview answer:

I propagate a request deadline across downstream service calls.

Each service should know how much time remains before the overall request deadline expires.

Example:

java

```java
CompletableFuture<String> userFuture =
    CompletableFuture.supplyAsync(
        () -> userService.getUser(),
        customExecutor
    ).orTimeout(2, TimeUnit.SECONDS);

CompletableFuture<String> orderFuture =
    CompletableFuture.supplyAsync(
        () -> orderService.getOrders(),
        customExecutor
    ).orTimeout(2, TimeUnit.SECONDS);
```

Production scenario:

Suppose the API gateway allows 5 seconds for a request.

The application calls three downstream services.

I don't independently give every service a 5-second timeout. Instead, I allocate an overall deadline and pass the remaining time to each downstream operation.

This prevents requests from continuing unnecessarily after the client has already timed out.

## 9. How do you handle exceptions when using CompletableFuture.allOf()?

Interview answer:

`allOf()` completes exceptionally if one or more supplied futures complete exceptionally.

I handle individual futures separately when partial results are acceptable.

Example:

java

```java
CompletableFuture<String> f1 =
    CompletableFuture.supplyAsync(
        () -> "User Data"
    );

CompletableFuture<String> f2 =
    CompletableFuture.supplyAsync(
        () -> {
            throw new RuntimeException("Order API failed");
        }
    ).exceptionally(ex -> "Orders unavailable");

CompletableFuture<String> f3 =
    CompletableFuture.supplyAsync(
        () -> "Payment Data"
    );

CompletableFuture<Void> all =
    CompletableFuture.allOf(f1, f2, f3);

CompletableFuture<List<String>> result =
    all.thenApply(v -> Arrays.asList(
        f1.join(),
        f2.join(),
        f3.join()
    ));
```

Output:

text

```text
[User Data, Orders unavailable, Payment Data]
```

Production scenario:

For a dashboard, I want to display available information even if one downstream service fails.

I use individual fallbacks so that one failed future doesn't unnecessarily fail the complete aggregation.

## 10. How do you implement retry logic with CompletableFuture?

Interview answer:

I implement retry with controlled attempts, exponential backoff, and retryable exception classification.

Example:

java

```java
public CompletableFuture<String> callWithRetry(
        int attempt) {

    return CompletableFuture.supplyAsync(
        () -> paymentService.callApi(),
        customExecutor
    ).exceptionallyCompose(ex -> {

        if (attempt >= 3) {
            return CompletableFuture.failedFuture(ex);
        }

        long delay = 1000L * (1L << attempt);

        return CompletableFuture
            .runAsync(
                () -> {},
                CompletableFuture.delayedExecutor(
                    delay,
                    TimeUnit.MILLISECONDS
                )
            )
            .thenCompose(v -> callWithRetry(attempt + 1));
    });
}
```

Production scenario:

Suppose an external service occasionally returns a temporary error.

I retry transient failures using exponential backoff rather than immediately retrying every failure.

Important:

- Retry only transient failures.
- Set a maximum retry count.
- Avoid retrying non-idempotent operations blindly.
- Use jitter to prevent synchronized retry spikes.
- Consider circuit breakers and an overall request deadline.

## 11. How do you monitor CompletableFuture performance in production?

Interview answer:

I monitor both application-level and executor-level metrics.

Important metrics include:

- Active thread count.
- Pool size.
- Queue size.
- Rejected task count.
- Task execution duration.
- Downstream API latency.
- Timeout count.
- Exception count.
- Retry count.

Example:

java

```java
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        10,
        20,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100)
    );

System.out.println(
    "Active Threads: " + executor.getActiveCount()
);

System.out.println(
    "Queue Size: " + executor.getQueue().size()
);

System.out.println(
    "Completed Tasks: " + executor.getCompletedTaskCount()
);
```

Production scenario:

Suppose API latency suddenly increases.

I check whether:

- The executor queue is growing.
- All worker threads are busy.
- Downstream services are responding slowly.
- Rejections and timeouts are increasing.

I use Micrometer and Prometheus/Grafana for production monitoring.

## 12. How do you prevent memory leaks when using CompletableFuture?

Interview answer:

I avoid retaining completed futures unnecessarily and ensure that long-running asynchronous operations have appropriate timeouts and lifecycle management.

Common causes include:

- Unbounded task queues.
- Long-running incomplete futures.
- Keeping futures in static collections.
- Retaining large objects in callback closures.
- Never removing completed entries from caches.

Example:

java

```java
ConcurrentHashMap<String,
    CompletableFuture<String>> futures =
    new ConcurrentHashMap<>();

CompletableFuture<String> future =
    CompletableFuture.supplyAsync(
        () -> service.getData(),
        customExecutor
    );

futures.put("request-1", future);

future.whenComplete((result, ex) ->
    futures.remove("request-1", future)
);
```

Production scenario:

Suppose an application processes thousands of asynchronous requests per minute.

If completed futures remain in a map indefinitely, memory consumption can continuously increase.

I use appropriate cleanup mechanisms, bounded collections, and monitoring to avoid memory retention.

## Important senior-level interview revision

These are the concepts I would prioritize when preparing for a senior Java developer interview.

| Priority | Concept | What interviewer evaluates |
| --- | --- | --- |
| High | ThreadPoolExecutor | Thread management and backpressure |
| High | CompletableFuture | Asynchronous programming |
| High | allOf / anyOf | Parallel execution |
| High | Circuit breaker | Fault tolerance |
| High | Retry with backoff | Resilience |
| High | Timeout propagation | Distributed systems |
| High | Exception handling | Failure management |
| Medium | Cancellation | Task lifecycle |
| Medium | Request deduplication | Concurrent access |
| Medium | Monitoring | Production troubleshooting |
| Medium | Memory management | Resource management |

## 5 questions that can distinguish a senior Java developer

1. What happens if 1,000 CompletableFuture tasks are submitted to an executor with 10 threads and a queue capacity of 100?
2. Does `orTimeout()` actually stop the underlying HTTP request?
3. What happens if one future fails inside `CompletableFuture.allOf()`?
4. Why should we avoid using `ForkJoinPool.commonPool()` for blocking database operations?
5. How would you design a resilient API aggregator that calls five downstream microservices in parallel?

My recommendation: Pay particular attention to questions 1, 2, and 5. Interviewers often use these to distinguish someone who knows CompletableFuture syntax from someone who understands production concurrency, resource isolation, and distributed-system failure handling.

---
Your guide is a strong foundation. It covers the main CompletableFuture concepts from Java 8 through Java 9 timeout features.

The content stops in section 13 (`orTimeout()`). I'll continue from there and add the advanced concepts that make the guide useful for senior Java and Spring Boot interviews.

# Java CompletableFuture – In-Depth Guide (Continued)

## 13. Timeout handling

Java 9 introduced two useful timeout methods.

### A. orTimeout()

Completes the future exceptionally if it does not complete within the specified duration.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        sleep(5000);
        return "Payment Successful";
    });

future.orTimeout(3, TimeUnit.SECONDS);

try {
    System.out.println(future.join());
} catch (CompletionException ex) {
    System.out.println("Request timed out");
}
```

The future completes exceptionally after the timeout if the original computation has not completed.

### B. completeOnTimeout()

Provides a default result if the future does not complete within the specified duration.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        sleep(5000);
        return "Payment Successful";
    });

future.completeOnTimeout(
    "Default Response",
    3,
    TimeUnit.SECONDS
);

System.out.println(future.join());
```

Possible output:

text

```text
Default Response
```

### Difference

| orTimeout() | completeOnTimeout() |
| --- | --- |
| Completes exceptionally | Completes normally |
| Timeout produces an exception | Timeout produces fallback value |
| Useful for timeout failure handling | Useful for default responses |

Important: Neither method guarantees cancellation of the underlying HTTP request or interruption of the executing task. Configure timeouts and cancellation at the HTTP client level as well.

## 14. What is exceptionallyCompose()?

`exceptionallyCompose()` was introduced in Java 12.

It allows you to recover from an exception by returning another CompletableFuture.

Example:

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Service failed");
    }).exceptionallyCompose(ex ->
        CompletableFuture.supplyAsync(() ->
            "Fallback Service Response"
        )
    );

System.out.println(future.join());
```

Output:

text

```text
Fallback Service Response
```

When to use it:

Suppose your primary payment service fails.

You want to call a fallback service asynchronously rather than simply returning a static fallback value.

Difference:

- `exceptionally()` returns a fallback value.
- `exceptionallyCompose()` returns another asynchronous operation.

## 15. What is complete() in CompletableFuture?

`complete()` allows us to manually complete a CompletableFuture with a value.

Example:

java

```java
CompletableFuture<String> future =
    new CompletableFuture<>();

future.complete("SUCCESS");

System.out.println(future.join());
```

Output:

text

```text
SUCCESS
```

What happens if we call complete() multiple times?

Only the first successful completion wins.

java

```java
CompletableFuture<String> future =
    new CompletableFuture<>();

future.complete("FIRST");

future.complete("SECOND");

System.out.println(future.join());
```

Output:

text

```text
FIRST
```

Other useful methods:

- `completeExceptionally()` – Manually completes with an exception.
- `isDone()` – Checks whether the future has completed.
- `isCompletedExceptionally()` – Checks exceptional completion.
- `isCancelled()` – Checks cancellation.
- `getNow()` – Returns an already available result or a supplied default.
- `obtrudeValue()` – Forces a value to be observed by subsequent retrievals, even if the future was already completed.

## 16. What is the difference between supplyAsync() and runAsync()?

---
# Custom Thread Pools in Java CompletableFuture

A custom thread pool allows us to control which threads execute asynchronous tasks, how many threads are available, and how tasks are queued.

When working with `CompletableFuture`, custom thread pools are important because they give us better control over concurrency and resource utilization.

Let's understand this step by step.

## 1. Why do we need a custom thread pool?

Consider this code:

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            System.out.println(Thread.currentThread().getName());
            return "User data";
        });
```

When we don't specify an executor, `supplyAsync()` uses the ForkJoinPool.commonPool() by default.

This means:

- Java manages the threads.
- Multiple asynchronous tasks may share the same common pool.
- We have limited control over thread-pool configuration.
- Blocking operations can occupy common-pool threads and affect other tasks.

For example, suppose your Spring Boot application calls:

- User Service API
- Order Service API
- Payment Service API
- Inventory Service API

If all these operations use the common pool, they share its worker threads.

A custom thread pool lets you isolate and configure these workloads.

## 2. How to create a custom thread pool

Java provides `ExecutorService` for managing threads.

java

```java
ExecutorService executor =
        Executors.newFixedThreadPool(5);
```

This creates a thread pool with 5 worker threads.

Now pass this executor to `CompletableFuture`.

java

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args) {

        ExecutorService executor =
                Executors.newFixedThreadPool(5);

        CompletableFuture<String> future =
                CompletableFuture.supplyAsync(() -> {

                    System.out.println(
                            Thread.currentThread().getName());

                    return "User data";

                }, executor);

        System.out.println(future.join());

        executor.shutdown();
    }
}
```

Possible output:

text

```text
pool-1-thread-1
User data
```

Notice this:

java

```java
supplyAsync(() -> {
    return "User data";
}, executor);
```

The second argument tells CompletableFuture to execute the task using our custom thread pool instead of the common ForkJoinPool.

## 3. How does a custom thread pool work?

Suppose we configure:

java

```java
ExecutorService executor =
        Executors.newFixedThreadPool(3);
```

We submit 6 tasks.

Thread pool visualization

Task submission

Task 1

Task 2

Task 3

Task 4

Task 5

Task 6

Custom Thread Pool (3 threads)

Thread 1

Worker

Thread 2

Worker

Thread 3

Worker

Three tasks can execute simultaneously. Remaining tasks wait in the queue until a worker becomes available.

For example:

- Thread 1 executes Task 1.
- Thread 2 executes Task 2.
- Thread 3 executes Task 3.
- Tasks 4, 5 and 6 wait until a thread becomes available.

## 4. Different types of thread pools

Java provides several ways to create thread pools.

| Method | Purpose |
| --- | --- |
| `newFixedThreadPool(n)` | Fixed number of worker threads |
| `newCachedThreadPool()` | Creates/reuses threads dynamically |
| `newSingleThreadExecutor()` | Executes tasks sequentially |
| `newScheduledThreadPool(n)` | Executes scheduled tasks |

For production applications, avoid blindly choosing these factory methods. For example, `newFixedThreadPool()` uses an unbounded queue, which can cause memory problems under sustained overload.

For more control, use `ThreadPoolExecutor`.

## 5. ThreadPoolExecutor – Important for production

Instead of using `Executors.newFixedThreadPool()`, we can explicitly configure:

- Core pool size
- Maximum pool size
- Queue capacity
- Thread factory
- Rejection policy

Example:

java

```java
ThreadPoolExecutor executor =
        new ThreadPoolExecutor(
                5,                      // Core threads
                10,                     // Maximum threads
                60,                     // Keep-alive time
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(100)
        );
```

Let's understand the configuration:

| Configuration | Meaning |
| --- | --- |
| Core pool size = 5 | Normally keeps 5 worker threads |
| Maximum pool size = 10 | Can grow to 10 threads |
| Keep-alive = 60 seconds | Extra idle threads can be removed after 60 seconds |
| Queue capacity = 100 | Holds up to 100 waiting tasks |

Important: With this configuration, the executor normally starts 5 threads, queues tasks next, and creates additional threads up to 10 if the queue becomes full. Further submissions are rejected unless a different rejection policy is configured.

## 6. Custom thread pool in Spring Boot

This is particularly useful in microservices.

Let's create a dedicated thread pool using Spring Boot configuration.

Step 1: Create AsyncConfig

java

```java
@Configuration
public class AsyncConfig {

    @Bean(name = "customExecutor")
    public Executor customExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);

        executor.setThreadNamePrefix("custom-async-");

        executor.setWaitForTasksToCompleteOnShutdown(true);

        executor.initialize();

        return executor;
    }
}
```

Step 2: Inject the executor into your service

java

```java
@Service
public class UserService {

    private final Executor customExecutor;

    public UserService(
            @Qualifier("customExecutor")
            Executor customExecutor) {

        this.customExecutor = customExecutor;
    }

    public CompletableFuture<String> getUser() {

        return CompletableFuture.supplyAsync(() -> {

            System.out.println(
                    Thread.currentThread().getName());

            return "User fetched successfully";

        }, customExecutor);
    }
}
```

Possible output:

text

```text
custom-async-1
User fetched successfully
```

Now your CompletableFuture uses the dedicated Spring-managed thread pool.

## 7. Multiple custom thread pools

Suppose your microservice has two types of workloads:

- Database operations.
- External API calls.

You can create separate thread pools.

java

```java
@Configuration
public class AsyncConfig {

    @Bean("databaseExecutor")
    public Executor databaseExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(50);
        executor.setThreadNamePrefix("db-");

        return executor;
    }

    @Bean("apiExecutor")
    public Executor apiExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("api-");

        return executor;
    }
}
```

Usage:

java

```java
CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(
                () -> fetchUserFromDatabase(),
                databaseExecutor
        );

CompletableFuture<Order> orderFuture =
        CompletableFuture.supplyAsync(
                () -> fetchOrderFromApi(),
                apiExecutor
        );
```

Now database and API tasks use different thread pools.

Microservice thread-pool architecture

Spring Boot Service

Database Executor

db-threadsDatabase queries

Repository operations

API Executor

api-threadsREST API calls

External service calls

This approach provides workload isolation. However, pool sizes should be selected based on workload, downstream capacity, connection-pool limits and application load.

## 8. Important interview questions

Q1. Why do we need a custom thread pool in CompletableFuture?

To control thread creation, pool size, task queuing and isolate different workloads.

Q2. What happens if we don't pass an executor to supplyAsync()?

It uses `ForkJoinPool.commonPool()` by default.

Q3. Can multiple CompletableFutures share the same executor?

Yes. Multiple CompletableFutures can use the same Executor instance.

Q4. What happens if all threads are busy?

New tasks wait in the queue if capacity is available. Otherwise, the configured rejection policy is applied.

Q5. What is the difference between execute() and submit()?

- `execute()` accepts a Runnable and doesn't return a Future.
- `submit()` accepts a Runnable or Callable and returns a Future.

Q6. Should we create a new thread pool for every API request?

No. Usually, create a managed thread pool and reuse it across requests. Creating pools repeatedly introduces unnecessary resource overhead.

## 9. Test your understanding

1. What happens when you call supplyAsync() without passing an executor?

Uses common ForkJoinPool by default

Always creates a new thread

Uses the main thread

2. What happens when all worker threads are busy but queue capacity is available?

Task is rejected

Task waits in the queue

Application terminates

3. Why create separate database and API thread pools?

To increase database size

To isolate different workloads

To eliminate exceptions

Check answers

Next important concept: Understanding how `thenApply()` vs `thenApplyAsync()` works with custom thread pools. This is especially important for understanding which thread executes each stage of a CompletableFuture chain.

---
You want the missing content before Section 13 (Timeout Handling), continuing from your original Section 13, which was cut off at:

java

```java
CompletableFuture<String> future =
    CompletableFuture.supply
```

Here is the completed Section 13 introduction and timeout handling in the same format.

## 13. Timeout handling

Sometimes an asynchronous operation takes too long to complete.

For example, imagine your Spring Boot application calls an external payment service.

- Payment service normally responds in 2 seconds.
- Sometimes it takes 10 seconds.
- Your application should not wait indefinitely.

Java 9 introduced two useful timeout methods in `CompletableFuture`.

### A. orTimeout()

Completes the future exceptionally if it does not complete within the specified time.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {

        sleep(5000);

        return "Payment SUCCESS";
    });

future.orTimeout(2, TimeUnit.SECONDS);

try {
    System.out.println(future.join());
} catch (CompletionException ex) {
    System.out.println("Payment request timed out");
}
```

Possible output:

text

```text
Payment request timed out
```

Explanation:

- The asynchronous operation takes 5 seconds.
- The configured timeout is 2 seconds.
- The future completes exceptionally after the timeout.
- The original computation is not necessarily stopped.

### B. completeOnTimeout()

Instead of throwing a timeout exception, this method returns a default value when the timeout expires.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {

        sleep(5000);

        return "Payment SUCCESS";
    });

future.completeOnTimeout(
    "DEFAULT PAYMENT STATUS",
    2,
    TimeUnit.SECONDS
);

System.out.println(future.join());
```

Output:

text

```text
DEFAULT PAYMENT STATUS
```

### Difference between orTimeout() and completeOnTimeout()

| orTimeout() | completeOnTimeout() |
| --- | --- |
| Completes exceptionally | Completes normally |
| Throws TimeoutException | Returns fallback value |
| Useful for timeout failures | Useful for fallback responses |
| Java 9+ | Java 9+ |

Important points:

1. Both methods return the same `CompletableFuture` instance.
2. Both methods modify the future on which they are invoked.
3. Timeout does not guarantee interruption of the underlying task.
4. Use appropriate timeouts for external API calls, database operations, and microservice communication.

### C. Complete timeout example with exception handling

You can combine timeout handling with `exceptionally()`.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {

        sleep(5000);

        return "Payment SUCCESS";
    })
    .orTimeout(2, TimeUnit.SECONDS)
    .exceptionally(ex -> {

        System.out.println("Error: " + ex.getMessage());

        return "PAYMENT SERVICE UNAVAILABLE";
    });

System.out.println(future.join());
```

Possible output:

text

```text
Error: java.util.concurrent.TimeoutException
PAYMENT SERVICE UNAVAILABLE
```

### Practical use case in Spring Boot

java

```java
public CompletableFuture<String> getPaymentStatus() {

    return CompletableFuture.supplyAsync(
        () -> paymentClient.getPaymentStatus(),
        paymentExecutor
    )
    .orTimeout(3, TimeUnit.SECONDS)
    .exceptionally(ex -> "PAYMENT SERVICE TIMEOUT");
}
```

This ensures that the returned future does not remain pending indefinitely due to a slow response.

Next section:

## 14\. complete() and completeExceptionally()

These methods allow you to manually complete a `CompletableFuture`, instead of waiting for its asynchronous computation to finish.

---
