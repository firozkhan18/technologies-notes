# ACID Properties in Java (JDBC)

ACID stands for four important properties of database transactions. These properties ensure that database operations are reliable, accurate, and secure.

ACID is commonly used in Java applications when working with databases using JDBC, Spring Boot, Hibernate, etc.

## 1. Atomicity (A)

Meaning: All operations in a transaction must be completed successfully, or none of them should happen.

Example: Transferring ₹1,000 from Account A to Account B.

- Deduct ₹1,000 from Account A.
- Add ₹1,000 to Account B.

If adding money to Account B fails, the deduction from Account A must also be cancelled.

This is called Rollback.

## 2. Consistency (C)

Meaning: A transaction must maintain the database's rules and constraints.

Example:

- Account A has ₹5,000.
- Account B has ₹2,000.
- Transfer ₹1,000 from A to B.

After the transaction:

- Account A = ₹4,000.
- Account B = ₹3,000.

The total balance remains ₹7,000.

## 3. Isolation (I)

Meaning: Multiple transactions should not interfere with each other.

Example:

Two users try to withdraw money from the same bank account simultaneously.

Isolation ensures that transactions don't produce incorrect results due to conflicting operations.

Common isolation levels:

- READ UNCOMMITTED
- READ COMMITTED
- REPEATABLE READ
- SERIALIZABLE

## 4. Durability (D)

Meaning: Once a transaction is successfully committed, the changes are permanently saved.

Example:

You deposit ₹5,000 into your bank account.

Even if the application or system crashes after a successful commit, the deposited amount should remain saved in the database.

## Java JDBC Example of ACID

java

```java
import java.sql.*;

public class ACIDExample {

    public static void main(String[] args) {

        try {
            Connection con = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/bank",
                "root",
                "password"
            );

            // Disable auto commit
            con.setAutoCommit(false);

            try {
                Statement st = con.createStatement();

                // Deduct money from Account A
                st.executeUpdate(
                    "UPDATE accounts SET balance = balance - 1000 WHERE id = 1"
                );

                // Add money to Account B
                st.executeUpdate(
                    "UPDATE accounts SET balance = balance + 1000 WHERE id = 2"
                );

                // Save transaction
                con.commit();

                System.out.println("Transaction Successful!");

            } catch (Exception e) {

                // Undo transaction if any error occurs
                con.rollback();

                System.out.println("Transaction Failed!");

            }

            con.close();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## Important JDBC Methods

| Method | Purpose |
| --- | --- |
| `setAutoCommit(false)` | Starts manual transaction control |
| `commit()` | Saves transaction permanently |
| `rollback()` | Cancels transaction changes |
| `setTransactionIsolation()` | Sets isolation level |

## Interview Question: What is ACID in Java?

Answer:

ACID stands for Atomicity, Consistency, Isolation, and Durability. These are the four properties of database transactions that ensure data integrity and reliability.

Easy way to remember:

- A – All or Nothing
- C – Correct Data
- I – Independent Transactions
- D – Data Permanently Saved

Interview TipACID is a database transaction concept, not a feature exclusive to Java. Java supports ACID transactions through JDBC, JPA, Hibernate, and Spring transaction management.

---
# Transaction Propagation and Isolation in Java Spring Boot

In Spring Boot, Propagation and Isolation are two important concepts used in database transaction management.

Both are configured using the `@Transactional` annotation.

java

```java
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED
)
public void transferMoney() {
    // Database operations
}
```

Let's understand both with examples.

# 1. Transaction Propagation

Meaning: Transaction propagation defines how a transaction behaves when one transactional method calls another transactional method.

In simple words:

It decides whether to use an existing transaction or create a new transaction.

Spring provides 7 propagation types.

## Types of Transaction Propagation

| Propagation | Meaning |
| --- | --- |
| REQUIRED | Uses existing transaction or creates a new one |
| REQUIRES\_NEW | Always creates a new transaction |
| SUPPORTS | Uses existing transaction if available |
| NOT\_SUPPORTED | Executes without a transaction |
| MANDATORY | Requires an existing transaction |
| NEVER | Must not run inside a transaction |
| NESTED | Creates a nested transaction if supported |

### 1. REQUIRED (Default)

If a transaction already exists, use it.

Otherwise, create a new transaction.

java

```java
@Transactional(propagation = Propagation.REQUIRED)
public void methodA() {
    methodB();
}

@Transactional(propagation = Propagation.REQUIRED)
public void methodB() {
    // Database operation
}
```

Example: If methodA calls methodB, both participate in the same transaction.

### 2. REQUIRES\_NEW

Always creates a new transaction.

The existing transaction is suspended temporarily.

java

```java
@Transactional(propagation = Propagation.REQUIRED)
public void methodA() {
    methodB();
}

@Transactional(propagation = Propagation.REQUIRES_NEW)
public void methodB() {
    // Independent transaction
}
```

Example: Suppose methodA saves an order and methodB saves an audit log.

Even if methodA rolls back, methodB can commit independently.

### 3. SUPPORTS

If a transaction exists, use it.

If no transaction exists, execute without one.

java

```java
@Transactional(propagation = Propagation.SUPPORTS)
public void getData() {
    // Read database data
}
```

### 4. NOT\_SUPPORTED

Executes without a transaction.

If an existing transaction exists, Spring suspends it.

java

```java
@Transactional(propagation = Propagation.NOT_SUPPORTED)
public void processData() {
    // Runs without transaction
}
```

### 5. MANDATORY

An existing transaction is compulsory.

If no transaction exists, Spring throws an exception.

java

```java
@Transactional(propagation = Propagation.MANDATORY)
public void saveData() {
    // Must have an existing transaction
}
```

### 6. NEVER

The method must execute without an existing transaction.

If a transaction exists, Spring throws an exception.

java

```java
@Transactional(propagation = Propagation.NEVER)
public void method() {
    // No transaction allowed
}
```

### 7. NESTED

Creates a nested transaction using a savepoint within an existing transaction, if supported by the transaction manager.

java

```java
@Transactional(propagation = Propagation.NESTED)
public void nestedMethod() {
    // Nested transaction
}
```

If the nested transaction fails, it can roll back to its savepoint without necessarily rolling back the entire outer transaction.

# 2. Transaction Isolation

Meaning: Isolation defines how multiple transactions interact with each other when accessing the same database data simultaneously.

It prevents problems when multiple users access or modify the same records.

Spring provides 5 isolation levels.

## Types of Transaction Isolation

| Isolation | Dirty Read | Non-repeatable Read | Phantom Read |
| --- | --- | --- | --- |
| DEFAULT | Database-dependent | Database-dependent | Database-dependent |
| READ\_UNCOMMITTED | Possible | Possible | Possible |
| READ\_COMMITTED | Prevented | Possible | Possible |
| REPEATABLE\_READ | Prevented | Prevented | Possible |
| SERIALIZABLE | Prevented | Prevented | Prevented |

### First understand three problems

1. Dirty Read

Transaction A reads data modified by Transaction B before B commits.

If B rolls back, A has read data that was never committed.

2. Non-repeatable Read

Transaction A reads the same row twice but gets different values because Transaction B updated and committed that row between the reads.

3. Phantom Read

Transaction A executes the same query twice but gets additional or fewer rows because Transaction B inserted or deleted matching rows and committed.

## Five Isolation Levels

### 1. DEFAULT

Uses the default isolation level of the database.

java

```java
@Transactional(isolation = Isolation.DEFAULT)
public void method() {
}
```

### 2. READ\_UNCOMMITTED

Allows reading uncommitted data from other transactions.

- Dirty Read: Possible.
- Non-repeatable Read: Possible.
- Phantom Read: Possible.

java

```java
@Transactional(isolation = Isolation.READ_UNCOMMITTED)
public void method() {
}
```

### 3. READ\_COMMITTED

A transaction can read only committed data.

- Dirty Read: Prevented.
- Non-repeatable Read: Possible.
- Phantom Read: Possible.

java

```java
@Transactional(isolation = Isolation.READ_COMMITTED)
public void method() {
}
```

### 4. REPEATABLE\_READ

If a transaction reads the same row multiple times, it sees the same committed row values throughout that transaction.

- Dirty Read: Prevented.
- Non-repeatable Read: Prevented.
- Phantom Read: Database-dependent.

java

```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
public void method() {
}
```

### 5. SERIALIZABLE

The strictest isolation level.

Transactions behave as if they were executed one after another.

- Dirty Read: Prevented.
- Non-repeatable Read: Prevented.
- Phantom Read: Prevented.

java

```java
@Transactional(isolation = Isolation.SERIALIZABLE)
public void method() {
}
```

# 3. Propagation vs Isolation

| Propagation | Isolation |
| --- | --- |
| Defines transaction behavior | Defines transaction data visibility |
| Controls transaction boundaries | Controls concurrent data access |
| 7 types | 5 levels |
| Example: REQUIRED | Example: READ\_COMMITTED |
| Used when one method calls another | Used when multiple transactions access data |

# 4. Real-Time Spring Boot Example

java

```java
@Service
public class BankService {

    @Transactional(
        propagation = Propagation.REQUIRED,
        isolation = Isolation.READ_COMMITTED
    )
    public void transferMoney() {

        withdrawMoney();

        depositMoney();
    }

    public void withdrawMoney() {
        // Deduct amount
    }

    public void depositMoney() {
        // Add amount
    }
}
```

Here:

- `REQUIRED` means use the existing transaction or create one.
- `READ_COMMITTED` means only committed data can be read.
- If a runtime exception causes rollback, the transaction changes are rolled back.

Note: In Spring's default proxy-based transaction management, self-invocation (one method calling another method in the same class) does not trigger a separate `@Transactional` proxy interception.

# 5. Important Java Interview Questions

Q1. What is the default propagation in Spring?

Answer: `Propagation.REQUIRED`.

Q2. What is the default isolation in Spring?

Answer: `Isolation.DEFAULT`.

Q3. Which propagation always creates a new transaction?

Answer: `REQUIRES_NEW`.

Q4. Which isolation level provides the strictest isolation?

Answer: `SERIALIZABLE`.

Q5. Difference between REQUIRED and REQUIRES\_NEW?

- REQUIRED: Shares the existing transaction.
- REQUIRES\_NEW: Suspends the existing transaction and creates a separate transaction.

Q6. Difference between propagation and isolation?

- Propagation determines how transactions are created and shared.
- Isolation determines how transactions see changes made by other transactions.

## Test Your Understanding

Java/Spring Boot MCQ

0/4 answered

1. Which propagation always creates a new transaction?

REQUIRED

REQUIRES\_NEW

SUPPORTS

MANDATORY

2. What is the default propagation in Spring?

REQUIRES\_NEW

SUPPORTS

REQUIRED

NESTED

3. Which isolation level prevents dirty reads?

READ\_UNCOMMITTED

READ\_COMMITTED

DEFAULT only

None

4. Which is the strictest isolation level?

READ\_COMMITTED

REPEATABLE\_READ

SERIALIZABLE

DEFAULT

 Submit answers

I can also explain REQUIRED vs REQUIRES\_NEW with a real banking example and transaction flow diagrams, which is a very common Spring Boot interview topic.

---

Below is a complete Java Spring Boot + Spring Data JPA + MySQL project demonstrating:

1. ACID properties
2. Transaction Propagation
3. Transaction Isolation
4. Commit and Rollback
5. Dirty Read, Non-repeatable Read and Phantom Read concepts

We'll use a Bank Management System as a real-time example.

# 1. Project structure

text

```text
bank-management/
│
├── src/main/java/com/example/bank/
│   ├── BankApplication.java
│   ├── entity/
│   │   └── Account.java
│   ├── repository/
│   │   └── AccountRepository.java
│   ├── service/
│   │   └── BankService.java
│   └── controller/
│       └── BankController.java
│
└── src/main/resources/
    └── application.properties
```

# 2. Maven dependencies

Add these dependencies in `pom.xml`.

xml

```xml

<dependencies>
    <!-- Spring Boot Web -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>

    <!-- Spring Data JPA -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>

    <!-- MySQL -->
    <dependency>
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>
</dependencies>
```

# 3. Database configuration

Create a database:

sql

```sql
CREATE DATABASE bank_db;
```

`application.properties`

properties

```properties

spring.datasource.url=jdbc:mysql://localhost:3306/bank_db
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.jpa.properties.hibernate.format_sql=true
```

# 4. Main application class

`BankApplication.java`

java

```java

package com.example.bank;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BankApplication {

    public static void main(String[] args) {
        SpringApplication.run(BankApplication.class, args);
    }
}
```

# 5. Entity class

`Account.java`

java

```java

package com.example.bank.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "accounts")
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String holderName;

    private double balance;

    public Account() {
    }

    public Account(String holderName, double balance) {
        this.holderName = holderName;
        this.balance = balance;
    }

    public Long getId() {
        return id;
    }

    public String getHolderName() {
        return holderName;
    }

    public void setHolderName(String holderName) {
        this.holderName = holderName;
    }

    public double getBalance() {
        return balance;
    }

    public void setBalance(double balance) {
        this.balance = balance;
    }
}
```

# 6. Repository class

`AccountRepository.java`

java

```java

package com.example.bank.repository;

import com.example.bank.entity.Account;
import org.springframework.data.jpa.repository.JpaRepository;

public interface AccountRepository
        extends JpaRepository<Account, Long> {
}
```

# 7. Service class – ACID implementation

`BankService.java`

This is the most important class.

java

```java

package com.example.bank.service;

import com.example.bank.entity.Account;
import com.example.bank.repository.AccountRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Isolation;

@Service
public class BankService {

    private final AccountRepository repository;

    public BankService(AccountRepository repository) {
        this.repository = repository;
    }

    // Initialize accounts
    public void createAccounts() {

        repository.save(new Account("Rahul", 10000));
        repository.save(new Account("Amit", 5000));
    }

    // ACID + REQUIRED propagation
    @Transactional(
        propagation = Propagation.REQUIRED,
        isolation = Isolation.READ_COMMITTED
    )
    public String transferMoney(
            Long fromId,
            Long toId,
            double amount) {

        Account from = repository.findById(fromId)
                .orElseThrow(() ->
                    new RuntimeException("Source account not found"));

        Account to = repository.findById(toId)
                .orElseThrow(() ->
                    new RuntimeException("Target account not found"));

        if (amount <= 0 || from.getBalance() < amount) {
            throw new RuntimeException("Invalid amount or insufficient balance");
        }

        // Deduct money
        from.setBalance(from.getBalance() - amount);
        repository.save(from);

        // Add money
        to.setBalance(to.getBalance() + amount);
        repository.save(to);

        return "Money transferred successfully";
    }

    // REQUIRES_NEW propagation
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void independentTransaction() {

        Account account = repository.findById(1L)
                .orElseThrow();

        account.setBalance(account.getBalance() + 500);

        repository.save(account);
    }

    // SUPPORTS propagation
    @Transactional(propagation = Propagation.SUPPORTS)
    public Account getAccount(Long id) {

        return repository.findById(id).orElseThrow();
    }

    // MANDATORY propagation
    @Transactional(propagation = Propagation.MANDATORY)
    public void mandatoryTransaction(Long id) {

        Account account = repository.findById(id).orElseThrow();

        account.setBalance(account.getBalance() + 100);

        repository.save(account);
    }

    // NESTED propagation
    @Transactional(propagation = Propagation.NESTED)
    public void nestedTransaction(Long id) {

        Account account = repository.findById(id).orElseThrow();

        account.setBalance(account.getBalance() + 200);

        repository.save(account);
    }

    // Isolation: READ_COMMITTED
    @Transactional(isolation = Isolation.READ_COMMITTED)
    public Account readCommitted(Long id) {

        return repository.findById(id).orElseThrow();
    }

    // Isolation: REPEATABLE_READ
    @Transactional(isolation = Isolation.REPEATABLE_READ)
    public Account repeatableRead(Long id) {

        return repository.findById(id).orElseThrow();
    }

    // Isolation: SERIALIZABLE
    @Transactional(isolation = Isolation.SERIALIZABLE)
    public Account serializableRead(Long id) {

        return repository.findById(id).orElseThrow();
    }
}
```

# 8. Controller class

`BankController.java`

java

```java

package com.example.bank.controller;

import com.example.bank.entity.Account;
import com.example.bank.service.BankService;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/bank")
public class BankController {

    private final BankService service;

    public BankController(BankService service) {
        this.service = service;
    }

    // Create accounts
    @PostMapping("/create")
    public String createAccounts() {

        service.createAccounts();

        return "Accounts created";
    }

    // Transfer money
    @PostMapping("/transfer")
    public String transfer(
            @RequestParam Long fromId,
            @RequestParam Long toId,
            @RequestParam double amount) {

        return service.transferMoney(fromId, toId, amount);
    }

    // Get account
    @GetMapping("/{id}")
    public Account getAccount(@PathVariable Long id) {

        return service.getAccount(id);
    }

    // Independent transaction
    @PostMapping("/requires-new")
    public String requiresNew() {

        service.independentTransaction();

        return "Independent transaction completed";
    }

    // Read committed
    @GetMapping("/read-committed/{id}")
    public Account readCommitted(@PathVariable Long id) {

        return service.readCommitted(id);
    }

    // Repeatable read
    @GetMapping("/repeatable-read/{id}")
    public Account repeatableRead(@PathVariable Long id) {

        return service.repeatableRead(id);
    }

    // Serializable
    @GetMapping("/serializable/{id}")
    public Account serializable(@PathVariable Long id) {

        return service.serializableRead(id);
    }
}
```

# 9. How ACID works in this project

Suppose:

Initial account balances

Rahul

# ₹10,000

Amit

# ₹5,000

Transfer ₹2,000

Rahul - ₹2,000Amit + ₹2,000

Final balances

Rahul

# ₹8,000

Amit

# ₹7,000

Total balance remains ₹15,000.

- Atomicity: Both debit and credit succeed or roll back together.
- Consistency: Account rules and balance constraints must remain valid.
- Isolation: Concurrent transactions must not interfere incorrectly.
- Durability: Committed changes survive application restarts, subject to database durability guarantees.

# 10. Propagation implementation summary

| Propagation | Implementation |
| --- | --- |
| REQUIRED | `Propagation.REQUIRED` |
| REQUIRES\_NEW | `Propagation.REQUIRES_NEW` |
| SUPPORTS | `Propagation.SUPPORTS` |
| NOT\_SUPPORTED | `Propagation.NOT_SUPPORTED` |
| MANDATORY | `Propagation.MANDATORY` |
| NEVER | `Propagation.NEVER` |
| NESTED | `Propagation.NESTED` |

# 11. Isolation implementation summary

| Isolation | Implementation |
| --- | --- |
| DEFAULT | `Isolation.DEFAULT` |
| READ\_UNCOMMITTED | `Isolation.READ_UNCOMMITTED` |
| READ\_COMMITTED | `Isolation.READ_COMMITTED` |
| REPEATABLE\_READ | `Isolation.REPEATABLE_READ` |
| SERIALIZABLE | `Isolation.SERIALIZABLE` |

# 12. Important things to know before running

The code above demonstrates the annotation configuration, but some important transaction behaviors need additional implementation:

1. REQUIRES\_NEW: Call it through a separate Spring-managed service bean. Calling another method in the same class bypasses proxy-based transaction interception.
2. NESTED: Requires transaction-manager and database support for savepoints. It is not automatically supported by every JPA transaction manager.
3. Isolation: To demonstrate dirty reads, non-repeatable reads and phantom reads, use two concurrent database transactions. A single REST request cannot demonstrate these concurrency scenarios.
4. Rollback: By default, Spring rolls back on unchecked exceptions (`RuntimeException` and `Error`), not all checked exceptions.
5. Money: Use `BigDecimal` rather than `double` for real financial applications.
6. Concurrency: Add appropriate locking or atomic database updates to prevent simultaneous transfers from causing lost updates or overdrafts.

Important: This is a teaching example, not production-ready banking software.

## What you should understand for Java interviews

Most important concepts- ACID = Database transaction properties.
- Propagation = How transactions are shared or created.
- Isolation = How concurrent transactions see database changes.
- `REQUIRED` = Default propagation.
- `DEFAULT` = Default isolation.
- `REQUIRES_NEW` = Independent transaction.
- `SERIALIZABLE` = Strictest standard isolation.

I can next build a complete advanced Spring Boot project with separate service classes demonstrating all 7 propagation types and all 5 isolation levels using two concurrent threads, including actual commit and rollback scenarios.

---
# Advanced Spring Boot Transaction Management Project

Let's build a practical Bank Management System that demonstrates all 7 transaction propagation types, all 5 isolation levels, ACID properties, and concurrent transactions using two threads.

We'll use Spring Boot, Spring Data JPA, Hibernate, MySQL, and Java concurrency.

## 1. What this project will demonstrate

## Transaction management architecture

REST Controller

Receives API requests

Service Layer

ACID + Propagation + Isolation

Transaction Manager

Commit / Rollback / Savepoints

MySQL Database

Concurrent transactions and persistent data

## 2. Project structure

text

```text
bank-transaction-demo/
│
├── entity/
│   ├── Account.java
│   └── AuditLog.java
│
├── repository/
│   ├── AccountRepository.java
│   └── AuditRepository.java
│
├── service/
│   ├── BankService.java
│   ├── AuditService.java
│   ├── PropagationService.java
│   └── IsolationService.java
│
├── controller/
│   └── BankController.java
│
├── config/
│   └── ExecutorConfig.java
│
└── BankApplication.java
```

## 3. Maven dependencies

Use Spring Boot 3.x and Java 17 or later.

xml

```xml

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
        <groupId>com.mysql</groupId>
        <artifactId>mysql-connector-j</artifactId>
        <scope>runtime</scope>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
</dependencies>
```

## 4. MySQL configuration

`application.properties`

properties

```properties

spring.datasource.url=jdbc:mysql://localhost:3306/bank_db
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

spring.jpa.open-in-view=false

server.port=8080
```

Create the database:

sql

```sql
CREATE DATABASE bank_db;
```

## 5. Account entity

`Account.java`

java

```java

package com.example.bank.entity;

import jakarta.persistence.*;
import java.math.BigDecimal;

@Entity
@Table(name = "accounts")
public class Account {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String holderName;

    @Column(nullable = false, precision = 19, scale = 2)
    private BigDecimal balance;

    @Version
    private Long version;

    public Account() {}

    public Account(String holderName, BigDecimal balance) {
        this.holderName = holderName;
        this.balance = balance;
    }

    public Long getId() {
        return id;
    }

    public String getHolderName() {
        return holderName;
    }

    public void setHolderName(String holderName) {
        this.holderName = holderName;
    }

    public BigDecimal getBalance() {
        return balance;
    }

    public void setBalance(BigDecimal balance) {
        this.balance = balance;
    }

    public Long getVersion() {
        return version;
    }
}
```

`@Version` enables optimistic locking, helping detect concurrent updates.

## 6. Audit entity

`AuditLog.java`

java

```java

package com.example.bank.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "audit_logs")
public class AuditLog {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String message;

    private LocalDateTime createdAt;

    public AuditLog() {}

    public AuditLog(String message) {
        this.message = message;
        this.createdAt = LocalDateTime.now();
    }

    public Long getId() {
        return id;
    }

    public String getMessage() {
        return message;
    }
}
```

## 7. Repository classes

`AccountRepository.java`

java

```java

package com.example.bank.repository;

import com.example.bank.entity.Account;
import org.springframework.data.jpa.repository.JpaRepository;

public interface AccountRepository
        extends JpaRepository<Account, Long> {
}
```

`AuditRepository.java`

java

```java

package com.example.bank.repository;

import com.example.bank.entity.AuditLog;
import org.springframework.data.jpa.repository.JpaRepository;

public interface AuditRepository
        extends JpaRepository<AuditLog, Long> {
}
```

## 8. Audit service – REQUIRES\_NEW

This service is important for understanding independent transactions.

`AuditService.java`

java

```java

package com.example.bank.service;

import com.example.bank.entity.AuditLog;
import com.example.bank.repository.AuditRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.*;

@Service
public class AuditService {

    private final AuditRepository auditRepository;

    public AuditService(AuditRepository auditRepository) {
        this.auditRepository = auditRepository;
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveAudit(String message) {

        auditRepository.save(new AuditLog(message));

        System.out.println("Audit saved independently");
    }
}
```

If the main transaction rolls back, the audit transaction can still commit.

## 9. Propagation service – all 7 types

`PropagationService.java`

java

```java

package com.example.bank.service;

import com.example.bank.entity.Account;
import com.example.bank.repository.AccountRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.*;

@Service
public class PropagationService {

    private final AccountRepository repository;

    public PropagationService(AccountRepository repository) {
        this.repository = repository;
    }

    // 1. REQUIRED
    @Transactional(propagation = Propagation.REQUIRED)
    public void required(Long id) {
        updateBalance(id, 100);
    }

    // 2. REQUIRES_NEW
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void requiresNew(Long id) {
        updateBalance(id, 200);
    }

    // 3. SUPPORTS
    @Transactional(propagation = Propagation.SUPPORTS)
    public void supports(Long id) {
        updateBalance(id, 50);
    }

    // 4. NOT_SUPPORTED
    @Transactional(propagation = Propagation.NOT_SUPPORTED)
    public void notSupported(Long id) {
        updateBalance(id, 50);
    }

    // 5. MANDATORY
    @Transactional(propagation = Propagation.MANDATORY)
    public void mandatory(Long id) {
        updateBalance(id, 100);
    }

    // 6. NEVER
    @Transactional(propagation = Propagation.NEVER)
    public void never(Long id) {
        updateBalance(id, 100);
    }

    // 7. NESTED
    @Transactional(propagation = Propagation.NESTED)
    public void nested(Long id) {
        updateBalance(id, 100);
    }

    private void updateBalance(Long id, double amount) {

        Account account = repository.findById(id)
                .orElseThrow();

        account.setBalance(
            account.getBalance().add(
                java.math.BigDecimal.valueOf(amount)
            )
        );

        repository.save(account);
    }
}
```

Important: The methods above must be called through the Spring-managed `PropagationService` bean. Do not call them through `this.method()` from the same class.

For `NESTED`, verify savepoint support in your transaction manager. Spring Data JPA does not guarantee nested transaction support; a JDBC transaction manager with JDBC operations is a more suitable demonstration.

## 10. Outer transaction service

This demonstrates how REQUIRED and REQUIRES\_NEW behave when one transaction calls another.

`BankService.java`

java

```java

package com.example.bank.service;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.*;

@Service
public class BankService {

    private final PropagationService propagationService;
    private final AuditService auditService;

    public BankService(
            PropagationService propagationService,
            AuditService auditService) {

        this.propagationService = propagationService;
        this.auditService = auditService;
    }

    @Transactional(propagation = Propagation.REQUIRED)
    public String requiredDemo(Long id) {

        propagationService.required(id);

        return "Same transaction completed";
    }

    @Transactional(propagation = Propagation.REQUIRED)
    public String requiresNewDemo(Long id) {

        propagationService.requiresNew(id);

        return "Independent transaction completed";
    }

    @Transactional
    public String rollbackDemo(Long id) {

        propagationService.required(id);

        auditService.saveAudit("Transfer attempted");

        throw new RuntimeException(
            "Simulating transaction failure"
        );
    }

    @Transactional
    public String mandatoryDemo(Long id) {

        propagationService.mandatory(id);

        return "Mandatory transaction completed";
    }
}
```

### Understand the rollback scenario

Main transaction

REQUIRED1. Update account balance
2. Call audit service
3. Audit transaction commits
   REQUIRES\_NEW
4. Main transaction throws exception
   ROLLBACK

Final result

- Account balance update: rolled back.
- Audit log: committed.

This is one of the most important real-world uses of `REQUIRES_NEW`.

## 11. Isolation service – all 5 levels

`IsolationService.java`

java

```java

package com.example.bank.service;

import com.example.bank.entity.Account;
import com.example.bank.repository.AccountRepository;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.*;

@Service
public class IsolationService {

    private final AccountRepository repository;

    public IsolationService(AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional(isolation = Isolation.DEFAULT)
    public Account defaultIsolation(Long id) {
        return repository.findById(id).orElseThrow();
    }

    @Transactional(isolation = Isolation.READ_UNCOMMITTED)
    public Account readUncommitted(Long id) {
        return repository.findById(id).orElseThrow();
    }

    @Transactional(isolation = Isolation.READ_COMMITTED)
    public Account readCommitted(Long id) {
        return repository.findById(id).orElseThrow();
    }

    @Transactional(isolation = Isolation.REPEATABLE_READ)
    public Account repeatableRead(Long id) {
        return repository.findById(id).orElseThrow();
    }

    @Transactional(isolation = Isolation.SERIALIZABLE)
    public Account serializable(Long id) {
        return repository.findById(id).orElseThrow();
    }
}
```

These methods configure the isolation level. To observe differences, we need two concurrent transactions.

## 12. Concurrent transaction demonstration

Now we'll use two threads to demonstrate how concurrent transactions interact.

Scenario:

- Thread 1 reads Rahul's balance.
- Thread 2 updates Rahul's balance and commits.
- Thread 1 reads the balance again.
- Compare READ\_COMMITTED and REPEATABLE\_READ.

`ConcurrentTransactionService.java`

java

```java

package com.example.bank.service;

import com.example.bank.entity.Account;
import com.example.bank.repository.AccountRepository;

import jakarta.persistence.EntityManager;
import jakarta.persistence.PersistenceContext;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;

@Service
public class ConcurrentTransactionService {

    private final AccountRepository repository;

    @PersistenceContext
    private EntityManager entityManager;

    public ConcurrentTransactionService(
            AccountRepository repository) {
        this.repository = repository;
    }

    @Transactional(
        isolation = org.springframework.transaction.annotation.Isolation.READ_COMMITTED
    )
    public String readCommittedDemo(
            Long id,
            CountDownLatch firstRead,
            CountDownLatch updated) throws Exception {

        Account first = repository.findById(id).orElseThrow();

        String firstBalance = first.getBalance().toString();

        firstRead.countDown();

        updated.await(10, TimeUnit.SECONDS);

        // Clear JPA first-level cache
        entityManager.clear();

        Account second = repository.findById(id).orElseThrow();

        return "First read: " + firstBalance
                + ", Second read: " + second.getBalance();
    }

    @Transactional(
        isolation = org.springframework.transaction.annotation.Isolation.REPEATABLE_READ
    )
    public String repeatableReadDemo(
            Long id,
            CountDownLatch firstRead,
            CountDownLatch updated) throws Exception {

        Account first = repository.findById(id).orElseThrow();

        String firstBalance = first.getBalance().toString();

        firstRead.countDown();

        updated.await(10, TimeUnit.SECONDS);

        entityManager.clear();

        Account second = repository.findById(id).orElseThrow();

        return "First read: " + firstBalance
                + ", Second read: " + second.getBalance();
    }

    @Transactional
    public void updateBalance(Long id) {

        Account account = repository.findById(id).orElseThrow();

        account.setBalance(
            account.getBalance().add(
                java.math.BigDecimal.valueOf(1000)
            )
        );

        repository.save(account);
    }
}
```

`ConcurrentDemoService.java`

This class coordinates the two threads.

java

```java

package com.example.bank.service;

import org.springframework.stereotype.Service;

import java.util.concurrent.*;

@Service
public class ConcurrentDemoService {

    private final ConcurrentTransactionService transactionService;

    public ConcurrentDemoService(
            ConcurrentTransactionService transactionService) {
        this.transactionService = transactionService;
    }

    public String runDemo(Long id, boolean repeatable) throws Exception {

        ExecutorService executor = Executors.newFixedThreadPool(2);

        CountDownLatch firstRead = new CountDownLatch(1);
        CountDownLatch updated = new CountDownLatch(1);

        try {
            Future<String> reader = executor.submit(() -> {

                if (repeatable) {
                    return transactionService.repeatableReadDemo(
                        id, firstRead, updated
                    );
                }

                return transactionService.readCommittedDemo(
                    id, firstRead, updated
                );
            });

            Future<?> writer = executor.submit(() -> {

                try {
                    if (!firstRead.await(10, TimeUnit.SECONDS)) {
                        throw new IllegalStateException(
                            "Reader did not finish first read"
                        );
                    }

                    transactionService.updateBalance(id);

                } catch (Exception e) {
                    throw new RuntimeException(e);
                } finally {
                    updated.countDown();
                }
            });

            writer.get(15, TimeUnit.SECONDS);

            return reader.get(15, TimeUnit.SECONDS);

        } finally {
            executor.shutdownNow();
        }
    }
}
```

Expected result (assuming MySQL InnoDB and no competing transactions):

Suppose the initial balance is ₹10,000.

| Isolation | First read | Second read |
| --- | --- | --- |
| READ\_COMMITTED | ₹10,000 | ₹11,000 |
| REPEATABLE\_READ | ₹10,000 | ₹10,000 |

This demonstrates a non-repeatable read difference. Actual results depend on database isolation semantics and transaction configuration.

## 13. REST Controller

`BankController.java`

java

```java

package com.example.bank.controller;

import com.example.bank.service.*;

import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/bank")
public class BankController {

    private final BankService bankService;
    private final PropagationService propagationService;
    private final IsolationService isolationService;
    private final ConcurrentDemoService concurrentService;

    public BankController(
            BankService bankService,
            PropagationService propagationService,
            IsolationService isolationService,
            ConcurrentDemoService concurrentService) {

        this.bankService = bankService;
        this.propagationService = propagationService;
        this.isolationService = isolationService;
        this.concurrentService = concurrentService;
    }

    @PostMapping("/required/{id}")
    public String required(@PathVariable Long id) {
        return bankService.requiredDemo(id);
    }

    @PostMapping("/requires-new/{id}")
    public String requiresNew(@PathVariable Long id) {
        return bankService.requiresNewDemo(id);
    }

    @PostMapping("/rollback/{id}")
    public String rollback(@PathVariable Long id) {
        return bankService.rollbackDemo(id);
    }

    @PostMapping("/supports/{id}")
    public String supports(@PathVariable Long id) {
        propagationService.supports(id);
        return "SUPPORTS completed";
    }

    @PostMapping("/not-supported/{id}")
    public String notSupported(@PathVariable Long id) {
        propagationService.notSupported(id);
        return "NOT_SUPPORTED completed";
    }

    @PostMapping("/mandatory/{id}")
    public String mandatory(@PathVariable Long id) {
        bankService.mandatoryDemo(id);
        return "MANDATORY completed";
    }

    @PostMapping("/never/{id}")
    public String never(@PathVariable Long id) {
        propagationService.never(id);
        return "NEVER completed";
    }

    @PostMapping("/nested/{id}")
    public String nested(@PathVariable Long id) {
        propagationService.nested(id);
        return "NESTED completed";
    }

    @GetMapping("/isolation/read-committed/{id}")
    public Object readCommitted(@PathVariable Long id) {
        return isolationService.readCommitted(id);
    }

    @GetMapping("/isolation/repeatable-read/{id}")
    public Object repeatableRead(@PathVariable Long id) {
        return isolationService.repeatableRead(id);
    }

    @GetMapping("/isolation/serializable/{id}")
    public Object serializable(@PathVariable Long id) {
        return isolationService.serializable(id);
    }

    @GetMapping("/concurrent/read-committed/{id}")
    public String concurrentReadCommitted(
            @PathVariable Long id) throws Exception {
        return concurrentService.runDemo(id, false);
    }

    @GetMapping("/concurrent/repeatable-read/{id}")
    public String concurrentRepeatableRead(
            @PathVariable Long id) throws Exception {
        return concurrentService.runDemo(id, true);
    }
}
```

## 14. API testing using Postman

Start your Spring Boot application and test these endpoints.

| HTTP | API | Purpose |
| --- | --- | --- |
| POST | `/bank/required/1` | REQUIRED |
| POST | `/bank/requires-new/1` | REQUIRES\_NEW |
| POST | `/bank/rollback/1` | Commit and rollback |
| POST | `/bank/supports/1` | SUPPORTS |
| POST | `/bank/not-supported/1` | NOT\_SUPPORTED |
| POST | `/bank/mandatory/1` | MANDATORY |
| POST | `/bank/never/1` | NEVER |
| POST | `/bank/nested/1` | NESTED |
| GET | `/bank/isolation/read-committed/1` | READ\_COMMITTED |
| GET | `/bank/isolation/repeatable-read/1` | REPEATABLE\_READ |
| GET | `/bank/isolation/serializable/1` | SERIALIZABLE |
| GET | `/bank/concurrent/read-committed/1` | Concurrent read |
| GET | `/bank/concurrent/repeatable-read/1` | Concurrent read |

Before testing: Insert an account with ID 1 and a balance of ₹10,000. The concurrent tests modify its balance, so reset it to ₹10,000 before each comparison.

## 15. Important interview comparison

| Concept | Real-world example |
| --- | --- |
| ACID | Bank money transfer |
| REQUIRED | Order and order details saved together |
| REQUIRES\_NEW | Independent audit log |
| SUPPORTS | Read operation that can join a transaction |
| NOT\_SUPPORTED | Non-transactional reporting |
| MANDATORY | Database operation requiring an existing transaction |
| NEVER | Operation prohibited inside a transaction |
| NESTED | Partial rollback using a savepoint |
| READ\_UNCOMMITTED | Allows dirty reads |
| READ\_COMMITTED | Prevents dirty reads |
| REPEATABLE\_READ | Prevents non-repeatable reads |
| SERIALIZABLE | Strictest concurrent transaction isolation |

## 16. Important corrections for production use

This is an educational demonstration. Before treating it as a working production project:

- Add account initialization and test-data insertion.
- Configure transaction-manager support explicitly for nested transactions.
- Ensure the concurrent test uses separate database connections.
- Configure connection pool capacity for concurrent transactions.
- Add exception handling and validation.
- Handle optimistic-lock exceptions caused by `@Version`.
- Do not use `double` for financial calculations.
- Test actual isolation behavior on your database; isolation guarantees differ between database engines.

Also, `READ_UNCOMMITTED` is not a reliable dirty-read demonstration with MySQL InnoDB in every configuration, and JPA's persistence context must be accounted for when testing repeated reads.

## 17. Check your knowledge

Spring Boot transaction quiz

0/5

1. An order is saved, but an audit log must commit even if the order transaction fails. Which propagation?

REQUIRED

REQUIRES\_NEW

SUPPORTS

NEVER

2. Which isolation prevents dirty reads?

READ\_UNCOMMITTED

READ\_COMMITTED

None

Only DEFAULT

3. Which propagation requires an existing transaction?

NEVER

SUPPORTS

MANDATORY

REQUIRES\_NEW

4. Which isolation is the strictest?

READ\_COMMITTED

REPEATABLE\_READ

SERIALIZABLE

DEFAULT

5. Which annotation feature detects concurrent entity updates?

@Autowired

@Version

@Service

@RequestBody

 Submit

 ## Correct answers – Spring Boot Transaction Quiz

1. REQUIRES\_NEW – Creates an independent transaction. Audit logs can commit even if the main transaction rolls back.

2. READ\_COMMITTED – Prevents dirty reads.

3. MANDATORY – Requires an existing transaction.

4. SERIALIZABLE – Provides the strictest standard transaction isolation.

5. @Version – Enables optimistic locking and detects conflicting entity updates.

Correct answer key| Question | Answer |
| --- | --- |
| Q1 | B – REQUIRES\_NEW |
| Q2 | B – READ\_COMMITTED |
| Q3 | C – MANDATORY |
| Q4 | C – SERIALIZABLE |
| Q5 | B – @Version |

Remember these five for Java Spring Boot interviews\!
