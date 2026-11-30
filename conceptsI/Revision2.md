In **Java**, an **Executor** is a framework used to **execute tasks asynchronously**, usually with threads.

Instead of creating and managing threads manually, you submit tasks to an `Executor`, which handles the thread management for you.

### Simple example

```
import java.util.concurrent.Executor;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {

        Executor executor = Executors.newSingleThreadExecutor();

        executor.execute(() -> {
            System.out.println("Task is running");
        });
    }
}
```

### `Executor` vs `ExecutorService`

`Executor` is a simple interface:

```
public interface Executor {
    void execute(Runnable command);
}
```

The more commonly used version is **`ExecutorService`**, which provides additional features such as submitting tasks, getting results, and shutting down the executor.

```
ExecutorService executor = Executors.newFixedThreadPool(3);

executor.submit(() -> {
    System.out.println("Task 1");
});

executor.submit(() -> {
    System.out.println("Task 2");
});

executor.shutdown();
```

### Common Executor types

- `newSingleThreadExecutor()` → one worker thread
- `newFixedThreadPool(n)` → fixed number of worker threads
- `newCachedThreadPool()` → creates threads as needed
- `newScheduledThreadPool(n)` → executes tasks after a delay or periodically

**In short:** `Executor` = **a mechanism for running tasks without manually creating threads.**

## ExecutorService

In Java, **`ExecutorService`** is used to **manage a pool of threads and execute tasks concurrently**.

It belongs to:

```
java.util.concurrent.ExecutorService
```

### Basic example

```
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Main {
    public static void main(String[] args) {

        ExecutorService service = Executors.newFixedThreadPool(3);

        service.submit(() -> {
            System.out.println("Task 1");
        });

        service.submit(() -> {
            System.out.println("Task 2");
        });

        service.submit(() -> {
            System.out.println("Task 3");
        });

        service.shutdown();
    }
}
```

Here:

```
ExecutorService
      ↓
Thread Pool (3 threads)
      ↓
Task 1 ──→ Thread 1
Task 2 ──→ Thread 2
Task 3 ──→ Thread 3
```

### Why use ExecutorService?

Without it, you might create threads manually:

```
new Thread(task).start();
```

With `ExecutorService`, you **submit tasks**, and it manages the threads for you.

### Important methods

```
service.execute(task);
```

Runs a `Runnable`.

```
Future<?> future = service.submit(task);
```

Runs a task and returns a `Future`.

```
service.shutdown();
```

Stops accepting new tasks and allows existing tasks to finish.

```
service.shutdownNow();
```

Attempts to stop currently running tasks.

### `Callable` \+ `Future`

If you want a task to return a value:

```
ExecutorService service = Executors.newFixedThreadPool(2);

Future<Integer> future = service.submit(() -> {
    return 10 + 20;
});

Integer result = future.get();

System.out.println(result); // 30

service.shutdown();
```

Here:

- **`Callable`** → task that can return a value
- **`Future`** → represents the result of an asynchronous task
- **`ExecutorService`** → manages the threads that execute the task

### Common implementations

```
Executors.newFixedThreadPool(5);
```

Creates a pool with **5 threads**.

```
Executors.newSingleThreadExecutor();
```

Creates a pool with **1 thread**.

```
Executors.newCachedThreadPool();
```

Creates/reuses threads dynamically.

**In one line:**

> `ExecutorService` is a Java framework for **submitting tasks, managing worker threads, and controlling their lifecycle**.

## AQS in Java

**AQS = AbstractQueuedSynchronizer**

It is a **framework in****`java.util.concurrent.locks`** used to build synchronization tools such as:

- `ReentrantLock`
- `Semaphore`
- `CountDownLatch`
- `ReentrantReadWriteLock`

### How AQS works

The basic idea is:

```
             AQS
              │
       ┌──────┴──────┐
       │ │
   State variable Queue
       │ │
   Lock/resource Waiting threads
```

AQS maintains:

1. **State** – represents whether a resource is available/locked and can represent a count.
2. **FIFO wait queue** – threads that cannot acquire the resource are placed into a queue and wait.

### Example: ReentrantLock

When you write:

```
ReentrantLock lock = new ReentrantLock();

lock.lock();

try {
    // critical section
} finally {
    lock.unlock();
}
```

Internally, `ReentrantLock` uses **AQS** to manage acquisition and release.

Conceptually:

```
Thread 1 → lock.lock()
             ↓
        AQS state = 1
             ↓
        Thread 1 owns lock

Thread 2 → lock.lock()
             ↓
        Cannot acquire
             ↓
        Enters AQS wait queue
             ↓
        Waits

Thread 1 → unlock()
             ↓
        AQS releases state
             ↓
        Thread 2 can acquire
```

### Important AQS methods

A custom synchronizer typically extends `AbstractQueuedSynchronizer` and implements methods such as:

```
tryAcquire()
tryRelease()
tryAcquireShared()
tryReleaseShared()
isHeldExclusively()
```

For example, an exclusive lock might implement:

```
protected boolean tryAcquire(int arg) {
    // Try to acquire the resource
}
```

and:

```
protected boolean tryRelease(int arg) {
    // Release the resource
}
```

AQS itself handles much of the difficult work involving **queuing, blocking, waking, and coordinating threads**.

### AQS vs ExecutorService

These are different concepts:

| AQS | ExecutorService |
| --- | --- |
| Synchronization framework | Thread/task management framework |
| Coordinates threads | Executes tasks |
| Uses state + waiting queue | Uses worker threads + task queue |
| Foundation for `ReentrantLock`, `Semaphore`, etc. | Used for thread pools |
| Low-level concurrency building block | Higher-level concurrency API |

### Interview definition

> **AQS (AbstractQueuedSynchronizer)** is a framework provided by Java for building synchronization primitives. It uses a **state variable and a FIFO wait queue of threads** to manage exclusive or shared access to resources.

If you're preparing for a **Java interview**, AQS is especially important because interviewers often ask **“How does ReentrantLock work internally using AQS?”**

## ThreadPoolExecutor in Java

`ThreadPoolExecutor` is the **actual thread-pool implementation** behind many Java executor APIs. It manages a set of worker threads and a queue of submitted tasks.

Package:

```
java.util.concurrent.ThreadPoolExecutor
```

### Basic structure

```
                 ThreadPoolExecutor
                        │
          ┌─────────────┼─────────────┐
          ↓ ↓ ↓
     Core Threads Task Queue Maximum Threads
          │ │ │
          └─────────────┴─────────────┘
                        ↓
                  Execute Tasks
```

### Creating one

```
ThreadPoolExecutor executor = new ThreadPoolExecutor(
    2, // corePoolSize
    5, // maximumPoolSize
    60, // keepAliveTime
    TimeUnit.SECONDS,
    new LinkedBlockingQueue<>(10)
);
```

Then:

```
executor.execute(() -> {
    System.out.println("Task running");
});

executor.shutdown();
```

## The most important concept: task execution flow

Suppose:

```
corePoolSize = 2
maximumPoolSize = 5
queueCapacity = 10
```

When tasks arrive:

```
Task 1 → Worker 1
Task 2 → Worker 2
```

The core threads are busy, so new tasks go into the queue:

```
Task 3 ─┐
Task 4 ─┤
Task 5 ─┤ → BlockingQueue
Task 6 ─┘
```

If the queue becomes full, `ThreadPoolExecutor` starts creating additional threads up to `maximumPoolSize`:

```
Core threads: 2
Queue: FULL
Extra threads: created
Maximum threads: 5
```

If **both the queue and maximum thread count are exhausted**, the task is rejected.

---

## Execution algorithm

This is very important for interviews.

When you call:

```
executor.execute(task);
```

roughly:

```
           execute(task)
                 │
                 ↓
     Current workers < corePoolSize?
           / \
         YES NO
          ↓ ↓
   Create new worker Add task to queue
                            │
                            ↓
                     Queue accepts task?
                       / \
                     YES NO
                      ↓ ↓
                   Wait workers < max?
                                  / \
                                YES NO
                                 ↓ ↓
                          Create worker Reject
```

### Important parameters

| Parameter | Meaning |
| --- | --- |
| `corePoolSize` | Number of core worker threads |
| `maximumPoolSize` | Maximum number of threads |
| `keepAliveTime` | How long excess idle threads stay alive |
| `workQueue` | Queue holding waiting tasks |
| `ThreadFactory` | Creates worker threads |
| `RejectedExecutionHandler` | Handles rejected tasks |

## RejectedExecutionHandler

When the pool cannot accept another task:

```
new ThreadPoolExecutor(
    2,
    5,
    60,
    TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(10),
    new ThreadPoolExecutor.CallerRunsPolicy()
);
```

Common policies:

- `AbortPolicy` → throws `RejectedExecutionException`
- `CallerRunsPolicy` → caller executes the task
- `DiscardPolicy` → silently discards the task
- `DiscardOldestPolicy` → removes oldest queued task

## `ExecutorService` vs `ThreadPoolExecutor`

Think of it like this:

```
Executor
   ↑
ExecutorService
   ↑
ThreadPoolExecutor
```

`ExecutorService` is an **interface**.

`ThreadPoolExecutor` is a **concrete implementation**.

For example:

```
ExecutorService executor =
    new ThreadPoolExecutor(
        2,
        5,
        60,
        TimeUnit.SECONDS,
        new LinkedBlockingQueue<>()
    );
```

And this:

```
ExecutorService executor =
    Executors.newFixedThreadPool(5);
```

also uses a `ThreadPoolExecutor` internally.

### Interview one-liner

> **ThreadPoolExecutor is a configurable implementation of ExecutorService that manages worker threads, a task queue, thread lifecycle, and task rejection.**

The **most important interview topic** after this is how `ThreadPoolExecutor` works internally—especially **`Worker`****,****`Worker.run()`****,****`getTask()`****, the****`ctl`****variable, and the five pool states (****`RUNNING`****,****`SHUTDOWN`****,****`STOP`****,****`TIDYING`****,****`TERMINATED`****)**.


If you mean **all Executor-related services, interfaces, and classes in Java**, here is the hierarchy you should remember.

## Java Executor Framework

The main package is:

```
java.util.concurrent
```

### 1\. `Executor` — interface

The simplest interface.

```
public interface Executor {
    void execute(Runnable command);
}
```

Purpose: **execute a task**.

---

### 2\. `ExecutorService` — interface

Extends `Executor`.

```
Executor
   ↑
ExecutorService
```

Provides task submission, `Future`, and lifecycle management.

Important methods:

```
execute()
submit()
invokeAll()
invokeAny()
shutdown()
shutdownNow()
isShutdown()
isTerminated()
```

---

### 3\. `ScheduledExecutorService` — interface

Extends `ExecutorService`.

```
Executor
   ↑
ExecutorService
   ↑
ScheduledExecutorService
```

Used for **delayed and periodic tasks**.

Important methods:

```
schedule()
scheduleAtFixedRate()
scheduleWithFixedDelay()
```

Example:

```
ScheduledExecutorService service =
    Executors.newScheduledThreadPool(2);

service.schedule(
    () -> System.out.println("Hello"),
    5,
    TimeUnit.SECONDS
);
```

---

## Important implementations

### 4\. `ThreadPoolExecutor`

The most important general-purpose implementation of `ExecutorService`.

```
Executor
   ↑
ExecutorService
   ↑
ThreadPoolExecutor
```

It manages:

- Core threads
- Maximum threads
- Work queue
- Keep-alive time
- Thread factory
- Rejected execution policy

---

### 5\. `ScheduledThreadPoolExecutor`

Implementation of `ScheduledExecutorService`.

```
Executor
   ↑
ExecutorService
   ↑
ScheduledExecutorService
   ↑
ScheduledThreadPoolExecutor
```

Used for scheduled/periodic tasks.

---

### 6\. `ForkJoinPool`

A specialized executor designed for **parallel and recursive tasks**.

It uses **work-stealing**.

```
ForkJoinPool pool = new ForkJoinPool();

pool.submit(() -> {
    System.out.println("Task");
});
```

It's also used by:

```
ForkJoinPool.commonPool()
```

and is important for **parallel streams** and `CompletableFuture`'s default async execution.

---

## `Executors` class

Don't confuse **`Executors`** with **`Executor`** or **`ExecutorService`**.

`Executors` is a **utility class** that provides factory methods.

```
Executors.newFixedThreadPool(5);
Executors.newSingleThreadExecutor();
Executors.newCachedThreadPool();
Executors.newScheduledThreadPool(2);
```

For example:

```
ExecutorService service =
    Executors.newFixedThreadPool(5);
```

Conceptually:

```
Executors
    │
    └── creates
          ↓
   ThreadPoolExecutor
          ↓
   ExecutorService
```

---

## Complete hierarchy to remember

```
                    Executor
                       │
                       ▼
                ExecutorService
                  / \
                 / \
                ▼ ▼
     ThreadPoolExecutor ScheduledExecutorService
                                  │
                                  ▼
                    ScheduledThreadPoolExecutor

     ForkJoinPool
          │
          └── specialized ExecutorService
```

### Quick interview table

| Type | Kind | Main purpose |
| --- | --- | --- |
| `Executor` | Interface | Execute tasks |
| `ExecutorService` | Interface | Execute + manage tasks |
| `ScheduledExecutorService` | Interface | Delayed/periodic tasks |
| `ThreadPoolExecutor` | Class | General thread pool |
| `ScheduledThreadPoolExecutor` | Class | Scheduled thread pool |
| `ForkJoinPool` | Class | Parallel/work-stealing tasks |
| `Executors` | Utility class | Creates executor implementations |

### Easy way to remember

```
Executor
   ↓
ExecutorService
   ↓
ThreadPoolExecutor
```

and for scheduling:

```
Executor
   ↓
ExecutorService
   ↓
ScheduledExecutorService
   ↓
ScheduledThreadPoolExecutor
```

**For Java interviews, learn these together with****`Future`****,****`Callable`****,****`CompletableFuture`****,****`BlockingQueue`****, and****`RejectedExecutionHandler`****.**


## ScheduledExecutorService

`ScheduledExecutorService` is a Java **interface** used to execute tasks **after a delay** or **periodically**.

It is in:

```
java.util.concurrent.ScheduledExecutorService
```

### Hierarchy

```
Executor
   ↓
ExecutorService
   ↓
ScheduledExecutorService
```

A common implementation is:

```
ScheduledThreadPoolExecutor
```

---

## 1\. Execute after a delay

Use `schedule()`:

```
ScheduledExecutorService service =
        Executors.newScheduledThreadPool(2);

service.schedule(
    () -> System.out.println("Hello"),
    5,
    TimeUnit.SECONDS
);

service.shutdown();
```

The task executes **once after 5 seconds**.

```
submit
  ↓
wait 5 seconds
  ↓
execute task
```

---

## 2\. Execute periodically

### `scheduleAtFixedRate()`

```
service.scheduleAtFixedRate(
    () -> System.out.println("Running"),
    2, // initial delay
    5, // period
    TimeUnit.SECONDS
);
```

Meaning:

```
2 sec → Task
5 sec → Task
5 sec → Task
5 sec → Task
...
```

It tries to maintain a **fixed rate** between executions.

---

## 3\. `scheduleWithFixedDelay()`

```
service.scheduleWithFixedDelay(
    () -> System.out.println("Running"),
    2,
    5,
    TimeUnit.SECONDS
);
```

Here the 5-second delay starts **after the previous execution finishes**.

For example, if the task takes 3 seconds:

```
Task starts
    ↓
3 sec execution
    ↓
5 sec delay
    ↓
Task starts again
```

So the start-to-start interval is approximately **8 seconds**.

---

## Important methods

| Method | Purpose |
| --- | --- |
| `schedule()` | Run once after a delay |
| `scheduleAtFixedRate()` | Run periodically at a fixed rate |
| `scheduleWithFixedDelay()` | Run periodically with delay after each completion |

---

## `scheduleAtFixedRate()` vs `scheduleWithFixedDelay()`

This is a common interview question.

```
scheduleAtFixedRate:

Task → 5s → Task → 5s → Task
       ↑
   fixed period
```

```
scheduleWithFixedDelay:

Task → finishes → 5s → Task → finishes → 5s → Task
                     ↑
                fixed delay
```

**Simple rule:**

- **Fixed Rate** → "Run every X seconds."
- **Fixed Delay** → "Wait X seconds after the previous task finishes."

### One important point

If a periodic task throws an exception, subsequent executions are generally **suppressed**. So for recurring jobs, handle exceptions inside the task when appropriate:

```
service.scheduleAtFixedRate(() -> {
    try {
        doWork();
    } catch (Exception e) {
        e.printStackTrace();
    }
}, 0, 10, TimeUnit.SECONDS);
```

**Interview definition:**

> `ScheduledExecutorService` is an `ExecutorService` that supports scheduling tasks for one-time delayed execution and repeated execution at fixed rates or fixed delays.

## ScheduledThreadPoolExecutor

`ScheduledThreadPoolExecutor` is a **class** in Java used to execute tasks **after a delay or periodically**.

Package:

```
java.util.concurrent.ScheduledThreadPoolExecutor
```

### Hierarchy

```
Executor
   ↓
ExecutorService
   ↓
ScheduledExecutorService
   ↓
ScheduledThreadPoolExecutor
```

So:

- `ScheduledExecutorService` → **interface**
- `ScheduledThreadPoolExecutor` → **implementation class**

### Basic example

```
ScheduledThreadPoolExecutor executor =
        new ScheduledThreadPoolExecutor(2);

executor.schedule(
    () -> System.out.println("Hello"),
    5,
    TimeUnit.SECONDS
);

executor.shutdown();
```

The task runs **once after 5 seconds**.

### Periodic execution

```
executor.scheduleAtFixedRate(
    () -> System.out.println("Running"),
    0,
    10,
    TimeUnit.SECONDS
);
```

This runs approximately every 10 seconds.

### Fixed rate vs fixed delay

```
scheduleAtFixedRate()
```

```
Task → 10 sec → Task → 10 sec → Task
```

Whereas:

```
scheduleWithFixedDelay()
```

```
Task → finishes → 10 sec → Task → finishes → 10 sec → Task
```

### Internal structure

Conceptually:

```
ScheduledThreadPoolExecutor
          │
          ├── Worker Threads
          │
          └── DelayedWorkQueue
                    │
          ┌─────────┼─────────┐
          ↓ ↓ ↓
       Task A Task B Task C
       2 sec 5 sec 10 sec
```

Unlike a normal `ThreadPoolExecutor`, scheduled tasks are kept in a **delay-based queue** until they become eligible to execute.

### Important methods

```
schedule()
scheduleAtFixedRate()
scheduleWithFixedDelay()
execute()
submit()
shutdown()
shutdownNow()
```

### `ThreadPoolExecutor` vs `ScheduledThreadPoolExecutor`

| `ThreadPoolExecutor` | `ScheduledThreadPoolExecutor` |
| --- | --- |
| Normal task execution | Delayed/periodic execution |
| Uses a normal work queue | Uses `DelayedWorkQueue` |
| `execute()` / `submit()` | `schedule()` / `scheduleAtFixedRate()` / `scheduleWithFixedDelay()` |
| General-purpose thread pool | Scheduling + thread pool |

### Interview answer

> **ScheduledThreadPoolExecutor is a concrete implementation of****`ScheduledExecutorService`****that uses a pool of worker threads and a delay queue to execute tasks after a specified delay or periodically.**

A useful next step is understanding **`DelayedWorkQueue`****and how****`ScheduledThreadPoolExecutor`****internally schedules and executes tasks**.

## ForkJoinPool in Java

`ForkJoinPool` is a specialized **thread pool for parallel and recursive tasks**. It is designed around the **fork/join model** and uses **work-stealing** to keep worker threads busy.

Package:

```
java.util.concurrent.ForkJoinPool
```

### Basic idea

```
                    ForkJoinPool
                         │
             ┌───────────┴───────────┐
             ↓ ↓
        Worker Thread Worker Thread
             │ │
        Local Queue Local Queue
             │ │
        Task A, B Task C
             │
             ↓
       Steal work when idle
```

### Why "Fork/Join"?

A large task can be **split (forked)** into smaller tasks, which execute in parallel, and their results can then be **joined**.

For example:

```
             Task: 1–100
                  │
           ┌──────┴──────┐
           ↓ ↓
         1–50 51–100
          │ │
       ┌──┴──┐ ┌──┴──┐
      1–25 26–50 51–75 76–100
```

Once the smaller tasks finish, their results are combined.

---

## Work stealing

This is the most important feature of `ForkJoinPool`.

Each worker generally has its own deque of tasks:

```
Worker 1: [Task A][Task B][Task C]
Worker 2: [Task D]
Worker 3: []
```

Worker 3 has no work, so it can **steal work** from another worker:

```
Worker 3 ← steals Task C ← Worker 1
```

This helps improve CPU utilization.

---

## Simple example

```
import java.util.concurrent.ForkJoinPool;

public class Main {
    public static void main(String[] args) {

        ForkJoinPool pool = new ForkJoinPool(4);

        pool.submit(() -> {
            System.out.println(
                "Running on " + Thread.currentThread().getName()
            );
        });

        pool.shutdown();
    }
}
```

Here the pool has up to **4 worker threads**.

---

## RecursiveTask

For tasks that **return a result**, Java provides `RecursiveTask`.

```
import java.util.concurrent.RecursiveTask;

class SumTask extends RecursiveTask<Integer> {

    private final int[] numbers;
    private final int start;
    private final int end;

    SumTask(int[] numbers, int start, int end) {
        this.numbers = numbers;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {

        if (end - start <= 10) {
            int sum = 0;

            for (int i = start; i < end; i++) {
                sum += numbers[i];
            }

            return sum;
        }

        int mid = (start + end) / 2;

        SumTask left = new SumTask(numbers, start, mid);
        SumTask right = new SumTask(numbers, mid, end);

        left.fork();
        int rightResult = right.compute();
        int leftResult = left.join();

        return leftResult + rightResult;
    }
}
```

Then:

```
ForkJoinPool pool = new ForkJoinPool();

int result = pool.invoke(
    new SumTask(numbers, 0, numbers.length)
);

System.out.println(result);
```

The important methods are:

```
fork() // schedule task asynchronously
join() // wait for result
compute() // perform computation
```

---

## RecursiveAction

If the task **doesn't return a result**, use `RecursiveAction`.

```
class MyTask extends RecursiveAction {

    @Override
    protected void compute() {
        // perform work
    }
}
```

So:

```
RecursiveTask<V> → returns a result
RecursiveAction → no result
```

---

## Common Pool

Java provides a common `ForkJoinPool`:

```
ForkJoinPool.commonPool()
```

It's commonly used by APIs such as:

```
CompletableFuture
parallelStream()
```

For example:

```
numbers.parallelStream()
       .forEach(System.out::println);
```

typically uses the common ForkJoinPool for the parallel stream's execution.

---

## ForkJoinPool vs ThreadPoolExecutor

| `ThreadPoolExecutor` | `ForkJoinPool` |
| --- | --- |
| General-purpose thread pool | Parallel/recursive computation |
| Shared task queue | Work-stealing |
| Good for independent tasks | Good for divide-and-conquer tasks |
| `execute()` / `submit()` | `fork()` / `join()` |
| Usually one main work queue | Workers have their own task queues |

### Interview definition

> **ForkJoinPool is a specialized ExecutorService designed for parallel processing of tasks that can be recursively split into smaller subtasks. It uses work-stealing so idle worker threads can execute tasks from other workers' queues.**

### The key concepts to remember

```
ForkJoinPool
    ↓
Fork / Join
    ↓
RecursiveTask / RecursiveAction
    ↓
Work Stealing
    ↓
Parallel execution
```

For interviews, **work stealing +****`fork()`****/****`join()`****\+****`RecursiveTask`****vs****`RecursiveAction`** are the most important parts.


---

## Queues in Java

A **Queue** is a data structure used to hold elements waiting to be processed. The basic principle is usually **FIFO — First In, First Out**.

Java provides the Queue API in:

```
java.util.Queue
```

### Main Queue hierarchy

```
Collection
    │
    └── Queue
         │
         ├── Deque
         │ ├── ArrayDeque
         │ └── LinkedList
         │
         ├── PriorityQueue
         │
         └── BlockingQueue
              │
              ├── ArrayBlockingQueue
              ├── LinkedBlockingQueue
              ├── PriorityBlockingQueue
              ├── DelayQueue
              └── SynchronousQueue
```

## 1\. Queue

`Queue` is an interface.

```
Queue<Integer> queue = new LinkedList<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 20
```

```
10 → 20 → 30
↑
removed first
```

Important methods:

| Method | Meaning |
| --- | --- |
| `offer()` | Add element |
| `poll()` | Remove and return head |
| `peek()` | Look at head without removing |
| `add()` | Add element |
| `remove()` | Remove head |
| `element()` | Look at head |

---

## 2\. PriorityQueue

Unlike a normal FIFO queue, elements are processed according to **priority/natural ordering**.

```
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(30);
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 20
```

It is commonly implemented using a **heap**.

---

## 3\. BlockingQueue

This is extremely important for **multithreading and ThreadPoolExecutor**.

```
BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(10);
```

A blocking queue can make a thread **wait** when necessary.

For example:

```
Producer
   ↓
BlockingQueue
   ↓
Consumer
```

If the queue is full:

```
Producer → waits
```

If the queue is empty:

```
Consumer → waits
```

Important implementations:

- `ArrayBlockingQueue` → bounded queue
- `LinkedBlockingQueue` → optionally bounded
- `PriorityBlockingQueue` → priority-based
- `DelayQueue` → elements become available after a delay
- `SynchronousQueue` → no actual storage; direct handoff

---

## 4\. Queue in ThreadPoolExecutor

This connects directly to what you were asking about earlier.

```
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        2,
        5,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(10)
    );
```

The queue stores tasks waiting for worker threads:

```
             ThreadPoolExecutor
                    │
          ┌─────────┴─────────┐
          ↓ ↓
    Worker Threads Work Queue
       2 → 5 capacity 10
          │ │
          ↓ ↓
       Execute Waiting
        tasks tasks
```

The choice of queue has a **major effect on ThreadPoolExecutor behavior**.

### Interview-important queues

| Queue | Key characteristic |
| --- | --- |
| `ArrayBlockingQueue` | Bounded |
| `LinkedBlockingQueue` | Optionally bounded |
| `PriorityBlockingQueue` | Priority-based |
| `SynchronousQueue` | No capacity; direct handoff |
| `DelayQueue` | Elements available after delay |

### Most important distinction

```
Queue
  ↓
Normal data structure

BlockingQueue
  ↓
Thread-safe + supports blocking
  ↓
Very important for producer-consumer
and ThreadPoolExecutor
```

If you're studying Java concurrency, the next important topic is **`ArrayBlockingQueue`****vs****`LinkedBlockingQueue`****vs****`SynchronousQueue`**, especially how each affects `ThreadPoolExecutor`.


# Java Queues — Complete Documentation

Java's **Queue framework** is part of the Collections Framework and is heavily used in **Java concurrency, thread pools, producer-consumer systems, scheduling, and task processing**.

The main package is:

```
java.util
java.util.concurrent
```

---

## 1\. What is a Queue?

A **Queue** is a collection designed to hold elements before they are processed.

The traditional queue follows:

> **FIFO — First In, First Out**

Example:

```
Insert Remove

10 → 20 → 30 → 40 10
↑ ↑
front first removed
```

Java's `Queue` interface provides methods for:

- Adding elements
- Removing elements
- Inspecting the first element

---

# 2\. Queue Interface

The basic interface is:

```
public interface Queue<E> extends Collection<E>
```

Hierarchy:

```
Collection
    │
    └── Queue
         │
         ├── Deque
         │ ├── ArrayDeque
         │ └── LinkedList
         │
         ├── PriorityQueue
         │
         └── BlockingQueue
              │
              ├── ArrayBlockingQueue
              ├── LinkedBlockingQueue
              ├── PriorityBlockingQueue
              ├── DelayQueue
              └── SynchronousQueue
```

---

# 3\. Queue Methods

The most important Queue methods come in **two forms**.

| Operation | Throws exception | Special value |
| --- | --- | --- |
| Insert | `add(e)` | `offer(e)` |
| Remove | `remove()` | `poll()` |
| Examine | `element()` | `peek()` |

### `add()`

Adds an element.

```
Queue<Integer> queue = new LinkedList<>();

queue.add(10);
queue.add(20);
queue.add(30);
```

Result:

```
10 → 20 → 30
```

If insertion cannot be performed, `add()` may throw an exception.

---

### `offer()`

Also adds an element, but instead of throwing an exception when insertion cannot be performed, it returns `false`.

```
queue.offer(40);
```

For bounded queues, this distinction becomes important.

---

### `remove()`

Removes and returns the head.

```
Integer value = queue.remove();
```

If the queue is empty:

```
No element → NoSuchElementException
```

---

### `poll()`

Removes and returns the head.

```
Integer value = queue.poll();
```

If empty:

```
Empty queue → null
```

---

### `element()`

Returns the head without removing it.

```
Integer value = queue.element();
```

If empty:

```
NoSuchElementException
```

---

### `peek()`

Returns the head without removing it.

```
Integer value = queue.peek();
```

If empty:

```
null
```

---

# 4\. `add()` vs `offer()`

```
queue.add(10);
queue.offer(20);
```

Conceptually:

```
add()
  ↓
success → true
failure → exception

offer()
  ↓
success → true
failure → false
```

For bounded queues, `offer()` is usually preferable when you want to handle a full queue yourself.

---

# 5\. `remove()` vs `poll()`

```
queue.remove();
queue.poll();
```

When the queue is empty:

```
remove() → NoSuchElementException
poll() → null
```

---

# 6\. `element()` vs `peek()`

Both inspect the head without removing it.

```
element() → exception if empty
peek() → null if empty
```

---

# 7\. Basic Queue Example

```
import java.util.LinkedList;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {

        Queue<String> queue = new LinkedList<>();

        queue.offer("A");
        queue.offer("B");
        queue.offer("C");

        System.out.println(queue.peek()); // A

        System.out.println(queue.poll()); // A
        System.out.println(queue.poll()); // B
        System.out.println(queue.poll()); // C

        System.out.println(queue.poll()); // null
    }
}
```

---

# 8\. Queue Implementations

The most important implementations are:

```
Queue
 │
 ├── LinkedList
 │
 ├── PriorityQueue
 │
 └── Deque
      ├── ArrayDeque
      └── LinkedList
```

For concurrent applications:

```
BlockingQueue
 │
 ├── ArrayBlockingQueue
 ├── LinkedBlockingQueue
 ├── PriorityBlockingQueue
 ├── DelayQueue
 └── SynchronousQueue
```

---

# 9\. LinkedList as Queue

`LinkedList` implements `Queue`.

```
Queue<Integer> queue = new LinkedList<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);
```

It provides FIFO behavior.

### Characteristics

- Allows duplicates
- Allows `null`
- Not thread-safe
- Dynamic size
- Good for basic queue behavior

However, for a normal queue, **`ArrayDeque`****is generally preferred** over `LinkedList` because it usually has better performance characteristics.

---

# 10\. ArrayDeque

`ArrayDeque` is a resizable-array implementation of `Deque`.

It can be used as a Queue:

```
Queue<Integer> queue = new ArrayDeque<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);
```

It can also be used as a stack:

```
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);

System.out.println(stack.pop()); // 20
```

### Important characteristics

- Fast for queue/deque operations
- Not thread-safe
- Does not permit `null`
- Can grow dynamically
- Supports insertion/removal from both ends

---

# 11\. PriorityQueue

`PriorityQueue` does **not** follow normal FIFO ordering.

Instead, elements are ordered according to:

- Natural ordering, or
- A supplied `Comparator`

Example:

```
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(30);
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 20
System.out.println(queue.poll()); // 30
```

Conceptually:

```
Inserted:

30
10
20

        ↓

PriorityQueue

        ↓

10 → 20 → 30
```

Internally, `PriorityQueue` is based on a **heap**.

### Important point

Calling:

```
queue.peek();
```

only guarantees that you get the highest-priority element according to the queue's ordering.

The entire queue is **not necessarily sorted**.

---

# 12\. Custom Priority

You can provide a comparator:

```
PriorityQueue<Integer> queue =
        new PriorityQueue<>(Comparator.reverseOrder());

queue.offer(10);
queue.offer(30);
queue.offer(20);

System.out.println(queue.poll()); // 30
```

Now the largest value has the highest priority.

---

# 13\. BlockingQueue

This is one of the most important queues in **Java concurrency**.

Package:

```
java.util.concurrent.BlockingQueue
```

`BlockingQueue` extends `Queue`.

```
Queue
  ↑
BlockingQueue
```

It provides operations that can **wait/block** when the queue cannot currently perform the requested operation.

---

# 14\. Why BlockingQueue?

Consider producer-consumer:

```
Producer
   │
   ↓
BlockingQueue
   │
   ↓
Consumer
```

Producer:

```
queue.put(task);
```

Consumer:

```
Task task = queue.take();
```

If the queue is full:

```
Producer
   ↓
Queue FULL
   ↓
Producer waits
```

If the queue is empty:

```
Consumer
   ↓
Queue EMPTY
   ↓
Consumer waits
```

This makes producer-consumer implementations much easier.

---

# 15\. BlockingQueue Methods

There are **four styles** of operations.

| Operation | Throws | Special value | Blocks | Timed |
| --- | --- | --- | --- | --- |
| Insert | `add()` | `offer()` | `put()` | `offer(e,time,unit)` |
| Remove | `remove()` | `poll()` | `take()` | `poll(time,unit)` |
| Examine | `element()` | `peek()` | — | — |

The most important blocking methods are:

```
put()
take()
```

---

# 16\. `put()`

Adds an element.

If the queue is full, the calling thread waits.

```
queue.put("Task");
```

---

# 17\. `take()`

Removes an element.

If the queue is empty, the calling thread waits.

```
String task = queue.take();
```

---

# 18\. Timed Operations

You can wait only for a specific amount of time:

```
queue.offer(
    "Task",
    5,
    TimeUnit.SECONDS
);
```

And:

```
queue.poll(
    5,
    TimeUnit.SECONDS
);
```

---

# 19\. ArrayBlockingQueue

`ArrayBlockingQueue` is a **bounded blocking queue** backed by an array.

```
BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(10);
```

The capacity is fixed:

```
Capacity = 10

[ ][ ][ ][ ][ ][ ][ ][ ][ ][ ]
```

When full:

```
put()
 ↓
wait
```

When empty:

```
take()
 ↓
wait
```

### Characteristics

- Bounded
- Thread-safe
- FIFO
- Fixed capacity
- Useful for producer-consumer systems

---

# 20\. LinkedBlockingQueue

`LinkedBlockingQueue` is based on linked nodes.

```
BlockingQueue<Integer> queue =
        new LinkedBlockingQueue<>();
```

It can optionally have a capacity:

```
BlockingQueue<Integer> queue =
        new LinkedBlockingQueue<>(100);
```

### Important distinction

```
ArrayBlockingQueue
    ↓
Always bounded
    ↓
Fixed capacity

LinkedBlockingQueue
    ↓
Can be bounded
or effectively unbounded
```

If you create:

```
new LinkedBlockingQueue<>()
```

the default capacity is very large (`Integer.MAX_VALUE`), not literally infinite.

---

# 21\. ArrayBlockingQueue vs LinkedBlockingQueue

| Feature | ArrayBlockingQueue | LinkedBlockingQueue |
| --- | --- | --- |
| Structure | Array | Linked nodes |
| Capacity | Fixed | Optional |
| FIFO | Yes | Yes |
| Thread-safe | Yes | Yes |
| Bounded | Always | Optional |
| Memory allocation | Array allocated up front | Nodes allocated as elements are added |
| Common use | Controlled bounded queues | General producer-consumer |

---

# 22\. PriorityBlockingQueue

`PriorityBlockingQueue` is a **thread-safe priority queue**.

```
BlockingQueue<Integer> queue =
        new PriorityBlockingQueue<>();
```

Example:

```
queue.put(30);
queue.put(10);
queue.put(20);

System.out.println(queue.take()); // 10
```

Important:

> It is not FIFO. Priority determines ordering.

Also, unlike `ArrayBlockingQueue`, it is **not bounded by a fixed capacity**.

---

# 23\. DelayQueue

`DelayQueue` is a specialized blocking queue.

An element becomes available only when its **delay has expired**.

It is based on `Delayed`.

Conceptually:

```
Task A → available after 2 sec
Task B → available after 5 sec
Task C → available after 10 sec
```

Before the delay expires:

```
take()
 ↓
wait
```

After expiration:

```
take()
 ↓
returns element
```

It is useful for:

- Expiring objects
- Delayed jobs
- Scheduling-related systems
- Cache expiration mechanisms

---

# 24\. SynchronousQueue

`SynchronousQueue` is very important for concurrency.

```
BlockingQueue<String> queue =
        new SynchronousQueue<>();
```

It has **no capacity for storing elements**.

Think of it as a direct handoff:

```
Producer
   │
   │ handoff
   ↓
Consumer
```

If there is no consumer ready, the producer waits.

If there is no producer, the consumer waits.

There is effectively:

```
capacity = 0
```

This is particularly important because `ThreadPoolExecutor` can use it with `newCachedThreadPool()`.

---

# 25\. DelayQueue vs SynchronousQueue

| DelayQueue | SynchronousQueue |
| --- | --- |
| Stores delayed elements | Stores no elements |
| Element available after delay | Direct producer-consumer handoff |
| Implements `BlockingQueue` | Implements `BlockingQueue` |
| Used for delayed tasks | Used for handoff |

---

# 26\. Queue and ThreadPoolExecutor

This is particularly important given your previous questions.

`ThreadPoolExecutor` uses a **work queue**.

Example:

```
ThreadPoolExecutor executor =
        new ThreadPoolExecutor(
            2,
            5,
            60,
            TimeUnit.SECONDS,
            new ArrayBlockingQueue<>(10)
        );
```

Architecture:

```
                   ThreadPoolExecutor
                          │
              ┌───────────┴───────────┐
              ↓ ↓
        Worker Threads Queue
          2 → 5 capacity 10
              │ │
              ↓ ↓
          Execute Waiting tasks
```

The queue choice significantly changes thread-pool behavior.

---

# 27\. ThreadPoolExecutor + ArrayBlockingQueue

```
new ArrayBlockingQueue<>(10)
```

Suppose:

```
corePoolSize = 2
maximumPoolSize = 5
queue = 10
```

Execution roughly follows:

```
Task arrives
    ↓
Are core threads available?
    ↓
Create up to 2 core workers
    ↓
Additional tasks go to queue
    ↓
Queue becomes full?
    ↓
Create additional workers
    ↓
Maximum reached?
    ↓
Reject task
```

---

# 28\. ThreadPoolExecutor + LinkedBlockingQueue

Consider:

```
new ThreadPoolExecutor(
    2,
    10,
    60,
    TimeUnit.SECONDS,
    new LinkedBlockingQueue<>()
);
```

Because the queue can hold a huge number of tasks, the executor may spend most of its time **queuing tasks rather than creating threads beyond the core size**.

This is a very important interview point.

---

# 29\. ThreadPoolExecutor + SynchronousQueue

Consider:

```
new ThreadPoolExecutor(
    0,
    Integer.MAX_VALUE,
    60,
    TimeUnit.SECONDS,
    new SynchronousQueue<>()
);
```

A task cannot simply sit in the queue.

It needs a worker to accept it.

This is the basic idea behind:

```
Executors.newCachedThreadPool()
```

---

# 30\. Queue Selection

A simple decision guide:

```
Need ordinary FIFO?
        ↓
     ArrayDeque

Need priority?
        ↓
   PriorityQueue

Need bounded thread-safe queue?
        ↓
 ArrayBlockingQueue

Need thread-safe queue with optional large capacity?
        ↓
 LinkedBlockingQueue

Need priority + blocking?
        ↓
 PriorityBlockingQueue

Need delayed availability?
        ↓
 DelayQueue

Need direct handoff?
        ↓
 SynchronousQueue
```

---

# 31\. Deque

`Deque` means:

> **Double Ended Queue**

It allows insertion and removal from **both ends**.

```
Deque<Integer> deque = new ArrayDeque<>();

deque.addFirst(10);
deque.addLast(20);

System.out.println(deque.removeFirst()); // 10
System.out.println(deque.removeLast()); // 20
```

Conceptually:

```
       addFirst addLast
           ↓ ↓
        [10] [20] [30] [40]
         ↑ ↑
     removeFirst removeLast
```

---

# 32\. Deque as Stack

A `Deque` can also replace the legacy `Stack` class.

```
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop()); // 30
```

This gives:

```
LIFO
Last In → First Out
```

---

# 33\. ArrayDeque vs Stack

Modern Java code generally prefers:

```
Deque<Integer> stack = new ArrayDeque<>();
```

over:

```
Stack<Integer> stack = new Stack<>();
```

`Stack` is a legacy class.

---

# 34\. Thread Safety

Normal queues such as:

```
ArrayDeque
PriorityQueue
LinkedList
```

are **not thread-safe**.

For concurrent applications, use appropriate concurrent collections:

```
BlockingQueue
ConcurrentLinkedQueue
ConcurrentLinkedDeque
```

---

# 35\. ConcurrentLinkedQueue

Another important concurrent queue is:

```
ConcurrentLinkedQueue<Integer> queue =
        new ConcurrentLinkedQueue<>();
```

It is:

- Thread-safe
- Non-blocking
- FIFO
- Unbounded in the API sense
- Based on lock-free algorithms

Example:

```
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll());
```

Unlike `BlockingQueue`, it does **not** make consumers wait when the queue is empty.

```
ConcurrentLinkedQueue
        ↓
Thread-safe
        ↓
Non-blocking
```

---

# 36\. ConcurrentLinkedQueue vs BlockingQueue

| Feature | ConcurrentLinkedQueue | BlockingQueue |
| --- | --- | --- |
| Thread-safe | Yes | Yes |
| FIFO | Yes | Usually |
| Blocking | No | Yes |
| `take()` | No | Yes |
| `put()` | No | Yes |
| Producer-consumer waiting | Manual | Built-in |
| Lock-free design | Yes | Depends on implementation |

---

# 37\. Important Queue Implementations Summary

| Queue | Thread-safe | Blocking | Priority | Capacity |
| --- | --- | --- | --- | --- |
| `ArrayDeque` | ❌ | ❌ | ❌ | Dynamic |
| `LinkedList` | ❌ | ❌ | ❌ | Dynamic |
| `PriorityQueue` | ❌ | ❌ | ✅ | Dynamic |
| `ConcurrentLinkedQueue` | ✅ | ❌ | ❌ | Unbounded |
| `ArrayBlockingQueue` | ✅ | ✅ | ❌ | Fixed |
| `LinkedBlockingQueue` | ✅ | ✅ | ❌ | Optional bound |
| `PriorityBlockingQueue` | ✅ | ✅ | ✅ | Unbounded |
| `DelayQueue` | ✅ | ✅ | Delay | Unbounded |
| `SynchronousQueue` | ✅ | ✅ | ❌ | 0 |

---

# 38\. Queue vs Stack

```
Queue:
FIFO

10 → 20 → 30
↓
10 comes out first
```

Stack:

```
LIFO

10
20
30
↓
30 comes out first
```

In modern Java:

```
Queue<Integer> queue = new ArrayDeque<>();
Deque<Integer> stack = new ArrayDeque<>();
```

---

# 39\. Queue vs Deque

```
Queue
 ↓
Normally one end for insertion
and another for removal

Deque
 ↓
Both ends can be used
```

Example:

```
Deque<Integer> deque = new ArrayDeque<>();

deque.addFirst(10);
deque.addLast(20);
deque.removeFirst();
deque.removeLast();
```

---

# 40\. Queue vs BlockingQueue

```
Queue
 ↓
Basic collection abstraction

BlockingQueue
 ↓
Queue + thread coordination
 ↓
put()
take()
timed operations
```

This makes `BlockingQueue` especially useful for:

- Producer-consumer
- Thread pools
- Worker systems
- Task processing pipelines

---

# 41\. Queue Interview Questions

### Q1. What is Queue?

> A Queue is a collection designed for holding elements before processing, traditionally following FIFO ordering.

### Q2. Difference between `poll()` and `remove()`?

```
poll() → null if empty
remove() → exception if empty
```

### Q3. Difference between `peek()` and `element()`?

```
peek() → null if empty
element() → exception if empty
```

### Q4. Difference between `offer()` and `add()`?

```
offer() → false if insertion fails
add() → exception if insertion fails
```

### Q5. What is BlockingQueue?

> A thread-safe Queue that supports blocking operations when the queue is empty or full.

### Q6. What is SynchronousQueue?

> A BlockingQueue with no storage capacity that performs direct handoff between producer and consumer.

### Q7. Difference between ArrayBlockingQueue and LinkedBlockingQueue?

> `ArrayBlockingQueue` has fixed capacity, while `LinkedBlockingQueue` can be created with an optional capacity.

### Q8. Which queue does ThreadPoolExecutor use?

It depends on how the executor is configured:

```
ArrayBlockingQueue
LinkedBlockingQueue
SynchronousQueue
```

or another `BlockingQueue` implementation.

### Q9. Why is queue choice important in ThreadPoolExecutor?

Because it affects **when tasks wait, when new threads are created, throughput, memory usage, and when tasks are rejected**.

---

# 42\. The Big Picture

Since you're learning Java concurrency, keep this relationship in mind:

```
                    Java Concurrency
                          │
                          ▼
                   ExecutorService
                          │
                          ▼
                  ThreadPoolExecutor
                          │
                          ▼
                     BlockingQueue
                          │
             ┌────────────┼────────────┐
             ↓ ↓ ↓
      ArrayBlocking LinkedBlocking Synchronous
          Queue Queue Queue
```

And for parallel computation:

```
ForkJoinPool
     │
     ├── Worker Threads
     ├── Work Queues
     └── Work Stealing
```

### Most important things to master

If your goal is **Java backend/concurrency interviews**, prioritize these in this order:

1. **`Queue`****vs****`Deque`**
2. **`ArrayDeque`**
3. **`PriorityQueue`**
4. **`BlockingQueue`**
5. **`ArrayBlockingQueue`**
6. **`LinkedBlockingQueue`**
7. **`SynchronousQueue`**
8. **`DelayQueue`**
9. **`ConcurrentLinkedQueue`**
10. **How queues work inside****`ThreadPoolExecutor`**
11. **Queue selection and rejection behavior**
12. **Producer-consumer pattern**

The most important connection to understand is **`ThreadPoolExecutor → BlockingQueue → Worker threads → RejectedExecutionHandler`**. Once that is clear, a large part of Java's concurrency framework becomes much easier to understand.


Absolutely. Below is a **complete study document covering all 12 Java Queue topics**, with examples, internals, comparisons, and interview points. I’ve organized it so you can use it as **Java Concurrency notes/documentation**.

Java Queues and Concurrency — Complete Documentation

# Java Queues and Concurrency — Complete Documentation

## Table of Contents

1. Queue vs Deque
2. ArrayDeque
3. PriorityQueue
4. BlockingQueue
5. ArrayBlockingQueue
6. LinkedBlockingQueue
7. SynchronousQueue
8. DelayQueue
9. ConcurrentLinkedQueue
10. Queues inside ThreadPoolExecutor
11. Queue Selection and Rejection Behavior
12. Producer-Consumer Pattern

---

# 1\. Queue vs Deque

## 1.1 Queue

A `Queue` represents a collection designed to hold elements before they are processed.

Package:

```
java.util.Queue
```

Typical queue behavior is:

```
FIFO = First In, First Out

Insert:
10 → 20 → 30

Remove:
10 → 20 → 30
```

Example:

```
Queue<Integer> queue = new LinkedList<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);

System.out.println(queue.poll()); // 10
```

## 1.2 Queue methods

| Method | Purpose | Empty behavior |
| --- | --- | --- |
| `add()` | Insert | Throws exception on failure |
| `offer()` | Insert | Returns `false` on failure |
| `remove()` | Remove head | Throws exception |
| `poll()` | Remove head | Returns `null` |
| `element()` | Inspect head | Throws exception |
| `peek()` | Inspect head | Returns `null` |

### Recommended style

For most queue code:

```
queue.offer(element);
queue.poll();
queue.peek();
```

These methods allow the caller to handle empty/full situations without relying on exceptions.

---

# 1.3 Deque

`Deque` means:

> Double Ended Queue

Package:

```
java.util.Deque
```

A Deque allows insertion and removal from **both ends**.

```
          addFirst()
              ↓
        ┌─────────────┐
        │ 10 20 30 40 │
        └─────────────┘
                     ↑
                  addLast()
```

Example:

```
Deque<Integer> deque = new ArrayDeque<>();

deque.addFirst(10);
deque.addLast(20);
deque.addLast(30);

System.out.println(deque.removeFirst()); // 10
System.out.println(deque.removeLast()); // 30
```

## 1.4 Deque can act as Queue

```
Deque<Integer> queue = new ArrayDeque<>();

queue.offerLast(10);
queue.offerLast(20);

queue.pollFirst();
```

## 1.5 Deque can act as Stack

```
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop()); // 30
```

This gives:

```
LIFO = Last In, First Out
```

### Interview point

Prefer:

```
Deque<Integer> stack = new ArrayDeque<>();
```

over the legacy:

```
Stack<Integer> stack = new Stack<>();
```

for most new code.

---

# 2\. ArrayDeque

`ArrayDeque` is a resizable-array implementation of `Deque`.

Package:

```
java.util.ArrayDeque
```

Example:

```
Deque<Integer> deque = new ArrayDeque<>();

deque.addLast(10);
deque.addLast(20);
deque.addLast(30);

System.out.println(deque.removeFirst()); // 10
```

## 2.1 Characteristics

`ArrayDeque`:

- Is not thread-safe
- Does not permit `null`
- Supports both ends
- Can grow dynamically
- Is commonly used for queues and stacks
- Generally performs very well for these operations

## 2.2 Internal concept

It uses a circular-array style representation.

Conceptually:

```
             Array
    ┌─────────────────────┐
    │ 10 │ 20 │ 30 │ 40 │
    └─────────────────────┘
      ↑ ↑
    head tail
```

When elements are removed from the front, the implementation doesn't need to shift every remaining element like a naive array implementation would.

## 2.3 Queue example

```
Queue<String> queue = new ArrayDeque<>();

queue.offer("A");
queue.offer("B");
queue.offer("C");

System.out.println(queue.poll()); // A
```

## 2.4 Stack example

```
Deque<String> stack = new ArrayDeque<>();

stack.push("A");
stack.push("B");
stack.push("C");

System.out.println(stack.pop()); // C
```

## 2.5 ArrayDeque vs LinkedList

| Feature | ArrayDeque | LinkedList |
| --- | --- | --- |
| Queue | Yes | Yes |
| Deque | Yes | Yes |
| Stack | Yes | Yes |
| Thread-safe | No | No |
| Allows null | No | Yes |
| Memory locality | Better | Lower |
| Typical queue choice | Preferred | Usually not preferred |

For a normal single-threaded queue, `ArrayDeque` is usually the better choice.

---

# 3\. PriorityQueue

`PriorityQueue` is a queue where elements are processed according to **priority**, rather than simple FIFO ordering.

Package:

```
java.util.PriorityQueue
```

Example:

```
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(30);
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 20
System.out.println(queue.poll()); // 30
```

## 3.1 Internal structure

`PriorityQueue` is implemented using a **heap**.

For natural ordering, the smallest element has the highest priority.

Conceptually:

```
             10
           / \
         20 30
        / \
      40 50
```

The exact internal tree depends on the inserted values.

## 3.2 Important point

Do not assume this:

```
System.out.println(queue);
```

will show the elements in completely sorted order.

The heap guarantees that the head is the highest-priority element, not that iterating through the queue produces sorted output.

To process according to priority:

```
while (!queue.isEmpty()) {
    System.out.println(queue.poll());
}
```

## 3.3 Custom comparator

For largest-first behavior:

```
PriorityQueue<Integer> queue =
        new PriorityQueue<>(Comparator.reverseOrder());

queue.offer(10);
queue.offer(30);
queue.offer(20);

System.out.println(queue.poll()); // 30
```

## 3.4 Custom objects

```
class Task {
    String name;
    int priority;

    Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
}
```

Use:

```
PriorityQueue<Task> queue =
        new PriorityQueue<>(
            Comparator.comparingInt(task -> task.priority)
        );
```

## 3.5 Complexity

Typical complexity:

| Operation | Complexity |
| --- | --- |
| `offer()` | O(log n) |
| `poll()` | O(log n) |
| `peek()` | O(1) |
| Search | O(n) |

---

# 4\. BlockingQueue

`BlockingQueue` is one of the most important interfaces in Java concurrency.

Package:

```
java.util.concurrent.BlockingQueue
```

Hierarchy:

```
Queue
  ↑
BlockingQueue
```

A `BlockingQueue` is a thread-safe queue that provides operations that can **wait for space or elements**.

## 4.1 Producer-consumer model

```
Producer
    |
    v
+----------------+
| BlockingQueue |
+----------------+
    |
    v
Consumer
```

Producer:

```
queue.put(task);
```

Consumer:

```
Task task = queue.take();
```

If the queue is full:

```
Producer
   |
   v
Queue FULL
   |
   v
Producer waits
```

If the queue is empty:

```
Consumer
   |
   v
Queue EMPTY
   |
   v
Consumer waits
```

## 4.2 Important methods

### `put()`

```
queue.put(element);
```

If the queue is full, the calling thread waits.

### `take()`

```
queue.take();
```

If the queue is empty, the calling thread waits.

### Timed offer

```
queue.offer(
    element,
    5,
    TimeUnit.SECONDS
);
```

### Timed poll

```
queue.poll(
    5,
    TimeUnit.SECONDS
);
```

## 4.3 Four operation styles

| Operation | Exception | Special value | Blocking | Timed |
| --- | --- | --- | --- | --- |
| Insert | `add()` | `offer()` | `put()` | `offer(e,time,unit)` |
| Remove | `remove()` | `poll()` | `take()` | `poll(time,unit)` |

This table is very important for interviews.

---

# 5\. ArrayBlockingQueue

`ArrayBlockingQueue` is a bounded `BlockingQueue` backed by an array.

Package:

```
java.util.concurrent.ArrayBlockingQueue
```

Example:

```
BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(5);
```

Capacity is fixed:

```
Capacity = 5

[10][20][30][40][50]
```

If full:

```
queue.put(60);
```

the producer waits until space becomes available.

## 5.1 Characteristics

- Thread-safe
- Blocking
- FIFO
- Fixed capacity
- Array-backed
- Good for controlled memory usage

## 5.2 Example

```
BlockingQueue<String> queue =
        new ArrayBlockingQueue<>(2);

queue.put("A");
queue.put("B");

System.out.println(queue.take()); // A
```

## 5.3 Producer-consumer example

```
BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(10);

Thread producer = new Thread(() -> {
    try {
        for (int i = 1; i <= 10; i++) {
            queue.put(i);
            System.out.println("Produced: " + i);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

Thread consumer = new Thread(() -> {
    try {
        while (true) {
            Integer value = queue.take();
            System.out.println("Consumed: " + value);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});
```

## 5.4 When to use

Use `ArrayBlockingQueue` when:

- You want a strict maximum queue size.
- You want predictable memory usage.
- You want backpressure.
- You need producer-consumer coordination.

---

# 6\. LinkedBlockingQueue

`LinkedBlockingQueue` is a blocking queue based on linked nodes.

Package:

```
java.util.concurrent.LinkedBlockingQueue
```

Example:

```
BlockingQueue<Integer> queue =
        new LinkedBlockingQueue<>(100);
```

## 6.1 Capacity

It can be bounded:

```
new LinkedBlockingQueue<>(100);
```

or created without an explicit capacity:

```
new LinkedBlockingQueue<>();
```

The latter has a very large maximum capacity (`Integer.MAX_VALUE`), so it should not be thought of as literally infinite.

## 6.2 Characteristics

- Thread-safe
- Blocking
- FIFO
- Optionally bounded
- Linked-node based

## 6.3 Example

```
BlockingQueue<String> queue =
        new LinkedBlockingQueue<>(100);

queue.put("Task 1");
queue.put("Task 2");

System.out.println(queue.take());
```

## 6.4 ArrayBlockingQueue vs LinkedBlockingQueue

```
ArrayBlockingQueue
       |
       +-- fixed capacity
       +-- array based

LinkedBlockingQueue
       |
       +-- optional capacity
       +-- linked-node based
```

Comparison:

| Feature | ArrayBlockingQueue | LinkedBlockingQueue |
| --- | --- | --- |
| Capacity | Fixed | Optional |
| Structure | Array | Linked nodes |
| Blocking | Yes | Yes |
| Thread-safe | Yes | Yes |
| FIFO | Yes | Yes |
| Memory allocation | Preallocated array | Nodes allocated dynamically |

---

# 7\. SynchronousQueue

`SynchronousQueue` is a special `BlockingQueue`.

The key concept is:

> It has no capacity for storing elements.

Package:

```
java.util.concurrent.SynchronousQueue
```

Example:

```
BlockingQueue<String> queue =
        new SynchronousQueue<>();
```

## 7.1 Direct handoff

Conceptually:

```
Producer
    |
    | direct handoff
    v
Consumer
```

There is no normal storage area:

```
Producer → [ NO STORAGE ] → Consumer
```

If the producer calls:

```
queue.put("Task");
```

and no consumer is ready, the producer waits.

If the consumer calls:

```
queue.take();
```

and no producer is ready, the consumer waits.

## 7.2 Why is it useful?

It is useful when you don't want tasks accumulating in a queue.

Instead:

```
Task arrives
    ↓
Can a worker take it?
    ↓
YES → handoff
NO → wait / create another worker depending on executor configuration
```

## 7.3 Connection to cached thread pools

The basic implementation behind:

```
Executors.newCachedThreadPool()
```

uses a `ThreadPoolExecutor` configured with a `SynchronousQueue`.

Conceptually:

```
Task
 ↓
SynchronousQueue
 ↓
Existing worker?
 ↓
YES → handoff
NO → create worker
```

This is one reason cached thread pools can create many threads under load.

---

# 8\. DelayQueue

`DelayQueue` is a specialized `BlockingQueue`.

Package:

```
java.util.concurrent.DelayQueue
```

Its elements become available only when their delay has expired.

Elements must implement:

```
Delayed
```

## 8.1 Concept

```
Task A → available after 2 sec
Task B → available after 5 sec
Task C → available after 10 sec
```

Before the delay expires:

```
take()
 ↓
wait
```

After expiration:

```
take()
 ↓
returns task
```

## 8.2 Example

```
class DelayedTask implements Delayed {

    private final long executeAt;
    private final String name;

    DelayedTask(String name, long delayMillis) {
        this.name = name;
        this.executeAt =
            System.currentTimeMillis() + delayMillis;
    }

    @Override
    public long getDelay(TimeUnit unit) {
        long remaining =
            executeAt - System.currentTimeMillis();

        return unit.convert(
            remaining,
            TimeUnit.MILLISECONDS
        );
    }

    @Override
    public int compareTo(Delayed other) {
        return Long.compare(
            this.getDelay(TimeUnit.MILLISECONDS),
            other.getDelay(TimeUnit.MILLISECONDS)
        );
    }

    public String getName() {
        return name;
    }
}
```

Use it:

```
DelayQueue<DelayedTask> queue = new DelayQueue<>();

queue.put(new DelayedTask("Task A", 5000));
queue.put(new DelayedTask("Task B", 2000));

DelayedTask task = queue.take();

System.out.println(task.getName());
```

`Task B` becomes available first because its delay expires first.

## 8.3 Typical use cases

- Expiring cache entries
- Delayed jobs
- Retry scheduling
- Time-based processing
- Expiration systems

---

# 9\. ConcurrentLinkedQueue

`ConcurrentLinkedQueue` is a thread-safe, non-blocking FIFO queue.

Package:

```
java.util.concurrent.ConcurrentLinkedQueue
```

Example:

```
ConcurrentLinkedQueue<Integer> queue =
        new ConcurrentLinkedQueue<>();

queue.offer(10);
queue.offer(20);

System.out.println(queue.poll());
```

## 9.1 Characteristics

- Thread-safe
- Non-blocking
- FIFO
- Based on non-blocking/lock-free algorithms
- Does not provide `put()` or `take()`

## 9.2 Empty behavior

If empty:

```
queue.poll();
```

returns:

```
null
```

It does not block.

## 9.3 Difference from BlockingQueue

```
ConcurrentLinkedQueue

Producer → Queue → Consumer
                    |
                    +-- if empty → null

BlockingQueue

Producer → Queue → Consumer
                    |
                    +-- if empty → waits
```

## 9.4 When to use

Use `ConcurrentLinkedQueue` when:

- Multiple threads need safe access.
- You do not want blocking.
- You can handle an empty queue yourself.
- You want a highly concurrent non-blocking queue.

Use `BlockingQueue` when you need producer-consumer waiting semantics.

---

# 10\. Queues inside ThreadPoolExecutor

This is one of the most important topics in Java concurrency.

`ThreadPoolExecutor` manages:

- Worker threads
- Tasks
- Task queue
- Thread creation
- Thread termination
- Rejected tasks

Example:

```
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        2,
        5,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(10)
    );
```

Architecture:

```
                    ThreadPoolExecutor
                           |
              +------------+------------+
              | |
              v v
        Worker Threads Work Queue
          2 → 5 capacity 10
              | |
              v v
        Execute Tasks Waiting Tasks
```

## 10.1 How task submission works

Suppose:

```
corePoolSize = 2
maximumPoolSize = 5
queueCapacity = 10
```

A task is submitted:

```
executor.execute(task);
```

Conceptually:

```
Task arrives
    |
    v
Are worker count < corePoolSize?
    |
   YES
    |
    v
Create worker
```

Once core threads are occupied:

```
New Task
   |
   v
Add to queue
```

If the queue is full:

```
New Task
   |
   v
Queue FULL
   |
   v
Can worker count grow?
   |
  YES
   |
   v
Create additional worker
```

If maximum thread count is also reached:

```
Queue FULL
   +
Maximum workers reached
   |
   v
RejectedExecutionHandler
```

---

# 10.2 Example

Configuration:

```
new ThreadPoolExecutor(
    2, // core
    5, // maximum
    60,
    TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(10)
);
```

Suppose 20 tasks arrive.

Conceptually:

```
Tasks 1-2
   ↓
Core workers

Tasks 3-12
   ↓
Queue

Tasks 13-15
   ↓
Additional workers

Tasks 16+
   ↓
May be rejected
```

The exact timing depends on whether workers become available while tasks are being submitted, but the queue/thread-growth rules are fundamental.

---

# 10.3 Queue choice changes ThreadPoolExecutor behavior

Consider:

```
new LinkedBlockingQueue<>()
```

with a large capacity.

Tasks tend to accumulate in the queue.

Now consider:

```
new SynchronousQueue<>()
```

Tasks cannot sit in the queue, so the executor may need to create additional workers.

This means:

> The queue is not just storage. It is part of the thread-pool's concurrency and backpressure strategy.

---

# 11\. Queue Selection and Rejection Behavior

When creating a `ThreadPoolExecutor`, queue choice is a major design decision.

## 11.1 ArrayBlockingQueue

Use when:

```
I want a bounded queue.
```

Example:

```
new ArrayBlockingQueue<>(100);
```

Advantages:

- Predictable maximum queue size
- Bounded memory
- Natural backpressure

---

## 11.2 LinkedBlockingQueue

Use when:

```
I want a blocking FIFO queue
and potentially a large capacity.
```

Example:

```
new LinkedBlockingQueue<>(1000);
```

Be careful with:

```
new LinkedBlockingQueue<>();
```

because its maximum capacity is extremely large.

---

## 11.3 SynchronousQueue

Use when:

```
I want direct handoff instead of task storage.
```

Example:

```
new SynchronousQueue<>();
```

This is appropriate for certain highly dynamic thread-pool designs.

---

## 11.4 PriorityBlockingQueue

Use when tasks need priorities.

```
new PriorityBlockingQueue<>();
```

Example:

```
High priority task
        ↓
processed first

Low priority task
        ↓
processed later
```

---

## 11.5 DelayQueue

Use when tasks should become available based on time.

```
Task
 ↓
Delay
 ↓
Available
```

---

# 11.6 RejectedExecutionHandler

When a `ThreadPoolExecutor` cannot accept a task, it invokes its `RejectedExecutionHandler`.

Common policies:

### AbortPolicy

Default behavior.

```
new ThreadPoolExecutor.AbortPolicy()
```

Throws:

```
RejectedExecutionException
```

---

### CallerRunsPolicy

The thread that submitted the task executes it.

```
new ThreadPoolExecutor.CallerRunsPolicy()
```

This can naturally slow the producer and provide a form of backpressure.

---

### DiscardPolicy

Silently discards the task.

```
new ThreadPoolExecutor.DiscardPolicy()
```

Potentially dangerous if every task is important.

---

### DiscardOldestPolicy

Removes the oldest task from the queue and tries to submit the new task.

```
new ThreadPoolExecutor.DiscardOldestPolicy()
```

Use carefully because an older task may be important.

---

# 11.7 Queue + rejection strategy

A robust executor often looks like:

```
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        4,
        8,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100),
        new ThreadPoolExecutor.CallerRunsPolicy()
    );
```

Conceptually:

```
              Tasks
                |
                v
        +---------------+
        | Thread Pool |
        +---------------+
          | |
          v v
       Workers Queue
          | |
          +-----+-----+
                |
             FULL?
                |
                v
        Rejection Policy
```

---

# 12\. Producer-Consumer Pattern

The producer-consumer pattern is one of the most important applications of `BlockingQueue`.

## 12.1 Concept

```
+----------+ +----------------+ +----------+
| Producer | ----> | BlockingQueue | ----> | Consumer |
+----------+ +----------------+ +----------+
```

The producer generates work.

The queue stores pending work.

---

Absolutely. Below is a complete study document covering all 12 Java Queue topics, with examples, internals, comparisons, and interview points. I’ve organized it so you can use it as Java Concurrency notes/documentation.

Java Queues and Concurrency — Complete Documentation
Java Queues and Concurrency — Complete Documentation
Table of Contents
Queue vs Deque
ArrayDeque
PriorityQueue
BlockingQueue
ArrayBlockingQueue
LinkedBlockingQueue
SynchronousQueue
DelayQueue
ConcurrentLinkedQueue
Queues inside ThreadPoolExecutor
Queue Selection and Rejection Behavior
Producer-Consumer Pattern
1. Queue vs Deque
1.1 Queue
A Queue represents a collection designed to hold elements before they are processed.

Package:

java.util.Queue
Typical queue behavior is:

FIFO = First In, First Out

Insert:
10 → 20 → 30

Remove:
10 → 20 → 30
Example:

Queue<Integer> queue = new LinkedList<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);

System.out.println(queue.poll()); // 10
1.2 Queue methods
Method	Purpose	Empty behavior
add()	Insert	Throws exception on failure
offer()	Insert	Returns false on failure
remove()	Remove head	Throws exception
poll()	Remove head	Returns null
element()	Inspect head	Throws exception
peek()	Inspect head	Returns null
Recommended style
For most queue code:

queue.offer(element);
queue.poll();
queue.peek();
These methods allow the caller to handle empty/full situations without relying on exceptions.

1.3 Deque
Deque means:

Double Ended Queue
Package:

java.util.Deque
A Deque allows insertion and removal from both ends.

          addFirst()
              ↓
        ┌─────────────┐
        │ 10 20 30 40 │
        └─────────────┘
                     ↑
                  addLast()
Example:

Deque<Integer> deque = new ArrayDeque<>();

deque.addFirst(10);
deque.addLast(20);
deque.addLast(30);

System.out.println(deque.removeFirst()); // 10
System.out.println(deque.removeLast());  // 30
1.4 Deque can act as Queue
Deque<Integer> queue = new ArrayDeque<>();

queue.offerLast(10);
queue.offerLast(20);

queue.pollFirst();
1.5 Deque can act as Stack
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop()); // 30
This gives:

LIFO = Last In, First Out
Interview point
Prefer:

Deque<Integer> stack = new ArrayDeque<>();
over the legacy:

Stack<Integer> stack = new Stack<>();
for most new code.

2. ArrayDeque
ArrayDeque is a resizable-array implementation of Deque.

Package:

java.util.ArrayDeque
Example:

Deque<Integer> deque = new ArrayDeque<>();

deque.addLast(10);
deque.addLast(20);
deque.addLast(30);

System.out.println(deque.removeFirst()); // 10
2.1 Characteristics
ArrayDeque:

Is not thread-safe
Does not permit null
Supports both ends
Can grow dynamically
Is commonly used for queues and stacks
Generally performs very well for these operations
2.2 Internal concept
It uses a circular-array style representation.

Conceptually:

             Array
    ┌─────────────────────┐
    │ 10 │ 20 │ 30 │ 40  │
    └─────────────────────┘
      ↑               ↑
    head             tail
When elements are removed from the front, the implementation doesn't need to shift every remaining element like a naive array implementation would.

2.3 Queue example
Queue<String> queue = new ArrayDeque<>();

queue.offer("A");
queue.offer("B");
queue.offer("C");

System.out.println(queue.poll()); // A
2.4 Stack example
Deque<String> stack = new ArrayDeque<>();

stack.push("A");
stack.push("B");
stack.push("C");

System.out.println(stack.pop()); // C
2.5 ArrayDeque vs LinkedList
Feature	ArrayDeque	LinkedList
Queue	Yes	Yes
Deque	Yes	Yes
Stack	Yes	Yes
Thread-safe	No	No
Allows null	No	Yes
Memory locality	Better	Lower
Typical queue choice	Preferred	Usually not preferred
For a normal single-threaded queue, ArrayDeque is usually the better choice.

3. PriorityQueue
PriorityQueue is a queue where elements are processed according to priority, rather than simple FIFO ordering.

Package:

java.util.PriorityQueue
Example:

PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(30);
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 20
System.out.println(queue.poll()); // 30
3.1 Internal structure
PriorityQueue is implemented using a heap.

For natural ordering, the smallest element has the highest priority.

Conceptually:

             10
           /    \
         20      30
        /  \
      40    50
The exact internal tree depends on the inserted values.

3.2 Important point
Do not assume this:

System.out.println(queue);
will show the elements in completely sorted order.

The heap guarantees that the head is the highest-priority element, not that iterating through the queue produces sorted output.

To process according to priority:

while (!queue.isEmpty()) {
    System.out.println(queue.poll());
}
3.3 Custom comparator
For largest-first behavior:

PriorityQueue<Integer> queue =
        new PriorityQueue<>(Comparator.reverseOrder());

queue.offer(10);
queue.offer(30);
queue.offer(20);

System.out.println(queue.poll()); // 30
3.4 Custom objects
class Task {
    String name;
    int priority;

    Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
}
Use:

PriorityQueue<Task> queue =
        new PriorityQueue<>(
            Comparator.comparingInt(task -> task.priority)
        );
3.5 Complexity
Typical complexity:

Operation	Complexity
offer()	O(log n)
poll()	O(log n)
peek()	O(1)
Search	O(n)
4. BlockingQueue
BlockingQueue is one of the most important interfaces in Java concurrency.

Package:

java.util.concurrent.BlockingQueue
Hierarchy:

Queue
  ↑
BlockingQueue
A BlockingQueue is a thread-safe queue that provides operations that can wait for space or elements.

4.1 Producer-consumer model
Producer
    |
    v
+----------------+
| BlockingQueue  |
+----------------+
    |
    v
Consumer
Producer:

queue.put(task);
Consumer:

Task task = queue.take();
If the queue is full:

Producer
   |
   v
Queue FULL
   |
   v
Producer waits
If the queue is empty:

Consumer
   |
   v
Queue EMPTY
   |
   v
Consumer waits
4.2 Important methods
put()
queue.put(element);
If the queue is full, the calling thread waits.

take()
queue.take();
If the queue is empty, the calling thread waits.

Timed offer
queue.offer(
    element,
    5,
    TimeUnit.SECONDS
);
Timed poll
queue.poll(
    5,
    TimeUnit.SECONDS
);
4.3 Four operation styles
Operation	Exception	Special value	Blocking	Timed
Insert	add()	offer()	put()	offer(e,time,unit)
Remove	remove()	poll()	take()	poll(time,unit)
This table is very important for interviews.

5. ArrayBlockingQueue
ArrayBlockingQueue is a bounded BlockingQueue backed by an array.

Package:

java.util.concurrent.ArrayBlockingQueue
Example:

BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(5);
Capacity is fixed:

Capacity = 5

[10][20][30][40][50]
If full:

queue.put(60);
the producer waits until space becomes available.

5.1 Characteristics
Thread-safe
Blocking
FIFO
Fixed capacity
Array-backed
Good for controlled memory usage
5.2 Example
BlockingQueue<String> queue =
        new ArrayBlockingQueue<>(2);

queue.put("A");
queue.put("B");

System.out.println(queue.take()); // A
5.3 Producer-consumer example
BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(10);

Thread producer = new Thread(() -> {
    try {
        for (int i = 1; i <= 10; i++) {
            queue.put(i);
            System.out.println("Produced: " + i);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

Thread consumer = new Thread(() -> {
    try {
        while (true) {
            Integer value = queue.take();
            System.out.println("Consumed: " + value);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});
5.4 When to use
Use ArrayBlockingQueue when:

You want a strict maximum queue size.
You want predictable memory usage.
You want backpressure.
You need producer-consumer coordination.
6. LinkedBlockingQueue
LinkedBlockingQueue is a blocking queue based on linked nodes.

Package:

java.util.concurrent.LinkedBlockingQueue
Example:

BlockingQueue<Integer> queue =
        new LinkedBlockingQueue<>(100);
6.1 Capacity
It can be bounded:

new LinkedBlockingQueue<>(100);
or created without an explicit capacity:

new LinkedBlockingQueue<>();
The latter has a very large maximum capacity (Integer.MAX_VALUE), so it should not be thought of as literally infinite.

6.2 Characteristics
Thread-safe
Blocking
FIFO
Optionally bounded
Linked-node based
6.3 Example
BlockingQueue<String> queue =
        new LinkedBlockingQueue<>(100);

queue.put("Task 1");
queue.put("Task 2");

System.out.println(queue.take());
6.4 ArrayBlockingQueue vs LinkedBlockingQueue
ArrayBlockingQueue
       |
       +-- fixed capacity
       +-- array based

LinkedBlockingQueue
       |
       +-- optional capacity
       +-- linked-node based
Comparison:

Feature	ArrayBlockingQueue	LinkedBlockingQueue
Capacity	Fixed	Optional
Structure	Array	Linked nodes
Blocking	Yes	Yes
Thread-safe	Yes	Yes
FIFO	Yes	Yes
Memory allocation	Preallocated array	Nodes allocated dynamically
7. SynchronousQueue
SynchronousQueue is a special BlockingQueue.

The key concept is:

It has no capacity for storing elements.
Package:

java.util.concurrent.SynchronousQueue
Example:

BlockingQueue<String> queue =
        new SynchronousQueue<>();
7.1 Direct handoff
Conceptually:

Producer
    |
    | direct handoff
    v
Consumer
There is no normal storage area:

Producer → [ NO STORAGE ] → Consumer
If the producer calls:

queue.put("Task");
and no consumer is ready, the producer waits.

If the consumer calls:

queue.take();
and no producer is ready, the consumer waits.

7.2 Why is it useful?
It is useful when you don't want tasks accumulating in a queue.

Instead:

Task arrives
    ↓
Can a worker take it?
    ↓
YES → handoff
NO  → wait / create another worker depending on executor configuration
7.3 Connection to cached thread pools
The basic implementation behind:

Executors.newCachedThreadPool()
uses a ThreadPoolExecutor configured with a SynchronousQueue.

Conceptually:

Task
 ↓
SynchronousQueue
 ↓
Existing worker?
 ↓
YES → handoff
NO  → create worker
This is one reason cached thread pools can create many threads under load.

8. DelayQueue
DelayQueue is a specialized BlockingQueue.

Package:

java.util.concurrent.DelayQueue
Its elements become available only when their delay has expired.

Elements must implement:

Delayed
8.1 Concept
Task A → available after 2 sec
Task B → available after 5 sec
Task C → available after 10 sec
Before the delay expires:

take()
 ↓
wait
After expiration:

take()
 ↓
returns task
8.2 Example
class DelayedTask implements Delayed {

    private final long executeAt;
    private final String name;

    DelayedTask(String name, long delayMillis) {
        this.name = name;
        this.executeAt =
            System.currentTimeMillis() + delayMillis;
    }

    @Override
    public long getDelay(TimeUnit unit) {
        long remaining =
            executeAt - System.currentTimeMillis();

        return unit.convert(
            remaining,
            TimeUnit.MILLISECONDS
        );
    }

    @Override
    public int compareTo(Delayed other) {
        return Long.compare(
            this.getDelay(TimeUnit.MILLISECONDS),
            other.getDelay(TimeUnit.MILLISECONDS)
        );
    }

    public String getName() {
        return name;
    }
}
Use it:

DelayQueue<DelayedTask> queue = new DelayQueue<>();

queue.put(new DelayedTask("Task A", 5000));
queue.put(new DelayedTask("Task B", 2000));

DelayedTask task = queue.take();

System.out.println(task.getName());
Task B becomes available first because its delay expires first.

8.3 Typical use cases
Expiring cache entries
Delayed jobs
Retry scheduling
Time-based processing
Expiration systems
9. ConcurrentLinkedQueue
ConcurrentLinkedQueue is a thread-safe, non-blocking FIFO queue.

Package:

java.util.concurrent.ConcurrentLinkedQueue
Example:

ConcurrentLinkedQueue<Integer> queue =
        new ConcurrentLinkedQueue<>();

queue.offer(10);
queue.offer(20);

System.out.println(queue.poll());
9.1 Characteristics
Thread-safe
Non-blocking
FIFO
Based on non-blocking/lock-free algorithms
Does not provide put() or take()
9.2 Empty behavior
If empty:

queue.poll();
returns:

null
It does not block.

9.3 Difference from BlockingQueue
ConcurrentLinkedQueue

Producer → Queue → Consumer
                    |
                    +-- if empty → null


BlockingQueue

Producer → Queue → Consumer
                    |
                    +-- if empty → waits
9.4 When to use
Use ConcurrentLinkedQueue when:

Multiple threads need safe access.
You do not want blocking.
You can handle an empty queue yourself.
You want a highly concurrent non-blocking queue.
Use BlockingQueue when you need producer-consumer waiting semantics.

10. Queues inside ThreadPoolExecutor
This is one of the most important topics in Java concurrency.

ThreadPoolExecutor manages:

Worker threads
Tasks
Task queue
Thread creation
Thread termination
Rejected tasks
Example:

ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        2,
        5,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(10)
    );
Architecture:

                    ThreadPoolExecutor
                           |
              +------------+------------+
              |                         |
              v                         v
        Worker Threads             Work Queue
          2 → 5                    capacity 10
              |                         |
              v                         v
        Execute Tasks             Waiting Tasks
10.1 How task submission works
Suppose:

corePoolSize = 2
maximumPoolSize = 5
queueCapacity = 10
A task is submitted:

executor.execute(task);
Conceptually:

Task arrives
    |
    v
Are worker count < corePoolSize?
    |
   YES
    |
    v
Create worker
Once core threads are occupied:

New Task
   |
   v
Add to queue
If the queue is full:

New Task
   |
   v
Queue FULL
   |
   v
Can worker count grow?
   |
  YES
   |
   v
Create additional worker
If maximum thread count is also reached:

Queue FULL
   +
Maximum workers reached
   |
   v
RejectedExecutionHandler
10.2 Example
Configuration:

new ThreadPoolExecutor(
    2,                  // core
    5,                  // maximum
    60,
    TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(10)
);
Suppose 20 tasks arrive.

Conceptually:

Tasks 1-2
   ↓
Core workers


Tasks 3-12
   ↓
Queue


Tasks 13-15
   ↓
Additional workers


Tasks 16+
   ↓
May be rejected
The exact timing depends on whether workers become available while tasks are being submitted, but the queue/thread-growth rules are fundamental.

10.3 Queue choice changes ThreadPoolExecutor behavior
Consider:

new LinkedBlockingQueue<>()
with a large capacity.

Tasks tend to accumulate in the queue.

Now consider:

new SynchronousQueue<>()
Tasks cannot sit in the queue, so the executor may need to create additional workers.

This means:

The queue is not just storage. It is part of the thread-pool's concurrency and backpressure strategy.
11. Queue Selection and Rejection Behavior
When creating a ThreadPoolExecutor, queue choice is a major design decision.

11.1 ArrayBlockingQueue
Use when:

I want a bounded queue.
Example:

new ArrayBlockingQueue<>(100);
Advantages:

Predictable maximum queue size
Bounded memory
Natural backpressure
11.2 LinkedBlockingQueue
Use when:

I want a blocking FIFO queue
and potentially a large capacity.
Example:

new LinkedBlockingQueue<>(1000);
Be careful with:

new LinkedBlockingQueue<>();
because its maximum capacity is extremely large.

11.3 SynchronousQueue
Use when:

I want direct handoff instead of task storage.
Example:

new SynchronousQueue<>();
This is appropriate for certain highly dynamic thread-pool designs.

11.4 PriorityBlockingQueue
Use when tasks need priorities.

new PriorityBlockingQueue<>();
Example:

High priority task
        ↓
processed first

Low priority task
        ↓
processed later
11.5 DelayQueue
Use when tasks should become available based on time.

Task
 ↓
Delay
 ↓
Available
11.6 RejectedExecutionHandler
When a ThreadPoolExecutor cannot accept a task, it invokes its RejectedExecutionHandler.

Common policies:

AbortPolicy
Default behavior.

new ThreadPoolExecutor.AbortPolicy()
Throws:

RejectedExecutionException
CallerRunsPolicy
The thread that submitted the task executes it.

new ThreadPoolExecutor.CallerRunsPolicy()
This can naturally slow the producer and provide a form of backpressure.

DiscardPolicy
Silently discards the task.

new ThreadPoolExecutor.DiscardPolicy()
Potentially dangerous if every task is important.

DiscardOldestPolicy
Removes the oldest task from the queue and tries to submit the new task.

new ThreadPoolExecutor.DiscardOldestPolicy()
Use carefully because an older task may be important.

11.7 Queue + rejection strategy
A robust executor often looks like:

ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        4,
        8,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100),
        new ThreadPoolExecutor.CallerRunsPolicy()
    );
Conceptually:

              Tasks
                |
                v
        +---------------+
        | Thread Pool   |
        +---------------+
          |           |
          v           v
       Workers      Queue
          |           |
          +-----+-----+
                |
             FULL?
                |
                v
        Rejection Policy
12. Producer-Consumer Pattern
The producer-consumer pattern is one of the most important applications of BlockingQueue.

12.1 Concept
+----------+       +----------------+       +----------+
| Producer | ----> | BlockingQueue  | ----> | Consumer |
+----------+       +----------------+       +----------+
The producer generates work.

The queue stores pending work.

The consumer processes work.

12.2 Simple producer
BlockingQueue<Integer> queue =
        new ArrayBlockingQueue<>(10);

Thread producer = new Thread(() -> {
    try {
        for (int i = 1; i <= 10; i++) {
            queue.put(i);
            System.out.println(
                "Produced: " + i
            );
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});
12.3 Simple consumer
Thread consumer = new Thread(() -> {
    try {
        while (true) {
            Integer value = queue.take();

            System.out.println(
                "Consumed: " + value
            );
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});
Start:

producer.start();
consumer.start();
12.4 Why BlockingQueue is useful
Without a BlockingQueue, you might need to manually implement:

Locks
Conditions
wait()
notify()
Synchronization
State checking
With BlockingQueue:

queue.put(item);
queue.take();
much of the coordination is already provided.

12.5 Multiple producers and consumers
You can have:

Producer 1 ──┐
Producer 2 ──┤
Producer 3 ──┤
              ↓
       BlockingQueue
              ↓
Consumer 1 ──┤
Consumer 2 ──┤
Consumer 3 ──┘
This is common in:

Web servers
Background job processing
Message processing
Logging systems
File processing
Data pipelines
12.6 Poison Pill
A common technique for stopping consumers gracefully is a poison pill.

Example:

final String POISON_PILL = "STOP";
Producer:

queue.put("Task 1");
queue.put("Task 2");
queue.put(POISON_PILL);
Consumer:

while (true) {
    String task = queue.take();

    if (task.equals(POISON_PILL)) {
        break;
    }

    process(task);
}
For multiple consumers, you may need one poison pill per consumer or another coordinated shutdown strategy.

12.7 Backpressure
One of the most important concepts in producer-consumer systems is backpressure.

Suppose:

Producer speed = 1000 tasks/sec
Consumer speed = 100 tasks/sec
Without limits:

Queue
100
1000
10000
100000
...
Memory usage can grow dangerously.

With a bounded queue:

new ArrayBlockingQueue<>(1000)
eventually:

Queue FULL
    ↓
Producer blocks/rejects/slows
This is backpressure.

13. Complete Comparison
13.1 Normal queues
Queue	FIFO	Priority	Thread-safe	Blocking
ArrayDeque	Yes	No	No	No
LinkedList	Yes	No	No	No
PriorityQueue	No	Yes	No	No
ConcurrentLinkedQueue	Yes	No	Yes	No
13.2 Blocking queues
Queue	FIFO	Priority	Bounded	Blocking
ArrayBlockingQueue	Yes	No	Yes	Yes
LinkedBlockingQueue	Yes	No	Optional	Yes
PriorityBlockingQueue	No	Yes	No fixed bound	Yes
DelayQueue	Delay order	Time-based	No fixed bound	Yes
SynchronousQueue	Handoff	No	Capacity 0	Yes
14. Choosing the Right Queue
Use this decision tree:

Need a normal single-threaded FIFO queue?
              |
              v
         ArrayDeque


Need priority ordering?
              |
              v
        PriorityQueue


Need thread-safe non-blocking queue?
              |
              v
    ConcurrentLinkedQueue


Need producer-consumer blocking?
              |
              v
        BlockingQueue
              |
       +------+------+
       |             |
       v             v
   Bounded?       Special?
       |             |
      Yes       +----+-----+
       |        |          |
       v        v          v
ArrayBlocking Priority   Delay/
   Queue      Blocking   Sync
              Queue      Queue
15. Important Interview Questions
Q1. What is the difference between Queue and Deque?
Queue generally represents one-directional FIFO processing.

Deque supports insertion and removal at both ends.

Q2. Why is ArrayDeque preferred over Stack?
ArrayDeque is a modern Deque implementation and is generally preferred for stack operations in single-threaded code.

Q3. Is PriorityQueue FIFO?
No.

It processes elements according to priority/order.

Q4. Is PriorityQueue thread-safe?
No.

For concurrent priority processing, use:

PriorityBlockingQueue
Q5. What is BlockingQueue?
A thread-safe queue that supports blocking insertion/removal operations.

Q6. What happens when BlockingQueue is full?
With:

put()
the producer waits.

With:

offer()
it returns false if no space is available.

With:

offer(e, timeout, unit)
it waits up to the specified timeout.

Q7. What happens when BlockingQueue is empty?
With:

take()
the consumer waits.

With:

poll()
it returns null.

With:

poll(timeout, unit)
it waits for the specified time.

Q8. ArrayBlockingQueue vs LinkedBlockingQueue?
ArrayBlockingQueue is fixed-capacity and array-backed.

LinkedBlockingQueue is linked-node based and can be bounded or created with a very large maximum capacity.

Q9. What is SynchronousQueue?
A queue with no storage capacity that provides direct handoff between producers and consumers.

Q10. What is DelayQueue?
A blocking queue where an element becomes available only after its delay expires.

Q11. What is ConcurrentLinkedQueue?
A thread-safe, non-blocking FIFO queue designed for concurrent access.

Q12. Why does ThreadPoolExecutor need a queue?
Because worker threads may be busy while additional tasks arrive.

The queue stores tasks waiting for execution.

Q13. How does queue choice affect ThreadPoolExecutor?
It determines:

How many tasks can wait
When new workers are created
Whether tasks are buffered
Memory usage
Backpressure behavior
When tasks are rejected
Q14. What is RejectedExecutionHandler?
It determines what happens when a ThreadPoolExecutor cannot accept another task.

Common policies:

AbortPolicy
CallerRunsPolicy
DiscardPolicy
DiscardOldestPolicy
16. Queue Concepts to Memorize
Normal Queue
FIFO
Deque
Both ends
PriorityQueue
Priority
BlockingQueue
Thread-safe + waiting
ArrayBlockingQueue
Bounded + blocking
LinkedBlockingQueue
Linked + blocking + optional bound
PriorityBlockingQueue
Priority + blocking
DelayQueue
Delay + blocking
SynchronousQueue
Direct handoff + no storage
ConcurrentLinkedQueue
Concurrent + non-blocking
17. Relationship With Java Concurrency
These queue concepts fit into the larger Java concurrency architecture:

                         Java Concurrency
                                |
             +------------------+------------------+
             |                                     |
             v                                     v
       ExecutorService                       ForkJoinPool
             |
             v
     ThreadPoolExecutor
             |
             v
          Queue
             |
       +-----+------+
       |            |
       v            v
 Normal Queue   BlockingQueue
                    |
       +------------+------------+
       |            |            |
       v            v            v
ArrayBlocking  LinkedBlocking  Synchronous
    Queue          Queue          Queue
And:

ForkJoinPool
     |
     +-- Worker threads
     |
     +-- Work queues
     |
     +-- Work stealing
     |
     +-- RecursiveTask
     |
     +-- RecursiveAction
18. Most Important Mental Model
When learning Java concurrency, remember this:

                  TASK
                    |
                    v
             ThreadPoolExecutor
                    |
             Is worker available?
               /           \
             YES            NO
              |              |
              v              v
           Execute       Put in Queue
                             |
                         Queue full?
                         /       \
                       NO         YES
                       |           |
                       v           v
                    Wait       More workers?
                                  |
                             +----+----+
                             |         |
                            YES        NO
                             |          |
                             v          v
                       Create worker  Reject
This model explains a large portion of ThreadPoolExecutor.

19. Final Summary
The most important Java Queue classes and concepts are:

Queue
  |
  +-- ArrayDeque
  |
  +-- PriorityQueue
  |
  +-- BlockingQueue
        |
        +-- ArrayBlockingQueue
        |
        +-- LinkedBlockingQueue
        |
        +-- PriorityBlockingQueue
        |
        +-- DelayQueue
        |
        +-- SynchronousQueue
And for non-blocking concurrency:

ConcurrentLinkedQueue
The three major categories are:

1. Normal Queue
   → ArrayDeque
   → PriorityQueue

2. Blocking Queue
   → ArrayBlockingQueue
   → LinkedBlockingQueue
   → PriorityBlockingQueue
   → DelayQueue
   → SynchronousQueue

3. Non-blocking Concurrent Queue
   → ConcurrentLinkedQueue
For Java backend/concurrency interviews, the most important relationship is:

ExecutorService
      ↓
ThreadPoolExecutor
      ↓
BlockingQueue
      ↓
Worker Threads
      ↓
RejectedExecutionHandler
Understanding how the queue interacts with corePoolSize, maximumPoolSize, worker creation, and task rejection is more important than simply memorizing the queue classes.

This document gives you the full foundation. The next logical topic is ThreadPoolExecutor internals, especially execute(), Worker, ctl, worker-count/state transitions, getTask(), and exactly how BlockingQueue interacts with them.

---

# PriorityQueue in Java

`PriorityQueue` is a class in Java used when elements need to be processed according to **priority**, rather than normal FIFO order.

```
import java.util.PriorityQueue;
```

## 1\. Basic idea

A normal queue:

```
Insert: 30 → 10 → 20

Remove: 30 → 10 → 20
```

A `PriorityQueue`:

```
Insert: 30 → 10 → 20

Remove: 10 → 20 → 30
```

By default, the **smallest element has the highest priority**.

```
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(30);
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 20
System.out.println(queue.poll()); // 30
```

---

# 2\. Hierarchy

```
Collection
    ↓
Queue
    ↓
PriorityQueue
```

`PriorityQueue` implements:

```
Queue<E>
```

It is **not thread-safe**.

For concurrent use, Java provides:

```
PriorityBlockingQueue
```

---

# 3\. Internal Data Structure

The most important interview point:

> `PriorityQueue` is implemented using a **heap**, specifically a priority-queue heap structure.

For natural ordering, it behaves like a **min-heap**.

Example:

```
             10
           / \
         20 30
        / \
      40 50
```

The smallest element is always at the root:

```
peek() → 10
```

When you call:

```
poll()
```

the root is removed and the heap is rearranged.

---

# 4\. Important Operations

| Method | Purpose | Typical complexity |
| --- | --- | --- |
| `offer()` | Insert | O(log n) |
| `add()` | Insert | O(log n) |
| `peek()` | Get highest-priority element | O(1) |
| `poll()` | Remove highest-priority element | O(log n) |
| `remove(Object)` | Remove specific object | O(n) |
| `contains()` | Search | O(n) |

Example:

```
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(50);
queue.offer(10);
queue.offer(30);

System.out.println(queue.peek()); // 10
```

Notice:

```
peek()
 ↓
does NOT remove 10
```

Whereas:

```
queue.poll();
```

removes it.

---

# 5\. `peek()` vs `poll()`

```
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(30);
queue.offer(10);
queue.offer(20);

System.out.println(queue.peek());
```

Output:

```
10
```

The queue remains:

```
10, 20, 30
```

Now:

```
System.out.println(queue.poll());
```

Output:

```
10
```

Now `10` has been removed.

---

# 6\. PriorityQueue Is Not Fully Sorted

This is a **very important point**.

Don't assume:

```
System.out.println(queue);
```

will give:

```
[10, 20, 30, 40]
```

The heap only guarantees that the **head is the highest-priority element**.

For sorted processing, use repeated `poll()`:

```
while (!queue.isEmpty()) {
    System.out.println(queue.poll());
}
```

---

# 7\. Max-Heap

By default:

```
smallest → highest priority
```

If you want:

```
largest → highest priority
```

use a reverse comparator:

```
PriorityQueue<Integer> queue =
        new PriorityQueue<>(Comparator.reverseOrder());

queue.offer(10);
queue.offer(30);
queue.offer(20);

System.out.println(queue.poll()); // 30
System.out.println(queue.poll()); // 20
System.out.println(queue.poll()); // 10
```

Conceptually:

```
             30
           / \
         20 10
```

---

# 8\. Custom Objects

This is where `PriorityQueue` becomes very useful.

Suppose you have:

```
class Task {
    String name;
    int priority;

    Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
}
```

You can define priority using a `Comparator`:

```
PriorityQueue<Task> queue =
        new PriorityQueue<>(
            Comparator.comparingInt(task -> task.priority)
        );
```

Then:

```
queue.offer(new Task("Task A", 3));
queue.offer(new Task("Task B", 1));
queue.offer(new Task("Task C", 2));
```

Processing:

```
while (!queue.isEmpty()) {
    Task task = queue.poll();
    System.out.println(task.name);
}
```

Result:

```
Task B
Task C
Task A
```

because:

```
priority 1 → highest
priority 2
priority 3
```

---

# 9\. Custom Comparator

You can define any ordering.

For example:

```
PriorityQueue<Task> queue =
    new PriorityQueue<>(
        (a, b) -> Integer.compare(b.priority, a.priority)
    );
```

Now higher numbers have higher priority.

```
priority 10
priority 5
priority 1
```

will be processed:

```
10 → 5 → 1
```

---

# 10\. PriorityQueue With Strings

Strings use their natural ordering.

```
PriorityQueue<String> queue = new PriorityQueue<>();

queue.offer("Zebra");
queue.offer("Apple");
queue.offer("Mango");

while (!queue.isEmpty()) {
    System.out.println(queue.poll());
}
```

Output:

```
Apple
Mango
Zebra
```

---

# 11\. Does PriorityQueue Allow Duplicates?

Yes.

```
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(10);
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 10
```

Duplicates are allowed.

---

# 12\. Does PriorityQueue Allow `null`?

No.

```
PriorityQueue<Integer> queue = new PriorityQueue<>();

queue.offer(null);
```

This throws:

```
NullPointerException
```

---

# 13\. Is PriorityQueue Thread-Safe?

No.

```
PriorityQueue<Integer> queue =
        new PriorityQueue<>();
```

If multiple threads access it concurrently and modify it, you need external synchronization or a concurrent alternative.

For concurrent priority processing:

```
PriorityBlockingQueue<Integer> queue =
        new PriorityBlockingQueue<>();
```

---

# 14\. PriorityQueue vs PriorityBlockingQueue

| Feature | PriorityQueue | PriorityBlockingQueue |
| --- | --- | --- |
| Thread-safe | ❌ | ✅ |
| Priority-based | ✅ | ✅ |
| Blocking | ❌ | ✅ |
| Package | `java.util` | `java.util.concurrent` |
| `take()` | ❌ | ✅ |
| `put()` | ❌ | ✅ |

Example:

```
PriorityBlockingQueue<Integer> queue =
        new PriorityBlockingQueue<>();
```

Consumer can do:

```
Integer value = queue.take();
```

and wait if the queue is empty.

---

# 15\. PriorityQueue vs ArrayDeque

| Feature | PriorityQueue | ArrayDeque |
| --- | --- | --- |
| Ordering | Priority | FIFO/Deque |
| Internal structure | Heap | Resizable circular array |
| `peek()` | Highest priority | Head |
| `poll()` | Highest priority | Head |
| Thread-safe | No | No |
| Allows null | No | No |

Use:

```
ArrayDeque
    ↓
Normal FIFO queue

PriorityQueue
    ↓
Priority-based processing
```

---

# 16\. PriorityQueue vs TreeSet

These are sometimes confused.

### PriorityQueue

```
Allows duplicates
Maintains highest-priority element at head
```

### TreeSet

```
No duplicates according to its ordering
Maintains sorted-set semantics
```

Example:

```
PriorityQueue<Integer> pq =
        new PriorityQueue<>();

pq.add(10);
pq.add(10);
```

Both `10`s remain.

But:

```
TreeSet<Integer> set =
        new TreeSet<>();

set.add(10);
set.add(10);
```

Only one `10` remains.

---

# 17\. Real-World Uses

`PriorityQueue` is commonly used for:

- Job scheduling
- CPU scheduling simulations
- Dijkstra's shortest-path algorithm
- A\* search
- Event processing
- Top-K problems
- Merge K sorted lists
- Task prioritization
- Finding smallest/largest elements

---

# 18\. Example: Top Priority Tasks

```
class Task {
    String name;
    int priority;

    Task(String name, int priority) {
        this.name = name;
        this.priority = priority;
    }
}
```

Create the queue:

```
PriorityQueue<Task> queue =
    new PriorityQueue<>(
        Comparator.comparingInt(t -> t.priority)
    );
```

Add:

```
queue.offer(new Task("Email", 5));
queue.offer(new Task("Payment", 1));
queue.offer(new Task("Report", 3));
```

Process:

```
while (!queue.isEmpty()) {
    Task task = queue.poll();

    System.out.println(
        task.name + " - " + task.priority
    );
}
```

Output:

```
Payment - 1
Report - 3
Email - 5
```

---

# 19\. Important Interview Question: How does it work internally?

Suppose:

```
PriorityQueue<Integer> queue =
        new PriorityQueue<>();

queue.add(40);
queue.add(10);
queue.add(30);
queue.add(20);
```

Conceptually, the heap could look like:

```
             10
           / \
         20 30
        /
      40
```

When `10` is removed:

```
poll()
 ↓
remove root
 ↓
move last element
 ↓
heapify
 ↓
restore heap property
```

The important operations are often described as:

```
Insertion → sift up
Removal → sift down
```

Therefore:

```
offer() → O(log n)
poll() → O(log n)
peek() → O(1)
```

---

# 20\. Heap Property

For a min-heap:

```
Parent <= Children
```

Example:

```
          5
        / \
       10 20
      / \
     30 40
```

Every parent is smaller than or equal to its children.

It does **not** mean:

```
5 < 10 < 20 < 30 < 40
```

across every traversal.

That's why the queue isn't fully sorted.

---

# 21\. Common Mistakes

### Mistake 1: Assuming FIFO

Wrong:

```
PriorityQueue = FIFO
```

Correct:

```
PriorityQueue = priority-based
```

---

### Mistake 2: Assuming iteration is sorted

Wrong:

```
for (Integer value : queue) {
    // values are guaranteed sorted
}
```

Not guaranteed.

Use:

```
while (!queue.isEmpty()) {
    System.out.println(queue.poll());
}
```

if you need priority order.

---

### Mistake 3: Using it between multiple threads

`PriorityQueue` is not thread-safe.

Use:

```
PriorityBlockingQueue
```

when you need concurrent priority processing.

---

# 22\. Interview Summary

Remember these points:

```
PriorityQueue
     ↓
Queue implementation
     ↓
Priority-based ordering
     ↓
Heap internally
     ↓
Default = min-heap behavior
     ↓
Smallest element at head
```

### Complexity

```
offer() → O(log n)
poll() → O(log n)
peek() → O(1)
remove(Object) → O(n)
contains() → O(n)
```

### Important properties

- Allows duplicates
- Does not allow `null`
- Not thread-safe
- Not FIFO
- Uses heap-based ordering
- Supports natural ordering or `Comparator`
- `peek()` does not remove
- `poll()` removes the highest-priority element

### One-line interview answer

> **`PriorityQueue`****is a non-thread-safe****`Queue`****implementation backed by a heap, where the element with the highest priority is available at the head; by default, this is the smallest element according to natural ordering.**

:::

If you're studying this for **Java interviews**, the next useful topic is **Heap → Min Heap → Max Heap → how****`PriorityQueue.offer()`****and****`poll()`****perform sift-up/sift-down internally**.

---

# Concurrent Collections in Java

**Concurrent collections** are collections from `java.util.concurrent` designed to be safely accessed by **multiple threads concurrently**.

They are especially important in Java multithreading, `ExecutorService`, `ThreadPoolExecutor`, and producer-consumer systems.

```
import java.util.concurrent.*;
```

## 1\. Why do we need concurrent collections?

Consider:

```
List<Integer> list = new ArrayList<>();
```

If multiple threads modify the same `ArrayList` concurrently:

```
Thread 1 ──┐
Thread 2 ──┼──> ArrayList
Thread 3 ──┘
```

the collection is **not thread-safe**.

You could synchronize it:

```
List<Integer> list =
    Collections.synchronizedList(new ArrayList<>());
```

But this generally means operations are protected using synchronization.

Java's concurrent collections are designed specifically for concurrent access and can provide better scalability and specialized concurrency semantics.

---

# 2\. Main Concurrent Collections

The important ones are:

```
java.util.concurrent
│
├── ConcurrentHashMap
│
├── ConcurrentLinkedQueue
│
├── ConcurrentLinkedDeque
│
├── CopyOnWriteArrayList
│
├── CopyOnWriteArraySet
│
├── BlockingQueue
│ ├── ArrayBlockingQueue
│ ├── LinkedBlockingQueue
│ ├── PriorityBlockingQueue
│ ├── DelayQueue
│ └── SynchronousQueue
│
├── BlockingDeque
│ └── LinkedBlockingDeque
│
└── ConcurrentSkipList
    ├── ConcurrentSkipListMap
    └── ConcurrentSkipListSet
```

The most important for interviews are:

1. `ConcurrentHashMap`
2. `CopyOnWriteArrayList`
3. `ConcurrentLinkedQueue`
4. `BlockingQueue`
5. `ConcurrentSkipListMap`
6. `ConcurrentSkipListSet`

---

# 3\. ConcurrentHashMap

`ConcurrentHashMap` is a thread-safe implementation of `Map`.

```
ConcurrentHashMap<String, Integer> map =
    new ConcurrentHashMap<>();
```

Multiple threads can access it concurrently.

```
Thread 1 ──┐
Thread 2 ──┼──> ConcurrentHashMap
Thread 3 ──┘
```

Example:

```
ConcurrentHashMap<String, Integer> map =
    new ConcurrentHashMap<>();

map.put("Java", 10);
map.put("Spring", 20);

System.out.println(map.get("Java"));
```

## Important properties

- Thread-safe
- High concurrency
- Does not allow `null` keys
- Does not allow `null` values
- Provides atomic compound operations

For example:

```
map.putIfAbsent("Java", 100);
```

and:

```
map.computeIfAbsent(
    "Spring",
    key -> calculateValue(key)
);
```

are extremely useful in concurrent applications.

---

# 4\. ConcurrentHashMap vs HashMap

| Feature | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Thread-safe | ❌ | ✅ |
| Multiple concurrent readers | Not safely without external coordination | ✅ |
| Concurrent updates | ❌ | ✅ |
| Allows null key | ✅ | ❌ |
| Allows null value | ✅ | ❌ |
| Package | `java.util` | `java.util.concurrent` |

Do not simply replace every `HashMap` with `ConcurrentHashMap`; use it when the map is actually shared across threads.

---

# 5\. ConcurrentHashMap and Atomic Operations

This is one of the most important concepts.

Suppose you write:

```
if (!map.containsKey("Java")) {
    map.put("Java", 1);
}
```

The two operations together are **not one atomic operation**.

Another thread could modify the map between them.

Instead:

```
map.putIfAbsent("Java", 1);
```

does the operation atomically.

Other useful methods:

```
map.computeIfAbsent(key, function);
map.computeIfPresent(key, function);
map.compute(key, function);
map.merge(key, value, function);
```

Example:

```
map.merge(
    "Java",
    1,
    Integer::sum
);
```

This is useful for concurrent counters.

---

# 6\. ConcurrentLinkedQueue

We discussed this with `PriorityQueue`, but it belongs to the concurrent collections family.

```
ConcurrentLinkedQueue<Integer> queue =
    new ConcurrentLinkedQueue<>();
```

It is:

- Thread-safe
- Non-blocking
- FIFO
- Suitable for multiple producers/consumers
- Does not wait when empty

Example:

```
queue.offer(10);
queue.offer(20);

System.out.println(queue.poll());
```

Output:

```
10
```

If empty:

```
queue.poll();
```

returns:

```
null
```

It does **not** block.

---

# 7\. ConcurrentLinkedDeque

`ConcurrentLinkedDeque` is the concurrent version of a double-ended queue.

```
ConcurrentLinkedDeque<Integer> deque =
    new ConcurrentLinkedDeque<>();
```

You can operate on both ends:

```
deque.offerFirst(10);
deque.offerLast(20);

deque.pollFirst();
deque.pollLast();
```

Conceptually:

```
          first last
            ↓ ↓
        ┌───────┬───────┬───────┐
        │ 10 │ 20 │ 30 │
        └───────┴───────┴───────┘
            ↑ ↑
          remove remove
```

It is useful when multiple threads need concurrent access to both ends.

---

# 8\. CopyOnWriteArrayList

This is one of the most interesting concurrent collections.

```
CopyOnWriteArrayList<String> list =
    new CopyOnWriteArrayList<>();
```

The basic idea is:

> When the list is modified, a new underlying array is created.

Conceptually:

```
Before write:

Array A
[ A B C ]

Write operation

        ↓

New array

[ A B C D ]
```

Existing readers can continue reading the previous snapshot.

---

# 9\. Why CopyOnWriteArrayList?

It is particularly useful when:

```
Reads >> Writes
```

For example:

```
10,000 reads
     ↓
10 writes
```

This can be a good use case.

Typical examples:

- Listener lists
- Configuration snapshots
- Event subscribers
- Mostly-read application data

---

# 10\. Example

```
CopyOnWriteArrayList<String> list =
    new CopyOnWriteArrayList<>();

list.add("Java");
list.add("Spring");

for (String value : list) {
    System.out.println(value);
}
```

Concurrent modification during iteration behaves differently from an ordinary `ArrayList`.

The iterator works over a snapshot.

---

# 11\. CopyOnWriteArrayList — Important Disadvantage

Writes can be expensive because the underlying array must be copied.

So don't use it for:

```
Millions of writes
```

or a workload where:

```
Writes >> Reads
```

Mental model:

```
CopyOnWriteArrayList

Many reads + few writes
        ↓
       GOOD

Many writes
        ↓
       BAD
```

---

# 12\. CopyOnWriteArraySet

`CopyOnWriteArraySet` is a set based on copy-on-write behavior.

```
CopyOnWriteArraySet<String> set =
    new CopyOnWriteArraySet<>();
```

Example:

```
set.add("Java");
set.add("Spring");
set.add("Java");
```

The duplicate `"Java"` isn't added.

It is useful for small, mostly-read sets.

---

# 13\. BlockingQueue

`BlockingQueue` is extremely important in concurrent programming.

```
BlockingQueue<Task> queue =
    new ArrayBlockingQueue<>(100);
```

It provides thread-safe producer-consumer behavior.

```
Producer
   |
   v
BlockingQueue
   |
   v
Consumer
```

Producer:

```
queue.put(task);
```

Consumer:

```
Task task = queue.take();
```

If the queue is empty:

```
Consumer
   |
   v
queue.take()
   |
   v
WAIT
```

If the queue is full:

```
Producer
   |
   v
queue.put()
   |
   v
WAIT
```

---

# 14\. BlockingQueue Implementations

Important implementations:

```
BlockingQueue
│
├── ArrayBlockingQueue
├── LinkedBlockingQueue
├── PriorityBlockingQueue
├── DelayQueue
└── SynchronousQueue
```

## ArrayBlockingQueue

Bounded array-based queue:

```
new ArrayBlockingQueue<>(100);
```

## LinkedBlockingQueue

Linked-node based:

```
new LinkedBlockingQueue<>(100);
```

## PriorityBlockingQueue

Priority-based blocking queue:

```
new PriorityBlockingQueue<>();
```

## DelayQueue

Elements become available after their delay expires.

## SynchronousQueue

No normal storage capacity; it provides direct handoff.

---

# 15\. ConcurrentSkipListMap

`ConcurrentSkipListMap` is a concurrent sorted map.

```
ConcurrentSkipListMap<Integer, String> map =
    new ConcurrentSkipListMap<>();
```

Example:

```
map.put(30, "C");
map.put(10, "A");
map.put(20, "B");
```

The keys remain sorted:

```
10 → A
20 → B
30 → C
```

It is useful when you need:

```
Concurrent access
       +
Sorted keys
```

---

# 16\. ConcurrentSkipListSet

`ConcurrentSkipListSet` is the concurrent sorted-set implementation.

```
ConcurrentSkipListSet<Integer> set =
    new ConcurrentSkipListSet<>();
```

Example:

```
set.add(30);
set.add(10);
set.add(20);
```

Conceptually:

```
10
20
30
```

It provides concurrent access while maintaining sorted order.

---

# 17\. Why "Skip List"?

A skip list is a probabilistic data structure that uses multiple levels of links to allow efficient navigation.

Conceptually:

```
Level 2: 10 ───────────────> 30
             \
Level 1: 10 ───> 20 ───────> 30
             \ \
Level 0: 10 ───> 20 ───> 25 ───> 30
```

The higher levels allow the implementation to skip over many elements.

Typical operations are approximately:

```
get/put/remove → O(log n)
```

---

# 18\. Concurrent Collection vs Synchronized Collection

This distinction is important.

You can do:

```
List<Integer> list =
    Collections.synchronizedList(
        new ArrayList<>()
    );
```

This makes access synchronized.

But Java also provides:

```
CopyOnWriteArrayList<Integer> list =
    new CopyOnWriteArrayList<>();
```

These have different concurrency characteristics.

### Synchronized collection

Generally uses synchronization around operations.

### Concurrent collection

Designed specifically for concurrent workloads and may use techniques such as:

- Lock-free algorithms
- Fine-grained synchronization
- CAS
- Copy-on-write
- Specialized concurrent data structures

---

# 19\. CAS

CAS means:

> Compare-And-Swap

It is fundamental to many non-blocking concurrent algorithms.

Conceptually:

```
Current value = A

I expect A
    ↓
Compare
    ↓
Still A?
    ↓
YES
    ↓
Change A → B
```

If another thread already changed the value:

```
Expected = A
Actual = C

CAS fails
```

The operation can then retry or take another path.

---

# 20\. Lock-Free vs Blocking

This distinction is very important.

### ConcurrentLinkedQueue

Generally uses non-blocking concurrency techniques.

```
Thread
  ↓
attempt operation
  ↓
CAS
  ↓
success/failure
```

### BlockingQueue

Can actually make a thread wait:

```
Thread
  ↓
Queue empty
  ↓
WAIT
  ↓
Element arrives
  ↓
Continue
```

So:

```
ConcurrentLinkedQueue
        ↓
non-blocking

BlockingQueue
        ↓
blocking
```

---

# 21\. Concurrent Collections and Iterators

Different concurrent collections provide different iterator semantics.

For example, `ConcurrentHashMap` iterators are designed to tolerate concurrent modification and do **not** behave like the fail-fast iterators commonly associated with ordinary collections.

`CopyOnWriteArrayList` iterators operate over a snapshot.

Therefore, don't assume all concurrent collections have identical iterator behavior.

---

# 22\. Quick Comparison

| Collection | Thread-safe | Blocking | Sorted | Main use |
| --- | --- | --- | --- | --- |
| `ConcurrentHashMap` | ✅ | ❌ | ❌ | Concurrent map |
| `ConcurrentLinkedQueue` | ✅ | ❌ | ❌ | Non-blocking FIFO |
| `ConcurrentLinkedDeque` | ✅ | ❌ | ❌ | Concurrent deque |
| `CopyOnWriteArrayList` | ✅ | ❌ | ❌ | Many reads/few writes |
| `CopyOnWriteArraySet` | ✅ | ❌ | ❌ | Small read-heavy set |
| `ArrayBlockingQueue` | ✅ | ✅ | ❌ | Bounded producer-consumer |
| `LinkedBlockingQueue` | ✅ | ✅ | ❌ | Producer-consumer |
| `PriorityBlockingQueue` | ✅ | ✅ | Priority | Priority tasks |
| `DelayQueue` | ✅ | ✅ | Delay | Delayed tasks |
| `SynchronousQueue` | ✅ | ✅ | ❌ | Direct handoff |
| `ConcurrentSkipListMap` | ✅ | ❌ | ✅ | Sorted concurrent map |
| `ConcurrentSkipListSet` | ✅ | ❌ | ✅ | Sorted concurrent set |

---

# 23\. Which One Should You Choose?

Use this mental model:

```
Need concurrent Map?
        ↓
ConcurrentHashMap
```

```
Need concurrent FIFO queue
but don't want blocking?
        ↓
ConcurrentLinkedQueue
```

```
Need concurrent producer-consumer?
        ↓
BlockingQueue
```

```
Need many reads + very few writes?
        ↓
CopyOnWriteArrayList
```

```
Need concurrent sorted Map?
        ↓
ConcurrentSkipListMap
```

```
Need concurrent sorted Set?
        ↓
ConcurrentSkipListSet
```

```
Need direct producer → consumer handoff?
        ↓
SynchronousQueue
```

---

# 24\. Concurrent Collections + ExecutorService

These collections become particularly important with executors.

For example:

```
ThreadPoolExecutor executor =
    new ThreadPoolExecutor(
        4,
        8,
        60,
        TimeUnit.SECONDS,
        new ArrayBlockingQueue<>(100)
    );
```

Here:

```
ExecutorService
      ↓
ThreadPoolExecutor
      ↓
BlockingQueue
      ↓
Worker Threads
```

The queue safely coordinates tasks between submitting threads and worker threads.

---

# 25\. Interview Questions

### What is a concurrent collection?

A collection designed to safely support concurrent access by multiple threads, often with better scalability or specialized semantics than simply synchronizing a traditional collection.

### Is ConcurrentHashMap completely lock-free?

No. It uses a combination of synchronization and non-blocking techniques depending on the operation and implementation details. It should not simply be described as "completely lock-free."

### Why doesn't ConcurrentHashMap allow null?

Because in concurrent access, `null` would make it difficult to distinguish between:

```
key not present
```

and:

```
key present with null value
```

Methods such as `get()` returning `null` therefore have an unambiguous meaning.

### When should I use CopyOnWriteArrayList?

When reads greatly outnumber writes.

### ConcurrentLinkedQueue vs BlockingQueue?

```
ConcurrentLinkedQueue
→ thread-safe
→ non-blocking
→ poll() returns null when empty

BlockingQueue
→ thread-safe
→ supports blocking
→ take() waits when empty
```

### PriorityQueue vs PriorityBlockingQueue?

```
PriorityQueue
→ not thread-safe
→ not blocking

PriorityBlockingQueue
→ thread-safe
→ blocking
→ priority-based
```

---

# 26\. Final Mental Map

Memorize this:

```
                 CONCURRENT COLLECTIONS
                          |
       +------------------+------------------+
       | | |
       ↓ ↓ ↓
      MAP QUEUE LIST/SET
       | | |
       ↓ ↓ ↓
ConcurrentHashMap ConcurrentLinkedQueue CopyOnWriteArrayList
                    ConcurrentLinkedDeque CopyOnWriteArraySet
                           |
                           ↓
                    BlockingQueue
                           |
          +----------------+----------------+
          | | |
          ↓ ↓ ↓
   ArrayBlocking LinkedBlocking PriorityBlocking
          | | |
          +----------------+----------------+
                           |
                    SynchronousQueue
                           |
                       DelayQueue
```

The **six classes to know especially well for interviews** are:

```
1. ConcurrentHashMap
2. ConcurrentLinkedQueue
3. CopyOnWriteArrayList
4. ArrayBlockingQueue
5. LinkedBlockingQueue
6. ConcurrentSkipListMap
```

And the key distinction to remember is:

> **Concurrent collections are not one single synchronization strategy. Each collection is designed for a particular concurrency pattern—concurrent maps, non-blocking queues, read-heavy copy-on-write collections, blocking producer-consumer queues, or sorted concurrent collections.**
>
> ---
> 
