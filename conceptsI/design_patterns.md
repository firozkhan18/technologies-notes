# All Java Design Patterns – Complete Guide

Java Design Patterns are reusable solutions to commonly occurring software design problems.

They help developers write code that is:

- Reusable
- Maintainable
- Flexible
- Loosely coupled
- Easy to test

The Gang of Four (GoF) introduced 23 classic design patterns, divided into three categories.

# 23 GoF Design Patterns

# 5

Creational

Object creation

# 7

Structural

Class structure

# 11

Behavioral

Object behavior

# 23

Classic Gang of Four patterns

# 1. Creational Design Patterns (5)

These patterns deal with object creation.

Design pattern visualization: Creational Design Patterns - DEV Community

Java Factory Method Example Code | DigitalPulsion

Abstract Factory

| No. | Pattern | Purpose | Real-time example |
| --- | --- | --- | --- |
| 1 | Singleton | Only one instance | Configuration manager |
| 2 | Factory Method | Subclasses decide object creation | Payment processing |
| 3 | Abstract Factory | Creates related object families | UI components |
| 4 | Builder | Creates complex objects step by step | Employee object |
| 5 | Prototype | Creates objects by cloning | Document templates |

### 1. Singleton Pattern

Ensures that a class has only one instance and provides a global access point.

java

```java
public class Singleton {

    private static final Singleton INSTANCE =
            new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return INSTANCE;
    }
}
```

Usage:

java

```java
Singleton obj = Singleton.getInstance();
```

Example: Configuration manager, shared application settings.

### 2. Factory Method Pattern

Creates objects through a factory method, allowing subclasses to choose the implementation.

java

```java
interface Notification {
    void send();
}

class Email implements Notification {
    public void send() {
        System.out.println("Email sent");
    }
}

abstract class NotificationFactory {
    abstract Notification createNotification();
}

class EmailFactory extends NotificationFactory {
    public Notification createNotification() {
        return new Email();
    }
}
```

Example: Email, SMS and notification creation.

### 3. Abstract Factory Pattern

Creates families of related objects without specifying their concrete classes.

Example: Windows UI factory and Mac UI factory, each creating compatible buttons and checkboxes.

### 4. Builder Pattern

Creates complex objects step by step.

java

```java
class Employee {

    private String name;
    private int age;

    private Employee(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
    }

    static class Builder {

        private String name;
        private int age;

        Builder name(String name) {
            this.name = name;
            return this;
        }

        Builder age(int age) {
            this.age = age;
            return this;
        }

        Employee build() {
            return new Employee(this);
        }
    }
}
```

Usage:

java

```java
Employee emp = new Employee.Builder()
        .name("Rahul")
        .age(25)
        .build();
```

### 5. Prototype Pattern

Creates a new object by copying an existing object.

Example: Cloning an existing employee configuration or document template.

# 2. Structural Design Patterns (7)

These patterns deal with how classes and objects are organized.

Adapter

5 Design Patterns Every Developer need to Know | by Coding Crafts | Medium

【设计模式】第10节：结构型模式之“组合模式”-CSDN博客

| No. | Pattern | Purpose | Real-time example |
| --- | --- | --- | --- |
| 6 | Adapter | Connects incompatible interfaces | Legacy payment integration |
| 7 | Bridge | Separates abstraction from implementation | Multiple notification channels |
| 8 | Composite | Treats individual objects and groups uniformly | File and folder structure |
| 9 | Decorator | Adds functionality dynamically | Java I/O streams |
| 10 | Facade | Simplifies complex subsystems | Flight booking |
| 11 | Flyweight | Shares common objects to save memory | Text character objects |
| 12 | Proxy | Controls access to an object | Spring AOP proxies |

### 6. Adapter Pattern

Allows incompatible interfaces to work together.

Example: Integrating an old payment gateway with a new payment interface.

### 7. Bridge Pattern

Separates abstraction from implementation so both can change independently.

Example: A notification system supporting Email and SMS through different delivery implementations.

### 8. Composite Pattern

Treats individual objects and groups of objects uniformly.

Example: A folder can contain files and other folders.

### 9. Decorator Pattern

Adds additional functionality to an object without changing its original class.

Example: Java I/O streams:

java

```java
new BufferedInputStream(
    new FileInputStream("data.txt")
);
```

### 10. Facade Pattern

Provides a simple interface to a complex system.

Example: One `bookFlight()` method handles payment, booking and email services.

### 11. Flyweight Pattern

Shares common objects to reduce memory usage.

Example: Reusing character or icon objects in a large document editor.

### 12. Proxy Pattern

Provides a substitute object that controls access to the original object.

Example: Spring's transaction management and AOP proxies.

# 3. Behavioral Design Patterns (11)

These patterns deal with communication and responsibilities between objects.

重学 Java 设计模式：实战责任链模式「模拟618电商大促期间，项目上线流程多级负责人审批场景」 | 小傅哥 bugstack 虫洞栈

Simplifying Java Code with the Command Pattern | by Sašo Špacapan | Medium

Interpreter Design Pattern

| No. | Pattern | Purpose | Real-time example |
| --- | --- | --- | --- |
| 13 | Chain of Responsibility | Passes requests through handlers | Authentication filters |
| 14 | Command | Encapsulates requests as objects | Undo/redo |
| 15 | Interpreter | Defines grammar and interprets expressions | Expression evaluator |
| 16 | Iterator | Sequentially accesses elements | Collection iterator |
| 17 | Mediator | Centralizes object communication | Chat application |
| 18 | Memento | Saves and restores object state | Undo functionality |
| 19 | Observer | Notifies subscribers about changes | Event notification |
| 20 | State | Changes behavior based on object state | Order status |
| 21 | Strategy | Selects an algorithm dynamically | Payment methods |
| 22 | Template Method | Defines algorithm structure in a superclass | Data processing |
| 23 | Visitor | Adds operations without changing object structures | Document processing |

### 13. Chain of Responsibility

Passes a request through a chain of handlers.

Example: Spring Security filter chain.

### 14. Command

Encapsulates a request into an object.

Example: A button click that executes an operation or supports undo.

### 15. Interpreter

Defines and evaluates expressions according to a grammar.

Example: Mathematical expression evaluation.

### 16. Iterator

Provides a way to access elements sequentially without exposing the internal structure.

java

```java
List<String> names =
        List.of("Rahul", "Amit", "Priya");

Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

### 17. Mediator

Reduces direct communication between multiple objects by using a central mediator.

Example: Chat room coordinating communication between users.

### 18. Memento

Captures an object's state so it can be restored later.

Example: Undo functionality in a text editor.

### 19. Observer

Notifies multiple objects when an object changes state.

Example: Event listeners and notification systems.

### 20. State

Changes an object's behavior depending on its internal state.

Example: Order can be NEW, PAID, SHIPPED or DELIVERED.

### 21. Strategy

Allows selecting different algorithms at runtime.

Example: Credit Card, UPI and PayPal payment strategies.

### 22. Template Method

Defines the structure of an algorithm in a superclass while subclasses implement specific steps.

Example: Different file processing methods sharing the same workflow.

### 23. Visitor

Adds new operations to an object structure without modifying the element classes themselves.

Example: Performing different operations on document elements.

# 4. Other important Java and Spring Boot design patterns

Apart from the 23 GoF patterns, Java developers commonly use these enterprise and application architecture patterns.

| Pattern | Purpose | Example |
| --- | --- | --- |
| MVC | Separates application responsibilities | Spring MVC |
| DAO | Separates database access logic | AccountDAO |
| Repository | Provides abstraction over data access | Spring Data JPA |
| DTO | Transfers data between layers | EmployeeDTO |
| Dependency Injection | Supplies dependencies externally | Spring `@Autowired` |
| Service Layer | Contains business logic | EmployeeService |
| Unit of Work | Tracks changes for a transaction | Hibernate Session |
| Front Controller | Central entry point for requests | DispatcherServlet |
| Specification | Encapsulates business rules | Dynamic search criteria |
| Null Object | Provides a safe default object | NullLogger |

These are widely used patterns, but they are not additional members of the original GoF 23.

# 5. Most important design patterns for Spring Boot developers

Here are the patterns I recommend learning first for Java backend development.

## Priority learning roadmap

1. Singleton
   Understand Spring singleton-scoped beans.
2. Factory
   Understand object creation and implementation selection.
3. Builder
   Understand Lombok `@Builder` and complex object creation.
4. Strategy
   Understand multiple payment or notification implementations.
5. Facade
   Understand orchestration of multiple services.
6. Proxy
   Understand Spring AOP, `@Transactional` and method interception.
7. Adapter
   Understand third-party API integrations.
8. Observer
   Understand event-driven applications and Spring events.
9. Template Method
   Understand reusable processing workflows.
10. Decorator
    Understand Java I/O and dynamic behavior extension.

# 6. Design patterns used in real Spring Boot applications

| Spring Boot feature | Related pattern |
| --- | --- |
| `@Service` singleton beans | Singleton |
| `@Transactional` | Proxy |
| `ApplicationEventPublisher` | Observer |
| `DispatcherServlet` | Front Controller |
| `JpaRepository` | Repository |
| `RestTemplate` / client adapters | Adapter |
| `@Builder` (Lombok) | Builder |
| Multiple payment implementations | Strategy / Factory |
| Service orchestration | Facade |
| Servlet filters | Chain of Responsibility |

Note that these are pattern relationships, not claims that every Spring feature is implemented exclusively using that pattern.

# 7. Important interview questions

1. What are design patterns in Java?
2. Explain the three categories of GoF design patterns.
3. Difference between Factory and Abstract Factory?
4. Difference between Factory and Singleton?
5. Difference between Strategy and State?
6. Difference between Adapter and Facade?
7. Difference between Proxy and Decorator?
8. How does Spring implement Singleton?
9. How does `@Transactional` use Proxy Pattern?
10. Explain Observer Pattern with Spring Events.
11. What is the difference between Builder and Factory?
12. Which design pattern is used in Java Iterator?
13. Explain Chain of Responsibility in Spring Security.
14. What is Dependency Injection?
15. Why do we use Repository Pattern?

# 8. Practice project: Apply design patterns together

Build an e-commerce application using these patterns:

## E-commerce application

OrderController

Front Controller / MVC architecture

OrderFacade

Facade Pattern

PaymentFactory

Factory Pattern

PaymentStrategy

Strategy Pattern

OrderRepository

Repository Pattern

NotificationEvent

Observer Pattern

Database

Spring Data JPA / Hibernate

This project will help you understand how multiple patterns work together in real-world Java applications.

## 9. Test your knowledge

Java Design Patterns MCQ

0/6 answered

1. How many patterns are in the original GoF collection?

15

23

25

30

2. Which pattern ensures a single instance?

Factory

Builder

Singleton

Adapter

3. Which pattern is used by Spring's @Transactional proxy mechanism?

Observer

Proxy

Facade

Iterator

4. Which pattern allows selecting payment algorithms at runtime?

Strategy

Singleton

Composite

Memento

5. Which pattern provides a simple interface to a complex subsystem?

Factory

Adapter

Facade

Visitor

6. Which pattern is used by Java Collections to traverse elements?

Builder

Iterator

Factory

State

 Submit answers

My recommendation: Learn the 23 GoF patterns by category, but focus on implementing Factory, Strategy, Singleton, Builder, Facade, Adapter, Observer and Proxy in Spring Boot. These are particularly useful in Java backend interviews and real projects.
