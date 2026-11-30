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
