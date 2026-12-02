Java 17 Features In-Depth (Interview + Practical Perspective)

Java 17 is an LTS (Long Term Support) release and one of the most important Java versions after Java 8. In interviews, don't just memorize features. Understand why they were introduced, their limitations, and real-world use cases.

Java Evolution to 17
Java 8   → Streams, Lambda, Optional
Java 9   → JPMS (Modules)
Java 10  → var
Java 11  → HttpClient, String APIs
Java 12-16 → Preview features
Java 17  → LTS release

1. Sealed Classes
Problem Before Java 17

Suppose we have a hierarchy:

public abstract class Shape {
}


Anyone could extend it:

public class RandomShape extends Shape {
}


Sometimes we want to restrict inheritance.

Sealed Class
public sealed class Shape
       permits Circle, Rectangle {
}


Only specified classes can extend it.

public final class Circle extends Shape {
}

public final class Rectangle extends Shape {
}

Non-Sealed

If a child wants to reopen inheritance:

public non-sealed class Rectangle
        extends Shape {
}


Now anyone can extend Rectangle.

Interview Question
Why Sealed Classes?
Restrict inheritance
Better domain modeling
Improves pattern matching
More secure APIs
Real Example

Payment system:

public sealed interface Payment
       permits CardPayment,
               UpiPayment,
               NetBankingPayment {
}


Only allowed payment types.

2. Pattern Matching for switch (Preview in 17)

Before:

Object obj = "Java";

if(obj instanceof String) {
    String s = (String)obj;
    System.out.println(s);
}

Java 17
if(obj instanceof String s) {
    System.out.println(s);
}


Automatic casting.

Benefits
Less boilerplate
Cleaner code
Safer casting
3. Pattern Matching for instanceof

One of the most frequently asked interview questions.

Old Way
if(emp instanceof Employee) {

    Employee e =
        (Employee) emp;

    System.out.println(e.getName());
}

Java 17
if(emp instanceof Employee e) {

    System.out.println(e.getName());
}


No extra casting.

Real Microservice Usage
if(response instanceof ErrorResponse error) {

    log.error(error.message());
}

4. Records

One of the biggest Java features after Streams.

Before Record

DTO:

public class User {

    private Long id;
    private String name;

    public User(Long id,
                String name) {

        this.id = id;
        this.name = name;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    @Override
    equals();

    @Override
    hashCode();

    @Override
    toString();
}


Lot of boilerplate.

Record
public record User(
        Long id,
        String name) {
}


Compiler generates:

constructor
getters
equals()
hashCode()
toString()

Usage
User user =
    new User(1L,"Firoz");

System.out.println(user.name());

Generated Methods
user.id()
user.name()


Not:

user.getId()

Interview Question
Are Records Immutable?

✅ Yes

Fields are:

private final


Internally.

Spring Boot Example
public record UserResponse(
        Long id,
        String name,
        String email) {
}


Perfect for:

Request DTO
Response DTO
Kafka Messages
5. Text Blocks

Before:

String json =
"{\n" +
" \"name\":\"Firoz\",\n" +
" \"city\":\"Durg\"\n" +
"}";


Very ugly.

Java 17
String json = """
{
   "name":"Firoz",
   "city":"Durg"
}
""";

SQL Example
String query = """
    SELECT *
    FROM USERS
    WHERE STATUS='ACTIVE'
    """;

Benefits
Readable SQL
Readable JSON
Multi-line strings
6. Enhanced Random Number Generators

Introduced better RNG algorithms.

RandomGenerator generator =
        RandomGenerator.of("L64X128MixRandom");

Why?

Traditional:

Random


was limited.

New API provides:

Better performance
Better randomness
More algorithms
7. Foreign Function & Memory API (Incubator)

Purpose:

Java ↔ Native Code


without JNI complexity.

Traditional JNI
Java
 ↓
JNI
 ↓
C/C++


Complex and unsafe.

New Model
Java
 ↓
Foreign API
 ↓
Native Library


More secure and easier.

8. Strong Encapsulation of JDK Internals

Before:

Developers accessed:

sun.misc.Unsafe


and other internal APIs.

Example:

sun.*
com.sun.*

Java 17

Strongly encapsulates internal JDK APIs.

Benefits:

More security
Better maintainability
Cleaner architecture
9. New macOS Rendering Pipeline

Java 17 includes a Metal-based rendering pipeline for macOS.

Benefits:

Better graphics performance
Improved GUI rendering

Mostly relevant for desktop applications.

10. Deprecation of Security Manager

Security Manager was deprecated.

Old approach:

System.setSecurityManager(...)


Not recommended anymore.

Reason:

Hard to maintain
Limited adoption
Modern security alternatives exist
Most Important Feature for Interviews
Record + Sealed + Pattern Matching

These three are often discussed together.

Example
public sealed interface Payment
        permits CardPayment,
                UpiPayment {
}

public record CardPayment(
        String cardNo)
        implements Payment {
}

public record UpiPayment(
        String upiId)
        implements Payment {
}

Processing
public void process(Payment payment) {

    if(payment instanceof CardPayment card) {

        System.out.println(card.cardNo());

    } else if(payment instanceof UpiPayment upi) {

        System.out.println(upi.upiId());
    }
}


Clean and type-safe.

Frequently Asked Java 17 Interview Questions
Q1: What are Records and why were they introduced?

Answer: Records are immutable data carrier classes that reduce boilerplate code by automatically generating constructors, accessors, equals, hashCode, and toString methods.

Q2: Difference between Record and POJO?
Record	POJOImmutable	Mutable
Less code	More code
Auto generated methods	Manual implementation
Ideal for DTOs	General-purpose objects
Q3: Difference between Record and Lombok @Data?
Record	LombokJava Feature	Third-party library
Immutable	Mutable by default
No dependency	Requires Lombok
Better language support	Annotation processing
Q4: Difference between Sealed Class and Final Class?
Final Class	Sealed ClassNo inheritance	Limited inheritance
Completely closed	Controlled hierarchy
Q5: When should you use Records?

✅ DTOs
 ✅ REST responses
 ✅ Kafka events
 ✅ Configuration objects

❌ JPA Entities
 ❌ Mutable domain models

5-Minute Java 17 Interview Summary

Java 17 is an LTS release introducing Records, Sealed Classes, Pattern Matching enhancements, Text Blocks, improved random generators, stronger encapsulation of JDK internals, and several platform improvements. Records reduce boilerplate for immutable data models, Sealed Classes provide controlled inheritance, and Pattern Matching simplifies type checking and casting. Together, these features make Java code more concise, safer, and easier to maintain, especially in modern Spring Boot and microservice applications.

---
For interviews, a complete Java 17 project should demonstrate the three most important Java 17 features together:

✅ Records
 ✅ Sealed Classes
 ✅ Pattern Matching for instanceof

Let's build a realistic Payment Processing Microservice.

Project Structure
java17-payment-system

src/main/java
|
├── dto
│    ├── PaymentResponse.java
│
├── payment
│    ├── Payment.java
│    ├── CardPayment.java
│    ├── UpiPayment.java
│    └── NetBankingPayment.java
│
├── service
│    └── PaymentService.java
│
├── controller
│    └── PaymentController.java
│
└── Application.java

1. Sealed Interface

Restrict allowed payment types.

package com.example.payment.payment;

public sealed interface Payment
        permits CardPayment,
                UpiPayment,
                NetBankingPayment {
}

2. Card Payment Record
package com.example.payment.payment;

public record CardPayment(
        String cardNumber,
        String cardHolder,
        double amount)
        implements Payment {
}

3. UPI Payment Record
package com.example.payment.payment;

public record UpiPayment(
        String upiId,
        double amount)
        implements Payment {
}

4. Net Banking Record
package com.example.payment.payment;

public record NetBankingPayment(
        String accountNumber,
        String bankName,
        double amount)
        implements Payment {
}

Why Records Here?

Compiler automatically generates:

constructor
equals()
hashCode()
toString()
accessors


Equivalent POJO would require 50+ lines.

Response DTO Using Record
package com.example.payment.dto;

public record PaymentResponse(
        String status,
        String message) {
}

Payment Service

This is where Pattern Matching shines.

package com.example.payment.service;

import com.example.payment.dto.PaymentResponse;
import com.example.payment.payment.*;

import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    public PaymentResponse process(
            Payment payment) {

        if (payment instanceof CardPayment card) {

            return processCard(card);

        } else if (payment instanceof UpiPayment upi) {

            return processUpi(upi);

        } else if (payment instanceof NetBankingPayment netBanking) {

            return processNetBanking(netBanking);
        }

        throw new IllegalArgumentException(
                "Unknown payment type");
    }

    private PaymentResponse processCard(
            CardPayment card) {

        return new PaymentResponse(
                "SUCCESS",
                "Card payment completed for "
                        + card.cardHolder()
        );
    }

    private PaymentResponse processUpi(
            UpiPayment upi) {

        return new PaymentResponse(
                "SUCCESS",
                "UPI payment completed for "
                        + upi.upiId()
        );
    }

    private PaymentResponse processNetBanking(
            NetBankingPayment banking) {

        return new PaymentResponse(
                "SUCCESS",
                "Net banking payment completed"
        );
    }
}

Java 11 Style vs Java 17 Style

Before Java 17:

if (payment instanceof CardPayment) {

    CardPayment card =
            (CardPayment) payment;

    processCard(card);
}


Java 17:

if (payment instanceof CardPayment card) {

    processCard(card);
}


No explicit cast.

REST Controller
package com.example.payment.controller;

import com.example.payment.dto.PaymentResponse;
import com.example.payment.payment.CardPayment;
import com.example.payment.service.PaymentService;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/payments")
public class PaymentController {

    private final PaymentService service;

    public PaymentController(
            PaymentService service) {

        this.service = service;
    }

    @PostMapping("/card")
    public PaymentResponse payByCard() {

        CardPayment payment =
                new CardPayment(
                        "4111111111111111",
                        "Firoz Khan",
                        5000
                );

        return service.process(payment);
    }
}

Java 17 Text Blocks

Very common in microservices.

SQL Query
String sql = """
        SELECT *
        FROM USERS
        WHERE STATUS='ACTIVE'
        ORDER BY ID
        """;

JSON Creation
String json = """
        {
          "name":"Firoz",
          "city":"Durg"
        }
        """;


Much cleaner than:

"{\n" +
"\"name\":\"Firoz\""

Demonstrating Record Features
CardPayment payment =
        new CardPayment(
                "1234",
                "Firoz",
                5000);

Accessors
payment.cardHolder();
payment.amount();

toString()
System.out.println(payment);


Output:

CardPayment[
 cardNumber=1234,
 cardHolder=Firoz,
 amount=5000
]

equals()
CardPayment p1 =
        new CardPayment(
                "123",
                "Firoz",
                100);

CardPayment p2 =
        new CardPayment(
                "123",
                "Firoz",
                100);

System.out.println(p1.equals(p2));


Output

true


Generated automatically.

Why Sealed Classes Matter

Without sealed:

class CryptoPayment
        implements Payment {
}


Anyone can add payment types.

With sealed:

public sealed interface Payment
permits CardPayment,
        UpiPayment,
        NetBankingPayment {
}


Compiler prevents unauthorized implementations.

Real Enterprise Example
public sealed interface Notification
permits EmailNotification,
        SmsNotification,
        PushNotification {
}


or

public sealed interface AccountEvent
permits
        AccountCreated,
        AccountUpdated,
        AccountDeleted {
}


Very common in:

Banking
Insurance
E-commerce
Event-Driven Architectures
Maven Dependencies
<dependencies>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>
            spring-boot-starter-web
        </artifactId>
    </dependency>

</dependencies>

Interview Explanation

If the interviewer asks:

"Show me where Java 17 is used in this project."

Answer:

Java 17 Feature	UsageRecord	DTOs and Payment Models
Sealed Interface	Restrict Payment Hierarchy
Pattern Matching	instanceof checks
Text Blocks	JSON and SQL definitions
Enhanced Type Safety	Sealed + Record combination
Senior-Level Interview Answer

In Java 17, I commonly use Records for immutable DTOs, Sealed Classes to model controlled domain hierarchies, and Pattern Matching to eliminate unnecessary casting. For example, in a payment processing microservice, a sealed Payment hierarchy combined with record implementations and pattern matching provides compile-time safety, cleaner code, and better maintainability. This approach significantly reduces boilerplate compared to traditional Java 8 style implementations.

This is the kind of end-to-end Java 17 project that interviewers often expect from a Technical Lead, Senior Java Developer, or Solution Architect candidate.
