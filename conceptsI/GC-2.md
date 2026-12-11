Java Garbage Collection – Complete Interview Preparation Guide

Java Garbage Collection (GC) is one of the most important topics for Java developer interviews, especially for developers working with Core Java, Spring Boot, microservices, and production applications.

Let's cover all five types of Garbage Collectors and the frequently asked interview questions with clear explanations and practical examples.

1. Types of Garbage Collectors in Java

A Garbage Collector automatically identifies and removes objects that are no longer reachable by an application.

1. Serial Garbage Collector

Best for small applications- Uses a single thread for garbage collection.
- Stops all application threads during GC (Stop-The-World).
- Simple and has low memory overhead.
- Not suitable for large applications with multiple CPU cores.

Enable it:

bash

-XX:+UseSerialGC

Interview explanation: Serial GC performs garbage collection using a single thread. It is suitable for small applications where memory usage is limited and GC overhead is not significant.

2. Parallel Garbage Collector

Best for throughput- Uses multiple threads for garbage collection.
- Performs garbage collection faster than Serial GC on multicore systems.
- Application threads are paused during collection.
- Focuses on maximizing application throughput.

Enable it:

bash

-XX:+UseParallelGC

Interview explanation: Parallel GC uses multiple threads to perform garbage collection, reducing collection time and maximizing application throughput. It is useful for applications where processing speed is more important than pause time.

3. G1 Garbage Collector (Garbage First)

Balanced performanceG1 GC divides the heap into multiple equally sized regions instead of using fixed contiguous Young and Old Generation spaces.

A deep dive into Java garbage collectors | Datadog

datadoghq.com (https://www.datadoghq.com/blog/understanding-java-gc/?utm_source=chatgpt.com)

Important concepts:

- Divides heap memory into multiple regions.
- Regions can belong to Eden, Survivor, Old, or Humongous allocations.
- Collects regions with the most garbage first.
- Supports predictable pause-time goals.
- Performs concurrent marking.

Enable it:

bash

-XX:+UseG1GC

Interview explanation: G1 GC divides heap memory into regions and prioritizes regions containing the most garbage. It aims to provide predictable pause times while maintaining good throughput.

4. Z Garbage Collector (ZGC)

Very low latency- Designed for very low pause times.
- Performs most expensive GC work concurrently with application threads.
- Supports large heaps.
- Uses colored pointers and load barriers in its implementation.
- Useful for latency-sensitive applications.

Enable it:

bash

-XX:+UseZGC

Interview explanation: ZGC is a low-latency garbage collector that performs most garbage collection work concurrently with application execution. It aims to keep pauses extremely short, even with large heaps.

5. Shenandoah Garbage Collector

Low pause times- Performs garbage collection concurrently.
- Supports concurrent object relocation.
- Reduces application pause times.
- Suitable for applications requiring consistent response times.

Enable it:

bash

-XX:+UseShenandoahGC

Interview explanation: Shenandoah is a low-pause garbage collector that performs marking, evacuation, and other GC operations concurrently with application threads wherever possible.

Comparison of Garbage Collectors

Feature | Serial | Parallel | G1 | ZGC | Shenandoah
Threads | Single | Multiple | Multiple | Multiple | Multiple
Main focus | Simplicity | Throughput | Balanced | Low latency | Low latency
STW pauses | Yes | Yes | Yes | Very short | Very short
Large heap | Less suitable | Suitable | Suitable | Suitable | Suitable
Concurrent work | No | Limited | Yes | Yes | Yes

Important interview point: G1 has been the default GC in modern HotSpot JVM configurations since Java 9. ZGC and Shenandoah are designed for low-latency workloads.

2. Frequently Asked Java GC Interview Questions

A. Basic Questions

1. What is Garbage Collection?

Garbage Collection is an automatic memory management process in Java that identifies objects that are no longer reachable and reclaims their memory.

Example:

java

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee();

        emp = null;
    }
}

Here, the Employee object becomes eligible for garbage collection if no other references point to it.

2. Why do we need Garbage Collection?

Garbage Collection helps to:

- Automatically reclaim unused memory.
- Reduce manual memory management.
- Prevent many memory-related programming errors.
- Improve application memory management.
- Reduce the risk of dangling references.

3. Difference between Stack and Heap Memory?

Stack | Heap
Stores method frames and local variables | Stores objects and arrays
Each thread has its own stack | Shared across threads
Automatically managed when methods execute and return | Managed by Garbage Collector
Usually faster allocation | Object allocation has different costs
StackOverflowError can occur | OutOfMemoryError can occur

Example:

java

public class Employee {
    int id = 101;

    public static void main(String[] args) {
        Employee emp = new Employee();
    }
}

- emp is a local reference variable in the method frame.
- The Employee object is allocated on the heap conceptually.
- Actual JVM optimizations can change physical allocation details.

4. Can we force Garbage Collection in Java?

No. We cannot guarantee garbage collection at a particular time.

We can request it using:

java

System.gc();

However, the JVM may ignore the request.

5. Difference between System.gc() and Automatic GC?

System.gc() | Automatic GC
Explicit request from application | Triggered by JVM
Not guaranteed | JVM manages collection
Can introduce unnecessary pauses | Generally follows JVM GC policies
Usually avoid in production code | Normal memory management

6. What makes an object eligible for GC?

An object becomes eligible for garbage collection when it is no longer reachable from any GC root.

Example:

java

Employee emp = new Employee();

emp = null;

If no other reachable reference points to the object, it becomes eligible for GC.

7. Difference between Memory Allocation and Deallocation?

- Allocation: Reserving memory for a newly created object.
- Deallocation: Reclaiming memory when an object is no longer needed.

Java automatically manages heap object reclamation through garbage collection.

8. What is a Memory Leak?

A memory leak occurs when an application unnecessarily retains references to objects that are no longer required.

Example:

java

import java.util.*;

public class MemoryLeak {
    static List<byte[]> list = new ArrayList<>();

    public static void main(String[] args) {
        while (true) {
            list.add(new byte[1024 * 1024]);
        }
    }
}

Here, objects remain reachable because the static list retains references to them.

As a result, memory consumption continuously increases.

9. What is OutOfMemoryError?

OutOfMemoryError occurs when the JVM cannot allocate memory required for an operation.

Common causes:

- Heap memory exhaustion.
- Memory leaks.
- Excessive object creation.
- Metaspace exhaustion.
- Native memory exhaustion.

Example:

java

List<int[]> list = new ArrayList<>();

while (true) {
    list.add(new int[1000000]);
}

10. What is StackOverflowError?

StackOverflowError occurs when a thread's stack exceeds its configured capacity.

A common cause is infinite recursion.

java

public class Demo {

    static void display() {
        display();
    }

    public static void main(String[] args) {
        display();
    }
}

Difference:

- OutOfMemoryError: JVM cannot allocate required memory.
- StackOverflowError: Thread stack space is exhausted.

B. Intermediate Questions

11. Explain Young Generation and Old Generation.

Traditionally, JVM heap memory is explained using two main generations.

Understanding the JVMMemoryPressure metric changes in Amazon OpenSearch Service | AWS Big Data Blog

aws.amazon.com (https://aws.amazon.com/blogs/big-data/understanding-the-jvmmemorypressure-metric-changes-in-amazon-opensearch-service/?utm_source=chatgpt.com)

Young Generation

Contains newly allocated objects.

It traditionally consists of:

- Eden Space
- Survivor Space 0 (S0)
- Survivor Space 1 (S1)

Old Generation

Contains objects that survive long enough to be promoted from the Young Generation.

Important: This traditional generation model applies directly to collectors such as Serial and Parallel GC. G1 implements generations using heap regions.

12. What are Minor GC, Major GC, and Full GC?

- Minor GC: Traditionally refers to garbage collection in the Young Generation.
- Major GC: Commonly used to describe collection of the Old Generation, although terminology varies between JVM implementations.
- Full GC: Generally involves collecting the entire heap, often including class metadata-related work.

Interview tip: Always explain which garbage collector you are discussing because these terms are not universally used with identical meanings.

13. Difference between Strong, Weak, Soft, and Phantom References?

Reference | Behavior
Strong | Object remains reachable while a strong reference exists
Soft | Can be cleared when memory demand requires it
Weak | Cleared when the object is found weakly reachable
Phantom | Used to track objects after they become phantom reachable

Example:

java

Employee emp = new Employee();

WeakReference<Employee> weak =
    new WeakReference<>(emp);

emp = null;

The object may become eligible for collection because only a weak reference remains.

14. What is Stop-The-World (STW)?

Stop-The-World is a JVM operation during which application threads are paused so that the JVM can safely perform certain operations.

For example:

- Object graph processing.
- GC root scanning.
- Some garbage collection phases.

Not every GC operation requires a full application pause. Modern collectors perform substantial work concurrently.

15. What is Object Promotion?

Object promotion means moving an object from Young Generation to Old Generation after it survives enough garbage collection cycles or meets the collector's promotion criteria.

Example:

An object survives multiple young collections and is eventually promoted to the Old Generation.

16. What is the role of Survivor Spaces?

Survivor spaces temporarily store objects that survive Young Generation garbage collection.

They help distinguish short-lived objects from objects that survive longer.

Typically, the two spaces are called S0 and S1.

17. What is Object Finalization, and why is it discouraged?

Finalization is an old Java mechanism involving the finalize() method, which could be called before an object was reclaimed.

Example:

java

@Override
protected void finalize() throws Throwable {
    System.out.println("Object finalized");
}

Why is it discouraged?

- Execution timing is unpredictable.
- It can affect performance.
- It can introduce security and correctness problems.
- It is deprecated for removal.

Use try-with-resources and AutoCloseable for resource management instead.

18. Difference between Memory Leak and Memory Fragmentation?

Memory Leak | Memory Fragmentation
Unnecessary references retain objects | Free memory becomes divided into smaller regions
Memory cannot be reclaimed while objects remain reachable | Allocation can become difficult despite available free memory
Often caused by static collections or caches | Related to allocation and reclamation patterns
Can cause OutOfMemoryError | Can cause allocation inefficiencies

19. What is a GC Root?

GC Roots are starting points used by the JVM to determine which objects are reachable.

Examples include:

- References in active thread stacks.
- Static references.
- Active thread objects.
- JNI references.
- Certain JVM internal references.

20. How does JVM identify unreachable objects?

The JVM uses reachability analysis.

Process:

1. JVM identifies GC Roots.
2. It traverses references from those roots.
3. Reachable objects are marked as live.
4. Objects that are not reachable can be reclaimed.

Identifying Performance Bottlenecks | Mastering High Performance with Kotlin

subscription.packtpub.com (https://subscription.packtpub.com/book/programming/9781788996648/1/ch01lvl1sec02/reasons-for-performance-issues?utm_source=chatgpt.com)

C. Advanced Questions

21. Explain G1 Garbage Collector Architecture.

G1 divides heap memory into multiple regions.

Its major concepts include:

- Eden regions.
- Survivor regions.
- Old regions.
- Humongous regions.
- Remembered Sets.
- Concurrent marking.
- Mixed collections.

How G1 works:

1. Objects are allocated in Eden regions.
2. Young GC collects Eden and Survivor regions.
3. Live objects are copied to other regions.
4. Concurrent marking identifies live objects across the heap.
5. Mixed GC collects selected Young and Old regions.
6. G1 prioritizes regions with more reclaimable garbage while considering its pause-time target.

22. How does ZGC reduce pause times?

ZGC reduces pause times through:

- Concurrent marking.
- Concurrent relocation.
- Colored pointers.
- Load barriers.
- Efficient object-reference handling.

Most expensive GC work happens concurrently with application threads.

Only limited operations require Stop-The-World pauses.

23. What is Concurrent Garbage Collection?

Concurrent GC means garbage collection activities happen while application threads are still running.

Benefits:

- Reduces application pause time.
- Improves responsiveness.
- Useful for latency-sensitive applications.

Examples:

- G1
- ZGC
- Shenandoah

24. What is GC Tuning?

GC tuning means adjusting JVM garbage collection settings to improve application performance.

Common JVM parameters:

bash

-Xms2g
-Xmx4g
-XX:+UseG1GC
-XX:MaxGCPauseMillis=200
-Xlog:gc*

Explanation:

- -Xms: Initial heap size.
- -Xmx: Maximum heap size.
- UseG1GC: Enables G1 GC.
- MaxGCPauseMillis: Sets a target for maximum pause time, not a guarantee.
- Xlog:gc*: Enables detailed GC logging.

25. What is Allocation Pressure?

Allocation pressure occurs when an application creates objects faster than the JVM can reclaim memory.

For example:

java

while (true) {
    String data = new String("Java");
}

Potential effects:

- Frequent Young GC.
- Increased CPU usage.
- More GC activity.
- Increased latency.

26. How do you investigate frequent Full GC?

This is an important production interview question.

Step 1: Enable GC logging

bash

-Xlog:gc*:file=gc.log:time,uptime,level,tags

Step 2: Analyze GC logs

Look for:

- Frequent Full GC events.
- Old Generation occupancy.
- Heap usage before and after GC.
- GC duration.
- Allocation patterns.

Step 3: Generate a heap dump

bash

jcmd <pid> GC.heap_dump heapdump.hprof

Step 4: Analyze the heap dump

Tools:

- Eclipse MAT.
- VisualVM.
- JProfiler.
- YourKit.

Step 5: Identify root causes

Common reasons:

- Memory leaks.
- Excessive object retention.
- Large collections.
- Unbounded caches.
- Insufficient heap sizing.

27. Difference between Throughput and Latency in GC?

Throughput | Latency
Amount of application work completed over time | Time taken to respond to an operation
Focuses on overall processing capacity | Focuses on responsiveness
Parallel GC is often a good choice | ZGC and Shenandoah are designed for low latency
Longer pauses may be acceptable | Long pauses are undesirable

Example:

- Banking batch processing may prioritize throughput.
- Real-time trading applications may prioritize latency.

28. How can Excessive Object Creation Impact Application Performance?

Excessive object creation can cause:

- Increased memory allocation.
- Frequent Young GC.
- Higher CPU utilization.
- Increased GC overhead.
- Application latency.

Possible solutions:

- Avoid unnecessary object creation.
- Reuse expensive resources where appropriate.
- Optimize collections.
- Avoid unnecessary temporary objects.
- Use profiling tools to identify allocation hotspots.

Do not introduce object pooling indiscriminately; modern JVM allocation can be very efficient.

29. How do you troubleshoot OutOfMemoryError in Production?

A practical troubleshooting approach:

Step 1: Capture heap dump automatically

bash

-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/logs/heapdump.hprof

Step 2: Analyze heap dump

Use Eclipse MAT to inspect:

- Dominator Tree.
- Largest objects.
- Retained heap.
- Path to GC Roots.

Step 3: Check GC logs

Identify:

- Heap usage.
- Full GC frequency.
- Memory after GC.
- Allocation rate.

Step 4: Identify the problem

Common causes:

- Memory leak.
- Large static collections.
- Unbounded cache.
- Large file processing.
- Excessive concurrent requests.

Step 5: Fix and validate

- Fix object retention.
- Introduce cache eviction.
- Optimize data processing.
- Adjust heap sizing if justified.
- Monitor memory after deployment.

30. How do you identify objects preventing Garbage Collection?

Use heap dump analysis.

Tools:

1. Eclipse Memory Analyzer (MAT).
2. VisualVM.
3. JProfiler.
4. YourKit.

In Eclipse MAT:

- Open the heap dump.
- Navigate to Dominator Tree.
- Identify objects retaining large amounts of memory.
- Check Path to GC Roots.
- Find the references preventing collection.
- Fix unnecessary references.

Example:

java

public class Cache {

    static Map<Integer, Employee> cache =
        new HashMap<>();

}

If this cache continuously stores Employee objects without removing unused entries, those objects remain reachable and cannot be garbage collected.

3. Important JVM Commands for Interviews

Command | Purpose
jps | List running Java processes
jstat -gc <pid> | Monitor GC statistics
jcmd <pid> GC.heap_info | Display heap information
jcmd <pid> GC.heap_dump file.hprof | Generate heap dump
jstack <pid> | Generate thread dump
jmap -heap <pid> | Display heap information
jconsole | Monitor JVM performance

4. Most Important Interview Scenarios

These are practical questions frequently asked in Java developer interviews.

Scenario | Expected answer
Application has frequent Full GC | Analyze GC logs and heap dump
Heap usage continuously increases | Investigate memory leaks
API response becomes slow during GC | Analyze GC pause times
High CPU usage due to GC | Investigate allocation rate and GC frequency
Objects are not getting collected | Analyze Path to GC Roots
Application throws StackOverflowError | Check recursive calls and thread stack
Application throws OutOfMemoryError | Identify which memory area is exhausted

5. Quick Revision – Must Remember

Five Garbage Collectors

- Serial GC → Single-threaded collection.
- Parallel GC → High throughput.
- G1 GC → Balanced throughput and pause times.
- ZGC → Extremely low latency.
- Shenandoah GC → Low-pause concurrent collection.

Five Important Concepts

- GC Roots → Starting points for reachability analysis.
- STW → Application threads are paused.
- Promotion → Moving surviving objects to Old Generation.
- Memory Leak → Unnecessary object retention.
- Full GC → Broad heap collection.

Five Important Tools

- GC Logs → Garbage collection analysis.
- Eclipse MAT → Heap dump analysis.
- VisualVM → JVM monitoring.
- JConsole → JVM monitoring.
- JFR → Java Flight Recorder profiling.

6. Test Your Java GC Interview Knowledge

Try these five questions without looking at the answers.

Java GC mini assessment

0/5 answered

1. Which Garbage Collector primarily focuses on high throughput?

Serial GC

Parallel GC

ZGC

Shenandoah

2. When does an object become eligible for GC?

When its method finishes

When it is no longer reachable

When it is declared null

Immediately after creation

3. Which tool is commonly used to analyze heap dumps?

JMeter

Eclipse MAT

Maven

Git

4. Which GC is designed for very low latency?

Serial GC

Parallel GC

ZGC

None

5. What is a common cause of OutOfMemoryError?

Memory leak

Syntax error

Compilation warning

Method overloading

 Submit answers

My recommendation: For Java interviews, give extra attention to G1 GC architecture, GC Roots, memory leaks, Full GC troubleshooting, heap dump analysis, and OutOfMemoryError scenarios. These topics help demonstrate real-world production debugging skills rather than just theoretical knowledge.
