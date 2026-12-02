Below is the **complete Java Queue Family hierarchy Mermaid diagram**, covering all major interfaces, implementation classes, and their inheritance relationships from the Java Collections Framework.

It also includes the important distinction that `BlockingDeque` extends both `Deque` and `BlockingQueue`, while `TransferQueue` extends `BlockingQueue`.

## 1. Complete Java Queue Family Hierarchy

mermaid

```mermaid

classDiagram
    direction TB

    class Iterable {
        <<interface>>
    }

    class Collection {
        <<interface>>
    }

    class Queue {
        <<interface>>
    }

    class Deque {
        <<interface>>
    }

    class BlockingQueue {
        <<interface>>
    }

    class BlockingDeque {
        <<interface>>
    }

    class TransferQueue {
        <<interface>>
    }

    class List {
        <<interface>>
    }

    class AbstractCollection {
        <<abstract class>>
    }

    class AbstractQueue {
        <<abstract class>>
    }

    class AbstractList {
        <<abstract class>>
    }

    class AbstractSequentialList {
        <<abstract class>>
    }

    class LinkedList {
        <<class>>
    }

    class PriorityQueue {
        <<class>>
    }

    class ArrayDeque {
        <<class>>
    }

    class ArrayBlockingQueue {
        <<class>>
    }

    class LinkedBlockingQueue {
        <<class>>
    }

    class PriorityBlockingQueue {
        <<class>>
    }

    class DelayQueue {
        <<class>>
    }

    class SynchronousQueue {
        <<class>>
    }

    class LinkedTransferQueue {
        <<class>>
    }

    class ConcurrentLinkedQueue {
        <<class>>
    }

    class ConcurrentLinkedDeque {
        <<class>>
    }

    Iterable <|-- Collection

    Collection <|-- Queue
    Collection <|-- List

    Queue <|-- Deque
    Queue <|-- BlockingQueue

    Deque <|-- BlockingDeque
    BlockingQueue <|-- BlockingDeque

    BlockingQueue <|-- TransferQueue

    Collection <|-- AbstractCollection
    AbstractCollection <|-- AbstractQueue

    AbstractCollection <|-- AbstractList
    AbstractList <|-- AbstractSequentialList

    AbstractSequentialList <|-- LinkedList

    AbstractQueue <|-- PriorityQueue

    AbstractQueue <|-- ArrayBlockingQueue
    AbstractQueue <|-- LinkedBlockingQueue
    AbstractQueue <|-- PriorityBlockingQueue
    AbstractQueue <|-- SynchronousQueue

    AbstractQueue <|-- ConcurrentLinkedQueue

    AbstractQueue <|-- DelayQueue
    AbstractQueue <|-- LinkedTransferQueue

    AbstractCollection <|-- ArrayDeque
    AbstractCollection <|-- ConcurrentLinkedDeque

    Deque <|.. ArrayDeque
    Deque <|.. LinkedList
    Deque <|.. ConcurrentLinkedDeque

    BlockingQueue <|.. ArrayBlockingQueue
    BlockingQueue <|.. LinkedBlockingQueue
    BlockingQueue <|.. PriorityBlockingQueue
    BlockingQueue <|.. DelayQueue
    BlockingQueue <|.. SynchronousQueue

    TransferQueue <|.. LinkedTransferQueue

    Queue <|.. PriorityQueue
    Queue <|.. ConcurrentLinkedQueue
```

## 2. Simplified hierarchy for interview preparation

This version focuses on the interfaces and concrete implementation classes you should remember.

mermaid

```mermaid

flowchart TD
    A["Iterable"]
    B["Collection"]
    C["Queue"]

    A --> B
    B --> C

    C --> D["Deque"]
    C --> E["BlockingQueue"]
    C --> F["PriorityQueue"]
    C --> G["ConcurrentLinkedQueue"]

    D --> H["ArrayDeque"]
    D --> I["LinkedList"]
    D --> J["BlockingDeque"]
    D --> K["ConcurrentLinkedDeque"]

    E --> L["ArrayBlockingQueue"]
    E --> M["LinkedBlockingQueue"]
    E --> N["PriorityBlockingQueue"]
    E --> O["DelayQueue"]
    E --> P["SynchronousQueue"]
    E --> J
    E --> Q["TransferQueue"]

    Q --> R["LinkedTransferQueue"]

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style B fill:#dbeafe,stroke:#2563eb,color:#111827
    style C fill:#bfdbfe,stroke:#2563eb,color:#111827
    style D fill:#dcfce7,stroke:#16a34a,color:#111827
    style E fill:#fef3c7,stroke:#d97706,color:#111827
    style Q fill:#fef3c7,stroke:#d97706,color:#111827
```

## 3. Queue implementation classification

| Implementation | Internal data structure | Thread-safe | Ordering |
| --- | --- | --- | --- |
| LinkedList | Doubly linked list | No | FIFO |
| ArrayDeque | Resizable circular array | No | FIFO / LIFO |
| PriorityQueue | Binary heap | No | Priority |
| ArrayBlockingQueue | Array | Yes | FIFO |
| LinkedBlockingQueue | Linked nodes | Yes | FIFO |
| PriorityBlockingQueue | Binary heap | Yes | Priority |
| DelayQueue | Priority heap | Yes | Delay-based |
| SynchronousQueue | No storage | Yes | Direct handoff |
| LinkedTransferQueue | Linked nodes | Yes | FIFO |
| ConcurrentLinkedQueue | Linked nodes | Yes | FIFO |
| ConcurrentLinkedDeque | Linked nodes | Yes | Both ends |

## 4. Important inheritance relationships to remember

- `Queue` extends `Collection`.
- `Deque` extends `Queue`.
- `BlockingQueue` extends `Queue`.
- `BlockingDeque` extends both `Deque` and `BlockingQueue`.
- `TransferQueue` extends `BlockingQueue`.
- `LinkedList` implements both `List` and `Deque`.
- `ArrayDeque` implements `Deque`.
- `PriorityQueue` implements `Queue`.
- `LinkedTransferQueue` implements `TransferQueue`.
- `ConcurrentLinkedDeque` implements `Deque`.

**Important technical correction****:** `PriorityQueue` and the concurrent queue implementations do not all inherit from `AbstractQueue` in the same way. The first diagram distinguishes class inheritance (solid arrows) from interface implementation (dashed arrows).

Also, `ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `DelayQueue`, `SynchronousQueue`, and `LinkedTransferQueue` are based on `AbstractQueue`, whereas `ArrayDeque` and `ConcurrentLinkedDeque` directly extend `AbstractCollection`.

## 5. Recommended learning order

1. `Queue` – FIFO fundamentals and methods.
2. `LinkedList` – linked-list implementation.
3. `ArrayDeque` – circular-array implementation.
4. `PriorityQueue` – binary heap and priority processing.
5. `BlockingQueue` – multithreading fundamentals.
6. `ArrayBlockingQueue` and `LinkedBlockingQueue` – producer-consumer patterns.
7. `PriorityBlockingQueue` and `DelayQueue` – advanced scheduling.
8. `SynchronousQueue` and `LinkedTransferQueue` – thread handoff.
9. `ConcurrentLinkedQueue` and `ConcurrentLinkedDeque` – non-blocking concurrency.

**Interview tip****:** Learn the difference between `Queue`, `Deque`, `BlockingQueue`, and `TransferQueue` first. These four interfaces form the conceptual foundation of the Java Queue family.

# Complete Guide to the Queue Family in Java

Java provides several types of queues through the Java Collections Framework. Each queue is designed for a different purpose, such as normal FIFO processing, priority-based processing, multithreading, or insertion and deletion from both ends.

Let's understand the complete Queue family from basic to advanced, with hierarchy, internal working, examples, differences, and interview points.

# 1. Queue family hierarchy

First, understand the inheritance structure.

Iterable (Interface)

Collection (Interface)

Queue (Interface)

Deque

- ArrayDeque
- LinkedList
- BlockingDeque

Other Queue implementations

- PriorityQueue
- BlockingQueue
- ConcurrentLinkedQueue

Simplified hierarchy. BlockingDeque extends both Deque and BlockingQueue. BlockingQueue and TransferQueue are interfaces.

Important interfaces:

- `Queue`
- `Deque`
- `BlockingQueue`
- `BlockingDeque`
- `TransferQueue`

Important implementation classes:

- `LinkedList`
- `PriorityQueue`
- `ArrayDeque`
- `ArrayBlockingQueue`
- `LinkedBlockingQueue`
- `PriorityBlockingQueue`
- `DelayQueue`
- `SynchronousQueue`
- `LinkedTransferQueue`
- `ConcurrentLinkedQueue`

# 2. Queue interface

Queue follows FIFO (First In, First Out).

The element inserted first is normally removed first.

Complete DSA Series Part 8: Queue - Wasil Zafar

[wasilzafar.com](<https://www.wasilzafar.com/pages/series/data-structures/dsa-queue-implementations.html?utm_source=chatgpt.com>)

### Example

java

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        Queue<Integer> q = new LinkedList<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);
        q.offer(40);

        System.out.println(q);

        System.out.println(q.poll());

        System.out.println(q.peek());

        System.out.println(q);
    }
}
```

Output:

text

```text
[10, 20, 30, 40]
10
20
[20, 30, 40]
```

### Important Queue methods

| Method | Working | If empty / failure |
| --- | --- | --- |
| `add()` | Inserts | Exception if insertion fails |
| `offer()` | Inserts | Returns false if insertion fails |
| `remove()` | Removes head | Exception if empty |
| `poll()` | Removes head | Returns null if empty |
| `element()` | Reads head | Exception if empty |
| `peek()` | Reads head | Returns null if empty |

### Internal working

A queue conceptually has two ends:

- `Front`: Where elements are removed.
- `Rear`: Where elements are inserted.

Example:

text

```text
Insertion → 10 → 20 → 30 → 40 → Removal
             Front              Rear
```

The actual implementation can use an array, linked nodes, or a heap, so the internal structure varies.

### Real-world uses

- Printer job scheduling
- Customer service systems
- Task processing
- Message processing
- Breadth-First Search (BFS)

# 3. LinkedList

`LinkedList` implements both `List` and `Deque`, and therefore also implements `Queue`.

It is based on a doubly linked list.

Linked List : Introduction - Tutorial

[takeuforward.org](<https://takeuforward.org/linked-list/linked-list-introduction?utm_source=chatgpt.com>)

### Internal structure

Each node contains:

1. Previous node reference
2. Data
3. Next node reference

Conceptually:

text

```text
null ← 10 ⇄ 20 ⇄ 30 ⇄ 40 → null
       Head                 Tail
```

### Example

java

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        Queue<Integer> q = new LinkedList<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q.poll());
        System.out.println(q.peek());
    }
}
```

Output:

text

```text
10
20
```

### Complexity

| Operation | Time complexity |
| --- | --- |
| Add at rear | O(1) |
| Remove at front | O(1) |
| Peek | O(1) |
| Search | O(n) |
| Access by index | O(n) |

### Advantages

- Dynamic size
- Fast insertion and deletion at both ends
- Implements List and Deque
- Allows null elements

### Disadvantages

- Extra memory for node references
- No constant-time random access
- Not thread-safe by default

When to use: When you need a queue and also need list or double-ended queue operations.

# 4. PriorityQueue

Unlike a normal queue, `PriorityQueue` processes elements based on priority rather than insertion order.

Java implements it using a binary heap.

Introduction to Priority Queues using Binary Heaps | Techie Delight

[techiedelight.com](<https://www.techiedelight.com/introduction-priority-queues-using-binary-heaps/?utm_source=chatgpt.com>)

### Default behaviour

Java's PriorityQueue is a Min-Heap.

The smallest element gets the highest priority.

Example:

java

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        PriorityQueue<Integer> pq =
            new PriorityQueue<>();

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

### How does Min-Heap work?

Suppose you insert:

`40, 10, 30, 20`

The heap maintains the smallest element at the root.

text

```text
        10
       /  \
     20    30
    /
   40
```

When you call `poll()`:

1. The root element is removed.
2. The last element moves to the root.
3. Heap ordering is restored.

### Max-Heap

If you want the largest element first, use a reverse comparator.

java

```java
PriorityQueue<Integer> pq =
    new PriorityQueue<>(Collections.reverseOrder());

pq.offer(10);
pq.offer(30);
pq.offer(20);

System.out.println(pq.poll());
```

Output:

text

```text
30
```

### Complexity

| Operation | Time complexity |
| --- | --- |
| Insert `offer()` | O(log n) |
| Remove `poll()` | O(log n) |
| Read `peek()` | O(1) |
| Search `contains()` | O(n) |

### Important points

- Allows duplicate elements.
- Does not allow null.
- Not synchronized.
- Does not guarantee sorted iteration.
- Can use a custom Comparator.

When to use: Scheduling tasks by priority, finding the Kth largest element, top-K problems, and Dijkstra's algorithm.

# 5. Deque (Double Ended Queue)

Deque stands for Double Ended Queue.

Unlike a normal queue, insertion and deletion can happen from both ends.

Complete DSA Series Part 8: Queue - Wasil Zafar

[wasilzafar.com](<https://www.wasilzafar.com/pages/series/data-structures/dsa-queue-implementations.html?utm_source=chatgpt.com>)

### Available operations

| Method | Description |
| --- | --- |
| `addFirst()` | Insert at front |
| `addLast()` | Insert at rear |
| `offerFirst()` | Insert at front |
| `offerLast()` | Insert at rear |
| `removeFirst()` | Remove from front |
| `removeLast()` | Remove from rear |
| `peekFirst()` | Read front |
| `peekLast()` | Read rear |

### Example

java

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        Deque<Integer> dq = new ArrayDeque<>();

        dq.addFirst(10);
        dq.addLast(20);
        dq.addFirst(5);
        dq.addLast(30);

        System.out.println(dq);

        dq.removeFirst();
        dq.removeLast();

        System.out.println(dq);
    }
}
```

Output:

text

```text
[5, 10, 20, 30]
[10, 20]
```

### Why is Deque important?

You can use it as:

- A normal queue (FIFO).
- A stack (LIFO).
- A double-ended queue.

When to use: Sliding Window Maximum, palindrome checking, stack implementation, and queue implementation.

# 6. ArrayDeque

`ArrayDeque` is a resizable-array implementation of the Deque interface.

It is generally implemented using a circular array.

5.3 両端キュー - Hello アルゴリズム

[hello-algo.com](<https://www.hello-algo.com/ja/chapter_stack_and_queue/deque/?utm_source=chatgpt.com>)

### Internal working

Imagine an array:

text

```text
Index:  0    1    2    3    4
       [10] [20] [30] [  ] [  ]
        ↑         ↑
      Front      Rear
```

When elements are removed or inserted, the internal positions can wrap around the array.

This avoids shifting all elements after every front removal.

### Example

java

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        ArrayDeque<Integer> dq = new ArrayDeque<>();

        dq.offer(10);
        dq.offer(20);
        dq.offer(30);

        System.out.println(dq.poll());

        dq.offerFirst(5);

        System.out.println(dq);
    }
}
```

Output:

text

```text
10
[5, 20, 30]
```

### Complexity

| Operation | Time complexity |
| --- | --- |
| Insert at front/rear | O(1) amortized |
| Remove at front/rear | O(1) amortized |
| Peek | O(1) |
| Search | O(n) |

### Advantages

- Faster than `LinkedList` for many queue and deque operations.
- Resizable.
- No node allocation for every element.
- Can work as both Stack and Queue.

### Disadvantages

- Does not allow null elements.
- Not thread-safe.
- Does not support indexed access.

When to use: Prefer `ArrayDeque` for ordinary single-threaded queue or stack operations when you don't need `LinkedList` features.

# 7. BlockingQueue

`BlockingQueue` is an interface designed for multithreaded applications.

It extends the Queue interface.

Its special feature is blocking behaviour.

### What does blocking mean?

Suppose a producer thread wants to insert an element into a full queue.

Instead of immediately failing, it can wait until space becomes available.

Similarly, a consumer thread can wait when the queue is empty until an element arrives.

What Are Blocking Queues — And Why Almost Every Concurrent System Needs Them | by Life In Loops | Jan, 2026 | Medium

[medium.com](<https://medium.com/%40gurucoding528/what-are-blocking-queues-and-why-almost-every-concurrent-system-needs-them-7f6c8a234d80?utm_source=chatgpt.com>)

### Important methods

| Method | Behaviour |
| --- | --- |
| `put()` | Waits if queue is full |
| `take()` | Waits if queue is empty |
| `offer(e)` | Returns false if full |
| `offer(e, time, unit)` | Waits up to a specified time |
| `poll()` | Returns null if empty |
| `poll(time, unit)` | Waits up to a specified time |

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        BlockingQueue<Integer> q =
            new ArrayBlockingQueue<>(2);

        q.put(10);
        q.put(20);

        System.out.println(q.take());
        System.out.println(q.take());
    }
}
```

Output:

text

```text
10
20
```

### Producer-consumer example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        BlockingQueue<Integer> q =
            new ArrayBlockingQueue<>(3);

        Thread producer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    q.put(i);
                    System.out.println("Produced: " + i);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                for (int i = 1; i <= 5; i++) {
                    System.out.println("Consumed: " + q.take());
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

The producer inserts items and the consumer removes them. The bounded queue coordinates them when it becomes full or empty.

When to use: Multithreaded applications, task processing, producer-consumer problems, and background job processing.

# 8. ArrayBlockingQueue

`ArrayBlockingQueue` is a bounded, array-based implementation of BlockingQueue.

Bounded means its capacity is fixed when you create it.

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        ArrayBlockingQueue<Integer> q =
            new ArrayBlockingQueue<>(3);

        q.put(10);
        q.put(20);
        q.put(30);

        System.out.println(q);

        System.out.println(q.take());
    }
}
```

Output:

text

```text
[10, 20, 30]
10
```

### Important characteristics

- Fixed capacity.
- Thread-safe.
- FIFO ordering.
- Does not allow null.
- Uses a lock to coordinate concurrent access.
- Can optionally use a fair ordering policy for waiting threads.

### Fairness

java

```java
ArrayBlockingQueue<Integer> q =
    new ArrayBlockingQueue<>(5, true);
```

Here, `true` enables fairness for waiting threads, generally favouring the longest-waiting thread.

When to use: When you want to restrict the maximum number of queued tasks and control memory usage.

# 9. LinkedBlockingQueue

`LinkedBlockingQueue` is a linked-node-based implementation of BlockingQueue.

It can be:

- Bounded: When capacity is specified.
- Effectively unbounded: When the default constructor is used.

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        LinkedBlockingQueue<Integer> q =
            new LinkedBlockingQueue<>(3);

        q.put(10);
        q.put(20);
        q.put(30);

        System.out.println(q.take());
    }
}
```

Output:

text

```text
10
```

### Difference between ArrayBlockingQueue and LinkedBlockingQueue

| ArrayBlockingQueue | LinkedBlockingQueue |
| --- | --- |
| Array-based | Linked-node-based |
| Capacity is fixed | Capacity can be specified or defaults to very large |
| Uses a single main lock | Uses separate put and take locks |
| No per-element node allocation | Allocates nodes |
| Can have fair locking | No fairness option in its standard constructors |

When to use: Producer-consumer applications where you need a linked queue and potentially configurable capacity.

# 10. PriorityBlockingQueue

`PriorityBlockingQueue` is a thread-safe priority-based queue.

It combines:

- PriorityQueue's heap-based ordering.
- BlockingQueue's thread-safe operations.

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        PriorityBlockingQueue<Integer> pq =
            new PriorityBlockingQueue<>();

        pq.offer(30);
        pq.offer(10);
        pq.offer(20);

        System.out.println(pq.poll());
        System.out.println(pq.poll());
        System.out.println(pq.poll());
    }
}
```

Output:

text

```text
10
20
30
```

### Important characteristics

- Uses a priority heap.
- Thread-safe.
- Unbounded.
- Does not allow null.
- `take()` waits when the queue is empty.
- `put()` does not wait for capacity because the queue is unbounded.

When to use: Multithreaded task scheduling where tasks have different priorities.

# 11. DelayQueue

`DelayQueue` is a special BlockingQueue.

An element becomes available for removal only after its delay has expired.

It stores elements that implement the `Delayed` interface.

### Real-world example

Suppose you want to execute a task after 5 seconds.

You can put that task in a DelayQueue with a delay of 5 seconds.

How to Automatically Cancel an Order That Has Not Been Paid for 30 Minutes | by omgzui | Javarevisited | Medium

[medium.com](<https://medium.com/javarevisited/how-to-automatically-cancel-an-order-that-has-not-been-paid-for-for-30-minutes-6352b26f5d35?utm_source=chatgpt.com>)

### Example

java

```java
import java.util.concurrent.*;

class MyTask implements Delayed {

    private final long expiry;

    MyTask(long delay) {
        expiry = System.nanoTime()
               + TimeUnit.MILLISECONDS.toNanos(delay);
    }

    @Override
    public long getDelay(TimeUnit unit) {
        return unit.convert(
            expiry - System.nanoTime(),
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

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        DelayQueue<MyTask> q = new DelayQueue<>();

        q.put(new MyTask(3000));

        System.out.println("Waiting...");

        q.take();

        System.out.println("Task executed");
    }
}
```

Output (approximately):

text

```text
Waiting...
Task executed
```

The task becomes available after approximately 3 seconds.

### Important points

- Implements BlockingQueue.
- Unbounded.
- Elements implement Delayed.
- Elements are available only after their delay expires.
- Does not allow null.

When to use: Delayed jobs, retry scheduling, cache expiration, and timeout management.

# 12. SynchronousQueue

`SynchronousQueue` is a special BlockingQueue with no internal storage capacity.

It does not store elements like a normal queue.

Instead, it directly transfers an element from a producer thread to a consumer thread.

JUC8\_阻塞队列 - 城市幽灵 - 博客园

[cnblogs.com](<https://www.cnblogs.com/salixleaf/p/17134013.html?utm_source=chatgpt.com>)

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        SynchronousQueue<Integer> q =
            new SynchronousQueue<>();

        Thread producer = new Thread(() -> {
            try {
                q.put(100);
                System.out.println("Produced");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                System.out.println("Consumed: " + q.take());
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        consumer.start();
        producer.start();
    }
}
```

Possible output:

text

```text
Consumed: 100
Produced
```

### Important points

- Has no storage capacity.
- `put()` waits for a consumer.
- `take()` waits for a producer.
- Thread-safe.
- Can use fair or non-fair ordering.

When to use: Direct handoff between threads and task handoff systems.

# 13. LinkedTransferQueue

`LinkedTransferQueue` implements `TransferQueue`.

It is a thread-safe, linked, unbounded queue.

Its special feature is the `transfer()` method.

### Difference between offer() and transfer()

- `offer()` inserts an element and returns without waiting for a consumer.
- `transfer()` waits until another thread receives the element.

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        LinkedTransferQueue<Integer> q =
            new LinkedTransferQueue<>();

        Thread producer = new Thread(() -> {
            try {
                q.transfer(100);
                System.out.println("Element received");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                System.out.println(q.take());
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        producer.start();
        consumer.start();
    }
}
```

Output:

text

```text
100
Element received
```

### Important methods

| Method | Description |
| --- | --- |
| `transfer()` | Waits until element is received |
| `tryTransfer()` | Attempts immediate transfer |
| `tryTransfer(e, time, unit)` | Waits for a limited time |
| `hasWaitingConsumer()` | Checks whether a consumer is waiting |
| `getWaitingConsumerCount()` | Estimates waiting consumers |

When to use: Applications that need flexible producer-consumer coordination and direct element transfer.

# 14. ConcurrentLinkedQueue

`ConcurrentLinkedQueue` is a thread-safe, non-blocking FIFO queue.

Unlike BlockingQueue, it does not make a thread wait when the queue is empty or full.

It is unbounded.

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        ConcurrentLinkedQueue<Integer> q =
            new ConcurrentLinkedQueue<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q.poll());
        System.out.println(q.peek());
    }
}
```

Output:

text

```text
10
20
```

### Important characteristics

- Thread-safe.
- Non-blocking.
- FIFO.
- Does not allow null.
- Uses a linked-node structure and non-blocking atomic operations.
- Does not provide `put()` or `take()`.

When to use: High-concurrency applications where threads should not wait for queue operations.

# 15. ConcurrentLinkedDeque

`ConcurrentLinkedDeque` is a thread-safe, non-blocking implementation of the Deque interface.

It allows insertion and deletion from both ends.

It is similar to `ArrayDeque`, but supports concurrent access from multiple threads.

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        ConcurrentLinkedDeque<Integer> dq =
            new ConcurrentLinkedDeque<>();

        dq.offerFirst(10);
        dq.offerLast(20);
        dq.offerFirst(5);

        System.out.println(dq);

        dq.pollFirst();
        dq.pollLast();

        System.out.println(dq);
    }
}
```

Output:

text

```text
[5, 10, 20]
[10]
```

### Important characteristics

- Thread-safe.
- Non-blocking.
- Supports both ends.
- Does not allow null.
- Unbounded.
- Implements `Deque`.

When to use: Concurrent applications where multiple threads need to access both ends of a queue.

# 16. Complete comparison of all Queue classes

This is one of the most important interview tables.

| Class | Internal structure | Thread-safe | Capacity |
| --- | --- | --- | --- |
| LinkedList | Doubly linked list | No | Dynamic |
| PriorityQueue | Binary heap | No | Dynamic |
| ArrayDeque | Circular array | No | Dynamic |
| ArrayBlockingQueue | Array | Yes | Fixed |
| LinkedBlockingQueue | Linked nodes | Yes | Optional bound |
| PriorityBlockingQueue | Binary heap | Yes | Unbounded |
| DelayQueue | Priority heap | Yes | Unbounded |
| SynchronousQueue | No element storage | Yes | Zero |
| LinkedTransferQueue | Linked nodes | Yes | Unbounded |
| ConcurrentLinkedQueue | Linked nodes | Yes | Unbounded |
| ConcurrentLinkedDeque | Linked nodes | Yes | Unbounded |

# 17. Queue vs Deque vs PriorityQueue vs BlockingQueue

| Feature | Queue | Deque | PriorityQueue | BlockingQueue |
| --- | --- | --- | --- | --- |
| FIFO | Generally | When used as queue | No | Generally |
| Both-end operations | No | Yes | No | No |
| Priority ordering | No | No | Yes | Depends on implementation |
| Blocking operations | No | No | No | Yes |
| Thread-safe by interface | No | No | No | Yes |

Remember: `Queue` is an interface. Thread safety and ordering depend on its implementation.

# 18. Which Queue should you use?

| Requirement | Recommended class |
| --- | --- |
| Normal FIFO queue | ArrayDeque |
| Double-ended operations | ArrayDeque |
| Priority-based processing | PriorityQueue |
| Thread-safe FIFO queue | ConcurrentLinkedQueue |
| Fixed-size thread-safe queue | ArrayBlockingQueue |
| Linked thread-safe queue | LinkedBlockingQueue |
| Thread-safe priority queue | PriorityBlockingQueue |
| Delayed task execution | DelayQueue |
| Direct thread-to-thread handoff | SynchronousQueue |
| Producer-consumer transfer | LinkedTransferQueue |
| Concurrent double-ended operations | ConcurrentLinkedDeque |
| Queue plus List functionality | LinkedList |

# 19. Important interview differences

### A. ArrayDeque vs LinkedList

| ArrayDeque | LinkedList |
| --- | --- |
| Resizable array | Doubly linked list |
| Generally faster for deque operations | Additional node allocation |
| No null | Allows null |
| Implements Deque | Implements List and Deque |
| No indexed access | Supports indexed access, O(n) |

### B. PriorityQueue vs PriorityBlockingQueue

| PriorityQueue | PriorityBlockingQueue |
| --- | --- |
| Not thread-safe | Thread-safe |
| Does not block | `take()` blocks if empty |
| Dynamic heap | Dynamic heap |
| Allows duplicates | Allows duplicates |
| No null | No null |

### C. ArrayBlockingQueue vs LinkedBlockingQueue

| ArrayBlockingQueue | LinkedBlockingQueue |
| --- | --- |
| Array-based | Linked-node-based |
| Fixed capacity | Optional capacity |
| Single main lock | Separate put/take locks |
| Fairness option | No standard fairness option |

### D. BlockingQueue vs ConcurrentLinkedQueue

| BlockingQueue | ConcurrentLinkedQueue |
| --- | --- |
| Thread-safe | Thread-safe |
| Supports blocking | Non-blocking |
| Can be bounded or unbounded | Unbounded |
| `put()` and `take()` | No `put()` or `take()` |

# 20. Important Queue coding questions for DSA

After learning the Queue family, practice these problems in order.

Beginner level

- [ ]Implement Queue using Array
- [ ]Implement Queue using LinkedList
- [ ]Implement Circular Queue
- [ ]Reverse a Queue
- [ ]Implement Stack using Queue

Intermediate level

- [ ]Implement Queue using Stack
- [ ]First non-repeating character in a stream
- [ ]Generate binary numbers from 1 to N
- [ ]Reverse first K elements of Queue
- [ ]Sliding Window Maximum

Advanced level

- [ ]LRU Cache
- [ ]Rotten Oranges
- [ ]Shortest Path in a Binary Maze
- [ ]Top K Frequent Elements
- [ ]Task Scheduler

# 21. Test your understanding

Java Queue quiz

0/5 answered

1. Which Queue implementation uses a binary heap internally?

LinkedList

ArrayDeque

PriorityQueue

ConcurrentLinkedQueue

2. Which queue has zero internal storage capacity?

ArrayBlockingQueue

SynchronousQueue

LinkedBlockingQueue

PriorityBlockingQueue

3. Which implementation is best for a normal single-threaded FIFO queue?

ArrayDeque

PriorityBlockingQueue

DelayQueue

SynchronousQueue

4. Which method waits until an element is received by another thread?

offer()

peek()

transfer()

poll()

5. Which implementation supports both ends and concurrent access?

PriorityQueue

ConcurrentLinkedDeque

ArrayBlockingQueue

DelayQueue

 Check answers

## My recommended learning order

If your goal is Java developer interviews and DSA, learn in this sequence:

1. Queue interface and its methods.
2. LinkedList and ArrayDeque.
3. PriorityQueue and Heap.
4. Deque and Circular Queue.
5. BlockingQueue and its implementations.
6. Concurrent queues and multithreading.
7. Queue-based DSA problems.

Most important: Understand `ArrayDeque`, `PriorityQueue`, `LinkedList`, `ArrayBlockingQueue`, and `LinkedBlockingQueue` thoroughly. These give you a strong foundation for Java interviews.

---
# Complete Collection Framework Classification Chart

In Java, the Collection Framework can be classified based on its **data structure, ordering, duplication, synchronization, blocking behavior, capacity, and concurrency support**.

One important distinction: **Blocking, non-blocking, bounded, unbounded, and concurrent** are not five mutually exclusive collection types. They describe different characteristics of collections and concurrent data structures.

## 1. Complete classification chart

| Category | Type | Main characteristics | Java classes / interfaces |
| --- | --- | --- | --- |
| **Blocking** | Blocking Queue | Thread waits if queue is empty or full | `ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `DelayQueue`, `SynchronousQueue`, `LinkedTransferQueue` |
| **Non-blocking** | Non-blocking Queue | Operations generally do not wait for another thread to make progress | `ConcurrentLinkedQueue`, `ConcurrentLinkedDeque` |
| **Bounded** | Fixed capacity | Maximum capacity is fixed | `ArrayBlockingQueue`, `SynchronousQueue` |
| **Bounded** | Capacity-limited | Has a specified maximum capacity | `LinkedBlockingQueue` (when capacity is specified) |
| **Unbounded** | No practical fixed capacity | Can grow dynamically, subject to memory and implementation limits | `PriorityBlockingQueue`, `DelayQueue`, `ConcurrentLinkedQueue`, `ConcurrentLinkedDeque` |
| **Concurrent** | Thread-safe collections | Designed for concurrent access by multiple threads | `ConcurrentHashMap`, `ConcurrentSkipListMap`, `ConcurrentLinkedQueue`, `CopyOnWriteArrayList` |
| **Concurrent** | Blocking concurrent collections | Thread-safe collections with waiting operations | `BlockingQueue`, `BlockingDeque` implementations |
| **Concurrent** | Non-blocking concurrent collections | Thread-safe collections with non-blocking operations | `ConcurrentLinkedQueue`, `ConcurrentLinkedDeque` |

## 2. Blocking collections

Blocking collections make a thread wait when a particular operation cannot proceed immediately.

| Collection | Blocking or waiting condition | Bounded / Unbounded | Ordering |
| --- | --- | --- | --- |
| `ArrayBlockingQueue` | Waits when full or empty | Bounded | FIFO |
| `LinkedBlockingQueue` | Waits when full or empty | Bounded or unbounded (depending on capacity) | FIFO |
| `PriorityBlockingQueue` | Waits when empty during retrieval | Unbounded | Priority |
| `DelayQueue` | Waits until an element's delay expires | Unbounded | Delay-based |
| `SynchronousQueue` | Waits until another thread receives or supplies an element | Zero-capacity handoff | No storage ordering guarantee |
| `LinkedTransferQueue` | Supports waiting transfer operations | Unbounded | FIFO |

## 3. Non-blocking collections

Non-blocking concurrent collections do not require threads to wait for another thread to perform an operation.

| Collection | Type | Bounded / Unbounded | Ordering | Thread-safe |
| --- | --- | --- | --- | --- |
| `ConcurrentLinkedQueue` | Queue | Unbounded | FIFO | Yes |
| `ConcurrentLinkedDeque` | Deque | Unbounded | Double-ended | Yes |

## 4. Bounded collections

Bounded collections have a specified maximum capacity.

| Collection | Maximum capacity | Blocking? | Thread-safe? |
| --- | --- | --- | --- |
| `ArrayBlockingQueue` | Fixed | Yes | Yes |
| `LinkedBlockingQueue` | Configurable | Yes | Yes |
| `SynchronousQueue` | 0 stored elements | Yes | Yes |
| `ArrayDeque` | No fixed capacity limit | No | No |
| `PriorityQueue` | No fixed capacity limit | No | No |

## 5. Unbounded collections

Unbounded collections do not have a fixed application-level maximum capacity, although they are ultimately limited by available memory and implementation constraints.

| Collection | Type | Blocking? | Thread-safe? |
| --- | --- | --- | --- |
| `PriorityBlockingQueue` | Priority Queue | Yes, when empty | Yes |
| `DelayQueue` | Delay Queue | Yes, when no element is available | Yes |
| `LinkedBlockingQueue` | FIFO Queue | Yes | Yes |
| `ConcurrentLinkedQueue` | FIFO Queue | No | Yes |
| `ConcurrentLinkedDeque` | Deque | No | Yes |
| `LinkedTransferQueue` | Transfer Queue | Only for waiting transfer operations | Yes |
| `PriorityQueue` | Priority Queue | No | No |
| `LinkedList` | List / Deque | No | No |

## 6. Concurrent collections

Concurrent collections are designed to support multiple threads accessing and modifying collections safely.

| Collection | Interface / Type | Blocking / Non-blocking | Bounded / Unbounded |
| --- | --- | --- | --- |
| `ConcurrentHashMap` | Concurrent Map | Non-blocking operations (generally) | Unbounded |
| `ConcurrentSkipListMap` | Concurrent Sorted Map | Non-blocking operations (generally) | Unbounded |
| `ConcurrentSkipListSet` | Concurrent Sorted Set | Non-blocking operations (generally) | Unbounded |
| `CopyOnWriteArrayList` | Concurrent List | Non-blocking operations (generally) | Unbounded |
| `CopyOnWriteArraySet` | Concurrent Set | Non-blocking operations (generally) | Unbounded |
| `ConcurrentLinkedQueue` | Concurrent Queue | Non-blocking | Unbounded |
| `ConcurrentLinkedDeque` | Concurrent Deque | Non-blocking | Unbounded |
| `ArrayBlockingQueue` | Blocking Queue | Blocking | Bounded |
| `LinkedBlockingQueue` | Blocking Queue | Blocking | Bounded or unbounded |
| `PriorityBlockingQueue` | Blocking Queue | Blocking retrieval | Unbounded |
| `DelayQueue` | Blocking Queue | Blocking retrieval | Unbounded |
| `SynchronousQueue` | Blocking Queue | Blocking handoff | Zero capacity |
| `LinkedTransferQueue` | Transfer Queue | Supports blocking transfer | Unbounded |

## 7. Quick revision chart

(Important for interviews and exams)

| Feature | Blocking | Non-blocking |
| --- | --- | --- |
| Thread waiting | Can wait | Does not wait for another thread to make progress |
| Empty queue | Retrieval may wait | Retrieval returns immediately |
| Full queue | Insertion may wait | Depends on implementation; concurrent linked queues grow |
| Thread-safe | Yes, for these concurrent implementations | Yes, for these concurrent implementations |
| Examples | `ArrayBlockingQueue`, `LinkedBlockingQueue` | `ConcurrentLinkedQueue`, `ConcurrentLinkedDeque` |

| Feature | Bounded | Unbounded |
| --- | --- | --- |
| Capacity | Fixed maximum | No fixed application-level maximum |
| Memory usage | Capacity-limited | Can grow with elements |
| Full condition | Can occur | No fixed capacity-full condition |
| Examples | `ArrayBlockingQueue` | `PriorityBlockingQueue` |

## 8. Important Java interfaces hierarchy

| Interface | Purpose | Important implementations |
| --- | --- | --- |
| `Collection` | Root collection interface | List, Set, Queue |
| `List` | Ordered elements, duplicates allowed | ArrayList, LinkedList, Vector |
| `Set` | Unique elements | HashSet, LinkedHashSet, TreeSet |
| `Queue` | Queue-based processing | PriorityQueue, LinkedList |
| `Deque` | Double-ended queue | ArrayDeque, LinkedList |
| `BlockingQueue` | Queue with blocking operations | ArrayBlockingQueue, LinkedBlockingQueue |
| `BlockingDeque` | Double-ended blocking queue | LinkedBlockingDeque |
| `ConcurrentMap` | Thread-safe map operations | ConcurrentHashMap |
| `NavigableMap` | Sorted map with navigation operations | TreeMap, ConcurrentSkipListMap |
| `NavigableSet` | Sorted set with navigation operations | TreeSet, ConcurrentSkipListSet |

**Note****:** `Map` is part of the Java Collections Framework but does not extend the `Collection` interface.

## 9. Most important differences to remember

- **Blocking****:** A thread can wait until an operation becomes possible.
- **Non-blocking****:** A thread does not wait for another thread to make progress.
- **Bounded****:** Has a maximum capacity.
- **Unbounded****:** Does not have a fixed maximum capacity.
- **Concurrent****:** Supports safe access by multiple threads.

For example:

| Collection | Blocking | Bounded | Concurrent |
| --- | --- | --- | --- |
| `ArrayBlockingQueue` | Yes | Yes | Yes |
| `LinkedBlockingQueue` | Yes | Configurable | Yes |
| `PriorityBlockingQueue` | Yes | No | Yes |
| `ConcurrentLinkedQueue` | No | No | Yes |
| `ConcurrentHashMap` | No | No | Yes |
| `ArrayList` | No | No | No |
| `HashMap` | No | No | No |

**Interview tip****:** Remember that blocking and bounded are independent properties. For example, `PriorityBlockingQueue` is blocking but unbounded, while `ArrayBlockingQueue` is both blocking and bounded.
