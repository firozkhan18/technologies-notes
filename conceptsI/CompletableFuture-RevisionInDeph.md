# Java CompletableFuture – Complete In-Depth Guide (Fundamentals to Advanced)

Your content covers the most important concepts of `CompletableFuture`. However, it stops in the middle of Section 13.

Below is a continuation, along with additional advanced topics, practical Spring Boot examples, production considerations, common mistakes, and interview questions.

## 13. Timeout handling

Java 9 introduced two useful timeout methods.

### A. orTimeout()

Completes the future exceptionally if it does not complete within the specified duration.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        sleep(5000);
        return "SUCCESS";
    });

future.orTimeout(2, TimeUnit.SECONDS);

try {
    System.out.println(future.join());
} catch (CompletionException ex) {
    System.out.println("Operation timed out");
}
```

Output:

text

```text
Operation timed out
```

Important points:

- `orTimeout()` modifies and returns the same future.
- It completes exceptionally with `TimeoutException`.
- It does not guarantee that the underlying task stops executing.
- It is available from Java 9.

### B. completeOnTimeout()

Instead of throwing a timeout exception, it provides a fallback value.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        sleep(5000);
        return "SUCCESS";
    });

future.completeOnTimeout(
    "DEFAULT",
    2,
    TimeUnit.SECONDS
);

System.out.println(future.join());
```

Output:

text

```text
DEFAULT
```

### Difference

| orTimeout() | completeOnTimeout() |
| --- | --- |
| Completes exceptionally | Completes normally |
| Produces TimeoutException | Produces fallback value |
| Useful for timeout failures | Useful for fallback responses |

Important: Both methods can complete the future before its original task finishes. They do not necessarily interrupt the underlying operation.

## 14. complete() and completeExceptionally()

Normally, a future gets completed when its asynchronous computation finishes.

However, sometimes you want to complete it manually.

### A. complete()

java

```java
CompletableFuture<String> future =
    new CompletableFuture<>();

future.complete("MANUALLY COMPLETED");

System.out.println(future.join());
```

Output:

text

```text
MANUALLY COMPLETED
```

### B. completeExceptionally()

java

```java
CompletableFuture<String> future =
    new CompletableFuture<>();

future.completeExceptionally(
    new RuntimeException("Something went wrong")
);

try {
    future.join();
} catch (CompletionException ex) {
    System.out.println(ex.getCause().getMessage());
}
```

Output:

text

```text
Something went wrong
```

### Important behavior

The first successful completion operation wins.

java

```java
CompletableFuture<String> future =
    new CompletableFuture<>();

future.complete("SUCCESS");

future.complete("FAILURE");

System.out.println(future.join());
```

Output:

text

```text
SUCCESS
```

The second completion attempt returns `false` because the future is already completed.

## 15. isDone(), isCompletedExceptionally() and isCancelled()

These methods help inspect the state of a future.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "JAVA");

System.out.println(future.isDone());

System.out.println(future.isCompletedExceptionally());

System.out.println(future.isCancelled());
```

| Method | Meaning |
| --- | --- |
| `isDone()` | Future has completed in any state |
| `isCompletedExceptionally()` | Future completed exceptionally |
| `isCancelled()` | Future was cancelled |

A completed future can be successful, exceptional, or cancelled.

## 16. Cancellation in CompletableFuture

You can cancel a future using `cancel()`.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {

        sleep(10000);

        return "Completed";
    });

boolean cancelled = future.cancel(true);

System.out.println(cancelled);
```

Important points:

- `cancel(true)` marks the future as cancelled.
- `CompletableFuture` does not use the interruption parameter to interrupt the underlying computation.
- The original task might continue running.
- Cancellation propagates to dependent stages only through their normal completion behavior; it is not a general cancellation mechanism for an entire workflow.

This is an important difference from some traditional `Future` implementations.

For reliable cancellation of external operations, use cancellation support provided by the underlying HTTP client, database driver, or task execution mechanism.

## 17. thenAcceptBoth() – Consume results from two futures

Suppose two independent operations return values, and you want to consume both results without returning another meaningful result.

java

```java
CompletableFuture<String> customerFuture =
    CompletableFuture.supplyAsync(() -> "Customer A");

CompletableFuture<String> orderFuture =
    CompletableFuture.supplyAsync(() -> "Order 101");

CompletableFuture<Void> result =
    customerFuture.thenAcceptBoth(
        orderFuture,
        (customer, order) -> {
            System.out.println(customer);
            System.out.println(order);
        }
    );

result.join();
```

Output:

text

```text
Customer A
Order 101
```

Comparison:

| Method | Purpose |
| --- | --- |
| `thenCombine()` | Combines two results and returns a value |
| `thenAcceptBoth()` | Consumes two results without returning a value |
| `runAfterBoth()` | Runs an action after both complete, without consuming their results |

## 18. runAfterBoth() and runAfterEither()

### A. runAfterBoth()

Executes an action after both futures complete normally.

java

```java
CompletableFuture<String> f1 =
    CompletableFuture.supplyAsync(() -> "Customer");

CompletableFuture<String> f2 =
    CompletableFuture.supplyAsync(() -> "Product");

CompletableFuture<Void> result =
    f1.runAfterBoth(f2, () -> {
        System.out.println("Both operations completed");
    });

result.join();
```

### B. runAfterEither()

Executes an action after either future completes normally.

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

CompletableFuture<Void> result =
    f1.runAfterEither(f2, () -> {
        System.out.println("One operation completed");
    });

result.join();
```

Note that `runAfterEither()` does not provide the winning result. Use `applyToEither()` when you need that result.

## 19. applyToEither() – Use the first successful result

Suppose you have two services providing the same information.

You want to process whichever successful result becomes available first.

java

```java
CompletableFuture<String> service1 =
    CompletableFuture.supplyAsync(() -> {
        sleep(3000);
        return "Response from Service 1";
    });

CompletableFuture<String> service2 =
    CompletableFuture.supplyAsync(() -> {
        sleep(1000);
        return "Response from Service 2";
    });

CompletableFuture<String> result =
    service1.applyToEither(
        service2,
        response -> response.toUpperCase()
    );

System.out.println(result.join());
```

Possible output:

text

```text
RESPONSE FROM SERVICE 2
```

Difference:

- `anyOf()` waits for the first completion, successful or exceptional.
- `applyToEither()` is designed to process a successful result from either stage.

Neither automatically cancels the losing operation.

## 20. exceptionallyAsync() and exceptionallyCompose()

Java 12 introduced `exceptionallyAsync()`.

It handles an exception asynchronously.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Service failed");
    })
    .exceptionallyAsync(ex -> {
        return "Fallback response";
    });
```

Java 12 also introduced `exceptionallyCompose()`.

It allows you to recover by starting another asynchronous operation.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Primary service failed");
    })
    .exceptionallyCompose(ex ->
        CompletableFuture.supplyAsync(() ->
            "Fallback service response"
        )
    );

System.out.println(future.join());
```

This is particularly useful when implementing fallback services in microservice architectures.

## 21. Creating dependent asynchronous workflows

Consider a typical e-commerce application.

You need to:

1. Fetch customer information.
2. Fetch the customer's orders.
3. Calculate the total order amount.
4. Generate an order summary.

Each operation depends on the previous operation.

java

```java
CompletableFuture<String> getCustomer() {
    return CompletableFuture.supplyAsync(() -> "Customer-101");
}

CompletableFuture<List<String>> getOrders(String customerId) {
    return CompletableFuture.supplyAsync(() ->
        List.of("Order-1", "Order-2")
    );
}

CompletableFuture<Integer> calculateAmount(
        List<String> orders) {

    return CompletableFuture.supplyAsync(() ->
        orders.size() * 1000
    );
}
```

Build the workflow:

java

```java
CompletableFuture<Integer> result =
    getCustomer()
        .thenCompose(this::getOrders)
        .thenCompose(this::calculateAmount);

System.out.println(result.join());
```

Output:

text

```text
2000
```

This demonstrates how `thenCompose()` chains dependent asynchronous operations without producing nested futures.

## 22. Practical example: Parallel API calls

This is one of the most useful applications of `CompletableFuture` in Spring Boot.

Suppose an API needs:

- Customer information from Customer Service.
- Product information from Product Service.
- Inventory information from Inventory Service.

All three operations are independent.

How Spring Boot Microservices Simplify Big Apps | sirajdeen R posted on the topic | LinkedIn

[linkedin.com](<https://www.linkedin.com/posts/siraj23_springboot-microservices-javadeveloper-activity-7316340957942059008-Ubwm?utm_source=chatgpt.com>)

### Service implementation

java

```java
@Service
public class DashboardService {

    private final CustomerClient customerClient;
    private final ProductClient productClient;
    private final InventoryClient inventoryClient;

    private final Executor asyncExecutor;

    public DashboardService(
            CustomerClient customerClient,
            ProductClient productClient,
            InventoryClient inventoryClient,
            @Qualifier("asyncExecutor") Executor asyncExecutor) {

        this.customerClient = customerClient;
        this.productClient = productClient;
        this.inventoryClient = inventoryClient;
        this.asyncExecutor = asyncExecutor;
    }

    public CompletableFuture<DashboardResponse> getDashboard() {

        CompletableFuture<Customer> customerFuture =
            CompletableFuture.supplyAsync(
                customerClient::getCustomer,
                asyncExecutor
            );

        CompletableFuture<List<Product>> productFuture =
            CompletableFuture.supplyAsync(
                productClient::getProducts,
                asyncExecutor
            );

        CompletableFuture<Inventory> inventoryFuture =
            CompletableFuture.supplyAsync(
                inventoryClient::getInventory,
                asyncExecutor
            );

        return customerFuture
            .thenCombine(productFuture, (customer, products) ->
                new CustomerProductData(customer, products)
            )
            .thenCombine(inventoryFuture, (data, inventory) ->
                new DashboardResponse(
                    data.customer(),
                    data.products(),
                    inventory
                )
            );
    }
}
```

The example uses Java records for `CustomerProductData` and `DashboardResponse`; define those DTOs according to your application.

### Executor configuration

java

```java
@Configuration
public class AsyncConfig {

    @Bean("asyncExecutor")
    public Executor asyncExecutor() {

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(30);
        executor.setQueueCapacity(100);

        executor.setThreadNamePrefix("api-async-");

        executor.initialize();

        return executor;
    }
}
```

### Controller

java

```java
@RestController
@RequestMapping("/api")
public class DashboardController {

    private final DashboardService dashboardService;

    public DashboardController(
            DashboardService dashboardService) {
        this.dashboardService = dashboardService;
    }

    @GetMapping("/dashboard")
    public CompletableFuture<DashboardResponse> getDashboard() {
        return dashboardService.getDashboard();
    }
}
```

Spring MVC supports returning `CompletableFuture` from controller methods and can resume request processing when the result becomes available.

Important production considerations:

- Configure connection and request timeouts for downstream clients.
- Use separate executors for workloads with different characteristics.
- Ensure thread-pool capacity is consistent with downstream connection limits.
- Handle exceptions centrally.
- Add metrics for latency, failures, and executor queue size.

## 23. CompletableFuture with exception handling in Spring Boot

A production application should not expose raw internal exceptions to API consumers.

For example:

java

```java
public CompletableFuture<Customer> getCustomer() {

    return CompletableFuture.supplyAsync(() ->
        customerClient.getCustomer(),
        asyncExecutor
    )
    .exceptionally(ex -> {
        throw new CompletionException(
            new CustomerServiceException(
                "Unable to retrieve customer",
                ex
            )
        );
    });
}
```

You can handle the exception using Spring's `@RestControllerAdvice`.

java

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(CustomerServiceException.class)
    public ResponseEntity<String> handleCustomerException(
            CustomerServiceException ex) {

        return ResponseEntity
            .status(HttpStatus.SERVICE_UNAVAILABLE)
            .body(ex.getMessage());
    }
}
```

For more complex workflows, consider handling errors at the appropriate individual service stage rather than relying exclusively on a global handler.

## 24. CompletableFuture with fallback services

Suppose your primary payment service becomes unavailable.

You want to call a backup service.

java

```java
CompletableFuture<String> paymentFuture =
    CompletableFuture.supplyAsync(() ->
        primaryPaymentService.processPayment()
    )
    .exceptionallyCompose(ex ->
        CompletableFuture.supplyAsync(() ->
            backupPaymentService.processPayment()
        )
    );
```

Execution:

Primary Payment Service

Primary service fails

Backup Payment Service

Return payment result

Be careful with payment retries and fallbacks: payment operations must be idempotent to avoid duplicate charges.

## 25. Combining CompletableFuture with Java Streams

You can use streams to process collections of asynchronous tasks.

Example: Fetch details for multiple customers.

java

```java
List<Integer> customerIds =
    List.of(101, 102, 103, 104, 105);

List<CompletableFuture<Customer>> futures =
    customerIds.stream()
        .map(id ->
            CompletableFuture.supplyAsync(
                () -> customerService.getCustomer(id)
            )
        )
        .collect(Collectors.toList());

CompletableFuture<Void> all =
    CompletableFuture.allOf(
        futures.toArray(new CompletableFuture<?>[0])
    );

CompletableFuture<List<Customer>> customersFuture =
    all.thenApply(v ->
        futures.stream()
            .map(CompletableFuture::join)
            .collect(Collectors.toList())
    );

List<Customer> customers = customersFuture.join();
```

This starts independent customer retrieval operations and collects their results after all complete successfully.

Important: This example starts all operations at once. For thousands of customers, use bounded concurrency instead of submitting every task simultaneously.

## 26. CompletableFuture vs Parallel Streams

Both approaches can execute work concurrently, but they serve different purposes.

| CompletableFuture | Parallel Streams |
| --- | --- |
| Asynchronous workflows | Parallel data processing |
| Supports future composition | Supports stream operations |
| Supports multiple independent services | Processes collection elements |
| Custom executors supported | Uses common ForkJoinPool by default |
| Built-in timeout operations | No built-in future-style timeout |
| Explicit exception stages | Exceptions propagate through stream execution |

Example parallel stream:

java

```java
List<Integer> result =
    List.of(1, 2, 3, 4, 5)
        .parallelStream()
        .map(number -> number * 2)
        .collect(Collectors.toList());
```

Example CompletableFuture:

java

```java
CompletableFuture<Integer> result =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApply(number -> number * 2);
```

Use parallel streams primarily for parallel data transformations. Use `CompletableFuture` when you need to coordinate asynchronous operations and compose their results.

## 27. CompletableFuture vs ExecutorService

| Feature | ExecutorService | CompletableFuture |
| --- | --- | --- |
| Submit tasks | Yes | Yes |
| Retrieve results | Future | join/get |
| Task chaining | Manual | Built-in |
| Combine results | Manual | Built-in |
| Exception handling | Limited | Rich API |
| Asynchronous pipelines | Requires extra code | Native support |
| Manual completion | Not directly through Future | Yes |

They are not competing technologies.

`CompletableFuture` can use an `ExecutorService` to execute its asynchronous operations.

## 28. Common mistakes when using CompletableFuture

### Mistake 1: Calling join() too early

Bad:

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Hello");

String result = future.join();

System.out.println(result);
```

This is valid code, but the calling thread blocks until the result is available.

Better:

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Hello");

future.thenAccept(System.out::println);
```

### Mistake 2: Using the common pool for blocking operations

Bad:

java

```java
CompletableFuture.supplyAsync(() ->
    databaseRepository.findAll()
);
```

This might be inappropriate for blocking database operations under high load.

Better:

java

```java
CompletableFuture.supplyAsync(
    () -> databaseRepository.findAll(),
    databaseExecutor
);
```

### Mistake 3: Assuming allOf() returns results

Bad:

java

```java
CompletableFuture<Void> future =
    CompletableFuture.allOf(f1, f2, f3);
```

This only represents the completion of all three futures.

Collect the individual results explicitly.

### Mistake 4: Assuming cancellation stops execution

Calling `cancel(true)` does not guarantee interruption of the underlying computation.

### Mistake 5: Ignoring exceptions

Bad:

java

```java
future.exceptionally(ex -> null);
```

Returning `null` might hide an important production failure.

Prefer meaningful fallback values or propagate a domain-specific exception.

### Mistake 6: Creating unlimited asynchronous tasks

Submitting thousands of tasks to a small executor can cause queue growth, memory pressure, and increased latency.

Use bounded queues and concurrency limits.

### Mistake 7: Sharing mutable state

Bad:

java

```java
List<String> results = new ArrayList<>();

CompletableFuture<Void> f1 =
    CompletableFuture.runAsync(() ->
        results.add("A")
    );

CompletableFuture<Void> f2 =
    CompletableFuture.runAsync(() ->
        results.add("B")
    );
```

`ArrayList` is not thread-safe.

Prefer collecting independent future results after completion.

## 29. Important CompletableFuture methods – Quick reference

| Method | Purpose |
| --- | --- |
| `runAsync()` | Run a task without a result |
| `supplyAsync()` | Run a task with a result |
| `completedFuture()` | Create an already completed future |
| `failedFuture()` | Create an exceptionally completed future |
| `thenApply()` | Transform a result |
| `thenAccept()` | Consume a result |
| `thenRun()` | Execute an action |
| `thenCompose()` | Chain another asynchronous operation |
| `thenCombine()` | Combine two results |
| `thenAcceptBoth()` | Consume two results |
| `runAfterBoth()` | Run after both complete normally |
| `applyToEither()` | Process a successful result from either |
| `runAfterEither()` | Run after either completes normally |
| `allOf()` | Wait for all futures |
| `anyOf()` | Wait for any completion |
| `exceptionally()` | Recover from failure |
| `handle()` | Process success or failure |
| `whenComplete()` | Observe completion |
| `orTimeout()` | Apply timeout failure |
| `completeOnTimeout()` | Apply timeout fallback |
| `complete()` | Manually complete |
| `completeExceptionally()` | Manually complete exceptionally |
| `cancel()` | Mark as cancelled |
| `join()` | Retrieve result without checked exceptions |
| `get()` | Retrieve result with checked exceptions |
| `copy()` | Return a new future dependent on this future |
| `minimalCompletionStage()` | Expose a restricted CompletionStage view |
| `getNow()` | Retrieve result if available, otherwise fallback |

## 30. Java version history

Understanding the Java version is important because not all CompletableFuture methods are available in Java 8.

| Java version | Important additions |
| --- | --- |
| Java 8 | Original CompletableFuture API |
| Java 9 | `failedFuture()`, `orTimeout()`, `completeOnTimeout()`, `copy()`, `minimalCompletionStage()` |
| Java 12 | `exceptionallyAsync()`, `exceptionallyCompose()` and asynchronous variants |
| Java 17 | No major new CompletableFuture API additions |
| Java 21 | No major new CompletableFuture API additions |

## 31. CompletableFuture vs Virtual Threads

Java 21 introduced virtual threads as a standard feature.

This creates an important architectural decision for modern Java applications.

| CompletableFuture | Virtual Threads |
| --- | --- |
| Asynchronous composition | Lightweight threads |
| Useful for parallel service orchestration | Useful for synchronous blocking code |
| Supports completion pipelines | Supports familiar sequential code |
| Explicit result dependencies | Natural thread-based control flow |
| Can use custom executors | Can use virtual-thread executors |

Example virtual-thread approach:

java

```java
try (ExecutorService executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    Future<String> customer =
        executor.submit(() -> customerService.getCustomer());

    Future<String> product =
        executor.submit(() -> productService.getProduct());

    String customerResult = customer.get();
    String productResult = product.get();

    System.out.println(customerResult);
    System.out.println(productResult);
}
```

Virtual threads make blocking-style concurrency much easier to write, but they do not eliminate the need for resource limits, connection pooling, timeouts, or error handling.

Practical guideline:

- Use `CompletableFuture` when building asynchronous pipelines and composing independent results.
- Consider virtual threads when you want straightforward synchronous-looking code for I/O-heavy operations.
- They can also be combined when the architecture benefits from both.

# 32. Interview questions and answers

### Q1. What is CompletableFuture?

A `CompletableFuture` represents a future result of an asynchronous computation. It supports task chaining, combining results, exception handling, and manual completion.

### Q2. Difference between Future and CompletableFuture?

`Future` provides basic result retrieval and cancellation. `CompletableFuture` provides a richer API for composing asynchronous operations and handling their results.

### Q3. Difference between thenApply() and thenCompose()?

- `thenApply()` transforms a value.
- `thenCompose()` chains an asynchronous operation and flattens the resulting nested future.

### Q4. Difference between thenApply() and thenApplyAsync()?

- `thenApply()` may execute on the thread completing the previous stage or another thread performing completion.
- `thenApplyAsync()` schedules the continuation asynchronously using the default or supplied executor.

### Q5. Does CompletableFuture create a new thread for every operation?

No. It uses an executor. The default asynchronous execution facility is generally the common ForkJoinPool.

### Q6. Does join() block?

Yes. If the future is not completed, `join()` blocks the calling thread until completion.

### Q7. What is the difference between allOf() and anyOf()?

- `allOf()` completes after all supplied futures complete.
- `anyOf()` completes after any supplied future completes.

### Q8. Does allOf() return a list?

No. It returns `CompletableFuture<Void>`. You must collect individual results separately.

### Q9. What happens if one future fails inside allOf()?

The combined future completes exceptionally after all supplied futures complete. It does not automatically cancel the remaining tasks.

### Q10. Difference between exceptionally(), handle(), and whenComplete()?

- `exceptionally()` handles failures and can provide a fallback.
- `handle()` processes both successful and exceptional outcomes and can transform either.
- `whenComplete()` observes the outcome and normally preserves it.

### Q11. What is the difference between get() and join()?

`get()` throws checked exceptions such as `InterruptedException` and `ExecutionException`.

`join()` throws unchecked `CompletionException` for exceptional completion.

### Q12. Can CompletableFuture be completed manually?

Yes. Use `complete()` or `completeExceptionally()`.

### Q13. What is the difference between orTimeout() and completeOnTimeout()?

`orTimeout()` completes exceptionally, whereas `completeOnTimeout()` completes normally with a fallback value.

### Q14. Is CompletableFuture thread-safe?

Its completion and state-management operations are designed for concurrent use. However, objects and mutable data accessed inside callbacks are not automatically thread-safe.

### Q15. Can CompletableFuture be used in Spring Boot?

Yes. It is commonly used for parallel downstream service calls, asynchronous processing, aggregation, and non-blocking request handling in Spring MVC.

### Q16. Can CompletableFuture replace Kafka or message queues?

No. CompletableFuture is primarily an in-process asynchronous computation abstraction. Kafka and message queues provide distributed messaging, persistence, and decoupling across services.

# 33. Final real-world architecture

Consider a product details REST API.

When a client requests product information, the application must retrieve:

- Product details.
- Pricing details.
- Inventory information.
- Customer reviews.
- Delivery information.

These operations are independent and can run concurrently.

Crafting Microservices in Go: A Theoretical Guide - DEV Community

[dev.to](<https://dev.to/mquanit/crafting-microservices-in-go-a-theoretical-guide-1161?utm_source=chatgpt.com>)

A simplified execution model:

Incoming REST request

Product Aggregation Service

Product Service

Pricing Service

Inventory Service

Review Service

Delivery Service

CompletableFuture.allOf()

Wait for required operations

Combine results into ProductResponse

Return REST API response

The actual implementation should also consider partial responses, mandatory versus optional downstream services, timeouts, retries, circuit breakers, and bounded concurrency.

## 34. What should you remember?

The most important concepts can be summarized as follows:

| Requirement | CompletableFuture method |
| --- | --- |
| Execute without return value | `runAsync()` |
| Execute and return value | `supplyAsync()` |
| Transform result | `thenApply()` |
| Consume result | `thenAccept()` |
| Execute next action | `thenRun()` |
| Chain dependent API calls | `thenCompose()` |
| Combine independent API calls | `thenCombine()` |
| Wait for all operations | `allOf()` |
| Wait for any completion | `anyOf()` |
| Recover from failure | `exceptionally()` |
| Handle success and failure | `handle()` |
| Log completion | `whenComplete()` |
| Execute continuation asynchronously | `thenApplyAsync()` |
| Apply timeout | `orTimeout()` |
| Provide timeout fallback | `completeOnTimeout()` |
| Complete manually | `complete()` |

The five most important methods to master first are:

1. `supplyAsync()`
2. `thenApply()`
3. `thenCompose()`
4. `thenCombine()`
5. `allOf()`

Once these five are clear, you can understand most real-world CompletableFuture workflows.

My recommendation for learning: Build one Spring Boot microservice aggregation project that calls three independent REST services concurrently, combines their responses, handles individual failures, implements timeouts, and uses a custom thread pool. This will help connect the Java concepts to practical production development.
