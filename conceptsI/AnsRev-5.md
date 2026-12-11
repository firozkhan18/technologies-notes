Java Multithreading: Deadlock, Race Condition, Starvation, Fairness and Other Important Concepts

These are some of the most important concepts in Java multithreading, especially for interviews and real-world backend development.

Let's understand them from scratch with:

- Real-world scenarios.
- Java code examples.
- How problems occur internally.
- How to prevent them.
- Differences between similar concepts.
- Interview questions and practical examples.

1. First understand the basics

Before understanding deadlock, race conditions, and starvation, understand what happens when multiple threads execute simultaneously.

Imagine you have a Java application with three threads:

- Thread-1 processes an order.
- Thread-2 updates the account balance.
- Thread-3 generates a report.

All three threads may access shared resources.

Multiple threads accessing shared resources

Shared Resource

Bank Account Balance = ₹10,000

Thread-1

Withdraw ₹2,000

Thread-2

Deposit ₹3,000

Thread-3

Read balance

If multiple threads access and modify shared data without proper coordination, concurrency problems can occur.

There are two important concepts here:

- Concurrency: Multiple tasks make progress during overlapping periods.
- Parallelism: Multiple tasks execute at exactly the same time on different CPU cores.

Let's explore the problems.

2. Race Condition

Very importantWhat is a race condition?

A race condition occurs when multiple threads access shared data concurrently, and the final result depends on the unpredictable order of execution.

Real-world scenario: Bank account

Suppose your bank account has ₹10,000.

Two threads want to withdraw ₹2,000 simultaneously.

Expected balance:

₹10,000 - ₹2,000 - ₹2,000 = ₹6,000

But let's see what can happen.

How the race condition occurs

Suppose the code is:

java

class BankAccount {

    int balance = 10000;

    void withdraw(int amount) {
        balance = balance - amount;
    }
}

Two threads execute withdraw(2000).

The subtraction operation is not atomic. Internally, it involves reading, calculating, and writing.

Step | Thread-1 | Thread-2
1 | Reads 10000 |
2 |  | Reads 10000
3 | Calculates 8000 |
4 |  | Calculates 8000
5 | Writes 8000 |
6 |  | Writes 8000

Final result

Expected balance

₹6,000

Actual balance in this execution

₹8,000

Race conditionOne withdrawal was effectively lost.

How to solve it?

Use synchronized.

java

class BankAccount {

    int balance = 10000;

    synchronized void withdraw(int amount) {
        balance = balance - amount;
    }
}

Now only one thread at a time can execute this synchronized method on the same account object.

Another solution is Lock:

java

import java.util.concurrent.locks.ReentrantLock;

class BankAccount {

    int balance = 10000;

    private final ReentrantLock lock =
            new ReentrantLock();

    void withdraw(int amount) {

        lock.lock();

        try {
            balance = balance - amount;
        } finally {
            lock.unlock();
        }
    }
}

Important: synchronized and Lock protect the critical section, provided all relevant accesses use the same synchronization mechanism.

What is a critical section?

A critical section is the part of code where shared resources are accessed or modified and must be protected from conflicting concurrent operations.

Examples:

- Updating bank balance.
- Updating inventory quantity.
- Updating a shared counter.
- Modifying shared collections.

3. Deadlock

Very importantWhat is deadlock?

Deadlock occurs when two or more threads are blocked forever because each thread is waiting for a resource held by another thread.

Real-world scenario: Two people and two keys

Imagine:

- Person A has Key-1 and needs Key-2.
- Person B has Key-2 and needs Key-1.

Neither person wants to release their existing key.

Both wait forever.

The same thing happens with Java threads.

Java scenario

Suppose we have two resources:

- Resource A
- Resource B

Thread-1 locks Resource A and wants Resource B.

Thread-2 locks Resource B and wants Resource A.

Deadlock visualization

Thread-1

Owns Resource A

Waiting for B

Thread-2

Owns Resource B

Waiting for A

Circular waiting

Both threads are stuck

Java code demonstrating deadlock

java

public class DeadlockExample {

    static final Object A = new Object();
    static final Object B = new Object();

    public static void main(String[] args) {

        Thread t1 = new Thread(() -> {

            synchronized (A) {

                System.out.println("Thread 1 locked A");

                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }

                synchronized (B) {
                    System.out.println("Thread 1 locked B");
                }
            }
        });

        Thread t2 = new Thread(() -> {

            synchronized (B) {

                System.out.println("Thread 2 locked B");

                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                    return;
                }

                synchronized (A) {
                    System.out.println("Thread 2 locked A");
                }
            }
        });

        t1.start();
        t2.start();
    }
}

Here, both threads may acquire their first lock and then wait for the second lock.

Thread.sleep(100) makes the problematic interleaving more likely, but does not guarantee deadlock in every execution.

Four necessary conditions for deadlock

Remember these four conditions. They are extremely important for interviews.

Condition | Meaning
Mutual Exclusion | A resource can be held by only one thread at a time.
Hold and Wait | A thread holds one resource while waiting for another.
No Preemption | A resource cannot simply be forcibly taken away.
Circular Wait | Threads form a circular chain of resource dependencies.

All four conditions must exist for this classical resource deadlock.

How to prevent deadlock?

Solution 1: Maintain a consistent lock ordering.

Always acquire locks in the same order.

java

synchronized (A) {
    synchronized (B) {
        // Critical section
    }
}

Both threads must acquire A first and B second.

Solution 2: Use tryLock()

java

import java.util.concurrent.locks.*;

class Example {

    Lock lockA = new ReentrantLock();
    Lock lockB = new ReentrantLock();

    void execute() {

        boolean gotA = false;
        boolean gotB = false;

        try {
            gotA = lockA.tryLock();

            if (!gotA) return;

            gotB = lockB.tryLock();

            if (!gotB) return;

            // Perform operation

        } finally {

            if (gotB) lockB.unlock();
            if (gotA) lockA.unlock();
        }
    }
}

If the second lock cannot be acquired, the first one is released.

Solution 3: Avoid unnecessary nested locks.

Solution 4: Keep synchronized blocks small.

4. Starvation

ImportantWhat is starvation?

Starvation occurs when a thread waits for a very long time, potentially forever, because other threads continuously get access to the resources or CPU time that it needs.

Unlike deadlock, the entire application may still be running normally.

Real-world scenario: Restaurant

Imagine a restaurant has one VIP counter.

- Customer A is waiting in the normal queue.
- VIP customers keep arriving.
- Every VIP customer gets served before Customer A.
- Customer A never gets an opportunity.

This is starvation.

Java scenario

Suppose a thread needs a lock to update a shared resource.

But another thread repeatedly acquires that lock and gets scheduled frequently.

The waiting thread may not get a chance to acquire the lock.

java

class SharedResource {

    synchronized void access() {

        System.out.println(
            Thread.currentThread().getName()
            + " accessing resource"
        );

    }
}

Java's intrinsic synchronized monitor does not guarantee FIFO lock acquisition.

Therefore, a thread waiting for the monitor is not guaranteed to acquire it before other threads.

Another real-world example: Thread priority

Java supports thread priorities:

java

Thread t1 = new Thread(() -> {
    while (true) {
        // CPU-intensive task
    }
});

Thread t2 = new Thread(() -> {
    System.out.println("Important task");
});

t1.setPriority(Thread.MAX_PRIORITY);
t2.setPriority(Thread.MIN_PRIORITY);

Higher-priority threads may receive preferential scheduling depending on the JVM and operating system.

However, Java does not guarantee that a higher-priority thread will always execute first. This example illustrates a potential scheduling concern, not guaranteed starvation.

How to prevent starvation?

- Use fair locks when appropriate.
- Avoid unnecessarily long synchronized blocks.
- Avoid depending heavily on thread priorities.
- Ensure tasks are scheduled using suitable executor policies.
- Use timeouts where appropriate.

5. Fairness in Java

Interview favoriteWhat is fairness?

Fairness means threads get access to a shared resource according to a fair ordering policy, typically based on how long they have been waiting.

For example:

Three threads want the same lock.

- Thread-1 arrives first.
- Thread-2 arrives second.
- Thread-3 arrives third.

A fair lock generally gives the lock to the longest-waiting eligible thread.

Fair lock execution

Thread-1

First

Gets lock first

Thread-2

Second

Gets lock after Thread-1

Thread-3

Third

Gets lock after Thread-2

How to implement fairness in Java?

Java provides ReentrantLock.

By default, it is non-fair.

java

Lock lock = new ReentrantLock();

For a fair lock:

java

Lock lock = new ReentrantLock(true);

Here:

- true means fair locking policy.
- false means non-fair locking policy.

Complete example

java

import java.util.concurrent.locks.ReentrantLock;

class SharedResource {

    private final ReentrantLock lock =
            new ReentrantLock(true);

    void access() {

        lock.lock();

        try {
            System.out.println(
                Thread.currentThread().getName()
                + " acquired lock"
            );

        } finally {
            lock.unlock();
        }
    }
}

public class FairLockExample {

    public static void main(String[] args) {

        SharedResource resource = new SharedResource();

        for (int i = 1; i <= 3; i++) {

            Thread t = new Thread(
                resource::access,
                "Thread-" + i
            );

            t.start();
        }
    }
}

The output order is not guaranteed to be Thread-1, Thread-2, Thread-3 because thread scheduling and lock-request timing are not deterministic.

A fair lock generally favors the longest-waiting thread among competing queued threads, but it does not guarantee overall application-level fairness or prevent every possible form of starvation.

Fair lock vs Non-fair lock

Fair lock | Non-fair lock
Favors longest-waiting threads | Allows barging
Reduces starvation risk | May cause starvation
Can have lower throughput | Often has better throughput
More predictable lock acquisition | Less predictable lock acquisition
new ReentrantLock(true) | new ReentrantLock()

Real-world decision:

- Banking transaction processing: Fairness may be useful when waiting-time predictability matters.
- High-throughput applications: Non-fair locks may be preferable.
- Always measure performance before choosing.

6. Livelock

What is livelock?

Livelock occurs when two or more threads continuously react to each other, changing their states, but neither makes meaningful progress.

In deadlock, threads are blocked.

In livelock, threads are active but not progressing.

Real-world scenario: Two people in a corridor

Imagine two people walking toward each other.

- Person A moves left.
- Person B also moves left.
- Both move right.
- Both move left again.

They keep reacting to each other but cannot pass.

Conservative Plate Margin – Geography - Mammoth Memory Geography

mammothmemory.net (https://mammothmemory.net/geography/geography-vocabulary/tectonic-hazards/conservative-plate-margin.html?utm_source=chatgpt.com)

Java scenario

Consider two threads trying to acquire two locks. When a thread cannot acquire both, it releases the first lock and retries.

If both threads repeatedly do this in sync, they may continuously retry without completing their work.

Simplified pseudocode:

java

while (true) {

    if (lockA.tryLock()) {

        try {

            if (lockB.tryLock()) {
                try {
                    // Work completed
                    break;
                } finally {
                    lockB.unlock();
                }
            }

        } finally {
            lockA.unlock();
        }
    }

    // Retry immediately
}

If both threads repeatedly retry in coordination, livelock can occur.

How to prevent livelock?

- Introduce randomized backoff.
- Use a consistent lock acquisition order.
- Avoid synchronized retry behavior.
- Limit the number of retries.
- Introduce a timeout.

7. Busy Waiting

What is busy waiting?

Busy waiting happens when a thread continuously checks a condition instead of sleeping or waiting efficiently.

Example

java

while (!isDataAvailable) {
    // Keep checking
}

The thread keeps consuming CPU resources even though no work is available.

Better approach

Use wait() and notifyAll() with proper synchronization:

java

class SharedData {

    private boolean available = false;

    synchronized void waitForData()
            throws InterruptedException {

        while (!available) {
            wait();
        }

        System.out.println("Data available");
    }

    synchronized void produceData() {

        available = true;
        notifyAll();
    }
}

Important:

- wait() releases the object's monitor while waiting.
- notifyAll() wakes waiting threads, which must reacquire the monitor.
- Always check the condition in a while loop because spurious wakeups are possible.

8. Important Java Thread States

Java provides six official thread states through Thread.State.

State | Meaning
NEW | Thread created but not started
RUNNABLE | Ready to run or running
BLOCKED | Waiting to acquire a monitor lock
WAITING | Waiting indefinitely for another thread's action
TIMED_WAITING | Waiting for a specified time
TERMINATED | Execution completed

Example

java

Thread t = new Thread(() -> {

    try {
        Thread.sleep(2000);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }

});

System.out.println(t.getState()); // NEW

t.start();

System.out.println(t.getState());

Remember:

- sleep() causes TIMED_WAITING.
- wait() without timeout causes WAITING.
- Waiting to enter a synchronized block causes BLOCKED.
- Java's RUNNABLE state includes both ready-to-run and actually running threads.

9. Thread Safety

What is thread safety?

A class or piece of code is thread-safe when it behaves correctly even when multiple threads access it concurrently.

Consider:

java

class Counter {

    int count = 0;

    void increment() {
        count++;
    }
}

If 100 threads each increment the counter 1,000 times, the expected result is:

100 \times 1000 = 100000

But the actual result may be less because count++ is not atomic.

Solution 1: synchronized

java

class Counter {

    int count = 0;

    synchronized void increment() {
        count++;
    }
}

Solution 2: AtomicInteger

java

import java.util.concurrent.atomic.AtomicInteger;

class Counter {

    AtomicInteger count = new AtomicInteger(0);

    void increment() {
        count.incrementAndGet();
    }
}

AtomicInteger provides atomic operations without requiring you to synchronize the entire method.

When to use what?

Requirement | Recommended solution
Multiple operations must execute together | synchronized / Lock
Simple counter increment | AtomicInteger
Multiple threads reading immutable data | Immutable objects
Concurrent key-value storage | ConcurrentHashMap
Concurrent queue | BlockingQueue / ConcurrentLinkedQueue

10. Volatile Keyword

What is volatile?

volatile ensures visibility of changes to a variable across threads.

It does not make compound operations atomic.

Real-world scenario

Imagine:

- Thread-1 checks whether an application should continue running.
- Thread-2 stops the application.

java

class Worker {

    boolean running = true;

    void work() {

        while (running) {
            // Do work
        }
    }

    void stop() {
        running = false;
    }
}

There is a possibility that Thread-1 does not observe Thread-2's update promptly because there is no proper visibility guarantee.

Solution

java

class Worker {

    volatile boolean running = true;

    void work() {

        while (running) {
            // Do work
        }
    }

    void stop() {
        running = false;
    }
}

Now, writes to running happen-before subsequent reads of that variable by another thread.

Important interview question:

Does volatile make count++ thread-safe?

No.

java

volatile int count = 0;

void increment() {
    count++;
}

This is still not thread-safe because increment involves read, modify, and write.

Use AtomicInteger or synchronization instead.

11. Atomicity, Visibility and Ordering

These are three fundamental properties of concurrent programming.

A. Atomicity

An operation is atomic when it happens as one indivisible operation.

Example:

java

count++;

This is not atomic for a normal integer.

Solution: AtomicInteger.incrementAndGet().

B. Visibility

Visibility means one thread can observe changes made by another thread.

Example:

java

volatile boolean flag = false;

A write to the volatile variable is visible to subsequent reads of that variable.

C. Ordering

Ordering concerns the order in which operations become observable to other threads.

The Java Memory Model provides guarantees through happens-before relationships.

For example:

- Unlocking a monitor happens-before another thread subsequently locks that same monitor.
- Writing a volatile variable happens-before a subsequent read of that variable.
- Calling Thread.start() happens-before actions in the started thread.
- Actions in a thread happen-before another thread successfully returns from join() on it.

These guarantees help prevent unexpected behavior caused by compiler, JVM, and CPU optimizations.

12. Producer-Consumer Problem

This is one of the most common multithreading interview problems.

What is the producer-consumer problem?

Imagine an e-commerce application.

- Producer threads receive orders.
- Consumer threads process orders.
- Orders are stored in a shared queue.

The producer should not add items when the queue is full.

The consumer should not remove items when the queue is empty.

Producer

Creates orders

Shared BlockingQueue

Order 1

Order 2

Order 3

Consumer

Processes orders

Java implementation using BlockingQueue

java

import java.util.concurrent.*;

public class ProducerConsumer {

    public static void main(String[] args) {

        BlockingQueue<Integer> queue =
                new ArrayBlockingQueue<>(5);

        // Producer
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

        // Consumer
        Thread consumer = new Thread(() -> {

            try {
                for (int i = 1; i <= 10; i++) {

                    int value = queue.take();

                    System.out.println(
                        "Consumed: " + value
                    );
                }

            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
    }
}

Why use BlockingQueue?

- put() waits if the queue is full.
- take() waits if the queue is empty.
- It handles the synchronization internally.
- You don't need to manually implement wait() and notify().

13. Thread Interruption

Java threads can be requested to stop or cancel their work using interruption.

Important: interrupt() does not forcibly kill a thread.

Example:

java

class Worker implements Runnable {

    @Override
    public void run() {

        while (!Thread.currentThread().isInterrupted()) {

            System.out.println("Working...");

            try {
                Thread.sleep(1000);
            } catch (InterruptedException e) {

                Thread.currentThread().interrupt();
                break;
            }
        }

        System.out.println("Worker stopped");
    }
}

Main method:

java

public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        Thread worker = new Thread(new Worker());

        worker.start();

        Thread.sleep(3000);

        worker.interrupt();
    }
}

Here:

1. Worker starts executing.
2. Main thread requests interruption.
3. If worker is sleeping, sleep() throws InterruptedException.
4. Worker restores the interrupt status and exits.

This is called cooperative cancellation.

14. Thread Pool and ExecutorService

In real-world Java applications, creating a new thread for every task is generally not recommended.

Why?

- Thread creation has overhead.
- Too many threads consume memory.
- Too many threads can cause excessive context switching.
- Managing thread lifecycle manually is difficult.

Instead, use a thread pool.

java

import java.util.concurrent.*;

public class ThreadPoolExample {

    public static void main(String[] args) {

        ExecutorService executor =
                Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 10; i++) {

            int taskId = i;

            executor.submit(() -> {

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

Here:

- Only three worker threads are created.
- Ten tasks are submitted.
- Tasks are executed by available workers.
- The executor manages thread reuse.

For production systems, a configured ThreadPoolExecutor is often preferable because you can explicitly control queue capacity, maximum threads, and rejection policy.

15. Difference Between Deadlock, Starvation, Livelock and Race Condition

This is one of the most important interview comparison questions.

Concept | What happens? | Thread status
Deadlock | Threads wait for each other's locks | Blocked
Starvation | A thread never gets sufficient access to resources | Often runnable or waiting
Livelock | Threads keep responding but make no progress | Active
Race Condition | Result depends on execution timing | Executing concurrently
Busy Waiting | Thread repeatedly checks a condition | Runnable

Understand with real-world examples

DeadlockTwo people holding keys and waiting for each other's keys.

Nobody can proceed.

StarvationOne customer always gets ignored because VIP customers keep arriving.

Other customers continue getting served.

LivelockTwo people repeatedly move in the same direction to avoid each other.

Both are active, but nobody progresses.

Race ConditionTwo people update the same bank balance simultaneously.

The final result depends on execution order.

16. Other Important Java Concurrency Concepts

These are also worth knowing.

Concept | Explanation
synchronized | Provides mutual exclusion and memory visibility
ReentrantLock | Explicit lock with additional capabilities
Semaphore | Controls how many threads can access a resource simultaneously
CountDownLatch | Allows threads to wait until a count reaches zero
CyclicBarrier | Allows threads to wait until all participants reach a barrier
AtomicInteger | Supports atomic integer operations
ConcurrentHashMap | Thread-safe concurrent map
ThreadLocal | Provides a separate variable instance per thread
wait() | Releases monitor and waits
notify() | Wakes one thread waiting on the same monitor
notifyAll() | Wakes all threads waiting on the same monitor

Semaphore example

Suppose your application has only three database connections available for a particular operation.

You want a maximum of three threads to access that resource simultaneously.

java

import java.util.concurrent.Semaphore;

class Database {

    private final Semaphore semaphore =
            new Semaphore(3);

    void connect() {

        try {
            semaphore.acquire();

            System.out.println(
                Thread.currentThread().getName()
                + " accessing database"
            );

            Thread.sleep(2000);

        } catch (InterruptedException e) {

            Thread.currentThread().interrupt();

        } finally {

            semaphore.release();
        }
    }
}

Here, a maximum of three threads can acquire permits simultaneously.

Note: In production code, release the permit only if it was successfully acquired. The simplified example above should be adjusted for that if interruption can occur during acquisition.

17. How to identify these problems in real projects?

Imagine you're working on a Spring Boot e-commerce application.

You have the following situations:

Scenario | Problem
Two users purchase the last product simultaneously | Race condition
Thread-1 locks Order and waits for Payment; Thread-2 locks Payment and waits for Order | Deadlock
One request thread continuously waits while others get the resource | Starvation
Two threads repeatedly release and retry locks | Livelock
Threads continuously check whether an order is available | Busy waiting
Multiple requests update a shared counter incorrectly | Race condition
Too many requests create excessive threads | Thread resource exhaustion

How to debug deadlock?

Java provides a very useful command:

bash

jstack <pid>

It generates a thread dump.

You can look for:

text

Found one Java-level deadlock:

You can also use:

- Java Flight Recorder (JFR).
- VisualVM.
- Java Mission Control.
- Thread dumps from your JVM.

For example, a thread dump may show:

text

"Thread-1":
    waiting to lock monitor
    held by "Thread-2"

"Thread-2":
    waiting to lock monitor
    held by "Thread-1"

This indicates a circular lock dependency.

18. Interview Questions: Test Your Understanding

Try answering these without looking at the explanations.

Java concurrency quiz

0/7 answered

1. Two threads increment the same integer variable. Sometimes the final result is incorrect. What is this?

Deadlock

Race condition

Starvation

Livelock

2. Two threads hold different locks and wait forever for each other's locks. What is this?

Starvation

Busy waiting

Deadlock

Race condition

3. A thread continuously waits because other threads repeatedly acquire the required lock. What is this?

Starvation

Livelock

Deadlock

Visibility

4. Which lock supports a fairness parameter in its constructor?

synchronized

ReentrantLock

AtomicInteger

ThreadLocal

5. Does volatile make count++ atomic?

Yes

No

Only on multiple cores

Only with synchronized

6. Which Java utility is suitable for producer-consumer communication?

StringBuilder

BlockingQueue

HashMap

ThreadLocal

7. Two threads are active and continuously retrying, but neither completes. What is this?

Deadlock

Starvation

Livelock

Race condition

 Submit answers

19. Final Revision Cheat Sheet

Remember these definitions for interviews:

Term | One-line definition
Race Condition | Output depends on thread execution timing.
Deadlock | Threads wait forever for resources held by each other.
Starvation | A thread cannot get sufficient CPU or resource access.
Fairness | Gives waiting threads a more equitable acquisition opportunity.
Livelock | Threads remain active but fail to make progress.
Thread Safety | Code works correctly under concurrent access.
Atomicity | An operation happens indivisibly.
Visibility | Changes made by one thread become observable to another.
Busy Waiting | Continuously checking a condition while consuming CPU.
Synchronization | Coordinates thread access to shared resources.

My recommended learning order

For mastering Java multithreading, follow this order:

1. Thread lifecycle and thread creation.
2. Race condition and critical section.
3. synchronized method vs synchronized block.
4. Object lock vs class lock.
5. wait(), notify() and notifyAll().
6. Deadlock and its prevention.
7. Starvation, fairness and livelock.
8. volatile and Java Memory Model.
9. Atomic classes and CAS.
10. ReentrantLock, Semaphore, CountDownLatch.
11. ExecutorService and thread pools.
12. CompletableFuture and asynchronous programming.

One important interview tip: Don't just memorize definitions. Be able to explain what happens when two threads execute the same code, show the incorrect output, and then fix the problem using Java synchronization mechanisms. That's what distinguishes theoretical knowledge from practical multithreading knowledge.
