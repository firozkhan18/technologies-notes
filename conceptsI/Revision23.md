# Java: Synchronous, Asynchronous, Sequential, Parallel, Concurrent, Blocking, Non-blocking, Bounded and Unbounded

These concepts are extremely important in Java, especially when working with:

- Multithreading and concurrency
- ExecutorService and thread pools
- CompletableFuture
- Spring Boot and REST APIs
- Kafka and message queues
- Reactive programming (WebFlux)
- Database operations and distributed systems

The biggest confusion is that these terms are often used together, even though they describe different aspects of program execution.

Let's understand each concept from basic to advanced, with real-world examples, Java code, and interview scenarios.

# 1. First understand the big picture

Imagine you are working in a restaurant.

A customer places an order, the kitchen prepares food, and the waiter delivers it.

Different questions can be asked:

- Does the customer wait until food is ready? (Synchronous / Asynchronous)
- Does the kitchen prepare orders one by one? (Sequential)
- Can multiple chefs prepare food at the same time? (Parallel)
- Are multiple orders in progress simultaneously? (Concurrent)
- Does the waiter wait for the kitchen? (Blocking / Non-blocking)
- Is there a maximum number of orders allowed? (Bounded / Unbounded)

These are different dimensions of execution.

How these concepts are categorized

Execution relationship- Synchronous
- Asynchronous

Execution arrangement- Sequential
- Concurrent
- Parallel

Waiting behavior- Blocking
- Non-blocking

Resource capacity- Bounded
- Unbounded

An important point: These concepts are not mutually exclusive. A Java application can be asynchronous, concurrent, non-blocking, and bounded at the same time.

# 2. Synchronous execution

## What is synchronous?

Synchronous means the caller waits for the operation to complete before proceeding to the next statement.

In simple words:

Complete task A first, then continue with task B.

### Real-world scenario

You visit a bank counter.

1. You submit a withdrawal request.
2. The bank employee processes your request.
3. You wait until the money is given.
4. Only then do you leave the counter.

This is synchronous behavior.

### Java example

java

```java

public class SynchronousExample {

    public static void task1() {
        System.out.println("Task 1 Started");

        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        System.out.println("Task 1 Completed");
    }

    public static void task2() {
        System.out.println("Task 2 Started");
        System.out.println("Task 2 Completed");
    }

    public static void main(String[] args) {
        task1();
        task2();
    }
}
```

Output:

text

```text
Task 1 Started
(wait 3 seconds)
Task 1 Completed
Task 2 Started
Task 2 Completed
```

### What happens internally?

- Main thread calls `task1()`.
- Main thread executes `task1()`.
- Main thread waits for `Thread.sleep()` to finish.
- `task1()` returns.
- Main thread executes `task2()`.

Only one thread is involved.

### Real-world Java scenario

Suppose a Spring Boot application needs to:

1. Fetch customer details from the database.
2. Fetch the customer's orders.
3. Return the response.

java

```java
public CustomerResponse getCustomer(Long id) {

    Customer customer = customerRepository.findById(id)
        .orElseThrow();

    List<Order> orders =
        orderRepository.findByCustomerId(id);

    return new CustomerResponse(customer, orders);
}
```

The second database call starts only after the first call completes.

This is synchronous execution.

When to use it?

- When the next operation depends on the previous result.
- When the workflow is simple.
- When asynchronous execution would add unnecessary complexity.

# 3. Asynchronous execution

## What is asynchronous?

Asynchronous means the caller starts an operation and can continue doing other work without waiting for that operation to finish.

The result can be handled later through a callback, Future, CompletableFuture, or another mechanism.

Start task A, continue with task B, and handle A's result when it is ready.

### Real-world scenario

You order food through an online application.

1. You place the order.
2. The restaurant starts preparing it.
3. You can continue using your phone.
4. You receive a notification when the food is ready.

You don't need to continuously wait for the restaurant.

### Java example using CompletableFuture

java

```java

import java.util.concurrent.CompletableFuture;

public class AsyncExample {

    public static void main(String[] args) {

        System.out.println("Main Started");

        CompletableFuture<Void> future =
            CompletableFuture.runAsync(() -> {

                System.out.println(
                    "Async Task Started: " +
                    Thread.currentThread().getName()
                );

                try {
                    Thread.sleep(3000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }

                System.out.println("Async Task Completed");
            });

        System.out.println("Main continues executing");

        future.join();

        System.out.println("Main Completed");
    }
}
```

Possible output:

text

```text
Main Started
Main continues executing
Async Task Started: ForkJoinPool.commonPool-worker-1
(wait)
Async Task Completed
Main Completed
```

Notice these two things:

- `runAsync()` submits the task without making the main thread wait for its completion.
- `join()` makes the main thread wait until the asynchronous task finishes.

This is a very important distinction.

An asynchronous operation can become blocking if you explicitly wait for its result.

### Another example: CompletableFuture with a result

java

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {

        return "Customer Details";
    });

future.thenAccept(result -> {
    System.out.println("Received: " + result);
});

System.out.println("Main thread is free");
```

Here:

- `supplyAsync()` starts an asynchronous task.
- `thenAccept()` processes its result when available.
- The main thread does not need to wait for the result.

### Synchronous vs asynchronous

| Synchronous | Asynchronous |
| --- | --- |
| Caller waits for completion | Caller can continue |
| Direct execution flow | Completion handled later |
| Often simpler | Often needs callbacks or futures |
| Can block the caller | Does not necessarily block caller |
| Example: normal method call | Example: `CompletableFuture` |

Important interview point: Asynchronous does not automatically mean parallel.

An asynchronous task may be scheduled to run later on the same thread, or on another thread.

# 4. Sequential execution

## What is sequential execution?

Sequential means operations are executed in a specific order, one after another.

The next operation starts only after the previous operation completes.

### Real-world scenario

A person follows a cooking recipe:

1. Cut vegetables.
2. Heat oil.
3. Add vegetables.
4. Cook the vegetables.
5. Serve the food.

You cannot properly add vegetables before preparing them.

### Java example

java

```java
public class SequentialExample {

    public static void main(String[] args) {

        task("A");
        task("B");
        task("C");
    }

    static void task(String name) {

        System.out.println(name + " Started");

        try {
            Thread.sleep(1000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        System.out.println(name + " Completed");
    }
}
```

Output:

text

```text
A Started
A Completed
B Started
B Completed
C Started
C Completed
```

All operations execute in order.

### Important distinction

Sequential and synchronous are related, but they are not exactly the same.

- Synchronous describes whether the caller waits.
- Sequential describes the order of execution.

You can have sequential asynchronous execution too.

### Sequential asynchronous example

java

```java
CompletableFuture<Void> future =
    CompletableFuture.runAsync(() -> task("A"))
        .thenRunAsync(() -> task("B"))
        .thenRunAsync(() -> task("C"));
```

Here, A, B and C execute in sequence because each dependent stage waits for the previous stage to complete.

They are asynchronous relative to the original caller, but sequential relative to each other.

# 5. Parallel execution

## What is parallel execution?

Parallel means multiple tasks are physically executing at the same time, generally on different CPU cores.

### Real-world scenario

Imagine a restaurant with three chefs:

- Chef 1 prepares pizza.
- Chef 2 prepares pasta.
- Chef 3 prepares burgers.

All three chefs cook simultaneously.

### Java example

java

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class ParallelExample {

    public static void main(String[] args) {

        ExecutorService executor =
            Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 3; i++) {

            int taskId = i;

            executor.submit(() -> {

                System.out.println(
                    "Task " + taskId +
                    " running on " +
                    Thread.currentThread().getName()
                );

                try {
                    Thread.sleep(2000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }

                System.out.println(
                    "Task " + taskId + " completed"
                );
            });
        }

        executor.shutdown();
    }
}
```

Possible output:

text

```text
Task 1 running on pool-1-thread-1
Task 2 running on pool-1-thread-2
Task 3 running on pool-1-thread-3

Task 1 completed
Task 2 completed
Task 3 completed
```

Three different worker threads execute the tasks.

On a machine with multiple available CPU cores, they can execute simultaneously.

Note: Using multiple threads does not guarantee simultaneous CPU execution; actual parallelism depends on available processors and scheduling.

### When is parallelism useful?

- Image processing
- Large data calculations
- Video processing
- Mathematical computations
- Independent batch processing

# 6. Concurrent execution

## What is concurrency?

Concurrency means multiple tasks make progress during overlapping periods of time.

They don't necessarily execute at precisely the same instant.

The CPU may switch between different tasks, allowing all of them to make progress.

### Real-world scenario

One doctor handles three patients:

1. Checks patient A.
2. Sends patient A for an X-ray.
3. While patient A is getting an X-ray, checks patient B.
4. While patient B is undergoing a test, reviews patient A's report.

Multiple workflows are in progress, even though the doctor may only perform one action at a time.

### Java example

java

```java
public class ConcurrentExample {

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Task A: " + i);
            }
        });

        Thread t2 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println("Task B: " + i);
            }
        });

        t1.start();
        t2.start();
    }
}
```

Possible output:

text

```text
Task A: 1
Task B: 1
Task A: 2
Task B: 2
Task B: 3
Task A: 3
...
```

The output order is not guaranteed.

Both threads make progress independently.

### Concurrency vs parallelism

Concurrency: overlapping progress

One CPU switching between tasks (simplified)

Parallelism: simultaneous execution

Two CPU cores executing two tasks

| Concurrency | Parallelism |
| --- | --- |
| Multiple tasks in progress | Multiple tasks executing simultaneously |
| Can happen on one CPU core | Requires multiple processing resources for true simultaneous CPU execution |
| Focuses on task coordination | Focuses on simultaneous execution |
| Useful for I/O-heavy workloads | Useful for CPU-heavy workloads |

Remember: Parallelism is one way to achieve concurrency, but concurrency does not require parallelism.

# 7. Blocking execution

## What is blocking?

Blocking means a thread cannot continue its current execution because it is waiting for some operation to complete.

The thread is effectively unavailable to perform other work until the blocking operation finishes.

### Real-world scenario

Imagine you call a customer care number.

1. You call customer care.
2. You are put on hold.
3. You wait until an agent answers.
4. You cannot proceed with the conversation until the agent responds.

This is blocking behavior.

### Java example

java

```java
public class BlockingExample {

    public static void main(String[] args)
            throws InterruptedException {

        System.out.println("Before sleep");

        Thread.sleep(5000);

        System.out.println("After sleep");
    }
}
```

What happens?

- Main thread starts executing.
- It reaches `Thread.sleep(5000)`.
- Main thread becomes temporarily non-runnable.
- It cannot execute the next statement during that period.
- After five seconds, it becomes eligible to run again.

Output:

text

```text
Before sleep
(wait 5 seconds)
After sleep
```

### Real-world Spring Boot scenario

Consider this API:

java

```java
@GetMapping("/customer/{id}")
public Customer getCustomer(@PathVariable Long id) {

    return restTemplate.getForObject(
        "http://external-service/customer/" + id,
        Customer.class
    );
}
```

Suppose the external service takes 5 seconds to respond.

In a traditional Spring MVC request handled by a servlet thread:

1. Request arrives.
2. A servlet thread executes the controller.
3. It calls the external API.
4. The thread waits for the response.
5. Once the response arrives, execution continues.

The servlet thread is occupied while waiting.

This is blocking I/O.

### Common blocking Java operations

| Operation | Why it blocks |
| --- | --- |
| `Thread.sleep()` | Waits for a specified duration |
| `Thread.join()` | Waits for another thread |
| `Future.get()` | Waits for the result |
| `CompletableFuture.join()` | Waits for completion |
| `BlockingQueue.take()` | Waits until an element is available |
| Synchronous JDBC call | Waits for the database response |
| `synchronized` lock acquisition | May wait for the monitor |

Important: `synchronized` does not always block. It blocks a thread only when another thread holds the required monitor.

# 8. Non-blocking execution

## What is non-blocking?

Non-blocking means a thread does not have to wait for an operation to complete.

If the operation cannot proceed immediately, the thread can return to other work.

When the result becomes available, the application can continue processing it through a callback, event, future, or readiness notification.

### Real-world scenario

Imagine a restaurant using an electronic order notification system.

1. You place an order.
2. The restaurant gives you an order number.
3. You don't stand at the kitchen waiting.
4. You can do other things.
5. When your food is ready, you receive a notification.

This is similar to non-blocking behavior.

### Java example using CompletableFuture

java

```java
import java.util.concurrent.CompletableFuture;

public class NonBlockingExample {

    public static void main(String[] args) {

        System.out.println("Main Started");

        CompletableFuture<String> future =
            CompletableFuture.supplyAsync(() -> {

                try {
                    Thread.sleep(3000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }

                return "Database Result";
            });

        future.thenAccept(result -> {
            System.out.println("Result: " + result);
        });

        System.out.println("Main is doing other work");

        // Demonstration only: keep the process alive
        future.join();
    }
}
```

Possible output:

text

```text
Main Started
Main is doing other work
(wait)
Result: Database Result
```

The main thread does not wait when `supplyAsync()` is called or when `thenAccept()` is registered.

However, `join()` at the end blocks the main thread until completion.

### Important: Non-blocking vs asynchronous

These two terms are related but different.

| Asynchronous | Non-blocking |
| --- | --- |
| Describes how an operation is initiated and completed relative to the caller | Describes whether a thread has to wait |
| Caller can continue without waiting | Thread can continue without waiting |
| Can use blocking operations internally | Designed to avoid waiting on the calling thread |
| Can involve a separate thread | Can use event loops and callbacks |

An asynchronous task can still perform blocking I/O.

For example:

java

```java
CompletableFuture.supplyAsync(() -> {
    return jdbcTemplate.queryForObject(
        "SELECT COUNT(*) FROM customers",
        Integer.class
    );
});
```

This is asynchronous relative to the caller, but the worker thread is still blocked while waiting for JDBC.

Very important interview point:

Asynchronous does not automatically mean non-blocking.

### Java NIO example

Java provides non-blocking I/O through NIO.

For example, `SocketChannel` can be configured for non-blocking mode:

java

```java
SocketChannel channel = SocketChannel.open();

channel.configureBlocking(false);

int bytesRead = channel.read(buffer);
```

If data is not available immediately, `read()` can return zero rather than waiting for data.

This allows the thread to handle other channels or work.

For larger networking applications, Java NIO's `Selector` can monitor multiple channels for readiness.

### Where is non-blocking useful?

- High-concurrency REST APIs
- Chat applications
- Real-time applications
- Network servers
- Event-driven systems
- Applications handling many simultaneous I/O requests

# 9. Bounded execution

## What is bounded?

Bounded means a resource has a predefined maximum limit.

Once that limit is reached, additional work must wait, be rejected, or be handled through some other policy.

### Real-world scenario

Imagine a movie theatre with 100 seats.

- Maximum capacity: 100 people.
- 100 people enter.
- The next person cannot enter until a seat becomes available.

This is a bounded system.

### Java example: Bounded thread pool

java

```java
import java.util.concurrent.*;

public class BoundedExample {

    public static void main(String[] args) {

        ThreadPoolExecutor executor =
            new ThreadPoolExecutor(
                2,                      // Core threads
                2,                      // Maximum threads
                0L,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(3)
            );

        for (int i = 1; i <= 5; i++) {

            int taskId = i;

            executor.submit(() -> {

                System.out.println(
                    "Task " + taskId +
                    " executing on " +
                    Thread.currentThread().getName()
                );

                try {
                    Thread.sleep(3000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
        }

        executor.shutdown();
    }
}
```

Let's understand the configuration:

java

```java
new ThreadPoolExecutor(
    2,  // Core threads
    2,  // Maximum threads
    0L,
    TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(3)
);
```

Thread pool capacity

# 2

Running tasks

Maximum worker threads

# 3

Queued tasks

Maximum waiting tasks

Total accepted tasks at one time: 5

Worker 1

Worker 2

Queue 1

Queue 2

Queue 3

When both workers and all three queue slots are occupied, another task is rejected under the default AbortPolicy.

### What happens when more tasks arrive?

Suppose 10 tasks are submitted.

- 2 tasks execute.
- 3 tasks wait in the queue.
- The remaining submissions are rejected while capacity remains full.

By default, `ThreadPoolExecutor` uses `AbortPolicy`, which throws `RejectedExecutionException`.

### Why is bounded execution important?

Suppose your Spring Boot application receives 50,000 requests.

If you allow unlimited tasks to accumulate:

- Memory usage can grow significantly.
- Response times can increase.
- The application may eventually run out of memory.
- The database or downstream services can become overloaded.

Bounded queues and thread pools help protect system resources.

### Real-world applications

- Thread pools
- Database connection pools
- Kafka consumer configurations
- Message queues
- API rate limiting
- Network connection limits

# 10. Unbounded execution

## What is unbounded?

Unbounded means there is no fixed maximum capacity configured for a particular resource.

It can continue accepting or accumulating work until another limit is reached, such as available memory, operating system resources, or an external limit.

### Real-world scenario

Imagine a shopping mall with no defined maximum customer entry limit.

Customers keep entering.

Initially, everything works.

But eventually:

- Parking becomes full.
- Restaurants become crowded.
- Waiting times increase.
- Resources become exhausted.

This is similar to an unbounded system.

### Java example: Unbounded queue

java

```java
import java.util.concurrent.*;

public class UnboundedQueueExample {

    public static void main(String[] args) {

        ExecutorService executor =
            Executors.newFixedThreadPool(2);

        for (int i = 1; i <= 1000; i++) {

            int taskId = i;

            executor.submit(() -> {

                System.out.println("Task " + taskId);

                try {
                    Thread.sleep(5000);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
        }

        executor.shutdown();
    }
}
```

Here:

java

```java
Executors.newFixedThreadPool(2);
```

Creates:

- 2 worker threads.
- An unbounded `LinkedBlockingQueue` for pending tasks.

That means:

- 2 tasks can execute concurrently.
- Remaining tasks can accumulate in the queue.
- There is no configured queue capacity limit.

If task submission consistently exceeds task completion, the queue can grow until memory becomes a problem.

### Bounded vs unbounded

| Bounded | Unbounded |
| --- | --- |
| Fixed maximum capacity | No configured maximum capacity |
| Controls resource consumption | Can accumulate work |
| Can reject or backpressure work | Usually accepts more work until another limit |
| More predictable resource usage | Risk of resource exhaustion |
| Example: `ArrayBlockingQueue(100)` | Example: `LinkedBlockingQueue` with default constructor |

Important Java interview point:

`Executors.newFixedThreadPool(10)` has a fixed number of worker threads, but it does NOT have a bounded task queue.

This is a very common interview trap.

# 11. Most important: How these concepts work together

Now let's combine everything.

These concepts describe different dimensions, so they can exist together.

For example, consider a Spring Boot application that calls three external services to prepare a customer dashboard.

- Customer service
- Order service
- Payment service

There are multiple ways to implement this.

## Scenario A: Synchronous + Sequential + Blocking

java

```java
public Dashboard getDashboard() {

    Customer customer = customerService.getCustomer();

    Order order = orderService.getOrders();

    Payment payment = paymentService.getPayments();

    return new Dashboard(customer, order, payment);
}
```

Execution:

1. Customer API

Wait until response arrives

2. Order API

Wait until response arrives

3. Payment API

Wait until response arrives

Dashboard returned

Suppose each service takes 2 seconds.

Total time approximately:

$$
2+2+2=6\text{ seconds}
$$

Characteristics:

- Synchronous
- Sequential
- Blocking
- No parallel execution

## Scenario B: Asynchronous + Concurrent + Blocking workers

We can use CompletableFuture.

java

```java
public CompletableFuture<Dashboard> getDashboard() {

    CompletableFuture<Customer> customerFuture =
        CompletableFuture.supplyAsync(
            () -> customerService.getCustomer()
        );

    CompletableFuture<Order> orderFuture =
        CompletableFuture.supplyAsync(
            () -> orderService.getOrders()
        );

    CompletableFuture<Payment> paymentFuture =
        CompletableFuture.supplyAsync(
            () -> paymentService.getPayments()
        );

    return CompletableFuture.allOf(
        customerFuture,
        orderFuture,
        paymentFuture
    ).thenApply(v -> new Dashboard(
        customerFuture.join(),
        orderFuture.join(),
        paymentFuture.join()
    ));
}
```

What happens?

1. All three operations are submitted asynchronously.
2. Each operation can execute independently.
3. The original caller does not need to wait for all three submissions.
4. The results are combined after all three complete.

If each service takes 2 seconds, the total can be approximately 2 seconds, assuming sufficient execution capacity and similar response times.

Characteristics:

- Asynchronous relative to the caller
- Concurrent execution
- Potentially parallel execution
- Blocking I/O inside the worker threads if the service methods use blocking clients

Notice that CompletableFuture does not magically convert blocking HTTP calls into non-blocking HTTP calls.

## Scenario C: Asynchronous + Concurrent + Non-blocking

Suppose you use Spring WebFlux with `WebClient`.

java

```java
public Mono<Dashboard> getDashboard() {

    Mono<Customer> customer =
        webClient.get()
            .uri("/customer")
            .retrieve()
            .bodyToMono(Customer.class);

    Mono<Order> orders =
        webClient.get()
            .uri("/orders")
            .retrieve()
            .bodyToMono(Order.class);

    Mono<Payment> payments =
        webClient.get()
            .uri("/payments")
            .retrieve()
            .bodyToMono(Payment.class);

    return Mono.zip(customer, orders, payments)
        .map(tuple -> new Dashboard(
            tuple.getT1(),
            tuple.getT2(),
            tuple.getT3()
        ));
}
```

Characteristics:

- Asynchronous composition
- Concurrent I/O operations
- Non-blocking I/O when using the appropriate non-blocking client and execution model
- Results combined when all three operations complete

The WebFlux application does not need to dedicate one waiting thread to each network request.

# 12. Complete comparison table

This is the table I recommend remembering for interviews.

| Concept | Meaning | Java example |
| --- | --- | --- |
| Synchronous | Caller waits for operation | Normal method call |
| Asynchronous | Caller can continue without waiting | `CompletableFuture.runAsync()` |
| Sequential | Operations execute in order | A → B → C |
| Parallel | Operations execute simultaneously | Multiple CPU cores |
| Concurrent | Multiple tasks make overlapping progress | Multiple threads |
| Blocking | Thread waits for an operation | `Future.get()` |
| Non-blocking | Thread can continue without waiting | NIO, WebFlux |
| Bounded | Fixed maximum capacity | `ArrayBlockingQueue` |
| Unbounded | No configured maximum capacity | Default `LinkedBlockingQueue` |

# 13. Test your understanding with real-world scenarios

Try answering these questions before looking at the answers.

Java concurrency quiz

0/7 answered

1. A Java method calls another method and waits until it returns. Which concept?

Asynchronous

Synchronous

Parallel

2. Three independent CPU-intensive calculations run on three CPU cores simultaneously. Which concept?

Sequential

Parallel

Blocking

3. A CompletableFuture starts a JDBC query on a worker thread, while the main thread continues. The JDBC worker waits for the database. What is it?

Asynchronous and blocking

Synchronous and non-blocking

Sequential and unbounded

4. A thread pool has 5 workers and an ArrayBlockingQueue of capacity 100. What is bounded?

Only the worker count

Only the queue

Both worker count and queue capacity

5. Two threads take turns executing on one CPU core. Which concept?

Concurrency

Parallelism

Unbounded

6. Executors.newFixedThreadPool(10) is configured. Is its task queue bounded?

Yes

No

7. A program processes tasks A, B, C in order using thenRunAsync(). Which concept describes their dependency order?

Sequential

Parallel

Unbounded

Check answers  Reset

# 14. Important Java interview questions

Here are some questions you should be able to answer confidently.

1. Is asynchronous execution always non-blocking?

No. An asynchronous task can execute blocking JDBC or HTTP operations on a worker thread.

2. Is concurrency the same as parallelism?

No. Concurrency means overlapping progress; parallelism means simultaneous execution.

3. Can synchronous execution be non-blocking?

Yes. For example, a non-blocking operation can return immediately with a status indicating that data is not ready. The caller can continue and check again.

4. Can asynchronous execution be sequential?

Yes. CompletableFuture dependent stages can execute asynchronously but in a defined order.

5. Can a system be concurrent but not parallel?

Yes. Multiple tasks can take turns on a single CPU core.

6. Is CompletableFuture always non-blocking?

No. Methods such as `get()` and `join()` block the calling thread.

7. Is `newFixedThreadPool(10)` bounded?

Its worker count is bounded, but its task queue is unbounded.

8. Why do we use bounded thread pools?

To control resource usage, prevent unlimited task accumulation, and protect downstream services.

# 15. Final understanding: What should you remember?

Think about four independent questions:

1. Who waits?
   - Synchronous / Asynchronous
2. How do tasks progress?
   - Sequential / Concurrent / Parallel
3. Does a thread wait?
   - Blocking / Non-blocking
4. How much work can the system accept?
   - Bounded / Unbounded

## My recommended learning sequence

To understand these concepts deeply in practical Java development, learn them in this order:

1. Java Thread and Runnable
2. Thread lifecycle and `start()` vs `run()`
3. Concurrency vs parallelism
4. ExecutorService and ThreadPoolExecutor
5. BlockingQueue and its implementations
6. Callable and Future
7. CompletableFuture (`thenApply`, `thenCompose`, `thenCombine`, `allOf`)
8. Java synchronized, Lock, volatile and atomic variables
9. Java NIO and non-blocking I/O
10. Spring MVC vs Spring WebFlux

The most important takeaway: Don't treat synchronous/asynchronous, sequential/concurrent/parallel, blocking/non-blocking, and bounded/unbounded as competing alternatives. They answer different questions about how a Java application executes, waits, and manages resources.

---
Here are the answers to questions 1–10 from the explanation:

| No. | Answer |
| --- | --- |
| 1 | Synchronous |
| 2 | Parallel |
| 3 | Asynchronous and Blocking |
| 4 | Both worker count and queue capacity |
| 5 | Concurrency |
| 6 | No — unbounded queue |
| 7 | Sequential |
| 8 | No. Asynchronous execution can still be blocking. |
| 9 | No. Concurrency and parallelism are different. |
| 10 | Yes. Multiple tasks can take turns on a single CPU core. |

Questions 8–10 explained:

- Q8: `CompletableFuture` can execute a blocking JDBC query on another thread. The main thread continues, but the worker thread waits.
- Q9: Concurrency means overlapping progress; parallelism means simultaneous execution.
- Q10: A single CPU core can switch between multiple threads, allowing concurrent execution without parallel execution.

The interactive quiz contained 7 questions; the additional questions 8–10 are answered above.
