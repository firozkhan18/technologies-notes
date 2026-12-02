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

---
These are very common Java 21 / Project Loom interview questions, especially for Senior Java, Lead, Solution Architect, and Microservices roles. Here are concise interview-ready answers.

1. What is the difference between Platform Threads and Virtual Threads?
Platform Thread	Virtual ThreadTraditional OS thread	Lightweight JVM-managed thread
1 Thread = 1 OS thread	Many virtual threads share few OS threads
Expensive to create	Cheap to create
High memory consumption (MBs)	Very small memory footprint
Limited scalability	Millions can be created
Context switching handled by OS	Scheduling handled by JVM
Interview Answer

Platform threads are directly mapped to operating system threads, while virtual threads are lightweight JVM-managed threads introduced by Project Loom. Virtual threads allow millions of concurrent tasks by multiplexing many virtual threads onto a small number of carrier threads.

2. What is Project Loom?
Answer

Project Loom is a Java initiative designed to improve concurrency by introducing:

Virtual Threads
Continuations
Structured Concurrency
Scoped Values
Goal

Enable writing high-throughput concurrent applications using the familiar thread-per-request model without the scalability limitations of traditional threads.

3. What is a Carrier Thread?
Answer

A carrier thread is an actual platform thread that executes virtual threads.

Virtual Thread A
Virtual Thread B
Virtual Thread C
       ↓
   Carrier Thread
       ↓
    OS Thread

Interview Statement

Carrier threads are platform threads managed by the JVM that temporarily execute virtual threads.

4. What is Mounting and Unmounting?
Mounting

When a virtual thread is assigned to a carrier thread.

Virtual Thread
      ↓
Carrier Thread

Unmounting

When a virtual thread blocks (I/O, sleep etc.) it detaches from the carrier thread.

Virtual Thread -- waiting
      ✗
Carrier Thread becomes free

Benefit

The carrier thread can immediately execute another virtual thread.

5. How does the Virtual Thread Scheduler work?
Answer

The JVM uses a ForkJoinPool-based scheduler.

Process:

Virtual thread becomes runnable.
Scheduler picks a carrier thread.
Virtual thread gets mounted.
Executes code.
On blocking operation:
Unmounted
Carrier released
Resumed later on any carrier thread.
Interview Answer

Virtual threads are scheduled by the JVM using a ForkJoinPool-based scheduler rather than the operating system scheduler.

6. What is a Continuation?
Answer

A continuation represents a paused computation that can later resume from the same point.

Think of it as:

Pause Execution
↓
Save State
↓
Resume Later


Virtual threads are built using continuations internally.

Interview One-Liner

Continuations allow the JVM to suspend and resume execution without blocking an operating system thread.

7. What are Stack Chunks?
Traditional Thread
Fixed Stack
1 MB


Allocated at thread creation.

Virtual Thread
Chunk 1
Chunk 2
Chunk 3


Stores stack dynamically.

Benefits
Smaller memory usage
Stack grows on demand
Millions of threads possible
Interview Answer

Virtual thread stacks are stored in dynamically allocated stack chunks rather than a fixed-size OS stack.

8. What is Thread Pinning?
Answer

Pinning occurs when a virtual thread cannot be unmounted from its carrier thread.

Common causes:

synchronized


Native methods

JNI Calls


Foreign Function Calls

Example
synchronized(lock) {
    Thread.sleep(5000);
}


The carrier thread remains occupied.

Problem
Virtual Thread
      ↓
Carrier Thread
      ↓
Blocked


Reduced scalability.

Interview Statement

Thread pinning happens when a virtual thread cannot release its carrier thread during blocking operations.

9. Can Virtual Threads Improve CPU-Intensive Operations?
Answer

❌ Usually No.

Virtual threads do not make CPUs faster.

Example:

Image Processing
Encryption
Sorting
Machine Learning


These are CPU-bound tasks.

Recommendation

Use:

ForkJoinPool
Parallel Streams
ExecutorService

Interview Answer

Virtual threads are primarily beneficial for I/O-bound workloads, not CPU-bound computations.

10. Should We Create a Thread Pool for Virtual Threads?
Answer

Usually: ❌ No

Virtual threads are already lightweight.

Bad idea:

Executors.newFixedThreadPool(100)


Good:

Executors.newVirtualThreadPerTaskExecutor()

Interview Statement

Virtual threads eliminate the need for traditional thread pools because creating a virtual thread is very cheap.

11. Can Virtual Threads Use ThreadLocal?
Answer

✅ Yes.

ThreadLocal<String> user =
        new ThreadLocal<>();


Works normally.

However:

❌ Excessive ThreadLocal usage increases memory consumption.

Better Alternatives
Scoped Values (Java 21)
Context Propagation Frameworks
Interview Answer

Virtual threads fully support ThreadLocal, but excessive use can reduce the scalability benefits.

12. How do Virtual Threads work with Spring Boot?
Spring Boot 3.2+

Enable in:

spring.threads.virtual.enabled=true


Spring automatically uses:

VirtualThreadTaskExecutor


for request processing.

Benefits
Higher concurrency
Less thread contention
Better resource utilization
Interview Answer

Spring Boot 3.2+ provides native support for virtual threads through a simple configuration property.

13. How do Virtual Threads Improve Microservice Scalability?
Traditional Model
1000 Requests
↓
1000 Platform Threads
↓
Huge Memory Usage

Virtual Threads
100000 Requests
↓
100000 Virtual Threads
↓
Few Carrier Threads

Benefits
More concurrent requests
Lower memory usage
Better throughput
Simpler code
Interview Answer

Virtual threads enable the thread-per-request model to scale to very high levels of concurrency with significantly lower resource consumption.

14. What happens when a Virtual Thread performs a Blocking Database Operation?

Example:

String user =
    jdbcTemplate.queryForObject(...);

Process
Virtual Thread
      ↓
Database Call
      ↓
Unmounted
      ↓
Carrier Released
      ↓
DB Response Arrives
      ↓
Remounted
      ↓
Execution Continues

Benefits

Carrier thread is not blocked while waiting.

Interview Answer

During blocking JDBC operations, the virtual thread is typically suspended and unmounted, allowing the carrier thread to execute other work.

15. How do you Monitor Virtual Threads?
JDK Tools
jcmd
jcmd <pid> Thread.dump_to_file dump.txt

jstack
jstack <pid>

JFR
Java Flight Recorder

JConsole
Thread Monitoring

Mission Control
Advanced Analysis

Detect Pinning

Enable:

-Djdk.tracePinnedThreads=full

Interview Answer

Virtual threads can be monitored using standard JDK tools such as JFR, jcmd, jstack, and Java Mission Control. Pinned virtual threads can be detected using -Djdk.tracePinnedThreads.

Frequently Asked Follow-up Questions
Why are virtual threads called lightweight threads?
How many virtual threads can JVM create?
Why doesn't a virtual thread need a thread pool?
What is the relationship between continuations and virtual threads?
Why is synchronized problematic with virtual threads?
Virtual Threads vs Reactive Programming?
Virtual Threads vs CompletableFuture?
Virtual Threads vs WebFlux?
Virtual Threads vs Kotlin Coroutines?
When should you NOT use virtual threads?

Golden Interview Summary:

Virtual Threads (Project Loom) make Java's traditional thread-per-request model highly scalable by decoupling application threads from operating system threads. They are ideal for I/O-bound applications such as REST APIs, microservices, database-heavy systems, and messaging applications, but they do not improve CPU-bound work. The JVM schedules millions of virtual threads onto a small pool of carrier threads using continuations, mounting/unmounting, and dynamic stack chunks.

---

These follow-up questions are very common in Java 21, Spring Boot 3, Microservices, and Solution Architect interviews. Here are interview-quality answers.

1. Why are Virtual Threads called lightweight threads?
Answer

Virtual threads are called lightweight because they consume significantly fewer resources than platform threads.

Platform Thread
1 Java Thread
      ↓
1 OS Thread
      ↓
~1 MB Stack

Virtual Thread
1 Virtual Thread
      ↓
Small JVM Object
      ↓
Dynamic Stack Chunks


Benefits:

Extremely cheap creation
Very low memory footprint
No dedicated OS thread required
Millions can coexist
Interview One-Liner

Virtual threads are lightweight because they are managed by the JVM instead of the operating system and use dynamically allocated stack storage rather than a dedicated OS thread stack.

2. How many Virtual Threads can JVM create?
Answer

There is no fixed limit.

The limit depends on:

Available heap memory
Stack chunk usage
Application workload

Example:

for (int i = 0; i < 1_000_000; i++) {
    Thread.startVirtualThread(() -> {
        Thread.sleep(Duration.ofHours(1));
    });
}


Creating millions of virtual threads is practical on modern hardware.

Interview One-Liner

The JVM can create millions of virtual threads, with the actual limit determined mainly by available memory rather than operating system thread limits.

3. Why doesn't a Virtual Thread need a Thread Pool?
Traditional Threads

Creating OS threads is expensive.

Executors.newFixedThreadPool(100)


Thread pools reduce:

Creation cost
Context switching
Memory usage
Virtual Threads

Creation cost is extremely small.

try (var executor =
     Executors.newVirtualThreadPerTaskExecutor()) {

    executor.submit(task);
}


Each task gets its own thread.

Interview Answer

Virtual threads are so cheap to create that pooling them provides little benefit. The JVM already schedules them efficiently over a small set of carrier threads.

4. What is the relationship between Continuations and Virtual Threads?
Answer

Virtual threads are built on top of continuations.

Continuation

Ability to:

Pause
↓
Store State
↓
Resume Later

Virtual Thread Internally
Virtual Thread
      ↓
Continuation
      ↓
Scheduler
      ↓
Carrier Thread


When a virtual thread blocks:

Save Continuation State
↓
Release Carrier
↓
Resume Later

Interview One-Liner

Continuations are the low-level JVM mechanism used to suspend and resume virtual threads efficiently.

5. Why is synchronized problematic with Virtual Threads?
Example
synchronized(lock) {
    Thread.sleep(5000);
}

What Happens?
Virtual Thread
      ↓
Carrier Thread
      ↓
Pinned
      ↓
Cannot Unmount


Normally:

Block
↓
Unmount
↓
Carrier Free


But inside a synchronized block:

Block
↓
Remain Mounted
↓
Carrier Occupied

Result
Reduced scalability
Fewer carrier threads available
Better Alternative
ReentrantLock

Interview Answer

Synchronized blocks may pin virtual threads to carrier threads, preventing unmounting during blocking operations and reducing scalability.

6. Virtual Threads vs Reactive Programming?
Virtual Threads	Reactive ProgrammingBlocking style code	Non-blocking style
Easier to read	More complex
Sequential programming	Functional/event-driven
Less learning curve	Steeper learning curve
Good for JDBC	Good for reactive DB drivers
Example

Virtual Thread:

User user = repository.findById(id);
Order order = orderService.fetch(id);


Reactive:

repository.findById(id)
          .flatMap(orderService::fetch);

Interview Answer

Virtual threads simplify concurrency by allowing traditional blocking code to scale, whereas reactive programming achieves scalability through non-blocking event-driven processing.

7. Virtual Threads vs CompletableFuture?
CompletableFuture
CompletableFuture<User> user =
        supplyAsync(...);


Requires:

Async composition
Callbacks
Future chaining
Virtual Thread
User user = service.getUser();
Order order = service.getOrder();


Simple blocking style.

Comparison
CompletableFuture	Virtual ThreadAsync API	Thread API
Callback-style	Sequential code
Complex workflows	Easy workflows
Good for parallel composition	Good for request processing
Interview Answer

CompletableFuture focuses on asynchronous task composition, while virtual threads allow scaling concurrent tasks without changing the programming model.

8. Virtual Threads vs WebFlux?
Spring MVC + Virtual Threads
@GetMapping("/users")
public User getUser() {
    return service.getUser();
}


Uses traditional blocking code.

WebFlux
@GetMapping("/users")
public Mono<User> getUser() {
    return repository.getUser();
}


Uses reactive streams.

Comparison
Virtual Threads	WebFluxEasier migration	Requires redesign
Works with JDBC	Best with R2DBC
Simpler debugging	More complex debugging
Traditional programming	Reactive programming
Interview Answer

For many applications, virtual threads provide WebFlux-like scalability while preserving the simpler synchronous programming model.

9. Virtual Threads vs Kotlin Coroutines?
Similarity

Both:

Lightweight
Suspend execution
Resume later
Improve scalability
Kotlin Coroutine
launch {
   delay(1000)
}


Language feature.

Virtual Thread
Thread.startVirtualThread(() -> {
    Thread.sleep(1000);
});


JVM feature.

Comparison
Kotlin Coroutines	Virtual ThreadsKotlin only	All Java applications
Cooperative suspension	JVM-managed suspension
Requires coroutine APIs	Uses normal thread APIs
Language-level	Runtime-level
Interview Answer

Coroutines are a Kotlin language feature for lightweight concurrency, while virtual threads are a JVM-level feature that brings lightweight concurrency to standard Java code.

10. When should you NOT use Virtual Threads?
1. CPU-Bound Workloads

Example:

Image Processing
Encryption
Video Encoding
ML Training


Virtual threads do not increase CPU power.

Use:

ForkJoinPool
Parallel Streams
ExecutorService

2. Heavy Use of synchronized
synchronized(lock) {
    blockingCall();
}


Can cause pinning.

3. Native/JNI Intensive Applications
JNI
Native Libraries
Foreign Function Calls


May prevent efficient suspension.

4. Existing Mature Reactive Architecture

If the system is already built on:

Spring WebFlux
Project Reactor
R2DBC
Reactive Kafka


A migration may provide limited value.

Interview Answer

Virtual threads are not ideal for CPU-bound workloads, applications with excessive thread pinning, heavy JNI usage, or systems that already have a well-optimized reactive architecture.

Ultimate Interview Question
"When would you choose Virtual Threads over WebFlux?"

Strong Senior-Level Answer:

I would choose virtual threads when building I/O-bound microservices that use traditional blocking APIs such as JDBC, REST clients, and messaging systems because they allow me to retain the simple thread-per-request programming model while achieving massive concurrency. I would choose WebFlux when I need end-to-end non-blocking processing with reactive drivers and already operate within a reactive ecosystem. For most enterprise Spring Boot microservices, virtual threads offer the best balance of simplicity, maintainability, and scalability.

---

Interview Question: When would you choose Virtual Threads over WebFlux?

Short Answer:

I would choose Virtual Threads when building I/O-bound applications that use traditional blocking APIs such as JDBC, REST clients, and messaging systems because they provide excellent scalability while keeping the code simple and easy to maintain. I would choose WebFlux when I need end-to-end non-blocking processing and am using a fully reactive technology stack.

When I Would Choose Virtual Threads
✅ Existing Spring MVC Applications

If my application already uses:

Spring MVC
JPA/Hibernate
JDBC
RestTemplate
Feign Client


I can enable virtual threads with minimal changes:

spring.threads.virtual.enabled=true


No major rewrite required.

✅ Blocking I/O Heavy Workloads

Examples:

Database queries
REST API calls
Kafka consumers/producers
File I/O
Cloud service integrations

Typical microservice flow:

User user = userRepository.findById(id);
Order order = orderService.getOrders(id);
Notification notification = notificationService.send(user);


This remains simple, readable, and scalable.

✅ Faster Development and Easier Debugging

Traditional code:

User user = getUser();
Order order = getOrders();


is easier to:

Debug
Profile
Maintain
Onboard new developers

than complex reactive chains.

✅ Enterprise Microservices

For most business applications:

E-commerce
Banking APIs
Insurance systems
ERP integrations
Internal enterprise services

Virtual Threads usually provide the best cost-to-benefit ratio.

When I Would Choose WebFlux
✅ Fully Reactive Architecture

If the stack already uses:

Spring WebFlux
Project Reactor
R2DBC
Reactive MongoDB
Reactive Kafka


then WebFlux is the natural choice.

✅ Very High Throughput Streaming

Examples:

Real-time analytics
Event streaming
SSE (Server-Sent Events)
WebSockets
Reactive pipelines

Reactive processing can offer more control over data flow and backpressure.

✅ Backpressure Requirements

WebFlux provides built-in support for:

Publisher
Subscriber
Backpressure
Reactive Streams


which is valuable when consumers are slower than producers.

Interview Comparison Table
Aspect	Virtual Threads	WebFluxLearning Curve	Easy	Steep
Programming Model	Blocking	Non-blocking
Debugging	Easy	Harder
JDBC Support	Excellent	Not ideal
R2DBC Support	Works	Native
Migration Effort	Low	High
Readability	High	Medium
Backpressure	No	Yes
Team Adoption	Easy	Requires Reactive Knowledge
Architect-Level Answer

For most enterprise microservices, I prefer Virtual Threads because they provide near-reactive scalability while preserving the familiar thread-per-request programming model. This allows teams to continue using Spring MVC, JPA, JDBC, and existing libraries without significant code changes. I choose WebFlux only when I need a fully reactive, non-blocking architecture with reactive drivers and advanced stream-processing requirements. In practice, Virtual Threads are often the simpler and more maintainable choice for typical business applications, while WebFlux is better suited for specialized high-throughput reactive systems.

One-Line Interview Takeaway

If I need scalability with minimal code changes, I choose Virtual Threads. If I need end-to-end non-blocking processing and reactive streams, I choose WebFlux.

---
Since you're preparing for Spring Boot + Virtual Threads + Microservices interviews, let's build a realistic Order-Service → User-Service example using Java 21 Virtual Threads instead of WebFlux.

This demonstrates exactly when Virtual Threads shine: lots of blocking I/O (DB + REST calls).

Architecture
                    Client
                       |
                       v

                API Request

                       |
                       v

                Order Service
           (Virtual Thread Enabled)

               |            |
               |            |
               v            v

         User Service    PostgreSQL
            REST            JDBC


User Service
pom.xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
</dependencies>

User DTO
package com.example.user.dto;

public record UserResponse(
        Long id,
        String name,
        String email) {
}

User Controller
@RestController
@RequestMapping("/users")
public class UserController {

    @GetMapping("/{id}")
    public UserResponse getUser(
            @PathVariable Long id)
            throws InterruptedException {

        // Simulate database latency
        Thread.sleep(2000);

        return new UserResponse(
                id,
                "Firoz Khan",
                "firoz@gmail.com"
        );
    }
}

Order Service
pom.xml
<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
    </dependency>

</dependencies>

Enable Virtual Threads
application.properties
spring.threads.virtual.enabled=true


Spring Boot 3.2+ automatically configures request handling with Virtual Threads.

Entity
@Entity
@Table(name = "orders")
public class Order {

    @Id
    private Long id;

    private Long userId;

    private String productName;

    private Double amount;

    // getters/setters
}

Repository
@Repository
public interface OrderRepository
        extends JpaRepository<Order, Long> {
}

User Client

Using blocking RestClient (Java 21 friendly).

@Configuration
public class RestClientConfig {

    @Bean
    RestClient restClient() {
        return RestClient.create();
    }

}

@Component
public class UserClient {

    private final RestClient restClient;

    public UserClient(RestClient restClient) {
        this.restClient = restClient;
    }

    public UserResponse getUser(Long id) {

        return restClient.get()
                .uri("http://localhost:8081/users/" + id)
                .retrieve()
                .body(UserResponse.class);
    }
}

Response DTO
public record UserResponse(
        Long id,
        String name,
        String email) {
}

public record OrderResponse(
        Long orderId,
        String productName,
        Double amount,
        String userName,
        String userEmail) {
}

Service Layer

Notice the code is completely synchronous.

@Service
public class OrderService {

    private final OrderRepository repository;
    private final UserClient userClient;

    public OrderService(
            OrderRepository repository,
            UserClient userClient) {

        this.repository = repository;
        this.userClient = userClient;
    }

    public OrderResponse getOrder(Long id) {

        Order order =
                repository.findById(id)
                          .orElseThrow();

        UserResponse user =
                userClient.getUser(order.getUserId());

        return new OrderResponse(
                order.getId(),
                order.getProductName(),
                order.getAmount(),
                user.name(),
                user.email()
        );
    }
}


Looks blocking.

But with Virtual Threads:

DB Call
 ↓
Virtual Thread Suspended

REST Call
 ↓
Virtual Thread Suspended

Carrier Thread Released
 ↓
Other Requests Served

Controller
@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(
            OrderService orderService) {

        this.orderService = orderService;
    }

    @GetMapping("/{id}")
    public OrderResponse getOrder(
            @PathVariable Long id) {

        return orderService.getOrder(id);
    }
}

Traditional Thread Model

Imagine:

5000 Requests


Each request:

DB Call -> Wait
REST Call -> Wait


Traditional Threads:

5000 Platform Threads
   ↓
Huge Memory Usage

Virtual Thread Model
5000 Requests
        ↓
5000 Virtual Threads
        ↓
Only Few Carrier Threads


During waiting:

Request 1 -> Waiting DB
Request 2 -> Waiting REST
Request 3 -> Waiting DB

Carrier Thread
        ↓
Free to Execute Others

Advanced Version: Parallel Remote Calls

Suppose Order Service needs:

User Service
Inventory Service
Payment Service

Virtual Thread Executor
@Service
public class OrderAggregatorService {

    private final UserClient userClient;
    private final InventoryClient inventoryClient;
    private final PaymentClient paymentClient;

    public AggregatedOrder getOrder(Long userId)
            throws Exception {

        try (var executor =
                Executors.newVirtualThreadPerTaskExecutor()) {

            Future<User> userFuture =
                    executor.submit(
                            () -> userClient.getUser(userId));

            Future<Inventory> inventoryFuture =
                    executor.submit(
                            inventoryClient::getInventory);

            Future<Payment> paymentFuture =
                    executor.submit(
                            paymentClient::getPayment);

            return new AggregatedOrder(
                    userFuture.get(),
                    inventoryFuture.get(),
                    paymentFuture.get()
            );
        }
    }
}

Equivalent CompletableFuture Version
CompletableFuture<User> user =
        supplyAsync(...);

CompletableFuture<Inventory> inventory =
        supplyAsync(...);

CompletableFuture<Payment> payment =
        supplyAsync(...);

CompletableFuture.allOf(
        user,
        inventory,
        payment
);


More complex.

Equivalent WebFlux Version
Mono.zip(
        userService.getUser(),
        inventoryService.getInventory(),
        paymentService.getPayment()
)
.map(...)


Requires:

Reactor API
Reactive mindset
Reactive debugging
Senior Architect Interview Answer

Question: Why choose Virtual Threads instead of WebFlux for this microservice?

Answer:

In a typical Spring Boot microservice, most latency comes from database calls, REST calls, Kafka interactions, and external service calls. These operations are I/O-bound. Virtual Threads allow us to keep the simple thread-per-request model and continue using Spring MVC, JPA, JDBC, and existing libraries while achieving very high concurrency. This significantly reduces migration effort and complexity compared to WebFlux. Unless the system requires end-to-end reactive streams, backpressure, or fully non-blocking drivers such as R2DBC, Virtual Threads are usually the simpler and more maintainable solution.

This is the exact type of end-to-end example frequently discussed in Java 21, Spring Boot 3.2+, Microservices, and Solution Architect interviews.
