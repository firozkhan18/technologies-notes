# Queue and Deque Family in Java

In Java, Queue and Deque are interfaces in the Java Collections Framework used to store and process elements in a particular order.

## 1. Queue in Java

A Queue generally follows the FIFO (First In, First Out) principle — the element inserted first is removed first.

Queue (FIFO)

## 10

## 20

## 30

Remove

Front → 10, 20, 30 ← Rear

The first element inserted (`10`) is the first element removed.

### Queue interface methods

| Method | Description |
| --- | --- |
| `add(e)` | Inserts an element; throws an exception if it cannot be added |
| `offer(e)` | Inserts an element; returns `false` if unsuccessful |
| `remove()` | Removes and returns the head; throws an exception if empty |
| `poll()` | Removes and returns the head; returns `null` if empty |
| `element()` | Retrieves the head without removing it; throws an exception if empty |
| `peek()` | Retrieves the head without removing it; returns `null` if empty |

### Example

java

```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> q = new LinkedList<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q); // [10, 20, 30]
        System.out.println(q.peek()); // 10

        System.out.println(q.poll()); // 10
        System.out.println(q); // [20, 30]
    }
}
```

## 2. Deque in Java

Deque stands for Double-Ended Queue. It allows insertion and deletion from both ends: the front and the rear.

Deque (Double-Ended Queue)

## 10 | 20 | 30

Front operations

Rear operations

Insert or remove at either end.

### Deque interface methods

| Front | Rear |
| --- | --- |
| `addFirst(e)` | `addLast(e)` |
| `offerFirst(e)` | `offerLast(e)` |
| `removeFirst()` | `removeLast()` |
| `pollFirst()` | `pollLast()` |
| `getFirst()` | `getLast()` |
| `peekFirst()` | `peekLast()` |

- `addFirst()` inserts at the front.
- `addLast()` inserts at the rear.
- `pollFirst()` removes from the front.
- `pollLast()` removes from the rear.

### Example

java

```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> dq = new ArrayDeque<>();

        dq.addFirst(20);
        dq.addFirst(10);
        dq.addLast(30);

        System.out.println(dq); // [10, 20, 30]

        dq.pollFirst();
        System.out.println(dq); // [20, 30]

        dq.pollLast();
        System.out.println(dq); // [20]
    }
}
```

## 3. Queue and Deque family hierarchy

Iterable

Collection

### Queue (interface)

### Deque (interface)

Common implementations

ArrayDeque

Resizable array

LinkedList

Doubly linked list

PriorityQueue

Priority-based ordering

ConcurrentLinkedDeque

Concurrent deque

The hierarchy can be understood as:

text

```
Iterable (interface)
    └── Collection (interface)
          └── Queue (interface)
                ├── Deque (interface)
                │ ├── ArrayDeque (class)
                │ ├── LinkedList (class)
                │ └── ConcurrentLinkedDeque (class)
                │
                ├── PriorityQueue (class)
                ├── LinkedList (class)
                └── ConcurrentLinkedQueue (class)
```

Note: `LinkedList` implements both `Queue` and `Deque`, while `ArrayDeque` implements `Deque`. `PriorityQueue` is a separate implementation of `Queue`, not `Deque`.

## 4. Important classes in the Queue family

| Class | Ordering | Main use |
| --- | --- | --- |
| `LinkedList` | FIFO when used as a queue | General-purpose queue or deque |
| `ArrayDeque` | FIFO as a queue; both ends as a deque | Efficient queue, deque, and stack |
| `PriorityQueue` | Priority order | Process the highest- or lowest-priority element first |
| `ConcurrentLinkedQueue` | FIFO | Thread-safe, non-blocking queue |
| `ConcurrentLinkedDeque` | Both ends | Thread-safe, non-blocking deque |
| `ArrayBlockingQueue` | FIFO by default | Bounded queue for producer-consumer tasks |
| `LinkedBlockingQueue` | FIFO by default | Blocking producer-consumer queue |

Important: `PriorityQueue` does not follow ordinary FIFO order. By default, the smallest element according to natural ordering is at the head.

## 5. Queue vs Deque vs Stack

| Feature | Queue | Deque | Stack |
| --- | --- | --- | --- |
| Principle | Usually FIFO | Both ends supported | LIFO |
| Insert | Rear | Front or rear | Top |
| Remove | Front | Front or rear | Top |
| Java type | `Queue` | `Deque` | Legacy `Stack` class |
| Modern choice | `ArrayDeque` or another suitable queue | `ArrayDeque` | `ArrayDeque` |

A `Deque` can also be used as a stack:

java

```
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop()); // 30
System.out.println(stack.pop()); // 20
```

Here, `push()` inserts at the front and `pop()` removes from the front, giving LIFO behavior.

## 6. Quick practice quiz

1. Which principle does a normal queue follow?

LIFO

FIFO

Random order

2. Which interface allows insertion and deletion at both ends?

List

Set

Deque

3. What does `poll()` return when a queue is empty?

`null`

Throws an exception

`0`

 Check answers

Interview tip: Remember the core differences: `Queue` processes elements from the head, `Deque` supports both ends, and `PriorityQueue` processes elements according to priority. For most single-threaded queue, deque, and stack tasks, `ArrayDeque` is a good starting choice.

---
All Queue Classes in Java
Java provides several Queue implementations in the Java Collections Framework. They differ in ordering, thread safety, capacity, and performance.

1. Complete Queue family hierarchy
Iterable

Collection

Queue
Deque

Double-ended queue

ArrayDeque

LinkedList

ConcurrentLinkedDeque

Other Queues

FIFO, priority, blocking

PriorityQueue

ConcurrentLinkedQueue

ArrayBlockingQueue

LinkedBlockingQueue

PriorityBlockingQueue

DelayQueue

SynchronousQueue

LinkedTransferQueue

This covers the principal general-purpose and concurrent queue classes. The JDK also has specialized implementations and abstract base classes.

2. All important Queue implementations
A. Non-blocking, single-threaded queues
A Deep Dive into ArrayDeque: Design, Implementation, and Source Code Analysis | by Umesh Kumar Yadav | CodeTutorials | Feb, 2026 | Medium

1. ArrayDeque

Resizable-array implementation of Deque.

Supports insertion and removal at both ends.

Can be used as a queue, deque, or stack.

Does not allow null elements.

java
Queue<Integer> q = new ArrayDeque<>();
LinkedList in Java - Scientech Easy

2. LinkedList

Doubly linked-list implementation.

Implements List, Queue, and Deque.

Supports null elements.

Uses more memory per element than an array-based deque.

java
Queue<Integer> q = new LinkedList<>();
Heaps & Priority Queues. The heart of Graph Algorithms. | by Aditya Agrawal | Programming Club, NIT Raipur | Medium

3. PriorityQueue

Uses a heap to order elements by priority.

By default, the smallest element is removed first.

Does not guarantee FIFO ordering among elements with equal priority.

Does not allow null.

java
Queue<Integer> q = new PriorityQueue<>();
B. Thread-safe concurrent queues
These are useful when multiple threads need to exchange or process elements.

Class

Main behavior

Capacity

ConcurrentLinkedQueue

FIFO, non-blocking

Unbounded

ConcurrentLinkedDeque

Operations at both ends, non-blocking

Unbounded

ArrayBlockingQueue

FIFO, blocking operations available

Bounded

LinkedBlockingQueue

FIFO, blocking operations available

Bounded by default to a very large limit

PriorityBlockingQueue

Priority-based, blocking retrieval

Unbounded

DelayQueue

Elements become available after their delay expires

Unbounded

SynchronousQueue

Each insertion waits for a corresponding removal

No storage capacity

LinkedTransferQueue

Can transfer elements directly to waiting consumers

Unbounded

Example:

java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {
        BlockingQueue<Integer> q =
                new ArrayBlockingQueue<>(5);

        q.offer(10);
        q.offer(20);

        System.out.println(q.poll()); // 10
    }
}
ArrayBlockingQueue has a fixed capacity of five elements here. Its put() and take() methods can block when the queue is full or empty, respectively.

3. Comparison of all major queues
Queue

Ordering

Thread-safe?

Allows null?

ArrayDeque

FIFO when used as a queue

No

No

LinkedList

FIFO when used as a queue

No

Yes

PriorityQueue

Priority

No

No

ConcurrentLinkedQueue

FIFO

Yes

No

ConcurrentLinkedDeque

Both ends

Yes

No

ArrayBlockingQueue

FIFO

Yes

No

LinkedBlockingQueue

FIFO

Yes

No

PriorityBlockingQueue

Priority

Yes

No

DelayQueue

Delay expiration

Yes

No

SynchronousQueue

Direct handoff

Yes

No

LinkedTransferQueue

FIFO-style transfer queue

Yes

No

4. Other Queue-related classes and interfaces
BlockingQueue — interface for queues with blocking operations.

BlockingDeque — interface for blocking double-ended queues.

TransferQueue — interface that supports transferring elements directly to consumers.

AbstractQueue — skeletal implementation of the Queue interface.

AbstractSequentialList — a list base class, not a queue class, though LinkedList extends it.

PriorityQueue and PriorityBlockingQueue — priority-based queues, not FIFO queues.

5. Which queue should you use?
Requirement

Recommended class

Normal FIFO queue

ArrayDeque

Stack using modern Java collections

ArrayDeque

Insert/remove at both ends

ArrayDeque

Priority-based processing

PriorityQueue

Producer-consumer with a fixed capacity

ArrayBlockingQueue

Producer-consumer with a flexible capacity

LinkedBlockingQueue

Non-blocking concurrent FIFO processing

ConcurrentLinkedQueue

Concurrent priority processing

PriorityBlockingQueue

Schedule tasks after a delay

DelayQueue

Direct handoff between threads

SynchronousQueue

For Java interviews, learn these first: ArrayDeque, LinkedList, PriorityQueue, ArrayBlockingQueue, LinkedBlockingQueue, PriorityBlockingQueue, ConcurrentLinkedQueue, and DelayQueue.

---

Queues in Java — Complete Guide
In Java, a Queue is a data structure used to store elements for processing in a particular order. Queues are part of the Java Collections Framework and are commonly used in task scheduling, messaging systems, BFS traversal, multithreading, and caching.

To understand all queues in Java properly, we need to cover three things for each one:

Purpose — When and why to use it.

Internal working — How elements are stored, inserted, removed, and organized.

Java implementation — Which class to use and how its methods work.

1. Queue hierarchy in Java
**Queue
LinkedList

Linked-node implementation

Queue + Deque

PriorityQueue

Binary min-heap by default

Priority-based removal

ArrayDeque

Resizable circular array

Queue + Deque

BlockingQueue

Interface for concurrency

Producer-consumer

BlockingQueue implementations include ArrayBlockingQueue, LinkedBlockingQueue, PriorityBlockingQueue, DelayQueue, and SynchronousQueue. ConcurrentLinkedQueue is another important concurrent queue.

The Queue interface itself does not force every implementation to use FIFO. For example, PriorityQueue removes elements according to priority, while Deque allows operations at both ends.

2. Basic queue working (FIFO)
FIFO means First In, First Out — the element inserted first is normally removed first.

Example: insert 10, 20, and 30

10
Front

20
30
Rear

Insert at rear; remove from front.

After poll(), the element 10 is removed, leaving 20 and 30.

java
Queue<Integer> queue = new LinkedList<>();

queue.offer(10);
queue.offer(20);
queue.offer(30);

System.out.println(queue.peek()); // 10
System.out.println(queue.poll()); // 10
System.out.println(queue);        // [20, 30]
offer(e) — inserts an element; returns false if insertion is rejected.

poll() — removes and returns the front element; returns null if empty.

peek() — returns the front element without removing it; returns null if empty.

add(e) — inserts an element but may throw an exception if insertion fails.

remove() — removes the front element but throws an exception if empty.

element() — reads the front element but throws an exception if empty.

For most queue code, prefer offer(), poll(), and peek() because they provide predictable return values for full or empty queues.

3. ArrayDeque — resizable array-based queue
Best default for a normal FIFO queue
ArrayDeque implements the Deque interface, which supports insertion and removal from both ends. It is usually a great choice for a single-threaded queue or stack.

Internal working
Internally, it uses a resizable circular array. It tracks the positions of the first and last elements and wraps around to reuse available array positions.

Conceptual circular buffer

40
0

50
1

—
2

20
3

30
4

Illustration only: the logical queue starts at 20 and continues through 30, 40, 50. The next insertion can wrap around to an available slot.

When inserting an element:

The implementation calculates the next available array position.

It stores the element there.

It updates the relevant position and size information.

If capacity is exhausted, it allocates a larger array and relocates the elements.

When removing an element, it reads the element at the front, clears the old slot, and advances the front position, wrapping around when necessary.

Code
java
import java.util.ArrayDeque;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> q = new ArrayDeque<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q.poll()); // 10
        System.out.println(q.peek()); // 20
        System.out.println(q);        // [20, 30]
    }
}
Time complexity
Operation

Complexity

offer()

Amortized O(1)

poll()

O(1)

peek()

O(1)

Search by value

O(n)

Purpose: task processing, BFS, undo/redo support, and stack operations.

Important: ArrayDeque is not thread-safe and does not allow null elements.

4. LinkedList — linked-node queue
LinkedList implements both Queue and Deque, and also implements List.

Internal working
It uses a doubly linked list. Each node contains three pieces of information:

The element itself.

A reference to the previous node.

A reference to the next node.

Doubly linked nodes

10
Node 1

20
Node 2

30
Node 3

Each node links to its neighbors. The list keeps references to the first and last nodes.

When you call offer(40), Java creates a new node and links it after the last node. When you call poll(), it removes the first node and updates the new first node's previous reference.

Code
java
Queue<String> q = new LinkedList<>();

q.offer("A");
q.offer("B");
q.offer("C");

System.out.println(q.poll()); // A
System.out.println(q);        // [B, C]
Complexity
Operation

Complexity

Insert at tail

O(1)

Remove from head

O(1)

Peek at head

O(1)

Search by value

O(n)

Purpose: a queue when you also need linked-list or deque operations.

ArrayDeque vs LinkedList: for ordinary queue usage, prefer ArrayDeque in most cases. It generally has better memory locality and less per-element overhead. LinkedList is useful when its list-specific behavior is needed. Neither is thread-safe by default.

5. PriorityQueue — priority-based queue
Unlike a normal FIFO queue, a PriorityQueue removes elements according to their priority, not their insertion order.

By default, Java uses natural ordering, so the smallest element is removed first. You can change the ordering using a Comparator.

Internal working: binary heap
A PriorityQueue is backed by a resizable array representing a binary heap. With the default ordering, it is a min-heap.

The smallest element is at the root, which is the first array position. Each parent is less than or equal to its children.

5
10
20
Conceptual min-heap: the root contains the minimum value.

How insertion works
Suppose you insert 20, 10, and 5.

Insert the new element at the end of the heap array.

Compare it with its parent.

If it is smaller than its parent, swap them.

Continue moving upward until the heap property is restored.

This process is called sift-up or heapify-up.

How removal works
When you call poll():

Remove the root element, which is the minimum.

Move the last element to the root.

Compare it with its children.

Swap it with the smaller child when needed.

Continue moving downward until the heap property is restored.

This is called sift-down or heapify-down.

Code
java
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();

        pq.offer(30);
        pq.offer(10);
        pq.offer(20);
        pq.offer(5);

        while (!pq.isEmpty()) {
            System.out.println(pq.poll());
        }
    }
}
Output:

text
5
10
20
30
To remove the largest element first:

java
PriorityQueue<Integer> pq =
    new PriorityQueue<>(Comparator.reverseOrder());

pq.offer(10);
pq.offer(30);
pq.offer(20);

System.out.println(pq.poll()); // 30
Remember to import java.util.Comparator or use import java.util.*;.

Complexity
Operation

Complexity

offer()

O(log n)

poll()

O(log n)

peek()

O(1)

contains()

O(n)

Purpose: scheduling by priority, shortest-path algorithms such as Dijkstra's algorithm, top-K problems, and merging sorted streams.

Important: iterating over a PriorityQueue does not guarantee sorted output. Repeatedly calling poll() gives you elements in priority order. Equal-priority elements are not guaranteed to follow FIFO order.

6. Deque — double-ended queue
Deque is an interface, not a concrete implementation. Its name means double-ended queue.

It allows insertion, removal, and inspection at both the front and the rear. It can behave as either a FIFO queue or a LIFO stack.

Internal working
The interface defines the available operations, while its implementation determines how elements are stored. For example, ArrayDeque uses a circular array, whereas LinkedList uses linked nodes.

Insert front

Remove front

A
B
C
D
Remove rear

Insert rear

Code: use it as a queue
java
Deque<Integer> deque = new ArrayDeque<>();

deque.offerLast(10);
deque.offerLast(20);
deque.offerLast(30);

System.out.println(deque.pollFirst()); // 10
System.out.println(deque);             // [20, 30]
Code: use it as a stack
java
Deque<Integer> stack = new ArrayDeque<>();

stack.push(10);
stack.push(20);
stack.push(30);

System.out.println(stack.pop()); // 30
Purpose: BFS, stack operations, sliding-window algorithms, and algorithms that need access to both ends.

Use Deque when your code needs both queue and stack operations without requiring a separate stack data structure.

7. BlockingQueue — queue for multithreading
BlockingQueue is an interface in java.util.concurrent. It is designed for communication between multiple threads, especially producer-consumer systems.

A normal queue does not automatically make a thread wait when it is empty or full. A blocking queue can.

Internal working
Imagine two threads:

Producer: generates tasks and inserts them into a queue.

Consumer: retrieves tasks and processes them.

If the queue is empty, a consumer calling take() waits until an element becomes available. If a bounded queue is full, a producer calling put() waits until space becomes available.

Producer thread

Generates tasks

BlockingQueue

Task A

Task B

Task C

Coordinates waiting and queue access

Consumer thread

Processes tasks

The implementation manages concurrent access using its own synchronization mechanisms. Depending on the implementation, this may involve locks, conditions, atomic operations, or other concurrency techniques.

Four important method types
Method

When queue is full/empty

put(e)

Waits if full

take()

Waits if empty

offer(e)

Returns false if it cannot insert immediately

poll()

Returns null if no element is available immediately

Timed variants are also available, such as offer(e, timeout, unit) and poll(timeout, unit).

Code: producer-consumer example
java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {
        BlockingQueue<String> queue =
            new ArrayBlockingQueue<>(2);

        Thread producer = new Thread(() -> {
            try {
                queue.put("Task 1");
                queue.put("Task 2");
                queue.put("Task 3");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                while (true) {
                    String task = queue.take();
                    System.out.println("Processing: " + task);

                    if (task.equals("Task 3")) {
                        break;
                    }
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        consumer.start();
        producer.start();
    }
}
Here, the queue capacity is two. If the producer fills it, the next put() waits until the consumer removes an element. The consumer's take() waits if there are no tasks to process.

The exact printed order of processing may vary with thread scheduling, but the consumer retrieves tasks in FIFO order.

Purpose: thread pools, background job processing, message pipelines, and producer-consumer architectures.

8. All major BlockingQueue implementations
The BlockingQueue interface has several implementations. Each one is designed for a different pattern.

8.1 ArrayBlockingQueue
Fixed capacity
Internal structure: a fixed-size circular array, with synchronization to coordinate concurrent producers and consumers.

java
BlockingQueue<Integer> q = new ArrayBlockingQueue<>(3);

q.put(10);
q.put(20);
q.put(30);

// Queue is full; another put() waits.
System.out.println(q.take()); // 10
Capacity is fixed when the queue is created.

put() waits when full; take() waits when empty.

Optional fairness configuration can influence which waiting thread gets access first.

Useful when you want to control memory usage and apply backpressure.

8.2 LinkedBlockingQueue
Linked nodes
Internal structure: a linked-node queue with an optional capacity limit. If no capacity is supplied, its practical maximum is very large (Integer.MAX_VALUE), not a sensible workload limit for every application.

java
BlockingQueue<String> q = new LinkedBlockingQueue<>(100);

q.offer("Email");
q.offer("Report");

System.out.println(q.take()); // Email
Can be bounded or effectively unbounded.

Uses separate producer-side and consumer-side locks in its standard implementation, along with shared state to coordinate access.

Useful for task queues and producer-consumer pipelines.

Prefer an explicit capacity when you need predictable memory consumption.

8.3 PriorityBlockingQueue
Internal structure: a thread-safe priority queue backed by a binary heap.

java
BlockingQueue<Integer> q = new PriorityBlockingQueue<>();

q.offer(30);
q.offer(10);
q.offer(20);

System.out.println(q.take()); // 10
Removes elements according to priority, not insertion order.

take() waits when the queue is empty.

It is logically unbounded, so put() generally does not wait for space.

Useful for concurrent priority-based task scheduling.

8.4 DelayQueue
Internal structure: a priority-heap-based blocking queue of elements implementing Delayed.

An element becomes eligible for retrieval only after its delay expires. The queue orders elements by their remaining delay.

java
import java.util.concurrent.*;

class DelayedTask implements Delayed {
    private final long readyAt;
    private final String name;

    DelayedTask(String name, long delayMs) {
        this.name = name;
        this.readyAt = System.nanoTime()
                     + TimeUnit.MILLISECONDS.toNanos(delayMs);
    }

    public long getDelay(TimeUnit unit) {
        return unit.convert(
            readyAt - System.nanoTime(),
            TimeUnit.NANOSECONDS
        );
    }

    public int compareTo(Delayed other) {
        return Long.compare(
            getDelay(TimeUnit.NANOSECONDS),
            other.getDelay(TimeUnit.NANOSECONDS)
        );
    }

    public String toString() {
        return name;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        DelayQueue<DelayedTask> q = new DelayQueue<>();

        q.put(new DelayedTask("Run later", 2000));

        System.out.println(q.take()); // After its delay expires
    }
}
take() waits until an eligible element is available.

Useful for delayed jobs, timeout handling, and expiration-based processing.

Delays control eligibility, not an exact guarantee of execution time.

8.5 SynchronousQueue
Internal structure: a rendezvous mechanism rather than a conventional queue holding a backlog of elements. It has zero capacity.

java
BlockingQueue<String> q = new SynchronousQueue<>();

Thread producer = new Thread(() -> {
    try {
        q.put("Hello");
        System.out.println("Transferred");
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

Thread consumer = new Thread(() -> {
    try {
        Thread.sleep(1000);
        System.out.println(q.take());
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

consumer.start();
producer.start();
A producer's put() must rendezvous with a consumer's retrieval.

There is no capacity for storing elements while waiting.

Useful for direct handoffs between threads, including certain executor designs.

8.6 LinkedTransferQueue
Internal structure: a linked-node concurrent queue with additional transfer operations.

java
TransferQueue<String> q = new LinkedTransferQueue<>();

Thread consumer = new Thread(() -> {
    try {
        System.out.println(q.take());
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

consumer.start();

try {
    q.transfer("Urgent message");
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
}
Supports ordinary queue operations and transfer(e).

transfer(e) waits until a consumer receives the element.

Can also queue elements without immediately waiting for a consumer.

Useful when producers sometimes need confirmation that a consumer actually received their item.

The TransferQueue interface extends BlockingQueue.

9. ConcurrentLinkedQueue — non-blocking concurrent queue
This is another important queue, although it does not implement BlockingQueue.

Internal structure: a linked-node FIFO queue designed for concurrent access. Its standard implementation uses compare-and-set (CAS) atomic operations to coordinate changes without conventional blocking locks around every queue operation.

java
import java.util.concurrent.ConcurrentLinkedQueue;

public class Main {
    public static void main(String[] args) {
        ConcurrentLinkedQueue<Integer> q =
            new ConcurrentLinkedQueue<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q.poll()); // 10
        System.out.println(q.peek()); // 20
    }
}
Multiple threads can safely insert and remove elements.

Operations do not wait for the queue to become non-empty or for space to become available.

It is unbounded in the API's capacity model, so applications should still manage workload growth.

poll() returns null when no element is available at that moment.

Purpose: high-concurrency task pipelines and shared work queues when blocking behavior is not needed.

ConcurrentLinkedQueue vs BlockingQueue
Feature

ConcurrentLinkedQueue

BlockingQueue

Thread-safe

Yes

Yes

Waits when empty

No

take() can wait

Waits when full

No capacity limit

Depends on implementation

Storage

Linked nodes

Depends on implementation

Best for

Non-blocking access

Producer-consumer coordination

10. LinkedBlockingDeque — blocking double-ended queue
LinkedBlockingDeque implements BlockingDeque, allowing multiple threads to insert and remove elements at both ends while supporting blocking operations.

Internal working
It uses a doubly linked list with synchronization to coordinate access. It can have a specified capacity or use a very large default capacity.

java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        BlockingDeque<Integer> dq = new LinkedBlockingDeque<>(3);

        dq.putFirst(10);
        dq.putLast(20);
        dq.putFirst(5);

        System.out.println(dq.takeFirst()); // 5
        System.out.println(dq.takeLast());  // 20
    }
}
Purpose: work-stealing-style designs, concurrent pipelines that need both ends, and producer-consumer systems where tasks may be inserted or removed from either end.

Note that a deque supports operations from both ends, but this does not automatically implement a complete work-stealing algorithm.

11. Other queue concepts you should know
Not every commonly discussed queue is a separate Java class. Some are data-structure patterns you can implement using Java's existing classes.

Circular queue
A circular queue treats the end of an array as connected to its beginning. When the rear reaches the last index, the next insertion can use an available slot at index zero.

Purpose: fixed-size buffers and memory-efficient queue implementations.

Java example: ArrayDeque uses a circular-array strategy internally; ArrayBlockingQueue also uses a circular array.

Benefit: reuses freed array positions instead of shifting all elements after every removal.

Bounded queue
A bounded queue has a maximum capacity.

Purpose: prevent unlimited memory growth and apply backpressure.

Example: new ArrayBlockingQueue<>(100).

In a blocking implementation, put() can wait for space; offer() can reject the insertion immediately.

Unbounded queue
An unbounded queue has no practical fixed capacity limit imposed by its queue API.

Purpose: buffering workloads that can grow dynamically.

Examples: PriorityQueue, ConcurrentLinkedQueue, PriorityBlockingQueue, and LinkedBlockingQueue with its default capacity.

Caution: unbounded does not mean infinite memory. A producer that continually outpaces consumers can cause memory pressure.

LIFO queue
LIFO means Last In, First Out. This is stack behavior rather than ordinary FIFO queue behavior.

java
Deque<String> stack = new ArrayDeque<>();

stack.push("A");
stack.push("B");
stack.push("C");

System.out.println(stack.pop()); // C
System.out.println(stack.pop()); // B
Purpose: depth-first search, expression evaluation, undo operations, and backtracking.

Use Deque with ArrayDeque for stack behavior rather than the legacy Stack class in most new code.

12. Complete comparison of Java queue implementations
Implementation

Internal structure

Ordering

Thread-safe?

ArrayDeque

Resizable circular array

FIFO when used as a queue

No

LinkedList

Doubly linked list

FIFO when used as a queue

No

PriorityQueue

Binary heap

Priority-based

No

ArrayBlockingQueue

Fixed circular array

FIFO

Yes; blocking

LinkedBlockingQueue

Linked nodes

FIFO

Yes; blocking

PriorityBlockingQueue

Binary heap

Priority-based

Yes; blocking

DelayQueue

Priority heap

Delay-based

Yes; blocking

SynchronousQueue

Handoff mechanism

Direct handoff

Yes; blocking

LinkedTransferQueue

Concurrent linked nodes

FIFO queue semantics

Yes; blocking/transfer

ConcurrentLinkedQueue

Concurrent linked nodes

FIFO

Yes; non-blocking

LinkedBlockingDeque

Doubly linked nodes

Operations at both ends

Yes; blocking

These structures and interfaces are documented in the official Java Queue API  and Java collections learning guide .


Oracle Docs
+1
13. Which queue should you use?
Use this quick guide when choosing a queue for an actual Java application.

What are you trying to achieve?

simple Simple FIFO queue
Priority-based processing
Fixed-capacity buffer
Producer-consumer pipeline
Concurrent, non-blocking access
Execute tasks after a delay
Stack (LIFO) operations
ArrayDeque
Efficient default for ordinary FIFO processing in a single thread.
Queue<Task> queue = new ArrayDeque<>();

Copy code
14. Interview questions to prepare
What is the difference between Queue and Deque?

Why is ArrayDeque usually preferred over LinkedList for a normal queue?

How does a PriorityQueue maintain the minimum element at its root?

What is the difference between poll() and remove()?

What is the difference between peek() and element()?

How does BlockingQueue help implement the producer-consumer pattern?

What is the difference between ArrayBlockingQueue and LinkedBlockingQueue?

Why does PriorityBlockingQueue not block when it reaches a certain size?

What is the difference between ConcurrentLinkedQueue and LinkedBlockingQueue?

What is the difference between FIFO, LIFO, and priority-based ordering?

The most important takeaway: learn ArrayDeque, PriorityQueue, BlockingQueue, and ConcurrentLinkedQueue first. Together, they cover the majority of queue-related problems in Java data structures, interviews, and concurrent applications.

---


Firoz Khan <mr.firozkhan1980@gmail.com>
Sun, Oct 25, 6:57 AM
to me

# Top 10 Java Queue Interview Questions — Answers with Internal Working

These are important Java Collections Framework interview questions. For each question, let's understand the definition, internal working, code examples, and practical use cases.

## 1. What is the difference between `Queue` and `Deque`?

`Queue` represents a collection designed for processing elements, typically in FIFO order. `Deque` stands for Double-Ended Queue, which allows insertion and removal from both ends.

| Feature | Queue | Deque |
| --- | --- | --- |
| Insertion | Usually at the rear | At front or rear |
| Removal | Usually from the front | From front or rear |
| Typical ordering | FIFO | FIFO or LIFO |
| Main methods | `offer()`, `poll()`, `peek()` | `offerFirst()`, `offerLast()`, `pollFirst()`, `pollLast()` |
| Example implementation | `PriorityQueue` | `ArrayDeque`, `LinkedList` |

### Code example

java

```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> queue = new ArrayDeque<>();

        queue.offer(10);
        queue.offer(20);
        queue.offer(30);

        System.out.println(queue.poll()); // 10

        Deque<Integer> deque = new ArrayDeque<>();

        deque.offerFirst(10);
        deque.offerLast(20);
        deque.offerFirst(5);

        System.out.println(deque); // [5, 10, 20]
        System.out.println(deque.pollLast()); // 20
    }
}
```

Internal working: `Queue` and `Deque` are interfaces; they do not dictate a particular storage structure. For example, `ArrayDeque` uses a resizable circular array, while `LinkedList` uses doubly linked nodes.

Purpose: use `Queue` for ordinary task processing and `Deque` when you need operations at both ends, such as stack operations or sliding-window algorithms.

## 2. Why is `ArrayDeque` usually preferred over `LinkedList` for a normal queue?

Both can implement FIFO queues, but `ArrayDeque` is generally more efficient for ordinary queue operations.

| Feature | ArrayDeque | LinkedList |
| --- | --- | --- |
| Internal structure | Resizable circular array | Doubly linked nodes |
| Insert at rear | Amortized O(1) | O(1) |
| Remove from front | O(1) | O(1) |
| Memory overhead | Generally lower | Extra references per node |
| Cache locality | Generally better | Generally worse |
| Allows `null` | No | Yes, although `Queue` usage should avoid relying on null |
| Thread-safe | No | No |

### Internal working

ArrayDeque:

- Stores elements in an array.
- Tracks the logical front and rear positions.
- Wraps around to reuse available positions.
- Resizes the array when necessary.

LinkedList:

- Creates a separate node for each element.
- Each node holds the element and links to neighboring nodes.
- Insertion and removal update node references.

### Example

java

```
Queue<Integer> q1 = new ArrayDeque<>();
Queue<Integer> q2 = new LinkedList<>();

q1.offer(10);
q1.offer(20);

q2.offer(10);
q2.offer(20);

System.out.println(q1.poll()); // 10
System.out.println(q2.poll()); // 10
```

Interview answer: I generally choose `ArrayDeque` because it has lower per-element memory overhead and better cache locality. I choose `LinkedList` when I specifically need its list functionality. Neither is thread-safe by default.

## 3. How does `PriorityQueue` maintain the minimum element at its root?

Java's `PriorityQueue` uses a binary min-heap by default.

A binary heap is a complete binary tree in which every parent is less than or equal to its children.

# 5

## 10

## 20

The minimum element is at the root.

### Insertion: `offer(5)`

Suppose the queue currently contains `10` and `20`, and you insert `5`.

1. Insert `5` at the end of the heap's array.
2. Compare `5` with its parent, `10`.
3. Swap them because `5` is smaller.
4. Continue upward until the heap property is satisfied.

This is called sift-up.

### Removal: `poll()`

1. Return the root, `5`.
2. Move the last element to the root.
3. Compare that element with its children.
4. Swap it with the smaller child when necessary.
5. Continue downward until the heap property is restored.

This is called sift-down.

### Complexity

| Operation | Time |
| --- | --- |
| `offer()` | O(log n) |
| `poll()` | O(log n) |
| `peek()` | O(1) |
| `contains()` | O(n) |

java

```
PriorityQueue<Integer> pq = new PriorityQueue<>();

pq.offer(30);
pq.offer(10);
pq.offer(20);

System.out.println(pq.peek()); // 10
System.out.println(pq.poll()); // 10
```

Important interview point: a `PriorityQueue` does not keep every element in sorted order. It only maintains the heap property. Repeated `poll()` calls return elements in priority order.

## 4. What is the difference between `poll()` and `remove()`?

Both methods remove and return the queue's head element. The key difference is their behavior when the queue is empty.

| Method | Queue has elements | Queue is empty |
| --- | --- | --- |
| `poll()` | Removes and returns head | Returns `null` |
| `remove()` | Removes and returns head | Throws `NoSuchElementException` |

### Example

java

```
Queue<Integer> queue = new ArrayDeque<>();

queue.offer(100);

System.out.println(queue.poll()); // 100
System.out.println(queue.poll()); // null

System.out.println(queue.remove()); // Exception
```

The final line throws `NoSuchElementException`.

### Why are there two methods?

Java's `Queue` interface provides two families of operations:

- Special-value methods: `offer()`, `poll()`, `peek()`. They indicate failure with a return value.
- Exception-based methods: `add()`, `remove()`, `element()`. They throw an exception for certain failure conditions.

When to use which?

- Use `poll()` when an empty queue is an expected possibility.
- Use `remove()` when an empty queue represents an exceptional situation that your code should handle.

Remember: `remove(Object o)` is an overloaded method that removes a matching element; the behavior above refers to `remove()` with no arguments.

## 5. What is the difference between `peek()` and `element()`?

Both methods read the queue's head without removing it.

| Method | Queue has elements | Queue is empty |
| --- | --- | --- |
| `peek()` | Returns head | Returns `null` |
| `element()` | Returns head | Throws `NoSuchElementException` |

### Example

java

```
Queue<Integer> queue = new ArrayDeque<>();

queue.offer(10);
queue.offer(20);

System.out.println(queue.peek()); // 10
System.out.println(queue.element()); // 10

System.out.println(queue); // [10, 20]
```

Neither call removes the element.

If the queue becomes empty:

java

```
Queue<Integer> queue = new ArrayDeque<>();

System.out.println(queue.peek()); // null
System.out.println(queue.element()); // Throws exception
```

Interview tip: remember the pairs:

- `poll()` versus `remove()` — remove the head.
- `peek()` versus `element()` — inspect the head.
- `offer()` versus `add()` — insert an element.

The first method in each pair handles certain failures using return values, while the second uses exceptions.

## 6. How does `BlockingQueue` help implement the producer-consumer pattern?

A `BlockingQueue` allows threads to exchange elements safely while coordinating waiting when necessary.

- A producer creates work and puts it into the queue.
- A consumer takes work from the queue and processes it.

### Internal working

For a bounded blocking queue:

- If the queue is full, `put()` waits until space becomes available.
- If the queue is empty, `take()` waits until an element becomes available.
- The implementation synchronizes access between threads.

This prevents consumers from having to repeatedly check an empty queue and lets producers experience backpressure when consumers cannot keep up.

### Example

java

```
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {
        BlockingQueue<String> queue =
            new ArrayBlockingQueue<>(2);

        Thread producer = new Thread(() -> {
            try {
                queue.put("Task 1");
                queue.put("Task 2");
                queue.put("STOP");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        Thread consumer = new Thread(() -> {
            try {
                while (true) {
                    String task = queue.take();

                    if (task.equals("STOP")) {
                        break;
                    }

                    System.out.println("Processing " + task);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        consumer.start();
        producer.start();
    }
}
```

The consumer blocks if the queue is empty, and the producer blocks if the queue is full.

Purpose: background jobs, thread pools, message processing, and concurrent pipelines.

The example uses a stop marker for simplicity. Production applications commonly use interruption, cancellation, or explicit lifecycle management, particularly with multiple consumers.

## 7. What is the difference between `ArrayBlockingQueue` and `LinkedBlockingQueue`?

Both implement `BlockingQueue` and provide FIFO ordering, but their storage structures differ.

| Feature | ArrayBlockingQueue | LinkedBlockingQueue |
| --- | --- | --- |
| Internal structure | Fixed-size circular array | Linked nodes |
| Capacity | Fixed at construction | Bounded or very large default capacity |
| Memory allocation | Array allocated up front | Nodes allocated as elements are inserted |
| Synchronization | Uses a lock for queue access | Standard implementation uses separate put/take locks with coordination |
| Memory overhead | Usually lower per element | Additional node references |
| Main use | Predictable bounded buffering | Flexible producer-consumer buffering |

### Example

java

```
BlockingQueue<Integer> q1 =
    new ArrayBlockingQueue<>(100);

BlockingQueue<Integer> q2 =
    new LinkedBlockingQueue<>(100);
```

Both queues have a capacity of 100, so both can apply backpressure.

### Internal difference

ArrayBlockingQueue:

- Allocates an array with fixed capacity.
- Reuses array positions using circular indexing.
- Does not allocate a new node for each insertion.

LinkedBlockingQueue:

- Creates linked nodes as elements are added.
- Updates links when inserting or removing elements.
- Can use separate locks for producers and consumers, with shared state coordinating the queue.

Interview answer: choose `ArrayBlockingQueue` when you need a fixed-size buffer with predictable storage. Choose `LinkedBlockingQueue` when linked-node storage or its locking behavior better suits your workload. Neither is universally faster; performance depends on workload, contention, and capacity.

## 8. Why does `PriorityBlockingQueue` not block when it reaches a certain size?

`PriorityBlockingQueue` is logically unbounded. It has no fixed queue capacity at which insertion must wait.

It is a thread-safe, priority-based queue backed by a heap.

### Internal working

- `offer()` inserts an element while maintaining heap order.
- `take()` waits if the queue is empty.
- `put()` generally does not wait for space because the queue has no fixed capacity limit.
- The internal array can grow when needed, subject to available memory and implementation limits.

### Example

java

```
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args)
            throws InterruptedException {

        BlockingQueue<Integer> pq =
            new PriorityBlockingQueue<>();

        pq.put(30);
        pq.put(10);
        pq.put(20);

        System.out.println(pq.take()); // 10
        System.out.println(pq.take()); // 20
    }
}
```

Why is this important?

An unbounded queue can accumulate work indefinitely if producers are faster than consumers. This may cause excessive memory usage or eventually an `OutOfMemoryError`.

If you need a strict capacity limit and backpressure, consider a bounded implementation such as `ArrayBlockingQueue`.

## 9. What is the difference between `ConcurrentLinkedQueue` and `LinkedBlockingQueue`?

Both are thread-safe FIFO queues, but their concurrency behavior differs significantly.

| Feature | ConcurrentLinkedQueue | LinkedBlockingQueue |
| --- | --- | --- |
| Thread-safe | Yes | Yes |
| Concurrency strategy | Non-blocking atomic operations | Blocking coordination using locks and conditions |
| Waits when empty | No | `take()` waits |
| Bounded capacity | No fixed capacity | Optional capacity |
| `poll()` when empty | Returns `null` | Returns `null` |
| `take()` | Not supported | Waits until an element is available |
| Typical use | Non-blocking concurrent access | Producer-consumer coordination |

### Internal working

ConcurrentLinkedQueue:

- Uses linked nodes.
- Uses compare-and-set (CAS) operations to coordinate concurrent updates.
- Does not wait for an element to appear when the queue is empty.
- Does not offer built-in blocking backpressure.

LinkedBlockingQueue:

- Uses linked nodes and synchronization.
- Provides blocking methods such as `put()` and `take()`.
- Can limit the queue's capacity.
- Allows producers and consumers to coordinate automatically.

### Code comparison

java

```
ConcurrentLinkedQueue<Integer> q1 =
    new ConcurrentLinkedQueue<>();

q1.offer(10);
System.out.println(q1.poll()); // 10
System.out.println(q1.poll()); // null
```

java

```
BlockingQueue<Integer> q2 =
    new LinkedBlockingQueue<>();

q2.put(10);
System.out.println(q2.take()); // 10
```

When to choose which?

- Use `ConcurrentLinkedQueue` when you need thread-safe, non-blocking queue operations.
- Use `LinkedBlockingQueue` when consumers should wait for work or when bounded capacity and backpressure are needed.

Note that non-blocking does not automatically mean faster in every workload. High contention, thread count, and operation patterns can change performance.

## 10. What is the difference between FIFO, LIFO, and priority-based ordering?

These are three different rules for determining which element is processed next.

Types of Data Structures - A Complete Guide

### FIFO — First In, First Out

The earliest inserted element is removed first.

- Java example: `ArrayDeque` used as a queue.
- Real-world example: people waiting in a line.
- Typical purpose: task queues and BFS.

Java Collections Framework - A Quick and In-Depth Look (Part - 1) - DEV Community

### LIFO — Last In, First Out

The latest inserted element is removed first.

- Java example: `ArrayDeque` used as a stack.
- Real-world example: a stack of plates.
- Typical purpose: undo, backtracking, and DFS.

PPT - Heaps PowerPoint Presentation, free download - ID:6336576

### Priority-based ordering

The next element is selected according to its priority, not necessarily its insertion order.

- Java example: `PriorityQueue`.
- Real-world example: handling the most urgent job first.
- Typical purpose: shortest-path algorithms and scheduling.

### Java demonstration

java

```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        // FIFO
        Queue<Integer> fifo = new ArrayDeque<>();
        fifo.offer(10);
        fifo.offer(20);
        System.out.println(fifo.poll()); // 10

        // LIFO
        Deque<Integer> lifo = new ArrayDeque<>();
        lifo.push(10);
        lifo.push(20);
        System.out.println(lifo.pop()); // 20

        // Priority-based: smallest first
        Queue<Integer> priority = new PriorityQueue<>();
        priority.offer(20);
        priority.offer(10);
        System.out.println(priority.poll()); // 10
    }
}
```

Remember that priority queues do not guarantee FIFO ordering for elements with equal priority unless you explicitly design a tie-breaking rule, such as including a sequence number.

## Final revision sheet

| Question | Key point to remember |
| --- | --- |
| 1. Queue vs Deque | One end for normal queue operations vs both ends |
| 2. ArrayDeque vs LinkedList | Circular array vs doubly linked nodes |
| 3. Priority | |

---

# Java Queue and Deque Family — When to Use Each, with Real-Time Scenarios

In Java, the Queue family is used when elements need to be processed in a particular order, while the Deque family lets you add and remove elements from both ends.

The key is knowing which collection solves which real-world problem—not just memorizing interfaces and classes.

## 1. Understand the family hierarchy

Collection

Queue

PriorityQueue

Processes by priority

Deque

Operations at both ends

ArrayDeque / LinkedList

Common implementations of Deque

A few important facts:

- `Queue` is an interface.
- `Deque` extends `Queue`.
- `PriorityQueue` is a class that processes elements according to priority, not ordinary FIFO order.
- `ArrayDeque` and `LinkedList` implement `Deque`.
- `LinkedList` also implements `List`, so it can be used as a list or a deque.
- `BlockingQueue` is another important family for multithreaded producer-consumer applications.

## 2. When exactly should you use each?

## 3. Real-time scenarios: which one should you choose?

Select a scenario to see the best Java collection and why.

ticket Customer support tickets (FIFO)

Emergency room (priority)

History / undo operations (both ends)

Sliding-window algorithm

Background jobs (multithreading)

Stack / depth-first search (LIFO)

## Customer support tickets

Choose: Queue / ArrayDeque

Handle tickets in arrival order (FIFO).Ticket A → Ticket B → Ticket C. Process A first.

Queue\<String\> tickets = new ArrayDeque\<\>(); tickets.offer("Ticket A"); tickets.offer("Ticket B"); String next = tickets.poll(); // Ticket A

Copy Java code

## 4. `Queue` vs `Deque` vs `PriorityQueue` vs `BlockingQueue`

| Feature | `Queue` | `Deque` | `PriorityQueue` | `BlockingQueue` |
| --- | --- | --- | --- | --- |
| Main purpose | Process items in queue order | Operate on both ends | Process by priority | Coordinate concurrent workers |
| Typical order | FIFO for ordinary queue implementations | FIFO or LIFO | Natural order or comparator | Depends on implementation |
| Add/remove at both ends | Not part of interface | Yes | No | No |
| Can wait for items? | No | No | No | Yes |
| Example | Customer line | Undo stack | Job scheduling by priority | Email worker pool |

Important: `Queue` does not guarantee FIFO for every implementation. `PriorityQueue`, for example, returns the least element according to its ordering first.

## 5. Understand the most useful implementations

### A. `ArrayDeque` — your default choice for ordinary queues and stacks

Use it when you want fast operations at both ends, without needing thread synchronization.

java

```
Deque<String> deque = new ArrayDeque<>();

// Use as a queue (FIFO)
deque.offerLast("A");
deque.offerLast("B");
System.out.println(deque.pollFirst()); // A

// Use as a stack (LIFO)
deque.push("X");
deque.push("Y");
System.out.println(deque.pop()); // Y
```

Real-world uses: BFS traversal, DFS traversal, undo stacks, and sliding-window algorithms.

### B. `LinkedList` — when do you need it?

java

```
Queue<String> queue = new LinkedList<>();
Deque<String> deque = new LinkedList<>();
```

Use it if you specifically need linked-list behavior alongside deque operations. However, for a normal queue or stack, `ArrayDeque` is usually the better starting point because it typically has lower memory overhead and better cache locality.

### C. `PriorityQueue` — when order matters more than arrival time

java

```
Queue<Integer> queue = new PriorityQueue<>();

queue.offer(50);
queue.offer(10);
queue.offer(30);

System.out.println(queue.poll()); // 10
System.out.println(queue.poll()); // 30
System.out.println(queue.poll()); // 50
```

Real-world uses:

- Processing the next event in a simulation.
- Selecting the smallest pending task cost.
- Finding the top K elements.
- Implementing Dijkstra's shortest-path algorithm.

For emergency severity where `1` means highest priority, the default natural ordering works. For more complex priority rules, supply a `Comparator`.

Remember: iterating over a `PriorityQueue` does not guarantee sorted output. The priority guarantee applies to the head and removal operations.

### D. `BlockingQueue` — when one thread produces work and another consumes it

java

```
BlockingQueue<String> jobs =
        new LinkedBlockingQueue<>();

Thread worker = new Thread(() -> {
    try {
        String job = jobs.take();
        System.out.println("Processing " + job);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

worker.start();

jobs.offer("Generate invoice");
```

The worker's `take()` waits if the queue is empty. This is useful for asynchronous processing, background jobs, and producer-consumer systems.

For a bounded queue, such as `ArrayBlockingQueue`, you can limit how many jobs wait in memory.

## 6. Queue methods you must know for interviews

Java provides two main styles of insertion, removal, and inspection.

| Operation | Exception-based method | Special-value method |
| --- | --- | --- |
| Insert | `add(e)` | `offer(e)` |
| Remove head | `remove()` | `poll()` |
| View head | `element()` | `peek()` |

The difference is how they behave when an operation cannot succeed.

- `add(e)` throws an exception if insertion fails; `offer(e)` returns `false`.
- `remove()` throws an exception if the queue is empty; `poll()` returns `null`.
- `element()` throws an exception if the queue is empty; `peek()` returns `null`.

Practical recommendation: Use `offer()`, `poll()`, and `peek()` when you want to handle empty queues or capacity limits without exceptions.

For a `Deque`, you also have methods such as `offerFirst()`, `offerLast()`, `pollFirst()`, and `pollLast()`.

## 7. How to choose in an actual project

Normal FIFO processing

Examples: customer requests, BFS, print jobs.

Start with `Queue` backed by `ArrayDeque`.

Operations at both ends

Examples: sliding windows, stack algorithms, deque problems.

Start with `Deque` backed by `ArrayDeque`.

Process by priority

Examples: shortest-path algorithms, priority-based scheduling.

Use `PriorityQueue`.

Multiple threads share work

Examples: asynchronous jobs, background processing.

Use `BlockingQueue` or an appropriate concurrent queue.

One final distinction: `ArrayDeque`, `LinkedList`, and `PriorityQueue` are not thread-safe. If multiple threads access the same queue concurrently, choose an appropriate concurrent collection or provide synchronization.

## 8. Test your understanding

Scenario: An online shopping application has 500 orders waiting for processing. Orders must be processed strictly in the order they arrived, and multiple worker threads will consume them. Which collection is the best fit?

A. `PriorityQueue`

B. `ArrayDeque`

C. `BlockingQueue`, such as `ArrayBlockingQueue`

D. `Stack`

 Check answer

The main rule to remember: FIFO → Queue, both ends → Deque, priority → PriorityQueue, thread coordination → BlockingQueue.

---
# Java Queue and Deque Family: Purpose, Advantages, Disadvantages, and Real-World Scenarios

In Java, choosing the correct queue collection depends on how you want to process data, how frequently you access it, and whether multiple threads share it.

Let's compare each important implementation with real-world examples, Java code, advantages, disadvantages, and exactly when to use it.

## 1. Quick comparison of the Queue family

| Collection | Main purpose | Real-world scenario |
| --- | --- | --- |
| `ArrayDeque` | Add/remove at both ends | Undo history, BFS, task processing |
| `LinkedList` | Linked-list operations and deque | Queue where linked-list behavior is useful |
| `PriorityQueue` | Process by priority | Emergency cases, shortest-path algorithms |
| `ArrayBlockingQueue` | Bounded, thread-safe queue | Limited-capacity order processing |
| `LinkedBlockingQueue` | Thread-safe producer-consumer queue | Background email jobs |
| `PriorityBlockingQueue` | Thread-safe priority processing | Priority-based worker tasks |
| `ConcurrentLinkedQueue` | Non-blocking concurrent FIFO queue | Concurrent event collection |
| `DelayQueue` | Process items after a delay | Retry scheduling, delayed tasks |

`Queue` and `Deque` are interfaces; most of the entries above are implementation classes.

## 2. `ArrayDeque`

## Purpose

Use `ArrayDeque` when you need fast insertion and removal at the beginning or end of a collection. It can work as either a queue (FIFO) or a stack (LIFO).

Best general-purpose deque

Portugal CTT Mail: No More Registered Parcels, Rates Rise

Real-world scenario: An application processes pending tasks in order, or a navigation system maintains a stack of recent operations.

java

```
Deque<String> tasks = new ArrayDeque<>();

tasks.offerLast("Order 101");
tasks.offerLast("Order 102");

System.out.println(tasks.pollFirst()); // Order 101

tasks.push("Undo A");
tasks.push("Undo B");
System.out.println(tasks.pop()); // Undo B
```

### Advantages

- Fast operations at both ends, typically amortized $O(1)$.
- Usually more memory-efficient than `LinkedList`.
- Excellent for stack, queue, BFS, DFS, and sliding-window algorithms.
- No synchronization overhead for single-threaded use.

### Disadvantages

- Not thread-safe.
- Does not allow `null` elements.
- Not designed for efficient arbitrary access or removal from the middle.
- Resizing can occasionally take $O(n)$ time.

When exactly to use it: Use `ArrayDeque` for ordinary single-threaded queues and stacks unless you have a specific reason to choose another implementation.

## 3. `LinkedList`

## Purpose

A doubly linked list that implements both `List` and `Deque`. It can insert or remove elements at either end without shifting an array.

Cars of a passenger train

Real-world scenario: Modeling a sequence of connected items where you need list operations as well as queue operations.

java

```
Deque<String> stops = new LinkedList<>();

stops.addFirst("Station A");
stops.addLast("Station B");
stops.addLast("Station C");

System.out.println(stops.removeFirst()); // Station A
```

### Advantages

- Efficient insertion and removal at either end.
- Can implement both `List` and `Deque`.
- Does not require resizing a backing array.
- Allows `null` elements, unlike `ArrayDeque`.

### Disadvantages

- More memory overhead because each node stores links.
- Poorer cache locality than array-based collections.
- Accessing an arbitrary index takes $O(n)$.
- Not thread-safe.

When exactly to use it: Choose `LinkedList` when you specifically need linked-list behavior, not merely because you need a queue. For most queue/stack use cases, `ArrayDeque` is usually preferable.

## 4. `PriorityQueue`

## Purpose

Processes the smallest element first by default, or follows a custom `Comparator`.

Le triage, 30 ans après, l'heure est au bilan

Real-world scenario: An emergency department handles critical cases before routine cases, regardless of arrival order.

java

```
Queue<Integer> severity = new PriorityQueue<>();

severity.offer(3); // Routine
severity.offer(1); // Critical
severity.offer(2); // Serious

System.out.println(severity.poll()); // 1
System.out.println(severity.poll()); // 2
```

### Advantages

- Retrieves the highest-priority element according to the configured ordering efficiently.
- Insertion and removal take $O(\log n)$.
- Useful for scheduling, simulations, and graph algorithms.
- Supports custom ordering with a comparator.

### Disadvantages

- Not FIFO: an earlier element may be processed later.
- Not thread-safe.
- Iterating over the queue does not return sorted order.
- Searching for an arbitrary element is $O(n)$.

When exactly to use it: Use it when the next item must be selected by priority, such as shortest-path algorithms or a scheduler that selects the lowest-cost pending task.

Note: The example uses smaller numbers for higher priority. A hospital application would need an explicitly defined and validated triage policy.

## 5. `ArrayBlockingQueue`

## Purpose

A thread-safe FIFO queue with a fixed capacity.

Industrial Borescope & NDT Equipment Supplier in India | Aerica Engineering

Real-world scenario: An order-processing service allows only 500 pending jobs to wait in memory. When full, producers must wait or handle the rejected offer.

java

```
BlockingQueue<String> orders =
        new ArrayBlockingQueue<>(500);

boolean accepted = orders.offer("Order 101");

String nextOrder = orders.poll();
```

### Advantages

- Thread-safe for concurrent producers and consumers.
- Fixed capacity prevents unbounded queue growth.
- Supports blocking operations such as `put()` and `take()`.
- Useful for backpressure and controlling memory usage.

### Disadvantages

- Capacity cannot grow dynamically.
- Producers can block when the queue is full.
- Consumers can block when it is empty.
- Contention can reduce throughput under heavy concurrency.

When exactly to use it: Use it when the maximum number of queued items must be controlled, particularly in worker pools and producer-consumer pipelines.

## 6. `LinkedBlockingQueue`

## Purpose

A thread-safe FIFO blocking queue that can grow up to a configured capacity.

Medium

Real-world scenario: An application receives requests to send emails. API threads enqueue email jobs while background workers process them.

java

```
BlockingQueue<String> emails =
        new LinkedBlockingQueue<>(1000);

// Producer
emails.offer("Welcome email");

// Consumer
String email = emails.take();
```

### Advantages

- Safe for multiple producers and consumers.
- `take()` waits when the queue is empty.
- A configurable capacity provides a way to limit backlog.
- Can support high-throughput producer-consumer workflows.

### Disadvantages

- A bounded instance still needs a capacity decision.
- A default-constructed instance has a very large theoretical capacity, so an application may accumulate excessive work if not managed.
- Node allocation increases memory overhead.
- Blocking and contention can affect latency.

When exactly to use it: Use it for background job processing when you need thread-safe communication between request-handling threads and worker threads. Prefer an explicit capacity when the workload must be bounded.

## 7. `PriorityBlockingQueue`

## Purpose

A thread-safe priority queue for concurrent producers and consumers.

运维现代化\_云运维-华为云

Real-world scenario: Several worker threads submit tasks with different urgency levels, and workers retrieve the highest-priority available task.

java

```
PriorityBlockingQueue<Integer> jobs =
        new PriorityBlockingQueue<>();

jobs.offer(30);
jobs.offer(10);
jobs.offer(20);

System.out.println(jobs.take()); // 10
```

### Advantages

- Thread-safe priority-based retrieval.
- Efficient priority insertion and removal.
- Supports custom comparators.
- Useful for concurrent scheduling.

### Disadvantages

- No fixed capacity by default; it can grow substantially.
- A low-priority task can wait indefinitely under continuous high-priority arrivals.
- Iteration is not sorted.
- Thread safety does not guarantee that tasks finish in priority order.

When exactly to use it: Use it when multiple threads share priority-ordered tasks. If you require strict capacity limits, you need an additional admission-control strategy.

## 8. `ConcurrentLinkedQueue`

## Purpose

A thread-safe, non-blocking FIFO queue for concurrent access.

Personal cloud storage: What exactly is it? | TechRadar

Real-world scenario: Multiple threads publish events into a shared in-memory queue, and another component drains events when available.

java

```
Queue<String> events = new ConcurrentLinkedQueue<>();

events.offer("UserLoggedIn");
events.offer("OrderCreated");

String event = events.poll();
```

### Advantages

- Thread-safe without requiring callers to use external synchronization.
- Non-blocking operations can be useful under concurrency.
- FIFO ordering.
- Suitable when producers and consumers should not wait for an item.

### Disadvantages

- Unbounded growth can consume excessive memory.
- `poll()` returns `null` if empty; consumers must manage empty-queue behavior.
- No blocking `take()` operation.
- Performance depends on contention and workload; it is not always faster than a blocking queue.

When exactly to use it: Use it for concurrent event collection when you want non-blocking queue operations and can manage backlog growth separately.

## 9. `DelayQueue`

## Purpose

Holds delayed elements until their delay has expired. Elements must implement `Delayed`.

【楽天市場】DEKALA 10.1インチ大型ディスプレイ振動目覚まし時計|ベッドシェーカー付き（高齢者・熟睡者向け）|デジタルカレンダー・36表示モード・30以上アラーム設定可能|薬リマインダー機能搭載|IPS HDタッチスクリーンでスケジュール管理：RENEW

Real-world scenario: An application schedules a retry for a failed request after a delay, rather than retrying immediately.

### Advantages

- Elements become available only after their delay expires.
- Useful for time-based retries and expiration tasks.
- Multiple consumers can wait for eligible items.

### Disadvantages

- More complex than a regular queue because each element needs delay logic.
- Not intended for general-purpose FIFO processing.
- A delayed task can occupy memory until it becomes eligible.
- It does not replace a durable scheduling system when tasks must survive application restarts.

When exactly to use it: Use it for in-memory delayed work, such as retrying a transient failure after a specified interval.

## 10. Which collection should you choose in production?

| Requirement | Recommended starting point | Main reason |
| --- | --- | --- |
| Simple FIFO, single thread | `ArrayDeque` | Low overhead and fast end operations |
| Stack or deque algorithm | `ArrayDeque` | Supports both ends |
| Priority-based processing | `PriorityQueue` | Efficient priority retrieval |
| Shared queue with strict capacity | `ArrayBlockingQueue` | Fixed-size, thread-safe queue |
| Background workers with a backlog limit | Bounded `LinkedBlockingQueue` | Thread-safe producer-consumer coordination |
| Concurrent non-blocking FIFO | `ConcurrentLinkedQueue` | Producers need not wait for consumers |
| Concurrent priority scheduling | `PriorityBlockingQueue` | Thread-safe priority retrieval |
| Delayed in-memory tasks | `DelayQueue` | Time-based availability |

## 11. The most important trade-offs

- Performance vs concurrency: `ArrayDeque` is an excellent default for single-threaded use, but it is not thread-safe.
- Memory vs flexibility: `ArrayDeque` generally has less per-element overhead than `LinkedList`; a linked queue may be useful for different structural requirements.
- Arrival order vs urgency: `ArrayDeque` in FIFO mode respects insertion order; `PriorityQueue` selects by priority.
- Throughput vs backpressure: Unbounded queues accept growing workloads until resources become a problem. Bounded queues help control memory but require a policy for full queues.
- Waiting vs non-blocking: `BlockingQueue.take()` waits for work; `ConcurrentLinkedQueue.poll()` returns immediately when empty.

My recommendation: Master `ArrayDeque`, `PriorityQueue`, and `BlockingQueue` first. Together, they cover most Java interview questions and a large share of everyday queue-related programming. Then learn the other implementations when a project has a specific requirement.

---


Firoz Khan <mr.firozkhan1980@gmail.com>
Mon, Oct 26, 9:04 PM
to me

In Java, Queue and `finally` are two different concepts. A queue is a data structure, while `finally` is a block used in exception handling.

## 1. Use of Queue in Java

A Queue follows the FIFO principle — First In, First Out. The element inserted first is removed first.

Example of a Queue

10

20

30

Front

Rear

Removal order: 10 → 20 → 30

### Java program using Queue

java

```
import java.util.LinkedList;
import java.util.Queue;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> q = new LinkedList<>();

        q.add(10);
        q.add(20);
        q.add(30);

        System.out.println(q);

        System.out.println("Removed: " + q.remove());
        System.out.println("Front: " + q.peek());

        System.out.println(q);
    }
}
```

Output:

text

```
[10, 20, 30]
Removed: 10
Front: 20
[20, 30]
```

### Important Queue methods

| Method | Use |
| --- | --- |
| `add()` | Inserts an element |
| `offer()` | Inserts an element; returns `false` if insertion fails |
| `remove()` | Removes the front element; throws an exception if empty |
| `poll()` | Removes the front element; returns `null` if empty |
| `peek()` | Returns the front element without removing it |
| `isEmpty()` | Checks whether the queue is empty |

Uses of Queue:

- CPU and process scheduling
- Printer job management
- Handling requests in web servers
- Breadth-First Search (BFS) in graphs
- Waiting-line management systems

## 2. Use of `finally` in Java

The `finally` block is used with `try` and `catch` in exception handling. It normally executes whether an exception occurs or not.

### Java program using `finally`

java

```
public class Main {
    public static void main(String[] args) {
        try {
            int a = 10 / 0;
        } catch (ArithmeticException e) {
            System.out.println("Exception occurred");
        } finally {
            System.out.println("Finally block executed");
        }
    }
}
```

Output:

text

```
Exception occurred
Finally block executed
```

### How does it work?

- `try`: Contains code that may cause an exception.
- `catch`: Handles the exception.
- `finally`: Runs cleanup code, such as closing resources, in normal exception-handling flow.

### Example without an exception

java

```
public class Main {
    public static void main(String[] args) {
        try {
            System.out.println("Inside try");
        } finally {
            System.out.println("Inside finally");
        }
    }
}
```

Output:

text

```
Inside try
Inside finally
```

Uses of `finally`:

- Closing files
- Releasing resources
- Closing database connections
- Performing cleanup operations

Note: `finally` does not execute in every imaginable situation, such as when the JVM terminates abruptly.

## Difference between Queue and `finally`

| Queue | `finally` |
| --- | --- |
| A data structure | An exception-handling block |
| Follows FIFO order | Used for cleanup operations |
| Part of the Java Collections Framework | Used with `try` and optionally `catch` |
| Example: `Queue<Integer> q` | Example: `finally { ... }` |

Remember: Queue manages data in order; `finally` helps execute cleanup code.

---
In Java, Queue and Deque are interfaces in the Java Collections Framework used to store and manage elements in a particular order.

## 1. Queue in Java

A Queue generally follows the FIFO (First In, First Out) principle. The element inserted first is removed first.

Queue example

10

20

30

Front — removal

Rear — insertion

Insert: 10 → 20 → 30

Remove: 10 → 20 → 30

### Java program

java

```
import java.util.Queue;
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> q = new LinkedList<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q);
        System.out.println(q.poll());
        System.out.println(q.peek());
        System.out.println(q);
    }
}
```

Output:

text

```
[10, 20, 30]
10
20
[20, 30]
```

### Important Queue methods

| Method | Purpose |
| --- | --- |
| `offer(e)` | Inserts an element |
| `poll()` | Removes and returns the front element, or `null` if empty |
| `peek()` | Returns the front element without removing it, or `null` if empty |
| `add(e)` | Inserts an element; may throw an exception if insertion fails |
| `remove()` | Removes the front element; throws an exception if empty |

Uses: Task scheduling, printer queues, request processing, and BFS graph traversal.

## 2. Deque in Java

Deque stands for Double-Ended Queue. It allows insertion and removal of elements from both the front and the rear.

Deque example

10

20

30

Front

Rear

Insert or remove from either end.

### Java program

Java's `ArrayDeque` is a common implementation of the `Deque` interface.

java

```
import java.util.Deque;
import java.util.ArrayDeque;

public class Main {
    public static void main(String[] args) {
        Deque<Integer> dq = new ArrayDeque<>();

        dq.addFirst(20);
        dq.addFirst(10);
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

```
[10, 20, 30]
[20]
```

### Important Deque methods

| Front operations | Rear operations |
| --- | --- |
| `addFirst(e)` | `addLast(e)` |
| `offerFirst(e)` | `offerLast(e)` |
| `removeFirst()` | `removeLast()` |
| `pollFirst()` | `pollLast()` |
| `peekFirst()` | `peekLast()` |

Deque does not permit `null` elements when using `ArrayDeque`.

Uses: Implementing stacks and queues, palindrome checking, sliding-window algorithms, and undo/redo operations.

## 3. Difference between Queue and Deque

| Feature | Queue | Deque |
| --- | --- | --- |
| Full form | Queue | Double-Ended Queue |
| Insertion | Generally at the rear | At front or rear |
| Removal | Generally from the front | From front or rear |
| Order | Typically FIFO | FIFO or LIFO, depending on use |
| Common implementation | `LinkedList`, `PriorityQueue` | `ArrayDeque`, `LinkedList` |
| Can act as a stack? | Not directly through the Queue interface | Yes |

## 4. Quick comparison

Which one should you use?

Process items in the order they arrive

deque Insert or remove from both ends

Implement a stack using collection methods

Use `Deque`

java

```
Deque<Integer> d = new ArrayDeque<>();
d.offerFirst(10);
d.offerLast(20);
d.pollFirst();
```

Exam tip: `Queue` generally follows FIFO, while `Deque` supports insertion and deletion at both ends. In modern Java, `ArrayDeque` is usually a good default for a queue or stack when thread safety is not required.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Mon, Oct 26, 9:07 PM
to me

In Java, queues are used to store elements in a particular order. The main types of queues include Simple Queue, Circular Queue, Priority Queue, and Deque. Deque itself has two common variations: Input-Restricted Deque and Output-Restricted Deque.

Let's understand each type with diagrams, examples, and Java code.

# 1. Types of Queue in Java

## 1. Simple Queue (Linear Queue)

A simple queue follows FIFO (First In, First Out). Insertion happens at the rear, and deletion happens at the front.

Front →

← Rear

## 10

## 20

## 30

## 40

Remove 10 first; insert new elements at the rear.

Java example:

java

```
import java.util.*;

class Main {
    public static void main(String[] args) {
        Queue<Integer> q = new LinkedList<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q);
        q.poll();
        System.out.println(q);
    }
}
```

Output:

text

```
[10, 20, 30]
[20, 30]
```

Uses: Printer queues, task scheduling, and request handling.

## 2. Circular Queue

A circular queue connects the last position back to the first position. This allows freed spaces to be reused in a fixed-size array.

The last position loops back to the first.

Java example using a fixed-size array:

java

```
class CircularQueue {
    int[] arr;
    int front = 0, rear = -1, size = 0;

    CircularQueue(int capacity) {
        arr = new int[capacity];
    }

    void offer(int value) {
        if (size == arr.length) {
            System.out.println("Queue is full");
            return;
        }
        rear = (rear + 1) % arr.length;
        arr[rear] = value;
        size++;
    }

    int poll() {
        if (size == 0)
            throw new IllegalStateException("Queue is empty");

        int value = arr[front];
        front = (front + 1) % arr.length;
        size--;
        return value;
    }
}
```

Uses: Ring buffers, buffering data streams, and round-robin scheduling.

Note: Java's standard Collections Framework does not provide a separate built-in `CircularQueue` class; it is commonly implemented manually or through a suitable library.

## 3. Priority Queue

A priority queue processes elements according to priority rather than simply their insertion order.

In Java, `PriorityQueue` uses natural ordering by default, so the smallest number is removed first.

Example: smallest priority value first

## 1

## 2

## 3

## 4

Removal order: 1 → 2 → 3 → 4

Java example:

java

```
import java.util.*;

class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();

        pq.offer(30);
        pq.offer(10);
        pq.offer(20);

        while (!pq.isEmpty()) {
            System.out.println(pq.poll());
        }
    }
}
```

Output:

text

```
10
20
30
```

For largest-first ordering:

java

```
PriorityQueue<Integer> pq =
    new PriorityQueue<>(Comparator.reverseOrder());
```

Uses: CPU scheduling, shortest-path algorithms, and event processing.

Important: A `PriorityQueue` does not keep its entire collection sorted when you iterate over it. Its head is the highest-priority element according to its ordering.

# 2. Types of Deque

Deque stands for Double-Ended Queue. It allows insertion and deletion at both the front and the rear.

## 4. Double-Ended Queue (Deque)

10

20

30

Front

Rear

Add or remove elements at either end.

Java example:

java

```
import java.util.*;

class Main {
    public static void main(String[] args) {
        Deque<Integer> dq = new ArrayDeque<>();

        dq.offerFirst(20);
        dq.offerFirst(10);
        dq.offerLast(30);

        System.out.println(dq);

        dq.pollFirst();
        dq.pollLast();

        System.out.println(dq);
    }
}
```

Output:

text

```
[10, 20, 30]
[20]
```

Common methods:

| Front | Rear |
| --- | --- |
| `offerFirst()` | `offerLast()` |
| `pollFirst()` | `pollLast()` |
| `peekFirst()` | `peekLast()` |
| `addFirst()` | `addLast()` |
| `removeFirst()` | `removeLast()` |

Java implementation: `ArrayDeque` or `LinkedList`.

## 5. Input-Restricted Deque

In an input-restricted deque:

- Insertion is allowed at only one end, usually the rear.
- Deletion is allowed at both ends.

Deletion allowed

Insertion only

10

20

30

The right arrow represents insertion at the rear; deletion can occur at either end.

Java demonstration of the permitted operations:

java

```
Deque<Integer> dq = new ArrayDeque<>();

// Insert only at the rear
dq.offerLast(10);
dq.offerLast(20);
dq.offerLast(30);

// Delete at either end
dq.pollFirst();
dq.pollLast();
```

Java does not have a dedicated `InputRestrictedDeque` class. You enforce this restriction through the operations you allow.

## 6. Output-Restricted Deque

In an output-restricted deque:

- Insertion is allowed at both ends.
- Deletion is allowed at only one end, usually the front.

Insertion allowed

Deletion only

10

20

30

Insert at either end; remove only from the front.

Java demonstration of the permitted operations:

java

```
Deque<Integer> dq = new ArrayDeque<>();

// Insert at either end
dq.offerFirst(10);
dq.offerLast(20);
dq.offerLast(30);

// Delete only from the front
dq.pollFirst();
```

Again, this restriction is a rule you enforce in your own code rather than a separate Java class.

# 3. Summary of all types

| Type | Insertion | Deletion | Main rule |
| --- | --- | --- | --- |
| Simple Queue | Rear | Front | FIFO |
| Circular Queue | Rear, circularly | Front, circularly | Reuses array space |
| Priority Queue | According to heap structure | Highest-priority element | Priority-based |
| Deque | Both ends | Both ends | Double-ended |
| Input-Restricted Deque | One end | Both ends | Restricted insertion |
| Output-Restricted Deque | Both ends | One end | Restricted deletion |

## 4. Important Java interfaces and classes

`Queue`

Interface for queue operations.

`LinkedList`, `PriorityQueue`, `ArrayDeque`

`Deque`

Interface for operations at both ends.

`ArrayDeque`, `LinkedList`

`PriorityQueue`

Class for priority-based element processing.

Default ordering: smallest element first.

For exams, remember: There are four commonly taught queue categories (linear, circular, priority, and deque), and two commonly taught restricted-deque variations (input-restricted and output-restricted). These are conceptual categories, not six separate built-in Java classes.

---

# Queues in Java

In Java, a Queue is an interface in the Java Collections Framework used to store elements before processing them. It generally follows FIFO (First In, First Out), meaning the first element inserted is the first one removed.

## 1. Types of queues in Java

The main queue implementations and variations you should know are:

1. Simple (Linear) Queue

Elements are inserted at the rear and removed from the front.

Java: `LinkedList` used through the `Queue` interface.

2. Circular Queue

The last array position connects back to the first, allowing space to be reused.

Java: Usually implemented manually or with a suitable library.

3. Priority Queue

Elements are processed according to priority rather than insertion order.

Java: `PriorityQueue` class.

4. Deque (Double-Ended Queue)

Elements can be inserted and removed at both ends.

Java: `ArrayDeque` or `LinkedList`.

5. Blocking Queue

In concurrent programs, operations can wait until elements become available or space opens up.

Java: `ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`.

## 2. Simple Queue program in Java

java

```
import java.util.Queue;
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        Queue<Integer> q = new LinkedList<>();

        q.offer(10);
        q.offer(20);
        q.offer(30);

        System.out.println(q);

        System.out.println("Removed: " + q.poll());
        System.out.println("Front: " + q.peek());

        System.out.println(q);
    }
}
```

Output:

text

```
[10, 20, 30]
Removed: 10
Front: 20
[20, 30]
```

## 3. Important Queue methods

| Method | Purpose |
| --- | --- |
| `offer(e)` | Inserts an element |
| `poll()` | Removes and returns the front element, or `null` if empty |
| `peek()` | Returns the front element without removing it, or `null` if empty |
| `add(e)` | Inserts an element; may throw an exception if insertion fails |
| `remove()` | Removes the front element; throws an exception if empty |
| `element()` | Returns the front element; throws an exception if empty |

## 4. Java Queue vs Deque

| Feature | Queue | Deque |
| --- | --- | --- |
| Insertion | Generally at the rear | At both ends |
| Removal | Generally from the front | At both ends |
| Typical behavior | FIFO | FIFO or LIFO |
| Common implementation | `LinkedList`, `PriorityQueue` | `ArrayDeque`, `LinkedList` |

Important for exams: Linear queue, circular queue, priority queue, and deque are commonly taught queue types. In Java, `Queue` and `Deque` are interfaces, while `PriorityQueue`, `LinkedList`, and `ArrayDeque` are classes. A circular queue is typically implemented separately rather than provided as a standard Java collection class.

---

# LinkedList in Java

A LinkedList in Java is a data structure that stores elements in nodes. Each node contains data and links to other nodes.

Java provides the `LinkedList` class in the `java.util` package. It implements both the `List` and `Deque` interfaces, so it can be used as a list, queue, or deque.

## 1. Types of LinkedList

Understanding Linked Lists: A Complete Guide | Medium

1. Singly Linked List

Each node points to the next node.

`10 → 20 → 30 → null`

Doubly Linked List Data Structure | All Operations (+Codes) // Unstop

2. Doubly Linked List

Each node points to both the previous and next nodes.

`null ↔ 10 ↔ 20 ↔ 30 ↔ null`

Singly Circular Linked List (SCLL) | by RAJ RAVAL | Medium

3. Circular Linked List

The last node points back to the first node.

Note: Java's built-in `LinkedList` is a doubly linked list. Singly and circular linked lists generally require your own implementation.

## 2. Creating a LinkedList in Java

java

```
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        LinkedList<Integer> list = new LinkedList<>();

        list.add(10);
        list.add(20);
        list.add(30);

        System.out.println(list);
    }
}
```

Output:

text

```
[10, 20, 30]
```

## 3. Important LinkedList methods

| Method | Purpose |
| --- | --- |
| `add(e)` | Adds an element at the end |
| `addFirst(e)` | Adds an element at the beginning |
| `addLast(e)` | Adds an element at the end |
| `get(index)` | Gets an element by index |
| `set(index, e)` | Replaces an element |
| `remove(index)` | Removes an element by index |
| `removeFirst()` | Removes the first element |
| `removeLast()` | Removes the last element |
| `size()` | Returns the number of elements |
| `contains(e)` | Checks whether an element exists |
| `clear()` | Removes all elements |

## 4. Adding and removing elements

java

```
import java.util.LinkedList;

public class Main {
    public static void main(String[] args) {
        LinkedList<String> names = new LinkedList<>();

        names.add("Amit");
        names.add("Priya");
        names.add("Rahul");

        names.addFirst("Neha");
        names.addLast("Ravi");

        System.out.println(names);

        names.removeFirst();
        names.removeLast();

        System.out.println(names);
    }
}
```

Output:

text

```
[Neha, Amit, Priya, Rahul, Ravi]
[Amit, Priya, Rahul]
```

## 5. Using LinkedList as a Queue

Because `LinkedList` implements `Queue`, you can use FIFO operations.

java

```
import java.util.LinkedList;
import java.util.Queue;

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

```
10
20
```

- `offer()` inserts at the rear.
- `poll()` removes from the front.
- `peek()` reads the front without removing it.

## 6\. LinkedList vs ArrayList

| Feature | LinkedList | ArrayList |
| --- | --- | --- |
| Internal structure | Doubly linked nodes | Dynamic array |
| Access by index | $O(n)$ | $O(1)$ |
| Add/remove at ends | Generally $O(1)$ | Adding at the end is amortized $O(1)$ |
| Insert/remove in the middle | $O(n)$ to locate the position | $O(n)$ due to shifting |
| Memory usage | Higher due to links | Generally lower |
| Best suited for | Frequent end operations and deque use | Frequent indexed access |

Exam tip: Remember that Java's `LinkedList` implements `List`, `Deque`, and `Queue`. It allows duplicate elements and `null` values, unlike `ArrayDeque`, which does not permit `null`.

---
# Queue classes in Java and Concurrent Queues

Java provides several queue classes for different purposes. Some are designed for ordinary data processing, while others support concurrent programming, where multiple threads access a queue safely.

## 1. Overview of the queue classes

| Class | Type | Main purpose |
| --- | --- | --- |
| `PriorityQueue` | Non-blocking | Processes elements according to priority |
| `ArrayDeque` | Non-blocking | Efficient queue or stack operations at both ends |
| `ArrayBlockingQueue` | Blocking, bounded | Thread-safe queue with fixed capacity |
| `LinkedBlockingQueue` | Blocking, optionally bounded | Thread-safe queue implemented using linked nodes |
| `PriorityBlockingQueue` | Blocking, priority-based | Thread-safe priority queue for concurrent processing |

What does concurrent mean? Multiple threads can work at the same time. A concurrent queue helps them exchange data safely without corrupting the queue's internal state.

## 2. `PriorityQueue`

A `PriorityQueue` processes elements according to their priority rather than their insertion order. By default, the smallest element comes out first.

java

```
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        PriorityQueue<Integer> pq = new PriorityQueue<>();

        pq.offer(30);
        pq.offer(10);
        pq.offer(20);

        while (!pq.isEmpty()) {
            System.out.println(pq.poll());
        }
    }
}
```

Output:

text

```
10
20
30
```

- Uses a heap internally.
- Does not guarantee sorted order when iterating over all elements.
- Is not thread-safe.
- Does not allow `null` elements.

Use it for priority-based processing in a single-threaded program.

## 3. `ArrayDeque`

`ArrayDeque` is a resizable-array implementation of the `Deque` interface. It supports insertion and removal at both ends and can be used as either a queue or a stack.

java

```
import java.util.ArrayDeque;

public class Main {
    public static void main(String[] args) {
        ArrayDeque<Integer> dq = new ArrayDeque<>();

        dq.offerFirst(20);
        dq.offerFirst(10);
        dq.offerLast(30);

        System.out.println(dq);

        System.out.println(dq.pollFirst());
        System.out.println(dq.pollLast());
    }
}
```

Output:

text

```
[10, 20, 30]
10
30
```

- Efficient for operations at both ends.
- Usually a good choice for ordinary queue and stack operations.
- Is not thread-safe.
- Does not allow `null` elements.

Use it when you need a queue or stack without thread-safety requirements.

## 4\. `ArrayBlockingQueue`

`ArrayBlockingQueue` is a thread-safe, fixed-capacity FIFO queue. It is part of the `java.util.concurrent` package.

Android Developers

+1

java

```
import java.util.concurrent.ArrayBlockingQueue;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        ArrayBlockingQueue<Integer> q =
                new ArrayBlockingQueue<>(3);

        q.put(10);
        q.put(20);
        q.put(30);

        System.out.println(q.take());
        System.out.println(q);
    }
}
```

Output:

text

```
10
[20, 30]
```

Important features:

- Capacity is fixed at construction; here it is `3`.
- `put()` waits if the queue is full.
- `take()` waits if the queue is empty.
- It is thread-safe, so multiple threads can safely use it.

Use case: A producer thread creates tasks and a consumer thread processes them, with limited buffer space.

## 5\. `LinkedBlockingQueue`

`LinkedBlockingQueue` is a thread-safe FIFO queue implemented using linked nodes. It can be bounded or effectively unbounded, depending on the constructor.

Android Developers

+1

java

```
import java.util.concurrent.LinkedBlockingQueue;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        LinkedBlockingQueue<String> q =
                new LinkedBlockingQueue<>(2);

        q.put("Task A");
        q.put("Task B");

        System.out.println(q.take());
        System.out.println(q);
    }
}
```

Output:

text

```
Task A
[Task B]
```

Important features:

- `new LinkedBlockingQueue<>()` uses a very large maximum capacity (`Integer.MAX_VALUE`), rather than a practical fixed limit.
- `new LinkedBlockingQueue<>(2)` sets the capacity to two.
- `put()` and `take()` provide blocking behavior.
- It is thread-safe and follows FIFO ordering.

Use case: Producer-consumer applications, task processing, and communication between worker threads.

## 6\. `PriorityBlockingQueue`

`PriorityBlockingQueue` is a thread-safe priority queue. It processes elements according to natural ordering or a supplied comparator, rather than FIFO order.

Oracle Software Downloads

+1

java

```
import java.util.concurrent.PriorityBlockingQueue;

public class Main {
    public static void main(String[] args) throws InterruptedException {
        PriorityBlockingQueue<Integer> pq =
                new PriorityBlockingQueue<>();

        pq.put(30);
        pq.put(10);
        pq.put(20);

        System.out.println(pq.take());
        System.out.println(pq.take());
        System.out.println(pq.take());
    }
}
```

Output:

text

```
10
20
30
```

Important features:

- Thread-safe.
- Smallest element comes first by default.
- `take()` waits while the queue is empty.
- It is logically unbounded, so it does not block producers merely because of a fixed queue capacity.

Use case: Multiple worker threads processing jobs in priority order.

## 7\. What is concurrency in Java?

Concurrency means multiple tasks make progress during overlapping periods, often by running on different threads.

For example, imagine an online shopping application:

- Producer thread: adds orders to a queue.
- Consumer thread: takes orders from the queue and processes them.

A concurrent queue helps coordinate these threads safely.

Producer thread

Creates tasks

Thread-safe queue

Stores tasks safely

Consumer thread

Processes tasks

### Blocking vs non-blocking queues

- Blocking queue: `put()` can wait for space, and `take()` can wait for an element.
- Non-blocking concurrent queue: Operations return without waiting for space or an element to become available.

For example, `ArrayBlockingQueue` is both thread-safe and blocking. `ConcurrentLinkedQueue` is thread-safe but non-blocking.

## 8\. Difference between all five classes

| Feature | `PriorityQueue` | `ArrayDeque` | `ArrayBlockingQueue` | `LinkedBlockingQueue` | `PriorityBlockingQueue` |
| --- | --- | --- | --- | --- | --- |
| Thread-safe | No | No | Yes | Yes | Yes |
| Blocking operations | No | No | Yes | Yes | Yes |
| Ordering | Priority | Both ends | FIFO | FIFO | Priority |
| Storage | Heap | Resizable array | Fixed array | Linked nodes | Heap |
| Capacity | Unbounded | Resizable | Fixed | Optional limit | Unbounded |
| Package | `java.util` | `java.util` | `java.util.concurrent` | `java.util.concurrent` | `java.util.concurrent` |

## 9\. Which queue should you use?

Choose your requirement

fifo Ordinary FIFO queue, single-threaded

Stack or deque operations

Thread-safe queue with a fixed capacity

Thread-safe FIFO queue between threads

Priority-based processing between threads

Recommended: `ArrayDeque`

java

```
Queue<Integer> q = new ArrayDeque<>();
```

Exam tip: Remember these distinctions: `PriorityQueue` is not thread-safe; `ArrayDeque` is not thread-safe; `ArrayBlockingQueue` has fixed capacity; `LinkedBlockingQueue` has optional capacity; and `PriorityBlockingQueue` is thread-safe, priority-based, and logically unbounded.

Oracle Docs

---

