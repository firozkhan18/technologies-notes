# Fail-Fast, Fail-Safe and Weakly Consistent Iterators in Java

These are very important Java Collections interview topics, especially when comparing HashMap, ArrayList and ConcurrentHashMap.

Let's understand them with simple examples.

## 1\. What is Fail-Fast?

Interview definition:

A fail-fast iterator throws `ConcurrentModificationException` if it detects a structural modification to the collection while iteration is in progress, except when the modification is made through the iterator's own supported methods.

In simple words:

If one thread is iterating over a collection and another thread structurally modifies it, the iterator may throw an exception.

### Example using ArrayList

java

```java
import java.util.*;

public class Main {
    public static void main(String[] args) {

        List<String> list = new ArrayList<>();

        list.add("Java");
        list.add("Python");
        list.add("Spring");

        Iterator<String> iterator = list.iterator();

        while (iterator.hasNext()) {

            String value = iterator.next();

            System.out.println(value);

            list.add("React"); // Modification
        }
    }
}
```

Possible output:

text

```text
Java
Exception in thread "main"
ConcurrentModificationException
```

Why?

- Iterator starts traversing the ArrayList.
- The list is structurally modified.
- The iterator detects the modification.
- It throws `ConcurrentModificationException`.

### How does Java detect modifications?

Internally, ArrayList maintains a variable called:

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

During iteration, it checks whether the two values match.

java

```java
if (modCount != expectedModCount) {
    throw new ConcurrentModificationException();
}
```

This is simplified conceptual code.

### Diagram

mermaid

```mermaid
flowchart TD
    A["Create Iterator"] --> B["Start Iteration"]
    B --> C["Collection Modified"]
    C --> D["Check modCount"]
    D --> E{"Modification detected?"}
    E -->|Yes| F["ConcurrentModificationException"]
    E -->|No| G["Continue Iteration"]
```

Important: Fail-fast behavior is best-effort, not guaranteed. It is not a thread-safety mechanism.

## 2\. What is Fail-Safe?

Interview definition:

Fail-safe is a commonly used informal term for iterators that can continue traversing without throwing `ConcurrentModificationException` when the underlying collection changes.

Java documentation generally does not define a formal iterator category called "fail-safe".

A common example is `CopyOnWriteArrayList`.

### Example

java

```java
import java.util.concurrent.*;

public class Main {
    public static void main(String[] args) {

        CopyOnWriteArrayList<String> list =
                new CopyOnWriteArrayList<>();

        list.add("Java");
        list.add("Python");
        list.add("Spring");

        Iterator<String> iterator = list.iterator();

        while (iterator.hasNext()) {

            System.out.println(iterator.next());

            list.add("React");
        }
    }
}
```

Output:

text

```text
Java
Python
Spring
```

No `ConcurrentModificationException` is thrown.

Why?

CopyOnWriteArrayList creates a snapshot of its underlying array when the iterator is created.

The iterator continues reading the original snapshot even if the collection changes.

### Diagram

mermaid

```mermaid
flowchart TD
    A["Create Iterator"] --> B["Create Snapshot"]
    B --> C["Start Iteration"]
    C --> D["Collection Modified"]
    D --> E["New Array Created"]
    E --> F["Iterator Uses Old Snapshot"]
    F --> G["Iteration Continues"]
```

### Important point

The iterator does not see elements added after its creation.

This is why CopyOnWriteArrayList is useful when reads are frequent and modifications are relatively rare.

## 3\. What is Weakly Consistent Iterator?

This is especially important for ConcurrentHashMap interviews.

Interview definition:

A weakly consistent iterator does not throw `ConcurrentModificationException` merely because the collection is modified during iteration.

It may reflect some modifications made after the iterator was created, but it does not guarantee that all concurrent modifications will be visible.

### Example using ConcurrentHashMap

java

```java
import java.util.concurrent.*;
import java.util.*;

public class Main {

    public static void main(String[] args) {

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
    }
}
```

Possible output:

text

```text
1
2
3
```

Or the iterator may also observe the newly added key, depending on timing and traversal.

No `ConcurrentModificationException` is thrown simply because of the concurrent modification.

### How does it work?

- Iterator starts traversing the map.
- Another thread modifies the map.
- Iterator continues traversing safely.
- It may observe some concurrent changes.
- It does not promise a complete snapshot.

### Diagram

mermaid

```mermaid
flowchart TD
    A["Create Iterator"] --> B["Start Iteration"]
    B --> C["Another Thread Modifies Map"]
    C --> D["Iterator Continues"]
    D --> E{"Modification visible?"}
    E -->|Yes| F["May Observe Updated Entry"]
    E -->|No| G["May Not Observe Updated Entry"]
    F --> H["No ConcurrentModificationException"]
    G --> H
```

# 4\. Fail-Fast vs Fail-Safe vs Weakly Consistent

This is the most important interview comparison.

| Feature | Fail-Fast | Fail-Safe (informal) | Weakly Consistent |
| --- | --- | --- | --- |
| Concurrent modification | May throw exception | No CME merely due to modification | No CME merely due to modification |
| Snapshot | No | Usually yes, in common copy-on-write examples | No |
| Reflects new changes | Not guaranteed | No, reads original snapshot | May reflect some changes |
| Thread-safe iterator | Not necessarily | Depends on collection | Designed for concurrent access |
| Example | ArrayList, HashMap | CopyOnWriteArrayList | ConcurrentHashMap |

## 5\. Which Java collections use which iterator?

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

Note: Fail-fast is best-effort, not a guaranteed detection of every concurrent modification.

# 6\. Real-world example to understand the difference

Imagine you are reading a list of employees while another thread adds a new employee.

Fail-Fast:

- You are reading the list.
- Another thread adds an employee.
- Your iterator detects the structural change and may throw an exception.

Snapshot-based (informally fail-safe):

- You start reading a copy of the list.
- Another thread adds an employee to the original list.
- You continue reading the old copy.
- You don't see the new employee.

Weakly Consistent:

- You start reading ConcurrentHashMap.
- Another thread adds an employee.
- You continue reading.
- You may or may not see the newly added employee.

# 7\. How to avoid ConcurrentModificationException?

If you want to remove elements while iterating over an ArrayList, use the iterator's own `remove()` method.

java

```java
import java.util.*;

public class Main {

    public static void main(String[] args) {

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
    }
}
```

Output:

text

```text
[Java, Spring]
```

This works because `iterator.remove()` updates the iterator's expected modification count appropriately.

# 8\. Top 8 interview questions and answers

Q1. What is fail-fast?

An iterator that may throw ConcurrentModificationException when it detects structural modification during iteration.

Q2. What is fail-safe?

An informal term for iterators that tolerate collection modifications without throwing ConcurrentModificationException. CopyOnWriteArrayList uses snapshot-based iteration.

Q3. What is weakly consistent?

An iterator that allows concurrent modifications and may reflect some changes without guaranteeing a complete snapshot.

Q4. Which iterator does HashMap use?

Fail-fast iterator.

Q5. Which iterator does ConcurrentHashMap use?

Weakly consistent iterator.

Q6. Does ConcurrentHashMap throw ConcurrentModificationException during iteration?

Not merely because the map is concurrently modified.

Q7. What is CopyOnWriteArrayList?

A thread-safe list that creates a new underlying array when modified. Its iterators use snapshots.

Q8. What is modCount?

An internal modification counter used by collections such as ArrayList and HashMap to support best-effort fail-fast behavior.

# 9\. One-minute interview answer

If an interviewer asks, "Explain fail-fast, fail-safe and weakly consistent iterators", say:

"Fail-fast iterators detect structural modifications during iteration and may throw ConcurrentModificationException. ArrayList and HashMap are examples.

Fail-safe is an informal term used for iterators that tolerate modifications. For example, CopyOnWriteArrayList uses snapshot-based iteration, so changes made after iterator creation are not visible to that iterator.

Weakly consistent iterators are used by concurrent collections such as ConcurrentHashMap. They don't throw ConcurrentModificationException merely because the collection changes during iteration. They may reflect some concurrent modifications, but they don't provide a fixed snapshot."

# 10\. Test your interview knowledge

8 interview questions

0/8 answered

1. Which iterator does HashMap use?

A. Fail-safe

B. Fail-fast

C. Weakly consistent

2. Which collection uses snapshot-based iteration?

A. HashMap

B. ArrayList

C. CopyOnWriteArrayList

3. Which iterator does ConcurrentHashMap use?

A. Fail-fast

B. Weakly consistent

C. Snapshot-based

4. What is modCount used for?

A. Counting elements only

B. Detecting structural modifications

C. Calculating hash codes

5. Does a weakly consistent iterator throw CME merely because of concurrent modifications?

A. Yes

B. No

6. Does CopyOnWriteArrayList iterator see elements added after iterator creation?

A. Yes, always

B. No

C. Only sometimes

7. Is fail-fast guaranteed to detect every concurrent modification?

A. Yes

B. No

8. Which method safely removes an element during ArrayList iteration?

A. list.remove() inside loop

B. iterator.remove()

C. System.remove()

 Submit answers

Final memory trick:

- HashMap → Fail-Fast.
- ArrayList → Fail-Fast.
- CopyOnWriteArrayList → Snapshot-based (informally fail-safe).
- ConcurrentHashMap → Weakly Consistent.

These four examples are enough to answer most basic Java collection iterator interview questions.

---

## What is Snapshot in Java?

In simple words, Snapshot means taking a copy of the collection at a particular point in time and iterating over that copy.

Even if the original collection changes later, the iterator continues reading the old snapshot.

Java uses this concept in `CopyOnWriteArrayList`.

## 1. Simple example

Suppose we have an ArrayList:

java

```java
List<String> list = new ArrayList<>();

list.add("Java");
list.add("Python");
list.add("Spring");
```

Now imagine we take a snapshot:

text

```text
Original List:
[Java, Python, Spring]

Snapshot:
[Java, Python, Spring]
```

Now another thread adds React to the original list.

text

```text
Original List:
[Java, Python, Spring, React]

Snapshot:
[Java, Python, Spring]
```

Notice the difference:

- Original list contains React.
- Snapshot does not contain React.
- Iterator continues reading the snapshot.

## 2. How does CopyOnWriteArrayList work?

Example:

java

```java
import java.util.concurrent.*;
import java.util.*;

public class Main {
    public static void main(String[] args) {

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
    }
}
```

Output:

text

```text
Java
Python
Spring

Original List: [Java, Python, Spring, React]
```

Why didn't the iterator print React?

Because the iterator was created before React was added. It uses the original array snapshot.

## 3. Visual diagram

mermaid

```mermaid
flowchart TD
    A["Original Array"] --> B["Java, Python, Spring"]
    B --> C["Iterator Created"]
    C --> D["Snapshot Captured"]
    D --> E["Another thread adds React"]
    E --> F["New Array Created"]
    F --> G["Original: Java, Python, Spring, React"]
    D --> H["Iterator reads old snapshot"]
    H --> I["Java, Python, Spring"]
```

## 4. Why is it called Copy-On-Write?

Because whenever we modify the collection, Java creates a new underlying array instead of modifying the existing array used by existing iterators.

For example:

| Operation | What happens |
| --- | --- |
| Read | Reads existing array |
| Add | Creates a new array |
| Remove | Creates a new array |
| Existing iterator | Continues using old array |

## 5\. Snapshot vs Weakly Consistent

| Feature | Snapshot iterator | Weakly consistent iterator |
| --- | --- | --- |
| Example | CopyOnWriteArrayList | ConcurrentHashMap |
| Uses fixed snapshot | Yes | No |
| Sees new elements | No | May see some |
| Throws CME due to concurrent modification | No | No |
| Memory overhead | Higher during writes | No full snapshot required |

## 6\. Interview-ready answer

If the interviewer asks, "What is snapshot in Java?", say:

"Snapshot means capturing the state of a collection at the time an iterator is created. CopyOnWriteArrayList uses snapshot-based iteration. When another thread modifies the original collection, a new array is created, but the existing iterator continues reading the old array. Therefore, it does not throw ConcurrentModificationException due to those modifications."

Remember thisCopyOnWriteArrayList = Read old snapshot, write creates new array.

This is useful when an application has many read operations and relatively few write operations.
