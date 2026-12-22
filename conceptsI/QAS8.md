Java Interview Preparation – Fresher

Let's prepare for your Java fresher interviews with commonly asked questions, simple explanations, and practical code examples.

We'll cover Core Java + Java 8, starting with the fundamentals and gradually moving to interview-level questions.

Part 1: Core Java Interview Questions

1. What is Java?

Answer:

Java is a high-level, object-oriented, platform-independent programming language developed by Sun Microsystems.

It is widely used for:

- Web applications
- Enterprise applications
- Android development
- Banking applications
- Backend development

Important features of Java:

1. Platform independent
2. Object-oriented
3. Secure
4. Robust
5. Multithreaded
6. Portable
7. Automatic memory management

2. Why is Java platform independent?

Answer:

Java is platform independent because Java code is compiled into bytecode rather than directly into machine-specific code.

The bytecode runs on the JVM (Java Virtual Machine).

Introduction to Java: How It Works and Why It Matters for Software Engineers | by Akash Shakthi | Medium

medium.com (https://medium.com/%40akashshakthi.dev/introduction-to-java-how-it-works-and-why-it-matters-for-software-engineers-c5969bf28583?utm_source=chatgpt.com)

Execution process:

1. Write Java code in a .java file.
2. Compile using the Java compiler (javac).
3. Compiler generates a .class file containing bytecode.
4. JVM executes the bytecode.

Example:

java

class Hello {
    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}

3. What is the difference between JDK, JRE, and JVM?

JDK | JRE | JVM
Java Development Kit | Java Runtime Environment | Java Virtual Machine
Used for development | Used to run Java applications | Executes bytecode
Includes development tools and runtime | Includes JVM and runtime libraries | Executes Java bytecode

Remember: JDK contains the tools needed to develop Java applications.

4. What are OOP concepts in Java?

There are four main OOP concepts:

AlgoDaily - Software interview prep made easy. Coding Interview Questions.

1. Encapsulation

Wrapping data and methods into a single unit (class) and controlling access using access modifiers.

Entendendo a programação orientada a objetos (POO) em MQL5 - Artigos MQL5

2. Inheritance

One class acquires the properties and methods of another class using extends.

[JAVA] 객체지향 프로그래밍(OOP)의 핵심 개념 — 기록에서 기억까지

3. Polymorphism

One method or interface can have different implementations.

Examples: method overloading and overriding.

Everything about abstraction in Java | by SuprajaBhaskara | Medium

4. Abstraction

Hiding implementation details and showing only essential functionality using abstract classes and interfaces.

5. What is the difference between method overloading and overriding?

Overloading | Overriding
Same method name | Same method signature
Different parameters | Same parameters
Usually in the same class | Requires inheritance
Compile-time polymorphism | Runtime polymorphism

Example – Overloading

java

class Calculator {

    int add(int a, int b) {
        return a + b;
    }

    int add(int a, int b, int c) {
        return a + b + c;
    }
}

Example – Overriding

java

class Animal {
    void sound() {
        System.out.println("Animal sound");
    }
}

class Dog extends Animal {
    @Override
    void sound() {
        System.out.println("Bark");
    }
}

6. What is the difference between == and equals()?

Answer:

- == compares primitive values or object references.
- equals() compares object content when the class implements an appropriate content-based implementation.

Example:

java

String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);
System.out.println(s1.equals(s2));

Output:

text

false
true

7. Why is String immutable in Java?

Answer:

String is immutable, which means its value cannot be changed after creation.

Reasons:

- Security
- Thread safety
- String pool optimization
- Reliable hash code caching

Example:

java

String s = "Java";
s.concat(" Programming");

System.out.println(s);

Output:

text

Java

Because concat() creates a new String rather than modifying the original.

8. Difference between String, StringBuilder, and StringBuffer?

Feature | String | StringBuilder | StringBuffer
Mutable | No | Yes | Yes
Thread-safe | Immutable | No | Yes, synchronized methods
Performance for repeated modifications | Less efficient | Generally faster | Generally slower than StringBuilder
Use | Fixed text | Single-threaded modifications | Shared mutable text

9. What is a constructor in Java?

Answer:

A constructor is a special class member used to initialize objects.

Features:

- Same name as the class.
- No return type.
- Called when an object is created.
- Can be overloaded.

Example:

java

class Student {

    String name;

    Student(String name) {
        this.name = name;
    }

    public static void main(String[] args) {
        Student s = new Student("Rahul");
        System.out.println(s.name);
    }
}

10. What is the difference between an abstract class and an interface?

Abstract class | Interface
Uses abstract keyword | Uses interface keyword
Can have constructors | Cannot have constructors
Can have instance variables | Fields are implicitly public static final
Can have abstract and concrete methods | Can have abstract, default, static and private methods
A class can extend one class | A class can implement multiple interfaces

Part 2: Collections Framework

11. What is the Java Collections Framework?

Answer:

The Java Collections Framework is a set of interfaces and classes used to store and manipulate groups of objects.

Java Collections usecases. Collection interface in Java is a very… | by Simran Sahni | Medium

medium.com (https://medium.com/%40sahnisimran58/collections-framework-in-java-usecases-76dce9928432?utm_source=chatgpt.com)

Important interfaces and implementations:

Interface | Common implementations
List | ArrayList, LinkedList
Set | HashSet, LinkedHashSet, TreeSet
Queue | PriorityQueue, LinkedList
Map | HashMap, LinkedHashMap, TreeMap

12. Difference between ArrayList and LinkedList?

ArrayList | LinkedList
Uses dynamic array | Uses doubly linked list
Fast random access | Slow random access
Insertions/removals in middle can be costly | Relinking is efficient once position is reached
Generally less memory overhead | More memory overhead

13. Difference between HashMap and HashSet?

HashMap:

- Stores key-value pairs.
- Keys must be unique.
- Allows one null key.
- Allows multiple null values.

HashSet:

- Stores unique elements.
- Internally uses a HashMap.
- Allows one null element.

14. Difference between HashMap and Hashtable?

HashMap | Hashtable
Not synchronized | Synchronized
Allows null key and values | Does not allow null keys or values
Generally faster | Generally slower
Modern collection | Legacy collection

15. How does HashMap work internally?

Answer:

HashMap stores data in key-value pairs.

When we insert an entry:

1. HashMap calculates the key's hash code.
2. It determines the bucket index.
3. It stores the key-value entry in that bucket.
4. If multiple keys map to the same bucket, a collision occurs.
5. Java handles collisions using linked nodes and, under certain conditions, tree nodes.

Example:

java

HashMap<Integer, String> map = new HashMap<>();

map.put(1, "Java");
map.put(2, "Python");

System.out.println(map.get(1));

Output:

text

Java

Part 3: Exception Handling

16. What is exception handling?

Answer:

Exception handling is a mechanism to handle runtime errors so that the normal flow of a program can continue when possible.

Keywords:

- try
- catch
- finally
- throw
- throws

Example:

java

public class Demo {
    public static void main(String[] args) {

        try {
            int result = 10 / 0;
        }
        catch (ArithmeticException e) {
            System.out.println("Cannot divide by zero");
        }
        finally {
            System.out.println("Finally block executed");
        }
    }
}

17. Difference between checked and unchecked exceptions?

Checked | Unchecked
Checked at compile time | Occur at runtime
Must be caught or declared | Catching or declaring isn't mandatory
IOException | ArithmeticException
SQLException | NullPointerException

18. Difference between throw and throws?

- throw: Used to explicitly throw an exception.
- throws: Used in a method declaration to indicate possible exceptions.

Example:

java

void checkAge(int age) {
    if (age < 18) {
        throw new IllegalArgumentException("Not eligible");
    }
}

Part 4: Java 8 Interview Questions

Important for fresher interviews19. What are the main features introduced in Java 8?

Answer:

1. Lambda expressions
2. Functional interfaces
3. Stream API
4. Default methods
5. Static methods in interfaces
6. Method references
7. Optional class
8. New Date and Time API

20. What is a Lambda expression?

Answer:

A lambda expression is a concise way to represent an anonymous function.

Syntax:

java

(parameters) -> expression

Example:

java

interface MyInterface {
    void show();
}

public class Demo {
    public static void main(String[] args) {

        MyInterface obj = () ->
            System.out.println("Hello Java 8");

        obj.show();
    }
}

Output:

text

Hello Java 8

21. What is a functional interface?

Answer:

An interface containing exactly one abstract method is called a functional interface.

It can have multiple default and static methods.

Example:

java

@FunctionalInterface
interface Calculator {
    int add(int a, int b);
}

class Demo {
    public static void main(String[] args) {

        Calculator c = (a, b) -> a + b;

        System.out.println(c.add(10, 20));
    }
}

Output:

text

30

Common built-in functional interfaces:

Interface | Purpose
Predicate | Takes input and returns boolean
Function | Takes input and returns output
Consumer | Takes input and returns nothing
Supplier | Takes no input and returns output

22. What is Stream API in Java 8?

Answer:

Stream API is used to process collections of data in a functional style.

It supports operations such as:

- filter()
- map()
- sorted()
- distinct()
- collect()
- forEach()
- reduce()

Example:

java

import java.util.*;

class Demo {
    public static void main(String[] args) {

        List<Integer> numbers =
            Arrays.asList(10, 20, 30, 40, 50);

        numbers.stream()
            .filter(n -> n > 20)
            .forEach(System.out::println);
    }
}

Output:

text

30
40
50

23. Difference between map() and filter()?

map() | filter()
Transforms elements | Selects elements
Takes Function | Takes Predicate
Output can have different element types | Output retains the original element type

Example:

java

List<Integer> list =
    Arrays.asList(1, 2, 3, 4, 5);

list.stream()
    .map(n -> n * 2)
    .forEach(System.out::println);

Output:

text

2
4
6
8
10

24. What is Optional in Java 8?

Answer:

Optional is a container object that may or may not contain a non-null value.

It helps reduce unexpected NullPointerExceptions when handling potentially absent values.

Example:

java

import java.util.Optional;

class Demo {
    public static void main(String[] args) {

        Optional<String> name =
            Optional.ofNullable(null);

        System.out.println(
            name.orElse("Default Name")
        );
    }
}

Output:

text

Default Name

25. What is method reference in Java 8?

Answer:

Method reference is a shorter way to refer to an existing method using the :: operator.

Example:

java

import java.util.*;

class Demo {
    public static void main(String[] args) {

        List<String> names =
            Arrays.asList("Amit", "Rahul", "Neha");

        names.forEach(System.out::println);
    }
}

Part 5: Java Coding Interview Questions

These programs are particularly important for fresher interviews.

26. Reverse a String

java

public class Demo {
    public static void main(String[] args) {

        String str = "Java";
        String rev = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            rev += str.charAt(i);
        }

        System.out.println(rev);
    }
}

Output: avaJ

27. Check whether a String is palindrome

java

public class Demo {
    public static void main(String[] args) {

        String str = "madam";
        String rev = new StringBuilder(str)
                         .reverse().toString();

        if (str.equals(rev)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not Palindrome");
        }
    }
}

28. Find the second-largest number in an array

java

public class Demo {
    public static void main(String[] args) {

        int[] arr = {10, 30, 20, 50, 40};

        int first = Integer.MIN_VALUE;
        int second = Integer.MIN_VALUE;

        for (int n : arr) {
            if (n > first) {
                second = first;
                first = n;
            } else if (n > second && n != first) {
                second = n;
            }
        }

        if (second == Integer.MIN_VALUE) {
            System.out.println("No second-largest distinct value");
        } else {
            System.out.println(second);
        }
    }
}

Output: 40

29. Find duplicate elements using Java 8

java

import java.util.*;
import java.util.stream.*;

class Demo {
    public static void main(String[] args) {

        List<Integer> list =
            Arrays.asList(1, 2, 3, 2, 4, 3, 5);

        Set<Integer> set = new HashSet<>();

        list.stream()
            .filter(n -> !set.add(n))
            .distinct()
            .forEach(System.out::println);
    }
}

Output:

text

2
3

30. Find even numbers using Stream API

java

import java.util.*;

class Demo {
    public static void main(String[] args) {

        List<Integer> numbers =
            Arrays.asList(1, 2, 3, 4, 5, 6);

        List<Integer> evenNumbers =
            numbers.stream()
                .filter(n -> n % 2 == 0)
                .collect(Collectors.toList());

        System.out.println(evenNumbers);
    }
}

Output:

text

[2, 4, 6]

Part 6: Practice Mock Interview

Now let's test your knowledge as if you are sitting in a real Java fresher interview.

Java fresher quiz

5 Questions

Select one answer for each question.

Q1. Why is Java platform independent?

Because of JVM and bytecode

Because of JDK only

Because Java doesn't need compilation

Because of HTML

Q2. Which concept supports runtime polymorphism?

Method overloading

Method overriding

Constructor overloading

Encapsulation

Q3. Which collection stores unique elements?

ArrayList

LinkedList

HashSet

HashMap

Q4. Which Java 8 interface takes an input and returns a boolean?

Consumer

Supplier

Function

Predicate

Q5. Which Stream operation is used to select elements based on a condition?

map()

filter()

sorted()

collect()

 Submit answers 0 of 5 answered

Recommended preparation order

Day | Topics
Day 1 | Java basics, JVM, JDK, JRE
Day 2 | OOP concepts
Day 3 | String, constructors, keywords
Day 4 | Collections Framework
Day 5 | Exception handling
Day 6 | Java 8 features
Day 7 | Coding programs + mock interview

My recommendation: First understand the Core Java concepts, then practice explaining each answer aloud with a small code example. This will help you perform better in fresher interviews.

Next, we can work through 50 important Core Java interview questions with answers, including frequently asked follow-up questions.
