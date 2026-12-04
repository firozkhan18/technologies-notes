Great\! Let's build a Complete Java HashMap & ConcurrentHashMap Internal Working Guide for interview preparation.

We'll cover both concepts from the fundamentals to advanced Java 8+ implementation details, with Java code, step-by-step explanations, Mermaid diagrams, and interview questions.

# Java Collections Internals – Complete Interview Guide

## Part 1: HashMap Internals

### 1. Internal architecture

HashMap stores data in key-value pairs using an array of buckets.

Most Developers Think HashMap Is Always O(1). That’s Not True. | by The Latency Gambler | Mar, 2026 | Medium

[medium.com](<https://medium.com/%40kanishks772/most-developers-think-hashmap-is-always-o-1-thats-not-true-a8b12dac3705?utm_source=chatgpt.com>)

Each node contains:

java

```java
static class Node<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;
}
```

Important components:

- Array: Stores bucket references.
- Hash function: Calculates the spread hash.
- LinkedList: Handles collisions.
- Red-Black Tree: Handles heavily collided buckets.
- `equals()`: Checks logical key equality.

### 2. How put() works

Example:

java

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");
```

Internal flow:

mermaid

```mermaid
flowchart TD
    A["put(key, value)"] --> B["Calculate hashCode()"]
    B --> C["Apply hash spreading"]
    C --> D["Calculate bucket index"]
    D --> E{"Bucket empty?"}
    E -->|Yes| F["Insert new Node"]
    E -->|No| G["Check existing keys"]
    G --> H{"Same hash and equal key?"}
    H -->|Yes| I["Replace existing value"]
    H -->|No| J["Handle collision"]
    J --> K["LinkedList or Red-Black Tree"]
    F --> L["Check resize threshold"]
    I --> L
    K --> L
```

### 3. Hash calculation

Java 8+ uses:

java

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 :
        (h = key.hashCode()) ^ (h >>> 16);
}
```

Bucket index:

java

```java
index = (n - 1) & hash;
```

Example:

java

```java
int capacity = 16;
int hash = 10;

int index = (capacity - 1) & hash;

System.out.println(index); // 10
```

### 4. Collision handling

Suppose:

java

```java
map.put(1, "Java");
map.put(17, "Python");
map.put(33, "Spring");
```

With capacity 16, all three keys map to bucket 1.

mermaid

```mermaid
flowchart TD
    A["Bucket Array"] --> B["Bucket 1"]
    B --> C["Node: 1, Java"]
    C --> D["Node: 17, Python"]
    D --> E["Node: 33, Spring"]
    E --> F["null"]
```

### 5. LinkedList to Red-Black Tree

Important constants:

| Constant | Value |
| --- | --- |
| Default capacity | 16 |
| Load factor | 0.75 |
| Treeify threshold | 8 |
| Untreeify threshold | 6 |
| Minimum treeify capacity | 64 |

mermaid

```mermaid
flowchart TD
    A["Collision in bucket"] --> B["LinkedList"]
    B --> C{"Treeification required?"}
    C -->|No| D["Continue LinkedList"]
    C -->|Yes| E{"Capacity >= 64?"}
    E -->|No| F["Resize HashMap"]
    E -->|Yes| G["Convert to Red-Black Tree"]
```

Note: Treeification is not triggered by a simplistic count check alone. The exact insertion and resizing logic matters.

### 6. How get() works

java

```java
String value = map.get(1);
```

mermaid

```mermaid
flowchart TD
    A["get(key)"] --> B["Calculate hash"]
    B --> C["Calculate bucket index"]
    C --> D["Find first bucket node"]
    D --> E{"Key matches?"}
    E -->|Yes| F["Return value"]
    E -->|No| G["Search LinkedList or Tree"]
    G --> H{"Key found?"}
    H -->|Yes| F
    H -->|No| I["Return null"]
```

### 7. Resizing

Default configuration:

- Capacity = 16
- Load factor = 0.75
- Threshold = 12

When the 13th distinct entry is inserted into a default, previously unallocated HashMap, the table normally grows from 16 to 32.

mermaid

```mermaid
flowchart LR
    A["Capacity 16<br/>Threshold 12"] --> B["13th distinct entry"]
    B --> C["Resize"]
    C --> D["Capacity 32<br/>Threshold 24"]
```

## Part 2: ConcurrentHashMap Internals

This is particularly important for experienced Java developer interviews.

### 1. What is ConcurrentHashMap?

`ConcurrentHashMap` is a thread-safe implementation of the Map interface.

Package:

java

```java
java.util.concurrent.ConcurrentHashMap
```

Unlike HashMap, it supports concurrent access and updates without requiring the entire map to be locked for every operation.

### 2. Internal architecture in Java 8+

Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium

[medium.com](<https://medium.com/%40gaddamnaveen192/java-8-concurrenthashmap-internals-how-cas-killed-segment-locks-652227349d25?utm_source=chatgpt.com>)

It uses:

- Node array
- LinkedList
- Red-Black Tree
- CAS operations
- synchronized blocks
- volatile fields
- ForwardingNode during resizing

Simplified Node:

java

```java
static class Node<K,V> {
    final int hash;
    final K key;
    volatile V val;
    volatile Node<K,V> next;
}
```

### 3. What is CAS?

CAS means Compare-And-Swap.

It is an atomic operation that updates a variable only if its current value matches the expected value.

Conceptually:

java

```java
CAS(memoryLocation, expectedValue, newValue);
```

Example:

text

```text
Current value = 10

Thread 1:
Expected = 10
New value = 20
CAS succeeds.

Thread 2:
Expected = 10
New value = 30
CAS fails because current value is now 20.
```

Mermaid diagram:

mermaid

```mermaid
flowchart TD
    A["Thread wants to update bucket"] --> B["Read current value"]
    B --> C["Compare with expected value"]
    C --> D{"Values match?"}
    D -->|Yes| E["Atomic update succeeds"]
    D -->|No| F["CAS fails"]
    F --> G["Retry or use another update path"]
```

### 4. How ConcurrentHashMap put() works

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");
```

Internal flow:

mermaid

```mermaid
flowchart TD
    A["put(key, value)"] --> B["Calculate hash"]
    B --> C["Find bucket"]
    C --> D{"Bucket empty?"}
    D -->|Yes| E["Insert using CAS"]
    D -->|No| F["Synchronize on bucket head"]
    F --> G["Check existing keys"]
    G --> H{"Key exists?"}
    H -->|Yes| I["Update value"]
    H -->|No| J["Append node or update tree"]
    E --> K["Update count"]
    I --> K
    J --> K
```

Important interview point:

ConcurrentHashMap does not synchronize the entire map for every insertion. It coordinates updates at the bucket level and uses CAS for suitable operations.

### 5. What is synchronized block in ConcurrentHashMap?

Suppose two threads update the same bucket.

- Thread 1 acquires the bucket-head monitor.
- Thread 2 must wait before updating that same bucket.
- Threads working on different buckets can generally proceed concurrently.

Conceptually:

java

```java
synchronized (bucketHead) {
    // Update bucket
}
```

This is a simplified illustration, not the complete JDK implementation.

### 6. How ConcurrentHashMap handles collisions

Similar to HashMap:

- LinkedList for ordinary collisions.
- Red-Black Tree for heavily collided buckets.

mermaid

```mermaid
flowchart TD
    A["ConcurrentHashMap bucket"] --> B["Collision"]
    B --> C["LinkedList"]
    C --> D{"Treeification conditions met?"}
    D -->|Yes| E["Red-Black Tree"]
    D -->|No| F["Continue LinkedList"]
```

### 7. How ConcurrentHashMap handles resizing

ConcurrentHashMap supports cooperative resizing.

This means multiple threads can help transfer entries from the old table to the new table.

Important internal concept: `ForwardingNode`.

mermaid

```mermaid
flowchart TD
    A["Resize initiated"] --> B["Create larger table"]
    B --> C["Transfer old buckets"]
    C --> D["Multiple threads may help"]
    D --> E["Install ForwardingNode"]
    E --> F["Threads encountering moved buckets use new table"]
    F --> G["Complete transfer"]
```

This is one of the most frequently asked advanced interview topics.

### 8. Why ConcurrentHashMap does not allow null?

java

```java
ConcurrentHashMap<String, String> map =
    new ConcurrentHashMap<>();

map.put(null, "Java"); // NullPointerException
map.put("language", null); // NullPointerException
```

Reason:

ConcurrentHashMap needs to distinguish between an absent mapping and a mapping whose value is null.

Disallowing null keys and values makes concurrent retrieval semantics clearer.

## Part 3: HashMap vs ConcurrentHashMap

| Feature | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Thread-safe | No | Yes |
| Null key | One | Not allowed |
| Null values | Allowed | Not allowed |
| Collision handling | List / Tree | List / Tree |
| CAS | No | Yes |
| Bucket synchronization | No | Yes, when needed |
| Concurrent updates | Not safe | Supported |
| Iterators | Fail-fast, best effort | Weakly consistent |
| Package | java.util | java.util.concurrent |

## Part 4: Important interview questions

Here are 20 questions to prepare.

### HashMap questions

1. How does HashMap work internally?
2. What happens when two keys have the same hashCode?
3. What happens when two keys have the same hashCode but are not equal?
4. Why do we override equals() and hashCode()?
5. Why does HashMap use bitwise AND?
6. What is hash spreading?
7. What is the load factor?
8. When does HashMap resize?
9. Why does HashMap use a Red-Black Tree?
10. Can HashMap store null keys and values?

### ConcurrentHashMap questions

11. How does ConcurrentHashMap work internally?
12. What is CAS?
13. Why does ConcurrentHashMap use volatile?
14. How does ConcurrentHashMap achieve thread safety?
15. Why does ConcurrentHashMap use synchronized blocks?
16. What is ForwardingNode?
17. How does concurrent resizing work?
18. Why does ConcurrentHashMap not allow null?
19. What is the difference between fail-fast and weakly consistent iterators?
20. Why is ConcurrentHashMap preferred over Hashtable?

## Part 5: Practical coding examples

### Example 1: HashMap with custom keys

java

```java
import java.util.*;

class Employee {
    private final int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;
        if (!(obj instanceof Employee)) return false;

        Employee other = (Employee) obj;
        return this.id == other.id;
    }
}

public class Main {
    public static void main(String[] args) {
        Map<Employee, String> map = new HashMap<>();

        map.put(new Employee(101), "Java");

        System.out.println(
            map.get(new Employee(101))
        );
    }
}
```

Output:

text

```text
Java
```

### Example 2: ConcurrentHashMap with multiple threads

java

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        ConcurrentHashMap<Integer, Integer> map =
            new ConcurrentHashMap<>();

        ExecutorService executor =
            Executors.newFixedThreadPool(5);

        for (int i = 0; i < 100; i++) {
            final int key = i;

            executor.submit(() ->
                map.put(key, key * 10)
            );
        }

        executor.shutdown();
        executor.awaitTermination(
            10, TimeUnit.SECONDS
        );

        System.out.println(map.size());
    }
}
```

Output:

text

```text
100
```

## Part 6: Final interview revision

Remember these key concepts

| Concept | Remember |
| --- | --- |
| HashMap capacity | 16 |
| Load factor | 0.75 |
| Bucket index | `(n - 1) & hash` |
| Collision | LinkedList / Tree |
| Treeification | Threshold 8, subject to conditions |
| Minimum treeify capacity | 64 |
| Resize | Capacity generally doubles |
| ConcurrentHashMap | CAS + synchronized |
| Memory visibility | volatile |
| Cooperative resizing | ForwardingNode |
| Null support | HashMap yes, ConcurrentHashMap no |

One-line interview answer:

HashMap uses an array of buckets with linked lists and Red-Black Trees to handle collisions, whereas Java 8+ ConcurrentHashMap uses CAS, synchronized bucket updates, volatile fields, and cooperative resizing to provide thread-safe concurrent operations.

## Part 7: Test your interview knowledge

Java interview mini test

0/5 answered

1. What happens if two different keys have the same hashCode()?

One key replaces the other

Both can be stored in the same bucket

HashMap throws an exception

HashMap ignores the second key

2. What is the default HashMap load factor?

0.5

0.6

0.75

1.0

3. What does CAS stand for?

Concurrent Access System

Compare-And-Swap

Compare-And-Synchronize

Concurrent Atomic Storage

4. Which internal node helps ConcurrentHashMap during resizing?

TreeNode

EntryNode

ForwardingNode

LockNode

5. Can ConcurrentHashMap store null keys?

Yes, multiple

Yes, one

No

Only during initialization

 Submit answers

Next learning milestone: Deep dive into ConcurrentHashMap source-code internals, especially `putVal()`, `initTable()`, `transfer()`, `ForwardingNode`, `sizeCtl`, and `CounterCell`. These are excellent topics for senior Java developer interviews.

---
## Java HashMap & ConcurrentHashMap – Quiz Answers

Correct answers1. What happens if two different keys have the same `hashCode()`?

Answer: B. Both can be stored in the same bucket.

2. What is the default HashMap load factor?

Answer: C. `0.75`

3. What does CAS stand for?

Answer: B. Compare-And-Swap.

4. Which internal node helps ConcurrentHashMap during resizing?

Answer: C. ForwardingNode.

5. Can ConcurrentHashMap store null keys?

Answer: C. No.

## Quick revision

| Question | Correct answer |
| --- | --- |
| Same hashCode | Both keys can be stored |
| Default load factor | 0.75 |
| CAS | Compare-And-Swap |
| Resizing node | ForwardingNode |
| Null key in ConcurrentHashMap | Not allowed |

Remember for interviews: HashMap handles collisions using linked lists and Red-Black Trees. ConcurrentHashMap additionally uses CAS, synchronization, volatile fields, and cooperative resizing.

---
# Java HashMap and ConcurrentHashMap Interview Questions – Complete Answers

These are some of the most frequently asked Java Collections interview questions, especially for Java Developer, Backend Developer, and Senior Java Developer roles.

I'll explain each question with internal implementation details, examples, and interview-ready answers based primarily on Java 8+ implementations.

# Part 1: HashMap Questions

## 1. How does HashMap work internally?

`HashMap` stores data in key-value pairs using an internal array called a bucket array.

Internally, it uses:

- An array of Nodes.
- Hashing to calculate the bucket index.
- Linked lists to handle collisions.
- Red-Black Trees when a bucket becomes too large.

Internal Node structure:

java

```java
static class Node<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;
}
```

How put() works:

Suppose we insert:

java

```java
map.put("A", 100);
map.put("B", 200);
map.put("C", 300);
```

The following steps happen:

1. HashMap calls `hashCode()` on the key.
2. It applies a hash-spreading function.
3. It calculates the bucket index.
4. It checks whether the bucket is empty.
5. If empty, it inserts the Node.
6. If occupied, it checks existing keys using hash and `equals()`.
7. If the key already exists, it replaces the value.
8. Otherwise, it adds a new Node to the bucket.

HashMap bucket calculation:

java

```java
int index = (n - 1) & hash;
```

Where:

- `n` = capacity of HashMap.
- `hash` = spread hash value.

How get() works:

java

```java
map.get("A");
```

1. Calculates the hash of the key.
2. Finds the bucket index.
3. Checks the first Node.
4. If the key doesn't match, traverses the linked list or tree.
5. Compares keys using `equals()`.
6. Returns the corresponding value.

Medium

[medium.com](<https://medium.com/crack-java-interview/internal-working-of-hashmap-the-most-asked-java-interview-question-6bb8a2b027b9?utm_source=chatgpt.com>)

## 2. What happens when two keys have the same hashCode?

This situation is called a hash collision.

Example:

java

```java
class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return 10;
    }
}
```

Both keys produce the same hash code.

HashMap calculates the same bucket index for both keys.

It stores both entries in the same bucket.

HashMap handles collisions using:

- Linked lists.
- Red-Black Trees when the treeification conditions are met.

## 3. What happens when two keys have the same hashCode but are not equal?

Suppose:

java

```java
Employee e1 = new Employee(101);
Employee e2 = new Employee(102);
```

Assume both have the same hashCode but different IDs.

java

```java
map.put(e1, "John");
map.put(e2, "David");
```

What happens?

1. Both keys generate the same hash.
2. Both are placed in the same bucket.
3. HashMap compares the keys using `equals()`.
4. Since they are not equal, HashMap stores both entries separately.

Result:

java

```java
System.out.println(map.size()); // 2
```

Important interview point:

Same hashCode does not mean two objects are equal.

Different keys can have the same hashCode.

However, equal objects must have the same hashCode.

## 4. Why do we override equals() and hashCode()?

We override these methods to ensure HashMap identifies duplicate keys correctly.

There are two important contracts:

Rule 1: If two objects are equal according to `equals()`, they must have the same hashCode.

Rule 2: If two objects have the same hashCode, they don't necessarily have to be equal.

Example:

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

        if (!(obj instanceof Employee)) {
            return false;
        }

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

Map<Employee, String> map = new HashMap<>();

map.put(e1, "John");
map.put(e2, "David");

System.out.println(map.size()); // 1
```

Because both objects represent the same logical key.

Interview tip: If you override `equals()`, you should also override `hashCode()`.

## 5. Why does HashMap use bitwise AND?

HashMap uses:

java

```java
int index = (n - 1) & hash;
```

Instead of:

java

```java
int index = hash % n;
```

There are two important reasons:

1. Bitwise AND is generally faster than modulo.
2. It efficiently extracts the required lower bits when the capacity is a power of two.

Example:

java

```java
n = 16;
hash = 25;
```

Calculation:

java

```java
n - 1 = 15;

15 = 1111
25 = 11001

11001
01111
-----
01001
```

Result:

java

```java
index = 9;
```

Important: HashMap maintains its capacity as a power of two (16, 32, 64, 128, etc.), which makes this calculation effective.

## 6. What is hash spreading?

Hash spreading is a technique used to distribute hash values more uniformly across buckets.

In Java 8+, HashMap uses:

java

```java
static final int hash(Object key) {
    int h;

    return (key == null) ? 0 :
        (h = key.hashCode()) ^ (h >>> 16);
}
```

Here:

- `h` is the original hashCode.
- `>>>` is unsigned right shift.
- `^` is XOR.

Why is it needed?

HashMap calculates the bucket index using lower bits.

Sometimes, hashCode values differ mainly in their higher bits.

Hash spreading mixes the higher bits into the lower bits to improve bucket distribution.

This helps reduce collisions.

## 7. What is the load factor?

Load factor determines how full a HashMap can become before resizing.

Default load factor:

java

```java
0.75f
```

Default initial capacity:

java

```java
16
```

Formula:

java

```java
Threshold = Capacity * Load Factor
```

Example:

java

```java
Capacity = 16
Load Factor = 0.75

Threshold = 16 * 0.75

Threshold = 12
```

This means the HashMap generally resizes when its size exceeds 12.

Why is 0.75 used?

It provides a reasonable balance between:

- Memory consumption.
- Number of collisions.
- Lookup performance.

## 8. When does HashMap resize?

HashMap resizes when the number of entries exceeds its threshold.

Example:

java

```java
HashMap<Integer, String> map = new HashMap<>();

// Default capacity = 16
// Default threshold = 12
```

When inserting the 13th distinct key, HashMap generally resizes.

The capacity doubles:

text

```text
Before resizing:
Capacity = 16
Threshold = 12

After resizing:
Capacity = 32
Threshold = 24
```

During resizing:

- A new bucket array is created.
- Existing entries are redistributed into the new array.
- Entries are placed into their appropriate new buckets.

Important Java 8 optimization:

HashMap doesn't always recalculate the entire hash for each entry.

It checks one additional bit to determine whether an entry stays at its old index or moves to:

java

```java
oldIndex + oldCapacity
```

This makes resizing more efficient.

## 9. Why does HashMap use a Red-Black Tree?

Before Java 8, a bucket with many collisions used a linked list.

Linked list search complexity:

$$
O(n)
$$

If many keys collide, searching becomes slower.

Java 8 introduced Red-Black Tree conversion for heavily populated buckets.

Tree search complexity:

$$
O(\log n)
$$

Important constants in Java 8+ HashMap:

java

```java
TREEIFY_THRESHOLD = 8;

UNTREEIFY_THRESHOLD = 6;

MIN_TREEIFY_CAPACITY = 64;
```

Meaning:

- When a bucket reaches the treeification threshold, HashMap may convert it into a Red-Black Tree.
- If the overall capacity is below 64, HashMap prefers resizing instead of treeification.
- When a tree becomes sufficiently small during resizing, it may convert back into a linked list.

## 10. Can HashMap store null keys and values?

Yes.

HashMap supports:

- One null key.
- Multiple null values.

Example:

java

```java
Map<String, String> map = new HashMap<>();

map.put(null, "Java");
map.put("A", null);
map.put("B", null);

System.out.println(map.size()); // 3
```

Why only one null key?

Because all null keys are treated as the same key.

Internally, HashMap calculates:

java

```java
hash(null) = 0;
```

When another null key is inserted, it replaces the existing null key's value.

# Part 2: ConcurrentHashMap Questions

## 1. How does ConcurrentHashMap work internally?

`ConcurrentHashMap` is a thread-safe implementation of the Map interface.

It allows multiple threads to access and update the map concurrently.

Java 7 and Java 8 have different internal implementations.

Java 7:

- Segment-based architecture.
- Divided into multiple segments.
- Each segment behaves like a smaller HashMap.
- Locking happens at segment level.

Java 8+:

- Uses an array of Nodes.
- Uses CAS operations.
- Uses synchronized blocks.
- Uses volatile variables.
- Uses linked lists and Red-Black Trees for collision handling.

Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium

[medium.com](<https://medium.com/%40gaddamnaveen192/java-8-concurrenthashmap-internals-how-cas-killed-segment-locks-652227349d25?utm_source=chatgpt.com>)

Unlike Java 7, Java 8+ does not use Segment-based locking.

## 2. What is CAS?

CAS stands for Compare-And-Swap.

It is an atomic operation used in concurrent programming.

It compares the current value with an expected value.

If both match, it updates the value.

Otherwise, the update fails.

Conceptually:

java

```java
CAS(memory, expectedValue, newValue);
```

Example:

text

```text
Current value = 10
Expected value = 10
New value = 20

CAS succeeds.

Current value = 20
```

But:

text

```text
Current value = 15
Expected value = 10
New value = 20

CAS fails.

Current value = 15
```

Why does ConcurrentHashMap use CAS?

It helps perform certain updates without acquiring a lock.

For example, inserting a Node into an empty bucket can be done using CAS.

This reduces unnecessary locking.

## 3. Why does ConcurrentHashMap use volatile?

`volatile` provides visibility guarantees between threads.

Suppose:

- Thread 1 updates a variable.
- Thread 2 reads that variable.

Without proper synchronization, Thread 2 might not immediately observe Thread 1's update.

With volatile, writes happen-before subsequent reads of the same volatile variable.

ConcurrentHashMap uses volatile for important internal state, such as:

java

```java
volatile V val;
volatile Node<K,V> next;
```

Why is this important?

It helps threads see updated values and Node references without requiring every read to acquire a lock.

Remember:

- Volatile provides visibility and ordering guarantees.
- Volatile alone does not make compound operations atomic.

## 4. How does ConcurrentHashMap achieve thread safety?

ConcurrentHashMap uses a combination of:

1. CAS operations.
2. Synchronized blocks.
3. Volatile variables.
4. Fine-grained locking.
5. Concurrent resizing mechanisms.

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Spring");
map.put(3, "Hibernate");
```

If two threads insert elements into different buckets, they can often proceed concurrently.

If two threads update entries in the same non-empty bucket, synchronization may be required.

This provides thread safety while allowing better concurrency than a single global lock.

## 5. Why does ConcurrentHashMap use synchronized blocks?

CAS works well for simple atomic operations, such as inserting a Node into an empty bucket.

But what happens when the bucket already contains Nodes?

The map must safely:

- Traverse the linked list.
- Check whether a key exists.
- Update an existing value.
- Insert a new Node.

These operations involve multiple steps.

CAS alone is not sufficient to conveniently protect all these operations.

Therefore, ConcurrentHashMap uses synchronized blocks around the relevant bucket.

Simplified example:

java

```java
synchronized (firstNode) {
    // Update or insert nodes
    // in this bucket
}
```

This is called bin-level locking.

It means threads updating different buckets generally don't block each other.

## 6. What is ForwardingNode?

A ForwardingNode is a special internal Node used during ConcurrentHashMap resizing.

Its hash value is:

java

```java
MOVED = -1;
```

It indicates that the corresponding bucket has already been transferred to the new table.

Example:

Suppose the old table is being resized.

text

```text
Old Table             New Table

Bucket 0  --------->  Bucket 0
Bucket 1  --------->  Bucket 1
Bucket 2  --------->  Bucket 2
```

When a bucket is transferred, a ForwardingNode is placed in the old bucket.

If another thread accesses that bucket, it recognizes the ForwardingNode and can continue searching or updating using the new table.

Interview answer: ForwardingNode helps multiple threads cooperate during ConcurrentHashMap resizing.

## 7. How does concurrent resizing work?

ConcurrentHashMap allows multiple threads to participate in resizing.

When the map reaches its resize threshold:

1. A new table is created.
2. Existing buckets are transferred to the new table.
3. Multiple threads can help transfer buckets.
4. ForwardingNodes indicate transferred buckets.
5. Threads accessing transferred buckets are redirected to the new table.
6. Once transfer is complete, the new table becomes the active table.

ConcurrentHashMap底层详解(图解扩容)（JDK1.8）\_concurrenthashmap原理1.8-CSDN博客

[blog.csdn.net](<https://blog.csdn.net/zzu_seu/article/details/106698150?utm_source=chatgpt.com>)

Important interview point:

Unlike traditional HashMap resizing, ConcurrentHashMap resizing is designed to allow concurrent operations to continue while the transfer takes place.

## 8. Why does ConcurrentHashMap not allow null?

ConcurrentHashMap does not allow null keys or null values.

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();

map.put(null, "Java"); // NullPointerException

map.put(1, null);      // NullPointerException
```

Why?

The main reason is ambiguity during concurrent access.

Consider:

java

```java
map.get(1);
```

If the result is null, what does it mean?

- Is the key absent?
- Is the key present with a null value?

HashMap can distinguish these situations using methods such as `containsKey()`.

But in a concurrent environment, the map could change between separate operations.

Disallowing null makes null an unambiguous indicator that no mapping was observed.

## 9. What is the difference between fail-fast and weakly consistent iterators?

This is a very common interview question.

| Feature | Fail-fast | Weakly consistent |
| --- | --- | --- |
| Used by | HashMap | ConcurrentHashMap |
| Concurrent modification | May throw exception | Does not throw ConcurrentModificationException |
| Iteration | Detects many structural modifications | Can reflect some concurrent updates |
| Locking | No synchronization guarantee | No locking of entire map |
| Data consistency | Not a snapshot | Not a snapshot |

Fail-fast example:

java

```java
Map<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Spring");

for (Integer key : map.keySet()) {
    map.put(3, "Hibernate");
}
```

This may throw:

text

```text
ConcurrentModificationException
```

Fail-fast behavior is best-effort, not guaranteed.

Weakly consistent example:

java

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Spring");

for (Integer key : map.keySet()) {
    map.put(3, "Hibernate");
}
```

This does not throw ConcurrentModificationException.

The iterator may or may not reflect the newly inserted entry.

It does not provide a snapshot of the map.

## 10. Why is ConcurrentHashMap preferred over Hashtable?

Both are thread-safe Map implementations, but their locking strategies are different.

| Feature | Hashtable | ConcurrentHashMap |
| --- | --- | --- |
| Thread safety | Yes | Yes |
| Locking | Synchronized methods | CAS and fine-grained synchronization |
| Concurrency | Lower | Higher |
| Null keys | Not allowed | Not allowed |
| Null values | Not allowed | Not allowed |
| Iterators | Fail-fast | Weakly consistent |
| Performance | Can suffer from lock contention | Better concurrent scalability |
| Java introduction | Java 1.0 | Java 1.5 |

Hashtable example:

Hashtable synchronizes its methods, so operations can contend on the same map-level lock.

ConcurrentHashMap example:

ConcurrentHashMap allows concurrent operations on different buckets in many situations.

Therefore, ConcurrentHashMap is generally preferred when multiple threads need to access and update a shared Map.

# Part 3: Most Important Internal Differences

These are the concepts you should be able to explain confidently in interviews.

| Concept | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Thread-safe | No | Yes |
| Internal structure | Node array | Node array |
| Collision handling | LinkedList / Red-Black Tree | LinkedList / Red-Black Tree |
| Hash spreading | Yes | Yes |
| CAS | No for ordinary map operations | Yes |
| Synchronized blocks | No | Yes |
| Volatile | Some internal state | Important internal state |
| Null key | One allowed | Not allowed |
| Null values | Allowed | Not allowed |
| Resizing | Single-threaded | Cooperative concurrent resizing |
| Iterator | Fail-fast, best-effort | Weakly consistent |
| Default load factor | 0.75 | 0.75 |
| Default capacity | 16 | 16 |

# Part 4: Important Java 8+ Internal Constants

Remember these for interviews.

| Constant | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Default capacity | 16 | 16 |
| Default load factor | 0.75 | 0.75 |
| Treeify threshold | 8 | 8 |
| Untreeify threshold | 6 | 6 |
| Minimum treeify capacity | 64 | 64 |

# Part 5: Scenario-Based Interview Questions

These questions test whether you actually understand the internal implementation.

### 1. What happens if we use a mutable object as a HashMap key?

If the object's fields used in `equals()` and `hashCode()` change after insertion, its hash may change.

Example:

java

```java
Employee e = new Employee(101);

map.put(e, "John");

e.setId(102);

System.out.println(map.get(e));
```

The lookup may return null because HashMap searches using the new hash, while the entry may still be stored in the original bucket.

Best practice: Use immutable objects as HashMap keys.

### 2. What happens if two threads update the same HashMap simultaneously?

HashMap is not thread-safe.

Concurrent modifications can result in lost updates, inconsistent observations, or other unexpected behavior.

Use ConcurrentHashMap when multiple threads need concurrent access.

### 3. Can two different keys have the same bucket index but different hashCodes?

Yes.

The bucket index is calculated using:

java

```java
(n - 1) & hash
```

Different hash values can produce the same index.

### 4. Is HashMap completely O(1)?

No.

- Average-case insertion: O(1).
- Average-case lookup: O(1).
- Worst-case linked-list lookup: O(n).
- Tree-bin lookup: generally O(log n).

Actual performance depends on hash distribution and key behavior.

### 5. Is ConcurrentHashMap.put() completely lock-free?

No.

It uses CAS for certain operations, but also uses synchronized blocks for updates to non-empty bins.

Therefore, ConcurrentHashMap is not completely lock-free.

### 6. Does ConcurrentHashMap make every operation atomic?

No.

Individual operations such as `putIfAbsent()` and `computeIfAbsent()` provide atomic behavior according to their contracts.

But a sequence of separate operations is not automatically atomic.

For example:

java

```java
if (!map.containsKey(1)) {
    map.put(1, "Java");
}
```

This is not an atomic check-and-insert operation.

Instead:

java

```java
map.putIfAbsent(1, "Java");
```

# Part 6: Quick Interview Revision

## 10 concepts to remember

1. HashMap: Array + LinkedList + Red-Black Tree.
2. Collision: Two or more keys map to the same bucket.
3. equals() and hashCode(): Identify logical duplicate keys.
4. Hash spreading: Mixes higher hash bits into lower bits.
5. Bitwise AND: Efficient bucket index calculation.
6. Load factor: Controls when resizing happens.
7. CAS: Compare and swap an expected value atomically.
8. Volatile: Provides visibility and ordering guarantees.
9. ForwardingNode: Indicates a bucket transferred during resizing.
10. ConcurrentHashMap: CAS + synchronized blocks + volatile + cooperative resizing.

## Recommended preparation order

For a Java backend interview, I recommend mastering these topics in this order:

1. HashMap internal working (`put()` and `get()`).
2. `hashCode()` and `equals()` contract.
3. Collision handling and Red-Black Tree.
4. Load factor and resizing.
5. ConcurrentHashMap internal implementation.
6. CAS and volatile.
7. ForwardingNode and concurrent resizing.
8. Fail-fast vs weakly consistent iterators.
9. Hashtable vs ConcurrentHashMap.
10. Real-world multithreading scenarios.

One important interview tip: Don't just memorize definitions. Be prepared to explain what happens internally when two threads execute `put()` on the same bucket versus different buckets in ConcurrentHashMap.

That question often distinguishes someone who has memorized Java collections from someone who genuinely understands them.
