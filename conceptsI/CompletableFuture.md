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
