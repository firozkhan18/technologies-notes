# Java HashMap Internals – Complete Explanation

Java's `HashMap` is a hash-table-based data structure that stores data in key-value pairs. Internally, it uses an array of buckets, linked lists, and (in certain situations) Red-Black Trees.

Let's understand how it works internally, especially from an interview and Java developer perspective.

## 1. Internal data structure

A HashMap internally maintains an array:

java

```java
Node<K, V>[] table;
```

Each array position is called a bucket.

A Node contains four things:

java

```java
static class Node<K, V> {
    final int hash;
    final K key;
    V value;
    Node<K, V> next;
}
```

- `hash`: Hash value of the key.
- `key`: Actual key.
- `value`: Actual value.
- `next`: Reference to the next node in case of collision.

Visual representation:

Medium

[medium.com](<https://medium.com/crack-java-interview/internal-working-of-hashmap-the-most-asked-java-interview-question-6bb8a2b027b9?utm_source=chatgpt.com>)

A bucket can contain:

- No node.
- One node.
- Multiple nodes connected through a linked list.
- A Red-Black Tree when collisions become sufficiently high.

## 2. How HashMap works internally

Let's consider:

java

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Apple");
map.put(2, "Banana");
map.put(3, "Orange");
```

When we call:

java

```java
map.put(1, "Apple");
```

Java performs the following steps.

Step 1: Calculate hash code

java

```java
key.hashCode();
```

For Integer `1`, the hash code is `1`.

Step 2: Calculate the spread hash

Java HashMap uses:

java

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

It XORs the lower and upper portions of the hash to improve distribution.

Step 3: Calculate bucket index

java

```java
index = (n - 1) & hash;
```

Where:

- `n` = capacity of the HashMap.
- `hash` = spread hash.

For example, if capacity is 16:

java

```java
index = (16 - 1) & 1;
index = 15 & 1;
index = 1;
```

So the key-value pair goes into bucket 1.

How Hashing Works in HashMap – Step-by-Step Explanation with Diagrams and Code | prgrmmng.com

[prgrmmng.com](<https://prgrmmng.com/how-hashing-works-in-hashmap?utm_source=chatgpt.com>)

## 3. What happens when two keys have the same bucket index?

This situation is called a collision.

For example:

java

```java
map.put(1, "Apple");
map.put(17, "Mango");
```

Assuming capacity is 16:

java

```java
Index for 1 = 1
Index for 17 = 1
```

Both keys go into the same bucket.

HashMap handles this using a linked list (or a tree when the bucket becomes sufficiently large).

Hashmap Algorithm Java at Jack Radcliffe blog

[storage.googleapis.com](<https://storage.googleapis.com/defnvhuzlgiwfe/hashmap-algorithm-java.html?utm_source=chatgpt.com>)

The bucket looks like:

text

```text
Bucket 1

[1, Apple] -> [17, Mango] -> null
```

When retrieving a value, HashMap:

1. Calculates the hash.
2. Finds the bucket index.
3. Checks the hash value.
4. Checks key equality using `equals()`.
5. Returns the matching value.

This is why both `hashCode()` and `equals()` are important.

## 4. What is the load factor?

Load factor determines when HashMap should increase its capacity.

Default values:

| Property | Value |
| --- | --- |
| Initial capacity | 16 |
| Default load factor | 0.75 |
| Initial threshold | 12 |

Formula:

$$
Threshold = Capacity \times LoadFactor
$$

For example:

$$
16 \times 0.75 = 12
$$

When the number of entries exceeds 12, HashMap resizes.

## 5. What happens during resizing?

Suppose:

java

```java
HashMap<Integer, String> map = new HashMap<>(16);
```

Initially:

text

```text
Capacity = 16
Threshold = 12
```

When the 13th entry is inserted, the capacity increases.

text

```text
Old capacity = 16
New capacity = 32

Old threshold = 12
New threshold = 24
```

The internal array is recreated, and existing entries are redistributed into the new buckets.

This process is called rehashing.

An interesting optimization: Java HashMap uses power-of-two capacities. During doubling, an existing node either:

- Stays at its original bucket index.
- Moves to its original index + old capacity.

This avoids recalculating everything using a completely new hash operation.

GitHub

+1

## 6. What is Treeification?

Imagine many keys repeatedly collide and end up in the same bucket.

Searching a linked list could take O(n).

To improve performance, Java 8 introduced tree bins using Red-Black Trees.

🧠 How HashMap Works Internally After Java 8 (With Visual Diagrams) | by Priyaranjanpatra | Medium

[medium.com](<https://medium.com/%40priyaranjanpatraa/how-hashmap-works-internally-after-java-8-with-visual-diagrams-cba0725de9e8?utm_source=chatgpt.com>)

Important constants in modern OpenJDK HashMap:

| Constant | Value |
| --- | --- |
| TREEIFY\_THRESHOLD | 8 |
| UNTREEIFY\_THRESHOLD | 6 |
| MIN\_TREEIFY\_CAPACITY | 64 |

How it works:

- When a bucket becomes sufficiently populated (treeification is triggered on insertion when the bin already has 8 nodes), it may convert into a Red-Black Tree.
- If capacity is less than 64, HashMap resizes instead of treeifying.
- When a tree bin becomes sufficiently small, it can convert back into a linked list.

Tree-based lookup can achieve O(log n) under the appropriate hash and key-ordering conditions.

GitHub

+1

## 7. How does get() work internally?

Consider:

java

```java
map.get(17);
```

Internally:

text

```text
1. Calculate hash of key 17
          |
          v
2. Calculate bucket index
          |
          v
3. Find the bucket
          |
          v
4. Compare hash values
          |
          v
5. Compare keys using equals()
          |
          v
6. Return matching value
```

Simplified code:

java

```java
public V get(Object key) {
    Node<K, V> node = getNode(hash(key));

    return node == null ? null : node.value;
}
```

The actual implementation also handles bucket traversal and tree bins.

## 8. Why are hashCode() and equals() important?

This is one of the most frequently asked Java interview questions.

Consider:

java

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;

        if (!(obj instanceof Employee)) return false;

        Employee e = (Employee) obj;
        return this.id == e.id;
    }

    @Override
    public int hashCode() {
        return Integer.hashCode(id);
    }
}
```

Now:

java

```java
Employee e1 = new Employee(101);
Employee e2 = new Employee(101);

map.put(e1, "John");

System.out.println(map.get(e2));
```

Output:

text

```text
John
```

Why?

Because:

- Both objects have the same hash code.
- Both objects are logically equal according to `equals()`.
- HashMap identifies them as the same key.

Important contract:

1. If two objects are equal according to `equals()`, they must have the same hash code.
2. Two objects having the same hash code do not necessarily have to be equal.

Also, avoid modifying fields used in `equals()` and `hashCode()` while an object is being used as a HashMap key.

## 9. Time complexity

| Operation | Average | Worst case |
| --- | --- | --- |
| put() | O(1) | O(n) |
| get() | O(1) | O(n) |
| remove() | O(1) | O(n) |
| containsKey() | O(1) | O(n) |

Tree bins can improve collision-heavy lookup to O(log n) under suitable conditions.

## 10. Important HashMap interview questions

Here are questions worth preparing:

1. How does HashMap work internally?
2. What happens when two keys have the same hash code?
3. How does HashMap handle collisions?
4. What is the difference between HashMap and Hashtable?
5. Why is the default load factor 0.75?
6. What happens when HashMap reaches its threshold?
7. What is rehashing?
8. What is treeification?
9. Why was the Red-Black Tree introduced in Java 8?
10. Why should we override both `equals()` and `hashCode()`?
11. Can HashMap store null keys and null values?
12. Is HashMap thread-safe?
13. What happens if we use a mutable object as a key?
14. Why is HashMap capacity always a power of two?
15. What is the difference between HashMap and ConcurrentHashMap?

## 11. Complete internal flow

Medium

[medium.com](<https://medium.com/%40divyabalagopal2000/the-only-hashmap-internals-guide-you-need-for-java-interviews-notion-notes-622fc2868948?utm_source=chatgpt.com>)

The most important things to remember:

- HashMap uses an array of buckets.
- Each bucket can contain linked-list nodes or tree nodes.
- Hashing determines the bucket index.
- `equals()` identifies the actual key.
- Default capacity is 16.
- Default load factor is 0.75.
- Resizing approximately doubles capacity.
- Java 8 introduced Red-Black Tree bins.
- HashMap is not thread-safe.

Official references:

- [Oracle Java HashMap documentation](<https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/HashMap.html?utm_source=chatgpt.com>)
- [OpenJDK HashMap source code](<https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/HashMap.java?utm_source=chatgpt.com>)

If you're preparing for Java backend interviews, the next most valuable topic is understanding HashMap's internal `put()` and `get()` methods line by line from actual OpenJDK source code, including a dry run with collisions and resizing.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Mon, Nov 9, 4:26 AM
to me

# Java ConcurrentHashMap Internals – Complete Explanation

`ConcurrentHashMap` is a thread-safe Map implementation in Java that allows multiple threads to read and update data concurrently without locking the entire Map.

It is part of:

java

```java
java.util.concurrent.ConcurrentHashMap
```

The most important difference between `HashMap` and `ConcurrentHashMap` is how they handle concurrent access.

## 1. Why do we need ConcurrentHashMap?

Consider a normal HashMap:

java

```java
Map<Integer, String> map = new HashMap<>();

Thread t1 = new Thread(() -> {
    map.put(1, "Apple");
});

Thread t2 = new Thread(() -> {
    map.put(2, "Banana");
});
```

If both threads modify the HashMap simultaneously, race conditions and data corruption can occur.

We could synchronize the entire Map:

java

```java
Map<Integer, String> map =
    Collections.synchronizedMap(new HashMap<>());
```

But this approach can limit concurrency because operations require synchronization on the same Map-level lock.

Instead, Java provides:

java

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();
```

It allows multiple threads to operate concurrently while maintaining thread safety.

## 2. Internal data structure of ConcurrentHashMap

In Java 8 and later, ConcurrentHashMap internally uses:

- Array of buckets.
- Linked lists for collision handling.
- Red-Black Trees for heavily populated buckets.
- CAS (Compare-And-Swap).
- `synchronized` blocks for certain bucket-level updates.

Simplified internal structure:

java

```java
transient volatile Node<K,V>[] table;
```

Internal Node structure:

java

```java
static class Node<K,V> {
    final int hash;
    final K key;
    volatile V val;
    volatile Node<K,V> next;
}
```

Visual representation:

Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium

[medium.com](<https://medium.com/%40gaddamnaveen192/java-8-concurrenthashmap-internals-how-cas-killed-segment-locks-652227349d25?utm_source=chatgpt.com>)

Important: Java 8 removed the old Segment-based locking approach and introduced CAS and bucket-level synchronization.

## 3. How ConcurrentHashMap put() works internally

Consider:

java

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();

map.put(1, "Apple");
map.put(2, "Banana");
```

When we call `put()`, Java follows these steps.

### Step 1: Calculate hash

java

```java
hash = spread(key.hashCode());
```

The hash determines which bucket will store the entry.

### Step 2: Calculate bucket index

java

```java
index = (n - 1) & hash;
```

Here, `n` is the current table capacity.

### Step 3: Check whether the bucket is empty

If the bucket is empty, ConcurrentHashMap attempts to insert the node using CAS.

java

```java
casTabAt(table, index, null, newNode);
```

CAS means Compare-And-Swap.

It performs an atomic operation:

- Check whether the bucket still contains `null`.
- If yes, insert the new node.
- If another thread has already inserted something, CAS fails.

This avoids acquiring a lock when inserting into an empty bucket.

### Step 4: What if the bucket is already occupied?

Suppose two keys produce the same bucket index.

java

```java
map.put(1, "Apple");
map.put(17, "Mango");
```

The bucket might look like:

text

```text
Bucket 1

[1, Apple] -> [17, Mango] -> null
```

ConcurrentHashMap uses synchronization on the first node of that bucket while modifying the linked list or tree.

Simplified example:

java

```java
synchronized (firstNode) {
    // Check bucket again
    // Insert or update node
}
```

This is important:

ConcurrentHashMap does not lock the entire Map for every put operation.

Different buckets can be modified concurrently.

ConcurrentHashMap in Java With Examples | Tech Tutorials

[netjstech.com](<https://www.netjstech.com/2016/01/concurrenthashmap-in-java.html?utm_source=chatgpt.com>)

## 4. What is CAS (Compare-And-Swap)?

CAS is one of the most important concepts behind ConcurrentHashMap.

Suppose two threads want to insert into the same empty bucket.

text

```text
Initial bucket = null

Thread 1 wants to insert Apple
Thread 2 wants to insert Mango
```

Both threads attempt CAS.

CAS operation

# null

Initial bucket value

Thread 1

Expected: null

New value: Apple

CAS succeeds

Thread 2

Expected: null

New value: Mango

CAS fails

# Apple

Final bucket value

Thread 2 retries and follows the occupied-bucket synchronization path.

CAS is an atomic CPU-supported operation exposed through Java concurrency mechanisms. It avoids traditional locking for certain operations.

## 5. How ConcurrentHashMap get() works internally

This is an especially interesting part.

Consider:

java

```java
String value = map.get(1);
```

The internal process is approximately:

1. Calculate the key's hash.
2. Calculate the bucket index.
3. Read the bucket.
4. Compare hash and key.
5. Traverse the linked list or tree if necessary.
6. Return the value.

Simplified code:

java

```java
public V get(Object key) {
    // Calculate hash
    // Locate bucket
    // Search matching node
    // Return value
}
```

Important get() generally does not acquire a lock.

ConcurrentHashMap uses volatile fields and memory-ordering guarantees to make updates visible to readers.

This is why reads can happen concurrently with writes without locking the whole Map.

## 6. How does resizing work?

Suppose the ConcurrentHashMap capacity reaches its resizing threshold.

The internal array needs to grow.

Unlike a simple single-threaded resize, ConcurrentHashMap can perform resizing cooperatively with multiple threads.

For example:

text

```text
Old table: 16 buckets

        |
        v

Resize starts

        |
        v

New table: 32 buckets

        |
        v

Multiple threads help transfer entries
```

An important internal concept is the ForwardingNode.

Its hash is:

java

```java
MOVED = -1;
```

It indicates that a bucket has already been transferred or is being managed as part of the resize process.

When another thread encounters a ForwardingNode, it can help with the transfer.

JUC源码学习笔记8——ConcurrentHashMap源码分析1 如何实现低粒度锁的插入，如何实现统计元素个数，如何实现并发扩容迁移 - Cuzzz - 博客园

[cnblogs.com](<https://www.cnblogs.com/cuzzz/p/17233708.html?utm_source=chatgpt.com>)

This mechanism allows multiple threads to participate in resizing instead of relying on one thread to perform all the work.

## 7. What is Segment locking? Java 7 vs Java 8

This is one of the most frequently asked interview questions.

Java 7

Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium

- Uses Segment array.
- Each Segment acts as a lock.
- Multiple segments allow concurrent updates.
- Default concurrency level was 16.

Java 8+

Concurrency-Safe Does Not Mean Logic-Safe | by Ankit Kumar Srivastava | Jan, 2026 | Medium

- No Segment array.
- Uses CAS.
- Uses bucket-level synchronization.
- Supports tree bins.

| Feature | Java 7 | Java 8+ |
| --- | --- | --- |
| Internal structure | Segments | Bucket array |
| Locking | Segment-level | Bin-level |
| CAS | Limited use | Extensive use |
| Collision handling | Linked list | List + Red-Black Tree |
| Reads | Mostly lock-free | Lock-free |
| Resizing | Segment-based | Cooperative transfer |

Interview takeaway: Java 8 improved concurrency by eliminating Segment-based locking and introducing finer-grained synchronization.

## 8. How does ConcurrentHashMap handle collisions?

Similar to HashMap, ConcurrentHashMap uses linked lists and Red-Black Trees.

Important constants in modern OpenJDK implementations:

| Constant | Value |
| --- | --- |
| TREEIFY\_THRESHOLD | 8 |
| UNTREEIFY\_THRESHOLD | 6 |
| MIN\_TREEIFY\_CAPACITY | 64 |

When a bucket becomes heavily populated, it can be converted into a Red-Black Tree, provided the table is large enough.

This improves collision-heavy lookup performance.

## 9. Why doesn't ConcurrentHashMap allow null keys or values?

Consider:

java

```java
ConcurrentHashMap<String, String> map =
    new ConcurrentHashMap<>();

map.put(null, "Apple"); // NullPointerException
map.put("A", null); // NullPointerException
```

Both are prohibited.

Why?

Consider:

java

```java
String value = map.get("A");
```

If `null` values were allowed, how would we distinguish between:

- Key doesn't exist.
- Key exists but its value is null.

ConcurrentHashMap avoids this ambiguity.

Unlike HashMap, it doesn't allow null keys either.

## 10. Is ConcurrentHashMap completely thread-safe?

Yes, its individual operations are designed to be thread-safe.

However, consider:

java

```java
if (!map.containsKey("A")) {
    map.put("A", "Apple");
}
```

This is not an atomic compound operation.

Two threads could both pass the `containsKey()` check.

Instead, use:

java

```java
map.putIfAbsent("A", "Apple");
```

Other useful atomic methods:

java

```java
map.putIfAbsent("A", "Apple");

map.computeIfAbsent("B", key -> "Banana");

map.computeIfPresent("A",
    (key, value) -> value.toUpperCase());

map.merge("A", "Apple",
    (oldValue, newValue) -> oldValue + newValue);
```

These methods provide atomic operations for the relevant key.

## 11. What happens internally when two threads update different keys?

Consider:

java

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();

Thread t1 = new Thread(() ->
    map.put(1, "Apple"));

Thread t2 = new Thread(() ->
    map.put(2, "Banana"));
```

If both keys map to different buckets, their bucket updates can happen concurrently.

If both keys map to the same bucket, synchronization may be required.

This is the fundamental principle behind ConcurrentHashMap's concurrency model.

## 12. ConcurrentHashMap vs HashMap vs Hashtable

| Feature | HashMap | Hashtable | ConcurrentHashMap |
| --- | --- | --- | --- |
| Thread-safe | No | Yes | Yes |
| Null key | One | No | No |
| Null values | Yes | No | No |
| Locking | None | Entire Map | Bucket-level updates |
| Concurrent reads | No guarantees | Synchronized | Generally lock-free |
| Performance under concurrency | Unsafe | Often limited | Better scalability |

## 13. Important internal concepts to remember

These are the important fields and mechanisms you should recognize when reading the OpenJDK source code.

| Internal concept | Purpose |
| --- | --- |
| `table` | Bucket array |
| `Node` | Stores key-value entries |
| `TreeBin` | Manages tree-based buckets |
| `ForwardingNode` | Indicates a bucket is being transferred |
| `sizeCtl` | Controls initialization and resizing |
| `transferIndex` | Coordinates bucket transfer work |
| `baseCount` | Maintains a base count of entries |
| `CounterCell` | Helps maintain counts under contention |
| CAS | Performs atomic updates |
| `synchronized` | Coordinates updates within a bin |

## 14. Most important interview questions

Try answering these without looking at the explanation.

Test your understanding

0/6 answered

1. Does ConcurrentHashMap lock the entire Map during put()?

Yes

No

2. Does get() generally acquire a lock?

Yes

No

3. What replaced Segment locking in Java 8?

CAS and synchronized bin updates

ReadWriteLock

Global synchronized block

4. What is a ForwardingNode used for?

Collision detection

Resize coordination

Null handling

5. Can ConcurrentHashMap store null values?

Yes

No

6. Which method atomically inserts a value only if the key is absent?

put()

putIfAbsent()

containsKey()

 Check answers

## 15. Recommended source-code reading

The best way to master ConcurrentHashMap is to inspect these methods in the OpenJDK source:

1. `putVal()` – Understand CAS and synchronized bucket updates.
2. `get()` – Understand lock-free reads.
3. `initTable()` – Understand initialization.
4. `addCount()` – Understand concurrent size tracking.
5. `transfer()` – Understand concurrent resizing.
6. `treeifyBin()` – Understand conversion to tree bins.
7. `computeIfAbsent()` – Understand atomic per-key computation.

Official source: [OpenJDK ConcurrentHashMap.java](<https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java?utm_source=chatgpt.com>).

My recommendation: Focus especially on `putVal()`, `get()`, and `transfer()`. These three methods explain most of the important ConcurrentHashMap internals and are particularly valuable for senior Java developer interviews.

---
# Java ForkJoin Framework Internals – Complete Explanation

The ForkJoin Framework is a Java concurrency framework designed to execute large tasks by breaking them into smaller subtasks and processing those subtasks in parallel.

It was introduced in Java 7.

The main idea is:

Divide a large task → Fork smaller tasks → Execute in parallel → Join results.

It is especially useful for:

- CPU-intensive operations.
- Recursive algorithms.
- Large collection processing.
- Parallel computations.
- Divide-and-conquer algorithms.

The main classes are:

java

```java
java.util.concurrent.ForkJoinPool
java.util.concurrent.ForkJoinTask
java.util.concurrent.RecursiveTask
java.util.concurrent.RecursiveAction
```

## 1. Why do we need ForkJoin?

Imagine we need to calculate the sum of 1 million integers.

A traditional approach:

java

```java
int sum = 0;

for (int i = 0; i < 1_000_000; i++) {
    sum += numbers[i];
}
```

This executes sequentially using one thread.

With ForkJoin, we divide the task into smaller tasks.

🚀 Demystifying Java’s ForkJoinPool: A Simple Guide to Parallel Performance

[linkedin.com](<https://www.linkedin.com/pulse/demystifying-javas-forkjoinpool-simple-guide-parallel-rahin-awadiya-dpndc?utm_source=chatgpt.com>)

For example:

text

```text
              Sum(1, 1000000)
                     |
           ---------------------
           | |
       Sum(1,500000) Sum(500001,1000000)
           | |
       --------- ---------
       | | | |
      ... ... ... ...
```

Each smaller task can execute independently on a different worker thread.

Finally, results are combined.

## 2. Important components of ForkJoin Framework

There are four important components.

### A. ForkJoinPool

It is the thread pool responsible for managing worker threads and executing ForkJoin tasks.

java

```java
ForkJoinPool pool = new ForkJoinPool();
```

Internally, it manages:

- Worker threads.
- Work queues.
- Task scheduling.
- Work stealing.
- Parallel execution.

### B. ForkJoinTask

It represents a task that can be executed by ForkJoinPool.

It provides methods such as:

java

```java
fork();
join();
invoke();
```

### C. RecursiveTask

Used when a task needs to return a result.

java

```java
class SumTask extends RecursiveTask<Long> {
}
```

### D. RecursiveAction

Used when a task does not need to return a result.

java

```java
class PrintTask extends RecursiveAction {
}
```

| Class | Returns result? |
| --- | --- |
| RecursiveTask | Yes |
| RecursiveAction | No |
| ForkJoinTask | Base abstraction |

## 3. How ForkJoin works internally

Let's understand the execution flow.

Suppose we submit a large task to ForkJoinPool.

java

```java
pool.invoke(task);
```

The framework performs these steps:

1. Receives the main task.
2. Divides it into smaller subtasks using `compute()`.
3. Forks subtasks into worker queues.
4. Worker threads execute tasks.
5. Idle workers steal tasks from other workers.
6. Parent tasks join child results.
7. Final result is returned.

Java Multithreading, Concurrency, and Parallelism — Part 22.3 | by KRISHNA KISHORE V | Medium

[krishnakishorev.medium.com](<https://krishnakishorev.medium.com/java-multithreading-concurrency-and-parallelism-part-22-3-9bc0429adc2b?utm_source=chatgpt.com>)

The most important concept here is Work Stealing.

## 4. Work Stealing – Most Important Concept

Work stealing is the core mechanism of ForkJoinPool.

Every worker thread maintains its own work queue (Deque).

For example:

text

```text
              ForkJoinPool
                   |
       -------------------------
       | | |
     Worker 1 Worker 2 Worker 3
       | | |
     Queue 1 Queue 2 Queue 3
       | | |
     Task A Task D Task G
     Task B Task E Task H
     Task C Task F Task I
```

Suppose:

- Worker 1 has 10 tasks.
- Worker 2 has 2 tasks.
- Worker 3 has no tasks.

Worker 3 doesn't remain idle. It attempts to steal work from another worker.

### How stealing happens

ForkJoinPool uses a special double-ended queue (Deque).

- Owner thread generally pushes tasks at the top.
- Owner thread generally pops tasks from the top.
- Other workers steal tasks from the base (opposite end).

Task Parallel and Work Stealing Models | Parallel and... | Fiveable

[fiveable.me](<https://fiveable.me/parallel-and-distributed-computing/unit-3/task-parallel-work-stealing-models/study-guide/WLbN9CSdn1GHvuv9?utm_source=chatgpt.com>)

Example:

text

```text
Worker 1 Queue:

BASE TOP
 | |
 v v
[Task A] [Task B] [Task C] [Task D]

Worker 1 executes Task D.

Worker 3 steals Task A.
```

Why opposite ends?

Because it reduces contention between the owner and stealing workers.

In modern OpenJDK implementations, queue slots and indices use atomic and ordered memory operations to coordinate concurrent access.

GitHub

+1

## 5. Fork() vs Join() vs Invoke()

These three methods are extremely important.

| Method | Purpose |
| --- | --- |
| `fork()` | Schedules task asynchronously |
| `join()` | Waits for task completion and retrieves result |
| `invoke()` | Executes or schedules task and waits for result |

Example:

java

```java
class SumTask extends RecursiveTask<Integer> {

    protected Integer compute() {

        // Divide task
        // Fork subtasks
        // Join results

        return 100;
    }
}
```

### Understanding fork()

java

```java
SumTask task = new SumTask();

task.fork();
```

The task is scheduled for asynchronous execution, typically through the current ForkJoinPool.

### Understanding join()

java

```java
int result = task.join();
```

The current task waits for the result.

An important optimization: a worker waiting on a child task may help execute that task or related tasks instead of simply blocking.

### Understanding invoke()

java

```java
int result = pool.invoke(task);
```

It submits the task and waits for its completion.

## 6. Complete example: ForkJoin RecursiveTask

Let's calculate the sum of an integer array using ForkJoin.

java

```java
import java.util.concurrent.*;

class SumTask extends RecursiveTask<Long> {

    private final int[] arr;
    private final int start;
    private final int end;

    private static final int THRESHOLD = 1000;

    SumTask(int[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {

        // Base condition
        if (end - start <= THRESHOLD) {

            long sum = 0;

            for (int i = start; i < end; i++) {
                sum += arr[i];
            }

            return sum;
        }

        // Divide task
        int mid = (start + end) / 2;

        SumTask left =
            new SumTask(arr, start, mid);

        SumTask right =
            new SumTask(arr, mid, end);

        // Fork left task
        left.fork();

        // Execute right task directly
        long rightResult = right.compute();

        // Join left task
        long leftResult = left.join();

        return leftResult + rightResult;
    }
}

public class Main {

    public static void main(String[] args) {

        int[] arr = new int[100000];

        for (int i = 0; i < arr.length; i++) {
            arr[i] = i + 1;
        }

        ForkJoinPool pool = new ForkJoinPool();

        SumTask task =
            new SumTask(arr, 0, arr.length);

        long result = pool.invoke(task);

        System.out.println(result);

        pool.shutdown();
    }
}
```

Output:

text

```text
5000050000
```

Why do we call `right.compute()` instead of `right.fork()`?

This is an important optimization.

- `left.fork()` schedules the left task for another worker.
- `right.compute()` allows the current worker to execute the right task.
- `left.join()` collects the left result.

This reduces unnecessary task scheduling and helps maintain efficient work distribution.

## 7. Internal WorkQueue architecture

This is where the actual ForkJoinPool implementation becomes interesting.

Internally, ForkJoinPool maintains worker-specific queues using an internal class called:

java

```java
WorkQueue
```

A WorkQueue behaves like a specialized Deque.

Important operations:

| Operation | Meaning | Usually performed by |
| --- | --- | --- |
| push | Add task | Owner worker |
| pop | Remove local task | Owner worker |
| poll | Steal task | Other worker |

The queue is implemented using a circular array with indexes commonly represented by:

java

```java
int base;
int top;
```

Conceptually:

text

```text
          WorkQueue

base top
  | |
  v v
[Task A] [Task B] [Task C] [Task D]
```

- `base` identifies the oldest available task.
- `top` identifies the position for the next task.
- Owner generally removes from `top`.
- Stealing workers generally remove from `base`.

CAS operations help resolve races when multiple workers attempt to access the same task.

This design reduces contention and allows efficient work distribution.

GitHub

+1

## 8. What is ForkJoinPool parallelism?

Parallelism determines the target number of worker threads actively processing tasks.

Example:

java

```java
ForkJoinPool pool = new ForkJoinPool(4);
```

This configures the pool with target parallelism of 4.

Conceptually:

text

```text
ForkJoinPool(4)

Worker-1
Worker-2
Worker-3
Worker-4
```

You can check parallelism:

java

```java
System.out.println(pool.getParallelism());
```

You can also use the common pool:

java

```java
ForkJoinPool.commonPool();
```

The common pool is shared by many Java parallel-processing facilities, including parallel streams.

Useful monitoring methods:

java

```java
pool.getPoolSize();
pool.getActiveThreadCount();
pool.getStealCount();
pool.getQueuedTaskCount();
pool.getParallelism();
```

`getStealCount()` is particularly useful when investigating work distribution.

## 9. What is asyncMode in ForkJoinPool?

ForkJoinPool supports two scheduling modes.

java

```java
ForkJoinPool pool =
    new ForkJoinPool(
        4,
        ForkJoinPool.defaultForkJoinWorkerThreadFactory,
        null,
        true
    );
```

The last argument is `asyncMode`.

| Mode | Local task scheduling |
| --- | --- |
| `false` | Generally LIFO |
| `true` | FIFO |

LIFO mode:

- Last task submitted is generally executed first by its owner.
- Useful for recursive fork/join computations.
- Default mode.

FIFO mode:

- Older tasks are generally processed first.
- Can be useful for event-style tasks that are not joined.

## 10. What happens if a worker blocks?

Consider:

java

```java
protected Integer compute() {

    Thread.sleep(5000);

    return 100;
}
```

If a worker blocks on I/O, a database call, or a sleep operation, it cannot execute other tasks during that period.

This can reduce ForkJoinPool throughput.

ForkJoinPool has a mechanism called `ManagedBlocker`:

java

```java
ForkJoinPool.ManagedBlocker
```

It allows the pool to account for certain blocking operations and potentially compensate by activating or creating additional workers.

Example structure:

java

```java
ForkJoinPool.managedBlock(
    new ForkJoinPool.ManagedBlocker() {

        private boolean done;

        @Override
        public boolean block()
                throws InterruptedException {

            if (!done) {
                Thread.sleep(1000);
                done = true;
            }

            return true;
        }

        @Override
        public boolean isReleasable() {
            return done;
        }
    }
);
```

Important: ManagedBlocker does not guarantee compensation for every blocking situation.

Oracle Docs

+1

## 11. RecursiveTask vs RecursiveAction vs CountedCompleter

| Feature | RecursiveTask | RecursiveAction | CountedCompleter |
| --- | --- | --- | --- |
| Returns result | Yes | No | Optional |
| Recursive execution | Yes | Yes | Yes |
| Completion mechanism | Join | Join | Pending count |
| Best use | Calculations | Bulk operations | Complex task dependencies |

`CountedCompleter` is particularly useful when you have many subtasks and want to trigger completion when all required subtasks finish, without relying on the usual nested `join()` pattern.

## 12. ForkJoinPool vs ExecutorService

| Feature | ForkJoinPool | ThreadPoolExecutor |
| --- | --- | --- |
| Main purpose | Divide-and-conquer tasks | General task execution |
| Scheduling | Work stealing | Shared work queue |
| Queues | Worker-specific Deques and submission queues | Typically shared queue |
| Task splitting | Built-in task framework | Usually application-managed |
| Best suited for | CPU-intensive recursive work | General asynchronous work |
| Load balancing | Work stealing | Queue-based scheduling |

## 13. Complete internal execution flow

OpenClassrooms

[openclassrooms.com](<https://openclassrooms.com/en/courses/5684021-scale-up-your-code-with-java-concurrency/6660941-create-a-recursive-solution-using-fork-join?utm_source=chatgpt.com>)

Let's summarize the complete lifecycle:

text

```text
        Main Thread
             |
             v
       ForkJoinPool
             |
             v
       Submit Task
             |
             v
       Worker Queue
             |
             v
       Worker Thread
             |
             v
       compute()
             |
       -------------
       | |
       v v
    Left Task Right Task
       | |
      fork() compute()
       | |
       v v
   Worker Queue Current Worker
       |
       v
   Work Stealing
       |
       v
    Other Worker
       |
       v
      join()
       |
       v
   Combine Results
       |
       v
    Final Result
```

## 14. Most important ForkJoinPool interview questions

1. What is the ForkJoin Framework?
2. What is work stealing?
3. How does ForkJoinPool internally manage worker threads?
4. Why does each worker have its own Deque?
5. What is the difference between `fork()`, `join()` and `invoke()`?
6. What is the difference between RecursiveTask and RecursiveAction?
7. How does ForkJoinPool balance workloads?
8. What happens when one worker has no tasks?
9. What is the difference between LIFO and FIFO scheduling?
10. What is ForkJoinPool.commonPool()?
11. What happens when a worker blocks?
12. What is ManagedBlocker?
13. How does ForkJoinPool handle task completion?
14. What is CountedCompleter?
15. How does parallelStream() use ForkJoinPool?

## 15. Important source code methods to study

If you want to understand the actual OpenJDK implementation, study these:

| Method / Class | What to understand |
| --- | --- |
| `ForkJoinPool.externalSubmit()` | External task submission |
| `ForkJoinPool.runWorker()` | Worker execution loop |
| `WorkQueue.push()` | Adding tasks |
| `WorkQueue.pop()` | Local task execution |
| `WorkQueue.poll()` | Work stealing |
| `ForkJoinTask.fork()` | Task scheduling |
| `ForkJoinTask.join()` | Task completion and helping |
| `ForkJoinTask.invoke()` | Synchronous task execution |
| `ForkJoinPool.signalWork()` | Activating workers |

Source code: [OpenJDK ForkJoinPool.java](<https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/util/concurrent/ForkJoinPool.java?utm_source=chatgpt.com>).

Official documentation: [Java ForkJoinPool API documentation](<https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/ForkJoinPool.html?utm_source=chatgpt.com>).

## 16. Key takeaways for senior Java interviews

Remember these seven points:

1. ForkJoinPool uses work stealing for load balancing.
2. Each worker maintains its own work-stealing Deque.
3. The owner generally processes tasks in LIFO order.
4. Other workers steal older tasks from the opposite end.
5. `RecursiveTask` returns a result; `RecursiveAction` does not.
6. `join()` can help execute pending tasks rather than simply blocking.
7. ForkJoinPool is best suited to CPU-intensive divide-and-conquer workloads, not arbitrary blocking I/O.

Recommended next topic: Understand how `parallelStream()` internally uses ForkJoinPool, including Spliterator, task splitting, common pool execution, and parallel reduction. This connects ForkJoin internals directly to real-world Java backend development.

---
# Custom ForkJoinPool in Java – Complete Explanation

A Custom ForkJoinPool allows us to create our own ForkJoinPool with a specific level of parallelism, rather than relying on Java's shared `ForkJoinPool.commonPool()`.

It is useful when:

- You want to control the number of worker threads.
- You want to isolate CPU-intensive tasks.
- You don't want your tasks competing with common-pool workloads.
- You want separate execution environments for different workloads.
- You want to customize worker thread creation and exception handling.

## 1. CommonPool vs Custom ForkJoinPool

By default, Java provides a shared pool:

java

```java
ForkJoinPool.commonPool();
```

You can create your own pool:

java

```java
ForkJoinPool customPool = new ForkJoinPool(4);
```

Comparison:

| Feature | CommonPool | Custom ForkJoinPool |
| --- | --- | --- |
| Creation | JVM-managed | Developer-created |
| Parallelism | JVM-configured | Developer-configured |
| Shared | Yes | Usually dedicated |
| Configuration | Limited | Flexible |
| Shutdown | Should not shut down | Can shut down |
| Use case | General parallel execution | Workload isolation |

## 2. Creating a Custom ForkJoinPool

The simplest approach:

java

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args) {

        ForkJoinPool customPool =
            new ForkJoinPool(4);

        System.out.println(
            customPool.getParallelism()
        );

        customPool.shutdown();
    }
}
```

Output:

text

```text
4
```

Here, `4` represents the target parallelism.

It does not necessarily mean that four worker threads are always running.

## 3. Real-world example: Custom ForkJoinPool with RecursiveTask

Suppose we want to calculate the sum of 1 million numbers.

We want to use a dedicated pool with four workers.

java

```java
import java.util.concurrent.*;

class SumTask extends RecursiveTask<Long> {

    private final int[] numbers;
    private final int start;
    private final int end;

    private static final int THRESHOLD = 1000;

    SumTask(int[] numbers, int start, int end) {
        this.numbers = numbers;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {

        if (end - start <= THRESHOLD) {

            long sum = 0;

            for (int i = start; i < end; i++) {
                sum += numbers[i];
            }

            return sum;
        }

        int mid = (start + end) / 2;

        SumTask left =
            new SumTask(numbers, start, mid);

        SumTask right =
            new SumTask(numbers, mid, end);

        left.fork();

        long rightResult = right.compute();

        long leftResult = left.join();

        return leftResult + rightResult;
    }
}

public class Main {

    public static void main(String[] args) {

        int[] numbers = new int[1_000_000];

        for (int i = 0; i < numbers.length; i++) {
            numbers[i] = i + 1;
        }

        ForkJoinPool customPool =
            new ForkJoinPool(4);

        try {

            SumTask task =
                new SumTask(numbers, 0, numbers.length);

            long result = customPool.invoke(task);

            System.out.println("Sum: " + result);

        } finally {
            customPool.shutdown();
        }
    }
}
```

Output:

text

```text
Sum: 500000500000
```

Java Multithreading, Concurrency, and Parallelism — Part 22.3 | by KRISHNA KISHORE V | Medium

[krishnakishorev.medium.com](<https://krishnakishorev.medium.com/java-multithreading-concurrency-and-parallelism-part-22-3-9bc0429adc2b?utm_source=chatgpt.com>)

Here is what happens internally:

1. Main thread creates a custom ForkJoinPool.
2. Main thread submits the SumTask.
3. Pool schedules the task.
4. Worker threads divide the work.
5. Workers execute subtasks.
6. Idle workers steal tasks.
7. Results are combined.
8. Main thread receives the final result.

## 4. Custom ForkJoinPool with Parallel Streams

This is a particularly important interview topic.

By default:

java

```java
list.parallelStream()
    .forEach(System.out::println);
```

Parallel streams generally use the common ForkJoinPool.

But what if we want to execute parallel streams using our own pool?

We can do this:

java

```java
ForkJoinPool customPool =
    new ForkJoinPool(4);

try {

    customPool.submit(() ->
        list.parallelStream()
            .forEach(System.out::println)
    ).get();

} finally {
    customPool.shutdown();
}
```

How does this work?

When the parallel stream is initiated from a task executing inside the custom ForkJoinPool, its ForkJoin tasks generally execute using that pool.

Conceptually:

Main Thread

Custom ForkJoinPool (Parallelism = 4)

Worker 1

Worker 2

Worker 3

Worker 4

Parallel Stream Tasks

This is useful when you want to isolate parallel-stream workloads from other common-pool operations.

## 5. Creating a fully customized ForkJoinPool

The constructor supports more than just parallelism.

java

```java
ForkJoinPool pool = new ForkJoinPool(
    4,
    ForkJoinPool.defaultForkJoinWorkerThreadFactory,
    null,
    false
);
```

There are four parameters:

| Parameter | Meaning |
| --- | --- |
| `parallelism` | Target worker parallelism |
| `workerThreadFactory` | Creates worker threads |
| `handler` | Handles uncaught worker exceptions |
| `asyncMode` | Selects FIFO-style scheduling when true |

You can also provide a custom thread factory.

### Custom worker thread factory

java

```java
ForkJoinPool.ForkJoinWorkerThreadFactory factory =
    pool -> {

        ForkJoinWorkerThread worker =
            ForkJoinPool.defaultForkJoinWorkerThreadFactory
                .newThread(pool);

        worker.setName(
            "custom-worker-" + worker.getPoolIndex()
        );

        return worker;
    };

ForkJoinPool customPool =
    new ForkJoinPool(
        4,
        factory,
        null,
        false
    );
```

Now worker threads have custom names.

This makes debugging and thread-dump analysis easier.

## 6. Custom ForkJoinPool monitoring

ForkJoinPool provides several monitoring methods.

java

```java
System.out.println(
    customPool.getParallelism()
);

System.out.println(
    customPool.getPoolSize()
);

System.out.println(
    customPool.getActiveThreadCount()
);

System.out.println(
    customPool.getRunningThreadCount()
);

System.out.println(
    customPool.getQueuedTaskCount()
);

System.out.println(
    customPool.getStealCount()
);
```

| Method | Purpose |
| --- | --- |
| `getParallelism()` | Target parallelism |
| `getPoolSize()` | Worker pool size |
| `getActiveThreadCount()` | Approximate active worker count |
| `getRunningThreadCount()` | Approximate workers not blocked |
| `getQueuedTaskCount()` | Approximate queued task count |
| `getStealCount()` | Approximate number of stolen tasks |

These are monitoring estimates, not synchronization guarantees.

## 7. Important: Custom ForkJoinPool vs CompletableFuture

Consider:

java

```java
CompletableFuture.supplyAsync(() -> {
    return "Hello";
});
```

By default, this generally uses the common ForkJoinPool.

But you can provide your custom pool:

java

```java
ForkJoinPool customPool =
    new ForkJoinPool(4);

try {

    CompletableFuture<String> future =
        CompletableFuture.supplyAsync(
            () -> "Hello",
            customPool
        );

    System.out.println(future.get());

} finally {
    customPool.shutdown();
}
```

Output:

text

```text
Hello
```

This is particularly useful in backend applications where different workloads need different execution resources.

## 8. When should you use Custom ForkJoinPool?

| Scenario | Recommendation |
| --- | --- |
| CPU-heavy calculations | Custom ForkJoinPool |
| Large recursive computations | Custom ForkJoinPool |
| Parallel stream isolation | Custom ForkJoinPool |
| Independent CompletableFuture workloads | Custom ForkJoinPool can help |
| Blocking database calls | Prefer a dedicated I/O executor |
| Simple asynchronous operations | ExecutorService or CompletableFuture |

Important: ForkJoinPool is optimized for CPU-oriented work. Don't blindly execute long-running blocking database or HTTP calls in it. Use a dedicated executor for blocking workloads, or carefully configure managed blocking where appropriate.

## 9. Senior Java interview questions

Here are some important questions:

1. Why do we need a Custom ForkJoinPool?
2. What is the difference between commonPool and customPool?
3. Can parallelStream use a Custom ForkJoinPool?
4. How do you configure ForkJoinPool parallelism?
5. What is the purpose of ForkJoinWorkerThreadFactory?
6. What is asyncMode?
7. Can we use ForkJoinPool with CompletableFuture?
8. What happens if we shut down a custom ForkJoinPool?
9. Does parallelism = 4 guarantee exactly four active threads?
10. Why should blocking I/O operations generally be separated from CPU-intensive ForkJoin tasks?

## 10\. Test your understanding

Custom ForkJoinPool quiz

0/5 answered

1. Which pool does parallelStream() generally use by default?

Custom ForkJoinPool

Common ForkJoinPool

CachedThreadPool

2. How do you pass a custom pool to CompletableFuture?

supplyAsync(task, pool)

supplyAsync(pool, task)

runAsync(task).setPool(pool)

3. Does parallelism = 4 guarantee exactly four running threads?

Yes

No

4. Which workload is best suited for ForkJoinPool?

Long blocking database calls

CPU-intensive divide-and-conquer tasks

Waiting for HTTP responses

5. What does asyncMode=true enable?

FIFO-style local scheduling

Global locking

More CPU cores

 Submit answers

My recommendation for your next learning step: Study the interaction between Custom ForkJoinPool, CompletableFuture, and parallelStream. Understanding how all three use executors and schedule tasks is an important skill for senior Java backend interviews.
