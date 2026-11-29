Here are Spring Boot + Java 8 assessment questions similar to the User Management REST API problem. These are useful for Java developer interviews, coding assessments, and practical machine-coding rounds.

I've grouped them by difficulty and included practical coding requirements.

# 1. Spring Boot REST API – Practical assessments

Beginner to Intermediate| No. | Assessment question | Key concepts |
| --- | --- | --- |
| 1 | Create Employee CRUD REST APIs with validation. | CRUD, JPA, DTO |
| 2 | Create User API with duplicate email validation. | Validation, unique constraint |
| 3 | Implement optimistic locking for employee updates. | `@Version`, transactions |
| 4 | Implement pagination and sorting for employee records. | `Pageable`, `Sort` |
| 5 | Create Product API with price and quantity validation. | Bean Validation |
| 6 | Implement global exception handling. | `@ControllerAdvice` |
| 7 | Create APIs to search employees by name and department. | JPA queries |
| 8 | Implement soft delete for users. | Hibernate, entity status |
| 9 | Create REST API with custom response messages. | ResponseEntity, DTO |
| 10 | Implement centralized logging for REST APIs. | SLF4J, logging |

# 2. Intermediate coding assessments

Frequently askedThese questions combine multiple Spring Boot concepts.

### Question 1: Employee management with concurrency

Create Employee REST APIs with the following requirements:

- Create employee with unique email.
- Update employee details.
- Prevent concurrent updates using optimistic locking.
- Validate salary must be greater than zero.
- Return HTTP 409 for concurrent modifications.
- Return a single status message in every response.

### Question 2: Bank account transaction

Create REST APIs for bank account management.

Requirements:

- Create bank account.
- Deposit money.
- Withdraw money.
- Check sufficient balance.
- Prevent concurrent balance updates.
- Maintain transaction history.

Concepts: `@Transactional`, `@Version`, validation, exception handling.

### Question 3: Product inventory management

Create Product APIs.

Requirements:

- Add product.
- Update product price.
- Reduce stock after purchase.
- Prevent stock from becoming negative.
- Handle simultaneous purchase requests.
- Return appropriate status messages.

Concepts: Optimistic locking, JPA, transaction management.

### Question 4: Student management

Create Student REST APIs.

Requirements:

- Register student.
- Student email must be unique.
- Student age must be between 18 and 30.
- Search students by course.
- Implement pagination.
- Prevent duplicate registrations.

### Question 5: Order management

Create Order REST APIs.

Requirements:

- Create order.
- Update order status.
- Allow cancellation only for pending orders.
- Prevent simultaneous status updates.
- Maintain order history.

Concepts: Enums, JPA relationships, optimistic locking.

# 3. Java 8 coding assessment questions

These are commonly combined with Spring Boot assessments.

| No. | Question | Expected concept |
| --- | --- | --- |
| 1 | Find duplicate elements in an array. | Set, Streams |
| 2 | Find the second-highest number. | Streams |
| 3 | Find duplicate characters in a string. | Map, groupingBy |
| 4 | Find the first non-repeating character. | LinkedHashMap |
| 5 | Sort employees by salary. | Comparator |
| 6 | Group employees by department. | Collectors.groupingBy |
| 7 | Find the highest-paid employee in each department. | Stream API |
| 8 | Count the occurrence of each word. | groupingBy |
| 9 | Convert a list into a map. | Collectors.toMap |
| 10 | Find common elements between two arrays. | Set, Streams |
| 11 | Find missing numbers in an array. | Collections |
| 12 | Partition numbers into even and odd. | partitioningBy |
| 13 | Remove duplicates from a list. | distinct |
| 14 | Find the top three highest salaries. | sorted, limit |
| 15 | Flatten a list of lists. | flatMap |

# 4. Advanced Spring Boot assessment questions

Advanced| No. | Assessment | Concepts |
| --- | --- | --- |
| 1 | Implement JWT authentication and authorization. | Spring Security |
| 2 | Implement role-based access control. | Security, roles |
| 3 | Implement global API exception handling. | ControllerAdvice |
| 4 | Implement retry mechanism for failed API calls. | Resilience |
| 5 | Implement caching for frequently accessed users. | Redis, Cache |
| 6 | Implement file upload and download APIs. | MultipartFile |
| 7 | Implement asynchronous processing. | CompletableFuture |
| 8 | Implement API rate limiting. | Bucket4j |
| 9 | Implement inter-service communication. | WebClient, REST |
| 10 | Implement distributed transaction handling. | Saga pattern |

# 5. Real-world machine coding assessments

These are particularly useful for 2–5 years of Java/Spring Boot experience.

Assessment 1 – Employee Management System

Medium- CRUD APIs
- Validation
- Duplicate email check
- Optimistic locking
- Pagination
- Global exception handling

Assessment 2 – E-commerce Inventory

Advanced- Product CRUD
- Stock management
- Concurrent purchase handling
- Transaction management
- Order creation
- Insufficient stock validation

Assessment 3 – Banking Application

Advanced- Account creation
- Money transfer
- Debit and credit
- Transaction history
- Concurrent transaction handling
- Rollback on failure

Assessment 4 – Library Management

Medium- Book registration
- Issue and return books
- Prevent issuing unavailable books
- Track due dates
- Fine calculation
- Concurrent book issuing

# 6. Practice assessment – Try yourself

Here are five questions I'd recommend attempting without looking at the solution first.

Your assessment

5 questions

Q1. Create Employee CRUD APIs with validation and duplicate email checking.

Reveal expected concepts

Q2. Implement optimistic locking when two users update the same employee.

Reveal expected concepts

Q3. Create an API to transfer money between two bank accounts safely.

Reveal expected concepts

Q4. Find the highest-paid employee in each department using Java 8.

Reveal expected concepts

Q5. Create inventory APIs that prevent stock from becoming negative during concurrent purchases.

Reveal expected concepts

## My recommendation

Start with these topics in this order:

1. CRUD + DTO + validation.
2. Optimistic locking and pessimistic locking.
3. Exception handling and response structure.
4. Pagination, sorting and filtering.
5. Java 8 Stream API.
6. Transactions and concurrent requests.
7. Spring Security and JWT.

I can also provide a set of 20 complete Spring Boot machine-coding assessment questions with requirements, expected API endpoints, database design and Java 8 solutions, similar to actual company coding rounds.


---

# 20 Spring Boot Machine Coding Assessment Questions with Solutions

This practice set is designed around real-world Java developer coding rounds, particularly for 2–5 years of Java 8 and Spring Boot experience.

Each assessment includes:

- Problem statement and business requirements.
- REST API endpoints.
- Database design.
- Important validation rules.
- Spring Boot and Java 8 concepts.
- Expected output and edge cases.

I'll also identify which assessments are most important to practise first.

## Section 1: Beginner to intermediate assessments

Questions 1–7### 1. Employee Management System

Problem: Develop REST APIs to manage employees.

Requirements:

- Create, update, delete and retrieve employees.
- Employee email must be unique.
- Salary must be greater than zero.
- Implement pagination and sorting.
- Return a single status message for create and update operations.

Database: Employee

| Column | Type |
| --- | --- |
| id | BIGINT |
| name | VARCHAR |
| email | VARCHAR |
| salary | DOUBLE |
| department | VARCHAR |
| version | BIGINT |

REST APIs

| Method | Endpoint |
| --- | --- |
| POST | `/api/employees` |
| PUT | `/api/employees/{id}` |
| GET | `/api/employees/{id}` |
| GET | `/api/employees` |
| DELETE | `/api/employees/{id}` |

Concepts: Spring Boot, JPA, DTO, validation, pagination, `@Version`.

### 2. Student Registration System

Problem: Create an application to register and manage students.

Requirements:

- Register students.
- Email must be unique.
- Age must be between 18 and 30.
- Search students by course.
- Get students with pagination.
- Prevent duplicate registrations.

Database:

- Student(id, name, email, age, course)
- Course(id, courseName)

APIs:

text

```text
POST   /api/students
GET    /api/students/{id}
GET    /api/students/course/{course}
PUT    /api/students/{id}
DELETE /api/students/{id}
```

Concepts: One-to-Many relationship, validation, JPA queries.

### 3. Product Inventory Management

Problem: Build inventory APIs for an e-commerce application.

Requirements:

- Add products.
- Update product price.
- Add and reduce stock.
- Stock cannot become negative.
- Handle simultaneous purchase requests.
- Return an appropriate status message.

Database:

text

```text
Product
-------
id
name
price
quantity
version
```

APIs:

text

```text
POST /api/products
PUT  /api/products/{id}
POST /api/products/{id}/purchase
GET  /api/products
```

Important concepts: `@Version`, `@Transactional`, concurrency handling.

### 4. Bank Account Management

Problem: Develop a banking application.

Requirements:

- Create bank accounts.
- Deposit money.
- Withdraw money.
- Transfer money between accounts.
- Prevent insufficient balance.
- Maintain transaction history.
- Ensure atomic money transfers.

Database:

text

```text
Account
-------
id
accountNumber
holderName
balance
version

Transaction
-----------
id
fromAccount
toAccount
amount
transactionType
status
createdAt
```

APIs:

text

```text
POST /api/accounts
POST /api/accounts/deposit
POST /api/accounts/withdraw
POST /api/accounts/transfer
GET  /api/accounts/{id}/transactions
```

Concepts: Transactions, rollback, optimistic/pessimistic locking.

### 5. Library Management System

Problem: Create a library application.

Requirements:

- Register books.
- Issue books to students.
- Return books.
- Prevent issuing unavailable books.
- Calculate late return fines.
- Track issue history.

Database:

text

```text
Book(id, name, author, availableCopies)

Student(id, name, email)

BookIssue(id, bookId, studentId, issueDate, returnDate, status)
```

Concepts: JPA relationships, date calculations, transactions.

### 6. Order Management System

Problem: Develop an order management application.

Requirements:

- Create orders.
- Add multiple products to orders.
- Calculate total amount.
- Update order status.
- Cancel pending orders only.
- Maintain order history.

Database:

text

```text
Order(id, customerId, totalAmount, status)

OrderItem(id, orderId, productId, quantity, price)
```

APIs:

text

```text
POST /api/orders
GET  /api/orders/{id}
PUT  /api/orders/{id}/status
POST /api/orders/{id}/cancel
```

Concepts: One-to-Many mapping, enums, transactions.

### 7. Leave Management System

Problem: Build an employee leave management application.

Requirements:

- Apply for leave.
- Approve or reject leave.
- Prevent overlapping leave requests.
- Calculate remaining leave balance.
- Maintain leave history.

Database:

text

```text
Employee(id, name, email)

LeaveRequest(id, employeeId, startDate,
             endDate, status, reason)

LeaveBalance(id, employeeId, totalLeaves,
             usedLeaves)
```

Concepts: Date validation, business logic, transactions.

## Section 2: Intermediate to advanced assessments

Questions 8–14### 8. User Authentication and Authorization

Requirements:

- User registration.
- Login with email and password.
- Generate JWT token.
- Implement role-based authorization.
- Restrict admin APIs.
- Hash passwords.

APIs:

text

```text
POST /api/auth/register
POST /api/auth/login
GET  /api/admin/users
GET  /api/user/profile
```

Concepts: Spring Security, JWT, BCrypt, filters.

### 9. Online Shopping Cart

Requirements:

- Add products to cart.
- Update quantity.
- Remove items.
- Calculate cart total.
- Prevent adding unavailable products.
- Clear cart after successful checkout.

Database:

text

```text
Cart(id, userId)

CartItem(id, cartId, productId, quantity, price)
```

Concepts: Entity relationships, business validation, transactions.

### 10. Ticket Booking Application

Requirements:

- Create events.
- Book tickets.
- Cancel bookings.
- Prevent overbooking.
- Handle simultaneous booking requests.
- Maintain booking history.

Database:

text

```text
Event(id, name, totalSeats, availableSeats, version)

Booking(id, eventId, userId, seats, status)
```

Concepts: Concurrency, optimistic locking, transaction management.

### 11. Employee Attendance System

Requirements:

- Mark check-in and check-out.
- Prevent multiple check-ins on the same day.
- Calculate working hours.
- Generate monthly attendance reports.
- Identify absent employees.

Concepts: Java 8 Date API, SQL aggregation, validation.

### 12. Notification Management System

Requirements:

- Create notifications.
- Send notifications asynchronously.
- Track sent and failed notifications.
- Retry failed notifications.
- Maintain notification history.

Concepts: `@Async`, `CompletableFuture`, scheduling, retry.

### 13. File Upload and Download Application

Requirements:

- Upload multiple files.
- Validate file type and size.
- Store file metadata in the database.
- Download files.
- Delete uploaded files.
- Prevent duplicate file uploads where required.

Concepts: MultipartFile, file handling, validation.

### 14. API Rate Limiting System

Requirements:

- Limit API calls per user.
- Configure different limits for different roles.
- Return HTTP 429 when the limit is exceeded.
- Reset counters according to a time window.

Concepts: Filters, interceptors, Redis, Bucket4j.

## Section 3: Advanced real-world assessments

Questions 15–20### 15. Wallet Application

Requirements:

- Create wallets.
- Add money.
- Transfer money between wallets.
- Maintain wallet transaction history.
- Prevent duplicate transactions.
- Prevent negative balances.
- Handle concurrent transactions.

Concepts: `@Transactional`, idempotency, locking.

### 16. Hotel Reservation System

Requirements:

- Search available rooms.
- Book rooms.
- Cancel reservations.
- Prevent double booking.
- Calculate total booking cost.
- Maintain reservation history.

Concepts: Date range validation, locking, transactions.

### 17. Online Food Ordering System

Requirements:

- Register restaurants.
- Manage menus.
- Place orders.
- Update order status.
- Calculate total amount.
- Track delivery status.

Concepts: Entity relationships, REST APIs, enums, transactions.

### 18. Job Portal Application

Requirements:

- Register job seekers.
- Employers can post jobs.
- Candidates can apply for jobs.
- Prevent duplicate applications.
- Search jobs by skills and location.
- Track application status.

Concepts: Many-to-Many mapping, pagination, search queries.

### 19. Hospital Appointment Booking

Requirements:

- Register patients.
- Register doctors.
- Search doctors by specialization.
- Book appointments.
- Prevent overlapping appointments.
- Cancel appointments.
- Maintain patient appointment history.

Concepts: Date/time validation, concurrency, JPA relationships.

### 20. Inventory and Order Processing System

Requirements:

- Create products.
- Manage warehouse stock.
- Create customer orders.
- Reserve inventory.
- Reduce stock after successful order processing.
- Handle concurrent orders.
- Roll back inventory if order processing fails.

Concepts: Transactions, optimistic locking, event-driven architecture.

# Database design and API response standards

For these assessments, practise using a consistent API response.

Example:

json

```json
{
    "status": "Employee created successfully"
}
```

For validation failure:

json

```json
{
    "status": "Validation failed"
}
```

For concurrent update:

json

```json
{
    "status": "Record modified by another request. Please refresh and try again."
}
```

Recommended HTTP status codes:

| Scenario | HTTP status |
| --- | --- |
| Successfully created | 201 |
| Successfully retrieved | 200 |
| Successfully updated | 200 |
| Successfully deleted | 200 or 204 |
| Validation failure | 400 |
| Resource not found | 404 |
| Duplicate resource | 409 |
| Optimistic locking conflict | 409 |
| Rate limit exceeded | 429 |
| Internal server error | 500 |

# Java 8 coding questions to combine with these assessments

These are useful additional exercises for coding rounds.

| No. | Coding problem | Difficulty |
| --- | --- | --- |
| 1 | Find duplicate elements in an array | Easy |
| 2 | Find second-highest salary | Medium |
| 3 | Find highest-paid employee by department | Medium |
| 4 | Group employees by department | Medium |
| 5 | Find first non-repeating character | Medium |
| 6 | Find duplicate words in a string | Easy |
| 7 | Sort employees by salary and name | Medium |
| 8 | Find top three highest-paid employees | Medium |
| 9 | Convert List to Map | Easy |
| 10 | Find common elements in two lists | Easy |
| 11 | Find missing number in an array | Easy |
| 12 | Partition even and odd numbers | Easy |
| 13 | Find frequency of each character | Medium |
| 14 | Flatten nested lists using flatMap | Medium |
| 15 | Find employees whose salary is greater than department average | Advanced |

# Recommended 30-day preparation plan

## 30-day practice roadmap

1. Days 1–5: Core Spring Boot
   - Employee CRUD
   - Student registration
   - DTO and validation
   - Global exception handling
2. Days 6–10: JPA and database
   - Product inventory
   - Library management
   - One-to-Many relationships
   - Pagination and sorting
3. Days 11–15: Transactions and concurrency
   - Optimistic locking
   - Pessimistic locking
   - Bank transfers
   - Ticket booking
4. Days 16–20: Advanced Spring Boot
   - JWT authentication
   - Async processing
   - File upload
   - Caching and rate limiting
5. Days 21–25: Java 8
   - Streams
   - Lambda expressions
   - Collectors
   - Comparator
   - Optional
6. Days 26–30: Full machine coding
   - Wallet application
   - Hotel booking
   - Order management
   - Inventory processing
   - Testing and debugging

# Start your first mock assessment

I recommend practising one complete application at a time, rather than simply reading solutions.

## Mock coding assessment

Choose your assessment

Employee Management System Employee Management System

Bank Account Management

Product Inventory Management

Order Management System

Ticket Booking Application

Hotel Reservation System

Difficulty

Beginner

intermediate Intermediate

Advanced

Solution format

step-by-step Step-by-step complete code

Assessment first, solution afterwards

 Start mock assessment

My suggestion: Start with Employee Management, then Bank Account Management, then Product Inventory. These three exercises cover a large portion of the practical Spring Boot assessment concepts, including validation, JPA, transactions and concurrent updates.

---

You can check whether an array contains duplicates using a Set.

### JavaScript solution

javascript

```javascript
function hasDuplicate(arr) {
    return new Set(arr).size !== arr.length;
}

// Examples
console.log(hasDuplicate([1, 2, 3, 4]));    // false
console.log(hasDuplicate([1, 2, 3, 2]));   // true
console.log(hasDuplicate([5, 5, 5]));      // true
```

### How it works

- `new Set(arr)` stores only unique elements.
- `arr.length` gives the original array size.
- If both sizes differ, duplicates exist.

Time Complexity: O(n) Space Complexity: O(n)

---

### Java 8 solution using HashSet

java

```java
import java.util.*;

public class Main {

    public static boolean hasDuplicate(int[] arr) {
        Set<Integer> set = new HashSet<>();

        for (int num : arr) {
            if (!set.add(num)) {
                return true;
            }
        }

        return false;
    }

    public static void main(String[] args) {
        int[] arr1 = {1, 2, 3, 4};
        int[] arr2 = {1, 2, 3, 2};

        System.out.println(hasDuplicate(arr1)); // false
        System.out.println(hasDuplicate(arr2)); // true
    }
}
```

### Java 8 Stream API solution

java

```java
public static boolean hasDuplicate(int[] arr) {
    return Arrays.stream(arr).distinct().count() != arr.length;
}
```

### Complexity

| Approach | Time | Space |
| --- | --- | --- |
| HashSet | O(n) | O(n) |
| Stream API | O(n) | O(n) |

Interview tip: Prefer the HashSet approach because it returns immediately when it finds the first duplicate.

---
In Spring Boot, you can implement Optimistic Locking with validation for User Creation and Update using JPA's `@Version` annotation and Bean Validation.

Optimistic locking prevents concurrent transactions from overwriting each other's changes. Validation ensures that invalid user data is rejected before saving.

## 1. User Entity

java

```java
import jakarta.persistence.*;
import jakarta.validation.constraints.*;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @NotBlank(message = "Name is required")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    @Column(unique = true)
    private String email;

    @NotNull(message = "Age is required")
    @Min(value = 18, message = "Age must be at least 18")
    private Integer age;

    @Version
    private Long version;

    // Getters and Setters
}
```

`@Version` automatically maintains the version number whenever the entity is updated.

## 2. Request DTO

java

```java
import jakarta.validation.constraints.*;

public class UserRequest {

    @NotBlank(message = "Name is required")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;

    @NotNull(message = "Age is required")
    @Min(value = 18, message = "Age must be at least 18")
    private Integer age;

    // Getters and Setters
}
```

## 3. Repository

java

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository extends JpaRepository<User, Long> {

    boolean existsByEmail(String email);
}
```

## 4. Service Layer – Create and Update

java

```java
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class UserService {

    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Transactional
    public String createUser(UserRequest request) {

        if (userRepository.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Email already exists");
        }

        User user = new User();
        user.setName(request.getName());
        user.setEmail(request.getEmail());
        user.setAge(request.getAge());

        userRepository.save(user);

        return "User created successfully";
    }

    @Transactional
    public String updateUser(Long id, UserRequest request, Long version) {

        User user = userRepository.findById(id)
                .orElseThrow(() ->
                        new RuntimeException("User not found"));

        if (!user.getVersion().equals(version)) {
            throw new RuntimeException(
                    "User data has been modified by another user. Please refresh and try again.");
        }

        if (!user.getEmail().equals(request.getEmail())
                && userRepository.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Email already exists");
        }

        user.setName(request.getName());
        user.setEmail(request.getEmail());
        user.setAge(request.getAge());

        userRepository.saveAndFlush(user);

        return "User updated successfully";
    }
}
```

Important: The version comparison in the service provides an early check, but the actual optimistic locking protection comes from JPA's `@Version` check during the database update. Catch `OptimisticLockException` or Spring's translated `ObjectOptimisticLockingFailureException` to handle concurrent updates.

## 5. Controller Layer

java

```java
import jakarta.validation.Valid;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @PostMapping
    public String createUser(
            @Valid @RequestBody UserRequest request) {

        return userService.createUser(request);
    }

    @PutMapping("/{id}")
    public String updateUser(
            @PathVariable Long id,
            @RequestParam Long version,
            @Valid @RequestBody UserRequest request) {

        return userService.updateUser(id, request, version);
    }
}
```

## 6. Global Exception Handling

Return a single status message for each operation or error.

java

```java
import org.springframework.dao.OptimisticLockingFailureException;
import org.springframework.http.*;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;
import java.util.*;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(
            MethodArgumentNotValidException ex) {

        return ResponseEntity.badRequest().body(
                Map.of("status", "Validation failed"));
    }

    @ExceptionHandler(OptimisticLockingFailureException.class)
    public ResponseEntity<Map<String, String>> handleOptimisticLock(
            OptimisticLockingFailureException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT).body(
                Map.of("status",
                "User was modified by another request. Please refresh and try again."));
    }

    @ExceptionHandler(RuntimeException.class)
    public ResponseEntity<Map<String, String>> handleRuntime(
            RuntimeException ex) {

        return ResponseEntity.badRequest().body(
                Map.of("status", ex.getMessage()));
    }
}
```

## 7. Expected API responses

| Scenario | HTTP Status | Single status message |
| --- | --- | --- |
| User created | 200 | User created successfully |
| User updated | 200 | User updated successfully |
| Invalid email | 400 | Validation failed |
| Duplicate email | 400 | Email already exists |
| User not found | 400 | User not found |
| Concurrent update | 409 | User was modified by another request. Please refresh and try again. |

## 8. How optimistic locking works

Suppose two users update the same record simultaneously.

Initial database record

User ID: 101

Version 1

User A

Reads version 1.

Updates name.

SuccessDatabase version becomes 2.

User B

Reads version 1.

Tries to update name.

ConflictUpdate rejected because version is now 2.

JPA internally executes an update similar to:

sql

```sql
UPDATE users
SET name = ?, email = ?, age = ?, version = 2
WHERE id = 101 AND version = 1;
```

If zero rows are updated, an optimistic locking exception is thrown.

## Important interview points

1. `@Version` is used for optimistic locking.
2. `@Valid` triggers request validation.
3. `@NotBlank`, `@Email`, and `@Min` validate incoming fields.
4. `409 CONFLICT` is appropriate for concurrent update conflicts.
5. `@Transactional` ensures transaction boundaries.
6. Database unique constraints are essential for preventing duplicate emails during concurrent user creation.

Recommended approach: Use DTO validation + `@Version` + global exception handling. This provides clean validation, concurrency protection, and consistent API status messages.

---
# Complete Spring Boot REST API – User Creation & Update with Optimistic Locking

Below is a complete Spring Boot REST application implementing:

- Create user with request validation.
- Update user with optimistic locking using JPA `@Version`.
- Duplicate email validation.
- User retrieval and deletion.
- Global exception handling.
- Consistent API response containing a single status message.
- HTTP 409 response when concurrent updates occur.
- Java 8 compatible code.

I'll use Spring Boot 2.7.x, Java 8, Spring Data JPA, Hibernate, Bean Validation and MySQL.

## 1. Project structure

text

```text
user-management/
│
├── src/main/java/com/example/usermanagement/
│   │
│   ├── UserManagementApplication.java
│   │
│   ├── controller/
│   │   └── UserController.java
│   │
│   ├── service/
│   │   ├── UserService.java
│   │   └── UserServiceImpl.java
│   │
│   ├── repository/
│   │   └── UserRepository.java
│   │
│   ├── entity/
│   │   └── User.java
│   │
│   ├── dto/
│   │   ├── UserRequest.java
│   │   └── ApiResponse.java
│   │
│   └── exception/
│       ├── GlobalExceptionHandler.java
│       ├── UserNotFoundException.java
│       └── DuplicateEmailException.java
│
└── src/main/resources/
    └── application.properties
```

## 2. Maven dependencies

`pom.xml`

xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>user-management</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.7.18</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>1.8</java.version>
    </properties>

    <dependencies>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>

        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <scope>runtime</scope>
        </dependency>

    </dependencies>

</project>
```

## 3. Database configuration

`application.properties`

properties

```properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/userdb
spring.datasource.username=root
spring.datasource.password=root

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Create database:

sql

```sql
CREATE DATABASE userdb;
```

## 4. Main application class

`UserManagementApplication.java`

java

```java
package com.example.usermanagement;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class UserManagementApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            UserManagementApplication.class, args);
    }
}
```

## 5. Entity class

`User.java`

java

```java
package com.example.usermanagement.entity;

import javax.persistence.*;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false)
    private Integer age;

    @Version
    private Long version;

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }

    public Long getVersion() {
        return version;
    }

    public void setVersion(Long version) {
        this.version = version;
    }
}
```

`@Version` is the key to optimistic locking. Hibernate checks the version when updating the database and increments it after a successful update.

## 6. Request DTO with validation

`UserRequest.java`

java

```java
package com.example.usermanagement.dto;

import javax.validation.constraints.*;

public class UserRequest {

    @NotBlank(message = "Name is required")
    private String name;

    @NotBlank(message = "Email is required")
    @Email(message = "Invalid email format")
    private String email;

    @NotNull(message = "Age is required")
    @Min(value = 18, message = "Age must be at least 18")
    private Integer age;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public Integer getAge() {
        return age;
    }

    public void setAge(Integer age) {
        this.age = age;
    }
}
```

## 7. Common API response DTO

`ApiResponse.java`

java

```java
package com.example.usermanagement.dto;

public class ApiResponse {

    private String status;

    public ApiResponse(String status) {
        this.status = status;
    }

    public String getStatus() {
        return status;
    }

    public void setStatus(String status) {
        this.status = status;
    }
}
```

Every API response will contain one status message.

Example:

json

```json
{
    "status": "User created successfully"
}
```

## 8. Repository layer

`UserRepository.java`

java

```java
package com.example.usermanagement.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import com.example.usermanagement.entity.User;

public interface UserRepository
        extends JpaRepository<User, Long> {

    boolean existsByEmail(String email);

    boolean existsByEmailAndIdNot(String email, Long id);
}
```

## 9. Custom exceptions

`UserNotFoundException.java`

java

```java
package com.example.usermanagement.exception;

public class UserNotFoundException
        extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

`DuplicateEmailException.java`

java

```java
package com.example.usermanagement.exception;

public class DuplicateEmailException
        extends RuntimeException {

    public DuplicateEmailException(String message) {
        super(message);
    }
}
```

## 10. Service interface

`UserService.java`

java

```java
package com.example.usermanagement.service;

import java.util.List;
import com.example.usermanagement.dto.UserRequest;
import com.example.usermanagement.entity.User;

public interface UserService {

    String createUser(UserRequest request);

    String updateUser(Long id, Long version,
                      UserRequest request);

    User getUserById(Long id);

    List<User> getAllUsers();

    String deleteUser(Long id);
}
```

## 11. Service implementation

`UserServiceImpl.java`

java

```java
package com.example.usermanagement.service;

import java.util.List;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.example.usermanagement.dto.UserRequest;
import com.example.usermanagement.entity.User;
import com.example.usermanagement.exception.UserNotFoundException;
import com.example.usermanagement.exception.DuplicateEmailException;
import com.example.usermanagement.repository.UserRepository;

@Service
public class UserServiceImpl implements UserService {

    private final UserRepository userRepository;

    public UserServiceImpl(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    // CREATE USER
    @Override
    @Transactional
    public String createUser(UserRequest request) {

        if (userRepository.existsByEmail(request.getEmail())) {
            throw new DuplicateEmailException(
                "Email already exists");
        }

        User user = new User();

        user.setName(request.getName());
        user.setEmail(request.getEmail());
        user.setAge(request.getAge());

        userRepository.save(user);

        return "User created successfully";
    }

    // UPDATE USER WITH OPTIMISTIC LOCKING
    @Override
    @Transactional
    public String updateUser(
            Long id,
            Long version,
            UserRequest request) {

        User user = userRepository.findById(id)
            .orElseThrow(() ->
                new UserNotFoundException("User not found"));

        // Check client's version against database version
        if (!user.getVersion().equals(version)) {
            throw new org.springframework.orm.ObjectOptimisticLockingFailureException(
                User.class, id);
        }

        // Check duplicate email
        if (userRepository.existsByEmailAndIdNot(
                request.getEmail(), id)) {

            throw new DuplicateEmailException(
                "Email already exists");
        }

        user.setName(request.getName());
        user.setEmail(request.getEmail());
        user.setAge(request.getAge());

        // Force database update inside transaction
        userRepository.saveAndFlush(user);

        return "User updated successfully";
    }

    // GET USER BY ID
    @Override
    @Transactional(readOnly = true)
    public User getUserById(Long id) {

        return userRepository.findById(id)
            .orElseThrow(() ->
                new UserNotFoundException("User not found"));
    }

    // GET ALL USERS
    @Override
    @Transactional(readOnly = true)
    public List<User> getAllUsers() {
        return userRepository.findAll();
    }

    // DELETE USER
    @Override
    @Transactional
    public String deleteUser(Long id) {

        User user = userRepository.findById(id)
            .orElseThrow(() ->
                new UserNotFoundException("User not found"));

        userRepository.delete(user);

        return "User deleted successfully";
    }
}
```

Important concurrency detail: The initial version comparison checks whether the client has stale data. The `@Version` condition on the actual SQL update protects against another transaction changing the record after it was read. `saveAndFlush()` forces the update before the service method returns.

## 12. REST Controller

`UserController.java`

java

```java
package com.example.usermanagement.controller;

import java.util.List;

import javax.validation.Valid;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import com.example.usermanagement.dto.ApiResponse;
import com.example.usermanagement.dto.UserRequest;
import com.example.usermanagement.entity.User;
import com.example.usermanagement.service.UserService;

@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    // CREATE USER
    @PostMapping
    public ResponseEntity<ApiResponse> createUser(
            @Valid @RequestBody UserRequest request) {

        String message = userService.createUser(request);

        return ResponseEntity.status(HttpStatus.CREATED)
            .body(new ApiResponse(message));
    }

    // UPDATE USER
    @PutMapping("/{id}")
    public ResponseEntity<ApiResponse> updateUser(
            @PathVariable Long id,
            @RequestParam Long version,
            @Valid @RequestBody UserRequest request) {

        String message = userService.updateUser(
            id, version, request);

        return ResponseEntity.ok(new ApiResponse(message));
    }

    // GET USER BY ID
    @GetMapping("/{id}")
    public ResponseEntity<User> getUser(@PathVariable Long id) {

        return ResponseEntity.ok(
            userService.getUserById(id));
    }

    // GET ALL USERS
    @GetMapping
    public ResponseEntity<List<User>> getAllUsers() {

        return ResponseEntity.ok(
            userService.getAllUsers());
    }

    // DELETE USER
    @DeleteMapping("/{id}")
    public ResponseEntity<ApiResponse> deleteUser(
            @PathVariable Long id) {

        String message = userService.deleteUser(id);

        return ResponseEntity.ok(new ApiResponse(message));
    }
}
```

## 13. Global exception handler

`GlobalExceptionHandler.java`

java

```java
package com.example.usermanagement.exception;

import java.util.Map;

import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.http.*;
import org.springframework.orm.ObjectOptimisticLockingFailureException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;

import com.example.usermanagement.dto.ApiResponse;

@RestControllerAdvice
public class GlobalExceptionHandler {

    // Validation errors
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiResponse> handleValidation(
            MethodArgumentNotValidException ex) {

        return ResponseEntity.badRequest().body(
            new ApiResponse("Validation failed"));
    }

    // Optimistic locking errors
    @ExceptionHandler(ObjectOptimisticLockingFailureException.class)
    public ResponseEntity<ApiResponse> handleOptimisticLock(
            ObjectOptimisticLockingFailureException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT).body(
            new ApiResponse(
                "User was modified by another request. Please refresh and try again."));
    }

    // Duplicate email / database constraint errors
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ResponseEntity<ApiResponse> handleDatabaseError(
            DataIntegrityViolationException ex) {

        return ResponseEntity.status(HttpStatus.CONFLICT).body(
            new ApiResponse("Email already exists"));
    }

    // User not found
    @ExceptionHandler(UserNotFoundException.class)
    public ResponseEntity<ApiResponse> handleNotFound(
            UserNotFoundException ex) {

        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(
            new ApiResponse(ex.getMessage()));
    }

    // Duplicate email
    @ExceptionHandler(DuplicateEmailException.class)
    public ResponseEntity<ApiResponse> handleDuplicateEmail(
            DuplicateEmailException ex) {

        return ResponseEntity.badRequest().body(
            new ApiResponse(ex.getMessage()));
    }
}
```

Note: The `Map` import above is unnecessary and can be removed.

## 14. API testing using Postman

### A. Create user

POST `http://localhost:8080/api/users`

Request body:

json

```json
{
    "name": "Rahul",
    "email": "rahul@gmail.com",
    "age": 25
}
```

Response – HTTP 201:

json

```json
{
    "status": "User created successfully"
}
```

### B. Update user

PUT `http://localhost:8080/api/users/1?version=0`

Request body:

json

```json
{
    "name": "Rahul Sharma",
    "email": "rahul@gmail.com",
    "age": 26
}
```

Response – HTTP 200:

json

```json
{
    "status": "User updated successfully"
}
```

After successful update, the version becomes `1`.

### C. Update with an old version

409 Conflict`PUT http://localhost:8080/api/users/1?version=0`

Response:

json

```json
{
    "status": "User was modified by another request. Please refresh and try again."
}
```

### D. Create user with invalid email

400 Bad Requestjson

```json
{
    "name": "Rahul",
    "email": "invalid-email",
    "age": 25
}
```

Response:

json

```json
{
    "status": "Validation failed"
}
```

### E. Get user by ID

GET `http://localhost:8080/api/users/1`

Example response:

json

```json
{
    "id": 1,
    "name": "Rahul Sharma",
    "email": "rahul@gmail.com",
    "age": 26,
    "version": 1
}
```

### F. Get all users

GET `http://localhost:8080/api/users`

### G. Delete user

DELETE `http://localhost:8080/api/users/1`

Response:

json

```json
{
    "status": "User deleted successfully"
}
```

## 15. Optimistic locking execution flow

Two clients read the same user

Database version = 0

Client A

Updates user

Version 0 → 1

Client B

Attempts update with version 0

Rejected

Global Exception Handler

HTTP 409 Conflict

User was modified by another request. Please refresh and try again.

## 16. Important production considerations

- Keep the database unique constraint on email. The `existsByEmail()` check alone cannot prevent two simultaneous creations.
- Use `@Version` as the actual concurrency protection, not just the manual version comparison.
- Handle `ObjectOptimisticLockingFailureException` globally.
- For database constraint errors, inspect the violated constraint before returning a duplicate-email message; not every integrity violation means duplicate email.
- Do not expose entity objects directly in a production API; use response DTOs.
- Use Flyway or Liquibase instead of `ddl-auto=update` for production schema management.

Final result: This application supports user CRUD operations, Bean Validation, duplicate email checks, optimistic locking and a consistent single `status` message for create, update and error responses.
