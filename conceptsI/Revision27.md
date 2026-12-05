# Virtual Threads in Java – Internal Working and In-Depth Concept

Virtual Threads are a lightweight threading mechanism introduced in Java 21 as a permanent feature. They are part of Project Loom and are designed to make highly concurrent applications easier to build and scale.

To understand virtual threads properly, you need to understand:

1. Platform threads vs virtual threads.
2. How virtual threads work internally.
3. Carrier threads and mounting/unmounting.
4. Continuation and stack management.
5. What happens during blocking operations.
6. Thread scheduling and execution.
7. Pinning and its limitations.
8. Performance, memory management and real-world use cases.

Let's understand these concepts from the JVM's internal perspective.

## 1. First, understand traditional Java threads

Traditionally, when you create a Java thread:

java

```java
Thread thread = new Thread(() -> {
    System.out.println("Hello");
});

thread.start();
```

Java creates a platform thread.

A platform thread is backed by an operating-system thread.

The relationship looks like this:

## Traditional platform threads

Java Application

Thread 1 · Thread 2 · Thread 3 · Thread 4

OS Thread 1

One-to-one mapping

OS Thread 2

One-to-one mapping

OS Thread 3

One-to-one mapping

OS Thread 4

One-to-one mapping

Each Java platform thread occupies an OS thread while it exists.

### What is the problem?

Suppose your application receives 10,000 HTTP requests simultaneously.

If you use the traditional thread-per-request model:

- 10,000 requests may require 10,000 platform threads.
- Each platform thread consumes native memory for its stack and other resources.
- The operating system must schedule these threads.
- Context switching creates overhead.
- Managing large numbers of threads becomes expensive.

The problem isn't that Java cannot create many threads. The problem is that OS threads are relatively expensive resources.

This is where virtual threads come into the picture.

## 2. What exactly is a virtual thread?

A virtual thread is a Java thread that is not permanently associated with a particular OS thread.

Instead, many virtual threads share a smaller number of OS threads.

These OS threads are called carrier threads.

## Virtual thread architecture

Java Application

VT1 · VT2 · VT3 · VT4 · VT5 · VT6 · VT7 · VT8

JVM Virtual Thread Scheduler

Carrier 1

OS Thread

VT1 / VT3

Carrier 2

OS Thread

VT2 / VT4

Virtual threads are scheduled onto carrier threads, not permanently assigned to them.

Illustrative architecture: the same carrier can execute many virtual threads at different times.

For example:

- 10,000 virtual threads can be created.
- A much smaller number of carrier threads execute them.
- When a virtual thread blocks in a supported operation, it can be suspended.
- Its carrier thread becomes available to execute another virtual thread.

The important idea: Virtual threads allow you to have a very large number of concurrent tasks without requiring an equally large number of OS threads.

## 3. Internal architecture: how virtual threads actually work

There are four important internal components.

| Component | Responsibility |
| --- | --- |
| Virtual Thread | Represents the application's independent task |
| Carrier Thread | Platform thread that executes a virtual thread |
| Virtual Thread Scheduler | Assigns virtual threads to carriers |
| Continuation | Preserves execution state so a virtual thread can suspend and resume |

Let's understand each one.

### A. Virtual Thread

A virtual thread is still an instance of `java.lang.Thread`.

For example:

java

```java
Thread vt = Thread.ofVirtual().start(() -> {
    System.out.println("Running virtual thread");
});
```

Internally, the virtual thread maintains its execution state, including information needed to continue execution after suspension.

It has its own logical call stack, even though it does not own a permanently dedicated OS thread.

### B. Carrier Thread

A carrier is an ordinary platform thread that temporarily executes a virtual thread.

Suppose we have:

- Virtual thread VT1
- Virtual thread VT2
- Virtual thread VT3
- Carrier thread CT1

Execution might look like this:

### Carrier execution timeline

Illustrative sequence, not simultaneous execution

Time 1

VT1 mounted

CT1 executes VT1

VT1 blocks on I/O and unmounts

Time 2

VT2 mounted

CT1 executes VT2

VT2 finishes

Time 3

VT3 mounted

CT1 executes VT3

VT1 becomes ready and is scheduled again

CT1 resumes VT1

Notice something important:

VT1 does not need to resume on CT1. It can resume on another carrier thread.

This is why a virtual thread is not permanently tied to a particular OS thread.

### C. Virtual Thread Scheduler

The scheduler decides which virtual thread should execute on available carrier threads.

In the standard JDK implementation, the default scheduler is based on a `ForkJoinPool` configured for virtual thread scheduling.

Important characteristics:

- It schedules virtual threads onto carrier threads.
- It manages runnable virtual thread tasks.
- It uses work-stealing scheduling.
- Its default parallelism is based on the number of available processors.
- It is separate from the operating system's scheduling of carrier threads.

The scheduler is not responsible for executing every virtual thread simultaneously. It manages which virtual threads get execution time on available carriers.

### D. Continuation – the most important internal concept

This is where virtual threads become interesting.

A continuation represents a computation that can be suspended and later resumed.

Imagine this code:

java

```java
void processRequest() {
    validateRequest();
    fetchUserFromDatabase();
    calculateResult();
    sendResponse();
}
```

Suppose `fetchUserFromDatabase()` takes two seconds.

With a traditional blocking platform thread, the OS thread remains occupied while waiting.

With a virtual thread, the JVM can suspend its execution at a supported blocking operation.

Conceptually:

### Virtual thread continuation

1. Start execution
   `validateRequest()`
2. Reach blocking operation
   `fetchUserFromDatabase()`
3. Suspend continuation
   Preserve the execution state, including the logical stack.
4. Carrier becomes available
   Another virtual thread can execute on it.
5. I/O operation completes
   The suspended virtual thread becomes eligible to resume.
6. Resume continuation
   Continue with `calculateResult()` and `sendResponse()`.

The major advantage is that your Java code still looks sequential.

You don't have to manually write callback chains or explicitly split your business logic into asynchronous stages.

The JVM and runtime manage suspension and resumption.

## 4. Mounting and unmounting – the core mechanism

These two terms are extremely important in virtual thread internals.

Mounting: Attaching a virtual thread's execution to a carrier thread so that it can execute.

Unmounting: Suspending the virtual thread's execution and freeing the carrier thread.

Let's understand the complete lifecycle.

## Mount and unmount lifecycle

Virtual Thread Created

Initially not executing

Scheduler selects virtual thread

MOUNT

Virtual thread runs on carrier

Execute Java code

Business logic / computation / I/O

Blocking

Unmount and wait

Carrier released

Completion

Finish execution

Thread terminated

If blocked: I/O completes → scheduler resumes virtual thread → mount again

One important distinction: not every blocking operation necessarily results in unmounting. The operation and the JVM implementation matter.

## 5. What happens internally during a database call?

Consider a real application:

java

```java
Thread.startVirtualThread(() -> {

    System.out.println("Request started");

    User user = userRepository.findById(101);

    System.out.println("User received");

    processUser(user);
});
```

Assume the database call takes 500 milliseconds.

Here is the conceptual execution:

Step 1: Virtual thread starts

The scheduler assigns the virtual thread to a carrier.

Step 2: Java code executes

The carrier executes:

java

```java
System.out.println("Request started");
```

Step 3: Database operation begins

The virtual thread invokes the JDBC driver.

Step 4: Thread reaches a blocking I/O operation

If the JDBC driver's network I/O uses a JDK-supported mechanism that can park and unmount the virtual thread, the virtual thread is suspended.

Step 5: Carrier becomes available

The carrier can execute another virtual thread while the database response is pending.

Step 6: Database response arrives

The waiting virtual thread becomes runnable.

Step 7: Scheduler resumes it

It can be mounted on an available carrier and continue executing.

Step 8: Execution completes

The virtual thread terminates.

Important: Virtual threads do not make database queries faster. Database connection limits, query execution time, and connection-pool capacity still apply.

## 6. How does a virtual thread preserve its stack?

This is one of the most interesting JVM internals.

In traditional Java threads, each platform thread has an OS-managed stack.

A virtual thread needs to preserve its execution state without requiring a dedicated, permanently allocated OS thread stack.

Java uses continuations and heap-managed stack chunks for this purpose.

Consider:

java

```java
void methodA() {
    methodB();
}

void methodB() {
    methodC();
}

void methodC() {
    Thread.sleep(5000);
}
```

When the virtual thread reaches the blocking operation, its logical execution stack looks conceptually like this:

### Logical call stack

methodA()

methodB()

methodC()

Blocking operation

Conceptual representation of the suspended computation, not an exact memory layout.

When suspension happens:

1. The JVM preserves the continuation's execution state.
2. Stack information is represented using stack chunks associated with the virtual thread.
3. The carrier can execute other work.
4. When resumed, the continuation restores the execution context.
5. Execution continues from the suspended point.

### Why is this important?

Imagine 100,000 virtual threads waiting for network responses.

You don't need 100,000 permanently occupied OS thread stacks.

Instead, the JVM manages their logical execution states in memory and uses a smaller number of carrier threads to execute them.

Virtual threads still consume memory. Their stack chunks and other associated objects are not free. But their memory requirements are generally much smaller than creating the same number of platform threads.

## 7. What happens when a virtual thread executes Thread.sleep()?

Example:

java

```java
Thread.startVirtualThread(() -> {
    System.out.println("Before sleep");

    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }

    System.out.println("After sleep");
});
```

In a virtual thread, `Thread.sleep()` normally parks the virtual thread and allows its carrier to be reused.

Compare the behavior:

| Platform thread | Virtual thread |
| --- | --- |
| OS thread waits | Virtual thread is parked |
| OS thread remains occupied | Carrier can be released |
| Another OS thread is needed for other work | Another virtual thread can use the carrier |

This is a major reason why virtual threads are effective for I/O-heavy applications.

## 8. What is thread pinning?

Thread pinning is an important limitation to understand.

A virtual thread is pinned when it cannot unmount from its carrier during a blocking operation.

In that situation, the carrier remains occupied.

### Example: Java 21–23

In these versions, a virtual thread can become pinned when it blocks inside a `synchronized` method or block.

java

```java
public synchronized void process() {

    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
}
```

If a virtual thread calls this method and blocks while holding the monitor, it can remain pinned to its carrier.

This can reduce scalability when many virtual threads do this concurrently.

### What about Java 24 and later?

There is an important version-specific improvement.

[JEP 491](<https://openjdk.org/jeps/491?utm_source=chatgpt.com>) changed synchronized methods and blocks so that virtual threads can generally unmount while holding Java monitors.

Therefore, the old advice that `synchronized` always pins virtual threads is outdated for Java 24+.

Native methods and certain foreign-function operations can still cause pinning.

### How do you identify pinning?

Java Flight Recorder provides a virtual-thread pinning event:

text

```text
jdk.VirtualThreadPinned
```

You can also inspect thread dumps and use JFR to investigate scheduling problems.

References:

Oracle Docs

+2

## 9. Does the virtual thread scheduler use ForkJoinPool?

Yes.

The standard virtual thread scheduler uses a specially configured `ForkJoinPool`.

Its responsibilities include:

- Scheduling runnable virtual threads.
- Distributing tasks among carrier threads.
- Using work stealing.
- Managing available carrier execution capacity.

An important distinction:

ForkJoinPool is the scheduler implementation, not the virtual thread itself.

For example:

java

```java
ExecutorService executor =
        Executors.newVirtualThreadPerTaskExecutor();

executor.submit(() -> {
    System.out.println(Thread.currentThread());
});
```

You are not manually submitting work to a normal fixed-size thread pool.

Instead, this executor creates a new virtual thread for each submitted task.

The scheduler then determines when and where those virtual threads execute.

## 10. How to create virtual threads

There are several ways.

### Method 1: Thread.startVirtualThread()

java

```java
public class Main {

    public static void main(String[] args) {

        Thread.startVirtualThread(() -> {
            System.out.println(
                Thread.currentThread()
            );
        });
    }
}
```

### Method 2: Thread.ofVirtual()

java

```java
Thread thread = Thread.ofVirtual()
        .name("my-virtual-thread")
        .start(() -> {
            System.out.println("Hello");
        });
```

### Method 3: Virtual thread executor

This is particularly useful in enterprise applications.

java

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args)
            throws Exception {

        try (ExecutorService executor =
                Executors.newVirtualThreadPerTaskExecutor()) {

            for (int i = 0; i < 1000; i++) {

                int taskId = i;

                executor.submit(() -> {
                    System.out.println(
                        "Task: " + taskId +
                        " Thread: " +
                        Thread.currentThread()
                    );
                });
            }
        }
    }
}
```

The executor creates one virtual thread per task.

Notice that you don't configure a fixed pool size here.

That's intentional: virtual threads are designed to be created in large numbers.

## 11. Virtual threads vs platform threads vs CompletableFuture

| Feature | Platform thread | Virtual thread | CompletableFuture |
| --- | --- | --- | --- |
| Type | OS-backed thread | JVM-managed thread | Async computation abstraction |
| Blocking I/O | Occupies OS thread | Can release carrier | Depends on implementation |
| Programming style | Sequential | Sequential | Often asynchronous composition |
| Lightweight | No | Yes | Not itself a thread |
| Best suited for | CPU and general tasks | High-concurrency blocking workloads | Async task composition |

One important point: `CompletableFuture` and virtual threads are not competitors. They solve different programming-model problems and can be used together.

## 12. When should you use virtual threads?

Virtual threads are particularly useful when your application performs many operations that spend time waiting.

RecommendedI/O-intensive workloads

- REST API calls
- Database queries
- Microservice-to-microservice communication
- File and network operations
- Applications handling many concurrent requests
  Limited benefitCPU-intensive workloads
- Image processing
- Video encoding
- Complex mathematical calculations
- Heavy machine learning computations

Why?

Suppose you have 8 CPU cores and 10,000 tasks.

If all 10,000 tasks are performing CPU-intensive calculations, they cannot execute simultaneously on 8 cores.

Virtual threads do not create additional CPU cores.

Their biggest benefit comes when tasks frequently wait for I/O.

## 13. Important production considerations

There are some common mistakes when adopting virtual threads.

1. Don't pool virtual threads unnecessarily.

Traditional platform threads are expensive, so developers often create fixed-size thread pools.

Virtual threads are designed to be created per task.

2. Control access to limited resources.

Suppose your database allows only 50 concurrent connections.

Creating 10,000 virtual threads doesn't mean your database can process 10,000 queries simultaneously.

You can use a semaphore to limit concurrent database operations:

java

```java
Semaphore semaphore = new Semaphore(50);

void accessDatabase() throws InterruptedException {

    semaphore.acquire();

    try {
        // Execute database operation
    } finally {
        semaphore.release();
    }
}
```

3. Be careful with ThreadLocal.

Virtual threads support `ThreadLocal`, but creating expensive objects in thread-local storage for every virtual thread can consume substantial memory.

4. Monitor application resource limits.

Virtual threads don't remove limitations related to:

- Database connections.
- Memory.
- External API rate limits.
- File descriptors.
- Network capacity.

## 14. Real-world Spring Boot example

Suppose you have a Spring Boot REST API:

java

```java
@RestController
public class UserController {

    @GetMapping("/users/{id}")
    public User getUser(@PathVariable Long id) {

        return userService.getUser(id);
    }
}
```

You can enable virtual threads in Spring Boot using:

properties

```properties
spring.threads.virtual.enabled=true
```

This requires a compatible Spring Boot version and Java 21 or later.

The application can use virtual threads for supported request-processing infrastructure.

Your controller and service code can remain largely unchanged.

This is one of the biggest advantages: you can often improve concurrency without rewriting your entire application into reactive programming.

## 15. Interview questions you should be able to answer

Test your understanding

0/8 explored

1. Are virtual threads managed by the operating system?

2. Can multiple virtual threads execute on one carrier?

3. Can a virtual thread switch between carrier threads?

4. Are virtual threads faster than platform threads?

5. Do virtual threads create more CPU cores?

6. What is a continuation?

7. Does Thread.sleep() block a carrier?

8. Does synchronized always pin virtual threads?

## 16. The complete internal picture

Let's connect everything.

## Java virtual thread architecture – complete picture

Application

10,000 independent tasks

Virtual Threads

Each has its own execution state and logical stack

Continuations

Suspend and resume computations

Virtual Thread Scheduler

Schedules runnable virtual threads

Carrier 1

Platform / OS thread

Carrier 2

Platform / OS thread

Operating System Scheduler

Schedules carrier threads on CPU cores

CPU Cores

Actual execution of machine instructions

### The five most important things to remember

1. A virtual thread is a lightweight Java thread managed by the JVM.
2. Carrier threads are platform threads that execute virtual threads.
3. Continuations allow virtual threads to suspend and resume.
4. Mounting and unmounting allow carriers to be reused while virtual threads wait.
5. Virtual threads improve concurrency and throughput, not raw CPU execution speed.

## Official resources for deeper study

- [Oracle – Virtual Threads documentation](<https://docs.oracle.com/en/java/javase/26/core/virtual-threads.html?utm_source=chatgpt.com>)
- [OpenJDK – VirtualThread.java internal implementation](<https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/VirtualThread.java?utm_source=chatgpt.com>)
- [JEP 444 – Virtual Threads](<https://openjdk.org/jeps/444?utm_source=chatgpt.com>)
- [JEP 491 – Synchronize Virtual Threads without Pinning](<https://openjdk.org/jeps/491?utm_source=chatgpt.com>)

My recommendation for mastering this topic: Study `VirtualThread.java`, continuations, `ForkJoinPool`, and the mount/unmount lifecycle in that order. These are the internals that explain how virtual threads actually work, beyond simply knowing how to create them.
