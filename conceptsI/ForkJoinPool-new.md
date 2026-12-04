## ForkJoinPool in Java

`ForkJoinPool` is a Java framework used to execute tasks concurrently by splitting a large task into smaller subtasks and combining their results.

It is part of the `java.util.concurrent` package and is based on the Work-Stealing Algorithm.

### 1. How ForkJoinPool works

It follows three main steps:

1. Fork: Split a large task into smaller independent tasks.
2. Execute: Execute subtasks in parallel using multiple worker threads.
3. Join: Combine the results of completed subtasks.

🚀 Demystifying Java’s ForkJoinPool: A Simple Guide to Parallel Performance

[linkedin.com](<https://www.linkedin.com/pulse/demystifying-javas-forkjoinpool-simple-guide-parallel-rahin-awadiya-dpndc?utm_source=chatgpt.com>)

### 2. Example in Java

Suppose we want to calculate the sum of an array using multiple threads.

java

```java
import java.util.concurrent.*;

class SumTask extends RecursiveTask<Integer> {

    private int[] arr;
    private int start, end;

    SumTask(int[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {

        if (end - start <= 2) {
            int sum = 0;

            for (int i = start; i < end; i++) {
                sum += arr[i];
            }

            return sum;
        }

        int mid = (start + end) / 2;

        SumTask left = new SumTask(arr, start, mid);
        SumTask right = new SumTask(arr, mid, end);

        left.fork();

        int rightResult = right.compute();
        int leftResult = left.join();

        return leftResult + rightResult;
    }
}

public class Main {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5, 6, 7, 8};

        ForkJoinPool pool = new ForkJoinPool();

        int result = pool.invoke(
            new SumTask(arr, 0, arr.length)
        );

        System.out.println("Sum: " + result);

        pool.shutdown();
    }
}
```

Output:

text

```text
Sum: 36
```

### 3. Important classes

| Class | Purpose |
| --- | --- |
| `ForkJoinPool` | Manages worker threads |
| `ForkJoinTask` | Base class for fork-join tasks |
| `RecursiveTask<V>` | Task that returns a result |
| `RecursiveAction` | Task that doesn't return a result |

### 4. Important methods

| Method | Description |
| --- | --- |
| `fork()` | Executes a task asynchronously |
| `join()` | Waits for a task and retrieves its result |
| `invoke()` | Executes a task and waits for its result |
| `compute()` | Contains the actual task logic |
| `shutdown()` | Initiates pool shutdown |
| `getParallelism()` | Returns target parallelism level |

### 5. What is Work Stealing?

This is the most important concept in `ForkJoinPool`.

Suppose there are four worker threads:

- Thread 1 has 5 tasks.
- Thread 2 has 2 tasks.
- Thread 3 has 0 tasks.
- Thread 4 has 1 task.

Thread 3 is idle, so it can steal a task from another worker's queue and execute it.

This improves CPU utilization and reduces idle time.

Java Multithreading, Concurrency, and Parallelism — Part 22.3 | by KRISHNA KISHORE V | Medium

[krishnakishorev.medium.com](<https://krishnakishorev.medium.com/java-multithreading-concurrency-and-parallelism-part-22-3-9bc0429adc2b?utm_source=chatgpt.com>)

### 6. ForkJoinPool vs ExecutorService

| Feature | ForkJoinPool | ExecutorService |
| --- | --- | --- |
| Main purpose | Divide and conquer | General task execution |
| Work stealing | Yes | Not inherently |
| Task splitting | Built-in support | Manual |
| Best suited for | CPU-intensive parallel tasks | General asynchronous tasks |
| Task types | RecursiveTask, RecursiveAction | Runnable, Callable |

### 7. Real-world use cases

- Parallel processing of large arrays.
- Parallel sorting and searching.
- Image processing.
- Mathematical computations.
- Recursive algorithms.
- Java parallel streams (commonly use the common ForkJoinPool).

### 8. Interview questions

1. What is ForkJoinPool in Java?
2. What is the work-stealing algorithm?
3. Difference between `RecursiveTask` and `RecursiveAction`?
4. Difference between `fork()` and `invoke()`?
5. What happens when you call `join()`?
6. What is `ForkJoinPool.commonPool()`?
7. How many threads does ForkJoinPool create by default?
8. Can ForkJoinPool cause thread starvation?
9. Can we create a custom ForkJoinPool?
10. Difference between ForkJoinPool and ThreadPoolExecutor?

Important interview point: ForkJoinPool is especially useful for CPU-bound, recursively decomposable tasks. It is not automatically the best choice for blocking I/O operations.

I can also explain the internal architecture of ForkJoinPool, including worker queues, work stealing, and how fork() and join() work internally, with a practical example.

---
# ForkJoinPool in Java – Internal Architecture + Interview Questions and Answers

Let's understand `ForkJoinPool` from an interview and practical Java developer perspective.

## Part 1: Internal architecture of ForkJoinPool

### 1. How ForkJoinPool works internally

`ForkJoinPool` uses a work-stealing algorithm. Internally, it maintains multiple worker threads, and each worker generally has its own deque (double-ended queue) of tasks.

Java Multithreading, Concurrency, and Parallelism — Part 22.3 | by KRISHNA KISHORE V | Medium

[krishnakishorev.medium.com](<https://krishnakishorev.medium.com/java-multithreading-concurrency-and-parallelism-part-22-3-9bc0429adc2b?utm_source=chatgpt.com>)

Consider this example:

- Worker Thread 1 has Task A and Task B.
- Worker Thread 2 has Task C and Task D.
- Worker Thread 3 has no tasks.

Worker Thread 3 can steal a task from another worker's queue instead of remaining idle.

### 2. How task execution happens

Suppose you have a task that calculates the sum of 1 to 8.

## Task splitting process

Sum(1–8)

Sum(1–4)

Sum(5–8)

Sum(1–2)

Sum(3–4)

Sum(5–6)

Sum(7–8)

Combine results = 36

Conceptual task decomposition and result combination.

The execution process:

1. The original task is submitted to ForkJoinPool.
2. The task splits into smaller subtasks.
3. Worker threads execute subtasks.
4. Idle workers steal tasks when possible.
5. `join()` waits for results.
6. The parent task combines the results.

### 3. What happens internally when calling fork()?

java

```java
left.fork();
```

- The task is scheduled for asynchronous execution.
- It is generally pushed onto the current worker's local deque when called from a worker.
- Another worker may steal it.
- The current thread can continue executing another task.

### 4. What happens internally when calling join()?

java

```java
int result = left.join();
```

- The current task needs the result of `left`.
- If the task is not completed, the worker may help execute tasks or wait for completion.
- Once completed, the result is returned.

Important: `join()` does not simply mean that the current thread always blocks. ForkJoinPool can use helping mechanisms to make progress.

## Part 2: Important ForkJoinPool concepts

### 1. RecursiveTask vs RecursiveAction

| Feature | RecursiveTask | RecursiveAction |
| --- | --- | --- |
| Return value | Yes | No |
| Parent class | ForkJoinTask | ForkJoinTask |
| Main method | compute() | compute() |
| Usage | Sum, search, calculation | Updating data, processing |

Example:

java

```java
class MyTask extends RecursiveTask<Integer> {

    @Override
    protected Integer compute() {
        return 100;
    }
}
```

Example of RecursiveAction:

java

```java
class MyAction extends RecursiveAction {

    @Override
    protected void compute() {
        System.out.println("Processing task");
    }
}
```

### 2. What is commonPool()?

Java provides a shared ForkJoinPool instance:

java

```java
ForkJoinPool pool = ForkJoinPool.commonPool();
```

Characteristics:

- Shared across the JVM.
- Used by parallel streams by default.
- Commonly reused by asynchronous CompletableFuture operations without an explicit executor.
- Its parallelism is configurable using JVM properties.

### 3. How many threads does ForkJoinPool create by default?

By default, the common pool's target parallelism is generally:

java

```java
Runtime.getRuntime().availableProcessors() - 1
```

For example, if the JVM reports 8 available processors:

text

```text
Common pool parallelism = 7
```

Note: This is the target parallelism, not a guarantee that exactly seven worker threads will always exist.

### 4. What is the difference between fork(), join(), and invoke()?

| Method | Meaning |
| --- | --- |
| `fork()` | Schedules a task asynchronously |
| `join()` | Retrieves the result, waiting or helping if necessary |
| `invoke()` | Executes a task and waits for its result |

Example:

java

```java
MyTask task = new MyTask();

int result = pool.invoke(task);
```

# Part 3: Top 15 ForkJoinPool interview questions with answers

### Q1. What is ForkJoinPool?

Answer:

ForkJoinPool is a Java concurrency framework that executes tasks by dividing large tasks into smaller subtasks and combining their results.

It uses work stealing to improve worker-thread utilization.

### Q2. What is the work-stealing algorithm?

Answer:

Work stealing is a scheduling technique where idle worker threads steal tasks from busy worker threads.

Each worker generally maintains its own task deque.

This improves load balancing and reduces idle CPU time.

### Q3. What is the difference between RecursiveTask and RecursiveAction?

Answer:

- RecursiveTask returns a result.
- RecursiveAction does not return a result.

Both support recursive task decomposition.

### Q4. What happens when we call fork()?

Answer:

The task is submitted asynchronously for execution.

It is generally placed in the current worker's local deque when invoked from a ForkJoinPool worker.

Another worker can steal and execute it.

### Q5. What happens when we call join()?

Answer:

It obtains the result of a previously submitted task.

If the task is incomplete, the current worker may help execute other tasks or wait until the result becomes available.

### Q6. What is ForkJoinPool.commonPool()?

Answer:

It is a shared ForkJoinPool instance available throughout the JVM.

It is commonly used by parallel streams and CompletableFuture asynchronous operations.

### Q7. Can we create a custom ForkJoinPool?

Answer:

Yes.

java

```java
ForkJoinPool pool = new ForkJoinPool(4);
```

Here, 4 represents the target parallelism level.

We can execute tasks using:

java

```java
pool.invoke(task);
```

### Q8. Can ForkJoinPool cause thread starvation?

Answer:

Yes.

For example, if all worker threads are blocked waiting for external operations, other tasks may not get a chance to execute.

ForkJoinPool is primarily designed for CPU-bound tasks.

Blocking operations should be handled carefully. ManagedBlocker can help the pool compensate for certain blocking situations.

### Q9. Difference between ForkJoinPool and ThreadPoolExecutor?

Answer:

| ForkJoinPool | ThreadPoolExecutor |
| --- | --- |
| Work-stealing scheduler | Traditional task queue scheduling |
| Supports recursive tasks | Supports Runnable and Callable |
| Good for divide-and-conquer | Good for general asynchronous tasks |
| Worker-local deques | Typically shared work queue |
| RecursiveTask/RecursiveAction | Runnable/Callable |

### Q10. What is parallelism in ForkJoinPool?

Answer:

Parallelism represents the target number of worker threads executing tasks simultaneously.

Example:

java

```java
ForkJoinPool pool = new ForkJoinPool(4);

System.out.println(pool.getParallelism());
```

Output:

text

```text
4
```

### Q11. What is the difference between parallelism and pool size?

Answer:

- Parallelism: Target concurrency level.
- Pool size: Number of worker threads currently in the pool.

They are not necessarily equal.

### Q12. Can we use ForkJoinPool for I/O operations?

Answer:

Yes, but it is generally not ideal for blocking I/O.

For example:

- Database calls.
- REST API calls.
- File reading.

These operations can occupy worker threads while waiting.

A dedicated executor is often more appropriate for blocking I/O.

### Q13. What is the default ForkJoinPool parallelism?

Answer:

Generally:

java

```java
Runtime.getRuntime().availableProcessors() - 1
```

For the common pool, this can be configured using:

text

```text
-Djava.util.concurrent.ForkJoinPool.common.parallelism=4
```

### Q14. What happens if we forget to call join()?

Answer:

The parent task might not wait for the child task's result.

Consequently, the parent could return an incomplete or incorrect result if it depends on that child task.

### Q15. Is ForkJoinPool thread-safe?

Answer:

Yes. ForkJoinPool supports concurrent task submission and execution.

However, shared mutable data accessed by tasks still needs proper synchronization or other thread-safe mechanisms.

# Part 4: Real-world interview scenario

Question:

You have 10 lakh records and need to process them in parallel. Would you use ForkJoinPool or ExecutorService?

Answer:

I would consider ForkJoinPool if:

- The records can be divided into independent chunks.
- Processing is CPU-intensive.
- Each chunk can be processed independently.
- Results can be combined afterward.

I would consider a dedicated ThreadPoolExecutor if:

- Processing involves database calls.
- Processing involves REST API calls.
- Tasks are primarily blocking I/O operations.
- I need explicit queueing and rejection policies.

The decision depends on the workload, not just the number of records.

# Part 5: Test your understanding

Try these five interview questions.

Java concurrency quiz

0/5 answered

1. Which algorithm does ForkJoinPool use?

Round Robin

Work Stealing

FIFO only

Priority Scheduling

2. Which class should be used when a task returns a result?

RecursiveAction

Runnable

RecursiveTask

Thread

3. What does fork() do?

Stops a thread

Schedules a task asynchronously

Combines results

Destroys the pool

4. What does join() do?

Creates a thread

Shuts down the pool

Retrieves a task's result

Splits an array

5. Which is generally better for blocking database operations?

Dedicated ExecutorService

RecursiveTask

RecursiveAction

CommonPool only

 Submit answers

My recommendation: For Java backend interviews, focus especially on work stealing, `RecursiveTask`, `RecursiveAction`, commonPool, CompletableFuture, thread starvation, and ForkJoinPool versus ThreadPoolExecutor. These concepts frequently connect to real-world concurrency questions.

---
Let's understand ForkJoinPool from the ground up, especially how it works internally in Java, how threads execute tasks, how work stealing happens, and how `fork()` and `join()` work together.

I'll use a practical example similar to what you might encounter in a Java backend application.

# 1. First understand the problem ForkJoinPool solves

Imagine you have an array containing 1 million integers and need to calculate their sum.

A normal single-threaded approach:

java

```java
int sum = 0;

for (int number : arr) {
    sum += number;
}
```

Only one thread processes all 1 million records.

We can improve this by dividing the array into smaller chunks:

- Thread 1 processes records 1–250,000.
- Thread 2 processes records 250,001–500,000.
- Thread 3 processes records 500,001–750,000.
- Thread 4 processes records 750,001–1,000,000.

Each thread calculates its own sum, and finally we combine the results.

This is called Divide and Conquer.

ForkJoinPool provides a framework to implement this approach.

# 2. Understand the internal architecture

Java Multithreading, Concurrency, and Parallelism — Part 22.3 | by KRISHNA KISHORE V | Medium

[krishnakishorev.medium.com](<https://krishnakishorev.medium.com/java-multithreading-concurrency-and-parallelism-part-22-3-9bc0429adc2b?utm_source=chatgpt.com>)

Let's understand its components.

### A. ForkJoinPool

This is the main thread pool that manages worker threads.

java

```java
ForkJoinPool pool = new ForkJoinPool(4);
```

Here, 4 is the target parallelism.

The pool manages task execution and worker scheduling.

### B. Worker threads

The pool creates and manages worker threads.

For example:

text

```text
ForkJoinPool
    |
    |--- Worker-1
    |--- Worker-2
    |--- Worker-3
    |--- Worker-4
```

These workers execute submitted tasks.

### C. Work queues (Deque)

Each worker generally has its own deque (double-ended queue) for tasks.

A deque allows tasks to be added and removed from both ends.

For example:

text

```text
Worker-1 Queue:
[Task-A] [Task-B] [Task-C]

Worker-2 Queue:
[Task-D] [Task-E]

Worker-3 Queue:
Empty

Worker-4 Queue:
[Task-F]
```

Normally:

- A worker executes tasks from its own queue.
- An idle worker tries to steal tasks from another worker's queue.

This is the foundation of work stealing.

# 3. What exactly is Work Stealing?

This is the most important concept for interviews.

Imagine four worker threads:

Before work stealing

Worker 1 4 tasks

A

B

C

D

Worker 2 2 tasks

E

F

Worker 3 Idle

Empty

Worker 4 1 tasks

G

Worker 3 steals Task A from Worker 1

After work stealing

Worker 1

BCD

Worker 3

A

Now Worker 3 is doing useful work instead of remaining idle.

Why is this useful?

Without work stealing:

- Some threads might finish early.
- Other threads might still have many tasks.
- CPU resources may remain underutilized.

With work stealing:

- Idle workers can help busy workers.
- Work gets distributed dynamically.
- Overall CPU utilization can improve.

One important internal detail: ForkJoinPool workers commonly push and pop their own tasks at one end of the deque, while thieves take tasks from the opposite end. This reduces contention.

# 4. Understand fork() and join() with a real example

Consider the following Java code:

java

```java
import java.util.concurrent.*;

class SumTask extends RecursiveTask<Integer> {

    private final int[] arr;
    private final int start;
    private final int end;

    SumTask(int[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {

        if (end - start <= 2) {
            int sum = 0;

            for (int i = start; i < end; i++) {
                sum += arr[i];
            }

            return sum;
        }

        int mid = (start + end) / 2;

        SumTask left =
            new SumTask(arr, start, mid);

        SumTask right =
            new SumTask(arr, mid, end);

        left.fork();

        int rightResult = right.compute();

        int leftResult = left.join();

        return leftResult + rightResult;
    }
}
```

Let's understand what happens.

Suppose:

java

```java
int[] arr = {1, 2, 3, 4, 5, 6, 7, 8};
```

Initially:

text

```text
Sum(1,2,3,4,5,6,7,8)
```

It divides the task into:

text

```text
             Sum(1-8)
              /    \
          Sum(1-4) Sum(5-8)
```

Now let's understand the three important operations.

### A. fork()

java

```java
left.fork();
```

This means:

"Schedule the left task for asynchronous execution."

The current worker doesn't necessarily wait for it to finish.

Another worker may execute it.

### B. compute()

java

```java
int rightResult = right.compute();
```

This means:

"Execute the right task directly on the current worker."

Notice that we don't fork both tasks.

We fork one task and execute the other directly.

This is a common ForkJoinPool programming pattern.

### C. join()

java

```java
int leftResult = left.join();
```

This means:

"Get the result of the left task."

If it is not completed, the worker may help execute tasks or wait for its completion.

Finally:

java

```java
return leftResult + rightResult;
```

The results are combined.

Execution example

Parent task: Sum(1–8)

Left task

fork()

Right task

compute()

Result = 10

Result = 26

join() + combine

# 36

# 5. RecursiveTask vs RecursiveAction

These are two important classes.

| RecursiveTask | RecursiveAction |
| --- | --- |
| Returns a result | Doesn't return a result |
| Extends ForkJoinTask | Extends ForkJoinTask |
| Uses compute() | Uses compute() |
| Example: Sum of array | Example: Update array values |

Example:

java

```java
class MyTask extends RecursiveTask<Integer> {

    @Override
    protected Integer compute() {
        return 100;
    }
}
```

Example without a return value:

java

```java
class MyAction extends RecursiveAction {

    @Override
    protected void compute() {
        System.out.println("Processing");
    }
}
```

Remember:

- Use RecursiveTask when you need a result.
- Use RecursiveAction when you only need to perform an operation.

# 6. What is commonPool()?

Java provides a shared ForkJoinPool.

java

```java
ForkJoinPool pool = ForkJoinPool.commonPool();
```

You don't need to create a new pool explicitly.

For example:

java

```java
List<Integer> numbers =
    Arrays.asList(1, 2, 3, 4, 5);

numbers.parallelStream()
       .forEach(System.out::println);
```

Parallel streams commonly use the common ForkJoinPool.

Similarly:

java

```java
CompletableFuture.supplyAsync(() -> {
    return "Hello";
});
```

Without an explicitly supplied executor, this commonly uses the common ForkJoinPool.

Important interview point: CommonPool is shared across the JVM. Heavy blocking tasks can affect other operations that use the same pool.

# 7. ForkJoinPool vs ThreadPoolExecutor

This is a very common Java backend interview question.

| Feature | ForkJoinPool | ThreadPoolExecutor |
| --- | --- | --- |
| Scheduling | Work stealing | Typically shared task queue |
| Best suited for | CPU-bound tasks | General-purpose tasks |
| Task decomposition | Recursive support | Usually manual |
| Task classes | RecursiveTask, RecursiveAction | Runnable, Callable |
| Parallel processing | Excellent for divide-and-conquer | Depends on implementation |

For example:

Use ForkJoinPool:

- Large array calculations.
- Image processing.
- Parallel sorting.
- Recursive mathematical operations.

Use ThreadPoolExecutor:

- REST API calls.
- Database calls.
- Background jobs.
- General asynchronous processing.

These are guidelines, not strict restrictions.

# 8. Advanced interview questions and answers

### Q1. Why do we use fork() for one task and compute() for another?

Because this reduces unnecessary task scheduling overhead.

One task is submitted asynchronously, while the current worker continues working on another task.

It also gives the pool opportunities to execute the forked task on another worker.

### Q2. Does join() always block the current thread?

No.

The worker may help execute other tasks or process the task it is waiting for before waiting.

### Q3. What happens if all worker threads are busy?

New tasks remain queued until workers become available.

Idle workers can steal tasks, but if all workers are busy, stealing doesn't create additional CPU capacity.

### Q4. Can ForkJoinPool handle blocking tasks?

Yes, but blocking can reduce available worker capacity.

For certain managed blocking operations, `ForkJoinPool.ManagedBlocker` can help the pool compensate by activating additional workers.

### Q5. What is the difference between parallelism and pool size?

- Parallelism is the target level of concurrent execution.
- Pool size is the actual number of worker threads currently in the pool.

They don't necessarily have the same value.

### Q6. How do you create a custom ForkJoinPool?

java

```java
ForkJoinPool pool = new ForkJoinPool(4);

try {
    Integer result = pool.invoke(task);
} finally {
    pool.shutdown();
}
```

This creates a pool with target parallelism of 4.

# 9. Test your understanding with a practical scenario

Imagine you have a Spring Boot application.

You need to process 100,000 customer records.

Each record requires:

- Calculating a discount.
- Calculating a tax.
- Updating some in-memory values.

Question: Would you use ForkJoinPool?

My answer:

If these are independent, CPU-intensive calculations, ForkJoinPool is a good candidate.

But if every record requires a database update or an external REST API call, I would generally use a dedicated executor with appropriate concurrency and resource limits.

This distinction is important in Java backend interviews.

# 10. Final revision cheat sheet

| Concept | Remember this |
| --- | --- |
| ForkJoinPool | Manages parallel task execution |
| Work stealing | Idle worker steals another worker's task |
| Deque | Double-ended task queue |
| fork() | Schedule task asynchronously |
| compute() | Execute task logic |
| join() | Obtain task result |
| RecursiveTask | Returns result |
| RecursiveAction | No result |
| commonPool() | Shared ForkJoinPool |
| Parallelism | Target concurrency |
| ManagedBlocker | Helps with managed blocking |

## Check your understanding

Let's try one important interview scenario.

Suppose Worker-1 has 10 tasks, Worker-2 has 2 tasks, and Worker-3 has no tasks. What happens?

A Worker-3 can steal a task from Worker-1.

Worker-3 must remain idle.

All tasks move to Worker-2.

ForkJoinPool creates a new JVM.

 Check answer

The most important thing to remember for interviews: ForkJoinPool is not simply a thread pool. Its main strength is intelligent task scheduling through work stealing, combined with recursive divide-and-conquer execution.
