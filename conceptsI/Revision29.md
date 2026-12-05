# Java 17 Features – Complete Overview

Java 17 was released in September 2021. It is a Long-Term Support (LTS) release and introduced several important language, JVM, performance, and security improvements.

Java 17 is particularly important for developers working with Spring Boot, Microservices, and enterprise applications.

## 1. Important Java 17 Features

Here are the major features you should know:

| Feature | Description |
| --- | --- |
| Sealed Classes | Restrict which classes can extend a class or implement an interface |
| Pattern Matching for switch | Simplifies switch statements (Preview) |
| Records | Simplifies immutable data classes (finalized in Java 16) |
| Text Blocks | Multiline strings (finalized in Java 15) |
| Pattern Matching for instanceof | Simplifies type checking (finalized in Java 16) |
| Enhanced Pseudo-Random Number Generators | Improved random number generation |
| Helpful NullPointerExceptions | Provides clearer NPE messages |
| Strong Encapsulation | Restricts access to internal JDK APIs |
| New macOS Rendering Pipeline | Uses Apple's Metal API |
| Foreign Function & Memory API | Improved native interoperability (Incubator) |

Let's understand the important features with examples.

## 2. Sealed Classes (JEP 409)

Sealed classes restrict which classes can inherit from them.

Before Java 17:

Any class could extend a parent class.

Java 17:

Use `sealed`, `permits`, and `non-sealed`.

java

```java
public sealed class Vehicle
        permits Car, Bike {
}

final class Car extends Vehicle {
}

non-sealed class Bike extends Vehicle {
}
```

Three important keywords:

- `sealed`: Restricts inheritance.
- `permits`: Specifies permitted subclasses.
- `non-sealed`: Allows further inheritance without restriction.

Real-world use: Restricting the types of payment methods, vehicles, or employee categories in enterprise applications.

## 3. Records (JEP 395)

Records simplify the creation of data carrier classes.

Before Java 17:

java

```java
public class Employee {

    private final int id;
    private final String name;

    public Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

Using Java Records:

java

```java
public record Employee(int id, String name) {
}
```

Java automatically generates:

- Constructor
- Getters (accessors)
- `equals()`
- `hashCode()`
- `toString()`

Usage:

java

```java
Employee emp = new Employee(101, "Rahul");

System.out.println(emp.id());
System.out.println(emp.name());
```

Real-world use: DTOs, API request/response objects, and data transfer between microservices.

## 4. Pattern Matching for instanceof

It reduces unnecessary typecasting.

Before Java 17:

java

```java
Object obj = "Hello Java";

if (obj instanceof String) {
    String str = (String) obj;
    System.out.println(str.length());
}
```

Java 17:

java

```java
Object obj = "Hello Java";

if (obj instanceof String str) {
    System.out.println(str.length());
}
```

Benefits:

- Less boilerplate code.
- No explicit typecasting.
- Improved readability.

## 5. Switch Pattern Matching (Preview)

Java 17 introduced pattern matching for switch as a preview feature.

java

```java
static String checkType(Object obj) {

    return switch (obj) {

        case Integer i -> "Integer: " + i;

        case String s -> "String: " + s;

        case Double d -> "Double: " + d;

        default -> "Unknown";
    };
}
```

This was a preview feature in Java 17, so preview must be enabled to compile and run it.

## 6. Text Blocks

Text Blocks simplify multiline strings.

Before Java 17:

java

```java
String json = "{\n" +
              "  \"name\": \"Rahul\",\n" +
              "  \"age\": 25\n" +
              "}";
```

Java 17:

java

```java
String json = """
        {
          "name": "Rahul",
          "age": 25
        }
        """;
```

Benefits:

- Easy to write JSON.
- Easy to write SQL queries.
- Better readability.

## 7. Helpful NullPointerExceptions

Java 17 provides more descriptive NullPointerException messages.

Example:

java

```java
public class Test {

    public static void main(String[] args) {

        Employee emp = null;

        System.out.println(emp.getName());
    }
}
```

Instead of a generic NullPointerException, Java can identify which variable was null:

text

```text
Cannot invoke "Employee.getName()"
because "emp" is null
```

This makes debugging easier.

## 8. Strong Encapsulation of JDK Internals (JEP 403)

Java 17 strongly encapsulates internal JDK APIs.

- Prevents unrestricted access to internal APIs.
- Improves security and maintainability.
- Legacy applications using internal APIs may need changes.

## 9. Enhanced Pseudo-Random Number Generators

Java 17 introduced a new random generator interface and multiple algorithms.

Example:

java

```java
import java.util.random.RandomGenerator;

public class RandomDemo {

    public static void main(String[] args) {

        RandomGenerator random =
                RandomGenerator.getDefault();

        System.out.println(random.nextInt(100));
    }
}
```

## 10. Other Important Java 17 Enhancements

| Feature | Benefit |
| --- | --- |
| JEP 356 | Enhanced pseudo-random number generators |
| JEP 382 | New macOS rendering pipeline |
| JEP 391 | macOS/AArch64 support |
| JEP 398 | Applet API deprecated for removal |
| JEP 403 | Strong encapsulation of JDK internals |
| JEP 406 | Pattern matching for switch (Preview) |
| JEP 407 | Removal of RMI Activation |
| JEP 409 | Sealed Classes |
| JEP 410 | Removal of Experimental AOT and JIT Compiler |
| JEP 411 | Security Manager deprecated for removal |
| JEP 412 | Foreign Function & Memory API (Incubator) |
| JEP 414 | Vector API (Second Incubator) |
| JEP 415 | Context-Specific Deserialization Filters |

## 11. Java 8 vs Java 11 vs Java 17

| Feature | Java 8 | Java 11 | Java 17 |
| --- | --- | --- | --- |
| Lambda expressions | Yes | Yes | Yes |
| Stream API | Yes | Yes | Yes |
| var keyword | No | Yes | Yes |
| HTTP Client API | No | Yes | Yes |
| String methods | Basic | New methods | Enhanced |
| Records | No | No | Yes |
| Sealed Classes | No | No | Yes |
| Text Blocks | No | No | Yes |
| Pattern Matching instanceof | No | No | Yes |
| Switch Pattern Matching | No | No | Preview |

## 12. Most Important Java 17 Interview Questions

1. What are the major features introduced in Java 17?
2. What are sealed classes? Why do we use them?
3. What is the difference between a record and a normal Java class?
4. Can we create a custom constructor in a record?
5. Are records immutable?
6. What is pattern matching in instanceof?
7. What is pattern matching in switch?
8. What are the differences between `final`, `sealed`, and `non-sealed`?
9. What are Text Blocks?
10. What is the difference between Java 8, Java 11, and Java 17?
11. What is JEP 403?
12. What are Helpful NullPointerExceptions?
13. What is the Foreign Function & Memory API?
14. What are preview features in Java?

## 13\. Recommended Learning Order

For Java 17 backend development, I recommend this order:

1. Records
2. Sealed Classes
3. Pattern Matching for instanceof
4. Text Blocks
5. Switch Expressions and Pattern Matching
6. Stream API improvements
7. Collections and Optional
8. JVM and performance improvements
9. Java 17 with Spring Boot and Microservices

Official documentation: [Java 17 Language Changes](<https://docs.oracle.com/en/java/javase/17/language/java-language-changes-release.html?utm_source=chatgpt.com>) · [Oracle Java 17 Release Notes](<https://www.oracle.com/java/technologies/javase/17-relnote-issues.html?utm_source=chatgpt.com>).

I can also explain Java 17 features with real-time coding examples and interview questions specifically for Java backend developers, including Spring Boot and Microservices use cases.


---

# Java 17 – Practical Examples + Interview Preparation

Let's learn Java 17 from a Java Backend Developer perspective, focusing on real-world coding, Spring Boot, Microservices, and interview questions.

We'll cover concepts with:

- Before Java 17 vs Java 17 code.
- Real-world project examples.
- Interview questions and answers.
- Practical coding exercises.

## 1. Records – Real-world DTO implementation

Scenario: An Employee Management Microservice needs to return employee details through a REST API.

Traditional DTO:

java

```java
public class EmployeeDTO {

    private final Long id;
    private final String name;
    private final String department;

    public EmployeeDTO(Long id, String name,
                       String department) {
        this.id = id;
        this.name = name;
        this.department = department;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getDepartment() {
        return department;
    }
}
```

Java 17 implementation:

java

```java
public record EmployeeDTO(
    Long id,
    String name,
    String department
) {}
```

Spring Boot REST API:

java

```java
@RestController
@RequestMapping("/employees")
public class EmployeeController {

    @GetMapping("/{id}")
    public EmployeeDTO getEmployee(
            @PathVariable Long id) {

        return new EmployeeDTO(
            id,
            "Rahul",
            "IT"
        );
    }
}
```

Interview questions

Q1. Can we create a constructor inside a record?

Yes.

java

```java
public record Employee(String name, int age) {

    public Employee {
        if (age < 18) {
            throw new IllegalArgumentException(
                "Invalid age"
            );
        }
    }
}
```

This is a compact constructor.

Q2. Are records immutable?

Records are shallowly immutable:

- Record components are final.
- Their references cannot be reassigned.
- Mutable objects referenced by components can still be modified.

Q3. Can a record extend another class?

No. A record implicitly extends `java.lang.Record`, but it can implement interfaces.

## 2. Sealed Classes – Payment Processing

Scenario: A payment application supports only UPI, Card, and Net Banking payment types.

java

```java
public sealed interface Payment
    permits UpiPayment,
            CardPayment,
            NetBankingPayment {
}

public final class UpiPayment
        implements Payment {
}

public final class CardPayment
        implements Payment {
}

public final class NetBankingPayment
        implements Payment {
}
```

Benefits:

- Restricts implementations.
- Provides better control over application design.
- Helps model a fixed set of domain types.

Interview question: Difference between final, sealed, and non-sealed?

| Keyword | Meaning |
| --- | --- |
| final | Cannot be extended |
| sealed | Only permitted types can extend or implement |
| non-sealed | Removes inheritance restrictions for that subclass |

## 3. Pattern Matching for instanceof

Scenario: A notification service handles different message types.

Before Java 17:

java

```java
public void process(Object obj) {

    if (obj instanceof String) {

        String message = (String) obj;

        System.out.println(message.toUpperCase());
    }
}
```

Java 17:

java

```java
public void process(Object obj) {

    if (obj instanceof String message) {

        System.out.println(
            message.toUpperCase()
        );
    }
}
```

This removes unnecessary typecasting.

## 4. Text Blocks – SQL and JSON

Scenario: You need to write a multiline SQL query.

Before Java 17:

java

```java
String query = "SELECT id, name, salary " +
               "FROM employee " +
               "WHERE salary > 50000";
```

Java 17:

java

```java
String query = """
        SELECT id, name, salary
        FROM employee
        WHERE salary > 50000
        """;
```

Useful in:

- SQL queries.
- JSON payloads.
- HTML templates.
- Multiline configuration strings.

## 5. Switch Expressions and Pattern Matching

Java 17 supports switch expressions as a standard feature. Pattern matching inside switch was a preview feature in Java 17 (JEP 406).

docs.oracle.com

+1

A. Switch expression (standard feature)

java

```java
public String getStatus(int status) {

    return switch (status) {
        case 200 -> "SUCCESS";
        case 400 -> "BAD REQUEST";
        case 404 -> "NOT FOUND";
        case 500 -> "SERVER ERROR";
        default -> "UNKNOWN";
    };
}
```

B. Pattern matching switch (Java 17 Preview)

java

```java
public String process(Object obj) {

    return switch (obj) {
        case Integer i -> "Integer: " + i;
        case String s -> "String: " + s;
        case Double d -> "Double: " + d;
        default -> "Unknown";
    };
}
```

To compile and run this Java 17 preview example:

bash

```bash
javac --enable-preview --release 17 Test.java

java --enable-preview Test
```

## 6. RandomGenerator API

Java 17 introduced an enhanced random number generation API.

java

```java
import java.util.random.RandomGenerator;

public class RandomExample {

    public static void main(String[] args) {

        RandomGenerator random =
                RandomGenerator.getDefault();

        int otp = random.nextInt(100000, 1000000);

        System.out.println(otp);
    }
}
```

This generates a six-digit random number.

Note: For production authentication OTPs, use a cryptographically secure generator such as `SecureRandom`, not a general-purpose `RandomGenerator`.

## 7. Helpful NullPointerExceptions

Consider this example:

java

```java
public class Employee {

    public String getName() {
        return "Rahul";
    }

    public static void main(String[] args) {

        Employee employee = null;

        System.out.println(employee.getName());
    }
}
```

Java can provide a more meaningful message:

text

```text
Cannot invoke "Employee.getName()"
because "employee" is null
```

This feature helps developers identify the exact null reference.

## 8. Java 17 Features in a Microservices Project

Consider an Employee Management application with these components:

## Employee Management Microservices

API Gateway

Employee Service

Records and DTOs

Payment Service

Sealed interfaces

Notification Service

Pattern matching

Reporting Service

Text blocks and SQL

Database – MySQL / PostgreSQL

Here is how Java 17 features fit into a backend project:

| Backend requirement | Java 17 feature |
| --- | --- |
| API request/response DTO | Records |
| Restrict payment implementations | Sealed classes |
| Type checking | Pattern matching instanceof |
| SQL queries | Text Blocks |
| Status handling | Switch expressions |
| Debugging null values | Helpful NPE |

Important version clarification: Records and pattern matching for `instanceof` became permanent in Java 16; Text Blocks became permanent in Java 15. They are available in Java 17, but were not newly introduced in Java 17.

docs.oracle.com

+1

## 9. Top 15 Java 17 Interview Questions and Answers

Q1. What is the biggest feature introduced in Java 17?

Sealed Classes (JEP 409) are the major new permanent language feature introduced in Java 17.

Q2. What is the difference between a record and a POJO?

- POJO: You generally write constructors, getters, setters, and other methods yourself.
- Record: Java generates component accessors, constructor, `equals()`, `hashCode()`, and `toString()`.

Q3. Can a record have methods?

Yes.

java

```java
record Employee(String name, double salary) {

    public double getAnnualSalary() {
        return salary * 12;
    }
}
```

Q4. Can records extend classes?

No. They implicitly extend `java.lang.Record`.

Q5. Can records implement interfaces?

Yes.

Q6. What is the purpose of sealed classes?

To restrict inheritance to a predefined set of permitted subclasses.

Q7. What is the difference between switch statement and switch expression?

A switch expression returns a value.

java

```java
int result = switch (day) {
    case 1 -> 100;
    case 2 -> 200;
    default -> 0;
};
```

Q8. What are preview features?

Features released for evaluation before becoming permanent. They require explicit preview enablement.

Q9. What is the difference between `instanceof` before and after pattern matching?

Pattern matching removes explicit typecasting.

Q10. Are Java 17 records thread-safe?

Not automatically. Records have final component fields, but referenced mutable objects can still be modified.

Q11. Can sealed classes be interfaces?

Yes. Both classes and interfaces can be sealed.

Q12. What is JEP 403?

Strong encapsulation of JDK internals.

Q13. What is JEP 409?

Sealed Classes.

Q14. What is JEP 395?

Records, finalized in Java 16.

Q15. Is Java 17 an LTS release?

Yes. Java 17 is a Long-Term Support release.

## 10. Practical Coding Interview Questions

Try solving these problems using Java 17.

Java 17 practice

0/4 completed

1. Create an Employee record with id, name, and salary.

 Show solution

2. Create a sealed interface Payment with UPI and Card implementations.

 Show solution

3. Use pattern matching to check whether an object is a String.

 Show solution

4. Write a switch expression to return an employee grade.

 Show solution

## 11. Recommended Preparation Roadmap

| Day | Topic |
| --- | --- |
| Day 1 | Records and Sealed Classes |
| Day 2 | Pattern Matching and Switch |
| Day 3 | Streams and Lambda expressions |
| Day 4 | Collections and Optional |
| Day 5 | Multithreading and CompletableFuture |
| Day 6 | Java 17 with Spring Boot |
| Day 7 | Interview questions and coding practice |

Official reference: [Oracle – Java 17 Language Changes](<https://docs.oracle.com/en/java/javase/17/language/java-language-changes-release.html?utm_source=chatgpt.com>).

## What should we study next?

I recommend starting with Java 17 Stream API and Collections because these concepts are frequently used in backend development and coding interviews.

---

# Java 17 – Stream API and Collections (Interview + Real-Time Examples)

Let's start with one of the most important topics for Java backend developers: Java Stream API, Collections, Lambda expressions, and Optional.

## 1. Stream API

Stream API processes collections of data in a functional programming style.

Example: Find employees whose salary is greater than 50,000.

java

```java
import java.util.*;

class Employee {
    private int id;
    private String name;
    private double salary;

    Employee(int id, String name, double salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }

    public int getId() { return id; }
    public String getName() { return name; }
    public double getSalary() { return salary; }
}
```

Using Java 17:

java

```java
List<Employee> employees = List.of(
    new Employee(1, "Amit", 40000),
    new Employee(2, "Rahul", 60000),
    new Employee(3, "Priya", 75000),
    new Employee(4, "Neha", 45000)
);

List<Employee> result = employees.stream()
    .filter(e -> e.getSalary() > 50000)
    .toList();

result.forEach(e ->
    System.out.println(e.getName())
);
```

Output:

text

```text
Rahul
Priya
```

Note: `Stream.toList()` is available from Java 16 and returns an unmodifiable list.

## 2. Important Stream API Methods

| Method | Purpose |
| --- | --- |
| filter() | Filters elements |
| map() | Transforms elements |
| flatMap() | Flattens nested streams |
| sorted() | Sorts elements |
| distinct() | Removes duplicates |
| limit() | Limits elements |
| skip() | Skips elements |
| collect() | Collects results |
| reduce() | Combines elements |
| count() | Counts elements |
| anyMatch() | Checks whether any element matches |
| allMatch() | Checks whether all elements match |
| findFirst() | Returns first matching element |

## 3. filter() – Find Employees Based on Salary

java

```java
List<Employee> highSalaryEmployees =
    employees.stream()
        .filter(e -> e.getSalary() > 50000)
        .toList();
```

Real-world use:

- Find active customers.
- Find high-salary employees.
- Filter orders by status.

## 4. map() – Extract Employee Names

java

```java
List<String> names =
    employees.stream()
        .map(Employee::getName)
        .toList();

System.out.println(names);
```

Output:

text

```text
[Amit, Rahul, Priya, Neha]
```

Real-world use: Converting Entity objects into DTO objects.

## 5. sorted() – Sort Employees by Salary

java

```java
List<Employee> sortedEmployees =
    employees.stream()
        .sorted(
            Comparator.comparingDouble(
                Employee::getSalary
            ).reversed()
        )
        .toList();
```

Output order:

text

```text
Priya 75000
Rahul 60000
Neha 45000
Amit 40000
```

## 6. flatMap() – Flatten Nested Collections

Consider a list of departments containing employee names.

java

```java
List<List<String>> departments = List.of(
    List.of("Amit", "Rahul"),
    List.of("Priya", "Neha"),
    List.of("John", "David")
);

List<String> allEmployees =
    departments.stream()
        .flatMap(List::stream)
        .toList();

System.out.println(allEmployees);
```

Output:

text

```text
[Amit, Rahul, Priya, Neha, John, David]
```

Interview question: Difference between map() and flatMap()?

- `map()` transforms each element into another element.
- `flatMap()` transforms each element into a stream and flattens the resulting streams.

## 7. Collectors.groupingBy() – Group Employees by Department

This is very important for Java interviews.

java

```java
record Employee(
    String name,
    String department,
    double salary
) {}

List<Employee> employees = List.of(
    new Employee("Amit", "IT", 50000),
    new Employee("Rahul", "HR", 40000),
    new Employee("Priya", "IT", 70000),
    new Employee("Neha", "HR", 45000)
);

Map<String, List<Employee>> result =
    employees.stream()
        .collect(
            Collectors.groupingBy(
                Employee::department
            )
        );

System.out.println(result);
```

Result: Employees are grouped into IT and HR departments.

## 8. Find Highest Salary Employee

java

```java
Optional<Employee> highestSalary =
    employees.stream()
        .max(
            Comparator.comparingDouble(
                Employee::salary
            )
        );

highestSalary.ifPresent(System.out::println);
```

## 9. Find Second-Highest Salary

A frequently asked coding interview question.

java

```java
Optional<Double> secondHighest =
    employees.stream()
        .map(Employee::salary)
        .distinct()
        .sorted(Comparator.reverseOrder())
        .skip(1)
        .findFirst();

System.out.println(secondHighest);
```

Why `distinct()`?

Because if two employees have the same highest salary, we generally want the second-highest distinct salary.

## 10. Java Collections – Important Differences

| Collection | Allows duplicates? | Ordered? |
| --- | --- | --- |
| ArrayList | Yes | Insertion order |
| LinkedList | Yes | Insertion order |
| HashSet | No | No guaranteed order |
| LinkedHashSet | No | Insertion order |
| TreeSet | No | Sorted order |
| HashMap | Unique keys | No guaranteed order |
| LinkedHashMap | Unique keys | Insertion order |
| TreeMap | Unique keys | Sorted keys |

## 11. Optional – Avoid NullPointerException

Before Java 8:

java

```java
if (employee != null) {
    System.out.println(employee.getName());
}
```

Using Optional:

java

```java
Optional<Employee> employee =
    Optional.ofNullable(getEmployee());

employee.ifPresent(e ->
    System.out.println(e.getName())
);
```

Useful methods:

- `of()`
- `ofNullable()`
- `empty()`
- `isPresent()`
- `ifPresent()`
- `orElse()`
- `orElseGet()`
- `orElseThrow()`
- `map()`
- `filter()`

## 12. Java Stream Interview Practice

Try these questions before looking at solutions.

Coding questions

0/6 solved

1. Find all even numbers from a list.

Show answer

2. Find duplicate elements from a list.

Show answer

3. Find the maximum number.

Show answer

4. Convert a list of strings into uppercase.

Show answer

5. Count occurrences of each word.

Show answer

6. Find the first non-repeated character in a string.

Show answer

## 13. What I recommend studying next

The next important topic is Java 17 Multithreading and Concurrency, especially for backend and microservices interviews:

1. Thread and Runnable
2. Callable and Future
3. ExecutorService
4. CompletableFuture
5. Synchronization and Locks
6. ConcurrentHashMap
7. Java 17 Virtual Threads (important distinction: Virtual Threads were introduced in Java 19 as a preview and finalized in Java 21, not Java 17).

Would you like to continue with Java 17 Multithreading and CompletableFuture with real-time Spring Boot examples?

---

