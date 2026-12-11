# Spring Boot Interview Questions – Transactions, Database & Advanced Spring Boot

These are important scenario-based questions for mid-level and senior Java developer interviews. I'll cover the root cause, practical Spring Boot implementation, SQL examples, and production best practices.

# Part 1: Transactions and Database

## 11. A method annotated with @Transactional is not rolling back even when an exception occurs. What could be the reason?

First, I would investigate how Spring manages transactions and what type of exception is being thrown.

### Common reasons

1. Checked exceptions do not trigger rollback by default

By default, Spring rolls back transactions for:

- `RuntimeException`
- `Error`

It does not automatically roll back for checked exceptions.

Example:

java

```java
@Transactional
public void createOrder() throws IOException {

    orderRepository.save(order);

    throw new IOException("Something went wrong");
}
```

The transaction might commit despite the checked exception.

Solution:

java

```java
@Transactional(rollbackFor = Exception.class)
public void createOrder() throws IOException {

    orderRepository.save(order);

    throw new IOException("Something went wrong");
}
```

2. Self-invocation problem

Spring typically uses proxies to manage transactions.

Consider:

java

```java
@Service
public class OrderService {

    public void processOrder() {
        saveOrder();
    }

    @Transactional
    public void saveOrder() {
        // Database operations
    }
}
```

Here, `saveOrder()` is called from the same class.

The call does not go through the Spring proxy, so the transactional behavior may not be applied.

Solution: Move the transactional method into another Spring-managed service and call it through dependency injection.

3. Exception is caught and swallowed

java

```java
@Transactional
public void createOrder() {

    try {
        orderRepository.save(order);

        throw new RuntimeException("Failed");

    } catch (Exception e) {
        System.out.println(e.getMessage());
    }
}
```

Because the exception is caught and not propagated, Spring may commit the transaction.

Solution:

java

```java
@Transactional
public void createOrder() {

    try {
        orderRepository.save(order);

        throw new RuntimeException("Failed");

    } catch (Exception e) {
        throw e;
    }
}
```

4. Transaction is not managed by Spring

Other possibilities include:

- Object created using `new` instead of Spring dependency injection.
- Incorrect transaction manager.
- Transaction propagation configuration.
- Database operations using different transaction managers.
- An inner transaction marked rollback-only.

Interview conclusion: I would first check exception type, proxy-based invocation, exception handling, and transaction manager configuration.

## 12. Two database operations. The first succeeds, but the second fails. How would you ensure transaction consistency?

I would use Spring's `@Transactional` annotation so that both operations execute within the same database transaction.

### Example scenario

An e-commerce application performs:

1. Deduct money from the customer's account.
2. Create an order record.

If the second operation fails, the first operation should also roll back.

### Implementation

java

```java
@Service
public class OrderService {

    private final AccountRepository accountRepository;
    private final OrderRepository orderRepository;

    public OrderService(
        AccountRepository accountRepository,
        OrderRepository orderRepository) {

        this.accountRepository = accountRepository;
        this.orderRepository = orderRepository;
    }

    @Transactional
    public void createOrder() {

        Account account =
            accountRepository.findById(101L)
                .orElseThrow();

        account.setBalance(
            account.getBalance() - 1000
        );

        accountRepository.save(account);

        Order order = new Order();

        order.setAmount(1000);

        orderRepository.save(order);

        // If this operation fails with a runtime
        // exception, both operations roll back.
    }
}
```

### What happens internally?

Begin transaction

Operation 1: Deduct account balance

Operation 2: Create order

SuccessCOMMIT

FailureROLLBACK

### Important considerations

- Both operations should participate in the same transaction.
- They should normally use the same transactional database resource.
- Avoid external API calls inside long-running database transactions.
- Understand transaction propagation.
- Use distributed transaction patterns when multiple independent databases are involved.

Interview conclusion: I would use a single transactional service method to ensure atomicity: either both operations succeed or neither operation is committed.

## 13. Application is experiencing database connection pool exhaustion. How would you troubleshoot it?

Connection pool exhaustion happens when all available database connections are occupied and new requests cannot acquire a connection.

Spring Boot commonly uses HikariCP.

### Step 1: Check connection pool metrics

Check:

- Active connections.
- Idle connections.
- Maximum pool size.
- Pending connection requests.
- Connection acquisition time.

Enable Hikari metrics through Actuator and Micrometer.

### Step 2: Check application code

Common problems:

- Connections not released properly when using manual JDBC.
- Long-running transactions.
- Slow SQL queries.
- Database calls inside unnecessary loops.
- Blocking external API calls while a transaction is open.
- Excessive concurrent requests.

Spring-managed JDBC connections are generally released automatically when their transaction or resource scope ends.

### Step 3: Configure HikariCP

properties

```properties
spring.datasource.hikari.maximum-pool-size=30

spring.datasource.hikari.minimum-idle=5

spring.datasource.hikari.connection-timeout=30000

spring.datasource.hikari.idle-timeout=600000

spring.datasource.hikari.max-lifetime=1800000
```

These are example values, not universal production settings.

### Step 4: Investigate slow queries

Use:

- Database execution plans.
- Slow query logs.
- Database monitoring.
- Hibernate SQL statistics.

### Step 5: Check database capacity

Suppose:

- Application instance 1: 30 connections.
- Application instance 2: 30 connections.
- Application instance 3: 30 connections.

Total possible connections = 90.

The database must be able to handle this number alongside other applications and administrative connections.

### Important: Don't blindly increase pool size

Increasing the pool size can make database contention worse.

Interview conclusion: I would inspect HikariCP metrics, identify long-running queries and transactions, investigate connection leaks, and calculate the appropriate pool size based on database capacity and application concurrency.

## 14. Two users update the same customer record simultaneously. How would you prevent lost updates?

This is called a lost update problem.

Example:

Initial customer balance = ₹10,000.

- User A reads ₹10,000.
- User B reads ₹10,000.
- User A updates balance to ₹8,000.
- User B updates balance to ₹7,000.

User A's update is overwritten.

There are two common solutions.

### Solution 1: Optimistic locking

Use JPA's `@Version` annotation.

Entity:

java

```java
@Entity
public class Customer {

    @Id
    private Long id;

    private BigDecimal balance;

    @Version
    private Integer version;
}
```

When an update occurs, Hibernate checks the version.

Conceptually, it executes:

sql

```sql
UPDATE customer
SET balance = 7000,
    version = 2
WHERE id = 101
AND version = 1;
```

If another transaction has already modified the record, the version no longer matches.

The update affects zero rows, and Hibernate throws an optimistic locking exception.

### Solution 2: Pessimistic locking

Use a database lock to prevent concurrent modifications.

java

```java
public interface CustomerRepository
        extends JpaRepository<Customer, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT c FROM Customer c WHERE c.id = :id")
    Optional<Customer> findCustomerForUpdate(
        @Param("id") Long id
    );
}
```

Service:

java

```java
@Transactional
public void updateBalance(Long id) {

    Customer customer =
        customerRepository.findCustomerForUpdate(id)
            .orElseThrow();

    customer.setBalance(
        customer.getBalance().subtract(
            new BigDecimal("1000")
        )
    );
}
```

The database acquires a write lock until the transaction completes.

### Optimistic vs Pessimistic locking

| Feature | Optimistic | Pessimistic |
| --- | --- | --- |
| Mechanism | Version checking | Database locking |
| Blocking | Usually no | Yes |
| Performance | Good with low contention | Can be expensive |
| Conflict handling | Retry or reject | Wait for lock |
| Suitable for | Read-heavy systems | High-contention updates |

Interview conclusion: I prefer optimistic locking for normal customer updates. For highly contested records, I would consider pessimistic locking.

## 15. API inserts duplicate records even though you check whether the record already exists. How would you solve this concurrency problem?

This is a classic race condition.

### Problematic implementation

java

```java
if (!repository.existsByEmail(email)) {

    User user = new User();

    user.setEmail(email);

    repository.save(user);
}
```

Imagine two requests arrive simultaneously.

Request A

Check email

Email does not exist

Request B

Check email

Email does not exist

Both requests insert the same email.

Both requests pass the existence check before either inserts the record.

### Solution 1: Add a unique database constraint

This is the most important protection.

sql

```sql
ALTER TABLE users
ADD CONSTRAINT uk_users_email UNIQUE (email);
```

Now the database guarantees uniqueness, even under concurrent requests.

### Solution 2: Handle duplicate key exceptions

java

```java
@Service
public class UserService {

    @Transactional
    public void createUser(String email) {

        User user = new User();

        user.setEmail(email);

        try {
            repository.saveAndFlush(user);

        } catch (DataIntegrityViolationException ex) {
            throw new IllegalArgumentException(
                "Email already exists"
            );
        }
    }
}
```

In production, translate the database exception into a suitable API response, such as HTTP 409 Conflict. Also ensure the exception handling does not continue using a transaction marked rollback-only.

### Solution 3: Use database upsert when appropriate

PostgreSQL:

sql

```sql
INSERT INTO users(email)
VALUES ('test@gmail.com')
ON CONFLICT (email)
DO NOTHING;
```

### Additional option: Idempotency keys

For APIs that process payments or orders, idempotency keys help prevent duplicate processing when clients retry requests.

Interview conclusion: I would never rely only on `existsByEmail()`. I would enforce uniqueness at the database level and handle duplicate-key exceptions properly.

## 16. Execute a large batch operation involving one million records. How would you optimize it?

Processing one million records in a single transaction can cause:

- High heap memory consumption.
- Long-running transactions.
- Database locks.
- Slow performance.
- Transaction log growth.

I would use batch processing with chunking.

### Solution 1: Use JDBC batch processing

Example:

java

```java
@Service
public class BatchService {

    private final JdbcTemplate jdbcTemplate;

    public BatchService(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public void insertBatch(List<User> users) {

        String sql =
            "INSERT INTO users(name, email) VALUES (?, ?)";

        jdbcTemplate.batchUpdate(
            sql,
            users,
            1000,
            (ps, user) -> {
                ps.setString(1, user.getName());
                ps.setString(2, user.getEmail());
            }
        );
    }
}
```

This reduces the overhead of executing individual insert statements.

### Solution 2: Process records in chunks

Instead of loading one million records into memory:

- Read 1,000 records.
- Process them.
- Write them to the database.
- Commit the transaction.
- Continue with the next chunk.

1,000,000 records

Chunk 1: 1,000

Process and commit

Chunk 2: 1,000

Process and commit

Chunk 3: 1,000

Process and commit

...

Process and commit

Chunk 1,000: 1,000

Process and commit

### Solution 3: Configure Hibernate batching

properties

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=1000

spring.jpa.properties.hibernate.order_inserts=true

spring.jpa.properties.hibernate.order_updates=true
```

For large operations, periodically flush and clear the persistence context to avoid retaining every managed entity in memory.

### Solution 4: Use Spring Batch

Spring Batch provides:

- ItemReader.
- ItemProcessor.
- ItemWriter.
- Chunk-based processing.
- Retry and skip.
- Restartability.
- Job execution tracking.

Example:

java

```java
@Bean
public Step importStep(
        JobRepository jobRepository,
        PlatformTransactionManager transactionManager) {

    return new StepBuilder("importStep", jobRepository)
        .<User, User>chunk(1000, transactionManager)
        .reader(userReader())
        .processor(userProcessor())
        .writer(userWriter())
        .build();
}
```

### Additional optimizations

- Use pagination or cursor-based reading.
- Avoid loading unnecessary relationships.
- Prefer JDBC batching for high-volume inserts.
- Use bulk database operations where appropriate.
- Monitor database locks and transaction logs.
- Tune chunk size through benchmarking.

Interview conclusion: For one million records, I would use Spring Batch with chunk-based processing, JDBC batching where appropriate, and controlled transaction boundaries.

## 17. How would you implement optimistic locking and pessimistic locking in Spring Boot?

Both approaches prevent concurrent updates from corrupting data.

### A. Optimistic locking

Optimistic locking assumes conflicts are relatively uncommon.

Entity:

java

```java
@Entity
public class Product {

    @Id
    private Long id;

    private Integer quantity;

    @Version
    private Long version;
}
```

Repository:

java

```java
public interface ProductRepository
        extends JpaRepository<Product, Long> {
}
```

Service:

java

```java
@Transactional
public void updateQuantity(Long id, int quantity) {

    Product product =
        productRepository.findById(id)
            .orElseThrow();

    product.setQuantity(quantity);
}
```

Hibernate automatically checks the version during updates.

If another transaction modifies the same record, the current transaction receives an optimistic locking failure.

Common exception:

java

```java
ObjectOptimisticLockingFailureException
```

You can catch this outside the failed transaction and implement a controlled retry or return HTTP 409.

### B. Pessimistic locking

Pessimistic locking assumes conflicts may happen frequently.

Repository:

java

```java
public interface ProductRepository
        extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("SELECT p FROM Product p WHERE p.id = :id")
    Optional<Product> findByIdForUpdate(
        @Param("id") Long id
    );
}
```

Service:

java

```java
@Transactional
public void updateStock(Long id, int quantity) {

    Product product =
        productRepository.findByIdForUpdate(id)
            .orElseThrow();

    product.setQuantity(quantity);
}
```

The database prevents conflicting writes while the transaction holds the lock.

### Comparison

| Scenario | Best choice |
| --- | --- |
| Customer profile updates | Optimistic |
| Product description updates | Optimistic |
| Inventory under heavy contention | Pessimistic or atomic SQL update |
| Bank account operations | Depends on consistency and contention requirements |
| Read-heavy application | Optimistic |

Important interview point: Pessimistic locking can cause deadlocks and long waits. Always keep transactions short and use consistent lock ordering.

## 18. Application has multiple databases, such as Oracle and PostgreSQL. How would you configure multiple data sources?

Spring Boot supports multiple data sources using separate configuration beans.

For example:

- Oracle: Customer database.
- PostgreSQL: Order database.

### Step 1: Add dependencies

xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<dependency>
    <groupId>com.oracle.database.jdbc</groupId>
    <artifactId>ojdbc11</artifactId>
</dependency>

<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
</dependency>
```

### Step 2: Configure application properties

properties

```properties
# Oracle
app.datasource.oracle.url=jdbc:oracle:thin:@localhost:1521:ORCL
app.datasource.oracle.username=oracle_user
app.datasource.oracle.password=secret
app.datasource.oracle.driver-class-name=oracle.jdbc.OracleDriver

# PostgreSQL
app.datasource.postgres.url=jdbc:postgresql://localhost:5432/orders
app.datasource.postgres.username=postgres_user
app.datasource.postgres.password=secret
app.datasource.postgres.driver-class-name=org.postgresql.Driver
```

Use environment variables or a secrets manager for production credentials.

### Step 3: Create Oracle configuration

java

```java
@Configuration
@EnableJpaRepositories(
    basePackages = "com.example.oracle.repository",
    entityManagerFactoryRef = "oracleEntityManagerFactory",
    transactionManagerRef = "oracleTransactionManager"
)
public class OracleConfig {

    @Bean
    @Primary
    @ConfigurationProperties(
        "app.datasource.oracle"
    )
    public DataSource oracleDataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

### Step 4: Create PostgreSQL configuration

java

```java
@Configuration
@EnableJpaRepositories(
    basePackages = "com.example.postgres.repository",
    entityManagerFactoryRef = "postgresEntityManagerFactory",
    transactionManagerRef = "postgresTransactionManager"
)
public class PostgresConfig {

    @Bean
    @ConfigurationProperties(
        "app.datasource.postgres"
    )
    public DataSource postgresDataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

### Step 5: Configure EntityManagerFactory and transaction managers

For each database, configure:

- Separate `DataSource`.
- Separate `LocalContainerEntityManagerFactoryBean`.
- Separate `PlatformTransactionManager`.
- Separate entity and repository packages.

For example, the Oracle transaction manager:

java

```java
@Bean
@Primary
public PlatformTransactionManager oracleTransactionManager(
    @Qualifier("oracleEntityManagerFactory")
    EntityManagerFactory emf) {

    return new JpaTransactionManager(emf);
}
```

Create a corresponding PostgreSQL transaction manager.

### Step 6: Select the transaction manager

java

```java
@Transactional(
    transactionManager = "oracleTransactionManager"
)
public void saveCustomer() {

    // Oracle database operation
}
```

For PostgreSQL:

java

```java
@Transactional(
    transactionManager = "postgresTransactionManager"
)
public void saveOrder() {

    // PostgreSQL database operation
}
```

### Important production consideration

If one business operation writes to both Oracle and PostgreSQL, two independent local transactions do not automatically provide atomicity.

Options include:

- JTA/XA distributed transactions when strict atomicity is required and supported.
- Saga pattern for distributed workflows.
- Transactional outbox for reliable event publishing.

Interview conclusion: I would configure independent data sources, entity manager factories, repository packages, and transaction managers. For cross-database consistency, I would evaluate distributed transaction requirements.

# Part 2: Advanced Spring Boot Questions

## 19. What happens internally when Spring Boot starts an application?

This is one of the most frequently asked Spring Boot internals questions.

Consider:

java

```java
@SpringBootApplication
public class Application {

    public static void main(String[] args) {

        SpringApplication.run(
            Application.class,
            args
        );
    }
}
```

Let's understand what happens internally.

### Step 1: JVM executes the main method

The JVM loads the application class and executes:

java

```java
SpringApplication.run(Application.class, args);
```

Spring Boot creates a `SpringApplication` instance and starts the application lifecycle.

### Step 2: SpringApplication prepares the environment

Spring Boot prepares the `Environment`.

It loads configuration from sources such as:

- `application.properties`.
- `application.yml`.
- Environment variables.
- JVM system properties.
- Command-line arguments.
- External configuration sources.

It also determines the active Spring profiles.

### Step 3: ApplicationContext is created

Spring Boot determines the application type.

For a typical Spring MVC application, it creates an `AnnotationConfigServletWebServerApplicationContext`.

The ApplicationContext manages:

- Spring beans.
- Dependency injection.
- Bean lifecycle.
- Application events.
- Configuration.

### Step 4: Auto-configuration happens

Spring Boot evaluates auto-configuration classes.

For example:

java

```java
@SpringBootApplication
```

includes:

java

```java
@SpringBootConfiguration

@EnableAutoConfiguration

@ComponentScan
```

Auto-configuration uses conditional annotations such as:

- `@ConditionalOnClass`
- `@ConditionalOnMissingBean`
- `@ConditionalOnProperty`
- `@ConditionalOnBean`

Example:

If Spring MVC dependencies are present, Spring Boot can configure MVC infrastructure automatically.

If a developer provides a custom bean, certain default beans may back off because of `@ConditionalOnMissingBean`.

### Step 5: Component scanning happens

Spring scans packages for components such as:

java

```java
@Component
@Service
@Repository
@Controller
@RestController
@Configuration
```

It registers bean definitions in the application context.

### Step 6: Bean creation and dependency injection

Spring creates singleton beans by default.

For example:

java

```java
@Service
public class OrderService {

    private final OrderRepository repository;

    public OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
```

Spring:

1. Creates the required beans.
2. Resolves constructor dependencies.
3. Injects dependencies.
4. Applies relevant bean post-processors.
5. Initializes beans.

### Step 7: Bean lifecycle callbacks execute

Important lifecycle mechanisms include:

- `BeanFactoryPostProcessor`.
- `BeanPostProcessor`.
- `@PostConstruct`.
- `InitializingBean`.
- Custom initialization methods.
- `SmartInitializingSingleton`.

Spring also creates proxies where necessary for features such as transactions, async execution, and method interception.

### Step 8: Embedded server starts

For a Spring MVC web application, Spring Boot starts the embedded server.

Common embedded servers:

- Tomcat.
- Jetty.
- Undertow.

The server starts listening on the configured port, typically 8080.

### Step 9: ApplicationRunner and CommandLineRunner execute

These components run after application startup.

Example:

java

```java
@Component
public class StartupRunner
        implements ApplicationRunner {

    @Override
    public void run(ApplicationArguments args) {

        System.out.println(
            "Application started successfully"
        );
    }
}
```

### Step 10: Application is ready

Spring Boot publishes the `ApplicationReadyEvent`.

At this point, the application is considered ready to serve requests.

## Spring Boot startup lifecycle diagram

1

JVM executes main()

2

SpringApplication.run()

3

Prepare Environment and load configuration

4

Create ApplicationContext

5

Perform component scanning and auto-configuration

6

Create beans and inject dependencies

7

Execute bean initialization callbacks

8

Start embedded web server

9

Execute ApplicationRunner / CommandLineRunner

10

Publish ApplicationReadyEvent

### Important follow-up interview questions

Q1. What is the difference between @SpringBootApplication and @EnableAutoConfiguration?

- `@SpringBootApplication` combines configuration, component scanning, and auto-configuration.
- `@EnableAutoConfiguration` enables Spring Boot's conditional auto-configuration mechanism.

Q2. What is the ApplicationContext?

It is the Spring IoC container responsible for managing beans, dependency injection, bean lifecycle, and application events.

Q3. What is auto-configuration?

Auto-configuration automatically configures Spring components based on the dependencies present, configuration properties, and existing beans.

Q4. What is the difference between CommandLineRunner and ApplicationRunner?

Both execute after the application context is initialized and before the application is considered fully ready.

- `CommandLineRunner` receives a `String... args`.
- `ApplicationRunner` receives an `ApplicationArguments` object.

Q5. What happens if a bean has a dependency that Spring cannot find?

Spring generally throws an exception such as `NoSuchBeanDefinitionException`, or an `UnsatisfiedDependencyException` during application startup.

# Quick revision table: Questions 11–19

| No. | Interview scenario | Main concept |
| --- | --- | --- |
| 11 | Transaction not rolling back | Rollback rules, Spring proxies |
| 12 | Two operations must succeed together | `@Transactional` |
| 13 | Connection pool exhaustion | HikariCP |
| 14 | Concurrent record updates | Optimistic/pessimistic locking |
| 15 | Duplicate records | Unique constraint, race condition |
| 16 | One million records | Spring Batch, JDBC batching |
| 17 | Locking implementation | `@Version`, `@Lock` |
| 18 | Multiple databases | Multiple DataSources and transaction managers |
| 19 | Spring Boot startup | IoC, auto-configuration, bean lifecycle |

## 5 particularly important concepts to master

If you're preparing for a senior Java developer interview, pay special attention to these:

1. Transaction propagation: `REQUIRED`, `REQUIRES_NEW`, `MANDATORY`, `SUPPORTS`, `NOT_SUPPORTED`, `NEVER`, `NESTED`.
2. Isolation levels: `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`.
3. Concurrency: Optimistic locking, pessimistic locking, deadlocks, race conditions.
4. Database performance: Indexing, execution plans, connection pooling, batch processing.
5. Spring internals: IoC container, BeanFactory, ApplicationContext, BeanPostProcessor, AOP proxies.

My recommendation: Make sure you can explain questions 11, 14, 15, 16, and 18 with working code. These are particularly useful for demonstrating real-world database and transaction experience in senior-level interviews.

---

# Advanced Spring Boot Interview Questions (19–24)

These are important senior-level Spring Boot interview questions. I'll explain each with internal working, implementation, code examples, and interview-ready answers.

## 19. What happens internally when Spring Boot starts an application?

When we execute `SpringApplication.run()`, Spring Boot performs several initialization steps to create and configure the application context.

### Internal startup flow

🚀 Under the Hood: How Spring Boot Starts Up | by Brij | Medium

[medium.com](<https://medium.com/%40brijsinghcode/under-the-hood-how-spring-boot-starts-up-862d029fb964?utm_source=chatgpt.com>)

Step-by-step execution:

1. SpringApplication initialization
   - Creates the `SpringApplication` instance.
   - Determines the application type:
     - SERVLET
     - REACTIVE
     - NONE
   - Loads `ApplicationContextInitializer` and `ApplicationListener` implementations.
2. Prepare Environment
   - Loads properties from `application.properties` or YAML.
   - Reads environment variables and JVM arguments.
   - Resolves active Spring profiles.
3. Create ApplicationContext
   - Creates the appropriate context, such as `AnnotationConfigServletWebServerApplicationContext`.
4. Prepare ApplicationContext
   - Registers bean definitions.
   - Processes configuration classes.
   - Applies context initializers.
5. Refresh ApplicationContext This is one of the most important stages.
   Internally, Spring:
   - Executes `BeanFactoryPostProcessor`.
   - Registers `BeanPostProcessor`.
   - Creates non-lazy singleton beans.
   - Performs dependency injection.
   - Executes initialization callbacks.
   - Starts the embedded web server through its lifecycle integration.
6. Application Started
   - Publishes `ApplicationStartedEvent`.
   - Executes `ApplicationRunner` and `CommandLineRunner`.
   - Publishes `ApplicationReadyEvent`.

### Important events

| Event | Purpose |
| --- | --- |
| ApplicationStartingEvent | Application startup begins |
| ApplicationEnvironmentPreparedEvent | Environment is ready |
| ApplicationContextInitializedEvent | Context initialized |
| ApplicationPreparedEvent | Context prepared |
| ContextRefreshedEvent | Context successfully refreshed |
| ApplicationStartedEvent | Context refreshed and startup completed |
| ApplicationReadyEvent | Application ready to serve traffic |

### Example

java

```java
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

To observe startup events:

java

```java
@Component
public class StartupListener {

    @EventListener
    public void onReady(ApplicationReadyEvent event) {
        System.out.println("Application is ready!");
    }
}
```

Interview tip: The most important method to understand is `refresh()` inside `AbstractApplicationContext`. It coordinates bean factory preparation, bean creation, dependency injection, post-processors, and lifecycle initialization.

## 20. How does Spring's dependency injection work internally?

Spring Dependency Injection (DI) is based on the Inversion of Control (IoC) container.

Instead of creating dependencies manually using `new`, Spring manages object creation and injects required dependencies.

### Internal working

Spring Framework — Recap Core Module | by Sivakumar Ravichandran | Medium

[sivakumar-hybris-dev.medium.com](<https://sivakumar-hybris-dev.medium.com/spring-framework-recap-core-module-df382eb02f3c?utm_source=chatgpt.com>)

Consider this example:

java

```java
@Repository
public class UserRepository {

    public void save() {
        System.out.println("User saved");
    }
}
```

java

```java
@Service
public class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }
}
```

### What happens internally?

Step 1: Component scanning

Spring scans packages to identify components annotated with:

- `@Component`
- `@Service`
- `@Repository`
- `@Controller`

Step 2: BeanDefinition creation

Spring creates metadata describing each bean.

A `BeanDefinition` contains information such as:

- Bean class
- Scope
- Constructor arguments
- Dependencies
- Initialization methods

Step 3: Bean instantiation

Spring creates bean instances using constructors or factory methods.

Step 4: Dependency resolution

Spring identifies the dependencies required by each bean.

For example, `UserService` requires `UserRepository`.

Spring finds the matching bean using type and, where needed, qualifiers or bean names.

Step 5: Dependency injection

Spring injects the required dependency into the constructor.

Step 6: Bean lifecycle

Spring executes:

- `Aware` callbacks where applicable.
- `BeanPostProcessor` before initialization.
- `@PostConstruct`.
- `InitializingBean.afterPropertiesSet()`.
- Custom init methods.
- `BeanPostProcessor` after initialization.

Step 7: Bean registration

The fully initialized bean becomes available from the application context.

### How does Spring resolve multiple implementations?

Suppose:

java

```java
public interface PaymentService {
    void pay();
}
```

java

```java
@Service
@Primary
public class UpiPaymentService implements PaymentService {
    public void pay() {}
}
```

java

```java
@Service
public class CardPaymentService implements PaymentService {
    public void pay() {}
}
```

Spring uses `@Primary` to select the preferred implementation.

Alternatively:

java

```java
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(
        @Qualifier("cardPaymentService")
        PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

### Important internal classes

| Class | Responsibility |
| --- | --- |
| BeanFactory | Core bean container |
| ApplicationContext | Advanced IoC container |
| BeanDefinition | Bean metadata |
| DefaultListableBeanFactory | Bean registration and lookup |
| AutowiredAnnotationBeanPostProcessor | Processes `@Autowired` and related injection annotations |
| CommonAnnotationBeanPostProcessor | Processes annotations such as `@Resource` and `@PostConstruct` |
| BeanPostProcessor | Customizes beans during lifecycle |

Interview tip: Spring DI is not simply reflection-based object creation. It involves bean metadata, dependency resolution, bean factories, post-processors, lifecycle callbacks, and potentially proxies.

## 21. How would you implement a custom Spring Boot starter?

A Spring Boot starter is a reusable module that provides predefined dependencies and automatic configuration.

For example, imagine creating a custom starter for an SMS notification service.

### Architecture

Custom Spring Boot Starter Explained: From Zero to Production. | by Shubham Vartak | Javarevisited | Apr, 2026 | Medium

[medium.com](<https://medium.com/javarevisited/custom-spring-boot-starter-explained-from-zero-to-production-ed8c81c7f60f?utm_source=chatgpt.com>)

We generally create two modules:

1. `sms-spring-boot-autoconfigure`
2. `sms-spring-boot-starter`

### Step 1: Create auto-configuration module

Create a properties class:

java

```java
@ConfigurationProperties(prefix = "sms")
public class SmsProperties {

    private String apiKey;
    private String sender;

    // getters and setters
}
```

Create the service:

java

```java
public class SmsService {

    private final SmsProperties properties;

    public SmsService(SmsProperties properties) {
        this.properties = properties;
    }

    public void sendSms(String message) {
        System.out.println(
            "Sending SMS: " + message
        );
    }
}
```

### Step 2: Create auto-configuration class

java

```java
@AutoConfiguration
@EnableConfigurationProperties(SmsProperties.class)
@ConditionalOnProperty(
    prefix = "sms",
    name = "enabled",
    havingValue = "true",
    matchIfMissing = true
)
public class SmsAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public SmsService smsService(
            SmsProperties properties) {

        return new SmsService(properties);
    }
}
```

`@ConditionalOnMissingBean` ensures that users can provide their own `SmsService` implementation.

### Step 3: Register auto-configuration

Create this file in the auto-configure module:

`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`

Add:

text

```text
com.example.sms.SmsAutoConfiguration
```

Spring Boot discovers this class through its auto-configuration import mechanism.

### Step 4: Create starter module

The starter module mainly contains dependencies on:

- `sms-spring-boot-autoconfigure`
- Required third-party libraries

### Step 5: Use the starter

Add the starter dependency to another application.

Configure:

yaml

```yaml
sms:
  enabled: true
  api-key: my-api-key
  sender: COMPANY
```

Use it directly:

java

```java
@Service
public class NotificationService {

    private final SmsService smsService;

    public NotificationService(SmsService smsService) {
        this.smsService = smsService;
    }

    public void notifyUser() {
        smsService.sendSms("Hello!");
    }
}
```

Interview tip: A starter is primarily a dependency convenience module, while auto-configuration provides the actual automatic bean configuration.

## 22. How would you implement caching using Redis and Spring Cache?

Spring Cache provides an abstraction that allows us to cache method results without manually implementing cache storage logic.

Redis can be used as the distributed cache provider.

### Architecture

Caching in APIs: Basics and Implementation in Spring | by Code Wiz | Javarevisited | Medium

[medium.com](<https://medium.com/javarevisited/caching-in-apis-basics-and-implementation-in-spring-6b76304ef93b?utm_source=chatgpt.com>)

### Step 1: Add dependencies

Maven:

xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

### Step 2: Configure Redis

yaml

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379

  cache:
    type: redis
```

### Step 3: Enable caching

java

```java
@SpringBootApplication
@EnableCaching
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(
            Application.class, args
        );
    }
}
```

### Step 4: Implement caching

java

```java
@Service
public class UserService {

    private final UserRepository repository;

    public UserService(UserRepository repository) {
        this.repository = repository;
    }

    @Cacheable(
        value = "users",
        key = "#userId"
    )
    public User getUser(Long userId) {
        System.out.println("Fetching from DB");

        return repository.findById(userId)
            .orElseThrow();
    }

    @CachePut(
        value = "users",
        key = "#user.id"
    )
    public User updateUser(User user) {
        return repository.save(user);
    }

    @CacheEvict(
        value = "users",
        key = "#userId"
    )
    public void deleteUser(Long userId) {
        repository.deleteById(userId);
    }
}
```

### How does it work internally?

When calling:

java

```java
userService.getUser(101L);
```

1. Spring Cache intercepts the method invocation using AOP.
2. It generates a cache key.
3. It checks Redis for the cached value.
4. If found, it returns the cached value.
5. If not found, it executes the actual method.
6. The result is stored in Redis.
7. Subsequent requests return the cached value.

### Important annotations

| Annotation | Purpose |
| --- | --- |
| `@Cacheable` | Reads from cache or stores the result |
| `@CachePut` | Always executes method and updates cache |
| `@CacheEvict` | Removes cache entries |
| `@Caching` | Combines multiple cache operations |
| `@CacheConfig` | Defines common cache configuration |

### Production-level considerations

For a real production application, consider:

- Configure TTL (time to live).
- Use Redis serialization carefully.
- Avoid caching sensitive information.
- Handle cache failures.
- Prevent cache stampede.
- Consider cache invalidation strategies.
- Monitor Redis memory and latency.

Important interview question: What is the self-invocation problem?

Consider:

java

```java
public void process() {
    getUser(101L);
}
```

If `getUser()` is annotated with `@Cacheable`, caching might not work when invoked through `this` or another internal method call.

Why?

Because Spring's default caching mechanism uses proxies. Internal method calls bypass the proxy.

## 23. Your application needs configuration changes without restarting. How would you achieve this?

Spring Boot provides several approaches for dynamic configuration updates.

The best solution depends on whether the configuration comes from a centralized configuration server or a local source.

### Approach 1: Spring Cloud Config + Actuator Refresh

This is useful in microservices architectures.

Architecture:

Decouple Configuration from Application Code with Spring Cloud Config | by Bruna Castelo Branco Santos | navalia | Medium

[medium.com](<https://medium.com/navalia/decouple-configuration-from-application-code-with-spring-cloud-config-2a0ecfcfca04?utm_source=chatgpt.com>)

Step 1: Add dependencies

- Spring Cloud Config Client
- Spring Boot Actuator

Step 2: Configure Config Server

yaml

```yaml
spring:
  application:
    name: order-service

  config:
    import: "optional:configserver:http://localhost:8888"
```

Step 3: Use `@RefreshScope`

java

```java
@Component
@RefreshScope
public class ApplicationConfig {

    @Value("${application.message}")
    private String message;

    public String getMessage() {
        return message;
    }
}
```

Step 4: Expose refresh endpoint

yaml

```yaml
management:
  endpoints:
    web:
      exposure:
        include: refresh,health,info
```

Step 5: Trigger refresh

bash

```bash
curl -X POST http://localhost:8080/actuator/refresh
```

Spring refreshes the relevant configuration and recreates beans managed by `@RefreshScope`.

### Approach 2: Dynamic configuration using AtomicReference

For custom runtime configuration, you can maintain configuration in an atomic reference.

java

```java
@Component
public class DynamicConfig {

    private final AtomicReference<String> message =
        new AtomicReference<>("Default Message");

    public String getMessage() {
        return message.get();
    }

    public void updateMessage(String newMessage) {
        message.set(newMessage);
    }
}
```

The application can read the latest value without restarting or recreating the Spring context.

### Approach 3: Kubernetes ConfigMap

In Kubernetes environments:

- Store configuration in ConfigMaps.
- Mount configuration as files.
- Watch for changes.
- Reload configuration in the application.

Note that environment variables sourced from ConfigMaps generally require a pod restart to reflect changes.

### Comparison

| Approach | Best use case |
| --- | --- |
| Spring Cloud Config | Centralized microservice configuration |
| `@RefreshScope` | Refreshing Spring-managed configuration beans |
| AtomicReference | Custom runtime configuration |
| Kubernetes ConfigMap | Containerized application configuration |

Interview tip: Don't assume changing `application.properties` automatically updates existing Spring beans. Configuration values are generally injected during bean initialization. You need an explicit refresh or dynamic configuration mechanism.

## 24. How would you implement graceful shutdown so that in-flight requests complete before the application stops?

Graceful shutdown ensures that the application stops accepting new requests while allowing already-running requests to complete.

This is particularly important in microservices deployed using Kubernetes, Docker, or load balancers.

### Architecture

Graceful Shutdowns: The Forgotten Art of Making Your Services Resilient to Deployments

[linkedin.com](<https://www.linkedin.com/pulse/graceful-shutdowns-forgotten-art-making-your-services-jisan-ahmed-xuw2c?utm_source=chatgpt.com>)

### Step 1: Enable graceful shutdown

In Spring Boot 3.x:

yaml

```yaml
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

The application allows up to 30 seconds for the relevant lifecycle shutdown phase to complete.

### Step 2: Understand internal working

When the application receives a shutdown signal:

1. Spring initiates application context shutdown.
2. The embedded web server stops accepting new requests.
3. Existing requests are allowed to finish.
4. Spring waits for the configured shutdown timeout.
5. Lifecycle-managed beans are stopped.
6. Application resources are released.
7. The application process terminates.

### Step 3: Implement custom cleanup

You can use `@PreDestroy` for resource cleanup.

java

```java
@Component
public class ApplicationCleanup {

    @PreDestroy
    public void cleanup() {
        System.out.println(
            "Cleaning up application resources"
        );
    }
}
```

For more sophisticated lifecycle management, implement `SmartLifecycle`.

java

```java
@Component
public class CustomLifecycle
        implements SmartLifecycle {

    private volatile boolean running = false;

    @Override
    public void start() {
        running = true;
    }

    @Override
    public void stop() {
        running = false;
        System.out.println("Stopping service");
    }

    @Override
    public boolean isRunning() {
        return running;
    }

    @Override
    public void stop(Runnable callback) {
        running = false;

        // Complete asynchronous shutdown work here.
        callback.run();
    }
}
```

### Step 4: Kubernetes considerations

For production deployments, also configure:

- Readiness probes to remove the instance from service.
- Liveness probes to detect unhealthy instances.
- `terminationGracePeriodSeconds`.
- Load balancer deregistration.
- Sufficient time for in-flight requests.

Example:

yaml

```yaml
spec:
  terminationGracePeriodSeconds: 45
```

The Kubernetes termination grace period should be longer than the application's expected graceful shutdown duration, with sufficient time for orchestration and cleanup.

### Important interview distinction

| Feature | Purpose |
| --- | --- |
| Graceful shutdown | Allows in-flight requests to complete |
| `@PreDestroy` | Executes cleanup before bean destruction |
| SmartLifecycle | Controls component startup and shutdown |
| Readiness probe | Controls whether an instance receives traffic |
| Liveness probe | Determines whether an application should be restarted |

Interview tip: Graceful shutdown does not guarantee that every request completes. Requests exceeding the shutdown timeout can still be interrupted. Also, it is important to coordinate application shutdown with load balancer deregistration and Kubernetes termination settings.

# Quick Revision: Questions 19–24

| Question | Most important internal concept |
| --- | --- |
| 19. Spring Boot startup | `SpringApplication.run()` and `refresh()` |
| 20. Dependency Injection | IoC Container, BeanFactory, BeanPostProcessor |
| 21. Custom Starter | AutoConfiguration and Conditional Beans |
| 22. Redis Caching | Spring AOP Proxy and CacheManager |
| 23. Dynamic Configuration | Spring Cloud Config and `@RefreshScope` |
| 24. Graceful Shutdown | Lifecycle Management and Web Server Shutdown |

## Bonus: Senior-level follow-up questions

These are commonly useful when interviewers go deeper into these topics:

1. What is the difference between `BeanFactoryPostProcessor` and `BeanPostProcessor`?
2. Why does `@Transactional` sometimes not work during self-invocation?
3. How does Spring Boot auto-configuration decide which beans to create?
4. What happens if two beans have circular dependencies?
5. How do you prevent cache stampede in Redis?
6. How does `@RefreshScope` work internally?
7. What happens if an HTTP request is still running when the shutdown timeout expires?
8. How would you implement distributed caching across multiple Spring Boot instances?

My recommendation: For a senior Java/Spring Boot interview, pay special attention to questions 19, 20, 22, and 24. Interviewers often move beyond annotations and ask you to explain what happens internally, how proxies work, and how you would handle production failures.

---
