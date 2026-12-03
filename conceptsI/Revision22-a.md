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
