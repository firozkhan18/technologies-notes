# Facade Design Pattern in Java

The Facade Pattern is a structural design pattern that provides a simple interface to access a complex system of classes or services.

In simple words:

Facade Pattern hides the complexity of multiple classes and provides a single entry point to the client.

It is commonly used in Java, Spring Boot, microservices, and enterprise applications.

## 1. Real-time example

Imagine you are booking a flight ticket.

To book a flight, multiple operations are required:

1. Check flight availability.
2. Make payment.
3. Generate ticket.
4. Send confirmation email.

Without Facade Pattern, the client needs to call every service separately.

With Facade Pattern, the client calls only one method: `bookFlight()`.

Facade Pattern: Definition, UML-Klassendiagramm, Beispiele - IONOS

[ionos.de](<https://www.ionos.de/digitalguide/websites/web-entwicklung/was-ist-das-facade-pattern/?utm_source=chatgpt.com>)

## 2. Java example without Facade Pattern

java

```java
class FlightService {

    public void checkAvailability() {
        System.out.println("Flight availability checked");
    }
}

class PaymentService {

    public void makePayment() {
        System.out.println("Payment completed");
    }
}

class TicketService {

    public void generateTicket() {
        System.out.println("Ticket generated");
    }
}

class EmailService {

    public void sendEmail() {
        System.out.println("Confirmation email sent");
    }
}

public class Main {

    public static void main(String[] args) {

        FlightService flight = new FlightService();
        PaymentService payment = new PaymentService();
        TicketService ticket = new TicketService();
        EmailService email = new EmailService();

        flight.checkAvailability();
        payment.makePayment();
        ticket.generateTicket();
        email.sendEmail();
    }
}
```

Problem:

- Client knows about all four classes.
- Client manages the complete workflow.
- If the workflow changes, client code also needs changes.

## 3. Java example with Facade Pattern

Now create one facade class that handles all operations.

### Step 1: Flight Service

java

```java
public class FlightService {

    public void checkAvailability() {
        System.out.println("Flight availability checked");
    }
}
```

### Step 2: Payment Service

java

```java
public class PaymentService {

    public void makePayment() {
        System.out.println("Payment completed");
    }
}
```

### Step 3: Ticket Service

java

```java
public class TicketService {

    public void generateTicket() {
        System.out.println("Ticket generated");
    }
}
```

### Step 4: Email Service

java

```java
public class EmailService {

    public void sendEmail() {
        System.out.println("Confirmation email sent");
    }
}
```

### Step 5: Create Facade Class

`FlightBookingFacade.java`

java

```java
public class FlightBookingFacade {

    private FlightService flightService;
    private PaymentService paymentService;
    private TicketService ticketService;
    private EmailService emailService;

    public FlightBookingFacade() {

        flightService = new FlightService();
        paymentService = new PaymentService();
        ticketService = new TicketService();
        emailService = new EmailService();
    }

    public void bookFlight() {

        flightService.checkAvailability();

        paymentService.makePayment();

        ticketService.generateTicket();

        emailService.sendEmail();

        System.out.println("Flight booking completed!");
    }
}
```

### Step 6: Main Class

java

```java
public class Main {

    public static void main(String[] args) {

        FlightBookingFacade facade =
                new FlightBookingFacade();

        facade.bookFlight();
    }
}
```

### Output

text

```text
Flight availability checked
Payment completed
Ticket generated
Confirmation email sent
Flight booking completed!
```

Main benefitThe client only calls:

java

```java
facade.bookFlight();
```

It doesn't need to know how the internal services work.

## 4. Facade Pattern architecture

Client

Main application

FlightBookingFacade

Single entry point

FlightService

PaymentService

TicketService

EmailService

## 5. Facade Pattern in Spring Boot

In Spring Boot, a facade can combine multiple services into one business operation.

Example:

`OrderFacade.java`

java

```java
@Service
public class OrderFacade {

    private final OrderService orderService;
    private final PaymentService paymentService;
    private final InventoryService inventoryService;
    private final EmailService emailService;

    public OrderFacade(
            OrderService orderService,
            PaymentService paymentService,
            InventoryService inventoryService,
            EmailService emailService) {

        this.orderService = orderService;
        this.paymentService = paymentService;
        this.inventoryService = inventoryService;
        this.emailService = emailService;
    }

    public String placeOrder(Long productId) {

        inventoryService.checkStock(productId);

        paymentService.processPayment();

        orderService.createOrder(productId);

        emailService.sendConfirmation();

        return "Order placed successfully";
    }
}
```

Controller:

java

```java
@RestController
@RequestMapping("/orders")
public class OrderController {

    private final OrderFacade orderFacade;

    public OrderController(OrderFacade orderFacade) {
        this.orderFacade = orderFacade;
    }

    @PostMapping("/{productId}")
    public String placeOrder(
            @PathVariable Long productId) {

        return orderFacade.placeOrder(productId);
    }
}
```

Here, the controller communicates with only one facade instead of managing multiple services.

Note: A real order workflow should also handle payment failures, inventory reservation, and transaction boundaries. A database transaction alone cannot guarantee rollback of an external payment.

## 6. Advantages and disadvantages

| Advantages | Disadvantages |
| --- | --- |
| Simplifies complex systems | Can become a large class |
| Reduces client dependencies | May hide internal complexity |
| Improves maintainability | Adds another abstraction |
| Centralizes workflows | Poor design can create a bottleneck |

## 7. Facade vs Adapter vs Proxy

These are common interview questions.

| Pattern | Purpose |
| --- | --- |
| Facade | Simplifies complex interfaces |
| Adapter | Makes incompatible interfaces work together |
| Proxy | Controls access to another object |
| Decorator | Adds functionality to an object |

## 8. Java interview questions

Q1. What type of design pattern is Facade?

Answer: Structural design pattern.

Q2. What is the main purpose of Facade?

Answer: To provide a simplified interface to a complex subsystem.

Q3. Is Facade mandatory in Spring Boot?

Answer: No. It is an optional design pattern used to simplify interactions between services.

Q4. Can Facade communicate with multiple services?

Answer: Yes. It coordinates multiple services through a single interface.

Q5. Difference between Facade and Microservices?

Answer:

- Facade is a design pattern that simplifies access to multiple components.
- Microservices are an architectural approach in which an application is divided into independently deployable services.

## 9. Test your knowledge

Java Design Pattern MCQ

1. Facade is which type of design pattern?

Creational

Structural

Behavioral

2. What is the main purpose of Facade?

Create objects

Simplify complex systems

Destroy objects

3. Can a Facade call multiple services?

Yes

No

4. Which pattern controls access to an object?

Facade

Adapter

Proxy

Submit answers

Interview tip: Remember this one sentence:

"Facade Design Pattern provides a unified and simplified interface to a set of interfaces in a subsystem, hiding the internal complexity from the client."
