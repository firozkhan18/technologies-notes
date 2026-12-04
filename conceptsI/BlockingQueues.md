A Blocking Queue is a thread-safe queue used in concurrent programming where:

- A thread trying to remove an element waits if the queue is empty.
- A thread trying to insert an element waits if the queue is full (for a bounded queue).
- Threads are automatically notified when the queue becomes available.

## How a Blocking Queue works

Producer Thread

Adds elements

Blocking Queue

## 10

## 20

## 30

Thread-safe shared storage

Consumer Thread

Removes elements

## Java BlockingQueue

Java provides the `BlockingQueue` interface in:

java

```java
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.ArrayBlockingQueue;
```

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) throws Exception {

        BlockingQueue<Integer> queue =
            new ArrayBlockingQueue<>(2);

        // Producer
        Thread producer = new Thread(() -> {
            try {
                queue.put(10);
                queue.put(20);
                queue.put(30);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        });

        // Consumer
        Thread consumer = new Thread(() -> {
            try {
                Thread.sleep(2000);

                while (true) {
                    System.out.println(queue.take());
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

Here:

- Queue capacity is 2.
- Producer inserts 10 and 20.
- When it tries to insert 30, it waits because the queue is full.
- Consumer removes an element.
- Producer automatically resumes.

## Important BlockingQueue methods

| Method | Behavior |
| --- | --- |
| `put(e)` | Blocks if queue is full |
| `take()` | Blocks if queue is empty |
| `offer(e)` | Returns false if full |
| `poll()` | Returns null if empty |
| `peek()` | Reads head without removing |
| `size()` | Returns queue size |

## Types of BlockingQueue in Java

1. `ArrayBlockingQueue` – Fixed-capacity queue.
2. `LinkedBlockingQueue` – Linked-list-based queue.
3. `PriorityBlockingQueue` – Elements ordered by priority.
4. `SynchronousQueue` – Direct handoff between producer and consumer.
5. `DelayQueue` – Elements become available after a delay.

## Common interview question

Q: What is the difference between Queue and BlockingQueue?

| Queue | BlockingQueue |
| --- | --- |
| Generally does not wait for elements | Can wait for elements |
| No built-in blocking operations | Supports `put()` and `take()` |
| Thread safety depends on implementation | Designed for concurrent access |
| Used for general queue operations | Used in producer-consumer problems |

Key takeaway: BlockingQueue simplifies multithreading by handling waiting and thread coordination internally, making it especially useful for the Producer-Consumer design pattern.

---
Your list covers the 5 main implementations of `BlockingQueue` in Java from the `java.util.concurrent` package.

Here's a more detailed explanation with examples and key differences.

## Types of BlockingQueue in Java

### 1. ArrayBlockingQueue

- Uses a fixed-size array internally.
- Capacity must be specified during creation.
- FIFO (First-In-First-Out) ordering.
- Useful when you need a bounded queue.

java

```java
BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(5);

queue.put(10);
queue.put(20);

System.out.println(queue.take()); // 10
```

### 2. LinkedBlockingQueue

- Uses linked nodes internally.
- Can be bounded or effectively unbounded.
- FIFO ordering.
- Default capacity is `Integer.MAX_VALUE`.

java

```java
BlockingQueue<Integer> queue = new LinkedBlockingQueue<>();

queue.put(10);
queue.put(20);

System.out.println(queue.take()); // 10
```

### 3. PriorityBlockingQueue

- Elements are processed according to priority.
- Uses a priority heap internally.
- Default ordering is natural ordering.
- Effectively unbounded; does not block producers due to a capacity limit.

java

```java
BlockingQueue<Integer> queue = new PriorityBlockingQueue<>();

queue.put(30);
queue.put(10);
queue.put(20);

System.out.println(queue.take()); // 10
```

### 4. SynchronousQueue

- Does not store elements.
- Each insertion must wait for a corresponding removal.
- Direct handoff between producer and consumer.
- Useful in thread-pool implementations.

java

```java
BlockingQueue<Integer> queue = new SynchronousQueue<>();

// Producer thread
queue.put(100);

// Consumer thread
System.out.println(queue.take()); // 100
```

### 5. DelayQueue

- Elements become available only after their delay expires.
- Elements must implement the `Delayed` interface.
- Internally uses a priority heap.
- Useful for scheduling delayed tasks and cache expiration.

java

```java
BlockingQueue<Delayed> queue = new DelayQueue<>();
```

## Comparison of BlockingQueue Types

| Type | Internal Data Structure | Capacity | Ordering |
| --- | --- | --- | --- |
| ArrayBlockingQueue | Array | Fixed | FIFO |
| LinkedBlockingQueue | Linked List | Optional bounded | FIFO |
| PriorityBlockingQueue | Heap | Unbounded | Priority |
| SynchronousQueue | No storage | Zero | Direct handoff |
| DelayQueue | Heap | Unbounded | Delay-based |

## Important Interview Points

1. Which BlockingQueue has fixed capacity? ArrayBlockingQueue.
2. Which BlockingQueue doesn't store elements? SynchronousQueue.
3. Which BlockingQueue uses priority ordering? PriorityBlockingQueue.
4. Which BlockingQueue is used for delayed tasks? DelayQueue.
5. Which BlockingQueue supports FIFO ordering using linked nodes? LinkedBlockingQueue.
6. Which BlockingQueue is commonly used in thread pools? LinkedBlockingQueue and SynchronousQueue, depending on the executor configuration.

Interview tip: Understand the difference between `put()`, `take()`, `offer()`, and `poll()`:

- `put()` – Waits if the queue is full.
- `take()` – Waits if the queue is empty.
- `offer()` – Attempts insertion without waiting indefinitely.
- `poll()` – Attempts removal without waiting indefinitely.
