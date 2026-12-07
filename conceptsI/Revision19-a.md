# Java Queue Framework – Complete Guide

The Java Queue Framework is part of the Java Collections Framework. It is designed to store and process elements, generally following FIFO (First-In, First-Out) order.

Queues are widely used in:

- Task scheduling
- Operating system process management
- Multithreading
- Producer-consumer applications
- Background job processing
- Message processing
- Breadth-First Search (BFS)
- Event-driven systems

Let's understand every important Queue implementation, its internal working, methods, use cases, and differences.

# 1. Queue – FIFO Fundamentals and Methods

`Queue` is an interface in `java.util`.

It generally follows FIFO:

- First element inserted is the first element removed.
- Elements are inserted at the rear.
- Elements are removed from the front.

Complete DSA Series Part 8: Queue - Wasil Zafar

[wasilzafar.com](<https://www.wasilzafar.com/pages/series/data-structures/dsa-queue-implementations.html?utm_source=chatgpt.com>)

### Important Queue methods

| Method | Description |
| --- | --- |
| `add(e)` | Inserts an element; throws exception if insertion fails |
| `offer(e)` | Inserts an element; returns false if insertion fails |
| `remove()` | Removes and returns head; throws exception if empty |
| `poll()` | Removes and returns head; returns null if empty |
| `element()` | Retrieves head; throws exception if empty |
| `peek()` | Retrieves head; returns null if empty |

### Example

java

```java
import java.util.*;

public class QueueExample {
    public static void main(String[] args) {

        Queue<Integer> queue = new LinkedList<>();

        queue.offer(10);
        queue.offer(20);
        queue.offer(30);

        System.out.println(queue);       // [10, 20, 30]

        System.out.println(queue.peek()); // 10

        System.out.println(queue.poll()); // 10

        System.out.println(queue);       // [20, 30]
    }
}
```

Important interview point:

Remember these three pairs:

- `add()` vs `offer()`
- `remove()` vs `poll()`
- `element()` vs `peek()`

The first method in each pair throws an exception in the corresponding failure case; the second returns a special value.

# 2. LinkedList – Linked-List Implementation

`LinkedList` implements:

- List
- Queue
- Deque

Internally, it uses a doubly linked list.

Each node contains:

- Previous node reference
- Data
- Next node reference

Complete DSA Series Part 6: Linked Lists - Wasil Zafar

[wasilzafar.com](<https://www.wasilzafar.com/pages/series/data-structures/dsa-linked-lists-guide.html?utm_source=chatgpt.com>)

### Internal structure

text

```text
null <- [10] <-> [20] <-> [30] -> null
         Head              Tail
```

### Example

java

```java
import java.util.*;

public class LinkedListQueue {
    public static void main(String[] args) {

        Queue<Integer> queue = new LinkedList<>();

        queue.offer(10);
        queue.offer(20);
        queue.offer(30);

        System.out.println(queue.poll()); // 10
        System.out.println(queue.peek()); // 20
    }
}
```

### Time complexity

| Operation | Complexity |
| --- | --- |
| `offer()` | O(1) |
| `poll()` | O(1) |
| `peek()` | O(1) |
| Search | O(n) |

### Important points

- Maintains insertion order.
- Allows duplicate elements.
- Allows null elements.
- Not thread-safe.
- Supports insertion and deletion at both ends through `Deque`.

Use cases: General-purpose queues, deque operations, and situations where frequent insertion and deletion at both ends are needed.

# 3. ArrayDeque – Circular-Array Implementation

`ArrayDeque` implements the `Deque` interface.

Internally, it uses a resizable circular array.

Complete DSA Series Part 8: Queue - Wasil Zafar

[wasilzafar.com](<https://www.wasilzafar.com/pages/series/data-structures/dsa-queue-implementations.html?utm_source=chatgpt.com>)

### What is a circular array?

In a normal array, once you reach the last index, you cannot continue from the beginning without explicitly moving or wrapping around.

A circular array treats the last position as connected to the first position.

For example:

text

```text
Index:  0    1    2    3    4

       [10] [20] [30] [ ]  [ ]

Front = 0
Rear  = 2
```

When elements are removed and inserted, the internal positions wrap around.

### Example

java

```java
import java.util.*;

public class ArrayDequeExample {
    public static void main(String[] args) {

        Deque<Integer> deque = new ArrayDeque<>();

        deque.offerFirst(10);
        deque.offerLast(20);
        deque.offerLast(30);

        System.out.println(deque); // [10, 20, 30]

        deque.pollFirst();

        System.out.println(deque); // [20, 30]

        deque.pollLast();

        System.out.println(deque); // [20]
    }
}
```

### Important methods

| Method | Description |
| --- | --- |
| `addFirst(e)` | Insert at front |
| `addLast(e)` | Insert at rear |
| `removeFirst()` | Remove from front |
| `removeLast()` | Remove from rear |
| `peekFirst()` | Read front |
| `peekLast()` | Read rear |

### Important points

- Faster than `LinkedList` in many practical deque operations due to better cache locality.
- Does not allow null elements.
- Not thread-safe.
- Resizes automatically.
- Can implement both stack and queue behavior.

Use cases: Stack, queue, sliding-window problems, BFS, and deque-based algorithms.

Interview tip: Prefer `ArrayDeque` over `Stack` for stack operations in most single-threaded applications.

# 4. PriorityQueue – Binary Heap and Priority Processing

Unlike normal queues, `PriorityQueue` does not follow FIFO.

It processes elements according to priority.

Internally, Java's `PriorityQueue` uses a binary heap, specifically a min-heap by default.

Introduction to Priority Queues using Binary Heaps | Techie Delight

[techiedelight.com](<https://www.techiedelight.com/introduction-priority-queues-using-binary-heaps/?utm_source=chatgpt.com>)

### What is a binary heap?

A binary heap is a complete binary tree.

In a min-heap:

- Parent is smaller than or equal to its children.
- Smallest element is at the root.
- Removing the root requires heap reorganization.

### Example

java

```java
import java.util.*;

public class PriorityQueueExample {
    public static void main(String[] args) {

        PriorityQueue<Integer> pq = new PriorityQueue<>();

        pq.offer(40);
        pq.offer(10);
        pq.offer(30);
        pq.offer(20);

        while (!pq.isEmpty()) {
            System.out.println(pq.poll());
        }
    }
}
```

Output:

text

```text
10
20
30
40
```

### Max Heap

To get the largest element first:

java

```java
PriorityQueue<Integer> pq =
    new PriorityQueue<>(Comparator.reverseOrder());
```

### Custom priority

java

```java
class Employee {
    int priority;

    Employee(int priority) {
        this.priority = priority;
    }
}

PriorityQueue<Employee> pq =
    new PriorityQueue<>(
        Comparator.comparingInt(e -> e.priority)
    );
```

### Time complexity

| Operation | Complexity |
| --- | --- |
| `offer()` | O(log n) |
| `poll()` | O(log n) |
| `peek()` | O(1) |
| `contains()` | O(n) |

Important points:

- Does not maintain insertion order.
- Allows duplicate elements.
- Does not allow null.
- Not thread-safe.
- Iteration does not guarantee sorted order.

Use cases: Top K elements, Dijkstra's algorithm, job scheduling, and finding minimum/maximum elements.

# 5. BlockingQueue – Multithreading Fundamentals

`BlockingQueue` is an interface in `java.util.concurrent`.

It is designed for multithreaded applications.

Its most important feature is blocking behavior.

Two important situations:

1. If the queue is empty, a consumer can wait until an element becomes available.
2. If the queue is full, a producer can wait until space becomes available.

Understanding Dependency Injection in Android: Creating a Custom DI Framework | by Levon M. | Medium

[medium.com](<https://medium.com/%40goodluck3301/understanding-dependency-injection-in-android-creating-a-custom-di-framework-d0251e08b666?utm_source=chatgpt.com>)

### Important methods

| Method | Behavior |
| --- | --- |
| `add(e)` | Throws exception if full |
| `offer(e)` | Returns false if full |
| `put(e)` | Waits if full |
| `take()` | Waits if empty |
| `poll()` | Returns null if empty |
| `peek()` | Retrieves head without removal |

### Example

java

```java
BlockingQueue<Integer> queue =
    new ArrayBlockingQueue<>(3);

queue.put(10);
queue.put(20);

System.out.println(queue.take()); // 10
```

### Why is BlockingQueue important?

Without a BlockingQueue, developers would need to manage:

- Synchronization
- Thread waiting
- Thread notification
- Shared data access
- Race conditions

BlockingQueue handles these coordination requirements internally.

Use cases: Thread pools, asynchronous task processing, producer-consumer applications, and message processing.

# 6. ArrayBlockingQueue – Bounded Producer-Consumer Queue

`ArrayBlockingQueue` is a bounded, array-based implementation of BlockingQueue.

Bounded means its capacity is fixed when creating the queue.

### Example

java

```java
BlockingQueue<Integer> queue =
    new ArrayBlockingQueue<>(5);
```

Maximum capacity = 5.

### Producer-consumer example

java

```java
import java.util.concurrent.*;

public class ProducerConsumer {

    public static void main(String[] args) {

        BlockingQueue<Integer> queue =
            new ArrayBlockingQueue<>(3);

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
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
                    int value = queue.take();
                    System.out.println("Consumed: " + value);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
    }
}
```

This example demonstrates blocking behavior; in production, add a shutdown mechanism so the consumer can terminate cleanly.

### Important points

- Fixed capacity.
- Thread-safe.
- FIFO ordering.
- Uses a single lock for producer-consumer access.
- Supports optional fairness policy.

Use cases: Systems where memory usage must be controlled and queue capacity must remain predictable.

# 7. LinkedBlockingQueue – Linked-List Producer-Consumer Queue

`LinkedBlockingQueue` is another BlockingQueue implementation.

Internally, it uses linked nodes.

Unlike ArrayBlockingQueue, it can have a configurable capacity.

java

```java
BlockingQueue<Integer> queue =
    new LinkedBlockingQueue<>();
```

By default, its capacity is `Integer.MAX_VALUE`.

You can also specify capacity:

java

```java
BlockingQueue<Integer> queue =
    new LinkedBlockingQueue<>(100);
```

### Important differences

| Feature | ArrayBlockingQueue | LinkedBlockingQueue |
| --- | --- | --- |
| Internal structure | Array | Linked nodes |
| Capacity | Fixed | Configurable |
| Default capacity | Must specify | Very large |
| Memory | Preallocated array | Allocates nodes |
| Locking | One main lock | Separate put/take locks |
| Thread-safe | Yes | Yes |

Use cases: Producer-consumer systems, asynchronous processing pipelines, and task queues.

Interview tip: An unbounded LinkedBlockingQueue can grow significantly under heavy load, potentially exhausting memory.

# 8. PriorityBlockingQueue – Thread-Safe Priority Queue

`PriorityBlockingQueue` combines:

- PriorityQueue behavior
- Thread-safe operations
- Blocking retrieval

Internally, it uses a binary heap.

Unlike ArrayBlockingQueue, it is logically unbounded.

### Example

java

```java
import java.util.concurrent.*;

public class PriorityBlockingExample {

    public static void main(String[] args)
            throws InterruptedException {

        PriorityBlockingQueue<Integer> queue =
            new PriorityBlockingQueue<>();

        queue.put(30);
        queue.put(10);
        queue.put(20);

        System.out.println(queue.take()); // 10
    }
}
```

### Important points

- Thread-safe.
- Min-heap by default.
- Supports custom comparators.
- `take()` blocks when empty.
- Does not block producers due to capacity because it is logically unbounded.
- Does not allow null elements.

Use cases: Priority-based task processing, scheduling, and concurrent job management.

# 9. DelayQueue – Time-Based Scheduling

`DelayQueue` is a special BlockingQueue.

Elements become available for removal only when their delay expires.

It implements `BlockingQueue` and stores elements implementing the `Delayed` interface.

How to Automatically Cancel an Order That Has Not Been Paid for 30 Minutes | by omgzui | Javarevisited | Medium

[medium.com](<https://medium.com/javarevisited/how-to-automatically-cancel-an-order-that-has-not-been-paid-for-for-30-minutes-6352b26f5d35?utm_source=chatgpt.com>)

### How does it work?

Suppose:

- Task A has a 5-second delay.
- Task B has a 10-second delay.
- Task C has a 2-second delay.

The queue makes tasks available according to their expiration time.

### Example

java

```java
import java.util.concurrent.*;

class DelayedTask implements Delayed {

    private final long expiryTime;

    DelayedTask(long delayMillis) {
        this.expiryTime =
            System.nanoTime() +
            TimeUnit.MILLISECONDS.toNanos(delayMillis);
    }

    @Override
    public long getDelay(TimeUnit unit) {
        return unit.convert(
            expiryTime - System.nanoTime(),
            TimeUnit.NANOSECONDS
        );
    }

    @Override
    public int compareTo(Delayed other) {
        return Long.compare(
            getDelay(TimeUnit.NANOSECONDS),
            other.getDelay(TimeUnit.NANOSECONDS)
        );
    }
}

public class DelayQueueExample {

    public static void main(String[] args)
            throws InterruptedException {

        DelayQueue<DelayedTask> queue =
            new DelayQueue<>();

        queue.put(new DelayedTask(2000));

        System.out.println("Waiting...");

        queue.take();

        System.out.println("Task expired!");
    }
}
```

### Important points

- Thread-safe.
- Unbounded.
- Elements must implement `Delayed`.
- `take()` waits until an element's delay expires.
- Elements are ordered by their expiration delay.

Use cases: Cache expiration, retry scheduling, delayed jobs, and timeout management.

# 10. SynchronousQueue – Direct Thread Handoff

`SynchronousQueue` is a special BlockingQueue.

It does not store elements.

Its capacity is effectively zero.

Every insertion must wait for a corresponding removal by another thread.

Concurrency-Safe Does Not Mean Logic-Safe | by Ankit Kumar Srivastava | Jan, 2026 | Medium

[medium.com](<https://medium.com/%40ankitviddya/concurrency-safe-does-not-mean-logic-safe-69022c6da92e?utm_source=chatgpt.com>)

### Example

java

```java
import java.util.concurrent.*;

public class SynchronousQueueExample {

    public static void main(String[] args) {

        SynchronousQueue<Integer> queue =
            new SynchronousQueue<>();

        Thread producer = new Thread(() -> {
            try {
                queue.put(100);
                System.out.println("Transferred");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                Thread.sleep(1000);
                System.out.println(queue.take());
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
    }
}
```

The producer waits until the consumer receives the element.

Use cases: Direct thread communication, thread handoff, and thread pool implementations.

# 11. LinkedTransferQueue – Advanced Thread Handoff

`LinkedTransferQueue` is an advanced concurrent queue.

It implements the `TransferQueue` interface.

Its special feature is the `transfer()` method.

### Difference between `put()` and `transfer()`

- `put()` inserts an element and returns without waiting for a consumer.
- `transfer()` waits until another thread receives the element.

### Example

java

```java
import java.util.concurrent.*;

public class LinkedTransferExample {

    public static void main(String[] args) {

        LinkedTransferQueue<Integer> queue =
            new LinkedTransferQueue<>();

        Thread producer = new Thread(() -> {
            try {
                queue.transfer(100);
                System.out.println("Received by consumer");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                Thread.sleep(1000);
                System.out.println(queue.take());
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
    }
}
```

### Important methods

| Method | Description |
| --- | --- |
| `transfer(e)` | Waits until consumer receives element |
| `tryTransfer(e)` | Attempts immediate handoff |
| `tryTransfer(e, time, unit)` | Attempts handoff with timeout |
| `hasWaitingConsumer()` | Checks waiting consumers |
| `getWaitingConsumerCount()` | Estimates waiting consumers |

Use cases: High-performance producer-consumer systems and direct message handoff.

# 12. ConcurrentLinkedQueue – Non-Blocking Concurrent Queue

`ConcurrentLinkedQueue` is a thread-safe, non-blocking FIFO queue.

Internally, it uses a linked-node structure and CAS (Compare-And-Set) operations.

EP13: TCP or UDP for Zoom? Also... - by Alex Xu

[blog.bytebytego.com](<https://blog.bytebytego.com/p/ep13-tcp-or-udp-for-zoom-also?utm_source=chatgpt.com>)

### What is non-blocking?

In a traditional blocking queue, a thread might wait when the queue is empty or full.

In a non-blocking queue, operations do not wait for another thread to release a lock.

`ConcurrentLinkedQueue` uses atomic operations to coordinate concurrent access.

### Example

java

```java
import java.util.concurrent.*;

public class ConcurrentQueueExample {

    public static void main(String[] args) {

        ConcurrentLinkedQueue<Integer> queue =
            new ConcurrentLinkedQueue<>();

        queue.offer(10);
        queue.offer(20);
        queue.offer(30);

        System.out.println(queue.poll()); // 10
        System.out.println(queue.peek()); // 20
    }
}
```

### Important points

- Thread-safe.
- Non-blocking.
- FIFO.
- Uses CAS-based coordination.
- Unbounded.
- Does not allow null.
- Does not support blocking `take()` or `put()` operations.

Use cases: High-concurrency applications, event processing, and shared task queues.

# 13. ConcurrentLinkedDeque – Non-Blocking Double-Ended Queue

`ConcurrentLinkedDeque` is a thread-safe, non-blocking deque.

It supports insertion and removal at both ends.

### Example

java

```java
import java.util.concurrent.*;

public class ConcurrentDequeExample {

    public static void main(String[] args) {

        ConcurrentLinkedDeque<Integer> deque =
            new ConcurrentLinkedDeque<>();

        deque.offerFirst(10);
        deque.offerLast(20);
        deque.offerFirst(5);

        System.out.println(deque); // [5, 10, 20]

        System.out.println(deque.pollFirst()); // 5
        System.out.println(deque.pollLast());  // 20
    }
}
```

### Important points

- Thread-safe.
- Non-blocking.
- Supports both ends.
- Uses CAS-based coordination.
- Does not allow null.
- Unbounded.

Use cases: Concurrent work-stealing systems, shared deques, and concurrent task processing.

# 14. Additional Queue Concepts You Should Learn

Your list covers the major Queue implementations. However, to master the Java Queue Framework, add these important concepts.

## A. Deque – Double-Ended Queue

`Deque` stands for Double-Ended Queue.

It is an interface that extends Queue.

Elements can be inserted and removed from both ends.

Implementations:

- ArrayDeque
- LinkedList
- ConcurrentLinkedDeque

Common methods:

java

```java
addFirst()
addLast()
offerFirst()
offerLast()
pollFirst()
pollLast()
peekFirst()
peekLast()
```

## B. TransferQueue

`TransferQueue` extends BlockingQueue.

It introduces direct handoff capabilities.

Main implementation:

- LinkedTransferQueue

Important methods:

java

```java
transfer()
tryTransfer()
hasWaitingConsumer()
getWaitingConsumerCount()
```

## C. Queue vs Stack

| Feature | Queue | Stack |
| --- | --- | --- |
| Processing | FIFO | LIFO |
| Insertion | Rear | Top |
| Removal | Front | Top |
| Main methods | `offer()`, `poll()` | `push()`, `pop()` |
| Java recommendation | `ArrayDeque` | `ArrayDeque` |

## D. Iterator behavior

Different queues have different iteration guarantees:

- `PriorityQueue`: Iterator does not guarantee priority order.
- `ArrayDeque`: Iterator follows deque order.
- `ConcurrentLinkedQueue`: Weakly consistent iterator.
- `BlockingQueue`: Generally weakly consistent or snapshot-based depending on implementation.

## E. Null handling

| Implementation | Allows null? |
| --- | --- |
| LinkedList | Yes |
| ArrayDeque | No |
| PriorityQueue | No |
| ArrayBlockingQueue | No |
| LinkedBlockingQueue | No |
| PriorityBlockingQueue | No |
| DelayQueue | No |
| SynchronousQueue | No |
| LinkedTransferQueue | No |
| ConcurrentLinkedQueue | No |
| ConcurrentLinkedDeque | No |

# 15. Complete Java Queue Framework Hierarchy

This is an important diagram to remember for interviews.

Iterable

Collection

Queue

Implementations

- LinkedList
- PriorityQueue
- ArrayDeque (through Deque)

Deque

Implementations

- ArrayDeque
- LinkedList
- ConcurrentLinkedDeque

java.util.concurrent

BlockingQueue

- ArrayBlockingQueue
- LinkedBlockingQueue
- PriorityBlockingQueue
- DelayQueue
- SynchronousQueue
- LinkedTransferQueue (also TransferQueue)

Other concurrent queues

- ConcurrentLinkedQueue
- ConcurrentLinkedDeque

Note: ArrayDeque and LinkedList implement Deque, which itself extends Queue. The concurrent hierarchy has additional interface relationships, including BlockingDeque, which is worth studying separately.

# 16. Complete Comparison Table

| Queue | Internal structure | Thread-safe | Blocking |
| --- | --- | --- | --- |
| LinkedList | Doubly linked list | No | No |
| ArrayDeque | Circular array | No | No |
| PriorityQueue | Binary heap | No | No |
| ArrayBlockingQueue | Array | Yes | Yes |
| LinkedBlockingQueue | Linked nodes | Yes | Yes |
| PriorityBlockingQueue | Binary heap | Yes | Yes |
| DelayQueue | Priority heap | Yes | Yes |
| SynchronousQueue | Direct handoff | Yes | Yes |
| LinkedTransferQueue | Linked structure | Yes | Yes |
| ConcurrentLinkedQueue | Linked nodes | Yes | No |
| ConcurrentLinkedDeque | Linked nodes | Yes | No |

# 17. When Should You Use Which Queue?

| Requirement | Recommended queue |
| --- | --- |
| Simple FIFO queue | ArrayDeque |
| Frequent operations at both ends | ArrayDeque |
| Priority-based processing | PriorityQueue |
| Bounded producer-consumer | ArrayBlockingQueue |
| Configurable linked blocking queue | LinkedBlockingQueue |
| Concurrent priority processing | PriorityBlockingQueue |
| Delayed task execution | DelayQueue |
| Direct thread handoff | SynchronousQueue |
| Explicit producer-to-consumer transfer | LinkedTransferQueue |
| High-concurrency FIFO | ConcurrentLinkedQueue |
| High-concurrency deque | ConcurrentLinkedDeque |

# 18. Interview Questions You Must Prepare

Here are important questions to test your understanding.

Java Queue Quiz

0/7 answered

1. Which queue follows FIFO?

PriorityQueue

Normal Queue

Stack

DelayQueue

2. Which implementation internally uses a circular array?

LinkedList

ArrayDeque

PriorityQueue

LinkedBlockingQueue

3. Which queue does not store elements?

ArrayBlockingQueue

SynchronousQueue

PriorityQueue

LinkedList

4. Which queue releases elements after a specified delay?

PriorityQueue

ConcurrentLinkedQueue

DelayQueue

ArrayDeque

5. Which queue is non-blocking and thread-safe?

ArrayDeque

PriorityQueue

ConcurrentLinkedQueue

ArrayBlockingQueue

6. Which method waits until a consumer receives an element?

offer()

put()

transfer()

peek()

7. Which queue is bounded by default?

PriorityBlockingQueue

LinkedBlockingQueue

ArrayBlockingQueue

ConcurrentLinkedQueue

Submit answers  Reset

## 19. Recommended Learning Order

To master Java Queues for interviews and real-world backend development, follow this sequence:

1. Queue interface and its six fundamental methods.
2. LinkedList and ArrayDeque implementation differences.
3. PriorityQueue and binary heap internals.
4. Deque and stack implementation using ArrayDeque.
5. BlockingQueue and producer-consumer problems.
6. ArrayBlockingQueue vs LinkedBlockingQueue.
7. PriorityBlockingQueue and DelayQueue.
8. SynchronousQueue and LinkedTransferQueue.
9. ConcurrentLinkedQueue and ConcurrentLinkedDeque.
10. Thread safety, locks, CAS, atomic operations, and weakly consistent iterators.
11. ExecutorService and ThreadPoolExecutor, including how their work queues affect task execution.
12. Practical problems: BFS, sliding window, Top K, task scheduling, and producer-consumer.

One additional topic I strongly recommend: Learn `BlockingDeque` and `LinkedBlockingDeque`. They extend the concepts of BlockingQueue to double-ended, blocking operations.

Also learn `ExecutorService`, `ThreadPoolExecutor`, and `ScheduledThreadPoolExecutor`: they demonstrate how queues are used in actual Java backend applications.

This completes the core Java Queue Framework roadmap, from basic FIFO operations to advanced concurrent processing.
