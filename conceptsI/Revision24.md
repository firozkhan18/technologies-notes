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


---

Java provides the `BlockingQueue` interface in the `java.util.concurrent` package. It has 7 commonly used implementations in the JDK.

## All BlockingQueue implementations in Java

| No. | Implementation | Description | Ordering |
| --- | --- | --- | --- |
| 1 | `ArrayBlockingQueue` | Fixed-capacity array-based queue | FIFO |
| 2 | `LinkedBlockingQueue` | Linked-node-based queue; bounded or effectively unbounded | FIFO |
| 3 | `PriorityBlockingQueue` | Elements retrieved according to priority | Priority |
| 4 | `SynchronousQueue` | Direct handoff; no internal storage | Handoff |
| 5 | `DelayQueue` | Elements available after their delay expires | Delay |
| 6 | `LinkedTransferQueue` | Supports transferring elements directly to waiting consumers | FIFO |
| 7 | `LinkedBlockingDeque` | Blocking double-ended queue; insertion and removal at both ends | FIFO / LIFO operations |

## 1. ArrayBlockingQueue

Bounded- Fixed capacity.
- Array-based implementation.
- FIFO ordering.
- Uses a single lock for blocking operations.

java

```java
BlockingQueue<Integer> q = new ArrayBlockingQueue<>(5);
```

## 2. LinkedBlockingQueue

Bounded / Unbounded- Linked-list-based implementation.
- Can specify capacity.
- Default capacity is `Integer.MAX_VALUE`.
- FIFO ordering.

java

```java
BlockingQueue<Integer> q = new LinkedBlockingQueue<>();
```

## 3. PriorityBlockingQueue

Priority-based- Uses a binary heap.
- Elements are retrieved according to priority.
- Requires natural ordering or a Comparator.
- Effectively unbounded.

java

```java
BlockingQueue<Integer> q = new PriorityBlockingQueue<>();
```

## 4. SynchronousQueue

Zero capacity- No internal storage.
- Producer and consumer must rendezvous.
- Every insertion requires a corresponding removal.

java

```java
BlockingQueue<Integer> q = new SynchronousQueue<>();
```

## 5. DelayQueue

Delay-based- Elements become available after a specified delay.
- Elements must implement `Delayed`.
- Useful for task scheduling and expiration mechanisms.

java

```java
BlockingQueue<Delayed> q = new DelayQueue<>();
```

## 6. LinkedTransferQueue

Transfer support- Linked-node-based queue.
- Supports direct transfer from producer to consumer.
- Provides `transfer()` and `tryTransfer()` methods.
- Effectively unbounded.

java

```java
TransferQueue<Integer> q = new LinkedTransferQueue<>();

q.put(100);
q.transfer(200);
```

## 7. LinkedBlockingDeque

Double-ended queue- Linked-list-based blocking deque.
- Supports insertion and removal from both ends.
- Can be bounded.
- Supports FIFO and LIFO usage.

java

```java
BlockingDeque<Integer> q = new LinkedBlockingDeque<>();

q.putFirst(10);
q.putLast(20);

System.out.println(q.takeFirst()); // 10
```

## Important classification

| Category | Implementations |
| --- | --- |
| Array-based | ArrayBlockingQueue |
| Linked-list-based | LinkedBlockingQueue, LinkedTransferQueue, LinkedBlockingDeque |
| Priority-based | PriorityBlockingQueue, DelayQueue |
| Zero-capacity | SynchronousQueue |
| Double-ended | LinkedBlockingDeque |
| Direct transfer | SynchronousQueue, LinkedTransferQueue |

## Important interview note

There are 7 commonly used concrete BlockingQueue implementations listed above in the standard JDK.

Other important related interfaces and classes:

- `BlockingDeque` – Extends `BlockingQueue` with operations at both ends.
- `TransferQueue` – Extends `BlockingQueue` with transfer operations.
- `ConcurrentLinkedQueue` – Thread-safe queue, but not a `BlockingQueue`.
- `ConcurrentLinkedDeque` – Thread-safe deque, but not a `BlockingDeque`.

Interview recommendation: Focus especially on `ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `SynchronousQueue`, and `DelayQueue`, then learn `LinkedTransferQueue` and `LinkedBlockingDeque`.


---
Here is an interview-focused explanation of all 7 Java BlockingQueue implementations, covering internal working, important methods, use cases, and frequently asked interview questions.

# 1. ArrayBlockingQueue

High interview priorityDefinition: A bounded blocking queue backed by a fixed-size array.

java

```java
BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(3);

queue.put(10);
queue.put(20);
queue.put(30);

// Blocks if queue is full
queue.put(40);

System.out.println(queue.take());
```

Important points:

- Fixed capacity.
- FIFO ordering.
- Uses a single lock for insertion and removal.
- Supports an optional fairness policy.
- Does not allow null elements.

Interview question: Why is ArrayBlockingQueue called bounded?

Because its capacity is fixed when the queue is created.

# 2. LinkedBlockingQueue

High interview priorityDefinition: A blocking queue backed by linked nodes.

java

```java
BlockingQueue<Integer> queue = new LinkedBlockingQueue<>(5);

queue.put(10);
queue.put(20);

System.out.println(queue.take());
```

Important points:

- Can be bounded or effectively unbounded.
- Default capacity is `Integer.MAX_VALUE`.
- FIFO ordering.
- Uses separate put and take locks.
- Does not allow null elements.

Interview question: Difference between ArrayBlockingQueue and LinkedBlockingQueue?

| ArrayBlockingQueue | LinkedBlockingQueue |
| --- | --- |
| Array-based | Linked-node-based |
| Fixed capacity | Configurable capacity |
| One main lock | Separate put/take locks |
| Memory allocated upfront | Nodes allocated as needed |

# 3. PriorityBlockingQueue

High interview priorityDefinition: An unbounded blocking queue that retrieves elements according to priority.

java

```java
BlockingQueue<Integer> queue = new PriorityBlockingQueue<>();

queue.put(30);
queue.put(10);
queue.put(20);

while (!queue.isEmpty()) {
    System.out.println(queue.take());
}

// Output:
// 10
// 20
// 30
```

Important points:

- Internally uses a binary heap.
- Natural ordering or custom Comparator.
- Effectively unbounded.
- Does not guarantee FIFO.
- Does not allow null elements.

Interview question: Does PriorityBlockingQueue maintain insertion order?

No. It retrieves elements according to priority, not insertion order.

# 4. SynchronousQueue

High interview priorityDefinition: A blocking queue with zero capacity that supports direct handoff between producer and consumer.

java

```java
BlockingQueue<Integer> queue = new SynchronousQueue<>();

Thread producer = new Thread(() -> {
    try {
        queue.put(100);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

Thread consumer = new Thread(() -> {
    try {
        System.out.println(queue.take());
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

consumer.start();
producer.start();
```

Important points:

- No internal storage.
- Producer waits until a consumer receives the element.
- Consumer waits until a producer provides an element.
- Supports fair and non-fair modes.
- Commonly used by `Executors.newCachedThreadPool()`.

Interview question: Can SynchronousQueue store multiple elements?

No. It has zero capacity. Each transfer requires a matching operation.

# 5. DelayQueue

High interview priorityDefinition: An unbounded blocking queue where elements become available only after their delay expires.

java

```java
class DelayedTask implements Delayed {

    private final long expiry;

    DelayedTask(long delay) {
        this.expiry = System.currentTimeMillis() + delay;
    }

    @Override
    public long getDelay(TimeUnit unit) {
        long remaining = expiry - System.currentTimeMillis();
        return unit.convert(remaining, TimeUnit.MILLISECONDS);
    }

    @Override
    public int compareTo(Delayed other) {
        return Long.compare(
            getDelay(TimeUnit.MILLISECONDS),
            other.getDelay(TimeUnit.MILLISECONDS)
        );
    }
}
```

Usage:

java

```java
BlockingQueue<Delayed> queue = new DelayQueue<>();

queue.put(new DelayedTask(5000));

Delayed task = queue.take();
```

Important points:

- Elements must implement `Delayed`.
- Internally uses a priority heap.
- Elements are retrieved only after their delay expires.
- Useful for scheduled tasks, cache expiration and timeout management.

Interview question: What happens if the delay has not expired?

The `take()` operation blocks until an element becomes available.

# 6. LinkedTransferQueue

Medium interview priorityDefinition: An unbounded linked queue that supports transferring elements directly to waiting consumers.

java

```java
TransferQueue<Integer> queue = new LinkedTransferQueue<>();

Thread producer = new Thread(() -> {
    try {
        queue.transfer(100);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

Thread consumer = new Thread(() -> {
    try {
        System.out.println(queue.take());
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
});

consumer.start();
producer.start();
```

Important points:

- Implements `TransferQueue`.
- Supports `transfer()` and `tryTransfer()`.
- Producer can wait until the consumer receives the element.
- Effectively unbounded.

Interview question: Difference between put() and transfer()?

- `put()` inserts an element without waiting for a consumer to receive it.
- `transfer()` waits until a consumer receives the element.

# 7. LinkedBlockingDeque

Medium interview priorityDefinition: A blocking double-ended queue backed by linked nodes.

java

```java
BlockingDeque<Integer> deque = new LinkedBlockingDeque<>(5);

deque.putFirst(10);
deque.putLast(20);

System.out.println(deque.takeFirst()); // 10
System.out.println(deque.takeLast());  // 20
```

Important points:

- Supports insertion and removal at both ends.
- Can have a bounded capacity.
- Supports FIFO and LIFO operations.
- Useful for producer-consumer and work-stealing-style designs.

Interview question: Difference between BlockingQueue and BlockingDeque?

`BlockingQueue` normally adds at one end and removes from the other, while `BlockingDeque` supports operations at both ends.

# 8. Complete comparison table

| Feature | Array | Linked | Priority | Synchronous | Delay | Transfer | Deque |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Implementation | ArrayBlockingQueue | LinkedBlockingQueue | PriorityBlockingQueue | SynchronousQueue | DelayQueue | LinkedTransferQueue | LinkedBlockingDeque |
| Capacity | Fixed | Configurable | Unbounded | Zero | Unbounded | Unbounded | Configurable |
| Ordering | FIFO | FIFO | Priority | Handoff | Delay | FIFO | Both ends |
| Null allowed | No | No | No | No | No | No | No |
| Blocking | Yes | Yes | Yes | Yes | Yes | Yes | Yes |

# 9. Most important interview questions

Try answering these without looking at the explanations.

Java BlockingQueue quiz

0/5 answered

1. Which BlockingQueue has zero capacity?

ArrayBlockingQueue

SynchronousQueue

PriorityBlockingQueue

2. Which BlockingQueue uses a binary heap?

LinkedBlockingQueue

ArrayBlockingQueue

PriorityBlockingQueue

3. Which queue supports transfer()?

LinkedTransferQueue

DelayQueue

ArrayBlockingQueue

4. Which queue supports insertion and removal at both ends?

PriorityBlockingQueue

LinkedBlockingDeque

SynchronousQueue

5. Which queue makes elements available after a delay?

DelayQueue

LinkedBlockingQueue

ArrayBlockingQueue

 Submit answers

My suggested preparation order:

1. ArrayBlockingQueue vs LinkedBlockingQueue.
2. SynchronousQueue and its relationship with thread pools.
3. PriorityBlockingQueue and DelayQueue.
4. LinkedTransferQueue and `transfer()`.
5. LinkedBlockingDeque and double-ended operations.

Also understand the difference between `put()`, `offer()`, `take()`, and `poll()` because these methods are frequently asked in Java multithreading interviews.
