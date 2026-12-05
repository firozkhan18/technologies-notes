# Project Loom in Java – Complete In-Depth Explanation

Project Loom is an OpenJDK project that aims to make concurrent and highly scalable Java applications easier to develop.

Its primary goal is to simplify concurrency without forcing developers to write complicated asynchronous or callback-based code.

The most important technologies introduced through Project Loom are:

1. Virtual Threads – Lightweight threads managed by the JVM.
2. Structured Concurrency – A way to organize related concurrent tasks as a single unit of work.
3. Scoped Values – A mechanism for sharing immutable contextual data across method calls and threads.

Project Loom also builds on continuations and introduces important JVM runtime changes that make lightweight concurrency possible.

An important distinction:

Project Loom is the broader OpenJDK initiative. Virtual threads became a permanent Java feature in Java 21, while structured concurrency and scoped values have had different preview/incubator release histories.

## 1. Why was Project Loom introduced?

Before Project Loom, Java developers commonly used two approaches to concurrency.

### Approach A: Thread-per-request

java

```java
public void processRequest() {

    User user = userService.getUser();

    Order order = orderService.getOrder();

    Payment payment = paymentService.getPayment();

}
```

A traditional platform thread handles the request.

Problem: If thousands of requests are waiting for databases or external services, thousands of platform threads may be occupied.

### Approach B: Asynchronous programming

Developers started using:

- CompletableFuture
- Reactive programming
- Project Reactor
- Callback-based APIs

Example:

java

```java
CompletableFuture<User> userFuture =
        userService.getUserAsync();

CompletableFuture<Order> orderFuture =
        orderService.getOrderAsync();

userFuture.thenCombine(orderFuture,
        (user, order) -> {
            return process(user, order);
        });
```

This can be efficient, but complex asynchronous business logic can become difficult to understand and debug.

### Project Loom's approach

What if we could write normal sequential Java code while supporting thousands or even millions of concurrent tasks?

That is the central idea.

java

```java
Thread.startVirtualThread(() -> {

    User user = userService.getUser();

    Order order = orderService.getOrder();

    Payment payment = paymentService.getPayment();

    process(user, order, payment);

});
```

The code looks synchronous, but virtual threads allow the JVM to manage blocking operations efficiently.

## 2. The three major building blocks of Project Loom

Thread-Scoped Logging with MDC in Spring Boot: Concepts and Implementation | by Divyapratihast | Medium

1. Virtual Threads

Final – Java 21Lightweight concurrency and scalable thread-per-task programming.

Structured Concurrency with Kotlin coroutines | KINTO Tech Blog | キントテックブログ

2. Structured Concurrency

Preview – Java 27Organizes multiple concurrent tasks into one lifecycle and failure-handling scope.

Java 23’s Scoped Values: Supercharging AI Workloads with Secure Concurrency | by Noah Byteforge | Medium

3. Scoped Values

Final – Java 25Shares immutable contextual data across methods and threads.

Inside.java

+2

Let's understand the two additional concepts beyond virtual threads.

## 3. Structured Concurrency

### Problem without structured concurrency

Imagine an e-commerce application.

When a user opens a product page, you need to fetch:

- Product information.
- Inventory information.
- Customer reviews.

These three operations can execute concurrently.

A traditional approach:

java

```java
ExecutorService executor =
        Executors.newVirtualThreadPerTaskExecutor();

Future<Product> product =
        executor.submit(() -> getProduct());

Future<Inventory> inventory =
        executor.submit(() -> getInventory());

Future<Reviews> reviews =
        executor.submit(() -> getReviews());

Product p = product.get();
Inventory i = inventory.get();
Reviews r = reviews.get();
```

There are potential problems:

- What happens if one task fails?
- What happens if the user cancels the request?
- What happens if one task takes too long?
- How do you ensure all child tasks finish?
- How do you propagate cancellation?

Structured concurrency aims to solve these problems.

### Concept: Parent-child task relationship

Parent Task: Product Request

Child 1

Product

Child 2

Inventory

Child 3

Reviews

Parent waits for and coordinates children

Success, failure, cancellation and completion

The parent owns the lifecycle of its child tasks.

The objective is to prevent child tasks from accidentally outliving the operation that created them.

### Example (Java 25 preview API)

The following illustrates the Java 25 structured concurrency API:

java

```java
Response getProductPage() throws Exception {

    try (var scope = StructuredTaskScope.open()) {

        var product = scope.fork(
            () -> getProduct()
        );

        var inventory = scope.fork(
            () -> getInventory()
        );

        var reviews = scope.fork(
            () -> getReviews()
        );

        scope.join();

        return new Response(
            product.get(),
            inventory.get(),
            reviews.get()
        );
    }
}
```

The exact API is release-sensitive because structured concurrency has undergone multiple preview revisions. This example is for the Java 25 preview API, not a promise of identical Java 27 syntax.

The important concepts are:

- `fork()` starts a child task.
- `join()` coordinates completion.
- Failure and cancellation can be coordinated by the scope's policy.
- Closing the scope enforces its lifecycle rules.

Reference: [JEP 505 – Structured Concurrency](<https://openjdk.org/jeps/505?utm_source=chatgpt.com>).

## 4. Scoped Values

Now consider a different problem.

In enterprise applications, we often need to share contextual information across multiple layers.

For example:

- User ID.
- Request ID.
- Security context.
- Tenant ID.
- Tracing information.

Traditionally, developers use `ThreadLocal`.

java

```java
static ThreadLocal<String> USER_ID =
        new ThreadLocal<>();
```

Set the value:

java

```java
USER_ID.set("USER-101");
```

Read it inside another method:

java

```java
void processRequest() {
    String userId = USER_ID.get();
}
```

But ThreadLocal has drawbacks, particularly when many virtual threads are involved and when data needs to be propagated safely across task boundaries.

### ScopedValue solution

Scoped values provide immutable bindings with a defined lifetime.

Conceptual Java 25 example:

java

```java
private static final ScopedValue<String> USER_ID =
        ScopedValue.newInstance();

public static void main(String[] args) {

    ScopedValue.where(USER_ID, "USER-101")
            .run(() -> processRequest());
}

static void processRequest() {

    System.out.println(USER_ID.get());

}
```

Output:

text

```text
USER-101
```

The binding is available within the scope and is automatically removed when the scope ends.

Unlike ThreadLocal, code inside the scope cannot simply replace the binding.

This is particularly useful for request context propagation.

Reference: [JEP 506 – Scoped Values](<https://openjdk.org/jeps/506?utm_source=chatgpt.com>).

## 5. How the three concepts work together

Let's consider an actual microservices application.

A customer sends a request to:

text

```text
GET /orders/101
```

Your application needs to:

1. Fetch order details.
2. Fetch customer information.
3. Fetch payment information.
4. Combine the results.
5. Return a response.

Here is how the concepts complement each other.

### Project Loom in a microservice

Incoming HTTP Request

Request ID: REQ-101

Scoped Value

Makes request context available

Virtual Thread

Executes request processing

Structured Concurrency

Order

Virtual task

Customer

Virtual task

Payment

Virtual task

Parent coordinates child-task lifecycle and results.

Combined Order Response

The three concepts solve different problems:

| Concept | Problem solved |
| --- | --- |
| Virtual Threads | How can we execute many concurrent tasks efficiently? |
| Structured Concurrency | How can we manage related tasks safely? |
| Scoped Values | How can we share contextual data safely? |

## 6. Project Loom evolution and Java versions

As of December 2026, the important milestones are:

| Java version | Important development |
| --- | --- |
| Java 19 | Virtual threads and structured concurrency incubation/preview |
| Java 21 | Virtual threads finalized |
| Java 21 | Structured concurrency and scoped values preview |
| Java 24 | JEP 491: synchronized monitor pinning improvement |
| Java 25 | Scoped Values finalized |
| Java 25–27 | Structured concurrency continues through previews |

Sources:

Inside.java

+2

## 7. Project Loom vs Reactive Programming

This is particularly important for Spring Boot and microservices developers.

| Area | Project Loom | Reactive programming |
| --- | --- | --- |
| Programming style | Sequential | Declarative/asynchronous |
| Execution | Virtual threads | Event-loop and scheduler-based |
| Blocking code | Efficiently supported | Usually avoided |
| Learning curve | Generally easier | More complex |
| Backpressure | Not automatic | Supported by Reactive Streams |
| Best use | Thread-per-request applications | Streaming and asynchronous pipelines |

Neither approach universally replaces the other.

For example, reactive programming can be useful for streaming large amounts of data with backpressure, while virtual threads are often simpler for conventional request-response services.

## 8. Recommended learning roadmap

If you want to master Project Loom at the JVM and enterprise application level, follow this order:

1. Java concurrency fundamentals
   - Thread lifecycle
   - Synchronization
   - Locks and monitors
   - ExecutorService
   - Thread pools
2. Virtual Thread internals
   - Carrier threads
   - Continuations
   - Stack chunks
   - Mounting and unmounting
   - Scheduler and pinning
3. Structured Concurrency
   - Parent-child task relationships
   - Cancellation
   - Exception propagation
   - Task coordination
4. Scoped Values
   - ThreadLocal comparison
   - Immutable bindings
   - Request context propagation
5. Enterprise integration
   - Spring Boot
   - JDBC
   - REST clients
   - Database connection pools
   - Monitoring and JFR

Official reading:

- [Project Loom – OpenJDK](<https://openjdk.org/projects/loom/?utm_source=chatgpt.com>)
- [JEP 444 – Virtual Threads](<https://openjdk.org/jeps/444?utm_source=chatgpt.com>)
- [JEP 506 – Scoped Values](<https://openjdk.org/jeps/506?utm_source=chatgpt.com>)
- [JEP 491 – Synchronize Virtual Threads without Pinning](<https://openjdk.org/jeps/491?utm_source=chatgpt.com>)

The key takeaway: Project Loom is not simply a feature for creating lightweight threads. Its broader objective is to make concurrent Java programming easier to write, understand, debug and scale, while retaining a familiar sequential programming model.
