## OLID Principles in Java – Complete Explanation with Real-World Examples
SOLID is a set of five object-oriented design principles that help developers write Java applications that are:

- Easy to maintain.
- Easy to extend.
- Easy to test.
- Reusable.
- Less tightly coupled.
- Flexible when business requirements change.

SOLID is especially important when building applications using Java, Spring Boot, REST APIs, Hibernate, and microservices.

Let's understand each principle with:

- What it means.
- Why it is needed.
- A bad Java implementation.
- A good Java implementation.
- A real-world example.

## Common interview questions.

### 1. S – Single Responsibility Principle (SRP)
One class = One responsibility
### What is SRP?
A class should have only one reason to change.

In simple words:

- A class should perform one specific responsibility instead of handling multiple unrelated responsibilities.

For example, consider an e-commerce application.

We have an Order class that performs three operations:

- Calculates the order amount.
- Saves the order into the database.
- Sends an email to the customer.

This class has three different responsibilities.

If the email functionality changes, we need to modify the Order class.

If database logic changes, we again need to modify the same class.

This violates SRP.

- Bad example – Violating SRP

```java
public class Order {

    public void calculateTotal() {
        System.out.println("Calculating order total");
    }

    public void saveToDatabase() {
        System.out.println("Saving order to database");
    }

    public void sendEmail() {
        System.out.println("Sending order confirmation email");
    }
}
```
### What is wrong here?

The Order class is responsible for:

- Business logic.
- Database operations.
- Email communication.

These responsibilities can change independently.

Therefore, this class has multiple reasons to change.

### Good example – Following SRP
Separate responsibilities into different classes.

### 1. Order class – Represents order data


```java
public class Order {

    private int orderId;
    private double amount;

    public Order(int orderId, double amount) {
        this.orderId = orderId;
        this.amount = amount;
    }

    public int getOrderId() {
        return orderId;
    }

    public double getAmount() {
        return amount;
    }
}
```
### 2. OrderService – Handles business logic


```java
public class OrderService {

    public double calculateTotal(Order order) {

        double tax = order.getAmount() * 0.18;

        return order.getAmount() + tax;
    }
}
```
### 3. OrderRepository – Handles database operations


```java
public class OrderRepository {

    public void save(Order order) {

        System.out.println(
            "Saving order to database: " + order.getOrderId()
        );
    }
}
```
4. EmailService – Handles email operations


```java
public class EmailService {

    public void sendEmail(String email) {

        System.out.println(
            "Sending confirmation email to: " + email
        );
    }
}
```
5. Main class – Uses these classes


```java
public class Main {

    public static void main(String[] args) {

        Order order = new Order(101, 1000);

        OrderService orderService = new OrderService();

        OrderRepository repository = new OrderRepository();

        EmailService emailService = new EmailService();

        double total = orderService.calculateTotal(order);

        repository.save(order);

        emailService.sendEmail("user@gmail.com");

        System.out.println("Total Amount: " + total);
    }
}
```
How does this follow SRP?
Class

Responsibility

Order

Stores order information

OrderService

Business logic

OrderRepository

Database operations

EmailService

Email communication

Now, if the database implementation changes, we modify OrderRepository.

If email functionality changes, we modify EmailService.

We don't need to modify unrelated classes.

### SRP in Spring Boot
In a Spring Boot application, we commonly organize classes like this:

OrderController

Handles HTTP requests and responses

OrderService

Handles business logic

OrderRepository

Handles database operations

OrderDTO

Represents API request/response data

Example:


```java
@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public String createOrder(@RequestBody OrderDTO dto) {

        orderService.createOrder(dto);

        return "Order created successfully";
    }
}
```
Here:

Controller doesn't contain business logic.

Service doesn't directly handle HTTP requests.

Repository doesn't contain business logic.

DTO doesn't perform database operations.

Interview answer: SRP means a class should have only one reason to change. We achieve this by separating responsibilities into different classes, such as Controller, Service, Repository, and DTO.

### 2. O – Open/Closed Principle (OCP)
Open for extension, closed for modification
### What is OCP?
Software entities such as classes, modules, and methods should be:

Open for extension: We should be able to add new functionality.

Closed for modification: We should avoid changing existing, tested code whenever new functionality is added.

In simple words:

When new requirements come, we should be able to add new functionality without repeatedly modifying existing code.

### Real-world example
Consider a payment application.

Initially, the application supports:

- Credit Card Payment.

Later, the business wants to support:

Debit Card Payment.

UPI Payment.

PayPal Payment.

Let's see how we can implement this.

- Bad example – Violating OCP

```java
public class PaymentService {

    public void pay(String paymentType) {

        if (paymentType.equals("CREDIT_CARD")) {

            System.out.println("Processing credit card payment");

        } else if (paymentType.equals("UPI")) {

            System.out.println("Processing UPI payment");

        } else if (paymentType.equals("PAYPAL")) {

            System.out.println("Processing PayPal payment");
        }
    }
}
```
### What is the problem?

Suppose tomorrow we want to introduce Google Pay.

We need to modify the existing PaymentService class and add another condition.


```java
else if (paymentType.equals("GOOGLE_PAY")) {
    System.out.println("Processing Google Pay");
}
```
Every time a new payment method is introduced, we modify the same class.

This violates OCP.

- Good example – Following OCP
Instead of using multiple if-else conditions, use an interface.

### Step 1: Create a Payment interface


```java
public interface Payment {

    void pay(double amount);
}
```
### Step 2: Implement CreditCardPayment


```java
public class CreditCardPayment implements Payment {

    @Override
    public void pay(double amount) {

        System.out.println(
            "Credit Card Payment: " + amount
        );
    }
}
```
### Step 3: Implement UpiPayment


```java
public class UpiPayment implements Payment {

    @Override
    public void pay(double amount) {

        System.out.println(
            "UPI Payment: " + amount
        );
    }
}
```
### Step 4: Implement PayPalPayment


```java
public class PayPalPayment implements Payment {

    @Override
    public void pay(double amount) {

        System.out.println(
            "PayPal Payment: " + amount
        );
    }
}
```
### Step 5: Create PaymentService


```java
public class PaymentService {

    public void processPayment(
            Payment payment,
            double amount) {

        payment.pay(amount);
    }
}
```
### Step 6: Execute


```java
public class Main {

    public static void main(String[] args) {

        PaymentService service = new PaymentService();

        Payment creditCard = new CreditCardPayment();

        Payment upi = new UpiPayment();

        Payment paypal = new PayPalPayment();

        service.processPayment(creditCard, 1000);

        service.processPayment(upi, 2000);

        service.processPayment(paypal, 3000);
    }
}
```
Output:


```text
Credit Card Payment: 1000.0
UPI Payment: 2000.0
PayPal Payment: 3000.0
```
Now imagine we want to add Google Pay.

We simply create another implementation.


```java
public class GooglePayPayment implements Payment {

    @Override
    public void pay(double amount) {

        System.out.println(
            "Google Pay Payment: " + amount
        );
    }
}
``````
We don't need to modify PaymentService.

OCP achieved
How does OCP work internally?
Payment Interface

Common abstraction

CreditCardPayment

UpiPayment

PayPalPayment

GooglePayPayment

New
New implementations can be added without changing PaymentService.

### OCP in Spring Boot
Spring Boot uses interfaces and dependency injection to make this design practical.

For example:


```java
public interface NotificationService {

    void sendNotification(String message);
}
```
Different implementations:


```java
@Service
public class EmailNotificationService
        implements NotificationService {

    public void sendNotification(String message) {
        System.out.println("Email: " + message);
    }
}
```
```java
@Service
public class SmsNotificationService
        implements NotificationService {

    public void sendNotification(String message) {
        System.out.println("SMS: " + message);
    }
}
```
In a real application, we also need a strategy for selecting the correct implementation, such as Spring qualifiers or a strategy registry.

Interview answer: OCP means we should be able to introduce new functionality by adding new classes or implementations instead of repeatedly modifying existing tested code.

### 3. L – Liskov Substitution Principle (LSP)
Child should be replaceable with parent
### What is LSP?
Objects of a parent class should be replaceable with objects of its child classes without breaking the expected behavior of the application.

In simple words:

If class B extends class A, then wherever we use class A, we should be able to use class B without unexpected errors or incorrect behavior.

This principle is related to inheritance and polymorphism.

### Real-world example
Consider a bird application.

We create a parent class called Bird.


```java
public class Bird {

    public void fly() {

        System.out.println("Bird is flying");
    }
}
```
Now create two child classes:

Sparrow.

Penguin.


```java
public class Sparrow extends Bird {

}
```

```java
public class Penguin extends Bird {

    @Override
    public void fly() {

        throw new UnsupportedOperationException(
            "Penguins cannot fly"
        );
    }
}
```
Now consider this method:


```java
public class BirdService {

    public void makeBirdFly(Bird bird) {

        bird.fly();
    }
}
```
Execute:


```java
public class Main {

    public static void main(String[] args) {

        BirdService service = new BirdService();

        Bird sparrow = new Sparrow();

        Bird penguin = new Penguin();

        service.makeBirdFly(sparrow);

        service.makeBirdFly(penguin);
    }
}
```
Output:


```text
Bird is flying

Exception in thread "main"
UnsupportedOperationException:
Penguins cannot fly
```
### What is the problem?

The BirdService expects every Bird to be able to fly.

But Penguin cannot fly.

Although Penguin extends Bird, it cannot properly replace Bird in this particular operation.

This violates LSP.

### Good example – Following LSP
We should design our inheritance hierarchy according to actual behavior.

Instead of putting the fly() method in the parent class, create a separate interface for flying birds.

### Step 1: Create Bird class


```java
public abstract class Bird {

    public abstract void eat();
}
```
### Step 2: Create Flyable interface


```java
public interface Flyable {

    void fly();
}
```
### Step 3: Create Sparrow


```java
public class Sparrow extends Bird
        implements Flyable {

    @Override
    public void eat() {

        System.out.println("Sparrow is eating");
    }

    @Override
    public void fly() {

        System.out.println("Sparrow is flying");
    }
}
```
### Step 4: Create Penguin


```java
public class Penguin extends Bird {

    @Override
    public void eat() {

        System.out.println("Penguin is eating");
    }
}
```
### Step 5: Create BirdService


```java
public class BirdService {

    public void feedBird(Bird bird) {

        bird.eat();
    }

    public void makeBirdFly(Flyable bird) {

        bird.fly();
    }
}
```
### Step 6: Execute


```java
public class Main {

    public static void main(String[] args) {

        BirdService service = new BirdService();

        Sparrow sparrow = new Sparrow();

        Penguin penguin = new Penguin();

        service.feedBird(sparrow);

        service.feedBird(penguin);

        service.makeBirdFly(sparrow);
    }
}
```
Output:


```text
Sparrow is eating
Penguin is eating
Sparrow is flying
```
Now:

Both Sparrow and Penguin can be treated as Bird.

Only flying birds implement Flyable.

We don't force Penguin to implement flying behavior.

The application doesn't break when using Penguin as a Bird.

### LSP achieved
Another real-world example: Payment processing
Suppose we have a parent class:


```java
public class Payment {

    public void refund() {
        System.out.println("Refund processed");
    }
}
```
Now imagine we create a NonRefundablePayment child class that throws an exception when refund() is called.

That child class cannot safely replace the parent wherever refunds are expected.

A better design is:


```java
public interface Payment {
    void pay(double amount);
}
```

```java
public interface Refundable {
    void refund(double amount);
}
```
Now only payment types that genuinely support refunds implement Refundable.

### Important LSP concept
LSP is not simply about whether a class compiles or whether inheritance works.

It is about preserving the behavioral contract of the parent type.

A child class should not:

Throw unexpected exceptions for valid parent operations.

Break expected behavior.

Strengthen preconditions unexpectedly.

Weaken postconditions.

Violate the invariants of the parent class.

Interview answer: LSP means a child class should be usable wherever its parent class is expected without changing the correctness of the application. We should design inheritance based on compatible behavior.

### 4. I – Interface Segregation Principle (ISP)
Small and specific interfaces
### What is ISP?
A class should not be forced to implement methods that it does not need.

In simple words:

Instead of creating one large interface containing many unrelated methods, create multiple smaller interfaces based on specific responsibilities.

### Real-world example
Consider a machine application.

We have different machines:

Printer.

Scanner.

Photocopier.

A printer can print documents.

A scanner can scan documents.

A photocopier can print and scan documents.

Let's see a bad implementation.

### Bad example – Violating ISP
Create one large interface:


```java
public interface Machine {

    void print();

    void scan();

    void fax();
}
```
Now implement a simple printer:


```java
public class Printer implements Machine {

    @Override
    public void print() {

        System.out.println("Printing document");
    }

    @Override
    public void scan() {

        throw new UnsupportedOperationException(
            "Printer cannot scan"
        );
    }

    @Override
    public void fax() {

        throw new UnsupportedOperationException(
            "Printer cannot fax"
        );
    }
}
```
### What is the problem?

Our simple printer only supports printing.

But because it implements the Machine interface, it is forced to implement:

print()

scan()

fax()

This violates ISP.

### Good example – Following ISP
Divide the large interface into smaller interfaces.

Step 1: Create Print interface


```java
public interface Print {

    void print();
}
```
Step 2: Create Scan interface


```java
public interface Scan {

    void scan();
}
```
### Step 3: Create Fax interface


```java
public interface Fax {

    void fax();
}
```
### Step 4: Implement SimplePrinter


```java
public class SimplePrinter implements Print {

    @Override
    public void print() {

        System.out.println("Printing document");
    }
}
```
### Step 5: Implement Scanner


```java
public class DocumentScanner implements Scan {

    @Override
    public void scan() {

        System.out.println("Scanning document");
    }
}
```
### Step 6: Implement MultiFunctionPrinter


```java
public class MultiFunctionPrinter
        implements Print, Scan, Fax {

    @Override
    public void print() {

        System.out.println("Printing document");
    }

    @Override
    public void scan() {

        System.out.println("Scanning document");
    }

    @Override
    public void fax() {

        System.out.println("Sending fax");
    }
}
```
### How does this follow ISP?
Class

Implemented interfaces

SimplePrinter

Print

DocumentScanner

Scan

MultiFunctionPrinter

Print, Scan, Fax

Each class implements only the functionality it actually supports.

ISP achieved
### Difference between SRP and ISP
This is a common interview question.

SRP

ISP

Focuses on classes

Focuses on interfaces

One class should have one responsibility

Interfaces should contain focused methods

Avoids multiple reasons to change

Avoids forcing unnecessary implementations

Separates class responsibilities

Separates interface contracts

Interview answer: ISP states that clients should not depend on methods they don't use. We achieve this by splitting large interfaces into smaller, more specific interfaces.

### 5. D – Dependency Inversion Principle (DIP)
Depend on abstractions, not concrete classes
### What is DIP?
High-level modules should not depend directly on low-level modules.

Both should depend on abstractions.

In simple words:

Instead of tightly coupling one class to another concrete class, use interfaces or abstractions between them.

This makes applications flexible and easier to test.

### Real-world example
Consider an e-commerce application.

An OrderService needs to send notifications after placing an order.

Initially, it uses email notifications.

Later, the business wants SMS notifications.

Let's understand the problem.

### Bad example – Violating DIP

```java
public class EmailService {

    public void sendEmail(String message) {

        System.out.println(
            "Sending email: " + message
        );
    }
}
```
Now OrderService directly creates an EmailService object.


```java
public class OrderService {

    private EmailService emailService =
            new EmailService();

    public void placeOrder() {

        System.out.println("Order placed");

        emailService.sendEmail(
            "Your order has been placed"
        );
    }
}
```
### What is the problem?

OrderService directly depends on EmailService.

If tomorrow we want SMS notifications, we need to modify OrderService.


```java
private SmsService smsService = new SmsService();
```
This creates tight coupling.

The high-level business logic is directly dependent on a low-level implementation.

This violates DIP.

### Good example – Following DIP
Use an abstraction (interface).

### Step 1: Create Notification interface


```java
public interface Notification {

    void send(String message);
}
```
### Step 2: Create EmailService


```java
public class EmailService implements Notification {

    @Override
    public void send(String message) {

        System.out.println(
            "Sending email: " + message
        );
    }
}
```
### Step 3: Create SmsService


```java
public class SmsService implements Notification {

    @Override
    public void send(String message) {

        System.out.println(
            "Sending SMS: " + message
        );
    }
}
```
### Step 4: Modify OrderService


```java
public class OrderService {

    private final Notification notification;

    public OrderService(Notification notification) {

        this.notification = notification;
    }

    public void placeOrder() {

        System.out.println("Order placed successfully");

        notification.send(
            "Your order has been placed"
        );
    }
}
```
Notice this constructor:


```java
public OrderService(Notification notification)
```
We are passing an interface instead of creating a concrete object inside OrderService.

### Step 5: Execute


```java
public class Main {

    public static void main(String[] args) {

        Notification email = new EmailService();

        OrderService orderService =
                new OrderService(email);

        orderService.placeOrder();
    }
}
```
Output:


```text
Order placed successfully
Sending email: Your order has been placed
```
Now, if we want SMS notifications:


```java
Notification sms = new SmsService();

OrderService orderService =
        new OrderService(sms);

orderService.placeOrder();
```
We don't need to modify OrderService.

DIP achieved
DIP in Spring Boot – Dependency Injection
Spring Boot makes this approach easier through Dependency Injection.

For example:


```java
public interface NotificationService {

    void send(String message);
}
```
Implementation:


```java
@Service
public class EmailNotificationService
        implements NotificationService {

    @Override
    public void send(String message) {

        System.out.println("Email: " + message);
    }
}
```
Service class:


```java
@Service
public class OrderService {

    private final NotificationService notificationService;

    public OrderService(
            NotificationService notificationService) {

        this.notificationService = notificationService;
    }

    public void placeOrder() {

        System.out.println("Order placed");

        notificationService.send(
            "Order confirmation"
        );
    }
}
```
Spring automatically injects the implementation into the constructor when there is a single candidate bean.

If multiple implementations exist, use @Qualifier or another selection strategy.

DIP vs Dependency Injection
These two concepts are related but not identical.

DIP

Dependency Injection

A design principle

A design pattern/technique

Encourages dependency on abstractions

Supplies dependencies from outside

Reduces tight coupling

Helps achieve loose coupling

Part of SOLID

Commonly used to implement DIP

Interview answer: DIP means high-level business logic should depend on abstractions rather than concrete implementations. In Java, we commonly achieve this using interfaces and constructor injection.

### 6. All Five SOLID Principles – Quick Comparison
Let's take an e-commerce application as an example.

Principle

Main idea

Java example

SRP

One responsibility per class

OrderService, OrderRepository

OCP

Extend without modifying existing code

Payment interface

LSP

Child should safely replace parent

Bird and Flyable

ISP

Small, focused interfaces

Print, Scan, Fax

DIP

Depend on abstractions

Notification interface

### How SOLID principles work together
Let's understand using one practical example: an online payment application.

Online payment architecture
PaymentController

Receives REST API requests

PaymentService

Contains payment business logic

Payment Interface

Abstraction used by PaymentService

Credit Card

UPI

PayPal

### Where do SOLID principles apply?

- SRP: Controller, Service, and Repository have separate responsibilities.
- OCP: Add new payment implementations without modifying PaymentService.
- LSP: Every Payment implementation must respect the Payment contract.
- ISP: Keep payment-related interfaces focused instead of creating one huge interface.
- DIP: PaymentService depends on the Payment interface, not a concrete payment class.

### 7. SOLID Interview Questions and Answers
Here are some frequently asked questions for Java developer interviews.

### Q1. What is SOLID?

SOLID is a collection of five object-oriented design principles that help us create maintainable, flexible, extensible, and loosely coupled software.

### Q2. What is the difference between SRP and OCP?

SRP focuses on separating responsibilities.

OCP focuses on extending functionality without modifying existing code unnecessarily.

### Q3. What is the difference between OCP and DIP?

OCP focuses on adding new functionality without changing existing code.

DIP focuses on reducing coupling by depending on abstractions.

### Q4. Is inheritance mandatory for LSP?

LSP is most commonly discussed with inheritance, but the underlying principle applies to subtypes in general, including interface implementations.

### Q5. Can a Java class implement multiple interfaces?

Yes. Java supports multiple interface
