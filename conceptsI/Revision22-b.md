# ConcurrentHashMap Internals in Java – Complete Interview Guide

Let's understand ConcurrentHashMap internally, step by step, just like HashMap, with Java code, Mermaid diagrams, internal architecture, practical examples, and interview questions with answers.

This is particularly important for Java 8+, Spring Boot, multithreading, and senior Java developer interviews.

# 1. What is ConcurrentHashMap?

`ConcurrentHashMap` is a thread-safe implementation of the `Map` interface.

Package:

java

```java
import java.util.concurrent.ConcurrentHashMap;
```

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");

System.out.println(map.get(1));
```

Output:

text

```text
Java
```

Unlike HashMap, ConcurrentHashMap allows multiple threads to read and update the map concurrently.

# 2. Internal architecture of ConcurrentHashMap

In Java 8 and later, ConcurrentHashMap internally uses:

- Array of buckets.
- LinkedList for collision handling.
- Red-Black Tree for heavily collided buckets.
- CAS (Compare-And-Swap).
- `synchronized` blocks for coordinating bucket updates.
- `volatile` fields for memory visibility.
- ForwardingNode for resizing.

Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium

[medium.com](<https://medium.com/%40gaddamnaveen192/java-8-concurrenthashmap-internals-how-cas-killed-segment-locks-652227349d25?utm_source=chatgpt.com>)

### Internal Node structure

Simplified implementation:

java

```java
static class Node<K,V> {
    final int hash;
    final K key;
    volatile V val;
    volatile Node<K,V> next;

    Node(int hash, K key, V val, Node<K,V> next) {
        this.hash = hash;
        this.key = key;
        this.val = val;
        this.next = next;
    }
}
```

Important points:

| Field | Purpose |
| --- | --- |
| hash | Stores the hash value |
| key | Stores the key |
| val | Stores the value |
| next | Points to the next node |

Unlike the simplified HashMap node, ConcurrentHashMap's value and next references are volatile.

# 3. How ConcurrentHashMap works internally – put()

Consider:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");
```

### Internal working

1. Calculate the hash of the key.
2. Identify the bucket index.
3. Check whether the bucket is empty.
4. If empty, insert using CAS.
5. If occupied, synchronize on the bucket's first node.
6. Check whether the key already exists.
7. If it exists, update the value.
8. Otherwise, add a new node or update the tree.
9. Update the map's count.

### Mermaid diagram – put() operation

mermaid

```mermaid
flowchart TD
    A["put(key, value)"] --> B["Calculate hash"]
    B --> C["Calculate bucket index"]
    C --> D{"Bucket empty?"}
    D -->|Yes| E["Insert node using CAS"]
    D -->|No| F["Check forwarding node"]
    F --> G{"Resizing in progress?"}
    G -->|Yes| H["Help transfer"]
    G -->|No| I["Synchronize on bucket head"]
    I --> J["Check key using hash and equals"]
    J --> K{"Key exists?"}
    K -->|Yes| L["Update existing value"]
    K -->|No| M["Append node or update tree"]
    E --> N["Update count"]
    H --> N
    L --> N
    M --> N
```

Important interview point: ConcurrentHashMap does not lock the entire map for every insertion. It uses CAS for empty-bucket insertion and bucket-level synchronization for certain updates.

# 4. What is CAS in ConcurrentHashMap?

CAS stands for Compare-And-Swap.

It is an atomic operation used to update a memory location.

Conceptually:

java

```java
CAS(memoryLocation, expectedValue, newValue);
```

Example:

Suppose the current value is 10.

CAS operation

Current value# 10

Expected value# 10

New value# 20

CAS succeedsNew value becomes 20.

If another thread tries to update the value using expected value 10, its CAS operation fails because the current value is now 20.

### CAS diagram

mermaid

```mermaid
flowchart TD
    A["Thread wants to update value"] --> B["Read current value"]
    B --> C["Compare with expected value"]
    C --> D{"Values match?"}
    D -->|Yes| E["Atomic update"]
    D -->|No| F["CAS fails"]
    E --> G["Operation successful"]
    F --> H["Retry or use another path"]
```

### Why does ConcurrentHashMap use CAS?

- Reduces unnecessary locking.
- Allows concurrent updates to different buckets.
- Provides atomic updates.
- Improves scalability under concurrent workloads.

# 5. Why does ConcurrentHashMap use synchronized?

CAS is useful when inserting into an empty bucket.

But what happens when the bucket already contains nodes?

Example:

text

```text
Bucket 1

Node(1, Java)
    |
    v
Node(17, Python)
    |
    v
Node(33, Spring)
```

When multiple threads want to modify this same bucket, ConcurrentHashMap coordinates the updates using synchronization on the bucket's first node.

Simplified example:

java

```java
synchronized (bucketHead) {

    // Check existing keys

    // Update existing node
    // Or insert a new node
}
```

This is conceptual code, not the exact JDK implementation.

### Two threads updating the same bucket

mermaid

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant T2 as Thread 2
    participant B as Bucket 1

    T1->>B: Acquire bucket lock
    T2->>B: Try to acquire bucket lock
    Note over T2: Waits
    T1->>B: Insert/update node
    T1->>B: Release lock
    B-->>T2: Lock available
    T2->>B: Acquire bucket lock
    T2->>B: Insert/update node
    T2->>B: Release lock
```

Interview point: Different buckets can generally be updated concurrently. Updates to the same bucket may need synchronization.

# 6. How ConcurrentHashMap handles collisions

Similar to HashMap, ConcurrentHashMap uses:

- LinkedList.
- Red-Black Tree.

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(17, "Python");
map.put(33, "Spring");
```

Assuming capacity is 16, all three keys map to bucket 1.

mermaid

```mermaid
flowchart TD
    A["Bucket Array"] --> B["Bucket 1"]
    B --> C["Node: 1, Java"]
    C --> D["Node: 17, Python"]
    D --> E["Node: 33, Spring"]
```

### Treeification

Important constants in Java 8+:

| Constant | Value |
| --- | --- |
| DEFAULT\_CAPACITY | 16 |
| LOAD\_FACTOR | 0.75 |
| TREEIFY\_THRESHOLD | 8 |
| UNTREEIFY\_THRESHOLD | 6 |
| MIN\_TREEIFY\_CAPACITY | 64 |

mermaid

```mermaid
flowchart TD
    A["Bucket collision"] --> B["LinkedList"]
    B --> C{"Treeification required?"}
    C -->|No| D["Continue LinkedList"]
    C -->|Yes| E{"Capacity >= 64?"}
    E -->|No| F["Resize"]
    E -->|Yes| G["Convert to Red-Black Tree"]
```

The exact conversion depends on insertion and resizing logic.

# 7. How ConcurrentHashMap get() works

Example:

java

```java
String value = map.get(1);
```

Internal working:

1. Calculate the hash.
2. Calculate the bucket index.
3. Access the bucket.
4. Compare the hash and key.
5. Search the linked list or tree if necessary.
6. Return the value or null.

### Mermaid diagram

mermaid

```mermaid
flowchart TD
    A["get(key)"] --> B["Calculate hash"]
    B --> C["Calculate bucket index"]
    C --> D["Read bucket"]
    D --> E{"Key found?"}
    E -->|Yes| F["Return value"]
    E -->|No| G{"ForwardingNode?"}
    G -->|Yes| H["Search new table"]
    G -->|No| I["Search list or tree"]
    I --> J{"Key found?"}
    J -->|Yes| F
    J -->|No| K["Return null"]
```

Important: Reads generally do not require locking the bucket. Volatile fields and other concurrency mechanisms provide the required visibility guarantees.

# 8. What is volatile in ConcurrentHashMap?

The `volatile` keyword provides visibility guarantees between threads.

Example:

java

```java
volatile int value = 10;
```

Suppose:

- Thread 1 updates the value.
- Thread 2 reads the value.

Volatile helps ensure that Thread 2 observes the properly published update.

In ConcurrentHashMap:

java

```java
volatile V val;
volatile Node<K,V> next;
```

This is important because multiple threads access the same bucket.

Interview answer: Volatile provides memory visibility and ordering guarantees, but it does not make compound operations automatically atomic.

# 9. How ConcurrentHashMap resizes internally

This is one of the most important advanced interview questions.

Unlike a simple single-threaded resize, ConcurrentHashMap supports cooperative resizing.

That means multiple threads can help transfer entries from the old table to the new table.

### Example

Suppose:

text

```text
Old capacity = 16
New capacity = 32
```

ConcurrentHashMap creates a new table and transfers the old buckets.

### What is ForwardingNode?

ForwardingNode is a special internal node that indicates that a bucket has been transferred to the new table.

Simplified structure:

java

```java
static final class ForwardingNode<K,V>
        extends Node<K,V> {

    final Node<K,V>[] nextTable;

    ForwardingNode(Node<K,V>[] nextTable) {
        super(MOVED, null, null, null);
        this.nextTable = nextTable;
    }
}
```

Here, `MOVED` is a special hash marker.

### Resizing diagram

mermaid

```mermaid
flowchart TD
    A["Resize initiated"] --> B["Create new table"]
    B --> C["Transfer old buckets"]
    C --> D["Multiple threads help transfer"]
    D --> E["Install ForwardingNode"]
    E --> F["Operations encountering moved buckets use new table"]
    F --> G["Complete transfer"]
    G --> H["New table becomes active"]
```

### Important internal methods

| Method | Purpose |
| --- | --- |
| `initTable()` | Initializes bucket array |
| `putVal()` | Inserts or updates entries |
| `get()` | Retrieves values |
| `transfer()` | Transfers buckets during resizing |
| `helpTransfer()` | Helps another thread during resizing |
| `addCount()` | Updates element count |
| `treeifyBin()` | Converts a bucket to a tree when appropriate |

# 10. What is sizeCtl in ConcurrentHashMap?

`sizeCtl` is an important internal control variable.

It is used to manage table initialization, resizing, and resize coordination.

Its meaning depends on its value:

| Value | Meaning |
| --- | --- |
| 0 | Default initialization state |
| Positive | Initialization size or resize threshold |
| -1 | Table initialization in progress |
| Other negative values | Resizing coordination information |

This is a simplified interpretation; negative values encode additional resize state.

Interview question: Why is `sizeCtl` important?

Answer: It helps coordinate table initialization and resizing among multiple threads without requiring a global lock for ordinary map operations.

# 11. Why ConcurrentHashMap does not allow null keys and values

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(null, "Java");    // NullPointerException
map.put(1, null);         // NullPointerException
```

Reason:

ConcurrentHashMap needs to distinguish clearly between:

- Key not present.
- Key present with a value.

Since `get()` returns null when a key is absent, allowing null values would make concurrent retrieval semantics ambiguous.

# 12. HashMap vs ConcurrentHashMap

| Feature | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Thread-safe | No | Yes |
| Null key | One | No |
| Null values | Yes | No |
| CAS | No | Yes |
| Bucket locking | No | Yes, when needed |
| Collision handling | List / Tree | List / Tree |
| Resizing | Normal resize | Cooperative resize |
| Iterators | Fail-fast, best effort | Weakly consistent |
| Package | java.util | java.util.concurrent |

# 13. ConcurrentHashMap practical coding examples

### Example 1: Multiple threads inserting data

java

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        ConcurrentHashMap<Integer, String> map =
                new ConcurrentHashMap<>();

        ExecutorService executor =
                Executors.newFixedThreadPool(5);

        for (int i = 1; i <= 100; i++) {

            final int key = i;

            executor.submit(() ->
                    map.put(key, "Value" + key)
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

### Example 2: Atomic frequency counter

Suppose we want to count word occurrences.

java

```java
import java.util.concurrent.*;

public class Main {

    public static void main(String[] args) {

        ConcurrentHashMap<String, Integer> map =
                new ConcurrentHashMap<>();

        map.merge("Java", 1, Integer::sum);
        map.merge("Python", 1, Integer::sum);
        map.merge("Java", 1, Integer::sum);

        System.out.println(map);
    }
}
```

Output:

text

```text
{Java=2, Python=1}
```

`merge()` performs the per-key update atomically.

### Example 3: putIfAbsent()

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.putIfAbsent(1, "Java");

map.putIfAbsent(1, "Python");

System.out.println(map.get(1));
```

Output:

text

```text
Java
```

The second call does not replace the existing value.

### Example 4: computeIfAbsent()

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.computeIfAbsent(1, key -> "Java");

System.out.println(map.get(1));
```

Output:

text

```text
Java
```

Useful for caching and lazy initialization.

# 14. Top 15 ConcurrentHashMap interview questions and answers

### Q1. What is ConcurrentHashMap?

It is a thread-safe Map implementation that supports concurrent reads and updates.

### Q2. How does ConcurrentHashMap work internally in Java 8?

It uses an array of buckets, linked lists, Red-Black Trees, CAS operations, synchronized bucket updates, volatile fields, and cooperative resizing.

### Q3. What is CAS?

CAS means Compare-And-Swap. It atomically updates a value if the current value matches the expected value.

### Q4. Why does ConcurrentHashMap use CAS?

To insert nodes into empty buckets efficiently without requiring a synchronized block.

### Q5. Why does ConcurrentHashMap use synchronized?

To coordinate updates when multiple threads modify the same occupied bucket.

### Q6. What is ForwardingNode?

It is a special node used during resizing to indicate that a bucket has been transferred to the new table.

### Q7. What is sizeCtl?

An internal variable that coordinates initialization and resizing.

### Q8. Why does ConcurrentHashMap use volatile?

To provide memory visibility and ordering guarantees between threads.

### Q9. Can ConcurrentHashMap store null?

No. Neither null keys nor null values are allowed.

### Q10. Is get() synchronized?

Normally, no. Reads use volatile visibility guarantees and do not require bucket-level synchronization.

### Q11. What is cooperative resizing?

Multiple threads can participate in transferring buckets during table resizing.

### Q12. What is the difference between HashMap and ConcurrentHashMap?

HashMap is not thread-safe, while ConcurrentHashMap supports concurrent operations using atomic and synchronization mechanisms.

### Q13. What is a weakly consistent iterator?

An iterator that can reflect some modifications made after its creation without throwing ConcurrentModificationException simply because the map changed.

### Q14. Is ConcurrentHashMap completely lock-free?

No. It uses CAS in some operations but also uses synchronization for certain bucket updates.

### Q15. Can two threads update different buckets simultaneously?

Yes. ConcurrentHashMap supports concurrent updates to different buckets, subject to resizing and other coordination.

# 15. Advanced interview questions – Scenario based

These are particularly useful for senior Java developer interviews.

| Scenario | Expected answer |
| --- | --- |
| Two threads insert into an empty same bucket | CAS ensures only one wins the insertion |
| Two threads update the same occupied bucket | Bucket-level synchronization coordinates updates |
| Two threads update different buckets | They can generally proceed concurrently |
| Resize starts during insertion | Threads may help transfer buckets |
| Thread encounters ForwardingNode | It can follow the new table or help transfer |
| Two keys have the same hash | Collision handling using list or tree |
| Two threads call putIfAbsent for the same key | Only one value wins the absent-key insertion |
| Multiple threads increment a counter | Use `merge()` or another atomic per-key operation |

# 16. Test your ConcurrentHashMap interview knowledge

Try these 15 questions before checking your answers.

15-question mock interview

0/15 answered

1. What does CAS stand for?

A. Concurrent Access System

B. Compare-And-Swap

C. Compare-And-Synchronize

D. Concurrent Atomic Storage

2. Which mechanism is used to insert into an empty bucket?

A. synchronized

B. CAS

C. wait()

D. notify()

3. Why does ConcurrentHashMap use synchronized?

A. To lock the complete map

B. To coordinate updates to occupied buckets

C. To prevent reads

D. To disable resizing

4. Which node is used during resizing?

A. TreeNode

B. EntryNode

C. ForwardingNode

D. LockNode

5. Does ConcurrentHashMap allow null keys?

A. Yes

B. No

C. Only one

D. Only during initialization

6. What does volatile provide?

A. Thread creation

B. Memory visibility and ordering

C. Automatic locking

D. Database synchronization

7. What is cooperative resizing?

A. One thread transfers all buckets

B. Multiple threads help transfer buckets

C. Resizing is disabled

D. Only readers resize

8. Which method inserts only if a key is absent?

A. put()

B. replace()

C. putIfAbsent()

D. get()

9. What is sizeCtl used for?

A. Storing values

B. Managing initialization and resizing

C. Checking null keys

D. Sorting entries

10. Are ConcurrentHashMap iterators fail-fast?

A. Always

B. No, they are weakly consistent

C. Only during reads

D. Only during writes

11. Can ConcurrentHashMap use Red-Black Trees?

A. Yes

B. No

C. Only Java 7

D. Only with String keys

12. Is get() normally synchronized?

A. Yes, globally

B. Yes, on every bucket

C. No

D. Only for integer keys

13. Which method is useful for atomic frequency counting?

A. merge()

B. toString()

C. clear()

D. keySet()

14. Is ConcurrentHashMap completely lock-free?

A. Yes

B. No

C. Only during resizing

D. Only for reads

15. Can two threads update different buckets concurrently?

A. No

B. Yes, generally

C. Only with external locks

D. Only if keys are Strings

 Submit all answers

## 17. Final one-minute interview explanation

If an interviewer asks, "Explain ConcurrentHashMap internals in Java 8", you can answer:

"ConcurrentHashMap is a thread-safe Map implementation. Internally, it uses an array of buckets, where collisions are handled through linked lists or Red-Black Trees.

When inserting an entry into an empty bucket, it uses CAS. When updating an occupied bucket, it uses synchronized blocks on the bucket's first node to coordinate concurrent modifications.

It uses volatile fields to provide memory visibility between threads. During resizing, multiple threads can help transfer buckets using ForwardingNode.

Unlike HashMap, ConcurrentHashMap does not allow null keys or null values. Its design allows concurrent access without locking the entire map for every operation."

Interview-ready summaryMy recommendation: Master these five internal concepts especially well:

1. CAS – Compare-And-Swap.
2. Bucket-level synchronized locking.
3. Volatile and memory visibility.
4. ForwardingNode and cooperative resizing.
5. `putVal()`, `transfer()`, and `sizeCtl()`.

These are among the most valuable topics when explaining ConcurrentHashMap in a senior Java developer interview.

---
## ConcurrentHashMap – All 15 Quiz Answers

Correct answer key| Q.No. | Correct answer | Explanation |
| --- | --- | --- |
| 1 | B. Compare-And-Swap | Atomic update operation |
| 2 | B. CAS | Inserts into an empty bucket |
| 3 | B. Coordinate updates to occupied buckets | Uses bucket-level synchronization |
| 4 | C. ForwardingNode | Helps coordinate resizing |
| 5 | B. No | Null keys are prohibited |
| 6 | B. Memory visibility and ordering | Provided by volatile |
| 7 | B. Multiple threads help transfer buckets | Cooperative resizing |
| 8 | C. putIfAbsent() | Inserts only if the key is absent |
| 9 | B. Managing initialization and resizing | Purpose of sizeCtl |
| 10 | B. Weakly consistent | Iterators tolerate concurrent modifications |
| 11 | A. Yes | Supports Red-Black Tree bins |
| 12 | C. No | get() normally doesn't synchronize |
| 13 | A. merge() | Useful for atomic frequency counting |
| 14 | B. No | Uses both CAS and synchronization |
| 15 | B. Yes, generally | Different buckets can be updated concurrently |

## Quick revision – Remember these

1. CAS = Compare-And-Swap.
2. Empty bucket insertion = CAS.
3. Occupied bucket update = synchronized.
4. Resizing = ForwardingNode.
5. Memory visibility = volatile.
6. Cooperative resizing = Multiple threads.
7. Null keys = Not allowed.
8. Null values = Not allowed.
9. Atomic insertion = putIfAbsent().
10. Atomic frequency update = merge().
11. Resizing control = sizeCtl.
12. Collision handling = LinkedList / Red-Black Tree.
13. Iterator = Weakly consistent.
14. Reads = Normally no bucket lock.
15. Thread safety = CAS + synchronization + memory visibility.

Interview tip: The most important distinction to explain is that ConcurrentHashMap is not completely lock-free. It combines CAS-based operations with synchronized bucket updates to support concurrency efficiently.

---
# What is Spread Hash in Java HashMap and ConcurrentHashMap?

Spread Hash is a technique used by Java's HashMap and ConcurrentHashMap to improve the distribution of hash values across the bucket array.

In simple words:

It takes the original hash code generated by `hashCode()` and mixes its higher 16 bits with its lower 16 bits to reduce collisions.

## 1. Why do we need Spread Hash?

Suppose we have a HashMap with capacity 16.

The bucket index is calculated using:

java

```java
index = (n - 1) & hash;
```

Here:

- `n` = capacity.
- `hash` = spread hash.
- `&` = bitwise AND.

Because capacity is 16, the index calculation uses only the lower 4 bits of the hash.

Problem: What if the higher bits contain useful differences, but the lower bits are identical?

Those keys may go into the same bucket, causing collisions.

Spread hashing helps mix higher-bit information into the lower bits.

## 2. How does Java calculate Spread Hash?

In Java 8+ HashMap:

java

```java
static final int hash(Object key) {
    int h;

    return (key == null) ? 0 :
           (h = key.hashCode()) ^ (h >>> 16);
}
```

Let's understand this expression:

java

```java
h ^ (h >>> 16)
```

- `h` = Original hash code.
- `>>> 16` = Unsigned right shift by 16 bits.
- `^` = Bitwise XOR.

It combines the higher 16 bits with the lower 16 bits.

## 3. Visual representation

Original 32-bit hash

## Higher 16 bits

# H

## Lower 16 bits

# L

Right shift by 16

$h \ >>> \ 16$

XOR operation

$h \oplus (h \ >>> \ 16)$

## Spread Hash

Higher-bit information is mixed into lower bits.

## 4. Practical Java example

Let's understand with actual code.

java

```java
public class HashExample {

    public static void main(String[] args) {

        int h = 65536;

        int spreadHash = h ^ (h >>> 16);

        System.out.println("Original Hash: " + h);
        System.out.println("Spread Hash: " + spreadHash);
    }
}
```

Output:

text

```text
Original Hash: 65536
Spread Hash: 65537
```

Why?

Binary representation:

text

```text
Original hash:

00000000 00000001 00000000 00000000

After >>> 16:

00000000 00000000 00000000 00000001

XOR:

00000000 00000001 00000000 00000001

Result = 65537
```

Notice that the higher-bit information has influenced the lower bits.

## 5. How does Spread Hash calculate the bucket index?

Suppose:

java

```java
int capacity = 16;
int hash = 65537;

int index = (capacity - 1) & hash;

System.out.println(index);
```

Output:

text

```text
1
```

Calculation:

text

```text
Capacity = 16

Capacity - 1 = 15

15 in binary:
0000 1111

65537 in binary (lower bits):
0000 0001

AND:
0000 0001

Bucket index = 1
```

## 6. Complete internal flow

mermaid

```mermaid
flowchart TD
    A["Key"] --> B["hashCode()"]
    B --> C["Original hash"]
    C --> D["Spread hash: h ^ (h >>> 16)"]
    D --> E["Calculate bucket index"]
    E --> F["(n - 1) & hash"]
    F --> G["Find bucket"]
    G --> H["Insert or handle collision"]
```

## 7. Does ConcurrentHashMap also use Spread Hash?

Yes\!

Java 8+ ConcurrentHashMap also uses hash spreading, but its implementation differs slightly from HashMap.

HashMap:

java

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 :
           (h = key.hashCode()) ^ (h >>> 16);
}
```

ConcurrentHashMap:

java

```java
static final int spread(int h) {
    return (h ^ (h >>> 16)) & HASH_BITS;
}
```

Here:

java

```java
static final int HASH_BITS = 0x7fffffff;
```

The mask clears the sign bit, ensuring that ordinary spread hashes are non-negative.

ConcurrentHashMap also reserves special negative hash values for internal node types.

## 8. HashMap vs ConcurrentHashMap Spread Hash

| Feature | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Original hash | `hashCode()` | `hashCode()` |
| Hash spreading | XOR and right shift | XOR and right shift |
| Formula | `h ^ (h >>> 16)` | `(h ^ (h >>> 16)) & HASH_BITS` |
| Sign bit cleared | No | Yes |
| Null key | Allowed | Not allowed |

## 9. Important interview questions

Q1. What is Spread Hash?

Spread Hash mixes higher bits of the original hash code with lower bits to improve bucket distribution and reduce collisions.

Q2. Why does HashMap use `h ^ (h >>> 16)`?

Because bucket indexing primarily uses lower bits. Mixing higher bits into lower bits helps distribute keys more effectively.

Q3. What does `>>>` mean?

Unsigned right shift. It shifts bits to the right and fills vacant positions with zeros.

Q4. What does `^` mean?

Bitwise XOR. A result bit is 1 when the corresponding input bits differ.

Q5. Does Spread Hash eliminate collisions?

No. It helps reduce poor distribution but cannot guarantee collision-free hashing.

Q6. Is Spread Hash used in ConcurrentHashMap?

Yes. Java 8+ ConcurrentHashMap uses a similar spreading technique with an additional mask.

Remember for interviewsOne-line answer:

Spread Hash is a hash-mixing technique used by Java HashMap and ConcurrentHashMap to combine higher-order bits with lower-order bits using XOR and unsigned right shift, improving bucket distribution and reducing collisions.

## 10. Test your understanding

5 quick questions

0/5

1. What is the main purpose of Spread Hash?

A. Increase capacity

B. Reduce poor hash distribution and collisions

C. Make HashMap thread-safe

D. Sort keys

2. What does \>\>\> mean in Java?

A. Signed right shift

B. Unsigned right shift

C. Left shift

D. XOR

3. What is the HashMap spread formula?

A. h + (h \>\>\> 16)

B. h ^ (h \>\>\> 16)

C. h & (h \>\>\> 16)

D. h \* 16

4. Does Spread Hash eliminate all collisions?

A. Yes

B. No

C. Only for String keys

D. Only for Integer keys

5. What additional operation does ConcurrentHashMap use?

A. HASH\_BITS mask

B. Sorting

C. Division by capacity

D. Modulo only

 Submit answers

 ---
 ## Spread Hash – 5 Quiz Answers

| Q.No. | Correct answer | Explanation |
| --- | --- | --- |
| 1 | B. Reduce poor hash distribution and collisions | Mixes higher and lower bits. |
| 2 | B. Unsigned right shift | `>>>` fills vacant bits with zeros. |
| 3 | B. `h ^ (h >>> 16)` | HashMap spread formula. |
| 4 | B. No | Spread Hash cannot eliminate all collisions. |
| 5 | A. HASH\_BITS mask | ConcurrentHashMap clears the sign bit. |

## Quick revision

Remember these formulas:

HashMap:

java

```java
h ^ (h >>> 16)
```

ConcurrentHashMap:

java

```java
(h ^ (h >>> 16)) & HASH_BITS
```

Bucket index:

java

```java
(n - 1) & hash
```

Interview tipSpread Hash improves hash distribution by mixing higher-order bits into lower-order bits. It reduces the probability of collisions but does not guarantee collision-free buckets.

---
# HashMap vs ConcurrentHashMap – Simple Interview Explanation

Let's understand both in very simple language so you can confidently explain them in a Java interview.

# 1. What is HashMap?

Interview answer:

HashMap is a collection in Java that stores data in key-value pairs. Internally, it uses an array of buckets. It calculates a hash for the key to identify the bucket where the data should be stored.

If multiple keys go into the same bucket, HashMap handles collisions using a LinkedList or Red-Black Tree.

Example:

java

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");

System.out.println(map.get(1));
```

Output:

text

```text
Java
```

## 2\. How does HashMap work internally?

Imagine you store three values:

java

```java
map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");
```

HashMap follows these steps:

1. Calls `hashCode()` on the key.
2. Calculates the spread hash.
3. Calculates the bucket index.
4. Stores the key-value pair in that bucket.
5. If the bucket is already occupied, it handles the collision.

### Simple diagram

mermaid

```mermaid
flowchart TD
    A["put(1, Java)"] --> B["hashCode()"]
    B --> C["Spread Hash"]
    C --> D["Calculate Bucket Index"]
    D --> E["Find Bucket"]
    E --> F["Store Key-Value Pair"]
```

## 3\. What is Spread Hash?

In simple words:

Spread Hash mixes the higher bits and lower bits of a hash code to improve bucket distribution.

HashMap uses:

java

```java
h ^ (h >>> 16)
```

Bucket index:

java

```java
(n - 1) & hash
```

You don't need to explain the binary calculation unless the interviewer asks.

## 4\. What is Collision in HashMap?

Collision happens when two different keys get the same bucket index.

Example:

java

```java
map.put(1, "Java");
map.put(17, "Python");
```

Assuming capacity is 16:

text

```text
(16 - 1) & 1  = 1
(16 - 1) & 17 = 1
```

Both keys go into bucket 1.

HashMap handles this using a LinkedList or Red-Black Tree.

HashMap Implementation

[javanotes.org](<https://www.javanotes.org/post/hashmap-implementation?utm_source=chatgpt.com>)

## 5\. When does HashMap use Red-Black Tree?

When too many entries are present in one bucket, HashMap may convert the LinkedList into a Red-Black Tree.

Remember:

- Treeification threshold: 8.
- Minimum capacity for treeification: 64.
- If capacity is below 64, HashMap generally resizes instead.

Why?

A LinkedList search can take O(n), while a balanced tree can provide O(log n) search under suitable conditions.

## 6\. How does HashMap resize?

Default values:

| Property | Value |
| --- | --- |
| Initial capacity | 16 |
| Load factor | 0.75 |
| Threshold | 12 |

Formula:

java

```java
threshold = capacity * loadFactor;
```

When the 13th distinct entry is inserted into a default HashMap, it normally grows from capacity 16 to 32.

# 7\. What is ConcurrentHashMap?

Interview answer:

ConcurrentHashMap is a thread-safe implementation of the Map interface.

It allows multiple threads to access and update the map concurrently without locking the entire map for every operation.

It is mainly used in multithreaded applications.

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");
```

## 8\. How does ConcurrentHashMap work internally?

In Java 8 and later, ConcurrentHashMap uses:

- Array of buckets.
- LinkedList for collisions.
- Red-Black Tree for heavy collisions.
- CAS operations.
- Synchronized blocks.
- Volatile fields.

### Simple working

When we call:

java

```java
map.put(1, "Java");
```

ConcurrentHashMap:

1. Calculates the hash.
2. Finds the bucket.
3. Checks whether the bucket is empty.
4. If empty, uses CAS to insert the node.
5. If occupied, uses synchronization to coordinate updates.
6. Updates the value or inserts a new node.

### Diagram

mermaid

```mermaid
flowchart TD
    A["put(key, value)"] --> B["Calculate Hash"]
    B --> C["Find Bucket"]
    C --> D{"Bucket Empty?"}
    D -->|Yes| E["Insert using CAS"]
    D -->|No| F["Synchronize on Bucket Head"]
    F --> G["Update or Insert Node"]
    E --> H["Complete"]
    G --> H
```

# 9\. What is CAS?

CAS means Compare-And-Swap.

In simple words:

CAS checks whether a value is still the expected value. If it matches, it updates the value atomically.

Example:

text

```text
Current value = 10

Thread 1 wants to change 10 to 20.
CAS succeeds.

Thread 2 wants to change 10 to 30.
CAS fails because the current value is now 20.
```

Why does ConcurrentHashMap use CAS?

To insert data into empty buckets efficiently without using synchronized blocks.

# 10\. Why does ConcurrentHashMap use synchronized?

Suppose two threads want to update the same bucket.

- Thread 1 acquires the bucket lock.
- Thread 2 waits.
- Thread 1 completes its update.
- Thread 2 gets the lock and performs its update.

This prevents conflicting modifications to the same bucket.

Important: Different buckets can generally be updated concurrently.

# 11\. What is volatile?

Volatile is used for memory visibility between threads.

For example:

java

```java
volatile int value = 10;
```

If one thread updates the value, other threads can observe the properly published update.

In ConcurrentHashMap, volatile fields help threads see updated node values and references.

Remember: volatile does not make every operation atomic.

# 12\. How does ConcurrentHashMap resize?

ConcurrentHashMap supports cooperative resizing.

This means multiple threads can help transfer entries from the old bucket array to the new bucket array.

Important term: ForwardingNode.

It indicates that a bucket has already been transferred to the new table.

mermaid

```mermaid
flowchart TD
    A["Resize starts"] --> B["Create new bucket array"]
    B --> C["Transfer existing buckets"]
    C --> D["Multiple threads can help"]
    D --> E["ForwardingNode installed"]
    E --> F["Operations use new table"]
```

# 13\. HashMap vs ConcurrentHashMap – Most important interview question

| Feature | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Thread-safe | No | Yes |
| Null key | One allowed | Not allowed |
| Null values | Allowed | Not allowed |
| Internal structure | Array, LinkedList, Tree | Array, LinkedList, Tree |
| CAS | No | Yes |
| Synchronization | No internal synchronization | Bucket-level synchronization when needed |
| Concurrent access | Not safe for concurrent modifications | Supported |
| Resizing | Normal resize | Cooperative resize |
| Iterator | Fail-fast, best effort | Weakly consistent |

# 14\. Real-world example

Imagine an application where 100 users are accessing a shared map.

Using HashMap:

- Multiple threads can read it safely if it is not being modified.
- Concurrent modifications require external synchronization.
- Unsynchronized concurrent updates are unsafe.

Using ConcurrentHashMap:

- Multiple threads can read and update concurrently.
- It coordinates updates using CAS and synchronization.
- It is suitable for shared caches and counters.

Example:

java

```java
ConcurrentHashMap<String, Integer> counter =
        new ConcurrentHashMap<>();

counter.merge("Java", 1, Integer::sum);
counter.merge("Java", 1, Integer::sum);

System.out.println(counter.get("Java"));
```

Output:

text

```text
2
```

# 15\. Top 10 interview questions with simple answers

| Question | Simple interview answer |
| --- | --- |
| 1\. What is HashMap? | Stores data in key-value pairs. |
| 2\. How does HashMap work? | Uses hashCode, spread hash and bucket index. |
| 3\. What is collision? | Two keys mapping to the same bucket. |
| 4\. How are collisions handled? | LinkedList or Red-Black Tree. |
| 5\. What is load factor? | Controls when HashMap resizes. |
| 6\. What is ConcurrentHashMap? | Thread-safe Map implementation. |
| 7\. What is CAS? | Compare-And-Swap, an atomic update operation. |
| 8\. Why synchronized? | Coordinates updates to occupied buckets. |
| 9\. Why volatile? | Provides memory visibility. |
| 10\. What is ForwardingNode? | Indicates a bucket has moved during resizing. |

# 16\. Most important: How to explain both in an interview

These are ready-to-speak answers. Try to remember them.

HashMap – 30-second answer"HashMap stores data in key-value pairs. Internally, it uses an array of buckets. When we insert a key, HashMap calls hashCode(), calculates the spread hash and finds the bucket index. If multiple keys map to the same bucket, it handles collisions using LinkedList or Red-Black Tree. HashMap is not thread-safe and allows one null key and multiple null values."

ConcurrentHashMap – 30-second answer"ConcurrentHashMap is a thread-safe implementation of Map. Internally, it uses an array of buckets, LinkedList and Red-Black Tree. It uses CAS to insert nodes into empty buckets and synchronized blocks to coordinate updates to occupied buckets. It also uses volatile fields for memory visibility and supports concurrent resizing using ForwardingNode. It does not allow null keys or null values."

# 17. Interview practice – Test yourself

Try these 10 questions. Answers will appear after you submit.

Java interview mock test

0/10 answered

1. Is HashMap thread-safe?

A. Yes

B. No

2. Which method is used to generate the original hash code?

A. equals()

B. hashCode()

C. toString()

3. What is the default HashMap load factor?

A. 0.5

B. 0.75

C. 1.0

4. How does HashMap handle collisions?

A. Array only

B. LinkedList and Red-Black Tree

C. Stack

5. What does CAS mean?

A. Compare-And-Swap

B. Create-And-Store

C. Compare-And-Synchronize

6. Is ConcurrentHashMap thread-safe?

A. Yes

B. No

7. Can ConcurrentHashMap store null values?

A. Yes

B. No

8. What does volatile provide?

A. Memory visibility

B. Automatic locking

C. Sorting

9. What is ForwardingNode?

A. A normal key

B. A special node used during resizing

C. A hash function

10. Can different buckets be updated concurrently?

A. Generally yes

B. Never

C. Only with a global lock

 Submit answers

My suggestion: First become confident explaining HashMap, collision handling, `hashCode()` and `equals()`. Then focus on ConcurrentHashMap, CAS, volatile, synchronized and resizing. These concepts form a strong foundation for Java developer interviews.

---
This is a very good question\! The confusion happens because ConcurrentHashMap's internal architecture changed between Java 7 and Java 8.

Both explanations are correct, but they describe different Java versions.

Let's understand simply.

# 1. Java 7 ConcurrentHashMap – Segment-based architecture

In Java 7, ConcurrentHashMap uses:

- Segment array.
- Each Segment contains a HashEntry array.
- Each Segment acts like a small independently locked HashMap.

Think of a Segment as a separate section of the map.

ConcurrentHashMap（1.7版本和1.8版本） - 小L要努力吖 - 博客园

[cnblogs.com](<https://www.cnblogs.com/ljl150/p/12621649.html?utm_source=chatgpt.com>)

### Example

Suppose ConcurrentHashMap has 4 segments.

text

```text
ConcurrentHashMap
       |
       v
  Segment Array
  +---------+
  | Segment0|
  |---------|
  | Segment1|
  |---------|
  | Segment2|
  |---------|
  | Segment3|
  +---------+
```

Each segment contains its own bucket array:

text

```text
Segment 0  --> HashEntry[]
Segment 1  --> HashEntry[]
Segment 2  --> HashEntry[]
Segment 3  --> HashEntry[]
```

### How locking works in Java 7

Suppose:

- Thread 1 updates Segment 0.
- Thread 2 updates Segment 2.

Both can work simultaneously because they acquire different segment locks.

But if both threads update Segment 0, one must wait for the other.

Interview point: Java 7 ConcurrentHashMap uses Segment-based locking.

# 2. Java 8 and later – Bucket-based architecture

Java 8 completely changed the internal implementation.

It removed the Segment-based architecture.

Instead, it uses:

- Array of buckets.
- LinkedList.
- Red-Black Tree.
- CAS.
- synchronized blocks.
- volatile fields.

Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium

[medium.com](<https://medium.com/%40gaddamnaveen192/java-8-concurrenthashmap-internals-how-cas-killed-segment-locks-652227349d25?utm_source=chatgpt.com>)

### How locking works in Java 8+

Suppose we have:

text

```text
Bucket Array

Bucket 0
Bucket 1
Bucket 2
Bucket 3
Bucket 4
```

- Thread 1 updates Bucket 0.
- Thread 2 updates Bucket 3.

They can generally work simultaneously.

If two threads update the same occupied bucket, synchronization coordinates their updates.

If the bucket is empty, CAS can be used for insertion.

Interview point: Java 8+ ConcurrentHashMap uses bucket-level synchronization instead of Segment-based locking.

# 3. Java 7 vs Java 8 – Main difference

| Feature | Java 7 | Java 8 and later |
| --- | --- | --- |
| Internal structure | Segment array | Node bucket array |
| Locking | Segment-level locking | Bucket-level synchronization |
| CAS | Used in some internal operations | Used for empty-bucket insertion and other coordination |
| Collision handling | LinkedList | LinkedList / Red-Black Tree |
| Segment class | Yes | No |
| Red-Black Tree | No | Yes |
| Resizing | Segment-level resizing | Cooperative table resizing |
| ForwardingNode | No | Yes |

# 4. Understand the architecture visually

Java 7

Segment-basedtext

```text
ConcurrentHashMap
        |
   Segment Array
     /  |  \
   S0   S1   S2
   |    |    |
  Table Table Table
```

Locking happens at Segment level.

Java 8+

Bucket-basedtext

```text
ConcurrentHashMap
        |
    Node Array
     /  |  \
    B0  B1  B2
    |   |   |
   Node Node Node
```

Locking happens at bucket level when required.

# 5. Most important interview question

Interviewer: Does ConcurrentHashMap use Segments or an array of buckets?

Your answer should be:

"Before Java 8, ConcurrentHashMap used Segment-based locking. Internally, it maintained an array of Segments, and each Segment contained its own HashEntry array.

From Java 8 onwards, the implementation was redesigned. It removed Segments and uses an array of Node buckets. It uses CAS for inserting into empty buckets and synchronized blocks for coordinating updates to occupied buckets. It also supports LinkedList and Red-Black Tree for collision handling."

# 6. Remember this simple trick

# Java 7 = Segments

# Java 8+ = Buckets + CAS + synchronized

HashMap: Array of buckets in both Java 7 and Java 8+, with implementation differences in collision handling.

ConcurrentHashMap: Segment architecture in Java 7; bucket architecture in Java 8+.

My interview recommendation: Unless the interviewer specifically asks about Java 7, explain the Java 8+ implementation first. It is the modern implementation used in current Java versions.

