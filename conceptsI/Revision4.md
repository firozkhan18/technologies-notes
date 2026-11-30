In Java, Future is an interface in java.util.concurrent that represents the result of an asynchronous task — a task that runs in the background while your main program continues doing other work.

1. Why do we use Future in Java?
Suppose you want to calculate a result in another thread and retrieve it later. Future lets you:

Check whether the task is completed.

Get the result of the task.

Cancel the task.

Check whether the task was cancelled.

2. Simple example of Future in Java
java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) throws Exception {

        ExecutorService executor =
                Executors.newSingleThreadExecutor();

        Future<Integer> future = executor.submit(() -> {
            Thread.sleep(2000);
            return 100;
        });

        System.out.println("Task submitted");

        Integer result = future.get();

        System.out.println("Result: " + result);

        executor.shutdown();
    }
}
Output:

text
Task submitted
(wait for 2 seconds)
Result: 100
How does it work?
Main Thread

Submits a task to ExecutorService

Background Thread

Executes the task and calculates 100

Future.get()

Returns the result, waiting if necessary

3. Important methods of Future
Method

Purpose

get()

Retrieves the result; blocks until available

get(timeout, unit)

Waits for a limited time

isDone()

Checks whether the task has completed

isCancelled()

Checks whether the task was cancelled

cancel(true)

Attempts to cancel the task and interrupt it if running

4. Future vs Runnable vs Callable
Feature

Runnable

Callable

Future

Returns a result

No

Yes

Represents the result

Can throw checked exceptions

No

Yes

get() can throw exceptions

Used for asynchronous tasks

Yes

Yes

Tracks task results and status

Example:

java
Callable<Integer> task = () -> 10;

ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<Integer> future = executor.submit(task);

System.out.println(future.get()); // 10

executor.shutdown();
Here, Callable defines the task, ExecutorService executes it, and Future provides access to its result.

5. Future vs CompletableFuture
Future — suitable for submitting a task and retrieving its result later.

CompletableFuture — supports chaining tasks, combining results, and handling errors asynchronously.

Example using CompletableFuture:

java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {
        CompletableFuture.supplyAsync(() -> 10)
                .thenApply(n -> n * 2)
                .thenAccept(System.out::println);
    }
}
Possible output:

text
20
CompletableFuture is especially useful in modern Java applications when multiple asynchronous operations need to be combined.

Interview tip: Remember that calling future.get() can block the current thread. A regular Future also doesn't provide built-in callback methods for processing results when they become available.

Would you like to learn Future in Java with real-world examples and interview questions, or go deeper into Future vs CompletableFuture?

---

Let's learn Future in Java step by step, with practical examples and interview questions.

I'll start with real-world examples, then cover interview questions and `CompletableFuture`.

## 1. Real-world example of Future

Imagine an e-commerce application fetching an order total from a service. You want to perform the calculation in a background thread and retrieve the result later.

java

```
import java.util.concurrent.*;

public class FutureExample {
    public static void main(String[] args) throws Exception {

        ExecutorService executor =
                Executors.newSingleThreadExecutor();

        Future<Double> future = executor.submit(() -> {
            Thread.sleep(2000); // Simulate processing
            return 2499.50;
        });

        System.out.println("Doing other work...");

        Double total = future.get();

        System.out.println("Order total: " + total);

        executor.shutdown();
    }
}
```

Output:

text

```
Doing other work...
(wait for 2 seconds)
Order total: 2499.5
```

Key point: The task runs in a background thread, but `future.get()` blocks the calling thread until the result is available.

## 2. Important Future methods

java

```
future.isDone(); // Is the task complete?
future.isCancelled(); // Was it cancelled?
future.get(); // Get result; may block
future.get(3, TimeUnit.SECONDS); // Wait at most 3 seconds
future.cancel(true); // Attempt cancellation
```

Note that `cancel(true)` requests interruption of a running task; it does not guarantee that the task stops.

## 3. Future vs CompletableFuture

| Feature | Future | CompletableFuture |
| --- | --- | --- |
| Get result | `get()` | `get()` or `join()` |
| Chain operations | Not built in | `thenApply()` |
| Handle errors | Limited | `exceptionally()` |
| Combine tasks | Not built in | `thenCombine()` |
| Callback processing | Not built in | `thenAccept()` |

Example:

java

```
CompletableFuture<Integer> future =
        CompletableFuture.supplyAsync(() -> 10)
                .thenApply(n -> n * 2)
                .exceptionally(ex -> 0);

System.out.println(future.join()); // 20
```

Here, `supplyAsync()` calculates the value, `thenApply()` transforms it, and `exceptionally()` provides a fallback if an earlier stage fails.

## 4. Java interview questions

1. What is Future in Java?

Future is an interface representing the result of an asynchronous computation. It provides methods to retrieve the result, check completion, and attempt cancellation.

2. Does future.get() block?

Yes. It blocks the calling thread until the result is available or an exception occurs. The timed get() overload waits only for the specified duration.

3. What is the difference between Runnable and Callable?

Runnable.run() returns no result and cannot declare checked exceptions. Callable.call() returns a value and can throw checked exceptions.

4. Can Future return null?

Yes. A task submitted using Callable can return null, and Future.get() then returns null. Runnable tasks submitted through submit typically produce a null result when completed normally.

5. What happens if a Future task throws an exception?

Future.get() throws ExecutionException, whose cause is the exception thrown by the task. InterruptedException and, for timed get(), TimeoutException are also possible.

6. Why use CompletableFuture?

It supports composing asynchronous stages, combining results, and handling errors without manually blocking after every operation.

## 5. Test your understanding

Question: What happens when you call `future.get()` before the background task has finished?

A. It immediately returns `null`.

B. It waits until the result is available.

C. It cancels the task.

D. It starts a new thread.

 Check answer

Next step: The most useful concept to learn after `Future` is how `CompletableFuture` handles multiple asynchronous tasks, such as calling two APIs simultaneously and combining their results.

---

Let's learn `CompletableFuture` in Java with practical examples, especially how it's used in real projects and Java interviews.

## 1. What is CompletableFuture?

`CompletableFuture` is a class introduced in Java 8 that allows you to execute tasks asynchronously, transform results, combine multiple tasks, and handle exceptions.

Imagine your application needs to fetch a user's profile and their orders from two different services. Instead of calling them one after another, you can call both concurrently.

## 2. Example: Run a task asynchronously

java

```
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {

        CompletableFuture<String> future =
            CompletableFuture.supplyAsync(() -> {
                System.out.println("Fetching user...");
                return "Rahul";
            });

        future.thenAccept(name ->
            System.out.println("User: " + name)
        );

        future.join();
    }
}
```

Possible output:

text

```
Fetching user...
User: Rahul
```

Important methods:

- `supplyAsync()` — executes a task that returns a result.
- `runAsync()` — executes a task without returning a result.
- `thenApply()` — transforms the result.
- `thenAccept()` — consumes the result.
- `join()` — waits for completion and returns the result.

## 3. Transform a result using thenApply()

java

```
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApply(n -> n * 2)
        .thenApply(n -> n + 5);

System.out.println(future.join());
```

Output:

text

```
25
```

The flow is:

`supplyAsync()`

## 10

`thenApply(n -> n * 2)`

## 20

`thenApply(n -> n + 5)`

## 25

## 4. Combine two API calls concurrently

Suppose you need user information and order information.

java

```
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {

        CompletableFuture<String> user =
            CompletableFuture.supplyAsync(() -> {
                sleep(2000);
                return "User details";
            });

        CompletableFuture<String> orders =
            CompletableFuture.supplyAsync(() -> {
                sleep(2000);
                return "Order details";
            });

        CompletableFuture<String> combined =
            user.thenCombine(orders,
                (u, o) -> u + " + " + o);

        System.out.println(combined.join());
    }

    static void sleep(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new RuntimeException(e);
        }
    }
}
```

Output:

text

```
User details + Order details
```

Both tasks can run at the same time. Assuming both execute concurrently without other delays, the combined operation takes roughly 2 seconds rather than 4 seconds.

## 5. Important methods for interviews

| Method | Purpose |
| --- | --- |
| `supplyAsync()` | Run a task that returns a value |
| `runAsync()` | Run a task without a result |
| `thenApply()` | Transform a result |
| `thenCompose()` | Chain another asynchronous operation that returns a future |
| `thenCombine()` | Combine two independent results |
| `allOf()` | Wait for multiple futures to complete |
| `anyOf()` | Complete when any one supplied future completes |
| `exceptionally()` | Recover from an exception with a fallback |
| `handle()` | Process either a successful result or an exception |
| `whenComplete()` | Observe the result or exception without replacing the outcome |

## 6. Handle exceptions

java

```
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Something went wrong");
    }).exceptionally(ex -> {
        System.out.println(ex.getMessage());
        return 0;
    });

System.out.println(future.join());
```

Output:

text

```
java.lang.RuntimeException: Something went wrong
0
```

The exception handler supplies `0` as a fallback result. The exact text printed by `ex.getMessage()` can vary depending on the exception wrapper.

## 7. Test your Java knowledge

Question: What is the difference between `thenApply()` and `thenCompose()`?

A. Both methods do exactly the same thing.

B. `thenApply()` transforms a value, while `thenCompose()` chains an operation that returns another CompletionStage.

C. `thenCompose()` is only for exception handling.

D. `thenApply()` always starts a new thread.

 Check answer

## What should you learn next?

Choose a topic, and I'll explain it with code examples and interview questions.

spring Using CompletableFuture in Spring Boot REST APIs

ExecutorService, thread pools, and how tasks execute

Top 15 Future and CompletableFuture interview questions

thenApply vs thenCompose vs thenCombine in depth

---

In Java, Executor is an interface in the java.util.concurrent package that executes tasks. It separates task submission from the mechanism used to run a task (for example, on a new thread or in a thread pool).

1. What is Executor in Java?
Instead of creating threads manually using new Thread(), you can submit a task to an Executor.

Without Executor:

java
Thread t = new Thread(() -> {
    System.out.println("Task is running");
});
t.start();
With Executor:

java
import java.util.concurrent.Executor;

public class Main {
    public static void main(String[] args) {
        Executor executor = Runnable::run;

        executor.execute(() -> {
            System.out.println("Task is running");
        });
    }
}
Note: Runnable::run executes the task on the current thread. An Executor does not necessarily create a new thread.

2. Types of Executor-related interfaces and classes
1. Executor
Basic task execution interface

java
Executor executor = command -> command.run();
executor.execute(() -> System.out.println("Hello"));
2. ExecutorService
Supports task submission, shutdown, and Future results

java
ExecutorService service =
    Executors.newFixedThreadPool(2);

service.submit(() -> System.out.println("Task"));

service.shutdown();
3. ScheduledExecutorService
Runs tasks after a delay or periodically

java
ScheduledExecutorService scheduler =
    Executors.newScheduledThreadPool(1);

scheduler.schedule(
    () -> System.out.println("Delayed task"),
    2, TimeUnit.SECONDS
);

scheduler.shutdown();
3. How ExecutorService works
Main Thread

Submits tasks

ExecutorService

Manages a pool of worker threads

Thread 1

Task A

Thread 2

Task B

The executor can reuse worker threads for multiple tasks, reducing the overhead of creating a new thread for every task.

4. Complete example using a thread pool
java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {

        ExecutorService executor =
                Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 5; i++) {
            int taskId = i;

            executor.execute(() -> {
                System.out.println(
                    "Task " + taskId +
                    " executed by " +
                    Thread.currentThread().getName()
                );
            });
        }

        executor.shutdown();
    }
}
Possible output (the order may vary):

text
Task 1 executed by pool-1-thread-1
Task 2 executed by pool-1-thread-2
Task 3 executed by pool-1-thread-3
Task 4 executed by pool-1-thread-1
Task 5 executed by pool-1-thread-2
Here:

newFixedThreadPool(3) creates a pool configured to use three worker threads.

execute() submits a task without returning a result.

shutdown() stops accepting new tasks while allowing previously submitted tasks to finish.

5. execute() vs submit()
Feature

execute()

submit()

Available in

Executor

ExecutorService

Accepts Runnable

Yes

Yes

Accepts Callable

No

Yes

Returns

Nothing (void)

Future

Retrieve task result

No

Yes, through Future

Handle task exceptions

Generally via uncaught-exception handling

Usually captured in Future

Example of submit() returning a result:

java
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<Integer> future = executor.submit(() -> 10 + 20);

try {
    System.out.println(future.get()); // 30
} catch (Exception e) {
    e.printStackTrace();
} finally {
    executor.shutdown();
}
6. When should you use Executor in Java?
Multithreading: Run multiple tasks concurrently.

Thread pools: Reuse threads rather than creating them repeatedly.

Background processing: Handle tasks such as file processing or API calls.

Scheduled jobs: Execute tasks after a delay or periodically.

Asynchronous results: Use Future to retrieve results from submitted tasks.

Interview tip: Executor is the basic interface, ExecutorService adds lifecycle management and result-producing task submission, and ScheduledExecutorService adds scheduling capabilities.

What would you like to learn next?

Executor vs ExecutorService Executor vs ExecutorService in detail
ThreadPoolExecutor internals and working
Callable, Future, and submit()
Java Executor interview questions
Explain this topic

 The main difference is that `Executor` executes tasks, while `ExecutorService` provides task execution plus lifecycle management, result retrieval, and batch task operations.

Both belong to the `java.util.concurrent` package in Java.

## 1. Executor vs ExecutorService

| Feature | `Executor` | `ExecutorService` |
| --- | --- | --- |
| Type | Interface | Interface extending `Executor` |
| Main purpose | Execute tasks | Manage and execute tasks |
| Method | `execute()` | `execute()`, `submit()`, `invokeAll()`, `invokeAny()` |
| Return result | No | Yes, using `Future` |
| Shutdown support | No built-in shutdown methods | `shutdown()`, `shutdownNow()` |
| Submit `Callable` | No | Yes |
| Wait for termination | No built-in method | `awaitTermination()` |
| Typical use | Simple task execution | Thread pools and asynchronous processing |

The relationship is:

## Executor

execute(Runnable)

extends

## ExecutorService

submit(), shutdown(), invokeAll(), Future

`ExecutorService` extends `Executor`, so every `ExecutorService` is also an `Executor`.

## 2. Example 1: Using Executor

The `Executor` interface has one main method:

java

```
void execute(Runnable command);
```

Example:

java

```
import java.util.concurrent.Executor;

public class Main {
    public static void main(String[] args) {

        Executor executor = command -> {
            new Thread(command).start();
        };

        executor.execute(() -> {
            System.out.println(
                "Running in: " +
                Thread.currentThread().getName()
            );
        });
    }
}
```

Possible output:

text

```
Running in: Thread-0
```

### How it works

1. We create an `Executor` implementation using a lambda expression.
2. We call `execute()` with a `Runnable` task.
3. Our implementation creates a new thread and starts it.

Important: `Executor` itself does not create threads or manage a thread pool. The implementation decides how to execute tasks. For example, it could run a task on the current thread or use a pool of worker threads.

This example demonstrates basic task execution, but it does not provide thread-pool management or shutdown methods.

## 3. Example 2: Using ExecutorService

`ExecutorService` is more powerful because it supports task submission, results, and lifecycle management.

java

```
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {

        ExecutorService service =
                Executors.newFixedThreadPool(2);

        service.execute(() -> {
            System.out.println("Task 1");
        });

        service.execute(() -> {
            System.out.println("Task 2");
        });

        service.shutdown();
    }
}
```

Possible output:

text

```
Task 1
Task 2
```

The order may vary.

### How it works

- `newFixedThreadPool(2)` creates a thread pool configured with two worker threads.
- `execute()` submits tasks for execution.
- The executor can reuse the worker threads for subsequent tasks.
- `shutdown()` rejects new tasks but allows previously submitted tasks to finish.

Unlike our basic `Executor` example, `ExecutorService` provides built-in lifecycle management.

## 4. Key difference: `execute()` vs `submit()`

This is one of the most important differences to understand.

### Using `execute()`

java

```
ExecutorService service =
        Executors.newSingleThreadExecutor();

service.execute(() -> {
    System.out.println("Hello");
});

service.shutdown();
```

- Accepts a `Runnable`.
- Does not return a result.
- Does not provide a `Future` for that task.

### Using `submit()`

java

```
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) throws Exception {

        ExecutorService service =
                Executors.newSingleThreadExecutor();

        try {
            Future<Integer> future =
                    service.submit(() -> 10 + 20);

            System.out.println(future.get()); // 30
        } finally {
            service.shutdown();
        }
    }
}
```

Here, `submit()` returns a `Future<Integer>`. Calling `future.get()` waits for the task to complete and retrieves its result.

| Method | `execute()` | `submit()` |
| --- | --- | --- |
| Accepts `Runnable` | Yes | Yes |
| Accepts `Callable` | No | Yes |
| Returns a `Future` | No | Yes |
| Retrieves result | No | Yes, when the task produces one |
| Task exception | Not captured in a returned `Future` | Captured by the `Future` and rethrown through `get()` as an `ExecutionException` |

Note that `submit(Runnable)` also returns a `Future`, but its result is normally `null` when the task completes successfully.

## 5. Additional methods available in ExecutorService

| Method | Purpose |
| --- | --- |
| `submit()` | Submit a task and get a `Future` |
| `shutdown()` | Stop accepting new tasks and finish submitted tasks |
| `shutdownNow()` | Attempt to stop active tasks and return tasks that have not started |
| `awaitTermination()` | Wait for termination up to a specified time |
| `invokeAll()` | Execute a collection of tasks and return their futures |
| `invokeAny()` | Return the result of one successfully completed task |

For example, waiting for a pool to terminate:

java

```
ExecutorService service =
        Executors.newFixedThreadPool(2);

try {
    service.submit(() -> System.out.println("Task running"));
} finally {
    service.shutdown();

    try {
        if (!service.awaitTermination(
                5, TimeUnit.SECONDS)) {
            service.shutdownNow();
        }
    } catch (InterruptedException e) {
        service.shutdownNow();
        Thread.currentThread().interrupt();
    }
}
```

## 6. Real-world example

Suppose a web application needs to perform three operations:

- Send an email.
- Generate a report.
- Save an audit record.

With `ExecutorService`, these tasks can be submitted to a managed thread pool rather than creating a new thread manually for each task.

java

```
ExecutorService service =
        Executors.newFixedThreadPool(3);

try {
    service.submit(() -> sendEmail());
    service.submit(() -> generateReport());
    service.submit(() -> saveAuditRecord());
} finally {
    service.shutdown();
}
```

The methods above represent application-specific operations. The pool can execute the tasks concurrently, depending on scheduling and resource availability.

## 7\. Which one should you use?

- Use `Executor` when you only need the basic abstraction for executing `Runnable` tasks, or when implementing a simple custom execution strategy.
- Use `ExecutorService` when you need a thread pool, task results, cancellation, batch execution, or explicit lifecycle management.

For most ordinary Java applications that need background task execution, `ExecutorService` is the more practical choice.

Interview answer in one sentence: `Executor` provides the `execute(Runnable)` method for decoupling task submission from execution, whereas `ExecutorService` extends it with lifecycle management, asynchronous task submission through `submit()`, `Future` results, and batch-processing methods.

---
ThreadPoolExecutor internals in Java
ThreadPoolExecutor is the core implementation behind many Java thread pools. It manages a set of worker threads, queues submitted tasks, creates additional threads when needed, and decides what to do when it cannot accept more tasks.

The most important thing to understand is the order in which ThreadPoolExecutor processes a submitted task. This is a frequent Java interview topic.

1. ThreadPoolExecutor class hierarchy
Executor

execute(Runnable)

ExecutorService

submit, shutdown, Future

AbstractExecutorService

Common implementations of submission and batch operations

ThreadPoolExecutor

Worker threads, task queue, rejection policy

You usually interact with it through ExecutorService, while ThreadPoolExecutor implements the actual thread-pool management.

2. Internal architecture
A typical thread pool contains four main components:

1. Task submission

execute(task)

2. ThreadPoolExecutor

Checks pool size and task queue

Worker threads

Execute tasks

Blocking queue

Stores waiting tasks

3. Rejection handler

Handles tasks that cannot be accepted

The executor also maintains configuration and lifecycle state, including the number of worker threads, shutdown status, and the rules for creating or retiring workers.

3. The most important part: How execute() works
When you call:

java
executor.execute(task);
ThreadPoolExecutor follows this decision process.

Submit a task

Are worker threads fewer than corePoolSize?

YES
Create a worker to run the task
NO
Try to enqueue the task
Was the task queued successfully?

YES
Worker picks it up when available
NO
Try creating a worker up to maximumPoolSize; otherwise reject

There is one important qualification: if the executor is shut down, it will reject new tasks. It also rechecks executor state after queueing a task to handle races with shutdown.

The order above is the key behavior:

Create workers up to corePoolSize.

Once at the core size, prefer queueing tasks.

Create workers beyond the core size only when queueing fails, up to maximumPoolSize.

If neither queueing nor worker creation is possible, invoke the rejection handler.

Important interview point: A pool does not normally grow from its core size toward its maximum size before filling the queue. With a typical unbounded queue, it generally never needs to grow beyond the core size.

4. Example: Creating a ThreadPoolExecutor manually
Let's configure every important parameter ourselves.

java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        ThreadPoolExecutor executor =
            new ThreadPoolExecutor(
                2,                      // corePoolSize
                4,                      // maximumPoolSize
                10,                     // keepAliveTime
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(2)
            );

        for (int i = 1; i <= 8; i++) {
            int taskId = i;

            executor.execute(() -> {
                System.out.println(
                    "Task " + taskId + " running on " +
                    Thread.currentThread().getName()
                );
            });
        }

        executor.shutdown();
    }
}
The constructor parameters are:

Parameter

Value

Meaning

corePoolSize

2

Target number of core workers

maximumPoolSize

4

Maximum number of workers

keepAliveTime

10 seconds

Idle-time limit for eligible excess workers

unit

SECONDS

Unit for the keep-alive time

workQueue

Capacity 2

Holds up to two waiting tasks

This executor uses a bounded queue, so it can reach its maximum of four workers when the queue fills.

What happens when eight tasks are submitted?
Assuming no tasks finish while the eight tasks are being submitted, and the executor is running normally:

1–2
Tasks 1–2: Create core workers

Two worker threads are created to execute these tasks.

3–4
Tasks 3–4: Fill the queue

The core workers already exist, so these tasks are queued if the queue has space.

5–6
Tasks 5–6: Grow the pool

The queue is full, so additional workers are created, up to four total.

7–8
Tasks 7–8: Rejection

All four workers exist and the queue is full. The default handler throws RejectedExecutionException for each additional task.

This sequence assumes earlier tasks have not completed during submission. In a real program, timing and scheduling may change the outcome.

Also, the default rejection handler throws an exception. If a rejection occurs inside the loop above, it can interrupt the loop unless the exception is handled.

5. What happens inside a worker thread?
A worker is not usually created and destroyed for every task. It can repeatedly take tasks from the queue and run them.

Conceptually, a worker behaves like this:

java
while (executorIsRunningOrTasksRemain) {
    Runnable task = getNextTaskFromQueue();

    if (task != null) {
        task.run();
    }
}
This is simplified pseudocode, not the actual OpenJDK implementation.

The actual implementation uses an internal Worker class, synchronization, and queue operations to coordinate threads safely.

The lifecycle of a worker looks like this:

Worker starts

Get a task

From initial submission or the work queue

Run task

Execute task.run()

Look for the next task

Repeat while eligible to continue; otherwise the worker exits.

This reuse is why a thread pool is generally more efficient than creating a new thread for every task.

6. Understanding the work queue
The work queue is one of the most important parts of ThreadPoolExecutor. It determines how tasks wait when workers are busy.

Java provides several queue implementations commonly used with thread pools.

Queue

Behavior

Typical use

ArrayBlockingQueue

Bounded queue with fixed capacity

Control pending tasks

LinkedBlockingQueue

Can be bounded or effectively unbounded

General-purpose task buffering

SynchronousQueue

Does not store tasks; hands tasks directly to workers

Direct handoff and cached pools

PriorityBlockingQueue

Orders queued tasks by priority

Priority-based execution

Why queue choice matters
Consider this configuration:

java
new ThreadPoolExecutor(
    2,
    10,
    60,
    TimeUnit.SECONDS,
    new LinkedBlockingQueue<>()
);
Although maximumPoolSize is 10, the effectively unbounded queue generally means the executor will not create more than two workers under ordinary task submission. New tasks are queued after the core workers have been created.

Compare that with:

java
new ThreadPoolExecutor(
    2,
    10,
    60,
    TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(5)
);
Here, once two core workers are running and five tasks are waiting in the queue, the executor can create additional workers, up to ten total.

Interview tip: maximumPoolSize is not a target size. The queueing policy determines when the executor needs to grow beyond corePoolSize.

7. What is keepAliveTime?
keepAliveTime controls how long an idle worker can wait for another task before terminating.

By default, this applies to workers beyond the core pool size. Core threads can also be allowed to time out by calling allowCoreThreadTimeOut(true).

Example:

java
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        2,
        5,
        30,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(10)
    );
Suppose the pool grows to five workers during a burst of activity. When the extra workers become idle, they can terminate after the configured idle period, assuming no new task arrives and the pool remains active.

This helps balance two goals:

Keep enough threads available to handle work.

Avoid retaining unnecessary worker threads indefinitely.

8. What happens when the pool is full? Rejection policies
When the executor cannot create a worker or enqueue a task, it invokes a RejectedExecutionHandler.

Java provides four standard policies:

Policy

Behavior

AbortPolicy

Throws RejectedExecutionException (default)

CallerRunsPolicy

Runs the task in the submitting thread, if the executor has not shut down

DiscardPolicy

Silently discards the rejected task

DiscardOldestPolicy

Removes the oldest queued task and retries submission, if the executor has not shut down

Example using CallerRunsPolicy:

java
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        2,
        4,
        10,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(2),
        new ThreadPoolExecutor.CallerRunsPolicy()
    );
If the pool and queue are full, the submitting thread runs the rejected task instead of immediately throwing an exception.

This can slow down the producer and provide a form of backpressure. However, if the executor has shut down, CallerRunsPolicy does not execute the task.

Choose a rejection policy based on whether tasks can safely be dropped, retried, or run by the submitting thread.

9. How ThreadPoolExecutor manages its internal state
For deeper interviews, there are two implementation details worth knowing.

A. Worker count and run state
In OpenJDK implementations, ThreadPoolExecutor uses an atomic integer named ctl to combine two pieces of information:

The executor's run state, such as running, shutting down, or terminated.

The current worker count.

The implementation packs these into different bit regions of the integer. This allows it to coordinate worker creation and lifecycle transitions efficiently.

You generally do not need to manipulate this field yourself; it is an implementation detail.

B. Synchronization
The executor must handle multiple threads submitting tasks simultaneously. It therefore coordinates state changes, worker creation, queue operations, and shutdown to avoid unsafe races.

For example, if one thread submits a task while another calls shutdown(), the executor must ensure that the task is either accepted under the appropriate rules or rejected. This is one reason its implementation is more involved than a simple collection of threads.

10. What happens during shutdown?
There are two commonly used methods:

shutdown() — stops accepting new tasks and allows previously accepted tasks to finish.

shutdownNow() — attempts to interrupt active tasks and returns tasks that have not started; it cannot guarantee that running tasks will stop.

Example:

java
executor.shutdown();

try {
    if (!executor.awaitTermination(10, TimeUnit.SECONDS)) {
        executor.shutdownNow();
    }
} catch (InterruptedException e) {
    executor.shutdownNow();
    Thread.currentThread().interrupt();
}
awaitTermination() waits for the executor to terminate for the specified period. Tasks should cooperate with interruption if they need to stop promptly.

11. Quick interview revision
1. When does ThreadPoolExecutor create threads beyond corePoolSize?

When a task cannot be queued, and the worker count is still below maximumPoolSize.

2. What happens if an unbounded queue is used?

Tasks are generally queued after core workers are created, so the pool usually does not grow beyond corePoolSize.

3. What is the default rejection policy?

AbortPolicy, which throws RejectedExecutionException.

4. What does keepAliveTime control?

How long eligible idle workers wait for tasks before terminating.

5. Does shutdown() immediately stop running tasks?

No. It rejects new tasks while allowing previously accepted tasks to complete.

The most important takeaway is that ThreadPoolExecutor is driven by the interaction of core worker count, queue capacity, maximum worker count, and rejection policy. Understand those four elements and you will understand most of its behavior in real applications and Java interviews.

---


Firoz Khan <mr.firozkhan1980@gmail.com>
Thu, Oct 29, 4:50 AM
to me

# Executors in Java

In Java, `Executor` and `ExecutorService` are used to execute tasks asynchronously, usually on separate threads. They help manage threads without requiring you to create and manage every thread manually.

Java provides the `Executors` utility class to create different types of thread pools.

## 1. What is `Executors`?

`Executors` is a utility class in the `java.util.concurrent` package that provides factory methods for creating thread pools and executor services.

java

```
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        ExecutorService executor =
                Executors.newFixedThreadPool(2);

        executor.submit(() ->
                System.out.println("Task is running"));

        executor.shutdown();
    }
}
```

Output:

text

```
Task is running
```

Here:

- `Executors.newFixedThreadPool(2)` creates a thread pool with two worker threads.
- `submit()` submits a task for execution.
- `shutdown()` stops accepting new tasks and allows submitted tasks to finish.

## 2. Types of Executors in Java

| Method | Purpose |
| --- | --- |
| `newFixedThreadPool(n)` | Creates a pool with a fixed number of worker threads. |
| `newSingleThreadExecutor()` | Executes tasks sequentially using one worker thread. |
| `newCachedThreadPool()` | Reuses available threads and creates new ones when needed. |
| `newScheduledThreadPool(n)` | Executes tasks after a delay or periodically. |
| `newWorkStealingPool()` | Uses work-stealing to distribute tasks across worker threads. |

## 3. Example: Fixed Thread Pool

java

```
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        ExecutorService executor =
                Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 5; i++) {
            int taskId = i;

            executor.submit(() -> {
                System.out.println(
                    "Task " + taskId + " executed by "
                    + Thread.currentThread().getName()
                );
            });
        }

        executor.shutdown();
    }
}
```

Possible output:

text

```
Task 1 executed by pool-1-thread-1
Task 2 executed by pool-1-thread-2
Task 3 executed by pool-1-thread-3
Task 4 executed by pool-1-thread-1
Task 5 executed by pool-1-thread-2
```

The exact output order can vary because tasks run concurrently. The pool has three worker threads to process five tasks.

## 4. Difference between `Executor`, `ExecutorService`, and `Executors`

| Feature | Meaning |
| --- | --- |
| `Executor` | An interface with the `execute()` method. |
| `ExecutorService` | An interface that adds task submission, result retrieval, and lifecycle management. |
| `Executors` | A utility class that provides factory methods for creating executors. |

A simple way to remember:

- Executor → Executes tasks.
- ExecutorService → Manages task execution and lifecycle.
- Executors → Creates executor implementations.

## 5. `execute()` vs. `submit()`

- `execute(Runnable)` runs a task without returning a result.
- `submit(Runnable)` or `submit(Callable)` submits a task and returns a `Future`, which can be used to retrieve results or check completion.

Example using `Callable`:

java

```
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<Integer> future = executor.submit(() -> 10 + 20);

try {
    System.out.println(future.get()); // 30
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
} catch (ExecutionException e) {
    e.printStackTrace();
}

executor.shutdown();
```

Important: `future.get()` waits until the result is available.

## 6. Important interview point

In production code, choose a bounded thread pool appropriate to your workload. Some `Executors` factory methods use unbounded queues or can create very large numbers of threads, which may cause resource problems. On Java 21 and later, virtual-thread executors are also available for workloads involving many blocking tasks.

What would you like to learn next?

- Thread pool internals and working
- `ExecutorService` vs. `CompletableFuture`
- All executor types with examples
- Java Executor framework interview questions

---

# Java Executors — Complete Guide

This guide covers all major Java Executor concepts, from the basics to thread-pool internals, practical examples, `CompletableFuture`, real-world usage, and interview questions.

## 1. Understanding the Executor framework

Before learning executors, understand why Java needs them.

Normally, you can create a thread manually:

java

```
Thread t = new Thread(() -> {
    System.out.println("Task running");
});
t.start();
```

This works, but creating and managing many threads manually becomes difficult. You must manage thread creation, reuse, shutdown, error handling, and task scheduling.

The Executor framework solves this by separating the task you want to perform from the mechanism that executes it.

Submit tasks

Runnable or Callable

ExecutorService

Accepts and manages tasks

Thread pool

Worker threads execute tasks

Task results

Output, Future, or completion status

## 2. The three most important types

These names are similar, but their purposes differ.

| Type | What it is | Main responsibility |
| --- | --- | --- |
| `Executor` | Interface | Executes a task |
| `ExecutorService` | Interface extending `Executor` | Submits tasks, tracks results, manages shutdown |
| `Executors` | Utility class | Creates executor implementations through factory methods |

Example:

java

```
ExecutorService service =
        Executors.newFixedThreadPool(3);
```

Here, `Executors` creates an implementation of `ExecutorService` with three worker threads.

## 3. Runnable vs. Callable

These are the two most common task types.

### Runnable: does not return a result

java

```
Runnable task = () -> {
    System.out.println("Processing order");
};

ExecutorService pool = Executors.newSingleThreadExecutor();
pool.execute(task);
pool.shutdown();
```

### Callable: returns a result

java

```
Callable<Integer> task = () -> {
    return 100 + 200;
};
```

A `Callable` can return a value and throw checked exceptions. A `Runnable` cannot return a result directly.

## 4. All major types of Executors

### A. `newFixedThreadPool()`

Creates a pool with a fixed number of worker threads.

java

```
ExecutorService pool = Executors.newFixedThreadPool(3);

for (int i = 1; i <= 6; i++) {
    int taskId = i;

    pool.submit(() -> {
        System.out.println(
            "Task " + taskId + " - " +
            Thread.currentThread().getName()
        );
    });
}

pool.shutdown();
```

How it works:

- At most three worker threads execute tasks at the same time.
- Extra tasks wait in a queue.
- Threads can be reused for subsequent tasks.

Use case: Processing orders, handling background jobs, or executing a controlled number of concurrent tasks.

Important: The standard fixed thread pool uses an unbounded work queue, so a large backlog can consume substantial memory.

### B. `newSingleThreadExecutor()`

Executes tasks sequentially using a single worker thread.

java

```
ExecutorService pool = Executors.newSingleThreadExecutor();

pool.submit(() -> System.out.println("Task 1"));
pool.submit(() -> System.out.println("Task 2"));
pool.submit(() -> System.out.println("Task 3"));

pool.shutdown();
```

The tasks execute one at a time in submission order under normal operation.

Use case: Sequential file processing, ordered background updates, or tasks that must not execute concurrently.

### C. `newCachedThreadPool()`

Reuses previously created threads and creates new threads when necessary.

java

```
ExecutorService pool = Executors.newCachedThreadPool();

for (int i = 0; i < 10; i++) {
    pool.submit(() -> {
        System.out.println(Thread.currentThread().getName());
    });
}

pool.shutdown();
```

- Suitable for many short-lived asynchronous tasks.
- Idle threads can be reused.
- Threads that remain idle for a period can be removed.
- It can create a very large number of threads under heavy load.

Use case: Bursty, short-lived tasks when thread growth is understood and controlled.

Avoid it for uncontrolled workloads.

### D. `newScheduledThreadPool()`

Runs tasks after a delay or at recurring intervals.

java

```
ScheduledExecutorService scheduler =
        Executors.newScheduledThreadPool(2);

scheduler.schedule(
    () -> System.out.println("Runs after 3 seconds"),
    3,
    TimeUnit.SECONDS
);

scheduler.scheduleAtFixedRate(
    () -> System.out.println("Periodic task"),
    1,
    5,
    TimeUnit.SECONDS
);
```

The first task runs after approximately three seconds. The periodic task starts after one second and targets a five-second interval.

Two important scheduling methods:

- `scheduleAtFixedRate()` targets a regular start-time cadence.
- `scheduleWithFixedDelay()` waits for the previous execution to finish, then waits the specified delay before starting again.

Use case: Scheduled cleanup, periodic health checks, and background maintenance.

Note: If a periodic task throws an uncaught exception, its subsequent executions are suppressed.

### E. `newWorkStealingPool()`

Uses work-stealing to distribute tasks among worker threads.

java

```
ExecutorService pool = Executors.newWorkStealingPool();

for (int i = 0; i < 10; i++) {
    int taskId = i;

    pool.submit(() -> {
        System.out.println("Processing " + taskId);
    });
}

pool.shutdown();
```

Work-stealing workers can take tasks from other workers' queues when they have spare capacity. This is especially useful for many small, independent tasks.

Use case: CPU-intensive parallel computation, divide-and-conquer algorithms, and workloads suited to the fork/join framework.

It does not guarantee that tasks execute in submission order.

### F. Virtual-thread-per-task executor (Java 21+)

Virtual threads are lightweight threads managed by the Java runtime. They are useful when applications need to run many tasks that spend time waiting on network calls, database operations, or other blocking work.

java

```
try (ExecutorService executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    for (int i = 0; i < 1000; i++) {
        int taskId = i;

        executor.submit(() -> {
            System.out.println("Task " + taskId);
        });
    }
}
```

- Creates a virtual thread for each submitted task.
- Does not reuse a fixed pool of platform threads.
- Is particularly useful for high-concurrency, blocking I/O workloads.
- Does not make CPU-intensive calculations inherently faster.

This API was finalized in Java 21. The try-with-resources block shuts down the executor and waits for its submitted tasks to finish.

## 5. How a thread pool works internally

This is one of the most important interview topics.

Consider:

java

```
ExecutorService pool = Executors.newFixedThreadPool(2);
```

You submit five tasks. Conceptually:

Task submission

T1 · T2 · T3 · T4 · T5

Work queue

T3

T4

T5

Worker 1

T1

Worker 2

T2

As workers finish, they take more tasks from the queue.

A standard `ThreadPoolExecutor` uses several important concepts:

- Core pool size: The target number of core worker threads.
- Maximum pool size: The maximum number of worker threads allowed.
- Work queue: Holds tasks waiting for execution.
- Keep-alive time: Controls when excess idle workers can be removed.
- Rejected execution handler: Defines what happens when a task cannot be accepted.

The general task-handling sequence for `ThreadPoolExecutor` is:

1. Create worker threads until the core pool size is reached.
2. If core workers are busy, try to enqueue the task.
3. If the queue cannot accept the task, create additional workers up to the maximum pool size.
4. If neither queuing nor creating a worker is possible, reject the task according to the configured rejection policy.

One subtle but important detail: queue choice matters. With an unbounded queue, a pool often queues additional tasks rather than growing beyond its core size, making the maximum pool size ineffective for normal growth.

## 6. Creating a custom ThreadPoolExecutor

For more control, create a pool directly rather than relying on a factory method.

java

```
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {
        ThreadPoolExecutor pool = new ThreadPoolExecutor(
            2, // core threads
            4, // maximum threads
            30, // keep-alive duration
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(10),
            new ThreadPoolExecutor.CallerRunsPolicy()
        );

        try {
            for (int i = 0; i < 20; i++) {
                int id = i;

                pool.submit(() -> {
                    System.out.println("Task " + id);
                });
            }
        } finally {
            pool.shutdown();
        }
    }
}
```

This pool has two core workers, can grow to four workers, and has a queue capacity of ten.

`CallerRunsPolicy` runs a rejected task on the submitting thread while the executor is running, providing a basic form of backpressure. Once the executor is shut down, this policy does not execute the rejected task.

In real applications, choose pool sizes and queue capacities based on workload, latency requirements, and resource limits.

## 7. `execute()` vs. `submit()`

Both methods submit work, but they handle results and exceptions differently.

| Feature | `execute()` | `submit()` |
| --- | --- | --- |
| Accepts | `Runnable` | `Runnable` or `Callable` |
| Returns | `void` | `Future` |
| Gets a result | No | Yes, with `Callable` |
| Captures task exceptions in a `Future` | No | Yes |
| Can cancel through returned `Future` | No | Yes |

Example:

java

```
ExecutorService pool = Executors.newSingleThreadExecutor();

try {
    pool.execute(() -> {
        System.out.println("Executed");
    });

    Future<Integer> result = pool.submit(() -> 10 + 20);

    System.out.println(result.get()); // 30
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
} catch (ExecutionException e) {
    System.out.println("Task failed: " + e.getCause());
} finally {
    pool.shutdown();
}
```

Remember that `Future.get()` blocks until the task completes or fails.

## 8. Understanding Future

A `Future` represents the result of a task that may not have finished yet.

java

```
ExecutorService pool = Executors.newSingleThreadExecutor();

try {
    Future<String> future = pool.submit(() -> {
        Thread.sleep(1000);
        return "Data loaded";
    });

    System.out.println("Task submitted");

    String result = future.get();
    System.out.println(result);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
} catch (ExecutionException e) {
    System.out.println(e.getCause());
} finally {
    pool.shutdown();
}
```

Output:

text

```
Task submitted
Data loaded
```

The first line can appear before the task finishes. The call to `get()` waits for the result.

Useful `Future` methods:

- `get()` — waits for and retrieves the result.
- `isDone()` — checks whether the task completed, including exceptionally or by cancellation.
- `cancel(true)` — attempts to cancel the task and interrupt its executing thread if appropriate.
- `isCancelled()` — checks whether the task was cancelled.

Cancellation is cooperative: interrupting a thread does not forcibly terminate code that ignores interruption.

## 9. ExecutorService vs. CompletableFuture

`ExecutorService` manages the execution of tasks. `CompletableFuture` supports asynchronous computations and chaining dependent operations.

Example using `CompletableFuture`:

java

```
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {
        ExecutorService pool = Executors.newFixedThreadPool(2);

        try {
            CompletableFuture<String> future =
                CompletableFuture
                    .supplyAsync(() -> "Hello", pool)
                    .thenApply(value -> value + " Java")
                    .thenApply(String::toUpperCase);

            System.out.println(future.join());
        } finally {
            pool.shutdown();
        }
    }
}
```

Output:

text

```
HELLO JAVA
```

Here's the difference:

| `ExecutorService` | `CompletableFuture` |
| --- | --- |
| Submits and manages tasks | Composes asynchronous stages |
| `submit()`, `execute()` | `supplyAsync()`, `thenApply()`, `thenCompose()` |
| `Future.get()` retrieves results | `thenApply()` transforms results |
| Can manage a custom thread pool | Can use a custom executor or default async executor |

By default, many `CompletableFuture` async methods use the common fork/join pool when no executor is supplied. For blocking I/O, consider providing a suitable executor explicitly.

## 10. `shutdown()` vs. `shutdownNow()`

Correctly managing executor lifecycle is essential.

java

```
pool.shutdown();
```

- Rejects new tasks.
- Allows previously submitted tasks to complete.

java

```
pool.shutdownNow();
```

- Attempts to interrupt running tasks.
- Returns tasks that were awaiting execution.
- Does not guarantee that running tasks stop immediately.

A graceful shutdown pattern:

java

```
pool.shutdown();

try {
    if (!pool.awaitTermination(10, TimeUnit.SECONDS)) {
        pool.shutdownNow();

        if (!pool.awaitTermination(10, TimeUnit.SECONDS)) {
            System.out.println("Pool did not terminate");
        }
    }
} catch (InterruptedException e) {
    pool.shutdownNow();
    Thread.currentThread().interrupt();
}
```

`awaitTermination()` waits for termination for the specified period. It does not initiate shutdown by itself.

## 11. Real-world project example

Imagine an e-commerce application that processes an order. After the customer places an order, the application needs to:

- Save the order.
- Send a confirmation email.
- Update inventory.
- Notify a shipping service.

Some operations may be independent and suitable for asynchronous execution.

java

```
import java.util.concurrent.*;

public class OrderService {
    private final ExecutorService executor =
            Executors.newFixedThreadPool(4);

    public void processOrder() {
        saveOrder();

        executor.submit(() -> sendEmail());
        executor.submit(() -> updateInventory());
        executor.submit(() -> notifyShipping());
    }

    private void saveOrder() {
        System.out.println("Order saved");
    }

    private void sendEmail() {
        System.out.println("Email sent");
    }

    private void updateInventory() {
        System.out.println("Inventory updated");
    }

    private void notifyShipping() {
        System.out.println("Shipping notified");
    }

    public void close() {
        executor.shutdown();
    }
}
```

This illustrates task submission, but a production implementation needs additional safeguards:

- Decide which operations must succeed before returning an order confirmation.
- Handle exceptions from asynchronous tasks.
- Use timeouts and retry policies where appropriate.
- Ensure critical tasks are not silently lost if the application shuts down.
- Avoid submitting dependent operations as if they were independent.

Important: `submit()` captures exceptions in its returned `Future`. If the application ignores that `Future`, failures can go unnoticed. Store and inspect futures, or use an appropriate completion and error-handling strategy.

## 12. Common mistakes to avoid

- Forgetting `shutdown()`: The application may remain alive because executor worker threads are still running.
- Using an unbounded queue: A backlog can consume excessive memory.
- Using too many threads: Excessive context switching and resource contention can hurt performance.
- Calling `Future.get()` immediately: This can make supposedly asynchronous code behave synchronously.
- Ignoring exceptions: Submitted tasks can fail without the caller noticing unless the failure is observed.
- Assuming interruption stops a task: Task code should handle interruption correctly.
- Sharing mutable data without synchronization: Multiple worker threads can introduce race conditions.

## 13. Java Executor interview questions

1. What is the difference between Executor and ExecutorService?

Executor defines execute(Runnable). ExecutorService extends it with task submission, Futures, shutdown, and lifecycle methods.

2. What happens when you submit 100 tasks to a fixed pool of 5 threads?

At most five tasks execute simultaneously. The remaining tasks normally wait in the pool's unbounded work queue.

3. Why does newFixedThreadPool use an unbounded queue?

It allows the pool to maintain a fixed number of workers while queuing excess tasks. The trade-off is potentially unbounded memory growth.

4. What is the difference between execute() and submit()?

execute() returns void. submit() returns a Future and captures task exceptions in that Future.

5. What happens if a task throws an exception?

With submit(), the exception is captured and reported through Future.get() as an ExecutionException. With execute(), an uncaught task exception may reach the worker's uncaught-exception handling; the precise behavior depends on the executor and task wrapper.

6. Can a thread pool reuse threads?

Yes. Workers generally execute multiple tasks over their lifetime, reducing the overhead of repeatedly creating platform threads.

7. What is the difference between shutdown() and shutdownNow()?

shutdown() stops accepting new tasks and lets submitted tasks finish. shutdownNow() attempts to interrupt active tasks and returns queued tasks that have not started.

8. When should virtual threads be used?

They are useful for large numbers of concurrent tasks that spend substantial time waiting, especially blocking I/O. They do not inherently speed up CPU-bound work.

9. What is a rejection policy?

It determines how a ThreadPoolExecutor handles a task it cannot accept, such as AbortPolicy, CallerRunsPolicy, DiscardPolicy, or DiscardOldestPolicy.

10. What is the difference between scheduleAtFixedRate() and scheduleWithFixedDelay()?

Fixed rate targets a recurring start-time schedule. Fixed delay waits for each execution to finish before starting the delay countdown.

## 14\. Quick revision sheet

| Concept | Remember |
| --- | --- |
| `Executors` | Factory methods for creating executors |
| `ExecutorService` | Task submission and lifecycle management |
| `Runnable` | Task without a direct return value |
| `Callable` | Task that returns a value |
| `Future` | Represents a pending or completed result |
| `ThreadPoolExecutor` | Configurable worker pool and task queue |
| `ScheduledExecutorService` | Delayed and periodic tasks |
| `CompletableFuture` | Asynchronous computation and chaining |
| Virtual threads | Lightweight threads for high-concurrency workloads |
| `shutdown()` | Graceful executor shutdown |

### The most important concept to master

Understand how `ThreadPoolExecutor` combines core threads, maximum threads, the work queue, and rejection policies. These explain much of the behavior of Java's executor framework and frequently appear in interviews.

Learn the basics first, then practice implementing a bounded thread pool, retrieving task results with `Future`, handling failures, and chaining asynchronous operations with `CompletableFuture`.

---

# CompletableFuture in Java — In-Depth Guide with Real-World Scenarios

`CompletableFuture` is one of the most useful features in Java for building asynchronous, concurrent applications. It lets you run tasks in the background, combine results from multiple services, chain dependent operations, handle failures, and avoid blocking threads unnecessarily.

We'll learn it from the fundamentals to real-world backend scenarios, using Java code similar to what you might write in Spring Boot, e-commerce, banking, or microservices applications.

## 1. What problem does CompletableFuture solve?

Imagine an e-commerce application needs to display an order details page. It must fetch:

- Order information from the order service.
- Customer information from the customer service.
- Shipping information from the shipping service.

Suppose each service takes 500 ms.

### Approach A: Synchronous calls

Order

500 ms

Customer

500 ms

Shipping

500 ms

Total: approximately 1,500 ms

### Approach B: Asynchronous parallel calls

All three calls start independently

Order

500 ms

Customer

500 ms

Shipping

500 ms

Total: approximately 500 ms

These times are illustrative, not guaranteed. Parallel execution can approach the slowest individual call's duration, provided the calls are independent and sufficient resources are available.

That is where `CompletableFuture` helps.

## 2. What is CompletableFuture?

`CompletableFuture<T>` is a Java class that represents a computation whose result may become available later.

It supports:

- Running work asynchronously.
- Transforming a result.
- Chaining dependent tasks.
- Combining independent tasks.
- Handling exceptions.
- Waiting for multiple tasks to finish.
- Completing a result manually when needed.

It implements both `Future<T>` and `CompletionStage<T>`.

A basic example:

java

```
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {
        CompletableFuture<String> future =
            CompletableFuture.supplyAsync(() -> {
                return "Order fetched";
            });

        System.out.println(future.join());
    }
}
```

Output:

text

```
Order fetched
```

Here, `supplyAsync()` schedules a computation that returns a value. `join()` waits for that value if necessary.

One important distinction:

- `supplyAsync()` returns a value.
- `runAsync()` runs a task without returning a value.

java

```
CompletableFuture<Void> future =
    CompletableFuture.runAsync(() -> {
        System.out.println("Sending notification");
    });

future.join();
```

By default, these asynchronous methods usually use the common `ForkJoinPool`. In a backend application, you often want to provide an explicitly configured executor, particularly for blocking network or database calls.

## 3. The most important CompletableFuture methods

Learn these methods first. Most real-world use cases are combinations of them.

| Method | Purpose | Typical use |
| --- | --- | --- |
| `supplyAsync()` | Run a task that returns a result | Fetch customer details |
| `runAsync()` | Run a task without a result | Send a notification |
| `thenApply()` | Transform a result | Convert an entity to a DTO |
| `thenCompose()` | Chain another asynchronous operation | Fetch an order, then fetch its customer |
| `thenCombine()` | Combine two independent results | Combine customer and order data |
| `allOf()` | Wait for all futures | Wait for multiple service calls |
| `anyOf()` | Complete when any supplied future completes | Use the first completed response |
| `exceptionally()` | Recover from an exception with a fallback | Return a default recommendation |
| `handle()` | Process either success or failure | Convert outcomes to a response object |
| `whenComplete()` | Observe success or failure | Logging and metrics |
| `orTimeout()` | Fail if completion takes too long | Enforce a response deadline |
| `completeOnTimeout()` | Supply a fallback on timeout | Return cached/default data |

Let's explore them using practical scenarios.

## 4. `thenApply()` — Transform a result

Real-world scenario: An order service returns an order amount, and you need to calculate the amount including tax.

java

```
CompletableFuture<Double> totalFuture =
    CompletableFuture
        .supplyAsync(() -> 1000.0)
        .thenApply(amount -> amount * 1.18);

System.out.println(totalFuture.join());
```

Output:

text

```
1180.0
```

Conceptually:

`1000 → calculate tax → 1180`

`thenApply()` receives the previous result and returns a transformed value.

It is similar to `map()` in the Stream API, but operates on a future's eventual result.

You can also chain transformations:

java

```
CompletableFuture<String> future =
    CompletableFuture
        .supplyAsync(() -> " java ")
        .thenApply(String::trim)
        .thenApply(String::toUpperCase)
        .thenApply(s -> "Hello " + s);

System.out.println(future.join());
```

Output: `Hello JAVA`

Important: `thenApply()` does not automatically create a new asynchronous task on a separate thread. A non-async continuation may execute on the thread completing the previous stage or another thread that attaches it, depending on timing.

Use `thenApplyAsync()` when you explicitly want the transformation scheduled asynchronously.

## 5. `thenCompose()` — Chain dependent asynchronous calls

This is one of the most important concepts to understand.

Real-world scenario: Fetch an order, then use the customer ID from that order to fetch customer information.

The second operation depends on the first.

java

```
CompletableFuture<Order> orderFuture =
    CompletableFuture.supplyAsync(
        () -> orderService.getOrder(101)
    );

CompletableFuture<Customer> customerFuture =
    orderFuture.thenCompose(order ->
        CompletableFuture.supplyAsync(
            () -> customerService.getCustomer(
                order.getCustomerId()
            )
        )
    );
```

Here, `Order` and `Customer` are illustrative application classes, and `orderService` and `customerService` represent your service implementations.

Why use `thenCompose()`?

The callback itself returns a `CompletableFuture<Customer>`. `thenCompose()` flattens that nested asynchronous operation into one `CompletableFuture<Customer>`.

Without it, using `thenApply()` would produce a nested type:

java

```
CompletableFuture<CompletableFuture<Customer>>
```

With `thenCompose()`:

java

```
CompletableFuture<Customer>
```

Remember this rule:

- `thenApply()` — transform a value.
- `thenCompose()` — chain a future-producing operation.

## 6. `thenCombine()` — Combine independent asynchronous calls

Real-world scenario: A product page needs product details and inventory status. Neither call depends on the other.

java

```
CompletableFuture<Product> productFuture =
    CompletableFuture.supplyAsync(
        () -> productService.getProduct(10)
    );

CompletableFuture<Inventory> inventoryFuture =
    CompletableFuture.supplyAsync(
        () -> inventoryService.getInventory(10)
    );

CompletableFuture<ProductPage> pageFuture =
    productFuture.thenCombine(
        inventoryFuture,
        (product, inventory) ->
            new ProductPage(product, inventory)
    );
```

The combiner runs when both results are available.

Product API

Inventory API

thenCombine()

Product + inventory

Product page response

If both calls take 400 ms and run concurrently, the combined result may be ready in approximately 400 ms, plus overhead, rather than 800 ms.

This is useful for dashboards, product pages, account summaries, and API aggregation services.

## 7. `allOf()` — Wait for multiple tasks

Real-world scenario: An employee dashboard needs attendance, payroll, and leave information.

java

```
CompletableFuture<Attendance> attendance =
    CompletableFuture.supplyAsync(
        () -> attendanceService.getAttendance(1)
    );

CompletableFuture<Payroll> payroll =
    CompletableFuture.supplyAsync(
        () -> payrollService.getPayroll(1)
    );

CompletableFuture<LeaveInfo> leave =
    CompletableFuture.supplyAsync(
        () -> leaveService.getLeaveInfo(1)
    );

CompletableFuture<Void> all =
    CompletableFuture.allOf(attendance, payroll, leave);

all.join();

Attendance a = attendance.join();
Payroll p = payroll.join();
LeaveInfo l = leave.join();
```

`allOf()` returns a `CompletableFuture<Void>`, not a list of results.

It completes when all supplied futures complete. If one or more fail, the aggregate future completes exceptionally after all supplied futures have completed.

For typed results, you can collect the values afterward:

java

```
CompletableFuture<List<Object>> results =
    CompletableFuture.allOf(attendance, payroll, leave)
        .thenApply(v -> List.of(
            attendance.join(),
            payroll.join(),
            leave.join()
        ));
```

This last example uses `Object` because the three result types differ. In production, a dedicated dashboard DTO is generally better.

Key distinction: `allOf()` coordinates completion; it does not itself retrieve or combine the individual values.

## 8. `anyOf()` — Use whichever result completes first

Real-world scenario: Your application has two equivalent read replicas and wants to use the first completed response.

java

```
CompletableFuture<String> serverA =
    CompletableFuture.supplyAsync(
        () -> fetchFromServerA()
    );

CompletableFuture<String> serverB =
    CompletableFuture.supplyAsync(
        () -> fetchFromServerB()
    );

CompletableFuture<Object> fastest =
    CompletableFuture.anyOf(serverA, serverB);

System.out.println(fastest.join());
```

`anyOf()` completes with the result of whichever future completes first, whether successfully or exceptionally.

Be careful: it does not guarantee the first successful response. If server A fails first, the aggregate may fail even if server B later succeeds.

Also, completing `anyOf()` does not automatically cancel the other operation. For a production hedged-request implementation, explicitly consider cancellation, deadlines, duplicate load, and whether both requests are safe to issue.

## 9. Exception handling — `exceptionally()`, `handle()`, and `whenComplete()`

Production applications must account for service failures, database errors, timeouts, and invalid data.

### A. `exceptionally()` — Recover with a fallback

Suppose a recommendation service fails. You want to display popular products instead.

java

```
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Recommendation API failed");
    }).exceptionally(ex -> {
        System.out.println("Error: " + ex.getMessage());
        return "Popular products";
    });

System.out.println(future.join());
```

The future completes normally with the fallback value if the recovery callback succeeds.

Typical use cases include:

- Default recommendations.
- Optional profile information.
- Noncritical analytics.
- A fallback response for a nonessential service.

Avoid returning a fake success for critical operations, such as payments, just to keep the pipeline running.

### B. `handle()` — Process both success and failure

java

```
CompletableFuture<String> result =
    CompletableFuture.supplyAsync(() -> fetchCustomer())
        .handle((value, ex) -> {
            if (ex != null) {
                return "Customer unavailable";
            }
            return value;
        });
```

The callback receives the result and the exception. It can map either outcome into a new value.

Use this when both success and failure need to be converted into a common response.

### C. `whenComplete()` — Observe the outcome

java

```
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> fetchCustomer())
        .whenComplete((value, ex) -> {
            if (ex != null) {
                System.err.println("Customer fetch failed");
            } else {
                System.out.println("Customer fetch succeeded");
            }
        });
```

`whenComplete()` is useful for logging, tracing, and metrics. It generally preserves the original outcome unless the callback itself throws an exception, in which case the resulting stage can fail with that exception.

### Quick comparison

| Method | Main purpose | Can recover with a new value? |
| --- | --- | --- |
| `exceptionally()` | Handle failure | Yes |
| `handle()` | Transform success or failure | Yes |
| `whenComplete()` | Observe the outcome | Not its primary purpose |

## 10. Timeouts — Avoid waiting forever

Real-world scenario: A third-party payment status service is slow. Your application needs a deadline rather than waiting indefinitely.

Java 9+ provides `orTimeout()` and `completeOnTimeout()`.

### Option A: `orTimeout()`

java

```
CompletableFuture<String> paymentStatus =
    CompletableFuture.supplyAsync(
        () -> paymentService.getStatus()
    ).orTimeout(2, TimeUnit.SECONDS);
```

If the future has not completed within two seconds, it completes exceptionally with a timeout exception.

### Option B: `completeOnTimeout()`

java

```
CompletableFuture<String> recommendations =
    CompletableFuture.supplyAsync(
        () -> recommendationService.getRecommendations()
    ).completeOnTimeout(
        "Default recommendations",
        2,
        TimeUnit.SECONDS
    );
```

If the deadline is reached first, the future completes normally with the fallback value.

Important details:

- These methods affect the future on which they are called.
- They do not necessarily stop the underlying HTTP request, database query, or running computation.
- Configure real network and database timeouts as well.
- A timeout fallback is appropriate only if the business operation permits it.

## 11. Custom Executor — Essential for backend applications

By default, methods such as `supplyAsync()` typically use `ForkJoinPool.commonPool()` when no executor is specified.

This can be a poor fit for blocking I/O tasks if the common pool is also needed for other work.

For example, if many tasks block while waiting for remote HTTP responses, you may want a dedicated executor with explicit resource limits.

java

```
import java.util.concurrent.*;

public class CustomerService {
    private final ExecutorService ioExecutor =
        new ThreadPoolExecutor(
            10,
            20,
            60,
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(200),
            new ThreadPoolExecutor.CallerRunsPolicy()
        );

    public CompletableFuture<String> getCustomer() {
        return CompletableFuture.supplyAsync(
            () -> callRemoteCustomerApi(),
            ioExecutor
        );
    }

    private String callRemoteCustomerApi() {
        // Make an HTTP request using a client
        // configured with connection and read timeouts.
        return "Customer data";
    }

    public void close() {
        ioExecutor.shutdown();
    }
}
```

This is an illustrative executor configuration, not a universal recommendation. Choose pool size, queue capacity, rejection policy, and request deadlines according to expected traffic and latency.

In a Spring application, the executor is usually configured as a managed bean and shut down by the application lifecycle rather than by each service instance.

## 12. Complete real-world scenario: E-commerce order aggregation

Let's build a more realistic example.

When a user opens an order details page, the application must retrieve:

- Order details.
- Customer details.
- Shipping details.

The order ID is known, but customer and shipping calls depend on the order data. Therefore, the correct flow is:

1. Fetch the order.
2. Once the order is available, fetch customer and shipping data concurrently.
3. Combine the results into a single response.
4. Handle failures and enforce a deadline.

The following is a standalone Java example that demonstrates the structure without requiring a real database or HTTP service.

java

```

import java.util.concurrent.*;

public class OrderAggregationDemo {

    record Order(int id, int customerId, String shippingId) {}
    record Customer(int id, String name) {}
    record Shipping(String id, String status) {}
    record OrderDetails(
        Order order,
        Customer customer,
        Shipping shipping
    ) {}

    private final ExecutorService ioExecutor =
        Executors.newFixedThreadPool(10);

    public CompletableFuture<OrderDetails> getOrderDetails(int id) {
        return CompletableFuture
            .supplyAsync(() -> fetchOrder(id), ioExecutor)

            .thenCompose(order -> {
                CompletableFuture<Customer> customerFuture =
                    CompletableFuture.supplyAsync(
                        () -> fetchCustomer(order.customerId()),
                        ioExecutor
                    );

                CompletableFuture<Shipping> shippingFuture =
                    CompletableFuture.supplyAsync(
                        () -> fetchShipping(order.shippingId()),
                        ioExecutor
                    );

                return customerFuture.thenCombine(
                    shippingFuture,
                    (customer, shipping) ->
                        new OrderDetails(order, customer, shipping)
                );
            })

            .orTimeout(3, TimeUnit.SECONDS);
    }

    private Order fetchOrder(int id) {
        return new Order(id, 20, "SHIP-100");
    }

    private Customer fetchCustomer(int id) {
        return new Customer(id, "Asha");
    }

    private Shipping fetchShipping(String id) {
        return new Shipping(id, "IN_TRANSIT");
    }

    public void close() {
        ioExecutor.shutdown();
    }

    public static void main(String[] args) {
        OrderAggregationDemo service = new OrderAggregationDemo();

        try {
            OrderDetails details =
                service.getOrderDetails(101).join();

            System.out.println(details);
        } catch (CompletionException ex) {
            System.err.println("Unable to load order details");
        } finally {
            service.close();
        }
    }
}
```

The sample uses Java records, available since Java 16. The CompletableFuture APIs used here are available in Java 9+ except that `orTimeout()` requires Java 9 or later; the records require Java 16+.

### What happens in this example?

Fetch order

supplyAsync()

thenCompose()

Order provides customerId and shippingId

Fetch customer

Fetch shipping

thenCombine()

Build OrderDetails

This pattern is useful for backend-for-frontend services, dashboards, API gateways, and microservice aggregation.

One production consideration: if the customer call fails, the combined result will also fail. If customer information is optional, you could apply a fallback to that branch before combining it.

## 13. Spring Boot integration

In a Spring Boot application, define an executor as a bean rather than creating a new thread pool for every request.

For example:

java

```
@Configuration
public class AsyncConfig {

    @Bean("ioExecutor")
    public Executor ioExecutor() {
        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("io-");
        executor.initialize();

        return executor;
    }
}
```

Then inject and use it:

java

```
@Service
public class ProductService {

    private final Executor ioExecutor;

    public ProductService(
            @Qualifier("ioExecutor") Executor ioExecutor) {
        this.ioExecutor = ioExecutor;
    }

    public CompletableFuture<String> getProduct() {
        return CompletableFuture.supplyAsync(
            () -> callProductApi(),
            ioExecutor
        );
    }

    private String callProductApi() {
        return "Product data";
    }
}
```
---
Here is your content formatted as a Markdown document. You can save it as CompletableFuture-In-Depth-Guide.md.

Writing
CompletableFuture in Java — In-Depth Guide with Real-World Scenarios
CompletableFuture is one of the most useful features in Java for building asynchronous, concurrent applications. It lets you run tasks in the background, combine results from multiple services, chain dependent operations, handle failures, and avoid blocking threads unnecessarily.

This guide covers the fundamentals through real-world backend scenarios, using Java code similar to what you might write in Spring Boot, e-commerce, banking, or microservices applications.

1. What Problem Does CompletableFuture Solve?
Imagine an e-commerce application needs to display an order details page. It must fetch:

Order information from the order service.
Customer information from the customer service.
Shipping information from the shipping service.
Suppose each service takes 500 ms.

Approach A: Synchronous Calls
text
Order     → 500 ms
Customer  → 500 ms
Shipping  → 500 ms

Total: approximately 1,500 ms
Approach B: Asynchronous Parallel Calls
text
Order     → 500 ms ┐
Customer  → 500 ms ├── Run concurrently
Shipping  → 500 ms ┘

Total: approximately 500 ms
These times are illustrative, not guaranteed. Parallel execution can approach the slowest individual call's duration, provided the calls are independent and sufficient resources are available.

That is where CompletableFuture helps.

2. What Is CompletableFuture?
CompletableFuture<T> is a Java class that represents a computation whose result may become available later.

It supports:

Running work asynchronously.
Transforming a result.
Chaining dependent tasks.
Combining independent tasks.
Handling exceptions.
Waiting for multiple tasks to finish.
Completing a result manually when needed.
It implements both Future<T> and CompletionStage<T>.

Basic Example
java
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {
        CompletableFuture<String> future =
            CompletableFuture.supplyAsync(() -> "Order fetched");

        System.out.println(future.join());
    }
}
Output:

text
Order fetched
Here, supplyAsync() schedules a computation that returns a value. join() waits for that value if necessary.

supplyAsync() vs. runAsync()
supplyAsync() runs a task that returns a result.
runAsync() runs a task without returning a result.
java
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {
        CompletableFuture<Void> future =
            CompletableFuture.runAsync(() -> {
                System.out.println("Sending notification");
            });

        future.join();
    }
}
By default, these asynchronous methods usually use the common ForkJoinPool. In backend applications, you often want to provide an explicitly configured executor, particularly for blocking network or database calls.

3. The Most Important CompletableFuture Methods
Method	Purpose	Typical use
supplyAsync()	Run a task that returns a result	Fetch customer details
runAsync()	Run a task without a result	Send a notification
thenApply()	Transform a result	Convert an entity to a DTO
thenCompose()	Chain another asynchronous operation	Fetch an order, then its customer
thenCombine()	Combine two independent results	Combine customer and order data
allOf()	Wait for all futures	Wait for multiple service calls
anyOf()	Complete when any supplied future completes	Race multiple responses
exceptionally()	Recover from an exception with a fallback	Return default recommendations
handle()	Process either success or failure	Convert outcomes to a response
whenComplete()	Observe success or failure	Logging and metrics
orTimeout()	Fail if completion takes too long	Enforce a response deadline
completeOnTimeout()	Supply a fallback on timeout	Return cached/default data
4. thenApply() — Transform a Result
Scenario: An order service returns an order amount, and you need to calculate the amount including tax.

java
import java.util.concurrent.CompletableFuture;

public class Main {
    public static void main(String[] args) {
        CompletableFuture<Double> totalFuture =
            CompletableFuture
                .supplyAsync(() -> 1000.0)
                .thenApply(amount -> amount * 1.18);

        System.out.println(totalFuture.join());
    }
}
Output:

text
1180.0
Conceptually:

text
1000 → Calculate tax → 1180
thenApply() receives the previous result and returns a transformed value.

It is similar to map() in the Stream API, but operates on a future's eventual result.

Chaining Transformations
java
CompletableFuture<String> future =
    CompletableFuture
        .supplyAsync(() -> " java ")
        .thenApply(String::trim)
        .thenApply(String::toUpperCase)
        .thenApply(s -> "Hello " + s);

System.out.println(future.join());
Output:

text
Hello JAVA
Important: thenApply() does not automatically create a new asynchronous task on a separate thread. A non-async continuation may execute on the thread completing the previous stage or another thread that attaches it, depending on timing.

Use thenApplyAsync() when you explicitly want the transformation scheduled asynchronously.

5. thenCompose() — Chain Dependent Asynchronous Calls
This is one of the most important concepts to understand.

Scenario: Fetch an order, then use the customer ID from that order to fetch customer information.

The second operation depends on the first.

java
CompletableFuture<Order> orderFuture =
    CompletableFuture.supplyAsync(
        () -> orderService.getOrder(101)
    );

CompletableFuture<Customer> customerFuture =
    orderFuture.thenCompose(order ->
        CompletableFuture.supplyAsync(
            () -> customerService.getCustomer(
                order.getCustomerId()
            )
        )
    );
Here, Order and Customer are illustrative application classes, and orderService and customerService represent your service implementations.

Why Use thenCompose()?
The callback returns a CompletableFuture<Customer>. thenCompose() flattens that nested asynchronous operation into one CompletableFuture<Customer>.

Without it, using thenApply() would produce a nested type:

java
CompletableFuture<CompletableFuture<Customer>>
With thenCompose():

java
CompletableFuture<Customer>
Remember this rule:

thenApply() — transform a value.
thenCompose() — chain a future-producing operation.
6. thenCombine() — Combine Independent Asynchronous Calls
Scenario: A product page needs product details and inventory status. Neither call depends on the other.

java
CompletableFuture<Product> productFuture =
    CompletableFuture.supplyAsync(
        () -> productService.getProduct(10)
    );

CompletableFuture<Inventory> inventoryFuture =
    CompletableFuture.supplyAsync(
        () -> inventoryService.getInventory(10)
    );

CompletableFuture<ProductPage> pageFuture =
    productFuture.thenCombine(
        inventoryFuture,
        (product, inventory) ->
            new ProductPage(product, inventory)
    );
The combiner runs when both results are available.

text
Product API ──────┐
                  ├── thenCombine() → Product page response
Inventory API ────┘
If both calls take 400 ms and run concurrently, the combined result may be ready in approximately 400 ms, plus overhead, rather than 800 ms.

This is useful for dashboards, product pages, account summaries, and API aggregation services.

7. allOf() — Wait for Multiple Tasks
Scenario: An employee dashboard needs attendance, payroll, and leave information.

java
CompletableFuture<Attendance> attendance =
    CompletableFuture.supplyAsync(
        () -> attendanceService.getAttendance(1)
    );

CompletableFuture<Payroll> payroll =
    CompletableFuture.supplyAsync(
        () -> payrollService.getPayroll(1)
    );

CompletableFuture<LeaveInfo> leave =
    CompletableFuture.supplyAsync(
        () -> leaveService.getLeaveInfo(1)
    );

CompletableFuture<Void> all =
    CompletableFuture.allOf(attendance, payroll, leave);

all.join();

Attendance a = attendance.join();
Payroll p = payroll.join();
LeaveInfo l = leave.join();
allOf() returns a CompletableFuture<Void>, not a list of results.

It completes when all supplied futures complete. If one or more fail, the aggregate future completes exceptionally after all supplied futures have completed.

Collecting Results After allOf()
java
CompletableFuture<List<Object>> results =
    CompletableFuture.allOf(attendance, payroll, leave)
        .thenApply(v -> List.of(
            attendance.join(),
            payroll.join(),
            leave.join()
        ));
This example uses Object because the three result types differ. In production, a dedicated dashboard DTO is generally better.

Key distinction: allOf() coordinates completion; it does not itself retrieve or combine the individual values.

8. anyOf() — Use Whichever Result Completes First
Scenario: Your application has two equivalent read replicas and wants to use the first completed response.

java
CompletableFuture<String> serverA =
    CompletableFuture.supplyAsync(
        () -> fetchFromServerA()
    );

CompletableFuture<String> serverB =
    CompletableFuture.supplyAsync(
        () -> fetchFromServerB()
    );

CompletableFuture<Object> fastest =
    CompletableFuture.anyOf(serverA, serverB);

System.out.println(fastest.join());
anyOf() completes with the result of whichever future completes first, whether successfully or exceptionally.

Be careful: it does not guarantee the first successful response. If server A fails first, the aggregate may fail even if server B later succeeds.

Also, completing anyOf() does not automatically cancel the other operation. For a production hedged-request implementation, explicitly consider cancellation, deadlines, duplicate load, and whether both requests are safe to issue.

9. Exception Handling
Production applications must account for service failures, database errors, timeouts, and invalid data.

A. exceptionally() — Recover with a Fallback
Suppose a recommendation service fails. You want to display popular products instead.

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Recommendation API failed");
    }).exceptionally(ex -> {
        System.out.println("Error: " + ex.getMessage());
        return "Popular products";
    });

System.out.println(future.join());
The future completes normally with the fallback value if the recovery callback succeeds.

Typical use cases include:

Default recommendations.
Optional profile information.
Noncritical analytics.
A fallback response for a nonessential service.
Avoid returning a fake success for critical operations, such as payments, just to keep the pipeline running.

B. handle() — Process Both Success and Failure
java
CompletableFuture<String> result =
    CompletableFuture.supplyAsync(() -> fetchCustomer())
        .handle((value, ex) -> {
            if (ex != null) {
                return "Customer unavailable";
            }
            return value;
        });
The callback receives the result and the exception. It can map either outcome into a new value.

Use this when both success and failure need to be converted into a common response.

C. whenComplete() — Observe the Outcome
java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> fetchCustomer())
        .whenComplete((value, ex) -> {
            if (ex != null) {
                System.err.println("Customer fetch failed");
            } else {
                System.out.println("Customer fetch succeeded");
            }
        });
whenComplete() is useful for logging, tracing, and metrics. It generally preserves the original outcome unless the callback itself throws an exception, in which case the resulting stage can fail with that exception.

Quick Comparison
Method	Main purpose	Can recover with a new value?
exceptionally()	Handle failure	Yes
handle()	Transform success or failure	Yes
whenComplete()	Observe the outcome	Not its primary purpose
10. Timeouts — Avoid Waiting Forever
Scenario: A third-party payment status service is slow. Your application needs a deadline rather than waiting indefinitely.

Java 9+ provides orTimeout() and completeOnTimeout().

Option A: orTimeout()
java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.TimeUnit;

CompletableFuture<String> paymentStatus =
    CompletableFuture.supplyAsync(
        () -> paymentService.getStatus()
    ).orTimeout(2, TimeUnit.SECONDS);
If the future has not completed within two seconds, it completes exceptionally with a timeout exception.

Option B: completeOnTimeout()
java
CompletableFuture<String> recommendations =
    CompletableFuture.supplyAsync(
        () -> recommendationService.getRecommendations()
    ).completeOnTimeout(
        "Default recommendations",
        2,
        TimeUnit.SECONDS
    );
If the deadline is reached first, the future completes normally with the fallback value.

Important details:

These methods affect the future on which they are called.
They do not necessarily stop the underlying HTTP request, database query, or running computation.
Configure real network and database timeouts as well.
A timeout fallback is appropriate only if the business operation permits it.
11. Custom Executor — Essential for Backend Applications
By default, methods such as supplyAsync() typically use ForkJoinPool.commonPool() when no executor is specified.

This can be a poor fit for blocking I/O tasks if the common pool is also needed for other work.

For example, if many tasks block while waiting for remote HTTP responses, you may want a dedicated executor with explicit resource limits.

java
import java.util.concurrent.*;

public class CustomerService {
    private final ExecutorService ioExecutor =
        new ThreadPoolExecutor(
            10,
            20,
            60,
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(200),
            new ThreadPoolExecutor.CallerRunsPolicy()
        );

    public CompletableFuture<String> getCustomer() {
        return CompletableFuture.supplyAsync(
            this::callRemoteCustomerApi,
            ioExecutor
        );
    }

    private String callRemoteCustomerApi() {
        // Make an HTTP request using a client
        // configured with connection and read timeouts.
        return "Customer data";
    }

    public void close() {
        ioExecutor.shutdown();
    }
}
This is an illustrative executor configuration, not a universal recommendation. Choose pool size, queue capacity, rejection policy, and request deadlines according to expected traffic and latency.

In a Spring application, the executor is usually configured as a managed bean and shut down by the application lifecycle rather than by each service instance.

12. Complete Real-World Scenario: E-Commerce Order Aggregation
Let's build a more realistic example.

When a user opens an order details page, the application must retrieve:

Order details.
Customer details.
Shipping details.
The order ID is known, but customer and shipping calls depend on the order data.

The flow is:

Fetch the order.
Once the order is available, fetch customer and shipping data concurrently.
Combine the results into a single response.
Handle failures and enforce a deadline.
The following is a standalone Java example that demonstrates the structure without requiring a real database or HTTP service.

java
import java.util.concurrent.*;

public class OrderAggregationDemo {

    record Order(int id, int customerId, String shippingId) {}
    record Customer(int id, String name) {}
    record Shipping(String id, String status) {}

    record OrderDetails(
        Order order,
        Customer customer,
        Shipping shipping
    ) {}

    private final ExecutorService ioExecutor =
        Executors.newFixedThreadPool(10);

    public CompletableFuture<OrderDetails> getOrderDetails(int id) {
        return CompletableFuture
            .supplyAsync(() -> fetchOrder(id), ioExecutor)

            .thenCompose(order -> {
                CompletableFuture<Customer> customerFuture =
                    CompletableFuture.supplyAsync(
                        () -> fetchCustomer(order.customerId()),
                        ioExecutor
                    );

                CompletableFuture<Shipping> shippingFuture =
                    CompletableFuture.supplyAsync(
                        () -> fetchShipping(order.shippingId()),
                        ioExecutor
                    );

                return customerFuture.thenCombine(
                    shippingFuture,
                    (customer, shipping) ->
                        new OrderDetails(order, customer, shipping)
                );
            })

            .orTimeout(3, TimeUnit.SECONDS);
    }

    private Order fetchOrder(int id) {
        return new Order(id, 20, "SHIP-100");
    }

    private Customer fetchCustomer(int id) {
        return new Customer(id, "Asha");
    }

    private Shipping fetchShipping(String id) {
        return new Shipping(id, "IN_TRANSIT");
    }

    public void close() {
        ioExecutor.shutdown();
    }

    public static void main(String[] args) {
        OrderAggregationDemo service = new OrderAggregationDemo();

        try {
            OrderDetails details =
                service.getOrderDetails(101).join();

            System.out.println(details);
        } catch (CompletionException ex) {
            System.err.println("Unable to load order details");
        } finally {
            service.close();
        }
    }
}
The sample uses Java records, available since Java 16. The CompletableFuture APIs used here are available in Java 9+; orTimeout() requires Java 9 or later, while records require Java 16+.

What Happens in This Example?
text
Fetch order
    |
supplyAsync()
    |
thenCompose()
    |
    ├── Fetch customer
    |
    └── Fetch shipping
             |
        thenCombine()
             |
     Build OrderDetails
This pattern is useful for backend-for-frontend services, dashboards, API gateways, and microservice aggregation.

Production consideration: If the customer call fails, the combined result will also fail. If customer information is optional, you could apply a fallback to that branch before combining it.

13. Spring Boot Integration
In a Spring Boot application, define an executor as a bean rather than creating a new thread pool for every request.

Configure the Executor
java
import java.util.concurrent.Executor;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;

@Configuration
public class AsyncConfig {

    @Bean("ioExecutor")
    public Executor ioExecutor() {
        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("io-");
        executor.initialize();

        return executor;
    }
}
Inject and Use It
java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.Executor;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Service;

@Service
public class ProductService {

    private final Executor ioExecutor;

    public ProductService(
            @Qualifier("ioExecutor") Executor ioExecutor) {
        this.ioExecutor = ioExecutor;
    }

    public CompletableFuture<String> getProduct() {
        return CompletableFuture.supplyAsync(
            this::callProductApi,
            ioExecutor
        );
    }

    private String callProductApi() {
        return "Product data";
    }
}
This works independently of Spring's @Async annotation. You can use CompletableFuture directly for composition and explicit executor selection.

For real HTTP calls, use an HTTP client configured with connection and request timeouts. Avoid blocking a request thread indefinitely just because the future itself has a timeout.

14. Common Mistakes in Real Projects
Mistake 1: Using thenApply() Instead of thenCompose()
Incorrect when the callback returns a future:

java
CompletableFuture<CompletableFuture<Customer>> nested =
    orderFuture.thenApply(order ->
        CompletableFuture.supplyAsync(
            () -> fetchCustomer(order.getCustomerId())
        )
    );
Correct:

java
CompletableFuture<Customer> customer =
    orderFuture.thenCompose(order ->
        CompletableFuture.supplyAsync(
            () -> fetchCustomer(order.getCustomerId())
        )
    );
Mistake 2: Blocking Immediately After Every Call
Avoid this pattern when the first join() is performed before the second independent task is even submitted:

java
Customer customer = customerFuture.join();
Shipping shipping = shippingFuture.join();
That can eliminate the benefit of concurrency.

Instead, start independent work first and combine the futures.

Mistake 3: Assuming All Methods Run Asynchronously
thenApply() and thenCompose() do not guarantee that the callback runs on a different thread.

Async variants such as thenApplyAsync() can schedule the continuation asynchronously.

Mistake 4: Swallowing All Exceptions
This pattern can hide genuine failures:

java
.exceptionally(ex -> null);
It may cause downstream code to fail in a less obvious way. Prefer an explicit fallback, a domain-specific exception, or a response that clearly represents missing data.

Mistake 5: Thinking a Future Timeout Cancels the HTTP Request
orTimeout() changes the completion state of the future. It does not guarantee cancellation of the underlying operation.

Configure cancellation and timeouts at the HTTP client or database-driver level where supported.

Mistake 6: Using the Common Pool for Every Workload
CPU-heavy tasks and blocking I/O tasks have different resource needs. Select an appropriate executor and bound the number of concurrent requests.

15. When Should You Use Each Method?
Scenario	Recommended method
Fetch a product asynchronously	supplyAsync()
Convert an entity to a DTO	thenApply()
Fetch an order, then fetch its customer	thenCompose()
Fetch customer and inventory in parallel	thenCombine()
Wait for several independent jobs	allOf()
Recover from an optional service failure	exceptionally()
Convert either success or failure to a result	handle()
Log task completion and failure	whenComplete()
Enforce a future completion deadline	orTimeout()
Return default data after a deadline	completeOnTimeout()
16. Practice Questions
Try answering these before checking the answers.

Question 1
You need to transform an Integer result into a String. Which method?

A. thenCompose()
B. thenApply()
C. allOf()
Question 2
You fetch an order, then asynchronously fetch its customer. Which method?

A. thenCombine()
B. thenApply()
C. thenCompose()
Question 3
You need two independent service results to create one response. Which method?

A. thenCombine()
B. exceptionally()
C. runAsync()
Question 4
One optional API fails and you want to use a fallback value. Which method?

A. whenComplete()
B. exceptionally()
C. allOf()
Question 5
You need to wait for five tasks to finish. Which method?

A. anyOf()
B. thenApply()
C. allOf()
Answers
B — thenApply()
C — thenCompose()
A — thenCombine()
B — exceptionally()
C — allOf()
Final Takeaway
The four methods you should master first are:

thenApply() — transform a result.
thenCompose() — chain dependent asynchronous operations.
thenCombine() — combine independent asynchronous operations.
exceptionally() — recover from a failure.
Once these are clear, learn allOf(), timeouts, custom executors, and production error handling. These are the building blocks for robust asynchronous Java services.

 
