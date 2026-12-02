# HashMap Internals in Java (With Mermaid Diagrams)

`HashMap` is a collection class in Java that stores data in key-value pairs. It is part of the `java.util` package.

Internally, HashMap uses:

- Array (Bucket array)
- Hash function
- LinkedList (for collision handling)
- Red-Black Tree (when collision threshold is reached)

Let's understand how HashMap works internally, step by step.

## 1. Internal structure of HashMap

A HashMap internally maintains an array of nodes called a bucket array.

Each bucket stores a reference to a node containing:

- Hash
- Key
- Value
- Next (reference to the next node)

How HashMap Works Internally?. Principle of Hashing | by Ramjeet Mahto | Medium

[medium.com](<https://medium.com/%40ramjeet.mahto77/how-hashmap-works-internally-be7ada869d51?utm_source=chatgpt.com>)

Internal Node structure (simplified):

java

```java
static class Node<K,V> {
    final int hash;
    final K key;
    V value;
    Node<K,V> next;
}
```

## 2. How HashMap stores elements – put() method

Suppose we execute:

java

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");
```

### Internal working

1. HashMap calls `hashCode()` on the key.
2. It calculates the spread hash.
3. It calculates the bucket index.
4. It checks whether the bucket is empty.
5. If empty, it inserts a new node.
6. If occupied, it handles the collision.
7. If the key already exists, it replaces the old value.

### Mermaid diagram – put() operation

mermaid

```mermaid

flowchart TD
    A["map.put(key, value)"] --> B["Calculate key.hashCode()"]
    B --> C["Apply hash spreading"]
    C --> D["Calculate bucket index"]
    D --> E{"Bucket empty?"}
    E -->|Yes| F["Create new Node"]
    E -->|No| G["Check existing node"]
    G --> H{"Same key?"}
    H -->|Yes| I["Replace existing value"]
    H -->|No| J["Check next node"]
    J --> K{"Collision chain exists?"}
    K -->|Yes| L["Search linked list or tree"]
    K -->|No| M["Insert new Node"]
    L --> N{"Key found?"}
    N -->|Yes| I
    N -->|No| M
    F --> O["Check resize condition"]
    I --> O
    M --> O
    O --> P["End"]
```

## 3. How HashMap calculates the bucket index

This is one of the most important interview questions.

HashMap uses the following formula:

```
index = (n-1) & hash
```
Where:

- `n` = capacity of the HashMap.
- `hash` = spread hash of the key.
- `&` = bitwise AND operator.

Hash spreading in modern Java implementations:

java

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 :
           (h = key.hashCode()) ^ (h >>> 16);
}
```

Why does HashMap use `h ^ (h >>> 16)`?

It combines higher-order bits with lower-order bits to help distribute hash values across buckets.

### Example

Suppose:

java

```java
int hash = 10;
int capacity = 16;

int index = (capacity - 1) & hash;

System.out.println(index);
```

Output:

text

```text
10
```

Because:

text

```text
Capacity = 16
n - 1    = 15

15 & 10 = 10
```

## 4. How HashMap handles collisions

A collision occurs when two different keys get the same bucket index.

Example:

java

```java
map.put(1, "Java");
map.put(17, "Python");
```

Assuming the capacity is 16 and the spread hashes are 1 and 17:

```
(16-1) & 1 = 1

(16-1) & 17 = 1
```

Both elements go into bucket 1.

### Mermaid diagram – Collision handling

mermaid

```mermaid

flowchart TD
    A["Insert new key-value pair"] --> B["Calculate bucket index"]
    B --> C{"Bucket empty?"}
    C -->|Yes| D["Insert Node"]
    C -->|No| E["Compare hash and key"]
    E --> F{"Existing key?"}
    F -->|Yes| G["Update value"]
    F -->|No| H["Check collision structure"]
    H --> I{"Treeification conditions met?"}
    I -->|No| J["Add to linked list"]
    I -->|Yes| K["Convert to Red-Black Tree"]
    J --> L["End"]
    K --> L
    D --> L
    G --> L
```

### LinkedList representation

Bucket 1

1

Java

17

Python

33

Spring

null

All three keys are stored in the same bucket because they produce the same bucket index.

## 5. When does HashMap convert LinkedList into Red-Black Tree?

Java 8 introduced treeification to improve performance when too many collisions occur in one bucket.

Important constants in HashMap:

java

```java
static final int DEFAULT_INITIAL_CAPACITY = 16;

static final float DEFAULT_LOAD_FACTOR = 0.75f;

static final int TREEIFY_THRESHOLD = 8;

static final int UNTREEIFY_THRESHOLD = 6;

static final int MIN_TREEIFY_CAPACITY = 64;
```

| Constant | Value | Meaning |
| --- | --- | --- |
| Initial capacity | 16 | Default bucket array size |
| Load factor | 0.75 | Resize threshold factor |
| Treeify threshold | 8 | Collision threshold for treeification |
| Untreeify threshold | 6 | Threshold used when converting a tree back to a list during resizing |
| Minimum treeify capacity | 64 | Minimum capacity for treeification |

Important interview point:

When a bucket has at least 8 nodes, HashMap may attempt treeification. However, if the table capacity is less than 64, HashMap resizes instead of converting the bucket into a tree.

The exact treeification decision depends on the insertion and resize logic.

### Mermaid diagram – Treeification

mermaid

```mermaid

flowchart TD
    A["Collision occurs"] --> B["Insert node into bucket"]
    B --> C{"Treeification threshold reached?"}
    C -->|No| D["Continue LinkedList"]
    C -->|Yes| E{"Capacity >= 64?"}
    E -->|No| F["Resize HashMap"]
    E -->|Yes| G["Convert LinkedList to Red-Black Tree"]
    G --> H["Tree-based bucket"]
    D --> I["End"]
    F --> I
    H --> I
```

🧠 How HashMap Works Internally After Java 8 (With Visual Diagrams) | by Priyaranjanpatra | Medium

[medium.com](<https://medium.com/%40priyaranjanpatraa/how-hashmap-works-internally-after-java-8-with-visual-diagrams-cba0725de9e8?utm_source=chatgpt.com>)

## 6. How HashMap retrieves elements – get() method

Suppose:

java

```java
map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.get(1));
```

Internal working:

1. Calculate the hash of the key.
2. Calculate the bucket index.
3. Go to the corresponding bucket.
4. Compare the hash and key.
5. If the key is found, return its value.
6. Otherwise, search the linked list or tree.
7. If not found, return `null`.

### Mermaid diagram – get() operation

mermaid

```mermaid

flowchart TD
    A["map.get(key)"] --> B["Calculate hash"]
    B --> C["Calculate bucket index"]
    C --> D["Access bucket"]
    D --> E{"Bucket empty?"}
    E -->|Yes| F["Return null"]
    E -->|No| G["Compare hash and key"]
    G --> H{"Key matches?"}
    H -->|Yes| I["Return value"]
    H -->|No| J["Search next node or tree"]
    J --> K{"Key found?"}
    K -->|Yes| I
    K -->|No| F
```

## 7. How HashMap resizes internally

Default capacity = 16.

Default load factor = 0.75.

The resize threshold is:

```
16 * 0.75 = 12
```
When the number of entries exceeds the threshold, HashMap generally resizes its bucket array.

New capacity:

```
16 * 2 = 32
```

### Example

java

```java
HashMap<Integer, String> map = new HashMap<>();

for (int i = 1; i <= 13; i++) {
    map.put(i, "Value" + i);
}
```

The table is allocated lazily on first insertion. With the default settings, insertion of the 13th distinct entry causes the resize from capacity 16 to 32, assuming no prior changes.

### Mermaid diagram – Resize operation

mermaid

```mermaid

flowchart TD
    A["Insert new entry"] --> B["Check size > threshold"]
    B --> C{"Resize required?"}
    C -->|No| D["Continue"]
    C -->|Yes| E["Create new array"]
    E --> F["Double capacity"]
    F --> G["Redistribute existing nodes"]
    G --> H["Update threshold"]
    H --> I["Continue operations"]
    D --> I
```

## 8. HashMap internal architecture – Complete overview

This diagram connects all the major internal operations.

mermaid

```mermaid

flowchart TD
    A["HashMap"] --> B["Bucket Array"]
    B --> C["Hash Function"]
    C --> D["Calculate Index"]
    D --> E{"Bucket"}
    E -->|Empty| F["Insert Node"]
    E -->|Occupied| G["Collision Handling"]
    G --> H["LinkedList"]
    G --> I["Red-Black Tree"]
    F --> J["Key-Value Storage"]
    H --> J
    I --> J
    J --> K["put() / get() / remove()"]
    K --> L{"Size > Threshold?"}
    L -->|Yes| M["Resize / Rehash"]
    L -->|No| N["Continue"]
```

## 9. Time complexity of HashMap

| Operation | Average case | Worst case |
| --- | --- | --- |
| `put()` | O(1) | O(n), generally; O(log n) for tree bins under suitable key conditions |
| `get()` | O(1) | O(n), generally; O(log n) for tree bins under suitable key conditions |
| `remove()` | O(1) | O(n), generally; O(log n) for tree bins under suitable key conditions |
| `containsKey()` | O(1) | O(n), generally; O(log n) for tree bins under suitable key conditions |

Tree-bin operations are typically O(log n), but their worst-case behavior can depend on hash distribution and key comparison characteristics.

## 10. Important HashMap interview questions

| Interview question | Key answer |
| --- | --- |
| Can HashMap store null keys? | Yes, one null key |
| Can HashMap store null values? | Yes, multiple null values |
| Is HashMap thread-safe? | No |
| What is default capacity? | 16 |
| What is default load factor? | 0.75 |
| What is collision? | Different keys mapping to the same bucket |
| How are collisions handled? | LinkedList and Red-Black Tree |
| When does treeification happen? | Around 8 nodes, subject to capacity conditions |
| What is minimum treeify capacity? | 64 |
| What happens during resizing? | Bucket array capacity doubles |
| Does HashMap maintain insertion order? | No |
| Which method calculates hash? | `hashCode()` |
| Which method checks key equality? | `equals()` |

## 11. Complete internal working – Remember this flow

1. put(key, value)
   Insert a key-value pair.
2. hashCode()
   Generate the key's hash code.
3. Hash spreading
   Mix higher bits with lower bits.
4. Bucket index calculation
   `(n - 1) & hash`
5. Collision handling
   Use LinkedList or Red-Black Tree.
6. Resize
   Double capacity when the threshold is exceeded.
7. get(key)
   Find the bucket and retrieve the value.

Interview tipThe most frequently asked HashMap internal working questions are:

1. How does HashMap work internally?
2. How does HashMap calculate the bucket index?
3. How does HashMap handle collisions?
4. Why does HashMap use a Red-Black Tree?
5. What happens when two keys have the same hash code?
6. What happens if two keys have the same hash code but are not equal?
7. How does HashMap resize?
8. Why should we override both `equals()` and `hashCode()`?

Remember this one-line answer for interviews:

HashMap internally uses an array of buckets, calculates a hash using `hashCode()`, determines the bucket index using `(n - 1) & hash`, handles collisions using linked lists or Red-Black Trees, and resizes when its size exceeds the threshold.

---
# HashMap Internals – 8 Important Java Interview Questions and Answers

Here are detailed interview-ready answers with examples and internal explanations.

## 1. How does HashMap work internally in Java?

Answer:

HashMap stores data in key-value pairs. Internally, it uses an array of buckets, where each bucket stores a Node object.

Each Node contains:

- `hash` – hash value of the key.
- `key` – actual key.
- `value` – associated value.
- `next` – reference to the next node.

Internal working:

1. When we call `put(key, value)`, HashMap calculates the key's hash code.
2. It applies a hash-spreading function.
3. It calculates the bucket index.
4. If the bucket is empty, it inserts a new node.
5. If the bucket is occupied, it checks for a collision.
6. If the key already exists, it updates the value.
7. Otherwise, it adds a new node to the bucket's linked list or tree.
8. If the size exceeds the threshold, HashMap resizes.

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

Interview one-line answer: HashMap uses an array of buckets and handles collisions using LinkedList or Red-Black Tree.

## 2\. How does HashMap calculate the bucket index?

Answer:

HashMap calculates the bucket index using the following formula:

```
index = (n-1) & hash
```

Where:

- `n` = current capacity of HashMap.
- `hash` = spread hash value.
- `&` = bitwise AND operator.

HashMap first calculates the spread hash:

java

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 :
        (h = key.hashCode()) ^ (h >>> 16);
}
```

Example:

java

```java
int capacity = 16;
int hash = 10;

int index = (capacity - 1) & hash;

System.out.println(index);
```

Output:

text

```text
10
```

Explanation:

text

```text
Capacity = 16

n - 1 = 15

15 in binary = 1111
10 in binary = 1010

1111
1010
----
1010 = 10
```

Why does HashMap use bitwise AND?

It is efficient and works correctly because HashMap capacities are powers of two.

## 3\. How does HashMap handle collisions?

Answer:

A collision occurs when two different keys generate the same bucket index.

Example:

java

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(17, "Python");
```

Assuming the capacity is 16 and the spread hashes are 1 and 17:

text

```text
Index of 1  = 15 & 1  = 1
Index of 17 = 15 & 17 = 1
```

Both keys are stored in bucket 1.

HashMap handles collisions using:

1. LinkedList
2. Red-Black Tree

Internal representation:

Bucket 1

1

Java

17

Python

null

Collision nodes are connected through the next reference.

If the bucket becomes sufficiently crowded and capacity conditions are met, HashMap converts the linked list into a Red-Black Tree.

## 4\. Why does HashMap use Red-Black Tree?

Answer:

HashMap uses a Red-Black Tree to improve searching performance when many keys are stored in the same bucket.

Before treeification:

- Collision nodes are stored in a linked list.
- Searching may take O(n) time.

After treeification:

- Nodes are organized as a balanced Red-Black Tree.
- Searching generally takes O(log n) time.

Important constants:

java

```java
TREEIFY_THRESHOLD = 8;
UNTREEIFY_THRESHOLD = 6;
MIN_TREEIFY_CAPACITY = 64;
```

Important conditions:

- When a bucket reaches the treeification threshold, HashMap may attempt treeification.
- If the table capacity is less than 64, HashMap resizes instead of treeifying.
- During resizing, a tree bin can be converted back into a linked list when its node count becomes sufficiently small.

Interview one-line answer: Red-Black Trees improve collision-heavy bucket operations from linear searching to logarithmic searching under normal tree-bin conditions.

## 5\. What happens when two keys have the same hashCode but are not equal?

Answer:

If two keys have the same hash code but are not equal, HashMap stores both keys in the same bucket as separate entries.

HashMap uses:

- `hashCode()` to identify the bucket.
- `equals()` to check whether keys are logically equal.

Example:

java

```java
import java.util.*;

class Employee {
    int id;

    Employee(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return 10;
    }

    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;

        if (!(obj instanceof Employee)) return false;

        Employee e = (Employee) obj;
        return this.id == e.id;
    }
}

public class Main {
    public static void main(String[] args) {

        HashMap<Employee, String> map =
                new HashMap<>();

        Employee e1 = new Employee(1);
        Employee e2 = new Employee(2);

        map.put(e1, "Java");
        map.put(e2, "Python");

        System.out.println(map.size());
    }
}
```

Output:

text

```text
2
```

Both objects have the same hash code, but their IDs differ, so they are not equal.

Interview one-line answer: Same hash code does not mean same key. HashMap uses `equals()` to distinguish keys within a bucket.

## 6\. How does HashMap resize internally?

Answer:

HashMap resizes when the number of entries exceeds its threshold.

Formula:

```
Threshold = Capacity * LoadFactor
```

Default values:

- Initial capacity = 16.
- Load factor = 0.75.
- Threshold = 16 × 0.75 = 12.

When the number of entries exceeds 12, HashMap generally increases its capacity to 32.

Example:

java

```java
HashMap<Integer, String> map = new HashMap<>();

for (int i = 1; i <= 13; i++) {
    map.put(i, "Value" + i);
}
```

Internal resizing:

text

```text
Before resize:

Capacity = 16
Threshold = 12

After 13th distinct insertion:

Capacity = 32
Threshold = 24
```

How resizing works:

1. Creates a larger bucket array.
2. Redistributes existing entries into the new array.
3. Updates the threshold.

Modern HashMap implementations optimize redistribution using the old capacity bit, rather than recalculating every hash from scratch.

## 7\. Why should we override both equals() and hashCode()?

Answer:

When we use custom objects as HashMap keys, we should correctly override both `equals()` and `hashCode()`.

The Java contract states:

- If two objects are equal according to `equals()`, they must have the same hash code.
- If two objects have the same hash code, they do not necessarily need to be equal.

Example:

java

```java
import java.util.*;

class Student {
    int id;

    Student(int id) {
        this.id = id;
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }

    @Override
    public boolean equals(Object obj) {

        if (this == obj) return true;

        if (!(obj instanceof Student)) return false;

        Student s = (Student) obj;

        return this.id == s.id;
    }
}

public class Main {
    public static void main(String[] args) {

        HashMap<Student, String> map =
                new HashMap<>();

        Student s1 = new Student(101);
        Student s2 = new Student(101);

        map.put(s1, "Java");

        System.out.println(map.get(s2));
    }
}
```

Output:

text

```text
Java
```

Although `s1` and `s2` are different objects, they are logically equal because their IDs are the same.

Interview one-line answer: Overriding both methods ensures that logically equal objects are stored and retrieved correctly as HashMap keys.

## 8\. Is HashMap thread-safe? How can we make it thread-safe?

Answer:

No, HashMap is not thread-safe.

When multiple threads access and modify a HashMap simultaneously, external synchronization may be required to prevent data races and inconsistent operations.

There are three common approaches:

Approach 1: Collections.synchronizedMap()

java

```java
Map<Integer, String> map =
    Collections.synchronizedMap(new HashMap<>());

map.put(1, "Java");
map.put(2, "Python");
```

Approach 2: ConcurrentHashMap

java

```java
ConcurrentHashMap<Integer, String> map =
    new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");
```

Approach 3: Hashtable

java

```java
Hashtable<Integer, String> map =
    new Hashtable<>();

map.put(1, "Java");
map.put(2, "Python");
```

Comparison:

| Feature | HashMap | Hashtable | ConcurrentHashMap |
| --- | --- | --- | --- |
| Thread-safe | No | Yes | Yes |
| Null key | Yes | No | No |
| Null values | Yes | No | No |
| Synchronization | None by default | Synchronized methods | Fine-grained concurrency |
| Performance under concurrency | Requires external coordination | Often less scalable | Generally more scalable |

Interview recommendation: Prefer ConcurrentHashMap for most concurrent map use cases.

## 9. Bonus: HashMap internal working – Complete Mermaid diagram

This is the complete flow you can explain in a Java interview.

mermaid

```mermaid

flowchart TD
    A["Create HashMap"] --> B["put(key, value)"]
    B --> C["Call hashCode()"]
    C --> D["Calculate spread hash"]
    D --> E["Calculate bucket index"]
    E --> F{"Bucket empty?"}
    F -->|Yes| G["Create Node"]
    F -->|No| H["Compare hash and equals()"]
    H --> I{"Same key?"}
    I -->|Yes| J["Update existing value"]
    I -->|No| K["Handle collision"]
    K --> L["LinkedList or Tree"]
    L --> M["Insert new Node"]
    G --> N["Check resize threshold"]
    J --> N
    M --> N
    N --> O{"Size > threshold?"}
    O -->|Yes| P["Resize and redistribute"]
    O -->|No| Q["Operation complete"]
    P --> Q
```

## 10\. Quick interview revision

| Question | Answer |
| --- | --- |
| Default capacity? | 16 |
| Default load factor? | 0.75 |
| Default threshold? | 12 |
| Bucket index formula? | `(n - 1) & hash` |
| Collision handling? | LinkedList / Red-Black Tree |
| Treeify threshold? | 8 |
| Minimum treeify capacity? | 64 |
| Resize capacity? | Doubles |
| Null keys allowed? | Yes, one |
| Null values allowed? | Yes, multiple |
| Thread-safe? | No |
| Key comparison? | `hashCode()` and `equals()` |

Important interview tip: Be prepared to explain these three topics with code and diagrams:

1. `put()` and `get()` internal working.
2. Collision handling and Red-Black Tree conversion.
3. `hashCode()` and `equals()` contract.

These are the core concepts behind Java HashMap internals.

---
# ConcurrentHashMap Internals in Java (With Mermaid Diagrams)

`ConcurrentHashMap` is a thread-safe Map implementation available in the `java.util.concurrent` package.

It allows multiple threads to read and update map entries concurrently without locking the entire map for every operation.

It is commonly used in multithreaded applications, banking systems, caching, and backend applications.

## 1. Internal structure of ConcurrentHashMap

In Java 8 and later, ConcurrentHashMap internally uses:

1. Array of buckets (Node array).
2. LinkedList for collision handling.
3. Red-Black Tree for heavily collided buckets.
4. CAS (Compare-And-Swap) operations.
5. `synchronized` blocks for coordinating certain bucket updates.
6. Volatile fields for memory visibility.

Internal Node structure (simplified):

java

```java
static class Node<K,V> {
    final int hash;
    final K key;
    volatile V val;
    volatile Node<K,V> next;
}
```

Java 8 ConcurrentHashMap Internals: How CAS Killed Segment Locks | by Gaddam.Naveen | Medium

[medium.com](<https://medium.com/%40gaddamnaveen192/java-8-concurrenthashmap-internals-how-cas-killed-segment-locks-652227349d25?utm_source=chatgpt.com>)

Unlike older Java 7 implementations, Java 8 and later do not use the fixed Segment-based locking architecture.

## 2. How ConcurrentHashMap works internally – put() method

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");
```

### Internal working

1. Calculate the hash code of the key.
2. Apply hash spreading.
3. Calculate the bucket index.
4. Check whether the bucket is empty.
5. If empty, try inserting using CAS.
6. If occupied, synchronize on the bucket's first node when needed.
7. Check whether the key already exists.
8. If the key exists, update its value.
9. Otherwise, add a new node.
10. If collisions increase, convert the linked list into a Red-Black Tree when conditions are met.

### Mermaid diagram – put() operation

mermaid

```mermaid

flowchart TD
    A["map.put(key, value)"] --> B["Calculate hash"]
    B --> C["Calculate bucket index"]
    C --> D{"Bucket empty?"}
    D -->|Yes| E["Try insertion using CAS"]
    E --> F{"CAS successful?"}
    F -->|Yes| G["Insert Node"]
    F -->|No| H["Retry operation"]
    D -->|No| I["Synchronize on bucket head when needed"]
    I --> J["Compare hash and key"]
    J --> K{"Key already exists?"}
    K -->|Yes| L["Update value"]
    K -->|No| M["Insert new Node"]
    M --> N{"Treeification required?"}
    N -->|Yes| O["Convert to Red-Black Tree if capacity permits"]
    N -->|No| P["Keep LinkedList"]
    G --> Q["Update count"]
    L --> Q
    O --> Q
    P --> Q
    Q --> R["End"]
    H --> C
```

## 3. What is CAS in ConcurrentHashMap?

CAS stands for Compare-And-Swap.

It is a lock-free atomic operation used to update a variable safely.

It checks whether the current value is equal to the expected value.

- If equal, it updates the value.
- If not equal, the update fails.

### Example concept

Suppose a bucket is empty.

Initially:

text

```text
Bucket = null
```

Thread 1 wants to insert Java.

Thread 2 wants to insert Python.

Both threads try to insert simultaneously.

mermaid

```mermaid

sequenceDiagram
    participant T1 as Thread 1
    participant T2 as Thread 2
    participant B as Bucket

    T1->>B: CAS(null, Java Node)
    T2->>B: CAS(null, Python Node)
    B-->>T1: Success
    B-->>T2: Failure
    T2->>B: Retry insertion
    B-->>T2: Bucket occupied
    T2->>B: Coordinate update using synchronization
    B-->>T2: Insert Python Node
```

Important: CAS does not lock the bucket. It atomically changes the bucket reference only if the expected value matches.

## 4. How ConcurrentHashMap handles collisions

ConcurrentHashMap handles collisions similarly to Java 8 HashMap.

It uses:

- LinkedList
- Red-Black Tree

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(17, "Python");
map.put(33, "Spring");
```

Assuming the initial capacity is 16 and the spread hashes are 1, 17, and 33, all three entries map to bucket 1.

Bucket 1

1

Java

17

Python

33

Spring

Colliding entries are stored in the same bucket.

Important constants in Java 8+ implementations:

java

```java
TREEIFY_THRESHOLD = 8;
UNTREEIFY_THRESHOLD = 6;
MIN_TREEIFY_CAPACITY = 64;
```

As with HashMap, treeification depends on insertion and capacity conditions.

## 5. How ConcurrentHashMap retrieves elements – get()

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.get(1));
```

Internal working:

1. Calculate hash.
2. Calculate bucket index.
3. Access the corresponding bucket.
4. Compare hash and key.
5. If found, return the value.
6. Otherwise, search the linked list or tree.
7. If not found, return null.

### Mermaid diagram – get() operation

mermaid

```mermaid

flowchart TD
    A["map.get(key)"] --> B["Calculate hash"]
    B --> C["Calculate bucket index"]
    C --> D["Read bucket"]
    D --> E{"Bucket empty?"}
    E -->|Yes| F["Return null"]
    E -->|No| G["Compare hash and key"]
    G --> H{"Key found?"}
    H -->|Yes| I["Return value"]
    H -->|No| J["Search LinkedList or Tree"]
    J --> K{"Key found?"}
    K -->|Yes| I
    K -->|No| F
```

Interview point: ConcurrentHashMap's get() operation generally does not require locking. It uses volatile reads and appropriate memory visibility mechanisms.

## 6. How ConcurrentHashMap resizes internally

ConcurrentHashMap increases its capacity when the number of elements exceeds its resize threshold.

Unlike a simple single-threaded HashMap resize, ConcurrentHashMap supports multiple threads participating in the transfer of entries to a new table.

It uses an internal mechanism called ForwardingNode to coordinate this transfer.

### Mermaid diagram – Resize operation

mermaid

```mermaid

flowchart TD
    A["Insert new entry"] --> B["Check table size"]
    B --> C{"Resize needed?"}
    C -->|No| D["Continue"]
    C -->|Yes| E["Initialize next table"]
    E --> F["Transfer old buckets"]
    F --> G["Use ForwardingNode"]
    G --> H["Other threads may help transfer"]
    H --> I["Transfer completed"]
    I --> J["Switch to new table"]
    D --> K["End"]
    J --> K
```

What is ForwardingNode?

It is a special internal node that indicates a bucket has been transferred to the new table.

When another thread encounters it, it can recognize that resizing is in progress and help with the transfer.

## 7. How ConcurrentHashMap achieves thread safety

ConcurrentHashMap uses multiple techniques:

| Mechanism | Purpose |
| --- | --- |
| CAS | Atomically inserts nodes into empty buckets |
| `synchronized` | Coordinates updates to occupied buckets |
| `volatile` | Ensures visibility of shared data |
| ForwardingNode | Coordinates concurrent resizing |
| Fine-grained synchronization | Avoids locking the entire map for every update |

Important interview point:

ConcurrentHashMap does not lock the entire map for every operation. Different buckets can generally be updated concurrently.

## 8. HashMap vs ConcurrentHashMap

This is one of the most frequently asked Java interview questions.

| Feature | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Thread safety | Not thread-safe | Thread-safe |
| Package | `java.util` | `java.util.concurrent` |
| Null key | Allows one | Not allowed |
| Null values | Allowed | Not allowed |
| Internal structure | Array, LinkedList, Tree | Array, LinkedList, Tree |
| CAS | Not used for normal operations | Used |
| Synchronization | No built-in synchronization | Fine-grained coordination |
| Iterator | Fail-fast | Weakly consistent |
| Concurrent reads | No built-in concurrency guarantees | Supported |
| Concurrent writes | Requires external coordination | Supported |

## 9. ConcurrentHashMap vs Hashtable

| Feature | ConcurrentHashMap | Hashtable |
| --- | --- | --- |
| Thread-safe | Yes | Yes |
| Synchronization | Fine-grained | Synchronized methods |
| Null key | Not allowed | Not allowed |
| Null values | Not allowed | Not allowed |
| Performance under concurrency | Generally better | Often less scalable |
| Iterator | Weakly consistent | Enumerations are not fail-fast; iterators are fail-fast |

Interview answer: ConcurrentHashMap generally provides better concurrency because it does not synchronize every operation on the entire map.

## 10. Important ConcurrentHashMap methods

| Method | Description |
| --- | --- |
| `put(K key, V value)` | Inserts or updates an entry |
| `get(Object key)` | Retrieves a value |
| `remove(Object key)` | Removes an entry |
| `putIfAbsent(K key, V value)` | Inserts only if the key is absent |
| `replace(K key, V value)` | Replaces an existing value |
| `containsKey(Object key)` | Checks whether a key exists |
| `containsValue(Object value)` | Checks whether a value exists |
| `compute(K key, BiFunction)` | Computes a value for a key |
| `computeIfAbsent(K key, Function)` | Computes a value only when absent |
| `computeIfPresent(K key, BiFunction)` | Computes a value only when present |
| `merge(K key, V value, BiFunction)` | Combines an existing value with a supplied value |
| `forEach(BiConsumer)` | Performs an action for each entry |

### Example using putIfAbsent()

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");

map.putIfAbsent(1, "Python");
map.putIfAbsent(2, "Spring");

System.out.println(map);
```

Output:

text

```text
{1=Java, 2=Spring}
```

### Example using computeIfAbsent()

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");

map.computeIfAbsent(2, key -> "Python");

System.out.println(map);
```

Output:

text

```text
{1=Java, 2=Python}
```

## 11. Complete ConcurrentHashMap internal architecture

mermaid

```mermaid

flowchart TD
    A["ConcurrentHashMap"] --> B["Node Array / Table"]
    B --> C["Hash Function"]
    C --> D["Bucket Index"]
    D --> E{"Bucket State"}
    E -->|Empty| F["CAS Insertion"]
    E -->|Occupied| G["Bucket Synchronization"]
    G --> H["LinkedList"]
    G --> I["Red-Black Tree"]
    F --> J["Stored Key-Value Pair"]
    H --> J
    I --> J
    J --> K["Concurrent get / put / remove"]
    K --> L{"Resize required?"}
    L -->|Yes| M["Transfer to New Table"]
    M --> N["ForwardingNode"]
    N --> O["Other Threads Can Help"]
    L -->|No| P["Continue"]
    O --> P
```

## 12. Important ConcurrentHashMap interview questions and answers

Q1. Is ConcurrentHashMap thread-safe?

Yes. It supports concurrent access and modification through CAS, volatile operations, and fine-grained synchronization.

Q2. Can ConcurrentHashMap store null keys?

No. It does not allow null keys.

Q3. Can ConcurrentHashMap store null values?

No. It does not allow null values.

Q4. Does ConcurrentHashMap use Segment locking?

Not in Java 8 and later. It uses bucket-level coordination, CAS, and other concurrency mechanisms.

Q5. Is get() synchronized?

No. The normal get() operation does not acquire a lock.

Q6. What is CAS?

Compare-And-Swap is an atomic operation that updates a value only if its current value matches the expected value.

Q7. What is ForwardingNode?

A special internal node used during resizing to indicate that a bucket has been transferred to a new table.

Q8. Does ConcurrentHashMap allow duplicate keys?

No. Keys must be unique. Adding an existing key updates its value.

Q9. What is a weakly consistent iterator?

An iterator that can tolerate concurrent modifications and does not throw `ConcurrentModificationException` because of those modifications. It may reflect some changes made during iteration.

Q10. Can multiple threads update different buckets simultaneously?

Yes. Fine-grained synchronization allows updates to different buckets to proceed concurrently in normal circumstances.

## 13. HashMap vs ConcurrentHashMap – Internal architecture comparison

HashMap

How HashMap Works Internally?. Principle of Hashing | by Ramjeet Mahto | Medium

No built-in thread safety. No CAS for normal operations.

ConcurrentHashMap

Concurrency-Safe Does Not Mean Logic-Safe | by Ankit Kumar Srivastava | Jan, 2026 | Medium

CAS, volatile operations and fine-grained synchronization.

## 14. Most important points to remember for interviews

| Topic | HashMap | ConcurrentHashMap |
| --- | --- | --- |
| Default initial capacity | 16 | 16 |
| Default load factor | 0.75 | 0.75 |
| Collision handling | LinkedList / Tree | LinkedList / Tree |
| Treeify threshold | 8 | 8 |
| Minimum treeify capacity | 64 | 64 |
| Thread safety | No | Yes |
| Null keys | One allowed | Not allowed |
| Null values | Allowed | Not allowed |
| Internal CAS | No | Yes |
| Whole-map locking | No | No |

These are Java 8+ implementation details; internal implementation is not part of the general Map interface contract.

Most important interview answerHow does ConcurrentHashMap work internally?

ConcurrentHashMap internally uses an array of buckets. It calculates the hash of a key to identify the bucket. If the bucket is empty, it uses CAS to insert a new node. If the bucket is occupied, it uses synchronization on the bucket's first node to coordinate updates. Collisions are handled using linked lists or Red-Black Trees. It uses volatile operations for visibility and supports concurrent resizing using ForwardingNodes. Unlike HashMap, it is designed to support multiple threads accessing and modifying the map safely.

Next important topic to study: `ConcurrentHashMap vs synchronizedMap vs Hashtable`, especially their internal locking mechanisms and performance differences.

---
# ConcurrentHashMap vs synchronizedMap vs Hashtable in Java

This is a very important Java multithreading interview topic. All three provide thread-safe Map operations, but their internal synchronization mechanisms are different.

## 1. Basic introduction

### A. HashMap

- Not thread-safe.
- Multiple threads can access it, but concurrent modifications require external synchronization.
- Allows one null key and multiple null values.

java

```java
Map<Integer, String> map = new HashMap<>();
```

### B. synchronizedMap()

- A thread-safe wrapper around an existing Map.
- Uses synchronization to protect Map operations.
- Locks the wrapper for synchronized operations.

java

```java
Map<Integer, String> map =
    Collections.synchronizedMap(new HashMap<>());
```

### C. Hashtable

- Legacy thread-safe Map implementation.
- Its methods are synchronized.
- Uses synchronization on the Hashtable instance.
- Does not allow null keys or null values.

java

```java
Map<Integer, String> map = new Hashtable<>();
```

### D. ConcurrentHashMap

- Designed for high-concurrency applications.
- Uses CAS and fine-grained synchronization.
- Does not lock the entire map for every update.
- Does not allow null keys or values.

java

```java
Map<Integer, String> map =
    new ConcurrentHashMap<>();
```

## 2. Internal architecture comparison

1. synchronizedMap()

Thread 1

Thread 2

Single wrapper lock

Only one thread at a time can execute synchronized wrapper operations

Underlying HashMap

2. Hashtable

Multiple Threads

Hashtable instance lock

Synchronized methods coordinate access to the same Hashtable

Hashtable internal table

3. ConcurrentHashMap

Multiple Threads

CAS

Lock A

Lock B

ConcurrentHashMap buckets

Independent bucket updates can proceed concurrently

## 3. Mermaid diagram – synchronizedMap internal working

mermaid

```mermaid

flowchart TD
    A["Multiple Threads"] --> B["synchronizedMap wrapper"]
    B --> C{"Wrapper lock available?"}
    C -->|No| D["Wait for lock"]
    D --> C
    C -->|Yes| E["Acquire wrapper lock"]
    E --> F["Execute Map operation"]
    F --> G["Release wrapper lock"]
    G --> H["Next thread gets lock"]
```

Explanation: The wrapper synchronizes individual Map operations using its common mutex. A compound operation involving multiple calls must be synchronized externally.

## 4. Mermaid diagram – Hashtable internal working

mermaid

```mermaid

flowchart TD
    A["Multiple Threads"] --> B["Hashtable"]
    B --> C["Synchronized method"]
    C --> D{"Instance lock available?"}
    D -->|No| E["Wait"]
    E --> D
    D -->|Yes| F["Acquire instance lock"]
    F --> G["Perform get / put / remove"]
    G --> H["Release lock"]
```

Explanation: Hashtable synchronizes its methods using the Hashtable instance monitor. This can limit concurrency between operations on the same instance.

## 5. Mermaid diagram – ConcurrentHashMap internal working

mermaid

```mermaid

flowchart TD
    A["Multiple Threads"] --> B["ConcurrentHashMap"]
    B --> C["Calculate Hash and Bucket"]
    C --> D{"Bucket state?"}
    D -->|Empty| E["CAS insertion"]
    D -->|Occupied| F["Synchronize on bucket head"]
    E --> G["Insert Node"]
    F --> H["Update LinkedList or Tree"]
    G --> I["Update count"]
    H --> I
    I --> J["Operation completed"]
```

Explanation: ConcurrentHashMap allows different threads to work on different buckets concurrently, using CAS for empty buckets and fine-grained synchronization for occupied buckets.

## 6. Complete comparison table

| Feature | HashMap | synchronizedMap | Hashtable | ConcurrentHashMap |
| --- | --- | --- | --- | --- |
| Thread-safe | No | Yes | Yes | Yes |
| Synchronization | None | Wrapper mutex | Instance monitor | Fine-grained |
| Null key | Yes | Depends on backing Map | No | No |
| Null values | Yes | Depends on backing Map | No | No |
| Concurrent reads | No built-in guarantee | Serialized through wrapper | Serialized through instance | Supported |
| Concurrent writes | No built-in guarantee | Serialized through wrapper | Serialized through instance | Supported |
| Iterator | Fail-fast | Backing iterator; external locking needed | Fail-fast iterator | Weakly consistent |
| Performance under concurrency | Requires external coordination | Limited by common lock | Limited by common lock | Generally better |
| Package | `java.util` | `java.util` | `java.util` | `java.util.concurrent` |

## 7. Complete Java example

Let's see how to create all three thread-safe Maps.

java

```java

import java.util.*;
import java.util.concurrent.*;

public class MapExample {

    public static void main(String[] args) {

        // 1. HashMap
        Map<Integer, String> map1 =
                new HashMap<>();

        map1.put(1, "Java");

        // 2. SynchronizedMap
        Map<Integer, String> map2 =
                Collections.synchronizedMap(
                        new HashMap<>()
                );

        map2.put(1, "Java");

        // 3. Hashtable
        Map<Integer, String> map3 =
                new Hashtable<>();

        map3.put(1, "Java");

        // 4. ConcurrentHashMap
        Map<Integer, String> map4 =
                new ConcurrentHashMap<>();

        map4.put(1, "Java");

        System.out.println(map1);
        System.out.println(map2);
        System.out.println(map3);
        System.out.println(map4);
    }
}
```

Output:

text

```text
{1=Java}
{1=Java}
{1=Java}
{1=Java}
```

## 8. Important interview questions and answers

### Q1. Why is ConcurrentHashMap faster than Hashtable?

ConcurrentHashMap supports concurrent operations using fine-grained synchronization and CAS. Hashtable synchronizes its methods on the entire instance, which can create more thread contention.

### Q2. Why is synchronizedMap better than Hashtable?

`Collections.synchronizedMap()` can wrap different Map implementations, such as HashMap or TreeMap. It provides a synchronized wrapper rather than requiring the legacy Hashtable class.

### Q3. Can synchronizedMap allow null keys?

It depends on the underlying Map.

java

```java
Map<Integer, String> map =
    Collections.synchronizedMap(new HashMap<>());

map.put(null, "Java"); // Allowed
```

But:

java

```java
Map<Integer, String> map =
    Collections.synchronizedMap(new Hashtable<>());

map.put(null, "Java"); // NullPointerException
```

### Q4. Is ConcurrentHashMap completely lock-free?

No. It uses CAS for certain operations, but it also uses synchronized blocks for updates to occupied buckets and other coordination mechanisms.

### Q5. Can two threads read and write ConcurrentHashMap simultaneously?

Yes. ConcurrentHashMap supports concurrent reads and updates. Its design allows operations to overlap safely, although particular operations can still contend on the same bucket.

### Q6. Is synchronizedMap iterator thread-safe?

The wrapper makes individual Map methods synchronized, but iteration requires external synchronization.

Correct example:

java

```java
Map<Integer, String> map =
    Collections.synchronizedMap(new HashMap<>());

map.put(1, "Java");
map.put(2, "Python");

synchronized (map) {
    for (Map.Entry<Integer, String> entry
            : map.entrySet()) {

        System.out.println(
            entry.getKey() + " " + entry.getValue()
        );
    }
}
```

### Q7. Does ConcurrentHashMap iterator require synchronization?

No. Its iterators are weakly consistent and designed to tolerate concurrent modifications.

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");

for (Map.Entry<Integer, String> entry
        : map.entrySet()) {

    System.out.println(entry);
}
```

### Q8. Which Map should we use in real-time applications?

- `HashMap`: Single-threaded use or externally coordinated access.
- `synchronizedMap`: Simple thread-safe wrapper when a common lock is acceptable.
- `Hashtable`: Mostly legacy applications.
- `ConcurrentHashMap`: High-concurrency applications.

## 9. Test your interview knowledge

Try answering these five questions.

Java concurrency quiz

0/5 answered

1. Which Map uses CAS and fine-grained synchronization?

HashMap

Hashtable

ConcurrentHashMap

TreeMap

2. Can ConcurrentHashMap store null values?

Yes

No

Only one

Only with synchronization

3. Which Map synchronizes methods using the instance monitor?

HashMap

Hashtable

ConcurrentHashMap

TreeMap

4. Does synchronizedMap require external synchronization during iteration?

Yes

No

Only for HashMap

Never

5. Which is generally preferred for high-concurrency Map operations?

HashMap

Hashtable

ConcurrentHashMap

LinkedHashMap

Submit answers

My recommended next topic: Java `ExecutorService`, ThreadPoolExecutor, Callable, Future, CompletableFuture and thread pools. These build directly on the concurrent collection concepts and are particularly useful for Java backend interviews.
