Spring Boot – Transactions and Database Interview Questions

These are important Spring Boot, Spring Data JPA, Hibernate, and database concurrency interview questions. Let's understand each with practical examples and implementation approaches.

1. A method annotated with @Transactional is not rolling back even when an exception occurs. What could be the reason?

There are several possible reasons.

Common reasons

1. Checked exceptions do not trigger rollback by default

Spring rolls back transactions by default for:

- RuntimeException
- Error

It does not automatically roll back for checked exceptions such as IOException or SQLException.

Example:

java

@Transactional
public void saveCustomer() throws IOException {
    customerRepository.save(customer);

    throw new IOException("Something went wrong");
}

The transaction might commit despite the exception.

Solution:

java

@Transactional(rollbackFor = Exception.class)
public void saveCustomer() throws Exception {
    customerRepository.save(customer);

    throw new Exception("Something went wrong");
}

2. Self-invocation problem

Spring uses proxies to manage transactions.

If a method inside a class calls another transactional method of the same class, the transactional proxy is bypassed.

java

@Service
public class CustomerService {

    public void process() {
        saveCustomer(); // Transactional proxy is bypassed
    }

    @Transactional
    public void saveCustomer() {
        // Database operation
    }
}

Solution: Move the transactional method into another Spring-managed service and call it through that bean.

3. Exception is caught and swallowed

java

@Transactional
public void saveCustomer() {
    try {
        customerRepository.save(customer);
        throw new RuntimeException("Error");
    } catch (Exception e) {
        log.error("Error occurred", e);
    }
}

Because the exception is swallowed, Spring may commit the transaction.

Solution: Rethrow the exception.

java

@Transactional
public void saveCustomer() {
    try {
        customerRepository.save(customer);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}

4. Method visibility or proxy limitations

- Transactional methods should generally be public when using the standard Spring proxy approach.
- Private methods cannot be intercepted by Spring's usual proxy-based transaction management.
- Final methods can cause problems with class-based proxies.

5. Different transaction managers

If multiple databases are configured, the method might be using the wrong transaction manager.

2. Two database operations: the first succeeds, but the second fails. How would you ensure transaction consistency?

I would use the @Transactional annotation so both database operations execute within a single transaction.

Example

Suppose we are transferring money between two accounts.

- Operation 1: Deduct money from Account A.
- Operation 2: Add money to Account B.

If the second operation fails, the first operation must also roll back.

java

@Service
@RequiredArgsConstructor
public class TransferService {

    private final AccountRepository accountRepository;

    @Transactional(rollbackFor = Exception.class)
    public void transfer(Long fromId, Long toId, BigDecimal amount)
            throws Exception {

        Account from = accountRepository.findById(fromId)
                .orElseThrow();

        Account to = accountRepository.findById(toId)
                .orElseThrow();

        from.setBalance(from.getBalance().subtract(amount));

        accountRepository.save(from);

        to.setBalance(to.getBalance().add(amount));

        accountRepository.save(to);
    }
}

How does it work?

BEGIN TRANSACTION

Operation 1

Deduct money from Account A.

Success

Operation 2

Add money to Account B.

Failure

ROLLBACK TRANSACTION

Both operations are rolled back.

Important interview point:

A single @Transactional transaction generally works when both operations participate in the same database transaction manager and transaction.

If operations involve two independent databases, a normal local transaction cannot guarantee atomicity across both. Consider:

- JTA/XA distributed transactions.
- Saga pattern with compensating transactions.
- Transactional outbox pattern for reliable event publishing.

3. Application is experiencing database connection pool exhaustion. How would you troubleshoot it?

Connection pool exhaustion means the application has requested more database connections than the pool can provide.

For example, if the maximum pool size is 10 and all 10 connections are occupied, additional requests must wait.

Step 1: Check connection pool configuration

Spring Boot commonly uses HikariCP.

properties

spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1800000

Step 2: Enable connection leak detection

properties

spring.datasource.hikari.leak-detection-threshold=20000

This helps identify connections that are held longer than expected.

Step 3: Identify common causes

Problem | Possible solution
Connections not released | Check resource management
Long-running queries | Optimize SQL and indexes
Long transactions | Reduce transaction duration
Connection leaks | Enable leak detection
Too many concurrent requests | Apply concurrency limits
Pool too small | Tune pool size based on database capacity

Step 4: Monitor HikariCP metrics

Useful metrics include:

- Active connections.
- Idle connections.
- Maximum connections.
- Pending connection requests.
- Connection acquisition time.

You can monitor these using Spring Boot Actuator and Micrometer.

properties

management.endpoints.web.exposure.include=health,metrics

For example:

text

/actuator/metrics/hikaricp.connections.active

/actuator/metrics/hikaricp.connections.idle

/actuator/metrics/hikaricp.connections.pending

Interview answer: I would first check active and idle connections, inspect slow queries, identify long-running transactions and connection leaks, and then tune the pool size according to database capacity. Simply increasing the pool size is not always the correct solution.

4. Two users update the same customer record simultaneously. How would you prevent lost updates?

This is called a Lost Update Problem.

Example:

Customer balance = 1000.

- User A reads balance = 1000.
- User B reads balance = 1000.
- User A updates balance to 1200.
- User B updates balance to 1500.

User A's update gets overwritten.

There are two common approaches.

Approach 1: Optimistic locking

Use the @Version annotation.

java

@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private BigDecimal balance;

    @Version
    private Long version;
}

Hibernate automatically maintains the version.

When updating:

- User A reads version 1.
- User B reads version 1.
- User A updates successfully, version becomes 2.
- User B tries updating with version 1.
- Hibernate detects the version mismatch and throws OptimisticLockException (possibly wrapped in a Spring persistence exception).

Approach 2: Pessimistic locking

Use PESSIMISTIC_WRITE.

java

public interface CustomerRepository
        extends JpaRepository<Customer, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT c FROM Customer c WHERE c.id = :id")
    Optional<Customer> findByIdForUpdate(Long id);
}

Service:

java

@Transactional
public void updateCustomer(Long id, String name) {

    Customer customer = customerRepository
            .findByIdForUpdate(id)
            .orElseThrow();

    customer.setName(name);
}

The database locks the selected row against conflicting writes until the transaction completes.

Which one should we use?

Optimistic locking | Pessimistic locking
Uses @Version | Uses database locks
No lock held during normal reads | Locks records during transaction
Good for low contention | Good for high contention
May require retry | Other transactions may wait
Better concurrency in many applications | Can reduce concurrency

5. API is inserting duplicate records even though you checked whether the record already exists. How would you solve this concurrency problem?

This is a classic Race Condition.

Consider this code:

java

if (!customerRepository.existsByEmail(email)) {
    customerRepository.save(customer);
}

It looks correct, but it has a concurrency problem.

How does the race condition happen?

1. Request A checks whether the email exists: No.
2. Request B checks whether the email exists: No.
3. Request A inserts the record.
4. Request B inserts the same record.

Both requests pass the existence check.

Solution 1: Add a unique database constraint

This is the most important solution.

java

@Entity
@Table(
    name = "customers",
    uniqueConstraints = {
        @UniqueConstraint(columnNames = "email")
    }
)
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String email;
}

Alternatively, create a unique index directly in the database:

sql

CREATE UNIQUE INDEX uk_customer_email
ON customers(email);

Now the database guarantees that duplicate email records cannot be inserted.

Solution 2: Handle duplicate key exceptions

java

@Service
@RequiredArgsConstructor
public class CustomerService {

    private final CustomerRepository repository;

    public void createCustomer(Customer customer) {

        try {
            repository.saveAndFlush(customer);
        } catch (DataIntegrityViolationException e) {
            throw new RuntimeException(
                "Customer already exists"
            );
        }
    }
}

In production, handle the exception at an appropriate transaction boundary and distinguish unique-constraint violations from other integrity errors.

Solution 3: Use atomic database operations

For certain use cases, use database-specific UPSERT operations.

PostgreSQL:

sql

INSERT INTO customers(email, name)
VALUES ('test@gmail.com', 'John')
ON CONFLICT (email)
DO NOTHING;

Best interview answer: Application-level existence checks are not sufficient for concurrency safety. I would enforce uniqueness at the database level and handle duplicate-key exceptions. The database must be the final authority.

6. You need to execute a large batch operation involving one million records. How would you optimize it?

Inserting one million records individually is inefficient because it can cause excessive database round trips and memory consumption.

I would use batch processing.

Approach 1: JDBC batch processing

java

@Repository
@RequiredArgsConstructor
public class CustomerBatchRepository {

    private final JdbcTemplate jdbcTemplate;

    public void batchInsert(List<Customer> customers) {

        String sql = """
            INSERT INTO customers (name, email)
            VALUES (?, ?)
        """;

        jdbcTemplate.batchUpdate(
            sql,
            customers,
            1000,
            (ps, customer) -> {
                ps.setString(1, customer.getName());
                ps.setString(2, customer.getEmail());
            }
        );
    }
}

Here, 1000 records are processed per batch.

Approach 2: Hibernate batch processing

Configure:

properties

spring.jpa.properties.hibernate.jdbc.batch_size=1000
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true

Example:

java

@Transactional
public void saveCustomers(List<Customer> customers) {

    int batchSize = 1000;

    for (int i = 0; i < customers.size(); i++) {

        entityManager.persist(customers.get(i));

        if ((i + 1) % batchSize == 0) {
            entityManager.flush();
            entityManager.clear();
        }
    }

    entityManager.flush();
    entityManager.clear();
}

flush() sends pending SQL statements to the database, while clear() releases managed entities from the persistence context.

Approach 3: Database bulk loading

For very large imports, database-native bulk-loading utilities can be faster.

Examples:

- PostgreSQL: COPY
- Oracle: SQL*Loader
- MySQL: LOAD DATA INFILE

Additional optimizations

- Process records in chunks.
- Avoid loading all one million records into memory.
- Use appropriate indexes.
- Avoid unnecessary entity relationships and cascades.
- Consider partitioning for very large datasets.
- Monitor transaction duration and database locks.
- Tune batch size through benchmarking.

Important: Don't necessarily process all one million records in one transaction. Smaller transactions can reduce lock duration, rollback cost, and resource consumption. The appropriate chunk size depends on business consistency requirements.

7. How would you implement optimistic locking and pessimistic locking in Spring Boot?

Optimistic locking implementation

Optimistic locking assumes simultaneous updates are relatively uncommon.

Entity:

java

@Entity
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private Integer quantity;

    @Version
    private Long version;
}

Service:

java

@Service
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository repository;

    @Transactional
    public void updateQuantity(Long id, Integer quantity) {

        Product product = repository.findById(id)
                .orElseThrow();

        product.setQuantity(quantity);
    }
}

Hibernate generates an update conceptually similar to:

sql

UPDATE product
SET quantity = ?, version = version + 1
WHERE id = ? AND version = ?;

If another transaction has already updated the row, the version condition fails and Hibernate detects the conflict.

Pessimistic locking implementation

Optimistic locking detects conflicts during updates. Pessimistic locking prevents conflicting modifications while a transaction holds the lock.

Repository:

java

@Repository
public interface ProductRepository
        extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT p FROM Product p WHERE p.id = :id")
    Optional<Product> findProductForUpdate(Long id);
}

Service:

java

@Transactional
public void updateQuantity(Long id, Integer quantity) {

    Product product = repository.findProductForUpdate(id)
            .orElseThrow();

    product.setQuantity(quantity);
}

Conceptually, the database executes:

sql

SELECT *
FROM product
WHERE id = ?
FOR UPDATE;

The lock is released when the transaction commits or rolls back.

Comparison

Feature | Optimistic | Pessimistic
Annotation | @Version | @Lock
Database lock | No long-held row lock | Yes
Conflict detection | At update time | Through lock acquisition
Performance | Good for low contention | Useful for high contention
Risk | Update conflicts | Deadlocks and lock waits
Typical use | Profile updates | Inventory and financial operations

Interview tip: Optimistic locking is generally preferred when conflicts are rare. Pessimistic locking is useful when conflicts are frequent and preventing concurrent modifications is important.

8. Application has multiple databases, such as Oracle and PostgreSQL. How would you configure multiple data sources?

In Spring Boot, we can configure multiple data sources using:

- Separate database properties.
- Separate DataSource beans.
- Separate EntityManagerFactory beans.
- Separate transaction managers.
- Separate repository packages.

Step 1: Configure application properties

properties

# Oracle Database
spring.datasource.oracle.url=jdbc:oracle:thin:@localhost:1521:ORCL
spring.datasource.oracle.username=oracle_user
spring.datasource.oracle.password=oracle_password
spring.datasource.oracle.driver-class-name=oracle.jdbc.OracleDriver

# PostgreSQL Database
spring.datasource.postgres.url=jdbc:postgresql://localhost:5432/mydb
spring.datasource.postgres.username=postgres_user
spring.datasource.postgres.password=postgres_password
spring.datasource.postgres.driver-class-name=org.postgresql.Driver

Step 2: Configure Oracle data source

java

@Configuration
@EnableTransactionManagement
@EnableJpaRepositories(
    basePackages = "com.example.oracle.repository",
    entityManagerFactoryRef = "oracleEntityManagerFactory",
    transactionManagerRef = "oracleTransactionManager"
)
public class OracleConfig {

    @Primary
    @Bean
    @ConfigurationProperties(prefix = "spring.datasource.oracle")
    public DataSource oracleDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Primary
    @Bean
    public LocalContainerEntityManagerFactoryBean
    oracleEntityManagerFactory(
            EntityManagerFactoryBuilder builder,
            @Qualifier("oracleDataSource") DataSource dataSource) {

        return builder
                .dataSource(dataSource)
                .packages("com.example.oracle.entity")
                .persistenceUnit("oracle")
                .build();
    }

    @Primary
    @Bean
    public PlatformTransactionManager oracleTransactionManager(
            @Qualifier("oracleEntityManagerFactory")
            EntityManagerFactory entityManagerFactory) {

        return new JpaTransactionManager(entityManagerFactory);
    }
}

Step 3: Configure PostgreSQL data source

java

@Configuration
@EnableJpaRepositories(
    basePackages = "com.example.postgres.repository",
    entityManagerFactoryRef = "postgresEntityManagerFactory",
    transactionManagerRef = "postgresTransactionManager"
)
public class PostgresConfig {

    @Bean
    @ConfigurationProperties(prefix = "spring.datasource.postgres")
    public DataSource postgresDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean
    public LocalContainerEntityManagerFactoryBean
    postgresEntityManagerFactory(
            EntityManagerFactoryBuilder builder,
            @Qualifier("postgresDataSource") DataSource dataSource) {

        return builder
                .dataSource(dataSource)
                .packages("com.example.postgres.entity")
                .persistenceUnit("postgres")
                .build();
    }

    @Bean
    public PlatformTransactionManager postgresTransactionManager(
            @Qualifier("postgresEntityManagerFactory")
            EntityManagerFactory entityManagerFactory) {

        return new JpaTransactionManager(entityManagerFactory);
    }
}

Step 4: Use separate repositories

text

com.example
    |
    |--- oracle
    |      |--- entity
    |      |      |--- OracleCustomer.java
    |      |
    |      |--- repository
    |             |--- OracleCustomerRepository.java
    |
    |--- postgres
           |--- entity
           |      |--- PostgresOrder.java
           |
           |--- repository
                  |--- PostgresOrderRepository.java

Step 5: Use the appropriate transaction manager

Oracle:

java

@Transactional("oracleTransactionManager")
public void saveOracleCustomer() {
    // Oracle database operation
}

PostgreSQL:

java

@Transactional("postgresTransactionManager")
public void savePostgresOrder() {
    // PostgreSQL database operation
}

Important interview point:

If you perform operations on Oracle and PostgreSQL in the same business operation, using two local transaction managers does not guarantee atomicity.

For cross-database consistency, consider:

- JTA/XA transactions when distributed atomic transactions are required and supported.
- Saga pattern for distributed business workflows.
- Transactional outbox for reliable event-driven communication.

Quick interview revision

No. | Interview question | Main concept
1 | @Transactional not rolling back | Proxy, rollback rules, exception handling
2 | First DB operation succeeds, second fails | Atomicity, rollback
3 | Connection pool exhaustion | HikariCP, connection lea

---

Spring Boot – Advanced Transactions & Database Interview Questions (Detailed Answers)
Below are detailed, interview-oriented explanations of the database concepts, including definitions, real-world scenarios, SQL examples, Spring Boot code, and important differences.

We'll cover all the topics from the previous discussion, including the additional follow-up questions.

1. Why is @Transactional not rolling back when an exception occurs?
@Transactional is used to manage database transactions. It ensures that a group of database operations either completes successfully or gets rolled back when an applicable failure occurs.

Spring uses AOP proxies to manage transactions.

How does @Transactional work?
A method is called through a Spring-managed proxy.

Spring starts a transaction.

The method executes database operations.

If the method completes successfully, Spring commits the transaction.

If an applicable exception occurs, Spring rolls back the transaction.

Reason 1: Checked exceptions
By default, Spring rolls back for:

RuntimeException

Error

It does not automatically roll back for checked exceptions.

Example:

java
@Transactional
public void createCustomer() throws Exception {

    customerRepository.save(new Customer());

    throw new Exception("Something went wrong");
}
The transaction may commit even though the exception occurs.

Solution:

java
@Transactional(rollbackFor = Exception.class)
public void createCustomer() throws Exception {

    customerRepository.save(new Customer());

    throw new Exception("Something went wrong");
}
Now Spring rolls back for checked exceptions too.

Reason 2: Self-invocation
Spring's default transaction management works through proxies.

java
@Service
public class CustomerService {

    public void processCustomer() {
        saveCustomer();
    }

    @Transactional
    public void saveCustomer() {
        // Database operations
    }
}
Here, saveCustomer() is called internally by another method in the same class.

The proxy is bypassed, so the transactional advice is not applied to that call.

Solution: Put the transactional method in another Spring-managed service and invoke it through that bean.

Reason 3: Exception is caught and swallowed
java
@Transactional
public void saveCustomer() {

    try {
        customerRepository.save(new Customer());

        throw new RuntimeException("Failure");

    } catch (Exception e) {
        System.out.println(e.getMessage());
    }
}
Because the exception is caught and not propagated, Spring sees normal method completion and can commit the transaction.

Solution:

java
@Transactional
public void saveCustomer() {

    try {
        customerRepository.save(new Customer());

        throw new RuntimeException("Failure");

    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
Reason 4: Wrong transaction manager
When an application uses multiple databases, the method might use a transaction manager associated with a different database.

For example:

java
@Transactional("oracleTransactionManager")
public void saveCustomer() {
    // PostgreSQL operation
}
This does not automatically make PostgreSQL operations part of the Oracle transaction.

Reason 5: Transaction marked rollback-only
Sometimes an inner transactional operation fails and marks the transaction as rollback-only.

Even if the outer method catches the exception, the transaction cannot necessarily commit.

Spring may throw:

text
UnexpectedRollbackException
Interview conclusion
I would check:

Whether the exception is checked or unchecked.

Whether the exception is swallowed.

Whether the method is called through a Spring proxy.

Whether the correct transaction manager is configured.

Whether the transaction is already marked rollback-only.

2. Two database operations: the first succeeds, but the second fails. How would you ensure transaction consistency?
This problem relates to the ACID property called Atomicity.

Atomicity means all operations in a transaction succeed together or fail together.

Real-world example: Bank transfer
Suppose Account A has ₹10,000 and Account B has ₹5,000.

We need to transfer ₹2,000.

Operations:

Deduct ₹2,000 from Account A.

Add ₹2,000 to Account B.

If the first succeeds but the second fails, we must restore Account A's balance.

Spring Boot implementation
java
@Service
@RequiredArgsConstructor
public class TransferService {

    private final AccountRepository accountRepository;

    @Transactional
    public void transferMoney(
            Long fromAccountId,
            Long toAccountId,
            BigDecimal amount) {

        Account from = accountRepository.findById(fromAccountId)
                .orElseThrow();

        Account to = accountRepository.findById(toAccountId)
                .orElseThrow();

        if (from.getBalance().compareTo(amount) < 0) {
            throw new RuntimeException("Insufficient balance");
        }

        from.setBalance(from.getBalance().subtract(amount));

        to.setBalance(to.getBalance().add(amount));
    }
}
Because both entities are managed by JPA, Hibernate detects their changes and persists them during flush/commit.

If an unchecked exception occurs, Spring rolls back both operations.

Transaction flow
BEGIN TRANSACTION

Operation 1

Deduct ₹2,000 from Account A.

Success
Operation 2

Add ₹2,000 to Account B.

Failure
ROLLBACK

Account A and Account B retain their original balances.

What if two different databases are involved?
For example:

First operation updates Oracle.

Second operation updates PostgreSQL.

A normal @Transactional annotation with one local transaction manager cannot guarantee atomicity across both databases.

Possible approaches:

JTA/XA: Coordinates transactions across multiple resource managers.

Saga pattern: Executes distributed steps and compensating actions when something fails.

Transactional outbox: Reliably publishes events after a local database transaction commits.

ACID properties
Property

Meaning

Atomicity

All operations succeed or fail together

Consistency

Database constraints and rules remain valid

Isolation

Concurrent transactions do not interfere incorrectly

Durability

Committed changes survive failures

3. What is database connection pool exhaustion? How would you troubleshoot it?
A connection pool maintains reusable database connections so that the application doesn't need to establish a new connection for every request.

Spring Boot generally uses HikariCP by default.

Example
Suppose:

properties
spring.datasource.hikari.maximum-pool-size=10
This means the pool can provide up to 10 connections.

If 10 requests occupy all connections and an 11th request arrives, it must wait until a connection becomes available.

If no connection becomes available within the configured timeout, an exception occurs.

Typical error:

text
Connection is not available,
request timed out after 30000ms.
Step 1: Check HikariCP configuration
properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1800000
Explanation:

Property

Meaning

maximum-pool-size

Maximum connections

minimum-idle

Minimum idle connections

connection-timeout

Maximum time waiting for connection

idle-timeout

Maximum idle connection lifetime

max-lifetime

Maximum lifetime of a connection

Step 2: Check connection leaks
A connection leak occurs when an application acquires a connection but does not release it.

Enable leak detection:

properties
spring.datasource.hikari.leak-detection-threshold=20000
This logs a warning when a connection is held longer than the configured threshold. It is a diagnostic mechanism, not proof of a leak.

Step 3: Check slow queries
Suppose a query takes 30 seconds.

During this period, the connection remains occupied.

If many requests execute the same slow query, the entire pool can become exhausted.

Solutions:

Add appropriate database indexes.

Optimize SQL queries.

Avoid unnecessary joins.

Check query execution plans.

Avoid fetching unnecessary records.

Step 4: Check transaction duration
Incorrect example:

java
@Transactional
public void processOrder() {

    orderRepository.save(order);

    callExternalPaymentApi();

    sendEmail();

    updateInventory();
}
The transaction may remain open while the external API and email operations execute.

Better approach:

Keep database transactions short.

Perform external calls outside the database transaction where possible.

Use an appropriate workflow or outbox pattern for reliable coordination.

Step 5: Monitor pool metrics
Enable Spring Boot Actuator.

properties
management.endpoints.web.exposure.include=health,metrics
Important metrics:

text
/actuator/metrics/hikaricp.connections.active

/actuator/metrics/hikaricp.connections.idle

/actuator/metrics/hikaricp.connections.pending

/actuator/metrics/hikaricp.connections.max
Interview conclusion
I would inspect active connections, idle connections, pending requests, slow SQL queries, long-running transactions, and connection leaks. Then I would optimize the underlying issue and tune the pool size according to database capacity.

4. Two users update the same customer record simultaneously. How would you prevent lost updates?
This is called the Lost Update Problem.

Example
Initial database record:

text
Customer ID: 101
Balance: 1000
Two users access the same record.

Step

User A

User B

1

Reads 1000

2

Reads 1000

3

Updates to 1200

4

Updates to 1500

5

Final value

1500

User A's update is overwritten.

There are two approaches.

Approach 1: Optimistic locking
Optimistic locking uses a version field.

Entity:

java
@Entity
public class Customer {

    @Id
    private Long id;

    private BigDecimal balance;

    @Version
    private Long version;
}
Initially:

text
ID = 101
Balance = 1000
Version = 1
User A and User B both read version 1.

User A updates successfully:

text
Balance = 1200
Version = 2
User B attempts to update with version 1.

Hibernate detects the version mismatch and rejects the update.

Exception:

text
OptimisticLockException
Approach 2: Pessimistic locking
Pessimistic locking acquires a database lock before updating the record.

Repository:

java
public interface CustomerRepository
        extends JpaRepository<Customer, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT c FROM Customer c WHERE c.id = :id")
    Optional<Customer> findByIdForUpdate(Long id);
}
Service:

java
@Transactional
public void updateCustomer(Long id, BigDecimal balance) {

    Customer customer = customerRepository.findByIdForUpdate(id)
            .orElseThrow();

    customer.setBalance(balance);
}
The database prevents other transactions from acquiring conflicting write locks on that row until the transaction ends.

When to use which?
Optimistic locking: Customer profile updates, product descriptions, low-contention records.

Pessimistic locking: Inventory reservation, financial operations, highly contested records.

Important: Both approaches should be combined with appropriate transaction boundaries and database constraints. Optimistic locking does not automatically solve every concurrency problem.

5. What is transaction isolation level? Explain READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, and SERIALIZABLE.
Transaction isolation defines how one database transaction can see changes made by other concurrent transactions.

It helps maintain data consistency when multiple users access and modify the same records.

SQL supports four commonly discussed isolation levels.

1. READ_UNCOMMITTED
This is the lowest isolation level.

A transaction can read changes made by another transaction even if those changes have not been committed.

This can cause a Dirty Read.

Example:

Initial balance = ₹10,000.

Transaction A changes balance to ₹5,000 but does not commit.

Transaction B reads ₹5,000.

Transaction A rolls back.

Transaction B has read a value that never became permanent.

This is called a dirty read.

2. READ_COMMITTED
A transaction can read only committed data.

If another transaction has modified a record but has not committed, the first transaction cannot see that uncommitted change.

Example:

Transaction A reads balance = ₹10,000.

Transaction B changes balance to ₹5,000 and commits.

Transaction A reads the same record again.

Transaction A now sees ₹5,000.

This is called a non-repeatable read.

3. REPEATABLE_READ
If a transaction reads a record, subsequent reads of that same record return the same committed value within that transaction.

Example:

Transaction A reads balance = ₹10,000.

Transaction B changes balance to ₹5,000 and commits.

Transaction A reads the record again.

Transaction A continues seeing ₹10,000.

This prevents non-repeatable reads.

Phantom reads may still be possible, depending on the database implementation and isolation semantics.

4. SERIALIZABLE
This is the strictest standard isolation level.

Concurrent transactions behave as though they were executed in some serial order.

It prevents dirty reads, non-repeatable reads, and phantom reads under the SQL standard.

However, it can reduce concurrency and cause transactions to wait or be aborted and retried.

Comparison
Isolation level

Dirty read

Non-repeatable read

Phantom read

READ_UNCOMMITTED

Possible

Possible

Possible

READ_COMMITTED

Prevented

Possible

Possible

REPEATABLE_READ

Prevented

Prevented

Possible under standard semantics

SERIALIZABLE

Prevented

Prevented

Prevented

Actual behavior can differ between databases. For example, PostgreSQL implements REPEATABLE_READ using snapshot isolation, which prevents ordinary phantom reads, while serialization anomalies can still be relevant.

How to configure isolation in Spring Boot
java
@Transactional(
    isolation = Isolation.READ_COMMITTED
)
public void updateCustomer() {
    // Database operations
}
Other options:

java
Isolation.READ_UNCOMMITTED
Isolation.READ_COMMITTED
Isolation.REPEATABLE_READ
Isolation.SERIALIZABLE
Interview answer: I generally use READ_COMMITTED for typical business applications. For operations requiring stronger consistency, I evaluate REPEATABLE_READ or SERIALIZABLE, depending on the database and business requirements.

6. What are dirty reads, non-repeatable reads, and phantom reads?
These are three important database concurrency problems.

1. Dirty Read
A dirty read happens when one transaction reads uncommitted data from another transaction.

Example:

text
Transaction A:
UPDATE account
SET balance = 5000
WHERE id = 1;

-- Not committed yet
Meanwhile:

text
Transaction B:
SELECT balance
FROM account
WHERE id = 1;
Transaction B reads 5000.

Then Transaction A rolls back.

The value 5000 was never committed.

That is a dirty read.

2. Non-repeatable Read
A non-repeatable read happens when the same transaction reads the same row twice and gets different values because another transaction committed an update in between.

Example:

text
Transaction A:
SELECT balance FROM account WHERE id = 1;
-- Returns 10000
Transaction B:

sql
UPDATE account
SET balance = 5000
WHERE id = 1;

COMMIT;
Transaction A:

sql
SELECT balance FROM account WHERE id = 1;
-- Returns 5000
The same query returns different values within Transaction A.

3. Phantom Read
A phantom read happens when a transaction executes the same search condition twice and sees additional or missing rows because another transaction committed an insert or delete.

Example:

Transaction A:

sql
SELECT *
FROM employee
WHERE salary > 50000;
It returns 5 records.

Transaction B:

sql
INSERT INTO employee(name, salary)
VALUES ('John', 70000);

COMMIT;
Transaction A executes the same query again.

Now it returns 6 records.

The additional row is called a phantom row.

Difference
Dirty read

Non-repeatable read

Phantom read

Reads uncommitted changes

Same row returns different values

Same condition returns different rows

Usually related to an uncommitted update

Usually related to an update

Usually related to insert/delete

READ_COMMITTED prevents it

REPEATABLE_READ prevents it

SERIALIZABLE prevents it under standard semantics

Real-world example:

In a banking application:

Dirty reads can expose temporary balances.

Non-repeatable reads can cause inconsistent account information.

Phantom reads can affect reports and calculations involving multiple records.

7. What is transaction propagation in Spring? Explain REQUIRED, REQUIRES_NEW, and NESTED.
Transaction propagation determines how a method behaves when it is called from another method that already has a transaction.

Spring provides several propagation types.

1. REQUIRED
This is the default propagation behavior.

If a transaction already exists, the method joins the existing transaction.

If no transaction exists, Spring creates a new one.

Example:

java
@Service
public class OrderService {

    @Transactional
    public void createOrder() {

        saveOrder();

        updateInventory();
    }

    @Transactional(propagation = Propagation.REQUIRED)
    public void saveOrder() {
        // Save order
    }

    @Transactional(propagation = Propagation.REQUIRED)
    public void updateInventory() {
        // Update inventory
    }
}
Assuming these are separate Spring beans and calls go through their proxies, all operations participate in the same transaction.

If an applicable exception causes rollback, all participating operations roll back.

2. REQUIRES_NEW
This always creates a new transaction.

If an existing transaction is running, Spring suspends it and starts another transaction.

Example:

java
@Service
public class AuditService {

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveAuditLog(String message) {

        auditRepository.save(new AuditLog(message));
    }
}
Order service:

java
@Service
@RequiredArgsConstructor
public class OrderService {

    private final OrderRepository orderRepository;
    private final AuditService auditService;

    @Transactional
    public void createOrder() {

        orderRepository.save(new Order());

        auditService.saveAuditLog("Order created");

        throw new RuntimeException("Order processing failed");
    }
}
What happens?

Order transaction starts.

Order is saved.

Order transaction is suspended.

Audit transaction starts.

Audit record is saved and committed.

Order transaction resumes.

Exception occurs.

Order transaction rolls back.

The audit record remains committed.

This is useful when certain records, such as audit logs, must survive the failure of the main transaction.

Note that REQUIRES_NEW needs another connection while the outer transaction is suspended, which can increase connection pool usage.

3. NESTED
NESTED creates a nested transaction using a savepoint within the existing transaction, if supported by the transaction manager.

Example:

java
@Transactional
public void processOrder() {

    orderRepository.save(new Order());

    try {
        paymentService.processPayment();
    } catch (Exception e) {
        // Handle nested operation failure
    }

    inventoryService.updateInventory();
}
Nested service:

java
@Transactional(propagation = Propagation.NESTED)
public void processPayment() {

    paymentRepository.save(new Payment());

    throw new RuntimeException("Payment failed");
}
If the nested transaction rolls back to its savepoint and the outer transaction continues, the order and inventory changes can still commit.

NESTED is not equivalent to REQUIRES_NEW. It generally relies on savepoint support and does not provide an independent commit.

Propagation comparison
Propagation

Existing transaction

No existing transaction

REQUIRED

Joins existing

Creates new

REQUIRES_NEW

Suspends existing, creates new

Creates new

NESTED

Creates savepoint/nested scope if supported

Creates new transaction

Other propagation types
SUPP



----

Log in

Spring Boot – Transactions and Database Interview Questions
These are important Spring Boot, Spring Data JPA, Hibernate, and database concurrency interview questions. Let's understand each with practical examples and implementation approaches.

1. A method annotated with @Transactional is not rolling back even when an exception occurs. What could be the reason?
There are several possible reasons.

Common reasons
1. Checked exceptions do not trigger rollback by default

Spring rolls back transactions by default for:

RuntimeException

Error

It does not automatically roll back for checked exceptions such as IOException or SQLException.

Example:


java
@Transactional
public void saveCustomer() throws IOException {
    customerRepository.save(customer);

    throw new IOException("Something went wrong");
}
The transaction might commit despite the exception.

Solution:


java
@Transactional(rollbackFor = Exception.class)
public void saveCustomer() throws Exception {
    customerRepository.save(customer);

    throw new Exception("Something went wrong");
}
2. Self-invocation problem

Spring uses proxies to manage transactions.

If a method inside a class calls another transactional method of the same class, the transactional proxy is bypassed.


java
@Service
public class CustomerService {

    public void process() {
        saveCustomer(); // Transactional proxy is bypassed
    }

    @Transactional
    public void saveCustomer() {
        // Database operation
    }
}
Solution: Move the transactional method into another Spring-managed service and call it through that bean.

3. Exception is caught and swallowed


java
@Transactional
public void saveCustomer() {
    try {
        customerRepository.save(customer);
        throw new RuntimeException("Error");
    } catch (Exception e) {
        log.error("Error occurred", e);
    }
}
Because the exception is swallowed, Spring may commit the transaction.

Solution: Rethrow the exception.


java
@Transactional
public void saveCustomer() {
    try {
        customerRepository.save(customer);
    } catch (Exception e) {
        throw new RuntimeException(e);
    }
}
4. Method visibility or proxy limitations

Transactional methods should generally be public when using the standard Spring proxy approach.

Private methods cannot be intercepted by Spring's usual proxy-based transaction management.

Final methods can cause problems with class-based proxies.

5. Different transaction managers

If multiple databases are configured, the method might be using the wrong transaction manager.

2. Two database operations: the first succeeds, but the second fails. How would you ensure transaction consistency?
I would use the @Transactional annotation so both database operations execute within a single transaction.

Example
Suppose we are transferring money between two accounts.

Operation 1: Deduct money from Account A.

Operation 2: Add money to Account B.

If the second operation fails, the first operation must also roll back.


java
@Service
@RequiredArgsConstructor
public class TransferService {

    private final AccountRepository accountRepository;

    @Transactional(rollbackFor = Exception.class)
    public void transfer(Long fromId, Long toId, BigDecimal amount)
            throws Exception {

        Account from = accountRepository.findById(fromId)
                .orElseThrow();

        Account to = accountRepository.findById(toId)
                .orElseThrow();

        from.setBalance(from.getBalance().subtract(amount));

        accountRepository.save(from);

        to.setBalance(to.getBalance().add(amount));

        accountRepository.save(to);
    }
}
How does it work?
BEGIN TRANSACTION

Operation 1

Deduct money from Account A.

Success
Operation 2

Add money to Account B.

Failure
ROLLBACK TRANSACTION

Both operations are rolled back.

Important interview point:

A single @Transactional transaction generally works when both operations participate in the same database transaction manager and transaction.

If operations involve two independent databases, a normal local transaction cannot guarantee atomicity across both. Consider:

JTA/XA distributed transactions.

Saga pattern with compensating transactions.

Transactional outbox pattern for reliable event publishing.

3. Application is experiencing database connection pool exhaustion. How would you troubleshoot it?
Connection pool exhaustion means the application has requested more database connections than the pool can provide.

For example, if the maximum pool size is 10 and all 10 connections are occupied, additional requests must wait.

Step 1: Check connection pool configuration
Spring Boot commonly uses HikariCP.


properties
spring.datasource.hikari.maximum-pool-size=20
spring.datasource.hikari.minimum-idle=5
spring.datasource.hikari.connection-timeout=30000
spring.datasource.hikari.idle-timeout=600000
spring.datasource.hikari.max-lifetime=1800000
Step 2: Enable connection leak detection

properties
spring.datasource.hikari.leak-detection-threshold=20000
This helps identify connections that are held longer than expected.

Step 3: Identify common causes
Problem

Possible solution

Connections not released

Check resource management

Long-running queries

Optimize SQL and indexes

Long transactions

Reduce transaction duration

Connection leaks

Enable leak detection

Too many concurrent requests

Apply concurrency limits

Pool too small

Tune pool size based on database capacity

Step 4: Monitor HikariCP metrics
Useful metrics include:

Active connections.

Idle connections.

Maximum connections.

Pending connection requests.

Connection acquisition time.

You can monitor these using Spring Boot Actuator and Micrometer.


properties
management.endpoints.web.exposure.include=health,metrics
For example:


text
/actuator/metrics/hikaricp.connections.active

/actuator/metrics/hikaricp.connections.idle

/actuator/metrics/hikaricp.connections.pending
Interview answer: I would first check active and idle connections, inspect slow queries, identify long-running transactions and connection leaks, and then tune the pool size according to database capacity. Simply increasing the pool size is not always the correct solution.

4. Two users update the same customer record simultaneously. How would you prevent lost updates?
This is called a Lost Update Problem.

Example:

Customer balance = 1000.

User A reads balance = 1000.

User B reads balance = 1000.

User A updates balance to 1200.

User B updates balance to 1500.

User A's update gets overwritten.

There are two common approaches.

Approach 1: Optimistic locking
Use the @Version annotation.


java
@Entity
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private BigDecimal balance;

    @Version
    private Long version;
}
Hibernate automatically maintains the version.

When updating:

User A reads version 1.

User B reads version 1.

User A updates successfully, version becomes 2.

User B tries updating with version 1.

Hibernate detects the version mismatch and throws OptimisticLockException (possibly wrapped in a Spring persistence exception).

Approach 2: Pessimistic locking
Use PESSIMISTIC_WRITE.


java
public interface CustomerRepository
        extends JpaRepository<Customer, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT c FROM Customer c WHERE c.id = :id")
    Optional<Customer> findByIdForUpdate(Long id);
}
Service:


java
@Transactional
public void updateCustomer(Long id, String name) {

    Customer customer = customerRepository
            .findByIdForUpdate(id)
            .orElseThrow();

    customer.setName(name);
}
The database locks the selected row against conflicting writes until the transaction completes.

Which one should we use?

Optimistic locking

Pessimistic locking

Uses @Version

Uses database locks

No lock held during normal reads

Locks records during transaction

Good for low contention

Good for high contention

May require retry

Other transactions may wait

Better concurrency in many applications

Can reduce concurrency

5. API is inserting duplicate records even though you checked whether the record already exists. How would you solve this concurrency problem?
This is a classic Race Condition.

Consider this code:


java
if (!customerRepository.existsByEmail(email)) {
    customerRepository.save(customer);
}
It looks correct, but it has a concurrency problem.

How does the race condition happen?
Request A checks whether the email exists: No.

Request B checks whether the email exists: No.

Request A inserts the record.

Request B inserts the same record.

Both requests pass the existence check.

Solution 1: Add a unique database constraint
This is the most important solution.


java
@Entity
@Table(
    name = "customers",
    uniqueConstraints = {
        @UniqueConstraint(columnNames = "email")
    }
)
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String email;
}
Alternatively, create a unique index directly in the database:


sql
CREATE UNIQUE INDEX uk_customer_email
ON customers(email);
Now the database guarantees that duplicate email records cannot be inserted.

Solution 2: Handle duplicate key exceptions

java
@Service
@RequiredArgsConstructor
public class CustomerService {

    private final CustomerRepository repository;

    public void createCustomer(Customer customer) {

        try {
            repository.saveAndFlush(customer);
        } catch (DataIntegrityViolationException e) {
            throw new RuntimeException(
                "Customer already exists"
            );
        }
    }
}
In production, handle the exception at an appropriate transaction boundary and distinguish unique-constraint violations from other integrity errors.

Solution 3: Use atomic database operations
For certain use cases, use database-specific UPSERT operations.

PostgreSQL:


sql
INSERT INTO customers(email, name)
VALUES ('test@gmail.com', 'John')
ON CONFLICT (email)
DO NOTHING;
Best interview answer: Application-level existence checks are not sufficient for concurrency safety. I would enforce uniqueness at the database level and handle duplicate-key exceptions. The database must be the final authority.

6. You need to execute a large batch operation involving one million records. How would you optimize it?
Inserting one million records individually is inefficient because it can cause excessive database round trips and memory consumption.

I would use batch processing.

Approach 1: JDBC batch processing

java
@Repository
@RequiredArgsConstructor
public class CustomerBatchRepository {

    private final JdbcTemplate jdbcTemplate;

    public void batchInsert(List<Customer> customers) {

        String sql = """
            INSERT INTO customers (name, email)
            VALUES (?, ?)
        """;

        jdbcTemplate.batchUpdate(
            sql,
            customers,
            1000,
            (ps, customer) -> {
                ps.setString(1, customer.getName());
                ps.setString(2, customer.getEmail());
            }
        );
    }
}
Here, 1000 records are processed per batch.

Approach 2: Hibernate batch processing
Configure:


properties
spring.jpa.properties.hibernate.jdbc.batch_size=1000
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
Example:


java
@Transactional
public void saveCustomers(List<Customer> customers) {

    int batchSize = 1000;

    for (int i = 0; i < customers.size(); i++) {

        entityManager.persist(customers.get(i));

        if ((i + 1) % batchSize == 0) {
            entityManager.flush();
            entityManager.clear();
        }
    }

    entityManager.flush();
    entityManager.clear();
}
flush() sends pending SQL statements to the database, while clear() releases managed entities from the persistence context.

Approach 3: Database bulk loading
For very large imports, database-native bulk-loading utilities can be faster.

Examples:

PostgreSQL: COPY

Oracle: SQL*Loader

MySQL: LOAD DATA INFILE

Additional optimizations
Process records in chunks.

Avoid loading all one million records into memory.

Use appropriate indexes.

Avoid unnecessary entity relationships and cascades.

Consider partitioning for very large datasets.

Monitor transaction duration and database locks.

Tune batch size through benchmarking.

Important: Don't necessarily process all one million records in one transaction. Smaller transactions can reduce lock duration, rollback cost, and resource consumption. The appropriate chunk size depends on business consistency requirements.

7. How would you implement optimistic locking and pessimistic locking in Spring Boot?
Optimistic locking implementation
Optimistic locking assumes simultaneous updates are relatively uncommon.

Entity:


java
@Entity
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private Integer quantity;

    @Version
    private Long version;
}
Service:


java
@Service
@RequiredArgsConstructor
public class ProductService {

    private final ProductRepository repository;

    @Transactional
    public void updateQuantity(Long id, Integer quantity) {

        Product product = repository.findById(id)
                .orElseThrow();

        product.setQuantity(quantity);
    }
}
Hibernate generates an update conceptually similar to:


sql
UPDATE product
SET quantity = ?, version = version + 1
WHERE id = ? AND version = ?;
If another transaction has already updated the row, the version condition fails and Hibernate detects the conflict.

Pessimistic locking implementation
Optimistic locking detects conflicts during updates. Pessimistic locking prevents conflicting modifications while a transaction holds the lock.

Repository:


java
@Repository
public interface ProductRepository
        extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT p FROM Product p WHERE p.id = :id")
    Optional<Product> findProductForUpdate(Long id);
}
Service:


java
@Transactional
public void updateQuantity(Long id, Integer quantity) {

    Product product = repository.findProductForUpdate(id)
            .orElseThrow();

    product.setQuantity(quantity);
}
Conceptually, the database executes:


sql
SELECT *
FROM product
WHERE id = ?
FOR UPDATE;
The lock is released when the transaction commits or rolls back.

Comparison
Feature

Optimistic

Pessimistic

Annotation

@Version

@Lock

Database lock

No long-held row lock

Yes

Conflict detection

At update time

Through lock acquisition

Performance

Good for low contention

Useful for high contention

Risk

Update conflicts

Deadlocks and lock waits

Typical use

Profile updates

Inventory and financial operations

Interview tip: Optimistic locking is generally preferred when conflicts are rare. Pessimistic locking is useful when conflicts are frequent and preventing concurrent modifications is important.

8. Application has multiple databases, such as Oracle and PostgreSQL. How would you configure multiple data sources?
In Spring Boot, we can configure multiple data sources using:

Separate database properties.

Separate DataSource beans.

Separate EntityManagerFactory beans.

Separate transaction managers.

Separate repository packages.

Step 1: Configure application properties

properties
# Oracle Database
spring.datasource.oracle.url=jdbc:oracle:thin:@localhost:1521:ORCL
spring.datasource.oracle.username=oracle_user
spring.datasource.oracle.password=oracle_password
spring.datasource.oracle.driver-class-name=oracle.jdbc.OracleDriver

# PostgreSQL Database
spring.datasource.postgres.url=jdbc:postgresql://localhost:5432/mydb
spring.datasource.postgres.username=postgres_user
spring.datasource.postgres.password=postgres_password
spring.datasource.postgres.driver-class-name=org.postgresql.Driver
Step 2: Configure Oracle data source

java
@Configuration
@EnableTransactionManagement
@EnableJpaRepositories(
    basePackages = "com.example.oracle.repository",
    entityManagerFactoryRef = "oracleEntityManagerFactory",
    transactionManagerRef = "oracleTransactionManager"
)
public class OracleConfig {

    @Primary
    @Bean
    @ConfigurationProperties(prefix = "spring.datasource.oracle")
    public DataSource oracleDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Primary
    @Bean
    public LocalContainerEntityManagerFactoryBean
    oracleEntityManagerFactory(
            EntityManagerFactoryBuilder builder,
            @Qualifier("oracleDataSource") DataSource dataSource) {

        return builder
                .dataSource(dataSource)
                .packages("com.example.oracle.entity")
                .persistenceUnit("oracle")
                .build();
    }

    @Primary
    @Bean
    public PlatformTransactionManager oracleTransactionManager(
            @Qualifier("oracleEntityManagerFactory")
            EntityManagerFactory entityManagerFactory) {

        return new JpaTransactionManager(entityManagerFactory);
    }
}
Step 3: Configure PostgreSQL data source

java
@Configuration
@EnableJpaRepositories(
    basePackages = "com.example.postgres.repository",
    entityManagerFactoryRef = "postgresEntityManagerFactory",
    transactionManagerRef = "postgresTransactionManager"
)
public class PostgresConfig {

    @Bean
    @ConfigurationProperties(prefix = "spring.datasource.postgres")
    public DataSource postgresDataSource() {
        return DataSourceBuilder.create().build();
    }

    @Bean
    public LocalContainerEntityManagerFactoryBean
    postgresEntityManagerFactory(
            EntityManagerFactoryBuilder builder,
            @Qualifier("postgresDataSource") DataSource dataSource) {

        return builder
                .dataSource(dataSource)
                .packages("com.example.postgres.entity")
                .persistenceUnit("postgres")
                .build();
    }

    @Bean
    public PlatformTransactionManager postgresTransactionManager(
            @Qualifier("postgresEntityManagerFactory")
            EntityManagerFactory entityManagerFactory) {

        return new JpaTransactionManager(entityManagerFactory);
    }
}
Step 4: Use separate repositories

text
com.example
    |
    |--- oracle
    |      |--- entity
    |      |      |--- OracleCustomer.java
    |      |
    |      |--- repository
    |             |--- OracleCustomerRepository.java
    |
    |--- postgres
           |--- entity
           |      |--- PostgresOrder.java
           |
           |--- repository
                  |--- PostgresOrderRepository.java
Step 5: Use the appropriate transaction manager
Oracle:


java
@Transactional("oracleTransactionManager")
public void saveOracleCustomer() {
    // Oracle database operation
}
PostgreSQL:


java
@Transactional("postgresTransactionManager")
public void savePostgresOrder() {
    // PostgreSQL database operation
}
Important interview point:

If you perform operations on Oracle and PostgreSQL in the same business operation, using two local transaction managers does not guarantee atomicity.

For cross-database consistency, consider:

JTA/XA transactions when distributed atomic transactions are required and supported.

Saga pattern for distributed business workflows.

Transactional outbox for reliable event-driven communication.

Quick interview revision
No.

Interview question

Main concept

1

@Transactional not rolling back

Proxy, rollback rules, exception handling

2

First DB operation succeeds, second fails

Atomicity, rollback

3

Connection pool exhaustion

HikariCP, connection leaks

4

Two users update same record

Lost update

5

Duplicate records during concurrent requests

Race condition, unique constraint

6

One million records

JDBC batch, Hibernate batching

7

Optimistic vs pessimistic locking

@Version, @Lock

8

Multiple databases

Multiple DataSources and transaction managers

Important concepts to prepare next
These are closely related follow-up questions interviewers frequently ask:

What is transaction isolation level? Explain READ_COMMITTED, REPEATABLE_READ, and SERIALIZABLE.

What are dirty reads, non-repeatable reads, and phantom reads?

What is transaction propagation in Spring? Explain REQUIRED, REQUIRES_NEW, and NESTED.

What is the difference between save() and saveAndFlush()?

What is the N+1 query problem in Hibernate?

What is the difference between first-level and second-level cache?

How do you handle deadlocks in a Spring Boot application?

What is the difference between flush() and commit()?

My recommendation: Prepare questions 1–5 particularly well. They test whether you understand real-world database failures and concurrency, rather than just knowing Spring annotations.



Spring Boot Transactions & Database – 10 Important Interview Questions with Detailed Answers
Below are detailed, interview-oriented answers with practical Spring Boot examples, SQL queries, internal working, real-world scenarios, and important differences.

I'll cover the 10 topics, including the eight previous questions and the two closely related transaction questions.

1. What is Transaction Isolation Level? Explain READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, and SERIALIZABLE.
Transaction isolation determines how much one database transaction can see changes made by another concurrent transaction.

It helps maintain data consistency when multiple users access or modify the same database records.

Why do we need transaction isolation?
Imagine two users accessing the same bank account simultaneously.

User A reads the balance.

User B updates the balance.

User A reads the balance again.

Depending on the isolation level, User A might see the updated value or the original value.

There are four standard isolation levels.

1. READ_UNCOMMITTED
This is the lowest isolation level.

A transaction can read changes made by another transaction even if those changes have not been committed.

This causes a problem called a Dirty Read.

Example:

Transaction A

Transaction B

Updates balance to 5000

Reads balance = 5000

Rolls back transaction

Has read incorrect data

Transaction B read data that was never permanently saved.

2. READ_COMMITTED
A transaction can only read committed data.

Uncommitted changes made by another transaction are not visible.

This prevents dirty reads.

However, it allows Non-Repeatable Reads.

Example:

Transaction A

Transaction B

Reads balance = 1000

Updates balance to 2000

Commits

Reads balance again = 2000

The same query returns different values within one transaction.

3. REPEATABLE_READ
Once a transaction reads a particular row, subsequent reads of that row return the same committed value within that transaction.

It prevents:

Dirty reads.

Non-repeatable reads.

Depending on the database implementation, phantom reads may still occur.

Example:

Transaction A

Transaction B

Reads customer balance = 1000

Updates balance to 2000

Commits

Reads balance again = 1000

The transaction continues seeing its original snapshot.

4. SERIALIZABLE
This is the highest standard isolation level.

Transactions behave as though they were executed one after another.

It prevents:

Dirty reads.

Non-repeatable reads.

Phantom reads.

However, it can reduce performance because of increased locking or transaction conflicts.

Comparison table
Isolation level

Dirty read

Non-repeatable read

Phantom read

READ_UNCOMMITTED

Possible

Possible

Possible

READ_COMMITTED

Prevented

Possible

Possible

REPEATABLE_READ

Prevented

Prevented

Database-dependent

SERIALIZABLE

Prevented

Prevented

Prevented

Note: Actual behavior depends on the database engine and its concurrency-control implementation. For example, PostgreSQL treats READ_UNCOMMITTED as READ_COMMITTED.

How to configure isolation in Spring Boot?
java
@Service
public class AccountService {

    @Transactional(
        isolation = Isolation.READ_COMMITTED
    )
    public void updateAccount() {

        // Database operations

    }
}
Other available options:

java
Isolation.READ_UNCOMMITTED
Isolation.READ_COMMITTED
Isolation.REPEATABLE_READ
Isolation.SERIALIZABLE
Isolation.DEFAULT
Real-world usage:

READ_COMMITTED: General-purpose applications.

REPEATABLE_READ: When consistent repeated reads are important.

SERIALIZABLE: Critical operations requiring strict serializable behavior.

READ_UNCOMMITTED: Rarely appropriate for business-critical operations.

2. What are Dirty Read, Non-Repeatable Read, and Phantom Read?
These are common database concurrency problems.

A. Dirty Read
A dirty read happens when one transaction reads uncommitted data from another transaction.

Example:

Initial account balance = ₹10,000.

Transaction A

Updates balance to ₹5,000.

Not committed
Transaction B

Reads balance = ₹5,000.

Dirty read
Transaction A

Rolls back the update.

Actual balance = ₹10,000.

Transaction B has read incorrect information.

B. Non-Repeatable Read
A non-repeatable read happens when the same row returns different values within the same transaction.

Example:

Transaction A reads salary = ₹50,000.

Transaction B updates salary = ₹60,000.

Transaction B commits.

Transaction A reads salary again = ₹60,000.

The same record returned two different values.

C. Phantom Read
A phantom read happens when executing the same query twice returns a different set of rows because another transaction inserted or deleted matching records.

Example:

Transaction A executes:

sql
SELECT *
FROM employees
WHERE salary > 50000;
It gets 5 records.

Transaction B inserts another employee:

sql
INSERT INTO employees(name, salary)
VALUES ('John', 70000);
Transaction B commits.

Transaction A executes the same query again and gets 6 records.

The newly appearing row is called a phantom row.

Quick comparison
Problem

What changes?

Dirty read

Uncommitted data is read

Non-repeatable read

Existing row's value changes

Phantom read

Number of matching rows changes

Interview tip: Remember this simple distinction:

Dirty read = Reading uncommitted data.

Non-repeatable read = Same row, different value.

Phantom read = Same query, different rows.

3. What is Transaction Propagation in Spring? Explain REQUIRED, REQUIRES_NEW, and NESTED.
Transaction propagation defines how a transactional method behaves when it is called from another transactional method.

Spring provides different propagation behaviors.

1. REQUIRED
This is the default propagation behavior.

If a transaction already exists, the method joins that transaction.

If no transaction exists, Spring creates a new transaction.

Example:

java
@Service
public class OrderService {

    @Transactional
    public void createOrder() {

        saveOrder();

        savePayment();
    }

    @Transactional(
        propagation = Propagation.REQUIRED
    )
    public void saveOrder() {

        // Save order
    }

    @Transactional(
        propagation = Propagation.REQUIRED
    )
    public void savePayment() {

        // Save payment
    }
}
All operations participate in the same transaction when invoked through the appropriate Spring proxies.

If one operation fails and causes rollback, all participating operations roll back.

2. REQUIRES_NEW
This always creates a separate transaction.

If an existing transaction is running, Spring suspends it and starts a new transaction.

Example:

java
@Service
public class OrderService {

    @Autowired
    private PaymentService paymentService;

    @Transactional
    public void createOrder() {

        orderRepository.save(new Order());

        paymentService.savePayment();

        throw new RuntimeException("Order failed");
    }
}
Payment service:

java
@Service
public class PaymentService {

    @Transactional(
        propagation = Propagation.REQUIRES_NEW
    )
    public void savePayment() {

        paymentRepository.save(new Payment());
    }
}
What happens?

Order transaction starts.

Order is saved.

Order transaction is suspended.

Payment transaction starts.

Payment is saved and committed.

Order transaction resumes.

Order transaction rolls back.

Result:

Order is rolled back.

Payment remains committed.

This is useful when an operation must commit independently, such as audit logging.

Be careful: independently committed records may need compensation if the main business operation fails.

3. NESTED
NESTED creates a nested transaction using a savepoint inside an existing transaction, when supported by the transaction manager and database.

Example:

java
@Transactional
public void processOrder() {

    saveOrder();

    try {
        processOptionalOperation();
    } catch (Exception e) {
        // Handle nested operation failure
    }
}
Nested method:

java
@Transactional(
    propagation = Propagation.NESTED
)
public void processOptionalOperation() {

    // Additional database operation
}
If the nested operation fails and its failure is rolled back to its savepoint, the outer transaction can continue.

Unlike REQUIRES_NEW, NESTED does not create an independent physical transaction.

Comparison
Feature

REQUIRED

REQUIRES_NEW

NESTED

Existing transaction

Joins

Suspends

Uses savepoint

New physical transaction

Only if needed

Yes

Usually no

Independent commit

No

Yes

No

Savepoint

No

No

Yes

Typical use

Normal business operations

Independent audit

Partial rollback

Important interview point: Spring's default transaction manager and database must support the required behavior. Also, self-invocation bypasses proxy-based propagation handling.

4. What is the difference between save() and saveAndFlush() in Spring Data JPA?
Both methods are provided by the JpaRepository interface.

save()
The save() method saves or updates an entity in the persistence context.

However, it does not guarantee that the SQL statement is immediately executed.

Hibernate may execute SQL later during transaction flush or commit.

Example:

java
@Transactional
public void saveCustomer() {

    Customer customer = new Customer();

    customer.setName("John");

    customerRepository.save(customer);

    // SQL may not have executed yet.
}
saveAndFlush()
The saveAndFlush() method saves the entity and immediately triggers a flush of the persistence context.

Example:

java
@Transactional
public void saveCustomer() {

    Customer customer = new Customer();

    customer.setName("John");

    customerRepository.saveAndFlush(customer);

    // Pending SQL changes are synchronized with DB.
}
Difference between flush and commit
This is an important interview question.

flush() synchronizes pending persistence-context changes with the database.

commit() completes the transaction permanently.

A flush does not mean the transaction has committed.

For example:

java
@Transactional
public void saveCustomer() {

    Customer customer = new Customer();

    customer.setName("John");

    customerRepository.saveAndFlush(customer);

    throw new RuntimeException("Failure");
}
The SQL might already have executed, but the transaction can still roll back.

Comparison
save()

saveAndFlush()

Saves entity

Saves and flushes

SQL execution may be deferred

Flush happens immediately

Generally more efficient for bulk operations

Can cause more frequent flushes

Changes can still be rolled back

Changes can still be rolled back

When should we use saveAndFlush()?

When we need database constraints checked before continuing.

When we need pending SQL executed before a subsequent operation.

When we need to observe database-generated values that become available after flushing.

5. What is the N+1 Query Problem in Hibernate? How do you solve it?
The N+1 query problem happens when Hibernate executes one query to retrieve parent records and then executes an additional query for each parent to retrieve related records.

This creates unnecessary database calls.

Example
Suppose we have two entities:

Department

Employee

One department has multiple employees.

Department entity:

java
@Entity
public class Department {

    @Id
    private Long id;

    private String name;

    @OneToMany(mappedBy = "department")
    private List<Employee> employees;
}
Employee entity:

java
@Entity
public class Employee {

    @Id
    private Long id;

    private String name;

    @ManyToOne(fetch = FetchType.LAZY)
    private Department department;
}
Now suppose we retrieve 100 departments.

java
List<Department> departments =
    departmentRepository.findAll();

for (Department department : departments) {

    System.out.println(
        department.getEmployees().size()
    );
}
What happens internally?
Hibernate executes:

First query:

sql
SELECT * FROM department;
Then, for each department:

sql
SELECT * FROM employee
WHERE department_id = 1;
sql
SELECT * FROM employee
WHERE department_id = 2;
And so on.

Total queries:

1
+
100
=
101
1+100=101
This is called the N+1 problem.

Solution 1: JOIN FETCH
Use JPQL JOIN FETCH.

java
@Query("""
    SELECT DISTINCT d
    FROM Department d
    LEFT JOIN FETCH d.employees
""")
List<Department> findAllWithEmployees();
Now Hibernate can retrieve departments and their employees in a single query.

Solution 2: EntityGraph
Spring Data JPA provides @EntityGraph.

java
@EntityGraph(attributePaths = {"employees"})
@Query("SELECT d FROM Department d")
List<Department> findAllDepartments();
This instructs JPA to fetch the specified association.

Solution 3: Batch fetching
Configure:

properties
spring.jpa.properties.hibernate.default_batch_fetch_size=50
Hibernate can fetch associated entities in batches rather than executing one query for every parent.

Comparison
Approach

Benefit

JOIN FETCH

Retrieves related data using joins

EntityGraph

Controls fetch plans declaratively

Batch fetching

Reduces the number of association queries

Important: JOIN FETCH on multiple collection relationships can produce duplicate rows and Cartesian-product-like result expansion. For pagination, fetching collections through joins also needs special care.

6. What is the difference between First-Level Cache and Second-Level Cache in Hibernate?
Hibernate provides caching to reduce unnecessary database queries.

There are two important cache levels.

First-Level Cache
First-level cache is associated with the Hibernate Session or JPA persistence context.

It is enabled by default.

Example:

java
@Transactional
public void getCustomer() {

    Customer c1 =
        entityManager.find(Customer.class, 1L);

    Customer c2 =
        entityManager.find(Customer.class, 1L);
}
What happens?

First call queries the database.

Hibernate stores the entity in the persistence context.

Second call returns the same managed entity without another database query.

First-level cache exists within the persistence context.

Second-Level Cache
Second-level cache is shared across multiple Hibernate sessions within the same SessionFactory.

Unlike first-level cache, it is not enabled automatically in every Spring Boot application.

Common providers include:

Ehcache

Infinispan

JCache-compatible providers

Example entity configuration:

java
@Entity
@Cacheable
@org.hibernate.annotations.Cache(
    usage = CacheConcurrencyStrategy.READ_WRITE
)
public class Product {

    @Id
    private Long id;

    private String name;
}
You also need to configure and enable an actual second-level cache provider.

Comparison
Feature

First-Level Cache

Second-Level Cache

Scope

Session/persistence context

SessionFactory

Default

Enabled

Disabled by default

Shared between sessions

No

Yes

Configuration

Automatic

Requires configuration

Lifetime

Persistence context lifetime

Provider-managed

Use case

Repeated reads in one transaction

Frequently read shared data

Real-world example:

Suppose your application has 10,000 products.

Product categories and reference data rarely change.

Second-level caching can reduce repeated database reads across different requests.

However, cache invalidation and consistency must be considered when records are updated.

7. How do you handle Deadlocks in a Spring Boot application?
A deadlock happens when two or more transactions wait indefinitely for resources locked by each other.

Example
Suppose we have two accounts:

Account A

Account B

Transaction 1:

Locks Account A.

Tries to lock Account B.

Transaction 2:

Locks Account B.

Tries to lock Account A.

Deadlock scenario

Transaction 1

Holds Account A

Waiting for B

Transaction 2

Holds Account B

Waiting for A

Circular waiting – Deadlock
Neither transaction can proceed.

The database typically detects the deadlock and aborts one transaction.

How to prevent deadlocks?
Solution 1: Maintain consistent locking order
Always lock records in the same order.

For example, always lock the lower account ID first.

java
@Transactional
public void transfer(
        Long fromId,
        Long toId,
        BigDecimal amount) {

    Long firstId = Math.min(fromId, toId);
    Long secondId = Math.max(fromId, toId);

    Account first = repository.findByIdForUpdate(firstId)
            .orElseThrow();

    Account second = repository.findByIdForUpdate(secondId)
            .orElseThrow();

    // Perform transfer after acquiring locks.
}
Solution 2: Keep transactions short
Avoid:

External API calls inside transactions.

File processing inside transactions.

Long-running calculations.

Unnecessary database queries.

Solution 3: Add proper indexes
Missing indexes can increase the number of rows examined and potentially increase lock contention.

Solution 4: Handle deadlock exceptions with retry
Use Spring Retry or controlled retry logic.

For example:

java
@Retryable(
    retryFor = {
        DeadlockLoserDataAccessException.class
    },
    maxAttempts = 3
)
@Transactional
public void transferMoney() {

    // Database operations
}
In production, ensure retries happen around a fresh transaction. Do not simply retry inside a transaction already marked rollback-only.

Use exponential backoff and only retry transient failures.

Solution 5: Monitor database locks
For PostgreSQL, you can inspect active queries:

sql
SELECT
    pid,
    state,
    query,
    wait_event_type,
    wait_event
FROM pg_stat_activity;
For Oracle, database administrators can inspect locking and blocking session views.

Interview answer: I would inspect the database deadlock report, identify the queries and lock acquisition order, standardize locking order, shorten transactions, optimize queries, and implement controlled retries.

8. What is the difference between REQUIRED, REQUIRES_NEW, and SUPPORTS?
This is a common follow-up to transaction propagation.

Spring provides several propagation types.

Propagation

Existing transaction

No existing transaction

REQUIRED

Joins existing

Creates new

REQUIRES_NEW

Suspends and creates new

Creates new

SUPPORTS

Joins existing

Runs without transaction

NOT_SUPPORTED

Suspends existing

Runs without transaction

MANDATORY

Joins existing

Throws exception

NEVER

Throws exception

Runs without transaction

NESTED

Uses savepoint if supported

Creates transaction

Example of SUPPORTS
java
@Transactional(
    propagation = Propagation.SUPPORTS
)
public void readCustomer() {

    customerRepository.findAll();
}
If called inside an existing transaction, it participates in it.

If called without a transaction, it runs without creating one.

Example of MANDATORY
java
@Transactional(
    propagation = Propagation.MANDATORY
)
public void updateCustomer() {

    customerRepository.save(customer);
}
This method requires an existing transaction.

If called without one, Spring throws an exception.

Example of NOT_SUPPORTED
java
@Transactional(
    propagation = Propagation.NOT_SUPPORTED
)
public void generateReport() {

    // Runs without an active transaction
}
If an existing transaction is present, Spring suspends it.

Interview tip: Remember REQUIRED, REQUIRES_NEW, NESTED, and SUPPORTS first. These are particularly useful in real-world Spring applications.

9. How do you handle database connection pool exhaustion?
This question is particularly important in production support and microservices interviews.

Connection pool exhaustion means all available connections are occupied, and new requests cannot obtain a connection.

Spring Boot normally uses HikariCP.

Step 1: Understand HikariCP
Example configuration:

properties
spring.datasource.hikari.maximum-pool-size=20

spring.datasource.hikari.minimum-idle=5

spring.datasource.hikari.connection-timeout=30000

spring.datasource.hikari.idle-timeout=600000

spring.datasource.hikari.max-lifetime=1800000

spring.datasource.hikari.leak-detection-threshold=20000
Step 2: Monitor pool metrics
Important metrics:

Active connections.

Idle connections.

Pending connections.

Maximum pool size.

Connection acquisition time.

Step 3: Identify root causes
Common issues:

Connections are not released.

Queries are taking too long.

Transactions remain open for too long.

Database is overloaded.

Application has excessive concurrency.

Pool size is incorrectly configured.

Step 4: Optimize queries
For example:

Instead of:

sql
SELECT *
FROM customers;
Use only required columns:

sql
SELECT id, name, email
FROM customers
WHERE status = 'ACTIVE';
Add appropriate indexes based on query patterns.

Step 5: Tune pool size
Do not simply increase the connection pool to 100 or 200.

For example, if the database supports 100 connections and five application instances each configure a pool of 30, the potential application demand is 150 connections.

You must consider all application instances and other database clients.

Interview answer: I would monitor HikariCP metrics, identify long-running queries and transactions, check for connection leaks, analyze database load, and tune the connection pool based on actual database capacity.

10. What is the difference between Optimistic Locking and Pessimistic Locking? How do you implement them?
This is one of the most important concurrency questions.

Suppose two users update the same customer record.

Both users read the same data.

User A updates the customer's name.

User B updates the customer's address.

Depending on how updates are performed, one update might overwrite the other's changes.

This is called a lost update.

A. Optimistic Locking
Optimistic locking assumes conflicts are uncommon.

It uses a version field to detect concurrent updates.

Entity
java
@Entity
@Table(name = "customer")
public class Customer {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String email;

    @Version
    private Long version;
}
Service
java
@Transactional
public void updateCustomer(
        Long id,
        String name) {

    Customer customer = repository.findById(id)
            .orElseThrow();

    customer.setName(name);
}
Internal working
Suppose the record initially contains:

text
ID = 1
Name = John
Version = 1
User A and User B both read version 1.

User A updates the name.

Hibernate executes a query conceptually like:

sql
UPDATE customer
SET name = 'David',
    version = 2
WHERE id = 1
AND version = 1;
It succeeds.

User B tries updating with version 1.

sql
UPDATE customer
SET name = 'Robert',
    version = 2
WHERE id = 1
AND version = 1;
No row matches the old version.

Hibernate detects the conflict and throws an optimistic locking exception.

The application can then ask the user to reload the latest record or retry the operation where appropriate.

B. Pessimistic Locking
Pessimistic locking assumes concurrent modifications are likely.

It locks the record so that other transactions attempting conflicting access must wait.

Repository
java
public interface CustomerRepository
        extends JpaRepository<Customer, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        SELECT c
        FROM Customer c
        WHERE c.id = :id
    """)
    Optional<Customer> findByIdForUpdate(Long id);
}
Service
java
@Transactional
public void updateCustomer(
        Long id,
        String name) {

    Customer customer = repository.findByIdForUpdate(id)
            .orElseThrow();

    customer.setName(name);
}
The database uses row-level locking where supported.

The lock remains until the transaction commits or rolls back.

When should we use which?
Scenario

Recommended approach

User profile updates

Optimistic

Product catalog updates

Optimistic

Inventory reservation

Depends on contention; often pessimistic or atomic conditional update

Bank account operations

Depends on transaction design; locking or atomic updates

Frequently modified shared records

Pessimistic may be appropriate

Important interview point: Optimistic locking is generally preferred when contention is low. Pessimistic locking is appropriate when contention is high and conflicting updates must be serialized.

Bonus: Quick revision of the 10 topics
Use this table for last-minute interview preparation.

No.

Topic

Key concept

1

Transaction isolation

Four isolation levels

2

Dirty / Non-repeatable / Phantom reads

Concurrency anomalies

3

Transaction propagation

REQUIRED, REQUIRES_NEW, NESTED

4

save vs saveAndFlush

Persistence context and flush

5

N+1 query problem

JOIN FETCH, EntityGraph

6

First-level vs second-level cache

Hibernate caching

7

Deadlock handling

Lock ordering and retry

8

Other propagation types

SUPPORTS, MANDATORY, NEVER

9

Connection pool exhaustion

HikariCP monitoring

10

Optimistic vs pessimistic locking

@Version, @Lock

Additional real-world scenarios to practice
