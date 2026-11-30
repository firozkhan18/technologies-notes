Below is a complete Spring Boot implementation supporting both Optimistic Locking and Pessimistic Locking with MySQL 5.7, Spring Data JPA, Hibernate, and Bean Validation.

The implementation includes:

- User creation with validation and duplicate email checking.
- User update using optimistic locking (`@Version`).
- User update using pessimistic locking (`SELECT ... FOR UPDATE`).
- Centralized exception handling.
- Consistent success response.
- Correct MySQL 5.7-compatible locking SQL.

Important: Both locking strategies are implemented as separate update endpoints so you can test and compare them.

## 1. Project structure

text

```text
com.ecom.ms.mspractice
│
├── MsPracticeApplication.java
│
├── controller
│   └── UserController.java
│
├── service
│   └── UserService.java
│
├── repository
│   └── UserRepository.java
│
├── entity
│   └── User.java
│
├── dto
│   ├── UserRequest.java
│   └── UserResponse.java
│
└── exception
    └── GlobalExceptionHandler.java
```

## 2. build.gradle

Use Java 21 and Spring Boot 3.5.7, as in your earlier Gradle configuration.

### 3. build.gradle

groovy

```groovy

plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.7'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.ecom'
version = '1.0.0'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-validation'

    runtimeOnly 'com.mysql:mysql-connector-j'

    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

### 4. application.yml

Important correction for your previous SQL error: Remove the old PostgreSQL dialect configuration. In particular, do not use `PostgreSQLDialect` with MySQL.

Hibernate can automatically detect the MySQL dialect from your JDBC connection.

yaml

```yaml

server:
  port: 10000
  shutdown: graceful
  servlet:
    context-path: /MSPractice

spring:
  application:
    name: MSPractice

  threads:
    virtual:
      enabled: true

  lifecycle:
    timeout-per-shutdown-phase: 30s

  datasource:
    url: jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3307}/choreography_ms?useSSL=false&allowPublicKeyRetrieval=true
    username: ${MYSQL_USER:libuser}
    password: ${MYSQL_PASSWORD:libpass}
    driver-class-name: com.mysql.cj.jdbc.Driver

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format_sql: true

logging:
  level:
    org.hibernate.SQL: DEBUG
```

### 5. User.java — Entity

This entity supports optimistic locking through `@Version`. It can also be used with pessimistic locking.

java

```java

package com.ecom.ms.mspractice.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import lombok.NoArgsConstructor;

@Entity
@Table(
    name = "users",
    uniqueConstraints = {
        @UniqueConstraint(
            name = "uk_users_email",
            columnNames = "email"
        )
    }
)
@Getter
@Setter
@NoArgsConstructor
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 50)
    private String name;

    @Column(nullable = false, unique = true)
    private String email;

    // Optimistic locking version
    @Version
    private Long version;
}
```

### 6. UserRequest.java — Request DTO

java

```java
package com.ecom.ms.mspractice.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class UserRequest {

    @NotBlank(message = "Name is required")
    @Size(min = 3, max = 50,
          message = "Name must be between 3 and 50 characters")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;
}
```

### 7. OptimisticUpdateRequest.java

For optimistic locking, the client must send the version it received from the previous GET request.

java

```java
package com.ecom.ms.mspractice.dto;

import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.PositiveOrZero;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class OptimisticUpdateRequest extends UserRequest {

    @NotNull(message = "Version is required")
    @PositiveOrZero(message = "Version cannot be negative")
    private Long version;
}
```

### 8. UserResponse.java

java

```java
package com.ecom.ms.mspractice.dto;

import lombok.AllArgsConstructor;
import lombok.Getter;

@Getter
@AllArgsConstructor
public class UserResponse {

    private Long id;
    private String name;
    private String email;
    private Long version;
    private String message;
}
```

### 9. UserRepository.java

This repository implements both locking strategies.

java

```java

package com.ecom.ms.mspractice.repository;

import com.ecom.ms.mspractice.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {

    boolean existsByEmail(String email);

    boolean existsByEmailAndIdNot(String email, Long id);

    // Pessimistic locking: MySQL 5.7 compatible
    @Query(
        value = "SELECT * FROM users WHERE id = :id FOR UPDATE",
        nativeQuery = true
    )
    Optional<User> findByIdWithLock(@Param("id") Long id);
}
```

Why native SQL here?

Your earlier Hibernate-generated query was:

sql

```sql
FOR UPDATE OF u1_0
```

MySQL 5.7 does not support this syntax. Our native query explicitly uses:

sql

```sql
FOR UPDATE
```

This is supported by MySQL InnoDB.

### 10. UserService.java

This is the main implementation.

java

```java

package com.ecom.ms.mspractice.service;

import com.ecom.ms.mspractice.dto.*;
import com.ecom.ms.mspractice.entity.User;
import com.ecom.ms.mspractice.repository.UserRepository;

import jakarta.persistence.EntityNotFoundException;
import lombok.RequiredArgsConstructor;

import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@RequiredArgsConstructor
public class UserService {

    private final UserRepository userRepository;

    private static final String SUCCESS =
            "User created or updated successfully";

    // CREATE USER
    @Transactional
    public UserResponse createUser(UserRequest request) {

        if (userRepository.existsByEmail(request.getEmail())) {
            throw new IllegalArgumentException(
                    "Email already exists");
        }

        User user = new User();
        user.setName(request.getName());
        user.setEmail(request.getEmail());

        User saved = userRepository.saveAndFlush(user);

        return toResponse(saved);
    }

    // OPTIMISTIC LOCKING UPDATE
    @Transactional
    public UserResponse updateOptimistic(
            Long id,
            OptimisticUpdateRequest request) {

        User user = userRepository.findById(id)
                .orElseThrow(() ->
                        new EntityNotFoundException(
                                "User not found"));

        // Check client version
        if (!request.getVersion().equals(user.getVersion())) {
            throw new OptimisticLockingFailureException(
                    "User was modified by another transaction. Please refresh and retry.");
        }

        checkDuplicateEmail(id, request.getEmail());

        user.setName(request.getName());
        user.setEmail(request.getEmail());

        // Hibernate checks @Version during update
        User updated = userRepository.saveAndFlush(user);

        return toResponse(updated);
    }

    // PESSIMISTIC LOCKING UPDATE
    @Transactional
    public UserResponse updatePessimistic(
            Long id,
            UserRequest request) {

        // Acquires MySQL FOR UPDATE lock
        User user = userRepository.findByIdWithLock(id)
                .orElseThrow(() ->
                        new EntityNotFoundException(
                                "User not found"));

        checkDuplicateEmail(id, request.getEmail());

        user.setName(request.getName());
        user.setEmail(request.getEmail());

        User updated = userRepository.saveAndFlush(user);

        return toResponse(updated);
    }

    // COMMON EMAIL VALIDATION
    private void checkDuplicateEmail(
            Long id, String email) {

        if (userRepository.existsByEmailAndIdNot(email, id)) {
            throw new IllegalArgumentException(
                    "Email already exists");
        }
    }

    // COMMON RESPONSE
    private UserResponse toResponse(User user) {

        return new UserResponse(
                user.getId(),
                user.getName(),
                user.getEmail(),
                user.getVersion(),
                SUCCESS
        );
    }
}
```

Important differences:

- Optimistic update checks the client's version and Hibernate checks it again during the database update.
- Pessimistic update obtains a database row lock before modifying the record.
- Both update methods use transactions.
- `saveAndFlush()` ensures SQL execution occurs before returning from the service method.

### 11. UserController.java

Three operations are provided:

- POST: Create user.
- PUT `/optimistic/{id}`: Update with optimistic locking.
- PUT `/pessimistic/{id}`: Update with pessimistic locking.

A GET endpoint is also included to retrieve the current version.

java

```java

package com.ecom.ms.mspractice.controller;

import com.ecom.ms.mspractice.dto.*;
import com.ecom.ms.mspractice.service.UserService;

import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    // CREATE
    @PostMapping
    public ResponseEntity<UserResponse> createUser(
            @Valid @RequestBody UserRequest request) {

        return ResponseEntity.ok(
                userService.createUser(request));
    }

    // GET USER AND CURRENT VERSION
    @GetMapping("/{id}")
    public ResponseEntity<UserResponse> getUser(
            @PathVariable Long id) {

        return ResponseEntity.ok(
                userService.getUser(id));
    }

    // OPTIMISTIC LOCKING
    @PutMapping("/optimistic/{id}")
    public ResponseEntity<UserResponse> updateOptimistic(
            @PathVariable Long id,
            @Valid @RequestBody OptimisticUpdateRequest request) {

        return ResponseEntity.ok(
                userService.updateOptimistic(id, request));
    }

    // PESSIMISTIC LOCKING
    @PutMapping("/pessimistic/{id}")
    public ResponseEntity<UserResponse> updatePessimistic(
            @PathVariable Long id,
            @Valid @RequestBody UserRequest request) {

        return ResponseEntity.ok(
                userService.updatePessimistic(id, request));
    }
}
```

Add this method to `UserService` for the GET endpoint:

java

```java
@Transactional(readOnly = true)
public UserResponse getUser(Long id) {

    User user = userRepository.findById(id)
            .orElseThrow(() ->
                    new EntityNotFoundException("User not found"));

    return toResponse(user);
}
```

### 12. GlobalExceptionHandler.java

This handles validation errors, duplicate emails, stale updates, missing users, and lock failures.

java

```java

package com.ecom.ms.mspractice.exception;

import jakarta.persistence.EntityNotFoundException;

import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.dao.PessimisticLockingFailureException;
import org.springframework.dao.OptimisticLockingFailureException;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(
            MethodArgumentNotValidException ex) {

        String message = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error -> error.getDefaultMessage())
                .findFirst()
                .orElse("Validation failed");

        return ResponseEntity.badRequest()
                .body(Map.of("message", message));
    }

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<Map<String, String>> handleBadRequest(
            IllegalArgumentException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of("message", ex.getMessage()));
    }

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<Map<String, String>> handleNotFound(
            EntityNotFoundException ex) {

        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("message", ex.getMessage()));
    }

    @ExceptionHandler(OptimisticLockingFailureException.class)
    public ResponseEntity<Map<String, String>> handleOptimisticLock(
            OptimisticLockingFailureException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of(
                    "message",
                    "User was modified by another transaction. Please refresh and retry."
                ));
    }

    @ExceptionHandler(PessimisticLockingFailureException.class)
    public ResponseEntity<Map<String, String>> handlePessimisticLock(
            PessimisticLockingFailureException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of(
                    "message",
                    "Unable to acquire database lock. Please retry."
                ));
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<Map<String, String>> handleIntegrity(
            DataIntegrityViolationException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of("message", "Email already exists"));
    }
}
```

### 13. MsPracticeApplication.java

java

```java
package com.ecom.ms.mspractice;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MsPracticeApplication {

    public static void main(String[] args) {
        SpringApplication.run(MsPracticeApplication.class, args);
    }
}
```

## 14. API testing with Postman

Your application base URL:

`http://localhost:10000/MSPractice`

### A. Create user

POST `/api/users`

Request:

json

```json
{
    "name": "John Smith",
    "email": "john@gmail.com"
}
```

Response:

json

```json
{
    "id": 1,
    "name": "John Smith",
    "email": "john@gmail.com",
    "version": 0,
    "message": "User created or updated successfully"
}
```

### B. Get user

GET `/api/users/1`

Response:

json

```json
{
    "id": 1,
    "name": "John Smith",
    "email": "john@gmail.com",
    "version": 0,
    "message": "User created or updated successfully"
}
```

### C. Optimistic locking update

PUT `/api/users/optimistic/1`

Request:

json

```json
{
    "name": "John Updated",
    "email": "john@gmail.com",
    "version": 0
}
```

Response:

json

```json
{
    "id": 1,
    "name": "John Updated",
    "email": "john@gmail.com",
    "version": 1,
    "message": "User created or updated successfully"
}
```

If another transaction has already updated the user and incremented the version, the stale request receives:

409 Conflictjson

```json
{
    "message": "User was modified by another transaction. Please refresh and retry."
}
```

### D. Pessimistic locking update

PUT `/api/users/pessimistic/1`

Request:

json

```json
{
    "name": "John Pessimistic Updated",
    "email": "john@gmail.com"
}
```

Response:

json

```json
{
    "id": 1,
    "name": "John Pessimistic Updated",
    "email": "john@gmail.com",
    "version": 2,
    "message": "User created or updated successfully"
}
```

Notice that the pessimistic update does not require the client to send a version. Hibernate still increments the entity's `@Version` field automatically.

## 15. How to test concurrent requests

This is the most important part when learning locking.

Optimistic locking test

1. GET user ID 1. Both clients receive version `0`.
2. Client A updates with version `0`.
3. Client B updates with version `0`.
4. Client A succeeds and version becomes `1`.
5. Client B receives HTTP `409 Conflict`.
   Pessimistic locking test
6. Client A starts an update transaction and locks user ID 1.
7. Client B attempts to lock the same user.
8. Client B waits for Client A.
9. Client A commits.
10. Client B acquires the lock and continues.

For the pessimistic test, you need genuinely overlapping transactions. Sending two ordinary Postman requests sequentially will not demonstrate the waiting behavior.

## 16. MySQL verification

Run:

sql

```sql
USE choreography_ms;

SHOW CREATE TABLE users;

SELECT * FROM users;
```

Make sure the storage engine is InnoDB.

sql

```sql
SHOW TABLE STATUS LIKE 'users';
```

Expected engine `InnoDB`

## 17. Final comparison

| Feature | Optimistic | Pessimistic |
| --- | --- | --- |
| JPA mechanism | `@Version` | `PESSIMISTIC_WRITE` / `FOR UPDATE` |
| Client sends version | Yes | No |
| Database row lock | At update | During transaction |
| Concurrent update | Stale update rejected | Competing transaction waits |
| Deadlock risk | Lower | Higher |
| MySQL 5.7 | Supported | Supported |

One final important point: Your previous `FOR UPDATE OF u1_0` error was consistent with Hibernate using the old PostgreSQL dialect. Remove that dialect from your MySQL configuration. The native `FOR UPDATE` repository query above also avoids that generated SQL.

This implementation uses both strategies in one application, allowing you to compare their behavior independently. Keep your database unique email constraint in place because locking an existing row does not prevent duplicate concurrent user creation.

Single success status message

## User created or updated successfully

 Copy status message

 ---
 Here are some hands-on Spring Boot assessments similar to your user creation/update implementation. They focus on JPA, optimistic locking, pessimistic locking, validation, transactions, concurrency, and exception handling.

## 1. Beginner assessments

| # | Assessment | Key concepts |
| --- | --- | --- |
| 1 | Employee CRUD with validation | REST, JPA, DTO, Bean Validation |
| 2 | Product management with duplicate SKU prevention | Unique constraints, validation |
| 3 | Bank account creation and balance update | Transactions, JPA |
| 4 | Inventory management | Entity relationships, CRUD |
| 5 | Customer management with email validation | DTO, exception handling |

## 2. Intermediate assessments

| # | Assessment | Key concepts |
| --- | --- | --- |
| 6 | Bank transfer between two accounts | `@Transactional`, rollback |
| 7 | Product stock reservation | Pessimistic locking |
| 8 | Employee salary updates | Optimistic locking |
| 9 | Order processing with concurrent requests | Locking, transaction isolation |
| 10 | Coupon redemption with limited usage | Concurrency, atomic updates |
| 11 | Ticket booking system | Pessimistic locking |
| 12 | Wallet debit and credit | Transaction consistency |

## 3. Advanced assessments

| # | Assessment | Key concepts |
| --- | --- | --- |
| 13 | E-commerce inventory reservation | Optimistic + pessimistic locking |
| 14 | Flash sale with limited stock | High concurrency |
| 15 | Seat booking system | Row-level locking, deadlocks |
| 16 | Payment processing with idempotency | Idempotency keys, transactions |
| 17 | Distributed order processing | Kafka, Saga pattern |
| 18 | Multi-warehouse inventory management | Lock ordering, isolation |
| 19 | Job scheduling with multiple workers | Database locking |
| 20 | Concurrent wallet transactions | Deadlock prevention |

# 4. Practical assessment: Inventory management with locking

Recommended next assessment Intermediate

Inventory Control: Methods, Best Practices & Systems That Work

[coastapp.com](<https://coastapp.com/blog/inventory-control/?utm_source=chatgpt.com>)

Business requirement:

Build a Spring Boot inventory management system where multiple customers can purchase the same product simultaneously.

### Database table

`products`

| Column | Type |
| --- | --- |
| id | BIGINT |
| name | VARCHAR |
| sku | VARCHAR |
| available\_stock | INTEGER |
| version | BIGINT |

### Assessment requirements

1. Create a product with validation.
2. Update product details using optimistic locking.
3. Reserve product stock using pessimistic locking.
4. Prevent stock from becoming negative.
5. Prevent duplicate SKU creation.
6. Roll back the transaction if stock is insufficient.
7. Handle concurrent purchase requests.
8. Return appropriate HTTP status codes.

### API requirements

| Method | Endpoint | Function |
| --- | --- | --- |
| POST | `/api/products` | Create product |
| GET | `/api/products/{id}` | Get product |
| PUT | `/api/products/optimistic/{id}` | Update with optimistic locking |
| POST | `/api/products/{id}/reserve` | Reserve stock with pessimistic locking |
| GET | `/api/products` | List products |

### Example reserve request

json

```json
{
  "quantity": 5
}
```

Expected response:

json

```json
{
  "message": "Stock reserved successfully"
}
```

### Concurrency challenge

Assume:

- Available stock = 10
- Customer A requests 7 units.
- Customer B requests 5 units.
- Both requests arrive simultaneously.

Question: How will you ensure that the total reserved quantity never exceeds 10?

# 5. More real-world assessments

SERVIO POS InfoDisplay - module for the customer screen | Expert Solution

Assessment 2: Movie ticket booking

Implement seat reservation with pessimistic locking.

- Prevent double booking.
- Handle concurrent seat requests.
- Implement booking expiration.

Modern Transfer Money App UI by Atif Nadeem on Dribbble

Assessment 3: Banking transaction

Implement money transfers between accounts.

- Debit and credit.
- Transaction rollback.
- Prevent concurrent balance corruption.
- Deadlock handling.

– DI ĐỘNG 3 TỐT

Assessment 4: Flash sale

Implement limited-stock product purchasing.

- Handle 1,000 concurrent requests.
- Avoid overselling.
- Implement idempotency.
- Optimize database contention.

## 6. Choose your next assessment

Difficulty

Beginner

Intermediate Intermediate

Advanced (production-level)

Assessment topic

Inventory management Inventory management

Banking and money transfer

Movie ticket booking

E-commerce order processing

Flash sale and stock reservation

Employee management

What should I provide?

Only assessment questions

Complete coding assessment with solution Complete coding assessment with solution

Interview questions with answers

Hands-on tasks with test cases

 Generate assessment

 ---
 # Spring Boot Intermediate Assessment: Inventory Management System

Intermediate Hands-on coding

Build a production-style Inventory Management REST API using Java 21, Spring Boot 3.5, Spring Data JPA, Hibernate, and MySQL 5.7.

This assessment focuses on a real-world e-commerce scenario where multiple customers can purchase the same product simultaneously without overselling inventory.

Inventory Control: Methods, Best Practices & Systems That Work

Inventory Management – Acumatica Cloud ERP Distribution Edition

Verde Fulfillment vs Red Stag – The Better 3PL for Scaling — Verde Fulfillment USA

## 1. Business scenario

An e-commerce company manages thousands of products across its inventory system.

Each product has a limited stock quantity. Multiple customers can place orders simultaneously.

Your responsibility is to build an inventory service that guarantees:

- Stock must never become negative.
- Two customers cannot reserve more stock than is available.
- Duplicate product SKUs are not allowed.
- Product updates must support optimistic locking.
- Stock reservations must support pessimistic locking.
- Failed transactions must roll back completely.
- All incoming requests must be validated.

## 2. Assessment requirements

| Requirement | Implementation |
| --- | --- |
| Create product | REST + JPA |
| Update product | Optimistic locking |
| Reserve stock | Pessimistic locking |
| Release stock | Transaction management |
| Duplicate SKU prevention | Unique constraint |
| Stock validation | Bean Validation |
| Concurrent reservations | Database row locking |
| Error handling | `@RestControllerAdvice` |

## 3. Technology stack

- Java 21
- Spring Boot 3.5.7
- Spring Data JPA
- Hibernate ORM
- MySQL 5.7 with InnoDB
- Gradle
- Lombok
- Jakarta Bean Validation
- Postman

## 4. Project structure

text

```text
InventoryManagement
│
├── src/main/java/com/ecom/inventory
│   │
│   ├── InventoryApplication.java
│   │
│   ├── controller
│   │   └── ProductController.java
│   │
│   ├── service
│   │   └── InventoryService.java
│   │
│   ├── repository
│   │   └── ProductRepository.java
│   │
│   ├── entity
│   │   └── Product.java
│   │
│   ├── dto
│   │   ├── ProductRequest.java
│   │   ├── StockReservationRequest.java
│   │   └── ProductResponse.java
│   │
│   └── exception
│       └── GlobalExceptionHandler.java
│
└── src/main/resources
    └── application.yml
```

## 5. Database design

Create a `products` table.

| Column | Type | Description |
| --- | --- | --- |
| id | BIGINT | Primary key |
| name | VARCHAR(100) | Product name |
| sku | VARCHAR(50) | Unique SKU |
| price | DECIMAL(12,2) | Product price |
| available\_stock | INTEGER | Available stock |
| version | BIGINT | Optimistic locking version |

The `version` field is maintained by Hibernate.

## 6. API design

| HTTP | Endpoint | Purpose |
| --- | --- | --- |
| POST | `/api/products` | Create product |
| GET | `/api/products/{id}` | Get product |
| PUT | `/api/products/optimistic/{id}` | Update product |
| POST | `/api/products/{id}/reserve` | Reserve stock |
| POST | `/api/products/{id}/release` | Release stock |
| GET | `/api/products` | Get all products |

# 7. Gradle configuration

`build.gradle`

groovy

```groovy

plugins {
    id 'java'
    id 'org.springframework.boot' version '3.5.7'
    id 'io.spring.dependency-management' version '1.1.7'
}

group = 'com.ecom'
version = '1.0.0'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-validation'

    runtimeOnly 'com.mysql:mysql-connector-j'

    compileOnly 'org.projectlombok:lombok'
    annotationProcessor 'org.projectlombok:lombok'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

# 8. application.yml

Use your existing MySQL Docker container.

yaml

```yaml

server:
  port: 10000
  shutdown: graceful
  servlet:
    context-path: /InventoryManagement

spring:
  application:
    name: InventoryManagement

  threads:
    virtual:
      enabled: true

  lifecycle:
    timeout-per-shutdown-phase: 30s

  datasource:
    url: jdbc:mysql://${MYSQL_HOST:localhost}:${MYSQL_PORT:3307}/inventorydb?useSSL=false&allowPublicKeyRetrieval=true
    username: ${MYSQL_USER:libuser}
    password: ${MYSQL_PASSWORD:libpass}
    driver-class-name: com.mysql.cj.jdbc.Driver

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format_sql: true
```

Create the database if necessary:

sql

```sql
CREATE DATABASE inventorydb;
```

# 9. Entity implementation

### Product.java

java

```java

package com.ecom.inventory.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import lombok.NoArgsConstructor;

import java.math.BigDecimal;

@Entity
@Table(
    name = "products",
    uniqueConstraints = @UniqueConstraint(
        name = "uk_product_sku",
        columnNames = "sku"
    )
)
@Getter
@Setter
@NoArgsConstructor
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, length = 50)
    private String sku;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal price;

    @Column(name = "available_stock", nullable = false)
    private Integer availableStock;

    // Optimistic locking
    @Version
    private Long version;
}
```

### Reservation.java

A separate reservation table is important because releasing stock must refer to an actual reservation. Otherwise, a customer could release stock they never reserved.

java

```java

package com.ecom.inventory.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import lombok.NoArgsConstructor;

import java.time.LocalDateTime;

@Entity
@Table(name = "stock_reservations")
@Getter
@Setter
@NoArgsConstructor
public class Reservation {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    @Column(nullable = false)
    private Integer quantity;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private ReservationStatus status;

    @Column(nullable = false)
    private LocalDateTime createdAt;
}
```

### ReservationStatus.java

java

```java
package com.ecom.inventory.entity;

public enum ReservationStatus {
    RESERVED,
    RELEASED
}
```

# 10. Request and response DTOs

### ProductRequest.java

Used for product creation.

java

```java
package com.ecom.inventory.dto;

import jakarta.validation.constraints.*;
import lombok.Getter;
import lombok.Setter;

import java.math.BigDecimal;

@Getter
@Setter
public class ProductRequest {

    @NotBlank(message = "Product name is required")
    @Size(min = 3, max = 100)
    private String name;

    @NotBlank(message = "SKU is required")
    @Size(max = 50)
    private String sku;

    @NotNull(message = "Price is required")
    @DecimalMin(value = "0.01")
    private BigDecimal price;

    @NotNull(message = "Stock is required")
    @Min(value = 0, message = "Stock cannot be negative")
    private Integer availableStock;
}
```

### ProductUpdateRequest.java

Used for optimistic locking updates.

java

```java
package com.ecom.inventory.dto;

import jakarta.validation.constraints.*;
import lombok.Getter;
import lombok.Setter;

import java.math.BigDecimal;

@Getter
@Setter
public class ProductUpdateRequest {

    @NotBlank(message = "Product name is required")
    @Size(min = 3, max = 100)
    private String name;

    @NotBlank(message = "SKU is required")
    @Size(max = 50)
    private String sku;

    @NotNull
    @DecimalMin("0.01")
    private BigDecimal price;

    @NotNull(message = "Version is required")
    @PositiveOrZero(message = "Invalid version")
    private Long version;
}
```

Notice that the optimistic update request does not contain `availableStock`. Stock changes are managed through reservation operations, avoiding accidental overwrites of stock during product-detail updates.

### StockReservationRequest.java

java

```java
package com.ecom.inventory.dto;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class StockReservationRequest {

    @NotNull(message = "Quantity is required")
    @Min(value = 1, message = "Quantity must be greater than zero")
    private Integer quantity;
}
```

### ProductResponse.java

java

```java
package com.ecom.inventory.dto;

import java.math.BigDecimal;

public record ProductResponse(
        Long id,
        String name,
        String sku,
        BigDecimal price,
        Integer availableStock,
        Long version,
        String message
) {}
```

### ReservationResponse.java

java

```java
package com.ecom.inventory.dto;

public record ReservationResponse(
        Long reservationId,
        Long productId,
        Integer quantity,
        String status,
        Integer availableStock,
        String message
) {}
```

# 11. Repository implementation

### ProductRepository.java

java

```java

package com.ecom.inventory.repository;

import com.ecom.inventory.entity.Product;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.Optional;

public interface ProductRepository
        extends JpaRepository<Product, Long> {

    boolean existsBySku(String sku);

    boolean existsBySkuAndIdNot(String sku, Long id);

    // MySQL 5.7 compatible pessimistic lock
    @Query(
        value = """
            SELECT *
            FROM products
            WHERE id = :id
            FOR UPDATE
            """,
        nativeQuery = true
    )
    Optional<Product> findByIdForUpdate(
            @Param("id") Long id);
}
```

### ReservationRepository.java

We also lock the reservation record when releasing it. This prevents two simultaneous release requests from releasing the same reservation twice.

java

```java

package com.ecom.inventory.repository;

import com.ecom.inventory.entity.Reservation;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.util.Optional;

public interface ReservationRepository
        extends JpaRepository<Reservation, Long> {

    @Query(
        value = """
            SELECT *
            FROM stock_reservations
            WHERE id = :id
            FOR UPDATE
            """,
        nativeQuery = true
    )
    Optional<Reservation> findByIdForUpdate(
            @Param("id") Long id);
}
```

Why use native queries for locking?

Your earlier MySQL 5.7 error was caused by Hibernate generating `FOR UPDATE OF alias`. These queries explicitly use MySQL-compatible `FOR UPDATE`.

# 12. Custom exceptions

Create three exception classes.

### InsufficientStockException.java

java

```java
package com.ecom.inventory.exception;

public class InsufficientStockException extends RuntimeException {

    public InsufficientStockException(String message) {
        super(message);
    }
}
```

### DuplicateSkuException.java

java

```java
package com.ecom.inventory.exception;

public class DuplicateSkuException extends RuntimeException {

    public DuplicateSkuException(String message) {
        super(message);
    }
}
```

### ReservationAlreadyReleasedException.java

java

```java
package com.ecom.inventory.exception;

public class ReservationAlreadyReleasedException
        extends RuntimeException {

    public ReservationAlreadyReleasedException(String message) {
        super(message);
    }
}
```

# 13. InventoryService.java

This service contains all business logic.

There are four important operations:

1. Create product.
2. Update product using optimistic locking.
3. Reserve stock using pessimistic locking.
4. Release reserved stock safely.

java

```java

package com.ecom.inventory.service;

import com.ecom.inventory.dto.*;
import com.ecom.inventory.entity.*;
import com.ecom.inventory.exception.*;
import com.ecom.inventory.repository.*;

import jakarta.persistence.EntityNotFoundException;

import lombok.RequiredArgsConstructor;

import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.List;

@Service
@RequiredArgsConstructor
public class InventoryService {

    private final ProductRepository productRepository;
    private final ReservationRepository reservationRepository;

    private static final String SUCCESS =
            "Operation completed successfully";

    // --------------------------------
    // 1. CREATE PRODUCT
    // --------------------------------

    @Transactional
    public ProductResponse createProduct(ProductRequest request) {

        if (productRepository.existsBySku(request.getSku())) {
            throw new DuplicateSkuException("SKU already exists");
        }

        Product product = new Product();

        product.setName(request.getName());
        product.setSku(request.getSku());
        product.setPrice(request.getPrice());
        product.setAvailableStock(request.getAvailableStock());

        Product saved = productRepository.saveAndFlush(product);

        return toProductResponse(saved, "Product created successfully");
    }

    // --------------------------------
    // 2. GET PRODUCT
    // --------------------------------

    @Transactional(readOnly = true)
    public ProductResponse getProduct(Long id) {

        Product product = productRepository.findById(id)
                .orElseThrow(() ->
                        new EntityNotFoundException("Product not found"));

        return toProductResponse(product, SUCCESS);
    }

    // --------------------------------
    // 3. GET ALL PRODUCTS
    // --------------------------------

    @Transactional(readOnly = true)
    public List<ProductResponse> getAllProducts() {

        return productRepository.findAll()
                .stream()
                .map(product -> toProductResponse(product, SUCCESS))
                .toList();
    }

    // --------------------------------
    // 4. OPTIMISTIC LOCKING UPDATE
    // --------------------------------

    @Transactional
    public ProductResponse updateOptimistic(
            Long id,
            ProductUpdateRequest request) {

        Product product = productRepository.findById(id)
                .orElseThrow(() ->
                        new EntityNotFoundException("Product not found"));

        // Check client version
        if (!request.getVersion().equals(product.getVersion())) {

            throw new OptimisticLockingFailureException(
                    "Product was modified by another transaction. Refresh and retry."
            );
        }

        checkDuplicateSku(id, request.getSku());

        product.setName(request.getName());
        product.setSku(request.getSku());
        product.setPrice(request.getPrice());

        // Hibernate checks @Version during flush
        Product updated = productRepository.saveAndFlush(product);

        return toProductResponse(
                updated,
                "Product updated successfully");
    }

    // --------------------------------
    // 5. PESSIMISTIC LOCKING
    // RESERVE PRODUCT STOCK
    // --------------------------------

    @Transactional
    public ReservationResponse reserveStock(
            Long productId,
            StockReservationRequest request) {

        // Acquires an exclusive row lock
        Product product = productRepository.findByIdForUpdate(productId)
                .orElseThrow(() ->
                        new EntityNotFoundException("Product not found"));

        int requestedQuantity = request.getQuantity();

        // Check available stock
        if (product.getAvailableStock() < requestedQuantity) {

            throw new InsufficientStockException(
                    "Insufficient stock. Available: "
                            + product.getAvailableStock()
            );
        }

        // Deduct stock
        product.setAvailableStock(
                product.getAvailableStock() - requestedQuantity
        );

        productRepository.saveAndFlush(product);

        // Create reservation record
        Reservation reservation = new Reservation();

        reservation.setProduct(product);
        reservation.setQuantity(requestedQuantity);
        reservation.setStatus(ReservationStatus.RESERVED);
        reservation.setCreatedAt(LocalDateTime.now());

        Reservation saved =
                reservationRepository.saveAndFlush(reservation);

        return new ReservationResponse(
                saved.getId(),
                product.getId(),
                saved.getQuantity(),
                saved.getStatus().name(),
                product.getAvailableStock(),
                "Stock reserved successfully"
        );
    }

    // --------------------------------
    // 6. RELEASE RESERVED STOCK
    // --------------------------------

    @Transactional
    public ReservationResponse releaseStock(Long reservationId) {

        // Lock reservation to prevent double release
        Reservation reservation =
                reservationRepository.findByIdForUpdate(reservationId)
                        .orElseThrow(() ->
                                new EntityNotFoundException(
                                        "Reservation not found"));

        if (reservation.getStatus() == ReservationStatus.RELEASED) {

            throw new ReservationAlreadyReleasedException(
                    "Reservation has already been released");
        }

        // Lock the associated product
        Long productId = reservation.getProduct().getId();

        Product product = productRepository.findByIdForUpdate(productId)
                .orElseThrow(() ->
                        new EntityNotFoundException("Product not found"));

        // Restore stock
        product.setAvailableStock(
                product.getAvailableStock() + reservation.getQuantity()
        );

        reservation.setStatus(ReservationStatus.RELEASED);

        productRepository.saveAndFlush(product);
        reservationRepository.saveAndFlush(reservation);

        return new ReservationResponse(
                reservation.getId(),
                product.getId(),
                reservation.getQuantity(),
                reservation.getStatus().name(),
                product.getAvailableStock(),
                "Stock released successfully"
        );
    }

    // --------------------------------
    // COMMON SKU VALIDATION
    // --------------------------------

    private void checkDuplicateSku(Long id, String sku) {

        if (productRepository.existsBySkuAndIdNot(sku, id)) {
            throw new DuplicateSkuException("SKU already exists");
        }
    }

    // --------------------------------
    // COMMON RESPONSE
    // --------------------------------

    private ProductResponse toProductResponse(
            Product product,
            String message) {

        return new ProductResponse(
                product.getId(),
                product.getName(),
                product.getSku(),
                product.getPrice(),
                product.getAvailableStock(),
                product.getVersion(),
                message
        );
    }
}
```

Important concurrency behavior: When a product is reserved, the transaction locks the product row, checks the stock, deducts the quantity, and creates the reservation record. Both database changes commit together. If anything fails, both changes roll back.

# 14. ProductController.java

java

```java

package com.ecom.inventory.controller;

import com.ecom.inventory.dto.*;
import com.ecom.inventory.service.InventoryService;

import jakarta.validation.Valid;

import lombok.RequiredArgsConstructor;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/products")
@RequiredArgsConstructor
public class ProductController {

    private final InventoryService inventoryService;

    // CREATE PRODUCT
    @PostMapping
    public ResponseEntity<ProductResponse> createProduct(
            @Valid @RequestBody ProductRequest request) {

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(inventoryService.createProduct(request));
    }

    // GET PRODUCT
    @GetMapping("/{id}")
    public ResponseEntity<ProductResponse> getProduct(
            @PathVariable Long id) {

        return ResponseEntity.ok(
                inventoryService.getProduct(id));
    }

    // GET ALL PRODUCTS
    @GetMapping
    public ResponseEntity<List<ProductResponse>> getAllProducts() {

        return ResponseEntity.ok(
                inventoryService.getAllProducts());
    }

    // OPTIMISTIC LOCKING
    @PutMapping("/optimistic/{id}")
    public ResponseEntity<ProductResponse> updateOptimistic(
            @PathVariable Long id,
            @Valid @RequestBody ProductUpdateRequest request) {

        return ResponseEntity.ok(
                inventoryService.updateOptimistic(id, request));
    }

    // PESSIMISTIC LOCKING - RESERVE STOCK
    @PostMapping("/{id}/reserve")
    public ResponseEntity<ReservationResponse> reserveStock(
            @PathVariable Long id,
            @Valid @RequestBody StockReservationRequest request) {

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(inventoryService.reserveStock(id, request));
    }

    // RELEASE STOCK
    @PostMapping("/reservations/{reservationId}/release")
    public ResponseEntity<ReservationResponse> releaseStock(
            @PathVariable Long reservationId) {

        return ResponseEntity.ok(
                inventoryService.releaseStock(reservationId));
    }
}
```

# 15. GlobalExceptionHandler.java

java

```java

package com.ecom.inventory.exception;

import jakarta.persistence.EntityNotFoundException;

import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.dao.PessimisticLockingFailureException;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;

import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(
            MethodArgumentNotValidException ex) {

        String message = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(error -> error.getDefaultMessage())
                .findFirst()
                .orElse("Validation failed");

        return ResponseEntity.badRequest()
                .body(Map.of("message", message));
    }

    @ExceptionHandler(DuplicateSkuException.class)
    public ResponseEntity<Map<String, String>> handleDuplicateSku(
            DuplicateSkuException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of("message", ex.getMessage()));
    }

    @ExceptionHandler(InsufficientStockException.class)
    public ResponseEntity<Map<String, String>> handleStock(
            InsufficientStockException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of("message", ex.getMessage()));
    }

    @ExceptionHandler(ReservationAlreadyReleasedException.class)
    public ResponseEntity<Map<String, String>> handleReleased(
            ReservationAlreadyReleasedException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of("message", ex.getMessage()));
    }

    @ExceptionHandler(EntityNotFoundException.class)
    public ResponseEntity<Map<String, String>> handleNotFound(
            EntityNotFoundException ex) {

        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(Map.of("message", ex.getMessage()));
    }

    @ExceptionHandler(OptimisticLockingFailureException.class)
    public ResponseEntity<Map<String, String>> handleOptimisticLock(
            OptimisticLockingFailureException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of(
                        "message",
                        "Product was modified by another transaction. Refresh and retry."
                ));
    }

    @ExceptionHandler(PessimisticLockingFailureException.class)
    public ResponseEntity<Map<String, String>> handlePessimisticLock(
            PessimisticLockingFailureException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of(
                        "message",
                        "Unable to acquire database lock. Please retry."
                ));
    }

    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<Map<String, String>> handleIntegrity(
            DataIntegrityViolationException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT)
                .body(Map.of(
                        "message",
                        "Product SKU already exists or violates a database constraint"
                ));
    }
}
```

# 16. Main application class

java

```java
package com.ecom.inventory;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class InventoryApplication {

    public static void main(String[] args) {
        SpringApplication.run(InventoryApplication.class, args);
    }
}
```

# 17. Postman testing

Your application base URL:

text

```text
http://localhost:10000/InventoryManagement
```

### Test 1: Create product

POST `/api/products`

json

```json
{
    "name": "Samsung Galaxy S25",
    "sku": "SAMSUNG-S25",
    "price": 79999.00,
    "availableStock": 10
}
```

Expected response: HTTP `201 CREATED`.

json

```json
{
    "id": 1,
    "name": "Samsung Galaxy S25",
    "sku": "SAMSUNG-S25",
    "price": 79999.00,
    "availableStock": 10,
    "version": 0,
    "message": "Product created successfully"
}
```

### Test 2: Optimistic locking

GET `/api/products/1`

Suppose the current version is `0`.

Now update:

PUT `/api/products/optimistic/1`

json

```json
{
    "name": "Samsung Galaxy S25 Updated",
    "sku": "SAMSUNG-S25",
    "price": 74999.00,
    "version": 0
}
```

Expected:

json

```json
{
    "id": 1,
    "name": "Samsung Galaxy S25 Updated",
    "sku": "SAMSUNG-S25",
    "price": 74999.00,
    "availableStock": 10,
    "version": 1,
    "message": "Product updated successfully"
}
```

If you submit another update with version `0`, you should receive HTTP `409 CONFLICT`.

### Test 3: Reserve stock

POST `/api/products/1/reserve`

json

```json
{
    "quantity": 5
}
```

Expected:

json

```json
{
    "reservationId": 1,
    "productId": 1,
    "quantity": 5,
    "status": "RESERVED",
    "availableStock": 5,
    "message": "Stock reserved successfully"
}
```

### Test 4: Insufficient stock

Try reserving 8 units when only 5 are available.

json

```json
{
    "quantity": 8
}
```

Expected: HTTP `409 CONFLICT`.

json

```json
{
    "message": "Insufficient stock. Available: 5"
}
```

The database stock remains 5.

### Test 5: Release reservation

POST `/api/products/reservations/1/release`

No request body required.

Expected:

json

```json
{
    "reservationId": 1,
    "productId": 1,
    "quantity": 5,
    "status": "RELEASED",
    "availableStock": 10,
    "message": "Stock released successfully"
}
```

If you release the same reservation again, the API returns HTTP `409 CONFLICT`.

# 18. Most important: Concurrent request assessment

This is the main practical challenge.

Concurrency challengeAssume the initial stock is 10.

Two customers request stock simultaneously:

Initial inventory

# 10 units

Customer A

# 7

Requested units

Customer B

# 5

Requested units

Expected result

- One reservation succeeds.
- The other reservation fails due to insufficient stock.
- Available stock never becomes negative.

Possible outcomes:

| First request to acquire lock | Result | Remaining stock |
| --- | --- | --- |
| Customer A (7) | A succeeds, B fails | 3 |
| Customer B (5) | B succeeds, A fails | 5 |

The result depends on which transaction acquires the database lock first.

Why does this work?

Your repository executes:

sql

```sql
SELECT *
FROM products
WHERE id = ?
FOR UPDATE;
```

MySQL InnoDB ensures that only one transaction at a time holds the exclusive lock on that product row.

The second transaction waits. After the first commits, the second reads the updated stock and checks availability again.

## 19. Database verification

Execute in MySQL:

sql

```sql
USE choreography_ms;

SELECT * FROM products;

SELECT * FROM stock_reservations;
```

Expected product table:

| id | name | sku | available\_stock | version |
| --- | --- | --- | --- | --- |
| 1 | Samsung Galaxy S25 | SAMSUNG-S25 | 3 or 5 | Updated automatically |

Expected reservation table will contain only successful reservations.

Database configuration note: Your existing Docker MySQL setup creates `choreography_ms`, not `inventorydb`. To use the existing database, change the JDBC URL to:

yaml

```yaml
url: jdbc:mysql://localhost:3307/choreography_ms
```

# 20. Additional interview questions

Try answering these after completing the implementation.

1. Why do we use `@Version` for optimistic locking?
2. What happens when two transactions update the same version?
3. What is the difference between `PESSIMISTIC_READ` and `PESSIMISTIC_WRITE`?
4. Why must `FOR UPDATE` execute inside a transaction?
5. How does MySQL InnoDB prevent overselling?
6. What happens when a transaction encounters a deadlock?
7. Why do we use a reservation table instead of directly increasing stock during release?
8. How can we prevent duplicate reservation processing?
9. What is the difference between `save()` and `saveAndFlush()`?
10. How would you handle 10,000 simultaneous stock reservation requests?

## 21. Assessment checklist

Implementation progress

## 0/12

[ ]Create product with validation

[ ]Prevent duplicate SKU

[ ]Implement optimistic locking

[ ]Handle stale version updates

[ ]Implement pessimistic locking

[ ]Reserve stock transactionally

[ ]Prevent negative inventory

[ ]Release stock using reservation ID

[ ]Prevent double release

[ ]Test concurrent requests

[ ]Handle database deadlocks and lock timeouts

[ ]Verify database rollback

My recommendation: Complete this assessment before moving to an order-management system. The next logical challenge is combining inventory locking, order creation, payment processing, and Kafka-based event communication using the Saga pattern.

---

