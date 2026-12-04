# Complete Java Interview Preparation Notes – Revision22

I've reviewed your GitHub document: [Revision22.md – Technologies Notes](<https://github.com/firozkhan18/technologies-notes/blob/main/conceptsI/Revision22.md?utm_source=chatgpt.com>).

The document contains approximately 2,758 lines and covers Java concepts, internal implementations, and interview questions.

I'll structure the preparation notes in an interview-friendly format:

- Concept: What it means and why it is used.
- Internal working: How Java handles it internally.
- Code examples: Practical examples with expected output.
- Interview questions: Frequently asked questions with answers.
- Important differences: Comparison tables for similar concepts.
- Tricky questions: Common interviewer follow-ups and mistakes.

## 1. Java HashMap – Internal Working

### 1.1 What is HashMap?

`HashMap` is a class in `java.util` that stores data in key-value pairs.

java

```java
HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Spring");
map.put(3, "Hibernate");

System.out.println(map.get(1));
```

Output:

text

```text
Java
```

Important characteristics:

- Stores data in key-value pairs.
- Allows one null key.
- Allows multiple null values.
- Does not maintain insertion order.
- Is not thread-safe.
- Uses hashing to provide efficient lookup.

### 1.2 Internal architecture

HashMap internally uses:

1. Array of buckets.
2. Hash function.
3. LinkedList for collision handling.
4. Red-Black Tree for heavily populated buckets.

Each node contains:

java

```java
static class Node<K, V> {
    final int hash;
    final K key;
    V value;
    Node<K, V> next;
}
```

### 1.3 How does put() work internally?

When we execute:

java

```java
map.put("Java", 100);
```

Java performs the following operations:

1. Calls `hashCode()` on the key.
2. Calculates the spread hash.
3. Calculates the bucket index.
4. Checks whether the bucket is empty.
5. If empty, inserts a new node.
6. If occupied, checks for collisions.
7. If the key already exists, updates its value.
8. Otherwise, inserts a new node into the bucket.
9. Checks whether resizing is required.

### 1.4 Hash calculation

Java 8 HashMap uses the following hash-spreading logic:

java

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 :
           (h = key.hashCode()) ^ (h >>> 16);
}
```

Why does Java use `h ^ (h >>> 16)`?

It mixes higher-order bits with lower-order bits to improve hash distribution and reduce collisions.

### 1.5 Bucket index calculation

Formula:

$$
index = (n-1) \ \& \ hash
$$

Where:

- `n` = capacity of HashMap.
- `hash` = spread hash.
- `&` = bitwise AND operator.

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

### 1.6 Collision handling

A collision happens when two different keys map to the same bucket.

Example:

java

```java
map.put(1, "Java");
map.put(17, "Python");
map.put(33, "Spring");
```

Assuming capacity is 16, all three keys map to bucket 1.

HashMap stores them in the same bucket using a linked structure or, when appropriate, a Red-Black Tree.

### 1.7 When does LinkedList convert into Red-Black Tree?

Important Java 8 constants:

| Constant | Value |
| --- | --- |
| Default capacity | 16 |
| Default load factor | 0.75 |
| Treeify threshold | 8 |
| Untreeify threshold | 6 |
| Minimum treeify capacity | 64 |

Important interview explanation:

- When a bucket becomes heavily populated, HashMap may attempt treeification.
- Treeification is generally considered around the 8-node threshold.
- If the table capacity is below 64, HashMap resizes instead of treeifying.
- Red-Black Tree improves lookup performance in heavily collided buckets.

### 1.8 How does get() work internally?

When we execute:

java

```java
map.get(17);
```

HashMap:

1. Calculates the hash.
2. Calculates the bucket index.
3. Accesses the bucket.
4. Compares the hash and key.
5. Uses `equals()` to identify the correct key.
6. Searches the linked list or tree if necessary.
7. Returns the corresponding value.
8. Returns `null` if no matching key exists.

Most important interview point:

- `hashCode()` helps locate the bucket.
- `equals()` identifies whether the keys are equal.

### 1.9 How does HashMap resize?

Default capacity = 16.

Default load factor = 0.75.

Resize threshold:

$$
16 \times 0.75 = 12
$$

When the number of entries exceeds the threshold, HashMap generally doubles its capacity.

text

```text
Old capacity = 16
New capacity = 32
```

In modern Java, the table is allocated lazily, usually on the first insertion.

### 1.10 HashMap time complexity

| Operation | Average | General worst case |
| --- | --- | --- |
| put() | O(1) | O(n) |
| get() | O(1) | O(n) |
| remove() | O(1) | O(n) |
| containsKey() | O(1) | O(n) |

Tree bins typically provide O(log n) operations under suitable key-comparison conditions.

### 1.11 Frequently asked HashMap interview questions

Q1. Can HashMap contain duplicate keys?

No. If an existing key is inserted again, its value is replaced.

Q2. Can two different keys have the same hashCode?

Yes. This is called a hash collision. Both keys can exist if `equals()` returns false.

Q3. What happens if we override equals() but not hashCode()?

Logically equal objects may produce different hash codes and end up in different buckets. HashMap may fail to retrieve an entry using another logically equal object.

Q4. Why is HashMap not thread-safe?

It does not provide synchronization for concurrent modifications. Multiple threads modifying it concurrently can cause race conditions and unpredictable results.

Q5. How can we make HashMap thread-safe?

- `Collections.synchronizedMap()`
- `ConcurrentHashMap`
- External synchronization.

Q6. Why is ConcurrentHashMap preferred?

It supports concurrent access using mechanisms such as CAS, synchronization at bucket level, and volatile fields rather than locking the entire map for every operation.

## 2. ConcurrentHashMap – Internal Working

### 2.1 What is ConcurrentHashMap?

`ConcurrentHashMap` is a thread-safe Map implementation from:

java

```java
java.util.concurrent
```

It is designed for applications where multiple threads read and modify map entries concurrently.

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Spring");

System.out.println(map.get(1));
```

Output:

text

```text
Java
```

### 2.2 Internal architecture

Java 8 and later ConcurrentHashMap uses:

- Array of buckets.
- LinkedList for collision handling.
- Red-Black Tree for heavily collided buckets.
- CAS (Compare-And-Swap).
- `synchronized` blocks for certain bucket updates.
- Volatile fields for visibility between threads.

Important: Java 7 used Segment-based locking. Java 8 removed this fixed Segment architecture.

### 2.3 How does put() work?

When a thread executes:

java

```java
map.put(1, "Java");
```

The internal steps are:

1. Calculate the key hash.
2. Calculate the bucket index.
3. Check whether the bucket is empty.
4. If empty, attempt insertion using CAS.
5. If occupied, coordinate the update using synchronization when required.
6. Check whether the key already exists.
7. Update the value or insert a new node.
8. Update the map's count.

### 2.4 What is CAS?

CAS stands for Compare-And-Swap.

It is an atomic operation used in concurrent programming.

It performs three logical steps:

1. Reads the current value.
2. Compares it with an expected value.
3. Updates the value only if they match.

Example concept:

text

```text
Initial bucket = null

Thread 1 wants to insert Java.
Thread 2 wants to insert Python.

Thread 1: CAS(null, Java)   → Success
Thread 2: CAS(null, Python) → Failure

Thread 2 retries and coordinates insertion.
```

Interview answer: CAS allows atomic updates without acquiring a traditional lock for that particular operation.

### 2.5 HashMap vs ConcurrentHashMap vs Hashtable

| Feature | HashMap | Hashtable | ConcurrentHashMap |
| --- | --- | --- | --- |
| Thread-safe | No | Yes | Yes |
| Null key | One | No | No |
| Null values | Multiple | No | No |
| Synchronization | None | Synchronized methods | Fine-grained coordination |
| Concurrent performance | Requires coordination | Often less scalable | Generally better |
| Package | java.util | java.util | java.util.concurrent |

### 2.6 Important ConcurrentHashMap interview questions

Q1. Does ConcurrentHashMap allow null keys?

No.

Q2. Does ConcurrentHashMap allow null values?

No.

Q3. Is ConcurrentHashMap completely lock-free?

No. It uses CAS for certain operations and synchronization for other updates.

Q4. Does ConcurrentHashMap use Segments in Java 8?

No. Java 8 and later use a bucket-based design.

Q5. Can multiple threads read ConcurrentHashMap simultaneously?

Yes. It supports concurrent reads and concurrent updates.

Q6. Is ConcurrentHashMap iteration fail-fast?

Its iterators are weakly consistent. They can reflect some concurrent modifications without throwing `ConcurrentModificationException`.

Q7. Why does ConcurrentHashMap prohibit null values?

One important reason is to avoid ambiguity between a missing mapping and a mapping whose value is null during concurrent retrieval.

## 3. HashMap vs ConcurrentHashMap – Practical Example

Consider a banking application where several threads update customer transaction information.

Using an ordinary HashMap without synchronization can cause concurrent modification problems.

Using ConcurrentHashMap provides thread-safe individual map operations.

java

```java
import java.util.concurrent.ConcurrentHashMap;

public class Main {
    public static void main(String[] args) {

        ConcurrentHashMap<Integer, String> customers =
                new ConcurrentHashMap<>();

        customers.put(101, "Rahul");
        customers.put(102, "Amit");

        customers.compute(101, (key, value) -> value + " Sharma");

        System.out.println(customers.get(101));
    }
}
```

Output:

text

```text
Rahul Sharma
```

Important interview distinction: Thread-safe individual operations do not automatically make a sequence of multiple operations atomic. Use methods such as `compute()`, `merge()`, or appropriate coordination when an entire compound operation must be atomic.

## 4. ConcurrentHashMap vs synchronizedMap vs Hashtable

This is an important multithreading interview topic.

### 4.1 synchronizedMap()

It is a synchronized wrapper around an existing Map.

java

```java
Map<Integer, String> map =
    Collections.synchronizedMap(new HashMap<>());
```

Characteristics:

- Provides thread-safe individual Map operations.
- Uses a common wrapper mutex.
- Allows null keys and values if the underlying Map allows them.
- Iteration requires external synchronization.

Example:

java

```java
synchronized (map) {
    for (Map.Entry<Integer, String> entry
            : map.entrySet()) {

        System.out.println(entry);
    }
}
```

### 4.2 Hashtable

Hashtable is a legacy thread-safe Map implementation.

java

```java
Map<Integer, String> map = new Hashtable<>();
```

Characteristics:

- Synchronized methods.
- Uses the Hashtable instance monitor.
- Does not allow null keys or values.
- Can have lower concurrency because operations contend on the same instance lock.

### 4.3 Internal synchronization comparison

| Implementation | Synchronization mechanism |
| --- | --- |
| HashMap | No built-in synchronization |
| synchronizedMap | Common wrapper mutex |
| Hashtable | Instance monitor |
| ConcurrentHashMap | CAS and fine-grained synchronization |

### 4.4 Which one should we use?

- HashMap: Single-threaded applications.
- synchronizedMap: Simple thread-safe wrapper.
- Hashtable: Mostly legacy applications.
- ConcurrentHashMap: Applications requiring high concurrency.

Interview question: Why is ConcurrentHashMap generally faster than Hashtable?

ConcurrentHashMap allows operations on different buckets to proceed concurrently. Hashtable synchronizes methods on the same instance, creating more contention.

## 5. Fail-Fast, Fail-Safe and Weakly Consistent Iterators

### 5.1 What is an Iterator?

An Iterator is used to traverse elements in a collection.

Example:

java

```java
List<String> list = new ArrayList<>();

list.add("Java");
list.add("Spring");
list.add("Hibernate");

Iterator<String> iterator = list.iterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

### 5.2 Fail-Fast Iterator

Definition: An iterator that may throw `ConcurrentModificationException` if it detects structural modification of a collection during iteration.

Example:

java

```java
List<String> list = new ArrayList<>();

list.add("Java");
list.add("Python");
list.add("Spring");

Iterator<String> iterator = list.iterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());

    list.add("React");
}
```

Possible output:

text

```text
Java
ConcurrentModificationException
```

### Internal working

ArrayList maintains an internal variable:

java

```java
modCount
```

It tracks structural modifications.

The iterator maintains:

java

```java
expectedModCount
```

During iteration, it compares these values.

Conceptually:

java

```java
if (modCount != expectedModCount) {
    throw new ConcurrentModificationException();
}
```

Important: Fail-fast is best-effort. It is not guaranteed to detect every concurrent modification and does not provide thread safety.

### 5.3 How to avoid ConcurrentModificationException?

Use the Iterator's own `remove()` method.

java

```java
List<String> list = new ArrayList<>();

list.add("Java");
list.add("Python");
list.add("Spring");

Iterator<String> iterator = list.iterator();

while (iterator.hasNext()) {

    String value = iterator.next();

    if (value.equals("Python")) {
        iterator.remove();
    }
}

System.out.println(list);
```

Output:

text

```text
[Java, Spring]
```

### 5.4 Fail-Safe Iterator

Fail-safe is an informal term, not an official Java iterator classification.

A common example is `CopyOnWriteArrayList`.

It uses snapshot-based iteration.

java

```java
CopyOnWriteArrayList<String> list =
        new CopyOnWriteArrayList<>();

list.add("Java");
list.add("Python");
list.add("Spring");

Iterator<String> iterator = list.iterator();

list.add("React");

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Output:

text

```text
Java
Python
Spring
```

Why is React not printed?

Because the iterator uses the array snapshot created when the iterator was initialized.

### 5.5 Weakly Consistent Iterator

Used by concurrent collections such as ConcurrentHashMap.

Characteristics:

- Does not throw `ConcurrentModificationException` merely because of concurrent modifications.
- Does not create a fixed snapshot.
- May reflect some changes made during iteration.
- Does not guarantee visibility of every concurrent change.

Example:

java

```java
ConcurrentHashMap<Integer, String> map =
        new ConcurrentHashMap<>();

map.put(1, "Java");
map.put(2, "Python");
map.put(3, "Spring");

Iterator<Integer> iterator =
        map.keySet().iterator();

while (iterator.hasNext()) {
    Integer key = iterator.next();

    System.out.println(key);

    map.put(4, "React");
}
```

The iterator may or may not observe the newly added entry.

### 5.6 Comparison

| Feature | Fail-Fast | Snapshot-based | Weakly Consistent |
| --- | --- | --- | --- |
| Concurrent modification | May throw CME | No CME due to modification | No CME due to modification |
| Snapshot | No | Yes | No |
| Sees new elements | Not guaranteed | No | May see some |
| Example | ArrayList | CopyOnWriteArrayList | ConcurrentHashMap |

### 5.7 Which collections use which iterators?

| Collection | Iterator behavior |
| --- | --- |
| ArrayList | Fail-fast |
| LinkedList | Fail-fast |
| HashMap | Fail-fast |
| HashSet | Fail-fast |
| TreeMap | Fail-fast |
| CopyOnWriteArrayList | Snapshot-based |
| CopyOnWriteArraySet | Snapshot-based |
| ConcurrentHashMap | Weakly consistent |
| ConcurrentSkipListMap | Weakly consistent |

### 5.8 Important interview questions

Q1. Which iterator does HashMap use?

Fail-fast.

Q2. Which iterator does ConcurrentHashMap use?

Weakly consistent.

Q3. What is modCount?

An internal counter used by collections to track structural modifications.

Q4. Is fail-fast thread-safe?

No.

Q5. Does CopyOnWriteArrayList allow modification during iteration?

Yes. Its iterator continues reading the original snapshot.

Q6. Does ConcurrentHashMap iterator provide a snapshot?

No. It is weakly consistent.

## 6. Snapshot in Java

### 6.1 What is a Snapshot?

A snapshot means capturing the state of a collection at a particular point in time.

Even if the original collection changes, the iterator continues reading the old snapshot.

Java uses this concept in `CopyOnWriteArrayList`.

### 6.2 Example

java

```java
CopyOnWriteArrayList<String> list =
        new CopyOnWriteArrayList<>();

list.add("Java");
list.add("Python");
list.add("Spring");

Iterator<String> iterator = list.iterator();

list.add("React");

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}

System.out.println("Original List: " + list);
```

Output:

text

```text
Java
Python
Spring

Original List: [Java, Python, Spring, React]
```

React is not printed by the iterator because it was added after iterator creation.

### 6.3 What is Copy-On-Write?

Whenever the collection is modified, Java creates a new underlying array instead of changing the existing array used by existing iterators.

| Operation | Internal behavior |
| --- | --- |
| Read | Reads existing array |
| Add | Creates a new array |
| Remove | Creates a new array |
| Existing iterator | Continues using old array |

### 6.4 Snapshot vs Weakly Consistent

| Feature | Snapshot | Weakly consistent |
| --- | --- | --- |
| Example | CopyOnWriteArrayList | ConcurrentHashMap |
| Fixed snapshot | Yes | No |
| Sees new elements | No | May see some |
| CME | No | No |
| Memory overhead | Higher during writes | No full snapshot |

### 6.5 When should we use CopyOnWriteArrayList?

Use it when:

- Read operations are frequent.
- Write operations are relatively rare.
- Iteration consistency is important.
- Snapshot-based iteration is acceptable.

Avoid it when frequent modifications are expected because copying the array on writes can be expensive.

# 7. Important Java Interview Questions – Final Revision

These are the questions I recommend preparing thoroughly from the document.

| No. | Interview question | Priority |
| --- | --- | --- |
| 1 | How does HashMap work internally? | Very high |
| 2 | How does HashMap calculate bucket index? | Very high |
| 3 | What is hash collision? | Very high |
| 4 | How does HashMap handle collisions? | Very high |
| 5 | Why does HashMap use Red-Black Tree? | High |
| 6 | Explain hashCode() and equals(). | Very high |
| 7 | How does HashMap resize? | Very high |
| 8 | Is HashMap thread-safe? | High |
| 9 | How does ConcurrentHashMap work internally? | Very high |
| 10 | What is CAS? | Very high |
| 11 | What is ForwardingNode? | High |
| 12 | HashMap vs ConcurrentHashMap? | Very high |
| 13 | ConcurrentHashMap vs Hashtable? | Very high |
| 14 | ConcurrentHashMap vs synchronizedMap? | Very high |
| 15 | What is fail-fast iteration? | High |
| 16 | What is fail-safe iteration? | High |
| 17 | What is weakly consistent iteration? | High |
| 18 | What is CopyOnWriteArrayList? | High |
| 19 | What is modCount? | High |
| 20 | What is snapshot-based iteration? | High |

# 8. Important corrections and additional interview points

A few distinctions are worth remembering beyond the source document:

1. Fail-safe is informal terminology. In an interview, explain snapshot-based iteration rather than claiming that Java officially defines a fail-safe iterator category.
2. HashMap treeification: The threshold constants are implementation details, not guarantees of the Map API.
3. ConcurrentHashMap: Thread safety of individual methods does not automatically make an entire multi-step business operation atomic.
4. HashMap null values: `get(key) == null` does not establish whether a key is absent. Use `containsKey(key)`.
5. HashMap keys: Avoid modifying fields involved in `equals()` and `hashCode()` after inserting an object as a key.
6. CopyOnWriteArrayList: Its iterator is a snapshot, not a live view of the latest collection.

# 9. Practical interview preparation checklist

Your preparation progress

# 0/12

[ ]Explain HashMap internal architecture without looking at notes

[ ]Write custom Employee class overriding equals() and hashCode()

[ ]Demonstrate a HashMap collision with custom keys

[ ]Explain HashMap resizing with capacity and load factor

[ ]Explain Red-Black Tree conversion

[ ]Explain ConcurrentHashMap CAS mechanism

[ ]Compare HashMap, Hashtable and ConcurrentHashMap

[ ]Write a ConcurrentHashMap computeIfAbsent() example

[ ]Demonstrate ConcurrentModificationException

[ ]Write CopyOnWriteArrayList snapshot iteration example

[ ]Explain weakly consistent iteration

[ ]Answer all 20 interview questions verbally

 Reset checklist

## 10. Source document

You can revisit the original notes here:

[Revision22.md – Original GitHub notes](<https://github.com/firozkhan18/technologies-notes/blob/main/conceptsI/Revision22.md?utm_source=chatgpt.com>)

My recommendation: Don't just memorize definitions. Practice explaining HashMap, ConcurrentHashMap, CAS and iterator behavior using diagrams and code. These concepts are closely connected and interviewers often ask follow-up questions about their internal implementations.

I can also turn these notes into a detailed Java Backend Developer interview question bank with 100 questions, answers, coding examples and scenario-based questions, organized from beginner to advanced.
