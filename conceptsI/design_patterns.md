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

---
# Important Java Design Patterns Interview Questions and Answers

These are frequently asked Java, Spring Boot, and Microservices interview questions, especially for developers with experience in Core Java and Spring.

I'll explain each with:

- Simple definition
- Real-world example
- Java code where useful
- Interview-ready answer

## 1. What are Design Patterns in Java?

Design patterns are reusable solutions to commonly occurring software design problems.

They are not ready-made code or libraries. Instead, they provide a standard approach to designing maintainable, reusable, and loosely coupled applications.

Example:

Suppose we have multiple payment methods:

- Credit Card
- UPI
- PayPal

Instead of writing all payment logic inside one class, we can use the Strategy Pattern to separate payment implementations.

java

```java
interface PaymentStrategy {
    void pay(double amount);
}

class UpiPayment implements PaymentStrategy {
    public void pay(double amount) {
        System.out.println("Paid using UPI: " + amount);
    }
}

class CardPayment implements PaymentStrategy {
    public void pay(double amount) {
        System.out.println("Paid using Card: " + amount);
    }
}
```

Interview answer: Design patterns help us write flexible, reusable, maintainable, and loosely coupled code.

## 2. Explain the three categories of GoF Design Patterns.

GoF stands for Gang of Four. It refers to the four authors of the book Design Patterns: Elements of Reusable Object-Oriented Software.

There are 23 classic design patterns divided into three categories.

1. Creational

Object creation patterns

These patterns deal with how objects are created.

Examples:

- Singleton
- Factory Method
- Abstract Factory
- Builder
- Prototype

2. Structural

Class and object composition patterns

These patterns deal with how classes and objects are connected.

Examples:

- Adapter
- Decorator
- Facade
- Proxy
- Composite
- Bridge
- Flyweight

3. Behavioral

Object communication patterns

These patterns deal with communication and responsibilities between objects.

Examples:

- Strategy
- Observer
- State
- Iterator
- Command
- Template Method
- Chain of Responsibility
- Mediator
- Memento
- Visitor
- Interpreter

Interview trick: Remember:

- Creational = How objects are created.
- Structural = How objects are connected.
- Behavioral = How objects communicate.

## 3. Difference between Factory and Abstract Factory?

Both are creational design patterns.

Factory Method: Creates objects without exposing the exact object creation logic to the client.

Abstract Factory: Creates families of related objects without specifying their concrete classes.

Example:

Factory Method:

java

```java
interface Vehicle {
    void drive();
}

class Car implements Vehicle {
    public void drive() {
        System.out.println("Driving Car");
    }
}

class Bike implements Vehicle {
    public void drive() {
        System.out.println("Driving Bike");
    }
}

class VehicleFactory {
    public static Vehicle getVehicle(String type) {
        if ("car".equalsIgnoreCase(type))
            return new Car();

        if ("bike".equalsIgnoreCase(type))
            return new Bike();

        throw new IllegalArgumentException("Invalid vehicle");
    }
}
```

Abstract Factory:

java

```java
interface Button {
    void render();
}

interface Checkbox {
    void render();
}

interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

Different factories can create matching Windows or Mac UI components.

| Factory Method | Abstract Factory |
| --- | --- |
| Creates an object | Creates a family of objects |
| Focuses on one product type | Focuses on related products |
| Usually uses inheritance | Usually uses composition |
| Example: VehicleFactory | Example: WindowsUIFactory |

Interview answer: Factory Method creates a particular product, whereas Abstract Factory creates families of related products.

## 4. Difference between Factory and Singleton?

| Factory | Singleton |
| --- | --- |
| Object creation pattern | Object creation pattern |
| Creates objects | Restricts creation to one instance |
| Can create multiple objects | Provides one shared instance |
| Hides object creation logic | Controls object instance creation |
| Example: VehicleFactory | Example: ConfigurationManager |

Example:

java

```java
// Factory
class UserFactory {
    public User createUser() {
        return new User();
    }
}

// Singleton
class DatabaseConnection {
    private static final DatabaseConnection INSTANCE =
            new DatabaseConnection();

    private DatabaseConnection() {}

    public static DatabaseConnection getInstance() {
        return INSTANCE;
    }
}
```

Interview answer: Factory focuses on how objects are created, while Singleton ensures only one instance of a class is available.

## 5. Difference between Strategy and State?

Both patterns use composition and can look structurally similar, but their intentions are different.

Strategy Pattern:

- Selects an algorithm at runtime.
- The client decides which strategy to use.
- Strategies are interchangeable.

State Pattern:

- Changes object behavior based on its internal state.
- State transitions can be managed by the object itself.

Example:

Strategy: Payment processing.

java

```java
interface Payment {
    void pay();
}

class Upi implements Payment {
    public void pay() {
        System.out.println("UPI Payment");
    }
}

class Card implements Payment {
    public void pay() {
        System.out.println("Card Payment");
    }
}
```

State: Order processing.

java

```java
interface OrderState {
    void process();
}

class PendingState implements OrderState {
    public void process() {
        System.out.println("Order is pending");
    }
}

class DeliveredState implements OrderState {
    public void process() {
        System.out.println("Order delivered");
    }
}
```

| Strategy | State |
| --- | --- |
| Changes algorithm | Changes behavior based on state |
| Client selects strategy | State transition drives behavior |
| Focuses on what algorithm to use | Focuses on current object state |
| Payment methods | Order lifecycle |

Interview answer: Strategy changes an object's algorithm, whereas State changes its behavior according to its internal state.

## 6. Difference between Adapter and Facade?

Both are structural design patterns.

Adapter Pattern: Makes incompatible interfaces work together.

Facade Pattern: Provides a simplified interface to a complex subsystem.

Example:

Adapter:

java

```java
class OldPaymentGateway {
    void makePayment() {
        System.out.println("Old payment system");
    }
}

interface PaymentProcessor {
    void pay();
}

class PaymentAdapter implements PaymentProcessor {

    private OldPaymentGateway gateway =
            new OldPaymentGateway();

    public void pay() {
        gateway.makePayment();
    }
}
```

Facade:

java

```java
class OrderFacade {

    public void placeOrder() {
        System.out.println("Validate Order");
        System.out.println("Process Payment");
        System.out.println("Arrange Delivery");
    }
}
```

| Adapter | Facade |
| --- | --- |
| Converts one interface into another | Simplifies complex interfaces |
| Focuses on compatibility | Focuses on simplicity |
| Works with incompatible systems | Hides subsystem complexity |
| Example: Legacy API integration | Example: Order processing |

Interview answer: Adapter helps incompatible interfaces communicate, while Facade provides a simplified entry point to a complex system.

## 7. Difference between Proxy and Decorator?

Both are structural patterns and often wrap another object.

Proxy Pattern: Controls access to the original object.

Decorator Pattern: Adds additional functionality to an existing object without modifying its original implementation.

Example:

Proxy:

java

```java
interface Database {
    void connect();
}

class RealDatabase implements Database {
    public void connect() {
        System.out.println("Connecting to database");
    }
}

class DatabaseProxy implements Database {

    private RealDatabase database =
            new RealDatabase();

    public void connect() {
        System.out.println("Checking authorization");
        database.connect();
    }
}
```

Decorator:

java

```java
interface Coffee {
    double cost();
}

class SimpleCoffee implements Coffee {
    public double cost() {
        return 50;
    }
}

class MilkDecorator implements Coffee {

    private Coffee coffee;

    MilkDecorator(Coffee coffee) {
        this.coffee = coffee;
    }

    public double cost() {
        return coffee.cost() + 10;
    }
}
```

| Proxy | Decorator |
| --- | --- |
| Controls access | Adds functionality |
| Focuses on access management | Focuses on extending behavior |
| Can implement lazy loading | Can add logging, compression, etc. |
| Spring AOP proxy | Java I/O streams |

Interview answer: Proxy controls access to an object, whereas Decorator adds new responsibilities to an object.

## 8. How does Spring implement Singleton?

Spring uses the Singleton pattern through its IoC container.

By default, Spring beans have singleton scope.

It means Spring creates one shared bean instance per bean definition per IoC container.

Example:

java

```java
@Service
public class UserService {

    public void getUser() {
        System.out.println("Fetching user");
    }
}
```

Inject it into two classes:

java

```java
@Component
class UserController {

    @Autowired
    private UserService userService;
}

@Component
class UserManager {

    @Autowired
    private UserService userService;
}
```

Both classes normally receive the same `UserService` bean instance.

Important points:

- Singleton is the default Spring bean scope.
- Spring manages the bean lifecycle.
- Singleton scope is per Spring container.
- It is not necessarily JVM-wide.
- Singleton beans are not automatically thread-safe.

Interview answer: Spring implements Singleton using its IoC container. It maintains one shared bean instance per bean definition within a container and returns that instance whenever the bean is requested.

## 9. How does @Transactional use Proxy Pattern?

This is one of the most important Spring interview questions.

Spring uses AOP proxies to implement declarative transaction management.

When we annotate a method with `@Transactional`, Spring creates or uses a proxy around the target bean.

The proxy manages transaction operations.

How @Transactional works

Client calls service method

Spring AOP Proxy

Begins transaction

Actual Service Method

Executes business logic

Proxy completes transaction

Commit on success or rollback when applicable

Example:

java

```java
@Service
public class AccountService {

    @Transactional
    public void transferMoney() {
        debitAccount();
        creditAccount();
    }
}
```

What happens internally?

1. Client calls the Spring-managed bean.
2. The proxy intercepts the method call.
3. Spring transaction infrastructure starts or joins a transaction.
4. The actual method executes.
5. On successful completion, the transaction is committed.
6. On a qualifying exception, the transaction is rolled back.

Important interview points:

- By default, Spring rolls back for unchecked exceptions (`RuntimeException` and `Error`), not all checked exceptions.
- Self-invocation generally bypasses proxy-based transaction interception.
- The method should be called through the Spring-managed proxy.
- Spring can use JDK dynamic proxies or CGLIB proxies.

Interview answer: Spring implements `@Transactional` using AOP Proxy Pattern. The proxy intercepts method calls and manages transaction creation, commit, and rollback around the actual business method.

## 10. Explain Observer Pattern with Spring Events.

Observer Pattern is a behavioral design pattern.

It defines a one-to-many relationship between objects. When one object changes its state or publishes an event, interested observers receive notifications.

Spring provides event handling through:

- `ApplicationEventPublisher`
- `@EventListener`
- `ApplicationEvent`

Example:

Step 1: Create an event

java

```java
public class OrderCreatedEvent {

    private final Long orderId;

    public OrderCreatedEvent(Long orderId) {
        this.orderId = orderId;
    }

    public Long getOrderId() {
        return orderId;
    }
}
```

Step 2: Publish the event

java

```java
@Service
public class OrderService {

    @Autowired
    private ApplicationEventPublisher publisher;

    public void createOrder() {

        System.out.println("Order Created");

        publisher.publishEvent(
            new OrderCreatedEvent(101L)
        );
    }
}
```

Step 3: Listen to the event

java

```java
@Component
public class EmailListener {

    @EventListener
    public void sendEmail(OrderCreatedEvent event) {

        System.out.println(
            "Sending email for order: "
            + event.getOrderId()
        );
    }
}
```

Flow:

OrderService

Publishes OrderCreatedEvent

ApplicationEventPublisher

EmailListener

Send email

SMSListener

Send SMS

Real-world example: After creating an order, we can publish an event. Multiple listeners can independently perform email notification, SMS notification, and audit logging.

Interview answer: Spring Events implement the Observer Pattern. A publisher publishes events, and registered listeners receive notifications without tightly coupling the publisher to the listeners.

## 11. Difference between Builder and Factory?

Both are creational patterns, but they solve different problems.

Factory: Creates an object without exposing the creation logic.

Builder: Constructs complex objects step by step.

Example:

Factory:

java

```java
class NotificationFactory {

    public static Notification create(String type) {

        if ("email".equalsIgnoreCase(type)) {
            return new EmailNotification();
        }

        if ("sms".equalsIgnoreCase(type)) {
            return new SmsNotification();
        }

        throw new IllegalArgumentException();
    }
}
```

Builder:

java

```java
class Employee {

    private String name;
    private int age;
    private String department;

    private Employee(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
        this.department = builder.department;
    }

    static class Builder {

        private String name;
        private int age;
        private String department;

        Builder name(String name) {
            this.name = name;
            return this;
        }

        Builder age(int age) {
            this.age = age;
            return this;
        }

        Builder department(String department) {
            this.department = department;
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
Employee employee = new Employee.Builder()
        .name("Rahul")
        .age(25)
        .department("IT")
        .build();
```

| Factory | Builder |
| --- | --- |
| Focuses on object creation choice | Focuses on step-by-step construction |
| Hides creation logic | Controls construction process |
| Useful for selecting implementations | Useful for complex objects |
| Example: NotificationFactory | Example: Employee.Builder |

Interview answer: Factory decides which object to create, whereas Builder controls how a complex object is constructed.

## 12. Which design pattern is used in Java Iterator?

Java Iterator uses the Iterator Pattern, a behavioral design pattern.

It provides a standard way to access elements of a collection sequentially without exposing the collection's internal structure.

Example:

java

```java
List<String> names = Arrays.asList(
    "Rahul", "Amit", "Priya"
);

Iterator<String> iterator = names.iterator();

while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Important methods:

- `hasNext()` – Checks whether another element exists.
- `next()` – Returns the next element.
- `remove()` – Removes the current element where supported.

Interview answer: Java Iterator implements the Iterator Pattern by providing a standard interface to traverse collections independently of their internal implementation.

## 13. Explain Chain of Responsibility in Spring Security.

Chain of Responsibility is a behavioral design pattern.

It passes a request through multiple handlers. Each handler gets an opportunity to process the request.

Spring Security uses a filter chain to process HTTP requests.

Example flow:

HTTP Request

SecurityContextHolderFilter

UsernamePasswordAuthenticationFilter

BasicAuthenticationFilter

AuthorizationFilter

Controller / Application

Each filter has a specific responsibility.

For example:

- Authentication filter validates credentials.
- Authorization filter checks access permissions.
- Security context filter manages security context.

If authentication or authorization fails, the request may be rejected before reaching the controller.

Example configuration:

java

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http) throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());

        return http.build();
    }
}
```

Interview answer: Spring Security uses Chain of Responsibility through its Security Filter Chain. Each filter processes a particular security responsibility and can continue the request to the next filter or stop processing it.

## 14. What is Dependency Injection?

Dependency Injection (DI) is a design principle in which an object's dependencies are provided externally instead of the object creating them itself.

It is an implementation of Inversion of Control (IoC).

Without Dependency Injection:

java

```java
class UserService {

    private UserRepository repository =
            new UserRepository();
}
```

Problem:

- Tight coupling.
- Difficult to test.
- Difficult to replace implementations.

With Dependency Injection:

java

```java
@Repository
class UserRepository {
    public void save() {
        System.out.println("User saved");
    }
}

@Service
class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

Spring automatically injects the dependency through the constructor.

### Types of Dependency Injection

1. Constructor Injection – Dependencies provided through constructors.
2. Setter Injection – Dependencies provided through setter methods.
3. Field Injection – Dependencies injected directly into fields.

Recommended: Constructor Injection because it supports immutability, mandatory dependencies, and easier unit testing.

Interview answer: Dependency Injection is a technique where the Spring IoC container creates objects and supplies their required dependencies, reducing tight coupling and improving testability.

## 15. Why do we use Repository Pattern?

Repository Pattern separates data access logic from business logic.

It provides an abstraction between the service layer and the database.

Without Repository Pattern:

java

```java
@Service
class UserService {

    public void saveUser() {

        // Database connection
        // SQL query
        // Result processing
    }
}
```

Problem:

- Business logic is mixed with database logic.
- Difficult to maintain.
- Difficult to test.
- Database implementation becomes tightly coupled.

With Repository Pattern:

java

```java
@Repository
public interface UserRepository
        extends JpaRepository<User, Long> {
}
```

Service:

java

```java
@Service
public class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    public User saveUser(User user) {
        return repository.save(user);
    }
}
```

### Benefits of Repository Pattern

- Separates business logic from data access logic.
- Improves maintainability.
- Makes unit testing easier.
- Provides a consistent data access abstraction.
- Reduces database implementation dependency.

Interview answer: Repository Pattern abstracts database operations and separates persistence logic from business logic. In Spring Data JPA, repositories provide ready-made CRUD operations and query methods.

# Quick Revision: All 15 Questions

This table is useful for last-minute interview preparation.

| Question | Pattern / Concept |
| --- | --- |
| 1. Design Patterns | Reusable design solutions |
| 2. GoF Categories | Creational, Structural, Behavioral |
| 3. Factory vs Abstract Factory | Single product vs product family |
| 4. Factory vs Singleton | Object creation vs one shared instance |
| 5. Strategy vs State | Algorithm vs internal state |
| 6. Adapter vs Facade | Compatibility vs simplification |
| 7. Proxy vs Decorator | Access control vs added functionality |
| 8. Spring Singleton | IoC Container |
| 9. @Transactional | Proxy + AOP |
| 10. Spring Events | Observer |
| 11. Builder vs Factory | Step-by-step construction vs object selection |
| 12. Java Iterator | Iterator |
| 13. Spring Security | Chain of Responsibility |
| 14. Dependency Injection | IoC |
| 15. Repository Pattern | Data access abstraction |

# Bonus: Test Your Interview Preparation

Try answering these questions without looking at the explanations.

Java Design Patterns Quiz

0/7 answered

1. Which design pattern does Spring use internally for @Transactional?

Observer

Proxy

Builder

Adapter

2. Which pattern creates families of related objects?

Factory Method

Singleton

Abstract Factory

Decorator

3. Which pattern is used by Java Iterator?

Iterator

Strategy

State

Facade

4. Which pattern is used in Spring Security filters?

Builder

Chain of Responsibility

Prototype

Adapter

5. What is the default scope of a Spring bean?

Prototype

Request

Session

Singleton

6. Which pattern adds functionality to an existing object?

Proxy

Decorator

Factory

Observer

7. Which injection is generally recommended in Spring?

Field Injection

Constructor Injection

Static Injection

Manual Injection

 Submit answers

My interview preparation recommendation: Pay special attention to Factory vs Abstract Factory, Strategy vs State, Proxy vs Decorator, Spring Singleton, `@Transactional` Proxy, Spring Events, and Spring Security Filter Chain. These topics are particularly useful in Java Spring Boot interviews.
