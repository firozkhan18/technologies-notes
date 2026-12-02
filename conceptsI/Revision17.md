# What Are Virtual Threads? Internals of Virtual Threads in Java

**Virtual Threads** are lightweight threads introduced as a preview feature in Java 19 and made permanent in **Java 21** as part of Project Loom.

They allow Java applications to handle thousands or even millions of concurrent tasks without creating an equally large number of operating-system (OS) threads.

The primary goal is to make concurrent programming simpler, more scalable, and easier to maintain.

Let's understand virtual threads from the basics to their internal working.

## 1. What are Virtual Threads?

Traditionally, Java creates platform threads that map closely to operating-system threads.

For example:

java

```java
public class Main {
    public static void main(String[] args) {
        Thread thread = new Thread(() -> {
            System.out.println("Hello from thread!");
        });

        thread.start();
    }
}
```

A platform thread generally requires an OS thread, which consumes memory and operating-system resources.

Now, consider an application handling 100,000 HTTP requests simultaneously.

If every request requires a separate platform thread, resource consumption can become significant.

Virtual threads solve this problem.

java

```java
public class Main {
    public static void main(String[] args) {

        Thread thread = Thread.startVirtualThread(() -> {
            System.out.println("Hello from virtual thread!");
        });
    }
}
```

A virtual thread is a Java-managed thread that does not permanently occupy an OS thread.

Instead, many virtual threads share a smaller number of OS threads.

## 2. Platform Threads vs Virtual Threads

**Platform Threads**

- Closely mapped to OS threads.
- Relatively expensive.
- Limited by OS resources.
- Suitable for CPU-intensive tasks.

**Virtual Threads**

- Managed by JVM.
- Lightweight.
- Can scale to very high concurrency.
- Particularly useful for I/O-intensive tasks.

| Feature | Platform Threads | Virtual Threads |
| --- | --- | --- |
| Managed by | OS and JVM | JVM |
| OS thread mapping | Typically 1:1 | Many-to-few |
| Memory overhead | Higher | Lower |
| Creation cost | Higher | Lower |
| Context switching | OS-managed | JVM scheduling plus OS |
| Scalability | Limited | Very high |
| Best suited for | CPU-intensive workloads | I/O-intensive workloads |

## 3. Internals of Virtual Threads

This is the most important part.

Virtual threads use three important concepts:

1. Virtual threads
2. Carrier threads
3. Scheduler

Let's understand each one.

### A. Virtual Threads

Virtual threads are lightweight Java threads.

They are instances of `java.lang.Thread`, just like platform threads.

However, they are scheduled by the JVM rather than being permanently attached to an OS thread.

### B. Carrier Threads

Carrier threads are platform threads that execute virtual threads.

Think of them as workers.

For example:

- 10,000 virtual threads are created.
- The JVM has 8 carrier threads.
- These 8 carrier threads execute virtual threads as they become runnable.

A virtual thread runs on a carrier thread for some time and can release that carrier when it encounters certain blocking operations.

### C. Virtual Thread Scheduler

The virtual thread scheduler decides which virtual thread should execute on which carrier thread.

The default scheduler uses a work-stealing `ForkJoinPool`.

It schedules runnable virtual threads onto available carrier threads.

## 4. How Virtual Threads Work Internally

Consider an application that makes 10,000 database calls.

Each request runs inside its own virtual thread.

Here's how the JVM handles them:

### Step-by-step execution

**Step 1: Virtual thread creation**

The JVM creates thousands of virtual threads.

java

```java
Thread.startVirtualThread(() -> {
    processRequest();
});
```

These threads are initially lightweight Java objects, not thousands of newly created OS threads.

**Step 2: Scheduling**

The virtual thread scheduler selects a runnable virtual thread and assigns it to an available carrier thread.

**Step 3: Mounting**

When a virtual thread starts executing on a carrier thread, it is called _mounting_.

In other words:

- Virtual thread is mounted on a carrier thread.
- Carrier thread executes its Java code.
- The carrier thread is backed by an OS thread.

**Step 4: Blocking operation**

Suppose the virtual thread executes:

java

```java
Thread.sleep(5000);
```

Or it performs a blocking network operation.

If the operation supports virtual-thread-friendly blocking, the virtual thread can be suspended and unmounted from its carrier.

The carrier thread is then available to execute another virtual thread.

**Step 5: Unmounting**

Unounting means the virtual thread stops executing on its carrier thread temporarily.

Its execution state is preserved by the JVM.

**Step 6: Resuming**

When the blocking operation completes, the virtual thread becomes runnable again.

The scheduler can mount it onto an available carrier thread.

Importantly, it does not need to resume on the same carrier thread.

### Mounting and unmounting visualization

## Virtual thread execution lifecycle

**Virtual Thread A**

Runnable

(Mount)

**Carrier Thread 1**

Executing virtual thread A

(Blocking I/O / Sleep)

**Virtual Thread A unmounted**

Execution state preserved; carrier released

(Carrier executes another task)

**Carrier Thread 1**

Now executing virtual thread B

(A becomes runnable and remounts)

**Virtual Thread A resumes**

Possibly on a different carrier thread

This is the fundamental idea behind virtual threads: **when one task is waiting, another task can use the carrier thread.**

## 5. What Happens Inside the JVM?

Let's go a little deeper.

A virtual thread maintains its execution state, including its stack frames.

Unlike traditional platform threads, virtual thread stacks are not simply allocated as fixed, large OS thread stacks.

The JVM manages their stack storage dynamically, using stack chunks.

When a virtual thread is unmounted:

- Its execution state is preserved.
- Its stack frames are stored in JVM-managed memory.
- Its carrier thread can execute another virtual thread.

When the virtual thread resumes, the JVM restores its execution state and continues execution.

### Important internal components

| Component | Responsibility |
| --- | --- |
| Virtual Thread | Represents lightweight execution |
| Carrier Thread | Platform thread executing a virtual thread |
| Scheduler | Assigns virtual threads to carriers |
| Continuation | Preserves and resumes execution state |
| Stack Chunks | Store virtual thread stack frames |

A continuation is particularly important because it allows execution to be suspended and resumed.

Java's virtual thread implementation uses continuation machinery internally.

## 6. How to Create Virtual Threads

Java provides multiple ways to create virtual threads.

**Approach 1: Thread.startVirtualThread()**

java

```java
public class Main {
    public static void main(String[] args) {

        Thread.startVirtualThread(() -> {
            System.out.println(
                "Running: " + Thread.currentThread()
            );
        });
    }
}
```

**Approach 2: Thread.ofVirtual()**

java

```java
Thread thread = Thread.ofVirtual()
        .name("my-virtual-thread")
        .start(() -> {
            System.out.println("Hello");
        });
```

**Approach 3: Virtual Thread Executor**

This is especially useful in real-world applications.

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args)
            throws Exception {

        try (ExecutorService executor =
                Executors.newVirtualThreadPerTaskExecutor()) {

            for (int i = 0; i < 10_000; i++) {

                executor.submit(() -> {
                    Thread.sleep(1000);
                    System.out.println(
                        Thread.currentThread()
                    );
                    return null;
                });
            }
        }
    }
}
```

Here:

- 10,000 tasks are submitted.
- Each task gets its own virtual thread.
- Threads can suspend during sleep.
- Carrier threads can execute other tasks.
- The executor is automatically closed after all submitted tasks finish.

Java 21 or later is required for these permanent virtual-thread APIs.

## 7. What Are the Limitations of Virtual Threads?

Virtual threads are powerful, but they are not magic.

### A. CPU-intensive tasks

Consider:

java

```java
Thread.startVirtualThread(() -> {
    long result = 0;

    for (long i = 0; i < 1_000_000_000L; i++) {
        result += i;
    }
});
```

This task continuously consumes CPU.

It does not spend time waiting for I/O.

Therefore, virtual threads do not provide a significant performance advantage over platform threads for CPU-bound work.

### B. Pinning

Pinning occurs when a virtual thread cannot unmount from its carrier during certain operations.

In Java 21, important cases include:

- Blocking while executing inside a `synchronized` method or block.
- Certain native or foreign function calls.

For example:

java

```java
synchronized void process() throws Exception {
    Thread.sleep(5000);
}
```

In Java 21, blocking inside this synchronized method can pin the virtual thread to its carrier.

Java 24 changed this behavior for monitor-related pinning through JEP 491, so the Java version matters.

### C. Resource limitations

Virtual threads are cheap, but external resources are not unlimited.

For example:

- Database connection pools have limited connections.
- APIs have rate limits.
- Memory is finite.
- CPU cores are limited.

You should still use connection pools, semaphores, and other resource-management mechanisms where appropriate.

## 8. Virtual Threads vs CompletableFuture

Both can help build concurrent applications, but they solve slightly different problems.

| Feature | Virtual Threads | CompletableFuture |
| --- | --- | --- |
| Programming style | Synchronous | Asynchronous |
| Blocking operations | Supported efficiently | Usually avoid blocking |
| Thread management | JVM | Executor-based |
| Code readability | Generally simpler | Can become complex with chains |
| Best use | Blocking I/O workloads | Async workflows and composition |

For example, with virtual threads:

java

```java
String response = httpClient.send(
    request,
    HttpResponse.BodyHandlers.ofString()
).body();
```

You can write ordinary blocking-style code without consuming a carrier thread throughout supported blocking I/O.

## 9. Real-World Use Cases

Virtual threads are particularly useful in:

- **Spring Boot microservices****:** Handle many concurrent HTTP requests.
- **REST APIs****:** Handle requests waiting for external services.
- **Database operations****:** Support many concurrent database queries, subject to connection limits.
- **Payment services****:** Handle multiple external payment API calls.
- **E-commerce applications****:** Handle concurrent customer requests.
- **Distributed systems****:** Make blocking network communication more scalable.

For Spring Boot, virtual threads can be enabled with:

properties

```properties
spring.threads.virtual.enabled=true
```

This requires a compatible Spring Boot version and Java 21 or later.

## 10. Important Interview Questions

Here are some questions worth preparing:

1. What is the difference between platform threads and virtual threads?
2. What is Project Loom?
3. What is a carrier thread?
4. What is mounting and unmounting?
5. How does the virtual thread scheduler work?
6. What is a continuation?
7. What are stack chunks?
8. What is thread pinning?
9. Can virtual threads improve CPU-intensive operations?
10. Should we create a thread pool for virtual threads?
11. Can virtual threads use ThreadLocal?
12. How do virtual threads work with Spring Boot?
13. How do virtual threads improve microservice scalability?
14. What happens when a virtual thread performs a blocking database operation?
15. How do you monitor virtual threads?

## 11. Important Java Version Differences

Virtual threads have evolved since their introduction.

| Java version | Important change |
| --- | --- |
| Java 19 | First preview |
| Java 20 | Second preview |
| Java 21 | Final feature |
| Java 24 | JEP 491: synchronized-related pinning largely eliminated |

One important correction for modern Java: in Java 24 and later, executing blocking operations inside `synchronized` blocks generally no longer pins virtual threads. Native and foreign function calls can still cause pinning.

## 12. Official Resources to Learn More

- — Original feature specification.
- — Java 24 improvement.
- — Official documentation.
- — Practical guidance.

---

## Final takeaway

# Virtual Threads = Lightweight Concurrency

Remember these five concepts:

1. **Virtual Thread****:** Lightweight Java-managed thread.
2. **Carrier Thread****:** Platform thread that executes a virtual thread.
3. **Scheduler****:** Assigns virtual threads to carrier threads.
4. **Mounting/Unmounting****:** Attaching and detaching virtual threads from carriers.
5. **Continuation****:** Mechanism that allows execution to suspend and resume.

**The biggest benefit****:** Instead of keeping an expensive OS thread occupied while a request waits for I/O, Java can free that carrier to execute another task.

My recommendation: Learn virtual threads by building a small Spring Boot REST API that makes multiple parallel HTTP calls using `Executors.newVirtualThreadPerTaskExecutor()`. This will make the internal concepts much easier to understand.
