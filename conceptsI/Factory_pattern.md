# Factory Design Pattern in Java

The Factory Design Pattern is a creational design pattern used to create objects without exposing the object creation logic to the client.

In simple words:

Factory Pattern creates objects based on input or conditions, without requiring the client to know which class is instantiated.

It is commonly used in Java, Spring Boot, JDBC, payment gateways, notification services, and enterprise applications.

## 1. Real-time example

Suppose you are developing an application that supports three payment methods:

- Google Pay
- Credit Card
- PayPal

Without Factory Pattern, you need to create objects and write conditions in the client code.

With Factory Pattern, you simply pass the payment type to a factory, and the factory creates the required object.

设计模式入门：简单工厂模式-阿里云开发者社区

[developer.aliyun.com](<https://developer.aliyun.com/article/641762?utm_source=chatgpt.com>)

## 2. Java example without Factory Pattern

java

```java
public class Main {

    public static void main(String[] args) {

        String paymentType = "CARD";

        if (paymentType.equals("CARD")) {

            System.out.println("Card Payment");

        } else if (paymentType.equals("GPAY")) {

            System.out.println("Google Pay");

        } else if (paymentType.equals("PAYPAL")) {

            System.out.println("PayPal Payment");
        }
    }
}
```

Problems:

- Client handles object selection.
- More conditions are required when adding new payment types.
- Object creation logic is mixed with business logic.

## 3. Factory Pattern implementation in Java

Let's create a complete example.

### Step 1: Create an interface

`Payment.java`

java

```java
public interface Payment {

    void pay(double amount);
}
```

### Step 2: Create implementation classes

`CardPayment.java`

java

```java
public class CardPayment implements Payment {

    @Override
    public void pay(double amount) {

        System.out.println(
            "Paid ₹" + amount + " using Credit Card"
        );
    }
}
```

`GooglePay.java`

java

```java
public class GooglePay implements Payment {

    @Override
    public void pay(double amount) {

        System.out.println(
            "Paid ₹" + amount + " using Google Pay"
        );
    }
}
```

`PayPal.java`

java

```java
public class PayPal implements Payment {

    @Override
    public void pay(double amount) {

        System.out.println(
            "Paid ₹" + amount + " using PayPal"
        );
    }
}
```

### Step 3: Create Factory Class

`PaymentFactory.java`

java

```java
public class PaymentFactory {

    public static Payment getPayment(String type) {

        if (type == null) {
            throw new IllegalArgumentException(
                "Payment type cannot be null"
            );
        }

        switch (type.toUpperCase()) {

            case "CARD":
                return new CardPayment();

            case "GPAY":
                return new GooglePay();

            case "PAYPAL":
                return new PayPal();

            default:
                throw new IllegalArgumentException(
                    "Invalid payment type"
                );
        }
    }
}
```

### Step 4: Main Class

`Main.java`

java

```java
public class Main {

    public static void main(String[] args) {

        Payment payment =
                PaymentFactory.getPayment("CARD");

        payment.pay(5000);

    }
}
```

Outputtext

```text
Paid ₹5000.0 using Credit Card
```

## 4. How Factory Pattern works

Client

PaymentFactory.getPayment("CARD")

PaymentFactory

Selects implementation

CardPayment

GooglePay

PayPal

The factory returns the selected implementation through the Payment interface.

## 5. Factory Pattern in Spring Boot

In Spring Boot, you can use Factory Pattern to select different implementations dynamically.

Example: Notification System.

Suppose your application supports:

- Email notification
- SMS notification
- WhatsApp notification

### Step 1: Interface

`NotificationService.java`

java

```java
public interface NotificationService {

    void sendNotification(String message);
}
```

### Step 2: Implementations

`EmailNotification.java`

java

```java
import org.springframework.stereotype.Component;

@Component("EMAIL")
public class EmailNotification
        implements NotificationService {

    @Override
    public void sendNotification(String message) {

        System.out.println("Email: " + message);
    }
}
```

`SmsNotification.java`

java

```java
import org.springframework.stereotype.Component;

@Component("SMS")
public class SmsNotification
        implements NotificationService {

    @Override
    public void sendNotification(String message) {

        System.out.println("SMS: " + message);
    }
}
```

`WhatsAppNotification.java`

java

```java
import org.springframework.stereotype.Component;

@Component("WHATSAPP")
public class WhatsAppNotification
        implements NotificationService {

    @Override
    public void sendNotification(String message) {

        System.out.println("WhatsApp: " + message);
    }
}
```

### Step 3: Create Factory

`NotificationFactory.java`

java

```java
import org.springframework.stereotype.Component;
import java.util.Map;

@Component
public class NotificationFactory {

    private final Map<String, NotificationService> services;

    public NotificationFactory(
            Map<String, NotificationService> services) {

        this.services = services;
    }

    public NotificationService getService(String type) {

        NotificationService service =
                services.get(type.toUpperCase());

        if (service == null) {
            throw new IllegalArgumentException(
                "Invalid notification type: " + type
            );
        }

        return service;
    }
}
```

Spring injects the notification implementations into the map using their component names.

### Step 4: Service class

`NotificationManager.java`

java

```java
import org.springframework.stereotype.Service;

@Service
public class NotificationManager {

    private final NotificationFactory factory;

    public NotificationManager(NotificationFactory factory) {
        this.factory = factory;
    }

    public void send(String type, String message) {

        NotificationService service =
                factory.getService(type);

        service.sendNotification(message);
    }
}
```

### Step 5: Controller

java

```java
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/notification")
public class NotificationController {

    private final NotificationManager manager;

    public NotificationController(
            NotificationManager manager) {
        this.manager = manager;
    }

    @PostMapping("/{type}")
    public String send(
            @PathVariable String type,
            @RequestParam String message) {

        manager.send(type, message);

        return "Notification sent successfully";
    }
}
```

### Test using Postman

| Method | URL |
| --- | --- |
| POST | `/notification/EMAIL?message=Hello` |
| POST | `/notification/SMS?message=Hello` |
| POST | `/notification/WHATSAPP?message=Hello` |

## 6. Types of Factory Design Patterns

There are three commonly discussed factory-related patterns.

Creational Pattern — Simple Factory pattern | by Kevin | Medium

1. Simple Factory

A single factory class creates different objects based on conditions.

Example: `PaymentFactory`.

Factory Method Pattern Diagram 490x250

2. Factory Method Pattern

Defines a creation method, allowing subclasses to decide which object to create.

Abstract Factory

3. Abstract Factory Pattern

Creates families of related objects without specifying their concrete classes.

Note: Simple Factory is a useful idiom, but it is not one of the original GoF 23 design patterns.

## 7. Factory vs Facade Pattern

This is a very common Java interview question.

| Factory Pattern | Facade Pattern |
| --- | --- |
| Creational pattern | Structural pattern |
| Creates objects | Simplifies subsystem access |
| Hides object creation logic | Hides subsystem complexity |
| Returns an object | Coordinates multiple operations |
| Example: PaymentFactory | Example: FlightBookingFacade |

## 8. Advantages of Factory Pattern

- Reduces tight coupling.
- Hides object creation logic.
- Makes code easier to maintain.
- Supports adding new implementations.
- Encourages programming to interfaces.
- Makes unit testing easier.

## 9. Important Java interview questions

Q1. What is Factory Design Pattern?

Factory Pattern is a creational design pattern that provides an interface or method for creating objects without exposing the object creation logic to the client.

Q2. Why do we use Factory Pattern?

To separate object creation logic from business logic and reduce tight coupling.

Q3. Is Factory Pattern a creational pattern?

Yes.

Q4. Can Factory Pattern return an interface?

Yes. It commonly returns an interface reference while creating a concrete implementation.

Q5. Where is Factory Pattern used in Spring Boot?

It is useful for payment processing, notification services, document generation, and selecting implementations dynamically.

Q6. What is the difference between Factory Method and Abstract Factory?

- Factory Method creates an object through an overridable creation method.
- Abstract Factory creates families of related objects.

## 10. Test your Java knowledge

Factory Pattern MCQ

0/5 answered

1. Factory Pattern belongs to which category?

Creational

Structural

Behavioral

2. What is the main purpose of Factory Pattern?

Simplify subsystem access

Create objects without exposing creation logic

Control access to objects

3. Can Factory return an interface reference?

Yes

No

4. Which pattern creates families of related objects?

Simple Factory

Factory Method

Abstract Factory

5. Which pattern simplifies complex subsystem access?

Factory

Facade

Builder

 Submit answers

Interview tip: Remember this sentence:

"Factory Design Pattern is a creational pattern that encapsulates object creation logic and provides loose coupling between the client and concrete implementations."
