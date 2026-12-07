Below is the consolidated guide in a single Markdown document, combining the concepts, practical Java examples, interview questions, and advanced topics.

Java CompletableFuture – Complete Guide

Markdown

Covers Java 8 fundamentals, Java 9+ features, concurrency, exception handling, Spring Boot, and interview preparation.

Writing

# Java CompletableFuture – Complete In-Depth Guide

## Table of Contents

1. What is CompletableFuture?
2. Future vs CompletableFuture
3. Creating CompletableFuture
4. thenApply(), thenAccept() and thenRun()
5. thenCompose() – Chaining asynchronous operations
6. thenCombine() – Combining independent futures
7. allOf() – Waiting for multiple futures
8. anyOf() – Waiting for the first completed future
9. Exception handling
10. thenApply() vs thenApplyAsync()
11. ExecutorService with CompletableFuture
12. get() vs join()
13. Timeout handling
14. Cancellation and manual completion
15. thenAcceptBoth() and runAfterBoth()
16. applyToEither() and acceptEither()
17. Exception handling best practices
18. Spring Boot real-world example
19. Performance considerations
20. Best practices
21. CompletableFuture vs Parallel Streams
22. Interview Questions and Answers
23. Quick Revision Cheat Sheet

---

# 1\. What is CompletableFuture?

`CompletableFuture` is a Java class introduced in Java 8 in the `java.util.concurrent` package.

It represents a result that may not be available immediately but will become available sometime in the future.

It supports:

- Asynchronous execution.
- Non-blocking continuation methods.
- Chaining asynchronous operations.
- Combining multiple futures.
- Exception handling.
- Manual completion.
- Custom thread pool execution.
- Timeout handling.

### Real-world example

Imagine an e-commerce application that needs to fetch:

1. Customer details.
2. Product details.
3. Inventory details.

Assume the operations take:

| Operation | Time |
| --- | --- |
| Customer API | 2 seconds |
| Product API | 3 seconds |
| Inventory API | 2 seconds |

### Sequential execution

text

```text
Customer API: 2 seconds
Product API:  3 seconds
Inventory API: 2 seconds

Total: 7 seconds
```

### Parallel execution

text

```text
Customer API:   ───── 2 seconds
Product API:    ───────── 3 seconds
Inventory API:  ───── 2 seconds

Total: Approximately 3 seconds
```

This assumes independent operations, sufficient execution resources, and no additional bottlenecks.

---

# 2\. Future vs CompletableFuture

Java provides two important abstractions:

- Future
- CompletableFuture

### Future example

java

```java
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<String> future = executor.submit(() -> {
    Thread.sleep(2000);
    return "Hello Java";
});

System.out.println("Doing other work...");

String result = future.get();

System.out.println(result);

executor.shutdown();
```

### Problems with traditional Future

- `get()` blocks the calling thread.
- Difficult to chain asynchronous operations.
- Difficult to combine multiple futures.
- Limited built-in exception handling.
- No convenient callback mechanism.

### CompletableFuture example

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        return "Hello Java";
    });

future.thenAccept(result ->
    System.out.println(result)
);

System.out.println("Main thread continues...");
```

### Comparison

| Feature | Future | CompletableFuture |
| --- | --- | --- |
| Asynchronous execution | Yes | Yes |
| Retrieve result | Yes | Yes |
| Non-blocking callbacks | No | Yes |
| Chain operations | No | Yes |
| Combine futures | No | Yes |
| Exception handling pipeline | Limited | Yes |
| Manual completion | No | Yes |
| Custom executor | Yes | Yes |

**Interview answer:** Future provides a way to retrieve the result of an asynchronous task, whereas CompletableFuture provides additional capabilities to compose, combine, and handle asynchronous operations.

---

# 3\. Creating CompletableFuture

There are four important ways to create a CompletableFuture.

## A. runAsync()

Executes a task asynchronously without returning a result.

java

```java
CompletableFuture<Void> future =
    CompletableFuture.runAsync(() -> {

        System.out.println("Running background task");

        System.out.println(
            Thread.currentThread().getName()
        );
    });

future.join();
```

Return type:

java

```java
CompletableFuture<Void>
```

Use cases:

- Sending notifications.
- Writing audit logs.
- Background processing.
- Sending emails.

## B. supplyAsync()

Executes an asynchronous task and returns a result.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        return "Order processed";
    });

String result = future.join();

System.out.println(result);
```

Return type:

java

```java
CompletableFuture<T>
```

## C. completedFuture()

Creates a future that is already completed.

java

```java
CompletableFuture<String> future =
    CompletableFuture.completedFuture("SUCCESS");

System.out.println(future.join());
```

Useful when you already have a result but want to return it through an asynchronous API.

## D. failedFuture()

Creates an already exceptionally completed future.

Available since Java 9.

java

```java
CompletableFuture<String> future =
    CompletableFuture.failedFuture(
        new RuntimeException("Something went wrong")
    );
```

---

# 4\. thenApply(), thenAccept() and thenRun()

These three methods are extremely important.

## A. thenApply()

Transforms the previous result and returns a new result.

java

```java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApply(number -> number * 2)
        .thenApply(number -> number + 5);

System.out.println(future.join());
```

Output:

text

```text
25
```

Execution:

text

```text
10 → 20 → 25
```

Think of `thenApply()` as the `map()` operation in functional programming.

## B. thenAccept()

Consumes the previous result but doesn't return a meaningful result.

java

```java
CompletableFuture<Void> future =
    CompletableFuture.supplyAsync(() -> "Java")
        .thenAccept(result ->
            System.out.println("Result: " + result)
        );

future.join();
```

Output:

text

```text
Result: Java
```

## C. thenRun()

Executes the next task without receiving the previous result.

java

```java
CompletableFuture<Void> future =
    CompletableFuture.supplyAsync(() -> "Java")
        .thenRun(() ->
            System.out.println("Task completed")
        );

future.join();
```

Output:

text

```text
Task completed
```

### Comparison

| Method | Receives previous result? | Returns result? |
| --- | --- | --- |
| thenApply() | Yes | Yes |
| thenAccept() | Yes | No |
| thenRun() | No | No |

---

# 5\. thenCompose() – Chaining asynchronous operations

One of the most important CompletableFuture concepts.

Suppose you have two asynchronous service calls:

1. Get customer ID.
2. Get customer orders using the customer ID.

java

```java
CompletableFuture<String> getCustomerId() {
    return CompletableFuture.supplyAsync(() -> "C101");
}

CompletableFuture<String> getCustomerOrders(String customerId) {
    return CompletableFuture.supplyAsync(() ->
        "Orders for " + customerId
    );
}
```

## Problem with thenApply()

java

```java
CompletableFuture<CompletableFuture<String>> result =
    getCustomerId()
        .thenApply(id -> getCustomerOrders(id));
```

Why does this happen?

Because `thenApply()` wraps the returned future inside another future.

Result:

java

```java
CompletableFuture<CompletableFuture<String>>
```

## Solution: thenCompose()

java

```java
CompletableFuture<String> result =
    getCustomerId()
        .thenCompose(id -> getCustomerOrders(id));

System.out.println(result.join());
```

Output:

text

```text
Orders for C101
```

`thenCompose()` flattens nested futures.

### Comparison

| thenApply() | thenCompose() |
| --- | --- |
| Transforms a value | Chains asynchronous operations |
| Can produce nested futures | Flattens nested futures |
| Similar to map() | Similar to flatMap() |

**Interview rule:**

- thenApply() → Transform a value.
- thenCompose() → Chain another asynchronous operation.

---

# 6\. thenCombine() – Combining two independent futures

Suppose you need to fetch customer details and account details independently.

java

```java
CompletableFuture<String> customerFuture =
    CompletableFuture.supplyAsync(() -> {
        sleep(2000);
        return "Customer: Rahul";
    });

CompletableFuture<String> accountFuture =
    CompletableFuture.supplyAsync(() -> {
        sleep(3000);
        return "Account: Savings";
    });
```

Combine both results:

java

```java
CompletableFuture<String> result =
    customerFuture.thenCombine(
        accountFuture,
        (customer, account) ->
            customer + " | " + account
    );

System.out.println(result.join());
```

Output:

text

```text
Customer: Rahul | Account: Savings
```

Total execution time is approximately 3 seconds, assuming sufficient execution resources.

### thenCompose() vs thenCombine()

| thenCompose() | thenCombine() |
| --- | --- |
| Dependent operations | Independent operations |
| Second operation depends on first result | Both operations can execute independently |
| Flattens nested futures | Combines two results |

---

# 7\. allOf() – Waiting for multiple futures

Suppose you have five independent API calls.

You want to wait until all of them finish.

java

```java
CompletableFuture<String> f1 =
    CompletableFuture.supplyAsync(() -> "Customer");

CompletableFuture<String> f2 =
    CompletableFuture.supplyAsync(() -> "Product");

CompletableFuture<String> f3 =
    CompletableFuture.supplyAsync(() -> "Payment");

CompletableFuture<String> f4 =
    CompletableFuture.supplyAsync(() -> "Inventory");

CompletableFuture<String> f5 =
    CompletableFuture.supplyAsync(() -> "Shipping");
```

Combine them:

java

```java
CompletableFuture<Void> allFuture =
    CompletableFuture.allOf(f1, f2, f3, f4, f5);

allFuture.join();

System.out.println(f1.join());
System.out.println(f2.join());
System.out.println(f3.join());
System.out.println(f4.join());
System.out.println(f5.join());
```

Important:

java

```java
CompletableFuture<Void>
```

`allOf()` does not automatically return a list of results.

## Collect results into a List

java

```java
List<CompletableFuture<String>> futures =
    List.of(f1, f2, f3, f4, f5);

CompletableFuture<List<String>> result =
    CompletableFuture.allOf(
        futures.toArray(new CompletableFuture[0])
    ).thenApply(v ->
        futures.stream()
            .map(CompletableFuture::join)
            .collect(Collectors.toList())
    );
```

Retrieve the result:

java

```java
List<String> values = result.join();
```

### Important behavior

- Completes when all supplied futures complete.
- If one or more futures fail, the combined future completes exceptionally.
- It does not automatically cancel remaining tasks when one fails.

---

# 8\. anyOf() – Waiting for the first completed future

Imagine you call three different services to retrieve the same information.

You only need the first completed response.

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

CompletableFuture<String> f3 =
    CompletableFuture.supplyAsync(() -> {
        sleep(2000);
        return "Service 3";
    });
```

Use anyOf():

java

```java
CompletableFuture<Object> result =
    CompletableFuture.anyOf(f1, f2, f3);

System.out.println(result.join());
```

Possible output:

text

```text
Service 2
```

### Important points

- Completes when any supplied future completes.
- Returns `CompletableFuture<Object>`.
- The first completion can be successful or exceptional.
- Does not automatically cancel remaining tasks.

### allOf() vs anyOf()

| allOf() | anyOf() |
| --- | --- |
| Waits for all | Waits for any one |
| Returns Void | Returns Object |
| Useful for aggregation | Useful for racing operations |

---

# 9\. Exception handling in CompletableFuture

Exception handling is particularly important in production applications.

Suppose an asynchronous task throws an exception.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Payment failed");
    });
```

Calling:

java

```java
System.out.println(future.join());
```

Throws a `CompletionException` wrapping the original exception.

Java provides three commonly used exception-handling methods.

## A. exceptionally()

Handles an exception and provides a fallback result.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Service unavailable");
    })
    .exceptionally(ex -> {
        System.out.println(ex.getMessage());
        return "DEFAULT VALUE";
    });

System.out.println(future.join());
```

Output:

text

```text
DEFAULT VALUE
```

Use it when you want to recover from an error.

## B. handle()

Handles both success and failure.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "SUCCESS")
    .handle((result, exception) -> {

        if (exception != null) {
            return "FAILED";
        }

        return result;
    });

System.out.println(future.join());
```

The callback receives:

- result: Successful result, or null when the stage failed.
- exception: Failure information, or null on success.

## C. whenComplete()

Used for observing the result or exception without normally changing the outcome.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "SUCCESS")
    .whenComplete((result, exception) -> {

        if (exception != null) {
            System.out.println("Error: " + exception);
        } else {
            System.out.println("Result: " + result);
        }
    });
```

Useful for logging and monitoring.

### Comparison

| Method | Handles success | Handles failure | Can recover? |
| --- | --- | --- | --- |
| exceptionally() | No | Yes | Yes |
| handle() | Yes | Yes | Yes |
| whenComplete() | Yes | Yes | Normally preserves outcome |

Note: If the callback itself throws an exception, the resulting stage can become exceptional even when using `whenComplete()`.

---

# 10\. thenApply() vs thenApplyAsync()

Frequently asked interview question.

## thenApply()

The continuation may execute:

- On the thread that completes the previous future.
- On another thread calling a completion method.

It does not guarantee a separate thread.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        System.out.println(
            Thread.currentThread().getName()
        );
        return "Hello";
    });

CompletableFuture<String> result =
    future.thenApply(value -> {
        System.out.println(
            Thread.currentThread().getName()
        );
        return value.toUpperCase();
    });
```

## thenApplyAsync()

Schedules the continuation asynchronously.

By default, it normally uses `ForkJoinPool.commonPool()`.

java

```java
CompletableFuture<String> result =
    future.thenApplyAsync(value -> {
        System.out.println(
            Thread.currentThread().getName()
        );
        return value.toUpperCase();
    });
```

You can also provide your own executor.

java

```java
ExecutorService executor =
    Executors.newFixedThreadPool(5);

CompletableFuture<String> future =
    CompletableFuture.supplyAsync(
        () -> "hello",
        executor
    );

CompletableFuture<String> result =
    future.thenApplyAsync(
        String::toUpperCase,
        executor
    );
```

### Comparison

| thenApply() | thenApplyAsync() |
| --- | --- |
| Non-async continuation | Asynchronously scheduled continuation |
| May execute on previous completion thread | Uses an executor |
| No executor parameter | Supports custom executor |

### Async method variations

| Normal method | Async method |
| --- | --- |
| thenApply | thenApplyAsync |
| thenAccept | thenAcceptAsync |
| thenRun | thenRunAsync |
| thenCompose | thenComposeAsync |
| thenCombine | thenCombineAsync |
| thenAcceptBoth | thenAcceptBothAsync |
| runAfterBoth | runAfterBothAsync |

Remember: Async means asynchronous scheduling, not necessarily a new thread for every operation.

---

# 11\. ExecutorService with CompletableFuture

By default, most asynchronous methods without an explicit executor use the common ForkJoinPool.

For real applications, you often want to control the thread pool.

java

```java
ExecutorService executor =
    Executors.newFixedThreadPool(10);

CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {

        System.out.println(
            Thread.currentThread().getName()
        );

        return "Task completed";

    }, executor);

System.out.println(future.join());

executor.shutdown();
```

### Why use a custom executor?

- Control the number of threads.
- Separate CPU-intensive tasks from I/O tasks.
- Avoid overloading the common pool.
- Configure application-specific concurrency.

### CPU-bound vs I/O-bound tasks

| CPU-bound | I/O-bound |
| --- | --- |
| Image processing | HTTP calls |
| Complex calculations | Database calls |
| Data compression | File operations |
| Mathematical computations | External API calls |

For CPU-bound work, a pool around the number of available processors is a reasonable starting point.

For I/O-bound work, pool sizing depends on latency, concurrency, connection limits, and workload characteristics.

Don't blindly create a huge thread pool.

---

# 12\. get() vs join()

Both methods retrieve the result of a CompletableFuture.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Java");
```

Using get():

java

```java
String result = future.get();
```

Using join():

java

```java
String result = future.join();
```

### Differences

| get() | join() |
| --- | --- |
| Defined by Future | Defined by CompletableFuture |
| Throws checked exceptions | Throws unchecked exceptions |
| InterruptedException | Does not declare InterruptedException |
| ExecutionException | CompletionException |

Both block the calling thread until the result becomes available.

Important: Just because you're using CompletableFuture doesn't mean your entire application is non-blocking. Calling `get()` or `join()` too early can make the calling thread wait.

---

# 13\. Timeout handling

Java 9 introduced useful timeout methods.

## A. orTimeout()

Completes the future exceptionally if it does not complete within the specified duration.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        sleep(5000);
        return "API Response";
    });

future.orTimeout(2, TimeUnit.SECONDS);

try {
    System.out.println(future.join());
} catch (CompletionException ex) {
    System.out.println("Request timed out");
}
```

Possible output:

text

```text
Request timed out
```

Important: `orTimeout()` affects the same CompletableFuture instance and does not guarantee that the underlying task is interrupted or stopped.

## B. completeOnTimeout()

Completes the future with a default value if it does not complete within the specified duration.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        sleep(5000);
        return "API Response";
    });

future.completeOnTimeout(
    "DEFAULT RESPONSE",
    2,
    TimeUnit.SECONDS
);

System.out.println(future.join());
```

Output:

text

```text
DEFAULT RESPONSE
```

### Comparison

| orTimeout() | completeOnTimeout() |
| --- | --- |
| Completes exceptionally | Completes normally |
| Produces timeout exception | Produces fallback value |
| Useful for failure handling | Useful for fallback handling |

Both methods were introduced in Java 9.

---

# 14\. Cancellation and manual completion

## A. cancel()

Attempts to cancel a future.

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        sleep(5000);
        return "Completed";
    });

boolean cancelled = future.cancel(true);

System.out.println(cancelled);
```

Cancellation completes the future with a cancellation exception.

Important: `CompletableFuture.cancel(true)` does not guarantee interruption of the underlying computation.

## B. complete()

Manually completes a future with a value.

java

```java
CompletableFuture<String> future =
    new CompletableFuture<>();

future.complete("Manually Completed");

System.out.println(future.join());
```

Output:

text

```text
Manually Completed
```

## C. completeExceptionally()

Manually completes a future exceptionally.

java

```java
CompletableFuture<String> future =
    new CompletableFuture<>();

future.completeExceptionally(
    new RuntimeException("Manual failure")
);
```

### Difference

| Method | Behavior |
| --- | --- |
| complete(value) | Completes normally |
| completeExceptionally(ex) | Completes exceptionally |
| cancel(true) | Completes with cancellation |

These methods return false if the future has already completed.

---

# 15\. thenAcceptBoth() and runAfterBoth()

These methods coordinate two independent futures.

## A. thenAcceptBoth()

Consumes results from two futures.

java

```java
CompletableFuture<String> f1 =
    CompletableFuture.supplyAsync(() -> "Customer");

CompletableFuture<String> f2 =
    CompletableFuture.supplyAsync(() -> "Orders");

CompletableFuture<Void> result =
    f1.thenAcceptBoth(f2, (customer, orders) -> {
        System.out.println(customer + " " + orders);
    });

result.join();
```

Output:

text

```text
Customer Orders
```

## B. runAfterBoth()

Executes an action after both futures complete successfully.

java

```java
f1.runAfterBoth(f2, () -> {
    System.out.println("Both tasks completed");
}).join();
```

### Comparison

| thenAcceptBoth() | runAfterBoth() |
| --- | --- |
| Receives both results | Does not receive results |
| Executes after both complete normally | Executes after both complete normally |
| Returns CompletableFuture\<Void\> | Returns CompletableFuture\<Void\> |

---

# 16\. applyToEither() and acceptEither()

These methods work with either of two futures.

## A. applyToEither()

Processes the result of whichever future completes normally first.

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

CompletableFuture<String> result =
    f1.applyToEither(f2, response ->
        "Selected: " + response
    );

System.out.println(result.join());
```

## B. acceptEither()

Consumes the result of whichever future completes normally first.

java

```java
f1.acceptEither(f2, response ->
    System.out.println(response)
).join();
```

### Comparison

| applyToEither() | acceptEither() |
| --- | --- |
| Receives one result | Receives one result |
| Returns transformed result | Returns Void |
| Function | Consumer |

---

# 17\. Exception handling best practices

When working with CompletableFuture in production, follow these practices:

1. Handle exceptions explicitly.
2. Avoid calling join() or get() prematurely.
3. Use exceptionally() for fallback values.
4. Use handle() when success and failure need different processing.
5. Use whenComplete() for logging and monitoring.
6. Configure meaningful timeouts.
7. Use custom executors for blocking operations.
8. Avoid swallowing exceptions silently.
9. Preserve the original cause when wrapping exceptions.
10. Consider cancellation and resource cleanup.

Example:

java

```java
CompletableFuture<String> result =
    CompletableFuture.supplyAsync(() -> {
        return callExternalService();
    }, executor)
    .orTimeout(3, TimeUnit.SECONDS)
    .exceptionally(ex -> {
        log.error("External service failed", ex);
        return "Fallback response";
    });
```

---

# 18\. Spring Boot real-world example

Imagine a Spring Boot dashboard that needs three independent API responses:

- Customer details.
- Order details.
- Payment details.

## Step 1: Configure an Executor

java

```java
@Configuration
public class AsyncConfig {

    @Bean(name = "apiExecutor")
    public Executor apiExecutor() {

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("api-worker-");

        executor.initialize();

        return executor;
    }
}
```

## Step 2: Create a Service

java

```java
@Service
public class DashboardService {

    private final Executor apiExecutor;

    public DashboardService(
        @Qualifier("apiExecutor") Executor apiExecutor
    ) {
        this.apiExecutor = apiExecutor;
    }

    public CompletableFuture<String> getCustomer() {
        return CompletableFuture.supplyAsync(
            () -> "Customer Data",
            apiExecutor
        );
    }

    public CompletableFuture<String> getOrders() {
        return CompletableFuture.supplyAsync(
            () -> "Order Data",
            apiExecutor
        );
    }

    public CompletableFuture<String> getPayments() {
        return CompletableFuture.supplyAsync(
            () -> "Payment Data",
            apiExecutor
        );
    }

    public CompletableFuture<String> getDashboard() {

        CompletableFuture<String> customer =
            getCustomer();

        CompletableFuture<String> orders =
            getOrders();

        CompletableFuture<String> payments =
            getPayments();

        return CompletableFuture.allOf(
            customer, orders, payments
        ).thenApply(v ->
            customer.join() + " | " +
            orders.join() + " | " +
            payments.join()
        );
    }
}
```

## Step 3: Create a REST Controller

java

```java
@RestController
@RequestMapping("/dashboard")
public class DashboardController {

    private final DashboardService service;

    public DashboardController(DashboardService service) {
        this.service = service;
    }

    @GetMapping
    public CompletableFuture<String> getDashboard() {
        return service.getDashboard();
    }
}
```

Request:

text

```text
GET /dashboard
```

Possible response:

text

```text
Customer Data | Order Data | Payment Data
```

### Advantages

- Independent calls can execute concurrently.
- Reduces overall waiting time.
- Allows asynchronous response composition.
- Supports centralized thread pool configuration.

Production considerations:

- Use actual asynchronous HTTP clients when possible.
- Configure connection and request timeouts.
- Handle individual service failures according to business requirements.
- Configure bounded thread pools.
- Monitor thread pool utilization and queue size.
- Consider resilience patterns such as circuit breakers and bulkheads.

---

# 19\. Performance considerations

## A. Avoid blocking calls

Avoid:

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Java");

String result = future.join();
```

when the result could instead be processed using a continuation.

Prefer:

java

```java
CompletableFuture.supplyAsync(() -> "Java")
    .thenApply(String::toUpperCase)
    .thenAccept(System.out::println);
```

## B. Use custom executors

Avoid putting long-running blocking operations into the common ForkJoinPool.

## C. Avoid unnecessary asynchronous tasks

Not every method needs CompletableFuture.

Use it when asynchronous execution or composition provides a real benefit.

## D. Handle timeouts

External API calls should have appropriate timeouts.

## E. Monitor resources

Monitor:

- Active thread count.
- Queue size.
- Task execution time.
- Failure rate.
- Timeout rate.
- External API latency.

---

# 20\. Best practices

1. Use `supplyAsync()` when a task returns a value.
2. Use `runAsync()` when a task does not return a value.
3. Use `thenApply()` for transformations.
4. Use `thenCompose()` for dependent asynchronous operations.
5. Use `thenCombine()` for independent operations.
6. Use `allOf()` to wait for multiple operations.
7. Use `anyOf()` for racing operations.
8. Use `exceptionally()` and `handle()` for error recovery.
9. Use `whenComplete()` for logging.
10. Use custom executors for resource control.
11. Avoid blocking with `get()` and `join()` unnecessarily.
12. Configure timeouts for external operations.
13. Avoid unbounded thread pools and queues.
14. Remember that future cancellation does not guarantee task interruption.

---

# 21\. CompletableFuture vs Parallel Streams

| CompletableFuture | Parallel Stream |
| --- | --- |
| Supports asynchronous task composition | Supports parallel collection processing |
| Can combine independent API calls | Processes collection elements in parallel |
| Supports callbacks | Supports stream operations |
| Supports custom executors | Uses common ForkJoinPool by default |
| Suitable for asynchronous workflows | Suitable for parallel data processing |

### CompletableFuture example

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "API Response");
```

### Parallel Stream example

java

```java
List<Integer> numbers =
    Arrays.asList(1, 2, 3, 4, 5);

numbers.parallelStream()
       .forEach(System.out::println);
```

---

# 22\. Interview Questions and Answers

## Q1. What is CompletableFuture?

CompletableFuture is a Java class that supports asynchronous programming, task composition, result combination, and exception handling.

## Q2. What is the difference between Future and CompletableFuture?

Future provides asynchronous result retrieval. CompletableFuture additionally supports callbacks, chaining, combining operations, manual completion, and exception handling.

## Q3. Difference between thenApply() and thenCompose()?

thenApply() transforms a result.

thenCompose() chains dependent asynchronous operations and flattens nested futures.

## Q4. Difference between thenApply() and thenAccept()?

thenApply() returns a transformed result.

thenAccept() consumes the result without returning a meaningful value.

## Q5. Difference between thenCompose() and thenCombine()?

thenCompose() is used for dependent asynchronous operations.

thenCombine() combines the results of independent asynchronous operations.

## Q6. Difference between allOf() and anyOf()?

allOf() waits for all futures.

anyOf() completes when any one future completes.

## Q7. Difference between get() and join()?

get() throws checked exceptions.

join() throws unchecked CompletionException when the future completes exceptionally.

Both can block.

## Q8. What happens if an exception occurs inside supplyAsync()?

The future completes exceptionally. The exception can be handled using exceptionally(), handle(), or whenComplete().

## Q9. Difference between exceptionally() and handle()?

exceptionally() handles failures and provides a fallback.

handle() processes both successful and exceptional outcomes.

## Q10. Difference between thenApply() and thenApplyAsync()?

thenApply() may execute on the previous completion thread or the calling thread.

thenApplyAsync() schedules the continuation through an executor.

## Q11. How do you provide a custom thread pool?

Pass an Executor to supplyAsync(), runAsync(), or asynchronous continuation methods.

## Q12. How do you implement parallel API calls in Spring Boot?

Create independent CompletableFuture operations, execute them with a configured executor, combine them with allOf() or thenCombine(), and return the resulting future.

## Q13. Difference between CompletableFuture and parallelStream()?

CompletableFuture is designed for asynchronous workflows and task composition.

Parallel streams are designed for parallel data processing.

## Q14. What is runAsync() vs supplyAsync()?

runAsync() executes a Runnable and returns CompletableFuture\<Void\>.

supplyAsync() executes a Supplier and returns CompletableFuture\<T\>.

## Q15. What is whenComplete()?

It observes successful or exceptional completion and normally preserves the original outcome.

## Q16. Can we manually complete a CompletableFuture?

Yes. Use complete() for normal completion and completeExceptionally() for exceptional completion.

## Q17. What is the difference between cancel() and completeExceptionally()?

cancel() completes the future with cancellation.

completeExceptionally() completes the future with the supplied exception.

Neither guarantees that the underlying task is stopped.

## Q18. What is orTimeout()?

It completes a future exceptionally when its timeout expires. Introduced in Java 9.

## Q19. What is completeOnTimeout()?

It completes a future with a fallback value if the timeout expires. Introduced in Java 9.

## Q20. What is the default thread pool used by CompletableFuture?

Most asynchronous methods without an explicit executor use ForkJoinPool.commonPool().

---

# 23\. Quick Revision Cheat Sheet

| Method | Purpose |
| --- | --- |
| runAsync() | Execute without returning a value |
| supplyAsync() | Execute and return a value |
| completedFuture() | Create an already completed future |
| failedFuture() | Create an exceptionally completed future |
| thenApply() | Transform result |
| thenAccept() | Consume result |
| thenRun() | Execute next task |
| thenCompose() | Chain dependent futures |
| thenCombine() | Combine independent futures |
| thenAcceptBoth() | Consume two future results |
| runAfterBoth() | Run after both complete |
| applyToEither() | Transform first normal result |
| acceptEither() | Consume first normal result |
| allOf() | Wait for all futures |
| anyOf() | Complete with first completed future |
| exceptionally() | Recover from exception |
| handle() | Handle success and failure |
| whenComplete() | Observe completion |
| thenApplyAsync() | Schedule asynchronous transformation |
| get() | Retrieve result with checked exceptions |
| join() | Retrieve result with unchecked exceptions |
| orTimeout() | Fail on timeout |
| completeOnTimeout() | Return fallback on timeout |
| complete() | Complete manually |
| completeExceptionally() | Complete with exception |
| cancel() | Attempt cancellation |

---

# Final Interview Preparation Recommendations

Focus on these concepts in particular:

1. **Fundamentals:** Future vs CompletableFuture, runAsync(), supplyAsync().
2. **Chaining:** thenApply(), thenCompose(), thenAccept(), thenRun().
3. **Combining:** thenCombine(), allOf(), anyOf().
4. **Exception handling:** exceptionally(), handle(), whenComplete().
5. **Thread management:** thenApplyAsync(), ExecutorService, ForkJoinPool.
6. **Advanced features:** Timeout handling, cancellation, manual completion.
7. **Real-world application:** Parallel REST API calls in Spring Boot.

The most important distinction to remember:

- `thenApply()` = Transform.
- `thenCompose()` = Chain dependent operations.
- `thenCombine()` = Combine independent operations.
- `allOf()` = Wait for all.
- `anyOf()` = First completed.
- `exceptionally()` = Recover from errors.
- `handle()` = Process success and failure.
- `whenComplete()` = Observe completion.

Understanding these concepts with practical coding experience is the foundation for using CompletableFuture effectively in modern Java applications.

The document is structured as a single Markdown guide and can be copied or saved as `Java-CompletableFuture-Guide.md`.
