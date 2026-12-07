I’ll organize the content into a structured Markdown document (`CompletableFuture_Java_Interview_Guide.md`), preserving the important concepts, Java code examples, Spring Boot microservices implementation, real-time scenarios, interview questions, and quick revision cheat sheet.

I'll also clean up formatting and correct a few technical nuances so the document is useful for interview preparation and practical development.

Below is the Markdown-ready document. You can copy it into a file named `CompletableFuture_Java_Interview_Guide.md` and open it in VS Code, IntelliJ IDEA, GitHub, or any Markdown editor.

Writing

# CompletableFuture in Java – Complete Interview Guide

**In-Depth Explanation | Java 8+ | Spring Boot | Microservices | Real-Time Scenarios**

---

## Table of Contents

1. What is CompletableFuture?
2. Future vs CompletableFuture
3. Important CompletableFuture Methods
4. runAsync() vs supplyAsync()
5. thenApply(), thenAccept(), thenRun()
6. thenApply() vs thenApplyAsync()
7. thenCompose() vs thenCombine()
8. allOf() vs anyOf()
9. Exception Handling
10. Timeout and Fallback
11. Custom Thread Pool Configuration
12. Real-Time Microservices Implementation
13. Internal Working and Thread Execution
14. Common Developer Mistakes
15. CompletableFuture Interview Questions
16. Advanced Interview Questions
17. CompletableFuture vs Parallel Stream vs ExecutorService
18. Coding Practice Questions
19. Quick Revision Cheat Sheet

---

# 1\. What is CompletableFuture?

`CompletableFuture` is a Java class introduced in Java 8 under the `java.util.concurrent` package.

It represents the result of an asynchronous computation that may not have completed yet.

In simple words:

CompletableFuture allows us to execute tasks asynchronously, without blocking the current thread, and perform additional operations when results become available.

### Real-Time Scenario: E-commerce Application

Suppose a user opens an order details page.

We need information from three microservices:

- User Service – Get user details.
- Order Service – Get order details.
- Payment Service – Get payment details.

**Sequential execution**

text

```text
Start Request
     |
User Service       2 seconds
     |
Order Service      3 seconds
     |
Payment Service    2 seconds
     |
Response           7 seconds
```

**Parallel execution**

text

```text
Start Request
     |
     +---- User Service       2 seconds
     |
     +---- Order Service      3 seconds
     |
     +---- Payment Service    2 seconds
                    |
              Combine Results
                    |
                 Response
```

Total time is approximately 3 seconds, assuming independent calls and sufficient execution capacity.

**Interview answer:**

CompletableFuture helps execute independent operations concurrently and combine their results without blocking a thread while waiting for each individual operation.

---

# 2\. Future vs CompletableFuture

| Future | CompletableFuture |
| --- | --- |
| Introduced in Java 5 | Introduced in Java 8 |
| Represents a pending result | Represents a pending result |
| `get()` blocks until the result is available | Supports non-blocking continuations |
| No built-in chaining API | Supports chaining |
| Limited exception handling | Supports exception-handling methods |
| Difficult to combine multiple futures | Supports combining futures |
| Cannot manually complete its result | Can be manually completed |

### Example: Future

java

```java
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<String> future = executor.submit(() -> {
    Thread.sleep(2000);
    return "Hello Java";
});

System.out.println("Main thread continues");

String result = future.get();

System.out.println(result);

executor.shutdown();
```

`future.get()` blocks until the result is available.

### Example: CompletableFuture

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Hello Java");

future.thenAccept(System.out::println);

System.out.println("Main thread continues");
```

The continuation can execute when the result becomes available without requiring an explicit `get()` call.

**Interview answer:**

Future provides a mechanism to retrieve an asynchronous result, whereas CompletableFuture provides asynchronous execution, chaining, composition, combination, and exception handling.

---

# 3\. Important CompletableFuture Methods

| Method | Purpose |
| --- | --- |
| `runAsync()` | Executes a task without returning a result |
| `supplyAsync()` | Executes a task and returns a result |
| `thenApply()` | Transforms the result |
| `thenAccept()` | Consumes the result |
| `thenRun()` | Executes the next task without receiving the result |
| `thenCompose()` | Chains dependent asynchronous tasks |
| `thenCombine()` | Combines two independent futures |
| `allOf()` | Waits for all supplied futures |
| `anyOf()` | Completes when any supplied future completes |
| `exceptionally()` | Provides a fallback for an exception |
| `handle()` | Handles both success and failure |
| `whenComplete()` | Observes completion and failure |
| `orTimeout()` | Completes exceptionally after timeout |
| `completeOnTimeout()` | Provides a fallback after timeout |

---

# 4\. runAsync() vs supplyAsync()

## 4.1 runAsync()

Used when we want to execute an asynchronous task without returning a business result.

java

```java
CompletableFuture<Void> future =
        CompletableFuture.runAsync(() -> {
            System.out.println("Sending email...");
        });

future.join();
```

Real-time use cases:

- Send emails.
- Generate audit logs.
- Send notifications.
- Perform background cleanup.

## 4.2 supplyAsync()

Used when we want to execute an asynchronous task and return a result.

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            return "User Details";
        });

String result = future.join();

System.out.println(result);
```

### Difference

| runAsync() | supplyAsync() |
| --- | --- |
| Uses Runnable | Uses Supplier |
| Does not return a business result | Returns a business result |
| Returns `CompletableFuture<Void>` | Returns `CompletableFuture<T>` |

Remember:

- runAsync = Execute without result.
- supplyAsync = Execute and return result.

---

# 5\. thenApply(), thenAccept(), thenRun()

## 5.1 thenApply()

Transforms the result of a CompletableFuture.

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "rahul");

CompletableFuture<String> result =
        future.thenApply(name -> name.toUpperCase());

System.out.println(result.join());
```

Output:

text

```text
RAHUL
```

Real-time example:

java

```java
CompletableFuture<Integer> future =
        CompletableFuture.supplyAsync(() -> 100);

CompletableFuture<Integer> result =
        future.thenApply(amount -> amount + 18);

System.out.println(result.join());
```

## 5.2 thenAccept()

Consumes the result but does not return another business result.

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Order Created");

future.thenAccept(result -> {
    System.out.println(result);
});
```

## 5.3 thenRun()

Executes the next operation without receiving the previous result.

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Order Created");

future.thenRun(() -> {
    System.out.println("Process completed");
});
```

### Comparison

| Method | Receives input? | Returns business result? |
| --- | --- | --- |
| thenApply() | Yes | Yes |
| thenAccept() | Yes | No |
| thenRun() | No | No |

Remember:

- thenApply = Transform.
- thenAccept = Consume.
- thenRun = Execute next action.

---

# 6\. thenApply() vs thenApplyAsync()

This is a frequently asked interview question.

Both methods transform a result, but their execution behavior differs.

## thenApply()

The continuation may execute on the thread completing the previous future or another thread calling a completion method.

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            System.out.println(
                "First: " + Thread.currentThread().getName()
            );

            return "Hello";
        });

CompletableFuture<String> result =
        future.thenApply(value -> {

            System.out.println(
                "Second: " + Thread.currentThread().getName()
            );

            return value + " Java";
        });
```

## thenApplyAsync()

Schedules the continuation asynchronously using an executor.

java

```java
CompletableFuture<String> result =
        future.thenApplyAsync(value -> {

            System.out.println(
                "Second: " + Thread.currentThread().getName()
            );

            return value + " Java";
        });
```

### Comparison

| thenApply() | thenApplyAsync() |
| --- | --- |
| No asynchronous scheduling guarantee | Schedules an asynchronous continuation |
| May execute on completing thread | Uses an executor |
| Useful for lightweight transformations | Useful for separately scheduled processing |
| Does not guarantee another thread | Does not guarantee creation of a new thread |

Important:

`thenApplyAsync()` without an explicit executor normally uses `ForkJoinPool.commonPool()`.

You can also provide a custom executor:

java

```java
future.thenApplyAsync(
        value -> value.toUpperCase(),
        customExecutor
);
```

---

# 7\. thenCompose() vs thenCombine()

## 7.1 thenCompose()

Use thenCompose() when the next asynchronous operation depends on the result of the previous operation.

### Real-Time Scenario: User and Order Service

First, fetch the user. Then use the user ID to fetch their orders.

java

```java
CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(() -> getUser());

CompletableFuture<List<Order>> orderFuture =
        userFuture.thenCompose(user ->
            CompletableFuture.supplyAsync(
                () -> getOrders(user.getId())
            )
        );
```

Without thenCompose():

java

```java
CompletableFuture<CompletableFuture<List<Order>>> result =
        userFuture.thenApply(user ->
            CompletableFuture.supplyAsync(
                () -> getOrders(user.getId())
            )
        );
```

With thenCompose():

java

```java
CompletableFuture<List<Order>> result =
        userFuture.thenCompose(user ->
            CompletableFuture.supplyAsync(
                () -> getOrders(user.getId())
            )
        );
```

thenCompose() flattens nested CompletableFuture results.

Remember:

thenCompose() = Similar to flatMap.

## 7.2 thenCombine()

Use thenCombine() when two independent asynchronous operations need to run concurrently and their results must be combined.

### Real-Time Scenario: Product and Inventory

java

```java
CompletableFuture<Product> productFuture =
        CompletableFuture.supplyAsync(
            () -> getProduct(101)
        );

CompletableFuture<Inventory> inventoryFuture =
        CompletableFuture.supplyAsync(
            () -> getInventory(101)
        );

CompletableFuture<String> result =
        productFuture.thenCombine(
            inventoryFuture,
            (product, inventory) ->
                product.getName()
                + " - Stock: "
                + inventory.getQuantity()
        );
```

The combining function executes after both futures complete successfully.

### Comparison

| thenCompose() | thenCombine() |
| --- | --- |
| Chains dependent operations | Combines independent operations |
| Second task depends on first result | Both tasks can run independently |
| Similar to flatMap | Combines two results |
| Takes a function returning CompletionStage | Takes another CompletionStage and BiFunction |

Interview trick:

- User ID → Fetch orders = thenCompose().
- Product details + Inventory details = thenCombine().

---

# 8\. allOf() vs anyOf()

## 8.1 allOf()

allOf() waits for all supplied CompletableFuture instances to complete.

java

```java
CompletableFuture<String> f1 =
        CompletableFuture.supplyAsync(() -> "User");

CompletableFuture<String> f2 =
        CompletableFuture.supplyAsync(() -> "Order");

CompletableFuture<String> f3 =
        CompletableFuture.supplyAsync(() -> "Payment");

CompletableFuture<Void> all =
        CompletableFuture.allOf(f1, f2, f3);

all.join();

System.out.println(f1.join());
System.out.println(f2.join());
System.out.println(f3.join());
```

Output:

text

```text
User
Order
Payment
```

Important interview point:

allOf() returns `CompletableFuture<Void>`, not a collection of results.

You must retrieve individual results separately.

## 8.2 anyOf()

anyOf() completes when any one of the supplied futures completes.

java

```java
CompletableFuture<String> f1 =
        CompletableFuture.supplyAsync(() -> {
            sleep(3000);
            return "Service 1";
        });

CompletableFuture<String> f2 =
        CompletableFuture.supplyAsync(() -> {
            sleep(1000);
            return "Service 2";
        });

CompletableFuture<Object> result =
        CompletableFuture.anyOf(f1, f2);

System.out.println(result.join());
```

Expected output:

text

```text
Service 2
```

Important:

anyOf() completes with the first completed future, whether it completes successfully or exceptionally.

It does not necessarily return the first successful response.

---

# 9\. Exception Handling in CompletableFuture

Exception handling is important in microservices because downstream services can fail.

## 9.1 exceptionally()

Used to handle an exception and provide a fallback result.

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            throw new RuntimeException("Service failed");
        });

CompletableFuture<String> result =
        future.exceptionally(ex -> {

            System.out.println(ex.getMessage());

            return "Default Response";
        });

System.out.println(result.join());
```

Output:

text

```text
Service failed
Default Response
```

## 9.2 handle()

handle() executes whether the previous future completes successfully or exceptionally.

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {

            throw new RuntimeException("Database error");
        });

CompletableFuture<String> result =
        future.handle((response, exception) -> {

            if (exception != null) {
                return "Fallback Data";
            }

            return response;
        });

System.out.println(result.join());
```

## 9.3 whenComplete()

Used mainly for logging, monitoring, and observing completion.

java

```java
future.whenComplete((result, exception) -> {

    if (exception != null) {
        System.out.println(
            "Error: " + exception.getMessage()
        );
    } else {
        System.out.println(
            "Success: " + result
        );
    }
});
```

Unlike handle(), whenComplete() is intended to observe the result without transforming it.

### Comparison

| Method | Success handling | Exception handling | Can transform result? |
| --- | --- | --- | --- |
| exceptionally() | No | Yes | Provides fallback |
| handle() | Yes | Yes | Yes |
| whenComplete() | Yes | Yes | No, intended for observation |

Remember:

- exceptionally() = Fallback.
- handle() = Transform success or failure.
- whenComplete() = Logging and monitoring.

---

# 10\. Timeout and Fallback

Timeout handling is essential in real-world microservices.

Suppose the Payment Service takes too long to respond.

## 10.1 completeOnTimeout()

Returns a fallback value when the configured timeout expires.

java

```java
CompletableFuture<Payment> paymentFuture =
        CompletableFuture.supplyAsync(
            () -> externalService.getPayment(101L)
        ).completeOnTimeout(
            new Payment(101L, "PENDING", 0),
            2,
            TimeUnit.SECONDS
        );
```

## 10.2 orTimeout()

Completes the future exceptionally when the timeout expires.

java

```java
CompletableFuture<Payment> paymentFuture =
        CompletableFuture.supplyAsync(
            () -> externalService.getPayment(101L)
        ).orTimeout(
            2,
            TimeUnit.SECONDS
        );
```

### Comparison

| completeOnTimeout() | orTimeout() |
| --- | --- |
| Returns fallback value | Completes exceptionally |
| Completes normally with fallback | Completes with timeout exception |
| Useful for optional data | Useful when timeout means failure |

Both methods were introduced in Java 9.

Important real-world considerations:

- Product recommendations fail → Return empty recommendations.
- User profile fails → Possibly fail the entire request.
- Payment status times out → Return pending only if business rules permit it.
- Never return a fake successful payment response.

A timeout on a CompletableFuture does not necessarily stop the underlying HTTP request or interrupt its executing thread. Configure appropriate HTTP client connection and response timeouts as well.

---

# 11\. Custom Thread Pool Configuration

By default, asynchronous CompletableFuture methods generally use:

java

```java
ForkJoinPool.commonPool()
```

For blocking HTTP calls in Spring Boot applications, a dedicated executor can provide better workload isolation and resource control.

### Spring Boot Configuration

java

```java
@Configuration
public class AsyncConfig {

    @Bean(name = "apiExecutor")
    public Executor apiExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(30);
        executor.setQueueCapacity(100);

        executor.setThreadNamePrefix("api-worker-");

        executor.setRejectedExecutionHandler(
            new ThreadPoolExecutor.CallerRunsPolicy()
        );

        executor.initialize();

        return executor;
    }
}
```

### Why use a custom thread pool?

- Controls the number of concurrent tasks.
- Prevents uncontrolled thread creation.
- Helps isolate workloads.
- Allows resource management.
- Improves monitoring and debugging.

These numbers are illustrative. Production configuration should be based on request volume, downstream capacity, latency, and load testing.

### Using the Custom Executor

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
            () -> fetchDataFromApi(),
            apiExecutor
        );
```

---

# 12\. Real-Time Microservices Implementation

## Requirement

Build an Order Details API.

When a user requests order details, we need data from three independent microservices:

1. User Service.
2. Product Service.
3. Payment Service.

We need to combine their responses into one API response.

### Architecture

text

```text
                 OrderController
                       |
                       v
                  OrderService
                       |
             CompletableFuture
                       |
          +------------+------------+
          |            |            |
          v            v            v
      User API     Product API   Payment API
          |            |            |
          +------------+------------+
                       |
                 Combine Results
                       |
                       v
                OrderResponse
```

## Step 1: Create DTO Classes

Java 17+ record examples:

java

```java
public record UserDto(
        Long id,
        String name,
        String email
) {}

public record ProductDto(
        Long id,
        String name,
        double price
) {}

public record PaymentDto(
        Long orderId,
        String status,
        double amount
) {}

public record OrderResponse(
        Long orderId,
        UserDto user,
        ProductDto product,
        PaymentDto payment
) {}
```

## Step 2: Create ExternalService

For demonstration, we simulate microservice calls using Thread.sleep().

In a real application, replace these methods with HTTP client calls.

java

```java
@Service
public class ExternalService {

    public UserDto getUser(Long userId) {

        sleep(2000);

        return new UserDto(
            userId,
            "Rahul",
            "rahul@gmail.com"
        );
    }

    public ProductDto getProduct(Long productId) {

        sleep(3000);

        return new ProductDto(
            productId,
            "Laptop",
            75000
        );
    }

    public PaymentDto getPayment(Long orderId) {

        sleep(2000);

        return new PaymentDto(
            orderId,
            "SUCCESS",
            75000
        );
    }

    private void sleep(long millis) {

        try {
            Thread.sleep(millis);

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

            throw new IllegalStateException(
                "Operation interrupted", e
            );
        }
    }
}
```

## Step 3: Implement OrderService

This is the most important part.

java

```java
@Service
public class OrderService {

    private final ExternalService externalService;
    private final Executor apiExecutor;

    public OrderService(
            ExternalService externalService,
            @Qualifier("apiExecutor") Executor apiExecutor) {

        this.externalService = externalService;
        this.apiExecutor = apiExecutor;
    }

    public CompletableFuture<OrderResponse>
            getOrderDetails(Long orderId) {

        CompletableFuture<UserDto> userFuture =
            CompletableFuture.supplyAsync(
                () -> externalService.getUser(1L),
                apiExecutor
            );

        CompletableFuture<ProductDto> productFuture =
            CompletableFuture.supplyAsync(
                () -> externalService.getProduct(101L),
                apiExecutor
            );

        CompletableFuture<PaymentDto> paymentFuture =
            CompletableFuture.supplyAsync(
                () -> externalService.getPayment(orderId),
                apiExecutor
            );

        return CompletableFuture.allOf(
                userFuture,
                productFuture,
                paymentFuture
            ).thenApply(ignored -> {

                UserDto user = userFuture.join();

                ProductDto product = productFuture.join();

                PaymentDto payment = paymentFuture.join();

                return new OrderResponse(
                    orderId,
                    user,
                    product,
                    payment
                );
            });
    }
}
```

## Step 4: Create Controller

java

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/{orderId}")
    public CompletableFuture<OrderResponse> getOrder(
            @PathVariable Long orderId) {

        return orderService.getOrderDetails(orderId);
    }
}
```

Spring MVC supports returning CompletableFuture from controller methods.

The servlet request can be processed asynchronously, allowing the original request thread to be released while the computation is pending.

## Step 5: Expected Response

json

```json
{
  "orderId": 101,
  "user": {
    "id": 1,
    "name": "Rahul",
    "email": "rahul@gmail.com"
  },
  "product": {
    "id": 101,
    "name": "Laptop",
    "price": 75000
  },
  "payment": {
    "orderId": 101,
    "status": "SUCCESS",
    "amount": 75000
  }
}
```

### Performance Comparison

| Approach | User | Product | Payment | Total |
| --- | --- | --- | --- | --- |
| Sequential | 2 sec | 3 sec | 2 sec | 7 sec |
| Parallel | 2 sec | 3 sec | 2 sec | \~3 sec |

The parallel approach reduces waiting time because all three independent calls execute concurrently.

### Interview Explanation

"We use CompletableFuture to execute independent microservice calls concurrently. Once all calls complete, we combine their responses using allOf() and thenApply(). This reduces overall response latency compared with sequential execution."

---

# 13\. Real-Time Exception Handling in Microservices

Suppose the Product Service is unavailable.

We can provide fallback data using exceptionally().

java

```java
CompletableFuture<ProductDto> productFuture =
    CompletableFuture.supplyAsync(
        () -> externalService.getProduct(101L),
        apiExecutor
    ).exceptionally(ex -> {

        return new ProductDto(
            101L,
            "Product Unavailable",
            0
        );
    });
```

Now a failed Product Service call can return fallback data instead of failing the entire response.

### Payment Timeout Example

java

```java
CompletableFuture<PaymentDto> paymentFuture =
    CompletableFuture.supplyAsync(
        () -> externalService.getPayment(101L),
        apiExecutor
    ).completeOnTimeout(
        new PaymentDto(101L, "PENDING", 0),
        2,
        TimeUnit.SECONDS
    );
```

Important:

Fallback behavior must follow business rules. Payment status should not be fabricated or treated as successful merely because a timeout occurred.

Also consider:

- Circuit breakers.
- Retry policies with bounded attempts.
- Bulkheads.
- HTTP connection timeouts.
- Response timeouts.
- Distributed tracing.
- Metrics and structured logging.

---

# 14\. How CompletableFuture Works Internally

A CompletableFuture represents a computation that may not have completed yet.

It maintains a completion state and supports dependent stages.

Example:

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Hello");

CompletableFuture<String> result =
        future.thenApply(value -> value + " Java");
```

### Execution Flow

1. A CompletableFuture is created.
2. An asynchronous task is submitted to an executor.
3. The executor runs the task.
4. The original future completes with "Hello".
5. The dependent stage is triggered.
6. The dependent stage produces "Hello Java".

### What is ForkJoinPool.commonPool()?

When we write:

java

```java
CompletableFuture.supplyAsync(
    () -> "Hello"
);
```

Java normally uses:

java

```java
ForkJoinPool.commonPool()
```

When we write:

java

```java
CompletableFuture.supplyAsync(
    () -> "Hello",
    customExecutor
);
```

Java uses the executor we provide.

Important:

Non-async continuation methods such as thenApply() do not guarantee a separate thread.

---

# 15\. Common Developer Mistakes

## Mistake 1: Calling get() Immediately

Bad approach:

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> getUser());

String user = future.get();
```

Calling get() immediately blocks the current thread.

Better approach:

java

```java
future.thenAccept(user ->
    System.out.println(user)
);
```

Use get() or join() only when you genuinely need to wait for the result.

## Mistake 2: Using the Common Pool for Blocking Operations

Bad approach:

java

```java
CompletableFuture.supplyAsync(
    () -> externalApiCall()
);
```

For blocking network operations, use a dedicated executor or an appropriate non-blocking HTTP client.

## Mistake 3: Ignoring Exceptions

Bad approach:

java

```java
future.exceptionally(ex -> null);
```

This hides errors and can create unexpected null values.

Better approach:

Log meaningful errors and return a business-valid fallback or propagate the failure.

## Mistake 4: Assuming Cancellation Stops the Underlying Task

Calling cancel() on a CompletableFuture does not necessarily interrupt the computation that is producing its result.

Cancellation is treated as exceptional completion in CompletableFuture.

## Mistake 5: Using Parallel Calls When Operations Are Dependent

Example:

1. Create an order.
2. Get its order ID.
3. Initiate payment using that order ID.

These operations are dependent.

Use thenCompose() rather than treating them as independent calls.

## Mistake 6: Forgetting That join() Can Block

Although join() is convenient, it can block until the result becomes available.

Prefer composing asynchronous stages rather than repeatedly waiting for intermediate results.

---

# 16\. Most Important CompletableFuture Interview Questions

## Q1. What is CompletableFuture?

CompletableFuture is an implementation of Future and CompletionStage that supports asynchronous programming, task chaining, combining results, and exception handling.

## Q2. Difference between Future and CompletableFuture?

Future provides a result that can be retrieved using get(), whereas CompletableFuture provides additional APIs for asynchronous execution, chaining, and combining operations.

## Q3. Difference between runAsync() and supplyAsync()?

runAsync() executes a task without returning a business result.

supplyAsync() executes a task and returns a result.

## Q4. Difference between thenApply() and thenApplyAsync()?

thenApply() may execute on the thread completing the previous stage.

thenApplyAsync() schedules the continuation using an asynchronous executor.

## Q5. Difference between thenApply() and thenCompose()?

thenApply() transforms a result.

thenCompose() chains another asynchronous operation and avoids nested CompletableFuture objects.

## Q6. Difference between thenCompose() and thenCombine()?

thenCompose() is used for dependent asynchronous operations.

thenCombine() is used for independent asynchronous operations whose results need to be combined.

## Q7. What is allOf()?

allOf() waits for all supplied CompletableFuture tasks to complete.

It returns CompletableFuture\<Void\>, so individual results must be retrieved separately.

## Q8. What is anyOf()?

anyOf() completes when any one of the supplied futures completes.

It returns a CompletableFuture\<Object\>.

## Q9. How do you handle exceptions in CompletableFuture?

We can use:

- exceptionally() for fallback values.
- handle() for success and failure transformation.
- whenComplete() for observing completion and logging.

## Q10. What is the default thread pool used by CompletableFuture?

By default, asynchronous methods without an explicitly supplied executor generally use ForkJoinPool.commonPool().

## Q11. Can we use a custom thread pool?

Yes. We can pass an Executor to supplyAsync(), runAsync(), and asynchronous continuation methods.

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
            () -> fetchData(),
            customExecutor
        );
```

## Q12. Difference between get() and join()?

| get() | join() |
| --- | --- |
| Future API | CompletableFuture API |
| Throws checked exceptions | Throws unchecked CompletionException |
| Declares InterruptedException | Does not declare InterruptedException |
| Supports timed waiting overload | No timed join overload |

Both can block until the result becomes available.

### get() Example

java

```java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Hello");

try {
    System.out.println(future.get());

} catch (InterruptedException e) {

    Thread.currentThread().interrupt();

    throw new RuntimeException(e);

} catch (ExecutionException e) {

    throw new RuntimeException(e);
}
```

### join() Example

java

```java
String result = future.join();

System.out.println(result);
```

## Q13. Can CompletableFuture execute multiple tasks in parallel?

Yes. We can submit independent tasks to an executor and combine them using allOf() or thenCombine().

## Q14. What happens if one future fails inside allOf()?

The combined future completes exceptionally if any supplied future completes exceptionally.

However, other submitted tasks are not automatically cancelled just because one fails.

## Q15. Is CompletableFuture always better than synchronous programming?

No.

It is useful when we have independent tasks, I/O operations, or asynchronous workflows.

For simple operations, synchronous code can be easier to understand and maintain.

---

# 17\. Advanced Interview Questions

| Question | Answer |
| --- | --- |
| Can CompletableFuture be manually completed? | Yes, using complete() |
| Can we complete it exceptionally? | Yes, using completeExceptionally() |
| Can we apply timeout? | orTimeout() |
| Can we provide a timeout fallback? | completeOnTimeout() |
| Can we cancel a CompletableFuture? | Yes, using cancel() |
| Is CompletableFuture thread-safe? | Its completion operations support concurrent use |
| Does thenApplyAsync always create a new thread? | No, it uses an executor |
| Does allOf return all results? | No |
| Can CompletableFuture be nested? | Yes, thenCompose() can flatten nested results |
| Does cancel always interrupt the executing task? | No |

## What is complete()?

We can manually complete a CompletableFuture.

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

If the future is already completed, a subsequent complete() normally cannot change its result.

## What is completeExceptionally()?

java

```java
CompletableFuture<String> future =
        new CompletableFuture<>();

future.completeExceptionally(
    new RuntimeException("Something went wrong")
);
```

The future now completes exceptionally.

---

# 18\. CompletableFuture vs Parallel Stream vs ExecutorService

| Feature | CompletableFuture | Parallel Stream | ExecutorService |
| --- | --- | --- | --- |
| Main purpose | Async workflows | Parallel data processing | Task execution |
| Task chaining | Yes | Stream operations | Manual |
| Combining async results | Yes | Limited APIs | Manual |
| Exception handling | Built-in methods | Stream exceptions | Manual/Future |
| Custom executor | Yes | Limited APIs | Yes |
| Best use | Microservice orchestration | Large data processing | Background tasks |

### Example Use Cases

- CompletableFuture: Call multiple microservices concurrently.
- Parallel Stream: Process a large collection of independent elements.
- ExecutorService: Execute and manage background tasks.

---

# 19\. Coding Practice Questions

Try implementing these without looking at the solutions.

### Easy

- [ ]Fetch user details and transform the username into uppercase using thenApply().
- [ ]Execute a background task using runAsync().
- [ ]Fetch a product price and calculate tax using thenApply().

### Medium

- [ ]Call User API and then call Order API using the returned user ID.
- [ ]Call Product API and Inventory API independently and combine their responses.
- [ ]Call three microservices in parallel using allOf().
- [ ]Implement fallback when a third-party API fails using exceptionally().

### Advanced

- [ ]Configure a custom Executor and use it for blocking API calls.
- [ ]Implement timeout and fallback using completeOnTimeout().
- [ ]Implement exception transformation using handle().
- [ ]Build an order dashboard that fetches user, product, payment, and delivery details concurrently.
- [ ]Implement a service orchestration workflow with retries and timeouts.

---

# 20\. Quick Revision Cheat Sheet

Memorize this table before your interview.

| Method | Remember |
| --- | --- |
| runAsync() | Execute without result |
| supplyAsync() | Execute and return result |
| thenApply() | Transform |
| thenAccept() | Consume |
| thenRun() | Execute next action |
| thenApplyAsync() | Asynchronously schedule transformation |
| thenCompose() | Dependent async task |
| thenCombine() | Combine two independent tasks |
| allOf() | Wait for all |
| anyOf() | First completed task |
| exceptionally() | Fallback |
| handle() | Handle success and failure |
| whenComplete() | Observe completion |
| complete() | Manually complete |
| completeExceptionally() | Manually fail |
| orTimeout() | Timeout with exception |
| completeOnTimeout() | Timeout with fallback |
| join() | Wait and return result |
| get() | Wait and return result with checked exceptions |

---

# 21\. Most Important Interview Scenarios

| Scenario | Recommended Method |
| --- | --- |
| Convert username to uppercase | thenApply() |
| Send email after order creation | thenRun() or thenAccept() |
| Fetch user, then fetch orders using user ID | thenCompose() |
| Fetch product and inventory independently | thenCombine() |
| Fetch three independent microservices | allOf() |
| Return first completed service response | anyOf() |
| Return fallback if service fails | exceptionally() |
| Handle both success and failure | handle() |
| Log completion status | whenComplete() |
| Apply timeout with fallback | completeOnTimeout() |
| Fail when timeout expires | orTimeout() |
| Control async task execution | Custom Executor |

---

# 22\. Final Interview Summary

If an interviewer asks:

**"How have you used CompletableFuture in a real-time Spring Boot microservices application?"**

A strong answer:

"In our Spring Boot application, we had an Order Details API that needed information from User, Product, and Payment microservices.

Previously, we called these services sequentially, increasing the overall response time.

We introduced CompletableFuture with a dedicated ThreadPoolTaskExecutor.

We used supplyAsync() to execute independent HTTP calls concurrently.

We used allOf() to wait for all the required responses and thenApply() to combine the results into a single response DTO.

For dependent operations, we used thenCompose(). For combining two independent futures, we used thenCombine().

We also implemented exception handling using exceptionally() and handle(), along with timeout handling using orTimeout() and completeOnTimeout().

This helped reduce response latency and provided better control over asynchronous execution and failure handling."

---

## Important Technical Notes

1. CompletableFuture was introduced in Java 8.
2. orTimeout() and completeOnTimeout() were introduced in Java 9.
3. thenApply() does not guarantee a separate thread.
4. thenApplyAsync() schedules work through an executor.
5. allOf() returns CompletableFuture\<Void\>.
6. anyOf() can complete exceptionally.
7. join() can block.
8. Cancellation does not necessarily stop the underlying task.
9. A custom executor is useful for isolating blocking workloads.
10. Parallel execution does not automatically guarantee faster responses; thread capacity and downstream service limits matter.

**End of Guide**

Recommended preparation order: Future vs CompletableFuture → thenApply vs thenCompose vs thenCombine → allOf vs anyOf → Exception Handling → Custom Thread Pool → Spring Boot Microservices Implementation.

Note: The document is formatted as Markdown content, but I couldn't verify or attach a downloadable `.md` file in this chat. Save the content above with the suggested filename to create it.

---

CompletableFuture in Java – In-Depth Explanation with Real-Time Scenarios and Interview Questions
CompletableFuture is one of the most important topics for Java 8+, Spring Boot, Microservices, and backend developer interviews.

Interviewers commonly ask:

What is CompletableFuture?

Difference between Future and CompletableFuture?

Difference between thenApply(), thenCompose(), and thenCombine()?

Difference between thenApply() and thenApplyAsync()?

How does CompletableFuture handle exceptions?

How do you execute multiple API calls in parallel?

How do you handle timeout and fallback?

How do you control thread pools?

How do you combine multiple microservice responses?

Let's understand it from the basics to real-world implementation.

1. What is CompletableFuture?
CompletableFuture is a Java class introduced in Java 8 under the java.util.concurrent package.

It represents a future result of an asynchronous computation.

In simple words:

CompletableFuture allows us to execute tasks asynchronously, without blocking the main thread, and perform additional operations when the result becomes available.

Consider an e-commerce application.

When a user opens the order details page, we need information from three different services:

User Service – Get user details.

Order Service – Get order details.

Payment Service – Get payment details.

Without CompletableFuture, we might call these services sequentially.

Without CompletableFuture – Sequential execution

Start request

User Service

2 seconds
Order Service

3 seconds
Payment Service

2 seconds
Total: 7 seconds

With CompletableFuture, we can execute all three independent calls concurrently.

With CompletableFuture – Parallel execution

Start request

User

2 sec
Order

3 sec
Payment

2 sec
Combine all results

3 seconds
Illustrative timing, assuming independent calls and sufficient execution capacity.

Instead of waiting for each service one by one, we execute independent operations concurrently.

2. Future vs CompletableFuture
First, understand the difference between Future and CompletableFuture.

Future

CompletableFuture

Introduced in Java 5

Introduced in Java 8

Represents a pending result

Represents a pending result

get() blocks until result is ready

Supports non-blocking continuations

No built-in chaining API

Supports chaining

Limited exception handling

Supports exception-handling methods

Difficult to combine tasks

Supports combining tasks

Cannot manually complete

Can be manually completed

Example of Future:


java
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<String> future = executor.submit(() -> {
    Thread.sleep(2000);
    return "Hello Java";
});

System.out.println("Main thread continues");

// Blocks until result is ready
String result = future.get();

System.out.println(result);

executor.shutdown();
Example of CompletableFuture:


java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            return "Hello Java";
        });

future.thenAccept(System.out::println);

System.out.println("Main thread continues");
Here, we don't need to explicitly call get() to process the result.

Interview answer: Future provides a way to retrieve an asynchronous result, whereas CompletableFuture provides asynchronous execution, chaining, composition, combination, and exception handling.

3. Important methods of CompletableFuture
These are the methods you must understand for interviews.

Method

Purpose

runAsync()

Executes a task without returning a result

supplyAsync()

Executes a task and returns a result

thenApply()

Transforms the result

thenAccept()

Consumes the result

thenRun()

Executes the next task without receiving the result

thenCompose()

Chains dependent asynchronous tasks

thenCombine()

Combines two independent futures

allOf()

Waits for all futures

anyOf()

Completes when any future completes

exceptionally()

Provides fallback for an exception

handle()

Handles success and failure

whenComplete()

Observes completion and failure

orTimeout()

Completes exceptionally after timeout

completeOnTimeout()

Supplies a fallback after timeout

Let's understand each important method with code.

3.1 runAsync()
Used when we want to execute a task asynchronously but don't need a return value.


java
CompletableFuture<Void> future =
        CompletableFuture.runAsync(() -> {
            System.out.println("Sending email...");
        });

future.join();
Real-time example:

Send email.

Generate audit logs.

Send notifications.

Perform background cleanup.

3.2 supplyAsync()
Used when we want to execute a task asynchronously and return a result.


java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            return "User Details";
        });

String result = future.join();

System.out.println(result);
Difference:

runAsync

supplyAsync

Does not return a business result

Returns a business result

Returns CompletableFuture<Void>

Returns CompletableFuture<T>

Uses Runnable

Uses Supplier

3.3 thenApply()
Used to transform the result of a CompletableFuture.


java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "rahul");

CompletableFuture<String> result =
        future.thenApply(name -> name.toUpperCase());

System.out.println(result.join());
Output:


text
RAHUL
Real-time example:


java
CompletableFuture<Integer> future =
        CompletableFuture.supplyAsync(() -> 100);

CompletableFuture<Integer> result =
        future.thenApply(amount -> amount + 18);
Here, we transform the original result.

3.4 thenAccept()
Used when we want to consume the result but don't need to return another result.


java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Order Created");

future.thenAccept(result -> {
    System.out.println(result);
});
Return type:


java
CompletableFuture<Void>
3.5 thenRun()
Used when the next operation does not require the previous result.


java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> "Order Created");

future.thenRun(() -> {
    System.out.println("Process completed");
});
3.6 thenApply() vs thenAccept() vs thenRun()
This is a frequently asked interview question.

Method

Takes input?

Returns result?

thenApply()

Yes

Yes

thenAccept()

Yes

No

thenRun()

No

No

Remember:

thenApply = Transform.

thenAccept = Consume.

thenRun = Execute next task.

3.7 thenApply() vs thenApplyAsync()
This is a very important interview question.

Both transform the result, but their execution behavior differs.

thenApply()
The continuation may execute on the thread that completes the previous future, or another thread calling a completion method.


java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            System.out.println(
                "First: " + Thread.currentThread().getName()
            );
            return "Hello";
        });

future.thenApply(result -> {
    System.out.println(
        "Second: " + Thread.currentThread().getName()
    );
    return result + " Java";
});
thenApplyAsync()
Schedules the continuation asynchronously using the default executor or the explicitly supplied executor.


java
future.thenApplyAsync(result -> {
    System.out.println(
        "Second: " + Thread.currentThread().getName()
    );
    return result + " Java";
});
Comparison
thenApply

thenApplyAsync

No asynchronous scheduling guarantee

Schedules continuation asynchronously

May execute on completing thread

Uses asynchronous executor

Can execute on the current thread

Normally uses another executor worker

Useful for lightweight transformations

Useful for separate or heavier processing

Important: thenApplyAsync() without an executor normally uses ForkJoinPool.commonPool(). You can provide your own executor.


Oracle Documentation
3.8 thenCompose()
This is another very important method.

Use thenCompose() when the next operation itself returns a CompletableFuture and depends on the previous result.

Real-time example: User and Order Service
First, get the user ID. Then, using that user ID, fetch the user's orders.


java
CompletableFuture<User> userFuture =
        CompletableFuture.supplyAsync(() -> getUser());

CompletableFuture<List<Order>> orderFuture =
        userFuture.thenCompose(user ->
            CompletableFuture.supplyAsync(
                () -> getOrders(user.getId())
            )
        );
Why use thenCompose()?

Because it flattens nested CompletableFuture results.

Without thenCompose():


java
CompletableFuture<CompletableFuture<List<Order>>> result =
    userFuture.thenApply(user ->
        CompletableFuture.supplyAsync(
            () -> getOrders(user.getId())
        )
    );
With thenCompose():


java
CompletableFuture<List<Order>> result =
    userFuture.thenCompose(user ->
        CompletableFuture.supplyAsync(
            () -> getOrders(user.getId())
        )
    );
Remember:

thenApply() = Transform a result.

thenCompose() = Chain another asynchronous operation.

3.9 thenCombine()
Use thenCombine() when two independent asynchronous operations need to run concurrently and their results must be combined.

Example: Product details and inventory details.


java
CompletableFuture<Product> productFuture =
        CompletableFuture.supplyAsync(
            () -> getProduct(101)
        );

CompletableFuture<Inventory> inventoryFuture =
        CompletableFuture.supplyAsync(
            () -> getInventory(101)
        );

CompletableFuture<String> result =
        productFuture.thenCombine(
            inventoryFuture,
            (product, inventory) ->
                product.getName()
                + " - Stock: "
                + inventory.getQuantity()
        );
The two tasks can execute concurrently. The combining function runs after both complete successfully.

3.10 thenCompose() vs thenCombine()
thenCompose

thenCombine

Chains dependent operations

Combines independent operations

Second task depends on first result

Both tasks can run independently

Takes a function returning CompletionStage

Takes another CompletionStage and a BiFunction

Similar to flatMap

Similar to combining two results

Interview trick:

User ID → Fetch orders = thenCompose().

Product details + Inventory details = thenCombine().

3.11 allOf()
allOf() waits for all supplied CompletableFutures to complete.

Example:


java
CompletableFuture<String> f1 =
        CompletableFuture.supplyAsync(() -> "User");

CompletableFuture<String> f2 =
        CompletableFuture.supplyAsync(() -> "Order");

CompletableFuture<String> f3 =
        CompletableFuture.supplyAsync(() -> "Payment");

CompletableFuture<Void> all =
        CompletableFuture.allOf(f1, f2, f3);

all.join();

System.out.println(f1.join());
System.out.println(f2.join());
System.out.println(f3.join());
Output:


text
User
Order
Payment
Important interview point: allOf() returns CompletableFuture<Void>, not a collection of results. You must retrieve individual results separately.

3.12 anyOf()
anyOf() completes when any one of the supplied futures completes.


java
CompletableFuture<String> f1 =
        CompletableFuture.supplyAsync(() -> {
            sleep(3000);
            return "Service 1";
        });

CompletableFuture<String> f2 =
        CompletableFuture.supplyAsync(() -> {
            sleep(1000);
            return "Service 2";
        });

CompletableFuture<Object> result =
        CompletableFuture.anyOf(f1, f2);

System.out.println(result.join());
Expected output:


text
Service 2
Note: anyOf() completes with the first completed future, whether successful or exceptional. It does not necessarily mean the first successful response.

3.13 exceptionally()
Used to handle an exception and provide a fallback result.


java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            if (true) {
                throw new RuntimeException("Service failed");
            }
            return "Success";
        });

CompletableFuture<String> result =
        future.exceptionally(ex -> {
            System.out.println(ex.getMessage());
            return "Default Response";
        });

System.out.println(result.join());
Output:


text
Service failed
Default Response
3.14 handle()
handle() executes whether the previous future completes successfully or exceptionally.


java
CompletableFuture<String> future =
        CompletableFuture.supplyAsync(() -> {
            throw new RuntimeException("Database error");
        });

CompletableFuture<String> result =
        future.handle((response, exception) -> {

            if (exception != null) {
                return "Fallback Data";
            }

            return response;
        });

System.out.println(result.join());
3.15 whenComplete()
Used mainly for logging, monitoring, or observing completion.

It receives both result and exception.


java
future.whenComplete((result, exception) -> {

    if (exception != null) {
        System.out.println("Error: " + exception.getMessage());
    } else {
        System.out.println("Success: " + result);
    }
});
Unlike handle(), whenComplete() normally preserves the original result or failure instead of converting it into a fallback result.

exceptionally() vs handle() vs whenComplete()
Method

Success handling

Exception handling

Can transform result?

exceptionally

No

Yes

Yes, fallback

handle

Yes

Yes

Yes

whenComplete

Yes

Yes

No, intended for observation

4. Real-time scenario: E-commerce Order Details API
Now let's implement a practical scenario similar to a real Microservices project.

Requirement:

When a user requests order details, we need to call three independent microservices:

User Service

Product Service

Payment Service

We need to combine their responses into one API response.

Architecture
OrderController

GET /api/orders/101

OrderService

Orchestrates concurrent API calls

User API

Product API

Payment API

Combined Order Response

Step 1: Create DTO classes

java
public record UserDto(
    Long id,
    String name,
    String email
) {}

public record ProductDto(
    Long id,
    String name,
    double price
) {}

public record PaymentDto(
    Long orderId,
    String status,
    double amount
) {}

public record OrderResponse(
    Long orderId,
    UserDto user,
    ProductDto product,
    PaymentDto payment
) {}
Step 2: Configure a custom thread pool
For production-style applications, avoid blindly using the common ForkJoinPool for blocking HTTP calls.

Create a dedicated executor.


java
@Configuration
public class AsyncConfig {

    @Bean(name = "apiExecutor")
    public Executor apiExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(30);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("api-worker-");

        executor.setRejectedExecutionHandler(
            new ThreadPoolExecutor.CallerRunsPolicy()
        );

        executor.initialize();

        return executor;
    }
}
Why do we need a custom thread pool?

Controls the number of concurrent tasks.

Prevents uncontrolled thread creation.

Helps isolate workloads.

Allows better resource management.

Makes monitoring easier.

These numbers are illustrative. Production sizing should be based on traffic, downstream capacity, latency, and load testing.

Step 3: Create service methods
For this example, we simulate microservice calls using sleep. In a real application, replace them with HTTP client calls such as RestClient, WebClient, or another client.


java
@Service
public class ExternalService {

    public UserDto getUser(Long userId) {

        sleep(2000);

        return new UserDto(
            userId,
            "Rahul",
            "rahul@gmail.com"
        );
    }

    public ProductDto getProduct(Long productId) {

        sleep(3000);

        return new ProductDto(
            productId,
            "Laptop",
            75000
        );
    }

    public PaymentDto getPayment(Long orderId) {

        sleep(2000);

        return new PaymentDto(
            orderId,
            "SUCCESS",
            75000
        );
    }

    private void sleep(long millis) {
        try {
            Thread.sleep(millis);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(
                "Operation interrupted", e
            );
        }
    }
}
Step 4: Implement CompletableFuture
This is the most important part.


java
@Service
public class OrderService {

    private final ExternalService externalService;
    private final Executor apiExecutor;

    public OrderService(
            ExternalService externalService,
            @Qualifier("apiExecutor") Executor apiExecutor) {

        this.externalService = externalService;
        this.apiExecutor = apiExecutor;
    }

    public CompletableFuture<OrderResponse>
            getOrderDetails(Long orderId) {

        CompletableFuture<UserDto> userFuture =
            CompletableFuture.supplyAsync(
                () -> externalService.getUser(1L),
                apiExecutor
            );

        CompletableFuture<ProductDto> productFuture =
            CompletableFuture.supplyAsync(
                () -> externalService.getProduct(101L),
                apiExecutor
            );

        CompletableFuture<PaymentDto> paymentFuture =
            CompletableFuture.supplyAsync(
                () -> externalService.getPayment(orderId),
                apiExecutor
            );

        return CompletableFuture.allOf(
                userFuture,
                productFuture,
                paymentFuture
            ).thenApply(ignored -> {

                UserDto user = userFuture.join();

                ProductDto product =
                    productFuture.join();

                PaymentDto payment =
                    paymentFuture.join();

                return new OrderResponse(
                    orderId,
                    user,
                    product,
                    payment
                );
            });
    }
}
Step 5: Create Controller

java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @GetMapping("/{orderId}")
    public CompletableFuture<OrderResponse>
            getOrder(@PathVariable Long orderId) {

        return orderService.getOrderDetails(orderId);
    }
}
Spring MVC supports returning CompletableFuture from controller methods.

The servlet request can be processed asynchronously, allowing the request thread to be released while the computation is pending.

Expected response

json
{
  "orderId": 101,
  "user": {
    "id": 1,
    "name": "Rahul",
    "email": "rahul@gmail.com"
  },
  "product": {
    "id": 101,
    "name": "Laptop",
    "price": 75000
  },
  "payment": {
    "orderId": 101,
    "status": "SUCCESS",
    "amount": 75000
  }
}
Performance comparison
Approach

User

Product

Payment

Total

Sequential

2 sec

3 sec

2 sec

7 sec

Parallel

2 sec

3 sec

2 sec

~3 sec

The parallel approach reduces the waiting time because the three calls are independent.

Important interview explanation:

"We use CompletableFuture to make independent microservice calls concurrently. Once all calls are completed, we combine their responses using allOf() and thenApply(). This reduces overall response latency compared with sequential execution."

5. Exception handling in real-time Microservices
Suppose the Product Service is unavailable.

What should happen?

There are different approaches depending on business requirements.

Approach 1: exceptionally() – Return fallback data

java
CompletableFuture<ProductDto> productFuture =
    CompletableFuture.supplyAsync(
        () -> externalService.getProduct(101L),
        apiExecutor
    ).exceptionally(ex -> {

        return new ProductDto(
            101L,
            "Product Unavailable",
            0
        );
    });
Now a failed Product Service call can return fallback data instead of failing the entire response.

Approach 2: completeOnTimeout()
Suppose the Payment Service takes too long.

We want to return a fallback response after two seconds.


java
CompletableFuture<PaymentDto> paymentFuture =
    CompletableFuture.supplyAsync(
        () -> externalService.getPayment(101L),
        apiExecutor
    ).completeOnTimeout(
        new PaymentDto(
            101L,
            "PENDING",
            0
        ),
        2,
        TimeUnit.SECONDS
    );
Approach 3: orTimeout()
Instead of fallback data, we want to fail the future when it exceeds the configured timeout.


java
CompletableFuture<PaymentDto> paymentFuture =
    CompletableFuture.supplyAsync(
        () -> externalService.getPayment(101L),
        apiExecutor
    ).orTimeout(
        2,
        TimeUnit.SECONDS
    );
Difference:

completeOnTimeout

orTimeout

Returns fallback value

Throws timeout exception through the future

Completes normally

Completes exceptionally

Useful for optional data

Useful when timeout is considered failure

These timeout methods are available since Java 9. 

Oracle Documentation

Real-world example:

Product recommendations fail → Return empty recommendations.

User profile fails → Maybe fail the entire request.

Payment status times out → Return pending status only if business rules allow it.

Never blindly return fake successful payment information as a fallback.

6. How CompletableFuture works internally
Let's understand the execution model.

A CompletableFuture represents a computation that may not have completed yet.

It maintains a completion state and supports dependent stages.

For example:


java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(
        () -> "Hello"
    );

CompletableFuture<String> result =
    future.thenApply(value ->
        value + " Java"
    );
Execution:

A future is created.

An asynchronous task is submitted to an executor.

The executor runs the task.

The original future completes with "Hello".

The dependent stage is triggered.

The dependent stage produces "Hello Java".

What is ForkJoinPool.commonPool()?
When we write:


java
CompletableFuture.supplyAsync(
    () -> "Hello"
);
Java normally uses ForkJoinPool.commonPool().

When we write:


java
CompletableFuture.supplyAsync(
    () -> "Hello",
    customExecutor
);
Java uses the executor we provide.

Important: Non-async continuation methods such as thenApply() do not guarantee a separate thread. Their execution can occur on the thread completing the previous stage.

The official Java documentation explains these execution policies and the default executor behavior. 

Oracle Documentation

7. Important mistakes developers make
These are useful real-world interview discussion points.

Mistake 1: Calling get() immediately
Bad approach:


java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(
        () -> getUser()
    );

String user = future.get();
Calling get() immediately blocks the current thread.

Better approach:


java
future.thenAccept(user ->
    System.out.println(user)
);
Use get() or join() only when you genuinely need to wait for the result.

Mistake 2: Using the common pool for blocking operations
Bad approach:


java
CompletableFuture.supplyAsync(
    () -> externalApiCall()
);
For blocking network calls, use a properly sized dedicated executor or an appropriate non-blocking HTTP client.

Mistake 3: Ignoring exceptions
Bad approach:


java
future.exceptionally(ex -> null);
This hides errors and can cause unexpected null values.

Better approach: Log meaningful error information and return a business-valid fallback or propagate the failure.

Mistake 4: Assuming cancellation stops the underlying task
Calling cancel() on a CompletableFuture does not necessarily interrupt the computation that is producing its result.

Cancellation is treated as exceptional completion in CompletableFuture. 

Oracle Documentation

Mistake 5: Using parallel calls when operations are dependent
For example:

First create an order.

Then get its order ID.

Then initiate payment using that order ID.

This should be chained using thenCompose(), not executed as three independent operations.

8. Most Important CompletableFuture Interview Questions
Here are 15 questions with interview-ready answers.

Q1. What is CompletableFuture?
CompletableFuture is an implementation of Future and CompletionStage that supports asynchronous programming, task chaining, combining results, and exception handling.

Q2. Difference between Future and CompletableFuture?
Future provides a result that can be retrieved using get(), whereas CompletableFuture provides additional APIs for asynchronous execution, chaining, and combining operations.

Q3. Difference between runAsync() and supplyAsync()?
runAsync() executes a task without returning a result.

supplyAsync() executes a task and returns a result.

Q4. Difference between thenApply() and thenApplyAsync()?
thenApply() may execute on the thread completing the previous stage. thenApplyAsync() schedules the continuation using an asynchronous executor.

Q5. Difference between thenApply() and thenCompose()?
thenApply() transforms a result.

thenCompose() chains another asynchronous operation and avoids nested CompletableFuture objects.

Q6. Difference between thenCompose() and thenCombine()?
thenCompose() is used for dependent asynchronous operations.

thenCombine() is used for independent asynchronous operations whose results need to be combined.

Q7. What is allOf()?
allOf() waits for all supplied CompletableFuture tasks to complete.

It returns CompletableFuture<Void>, so individual results must be retrieved separately.

Q8. What is anyOf()?
anyOf() completes when any one of the supplied futures completes.

It returns the result as CompletableFuture<Object>.

Q9. How do you handle exceptions in CompletableFuture?
We can use:

exceptionally() for fallback values.

handle() for success and failure transformation.

whenComplete() for observing completion and logging.

Q10. What is the default thread pool used by CompletableFuture?
By default, async methods without an explicitly supplied executor generally use ForkJoinPool.commonPool().

Q11. Can we use a custom thread pool?
Yes. We can pass an Executor to supplyAsync(), runAsync(), and async continuation methods.


java
CompletableFuture.supplyAsync(
    () -> fetchData(),
    customExecutor
);
Q12. Difference between get() and join()?
get()

join()

Future API

CompletableFuture API

Checked exceptions

Unchecked CompletionException

Throws InterruptedException

Does not declare InterruptedException

Supports timed waiting overload

No timed join overload

Both can block until the result becomes available.

Q13. Can CompletableFuture execute multiple tasks in parallel?
Yes. We can submit independent tasks to an executor and combine them using allOf() or thenCombine().

Q14. What happens if one future fails inside allOf()?
The combined future completes exceptionally if any supplied future completes exceptionally.

However, other submitted tasks are not automatically cancelled just because one fails.

Q15. Is CompletableFuture always better than synchronous programming?
No.

It is useful when we have independent tasks, I/O operations, or asynchronous workflows. For simple operations, synchronous code can be easier to understand and maintain.

9. Advanced interview questions
These questions are particularly useful for experienced Java developers.

Question

Key point

Can CompletableFuture be manually completed?

Yes, using complete()

Can we complete it exceptionally?

Yes, using completeExceptionally()

Can we apply timeout?

orTimeout()

Can we provide a timeout fallback?

completeOnTimeout()

Can we cancel a CompletableFuture?

Yes, using cancel()

Is CompletableFuture thread-safe?

Its completion operations are designed for concurrent use

Does thenApplyAsync always create a new thread?

No, it uses an executor

Does allOf return all results?

No

Can CompletableFuture be nested?

Yes, but thenCompose can flatten the result

Does cancel always interrupt the executing task?

No

Q10. What is the difference between get() and join() with code?

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Hello");

// Checked exceptions
try {
    System.out.println(future.get());
} catch (InterruptedException | ExecutionException e) {
    Thread.currentThread().interrupt();
    throw new RuntimeException(e);
}
Using join:


java
String result = future.join();
join() is often convenient in CompletableFuture pipelines, but remember that it can still block.

Q11. What is complete()?
We can manually complete a CompletableFuture.


java
CompletableFuture<String> future =
        new CompletableFuture<>();

future.complete("Success");

System.out.println(future.join());
Output:


text
Success
If the future is already completed, a subsequent complete() normally cannot change its result.

10. CompletableFuture vs Parallel Stream vs ExecutorService
Another useful comparison for interviews.

Feature

CompletableFuture

Parallel Stream

ExecutorService

Main purpose

Async workflows

Parallel data processing

Task execution

Task chaining

Yes

Stream operations

Manual

Combining async results

Yes

Limited

Manual

Exception handling

Built-in methods

Stream exceptions

Manual/Future

Custom executor

Yes

Limited APIs

Yes

Best use

Microservice orchestration

Large data processing

Managing background tasks

Example use cases:

CompletableFuture: Call multiple microservices concurrently.

Parallel Stream: Process a large collection of independent elements.

ExecutorService: Execute and manage background tasks.

11. Practice coding questions
Try implementing these without looking at the solution.

Coding practice checklist

0/8 completed

1. Fetch user details and transform the username into uppercase using thenApply().
Easy

2. Call User API and then call Order API using the returned user ID.
Medium

3. Call Product API and Inventory API independently and combine their responses.
Medium

4. Call three microservices in parallel using allOf().
Medium

5. Implement fallback when a third-party API fails using exceptionally().
Medium

6. Configure a custom Executor and use it for blocking API calls.
Advanced

7. Implement timeout and fallback using completeOnTimeout().
Advanced

8. Build an order dashboard that fetches user, product, payment, and delivery details concurrently.
Advanced
12. Quick revision cheat sheet
Memorize this table before your interview.

Method

Remember

runAsync

Execute without result

supplyAsync

Execute and return result

thenApply

Transform

thenAccept

Consume

thenRun

Execute next action

thenApplyAsync

Async transformation

thenCompose

Dependent async task

thenCombine

Combine two independent tasks

allOf

Wait for all

anyOf

First completed task
