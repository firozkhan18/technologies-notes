Advanced Spring Boot Interview Questions – Internal Working & Implementation

These are advanced Spring Boot interview questions commonly asked for senior Java developers, lead engineers, and backend architects.

I'll explain each topic in three parts:

1. Internal working – what happens behind the scenes.
2. Implementation – how to implement it in a real application.
3. Interview perspective – important points to explain to an interviewer.

1. What happens internally when Spring Boot starts an application?

Consider this application:

java

@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}

Internal startup flow

Spring Boot startup lifecycle

1. SpringApplication.run()
   Creates the SpringApplication instance and starts the application lifecycle.
2. Prepare Environment
   Loads application.properties/application.yml, environment variables, system properties and command-line arguments.
3. Create ApplicationContext
   Creates the appropriate context, such as AnnotationConfigServletWebServerApplicationContext for a servlet application.
4. Load Bean Definitions
   Scans components and registers bean definitions from configuration classes and auto-configurations.
5. Refresh ApplicationContext
   Processes bean factories, applies BeanFactoryPostProcessors, registers BeanPostProcessors and creates non-lazy singleton beans.
6. Auto-Configuration
   Configures beans based on classpath dependencies, properties and existing beans.
7. Start Embedded Server
   Starts embedded Tomcat, Jetty or Undertow, depending on the application configuration.
8. Application Ready
   Publishes application ready events and executes ApplicationRunner and CommandLineRunner.

What does @SpringBootApplication do internally?

It combines three annotations:

java

@SpringBootApplication
public class MyApplication {
}

Equivalent to:

java

@Configuration
@EnableAutoConfiguration
@ComponentScan
public class MyApplication {
}

1. @Configuration

Marks the class as a source of bean definitions.

2. @ComponentScan

Scans packages for:

- @Component
- @Service
- @Repository
- @Controller
- @RestController

3. @EnableAutoConfiguration

Enables Spring Boot's automatic configuration mechanism.

For example, if Spring Boot detects:

- Spring MVC on the classpath.
- An embedded servlet container.
- No existing custom MVC configuration that disables the relevant defaults.

It configures the web application infrastructure.

How does auto-configuration work internally?

Spring Boot uses conditional configuration.

Example:

java

@Configuration
@ConditionalOnClass(DataSource.class)
@ConditionalOnMissingBean(DataSource.class)
public class DatabaseAutoConfiguration {

    @Bean
    public DataSource dataSource() {
        return DataSourceBuilder.create()
                .url("jdbc:mysql://localhost:3306/test")
                .username("root")
                .password("root")
                .build();
    }
}

Important conditions:

Annotation | Purpose
@ConditionalOnClass | Class exists in classpath
@ConditionalOnMissingBean | Bean does not already exist
@ConditionalOnBean | Another bean exists
@ConditionalOnProperty | Property matches expected value
@ConditionalOnResource | Resource exists

Spring Boot 3 uses auto-configuration imports through:

META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports

Interview takeaway: Spring Boot doesn't magically create everything. It evaluates conditional configuration classes and registers appropriate beans in the ApplicationContext.

2. How does Spring Dependency Injection work internally?

Dependency Injection means Spring creates objects and injects their dependencies rather than requiring developers to instantiate everything manually.

Consider:

java

@Service
public class PaymentService {

    private final PaymentRepository repository;

    public PaymentService(PaymentRepository repository) {
        this.repository = repository;
    }
}

Internal working

Spring uses the following components:

- BeanFactory
- ApplicationContext
- BeanDefinition
- BeanPostProcessor
- DependencyDescriptor
- AutowireCapableBeanFactory

Bean creation lifecycle

How Spring creates and injects beans

1. Bean scanning: Spring discovers PaymentService and PaymentRepository.
2. BeanDefinition registration: Stores metadata about bean classes, scopes and dependencies.
3. Bean instantiation: Creates the required objects.
4. Dependency resolution: Identifies constructor parameters and finds matching beans.
5. Dependency injection: Injects resolved dependencies into the constructor.
6. Bean initialization: Executes aware callbacks, before-initialization processors, initialization callbacks and after-initialization processors.
7. Bean ready: The initialized bean becomes available for use.

How does @Autowired work internally?

Example:

java

@Service
public class OrderService {

    @Autowired
    private PaymentService paymentService;
}

Internally, Spring uses AutowiredAnnotationBeanPostProcessor.

It:

1. Inspects bean fields, constructors and methods.
2. Identifies injection points.
3. Resolves dependencies from the BeanFactory.
4. Injects matching bean instances using reflection where applicable.

What happens if multiple implementations exist?

Example:

java

public interface PaymentService {
    void pay();
}

java

@Service
public class CreditCardPayment implements PaymentService {
    public void pay() {}
}

java

@Service
public class UpiPayment implements PaymentService {
    public void pay() {}
}

Now:

java

@Autowired
private PaymentService paymentService;

Spring encounters ambiguity and throws NoUniqueBeanDefinitionException, unless a resolution rule applies.

Solutions:

Using @Primary

java

@Primary
@Service
public class UpiPayment implements PaymentService {
}

Using @Qualifier

java

@Autowired
public OrderService(
    @Qualifier("creditCardPayment")
    PaymentService paymentService) {

    this.paymentService = paymentService;
}

How does Spring handle circular dependencies?

Example:

- A depends on B.
- B depends on A.

For certain singleton beans using setter or field injection, Spring can resolve circular dependencies using early singleton references and its three-level singleton cache.

The caches are:

1. singletonObjects
2. earlySingletonObjects
3. singletonFactories

However, constructor-based circular dependencies cannot be resolved this way and generally result in BeanCurrentlyInCreationException.

Interview takeaway: Prefer constructor injection because it makes dependencies explicit, supports immutability and exposes circular dependencies early.

3. How would you implement a custom Spring Boot Starter?

Suppose multiple microservices need the same functionality:

- Common logging.
- Common exception handling.
- Redis configuration.
- Authentication utilities.
- Custom auditing.

Instead of implementing the same configuration in every service, create a reusable Spring Boot starter.

Architecture

common-logging-spring-boot-starter

Reusable dependency

Service A

Service B

Both services receive the same auto-configured functionality.

Step 1: Create starter project

Example project structure:

text

common-logging-spring-boot-starter
│
├── pom.xml
└── src/main
    ├── java
    │   └── com.example.logging
    │       ├── LoggingAutoConfiguration.java
    │       └── LoggingProperties.java
    │
    └── resources
        └── META-INF/spring
            └── org.springframework.boot.autoconfigure.AutoConfiguration.imports

Step 2: Create configuration properties

java

@ConfigurationProperties(prefix = "custom.logging")
public class LoggingProperties {

    private boolean enabled = true;

    private String applicationName = "default-app";

    public boolean isEnabled() {
        return enabled;
    }

    public void setEnabled(boolean enabled) {
        this.enabled = enabled;
    }

    public String getApplicationName() {
        return applicationName;
    }

    public void setApplicationName(String applicationName) {
        this.applicationName = applicationName;
    }
}

Step 3: Create auto-configuration

java

@AutoConfiguration
@EnableConfigurationProperties(LoggingProperties.class)
@ConditionalOnProperty(
    prefix = "custom.logging",
    name = "enabled",
    havingValue = "true",
    matchIfMissing = true
)
public class LoggingAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public CustomLogger customLogger(
            LoggingProperties properties) {

        return new CustomLogger(
            properties.getApplicationName()
        );
    }
}

Step 4: Register auto-configuration

File:

META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports

Contents:

text

com.example.logging.LoggingAutoConfiguration

Step 5: Create starter dependency

Add the required dependency to the starter's Maven POM.

xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-autoconfigure</artifactId>
</dependency>

Publish the starter to an internal Maven repository or Maven Central.

Step 6: Consume the starter

In another microservice:

xml

<dependency>
    <groupId>com.example</groupId>
    <artifactId>common-logging-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>

Configure:

yaml

custom:
  logging:
    enabled: true
    application-name: order-service

Now Spring Boot automatically loads the configuration.

Interview takeaway: A good starter should provide sensible defaults, conditional configuration, externalized properties and allow applications to override default beans.

4. How would you implement caching using Redis and Spring Cache?

Suppose an application frequently fetches customer information from a database.

Without caching:

text

Request → Service → Database → Response

With Redis:

text

Request → Service → Redis
                    |
              Cache Hit?
                /     \
              Yes      No
               |        |
             Return   Database
                        |
                     Redis Cache
                        |
                      Return

Step 1: Add dependencies

xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

Step 2: Configure Redis

yaml

spring:
  data:
    redis:
      host: localhost
      port: 6379
      timeout: 2000ms

Step 3: Enable caching

java

@Configuration
@EnableCaching
public class CacheConfig {
}

Step 4: Implement caching

java

@Service
public class CustomerService {

    private final CustomerRepository repository;

    public CustomerService(CustomerRepository repository) {
        this.repository = repository;
    }

    @Cacheable(
        value = "customers",
        key = "#customerId"
    )
    public Customer getCustomer(Long customerId) {

        System.out.println("Fetching from database");

        return repository.findById(customerId)
                .orElseThrow();
    }
}

What happens?

- First request: Redis cache miss.
- Spring executes the method.
- Database returns customer.
- Result is stored in Redis.
- Subsequent requests: cached result is returned without executing the method.

Step 5: Update cache when data changes

java

@CachePut(
    value = "customers",
    key = "#customer.id"
)
public Customer updateCustomer(Customer customer) {

    return repository.save(customer);
}

@CachePut always executes the method and updates the cache with the result.

Step 6: Evict cache

java

@CacheEvict(
    value = "customers",
    key = "#customerId"
)
public void deleteCustomer(Long customerId) {

    repository.deleteById(customerId);
}

Important caching annotations

Annotation | Purpose
@EnableCaching | Enables Spring Cache
@Cacheable | Reads cache or executes method
@CachePut | Always executes and updates cache
@CacheEvict | Removes cached data
@Caching | Combines multiple cache operations

Advanced: Configure TTL

Redis cache should not remain forever in most applications.

java

@Configuration
@EnableCaching
public class RedisCacheConfig {

    @Bean
    public RedisCacheConfiguration
            redisCacheConfiguration() {

        return RedisCacheConfiguration
            .defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .disableCachingNullValues();
    }
}

You can also configure different TTLs for different caches using RedisCacheManager.

Important senior-level interview questions

Q: What happens if Redis goes down?

The default Spring Cache abstraction does not automatically guarantee database fallback when Redis is unavailable.

You need an explicit strategy, such as:

- Exception handling around cache access.
- A fallback cache implementation.
- A circuit breaker.
- Graceful degradation to database reads.

Q: What is cache stampede?

When a popular cache entry expires, multiple requests may simultaneously query the database to rebuild it.

Solutions:

- Distributed locking.
- Cache warming.
- TTL randomization.
- Request coalescing.

Q: Does @Cacheable work with private methods?

Spring's default proxy-based caching does not intercept private methods or self-invocation within the same bean.

Interview takeaway: Redis provides distributed caching across multiple application instances, while Spring Cache provides a consistent abstraction for cache operations.

5. Your application needs configuration changes without restarting. How would you achieve this?

This is a common requirement in microservices and cloud-native applications.

For example, suppose you have:

yaml

payment:
  retry-count: 3
  timeout: 5000

You want to change retry-count to 5 without restarting the application.

There are several approaches.

Approach 1: Spring Cloud Config + Actuator Refresh

Architecture:

Git Repository / Config Server

Spring Boot Microservice

POST /actuator/refresh

Refresh-scoped beans receive updated configuration

Add dependencies:

- spring-cloud-starter-config
- spring-boot-starter-actuator

Expose refresh endpoint:

yaml

management:
  endpoints:
    web:
      exposure:
        include: health,refresh

Create a configuration class:

java

@Component
@RefreshScope
@ConfigurationProperties(prefix = "payment")
public class PaymentProperties {

    private int retryCount;

    private int timeout;

    public int getRetryCount() {
        return retryCount;
    }

    public void setRetryCount(int retryCount) {
        this.retryCount = retryCount;
    }

    public int getTimeout() {
        return timeout;
    }

    public void setTimeout(int timeout) {
        this.timeout = timeout;
    }
}

When configuration changes, trigger:

http

POST /actuator/refresh

Spring Cloud refreshes the environment and recreates refresh-scoped beans when accessed again.

Approach 2: Using @RefreshScope

Example:

java

@Service
@RefreshScope
public class PaymentService {

    @Value("${payment.retry-count}")
    private int retryCount;

    public void processPayment() {

        System.out.println(retryCount);
    }
}

When refresh is triggered, the refresh-scoped target is recreated and the updated property is injected.

Approach 3: Kubernetes ConfigMaps

In Kubernetes, you can store application configurations in ConfigMaps.

However, there is an important distinction:

- Mounted ConfigMap files can be updated eventually.
- Environment variables sourced from ConfigMaps do not update in an already running process.
- Spring Boot does not automatically rebind all properties just because a mounted file changes.

You need a refresh mechanism or a file watcher/configuration reload implementation.

Which approach would you choose?

Requirement | Recommended approach
Centralized configuration | Spring Cloud Config
Dynamic bean refresh | @RefreshScope
Kubernetes-native configuration | ConfigMaps
Configuration event broadcasting | Spring Cloud Bus
Immediate application-specific updates | Custom configuration management

Important: Not all configuration changes can be applied without restarting. For example, changing server ports, database connection pool architecture or certain infrastructure-level beans may require recreation or restart.

Also, protect actuator refresh endpoints with authentication and network restrictions.

6. How would you implement graceful shutdown so that in-flight requests complete before the application stops?

Imagine your application is processing 100 requests when Kubernetes sends a termination signal.

If the application stops immediately, requests may fail.

Graceful shutdown ensures that:

1. The application stops accepting new requests.
2. Existing requests are allowed to complete.
3. The application waits for a configured period.
4. Remaining resources are closed.

Architecture

SIGTERM received

Stop accepting new requests

Complete in-flight requests

Close application resources

Application terminated

Step 1: Enable graceful shutdown

Spring Boot supports graceful shutdown natively.

In application.yml:

yaml

server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

That's the basic configuration.

Step 2: What happens internally?

When Spring Boot receives a shutdown signal:

1. The embedded web server begins graceful shutdown.
2. The server stops accepting new requests.
3. Existing requests are allowed to finish.
4. Spring's lifecycle processor waits for shutdown phases to complete, subject to the configured timeout.
5. The ApplicationContext closes.
6. Beans receive their destruction callbacks.

For example:

java

@Component
public class CustomResource {

    @PreDestroy
    public void cleanup() {

        System.out.println("Cleaning up resources...");
    }
}

Step 3: Handle Kubernetes termination properly

In Kubernetes, configure an adequate termination grace period:

yaml

spec:
  terminationGracePeriodSeconds: 45

The termination grace period should be longer than the application's shutdown timeout, leaving time for the remaining cleanup.

Also consider:

- Readiness probes.
- Load balancer deregistration.
- Pod termination handling.
- Long-running asynchronous tasks.

Step 4: Handle asynchronous tasks

For asynchronous workloads, configure an executor that waits for submitted tasks to complete.

Example:

java

@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean
    public ThreadPoolTaskExecutor taskExecutor() {

        ThreadPoolTaskExecutor executor =
                new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);

        executor.setWaitForTasksToCompleteOnShutdown(true);
        executor.setAwaitTerminationSeconds(25);

        executor.initialize();

        return executor;
    }
}

Note that graceful shutdown of HTTP requests does not automatically guarantee completion of every background task, message listener or external operation. Those need their own shutdown coordination.

Interview takeaway: Spring Boot graceful shutdown is enabled through configuration, but production-grade shutdown also requires coordination with Kubernetes, load balancers, asynchronous executors and message consumers.

Bonus: Important advanced follow-up questions

These questions often follow the six topics above in senior-level Spring Boot interviews.

Question | Key concept to explain
How does Spring create proxy objects? | JDK dynamic proxies and CGLIB
How does @Transactional work internally? | AOP proxies and transaction interceptors
Why does @Transactional fail during self-invocation? | Proxy bypass
How does Spring resolve bean ambiguity? | @Primary, @Qualifier
What is the difference between BeanFactory and ApplicationContext? | Dependency injection and application infrastructure
How does Spring handle multiple application profiles? | Environment and PropertySources
How do you prevent duplicate Kafka message processing? | Idempotency and deduplication
How do you handle distributed transactions? | Saga pattern and outbox pattern
How does Spring Boot auto-configuration get selected? | Conditional annotations and imports
How do you troubleshoot slow application startup? | Startup metrics, lazy initialization and bean analysis

Recommended interview preparation order

Senior Spring Boot preparation roadmap

1. Spring Core Internals
   IoC, DI, BeanFactory, ApplicationContext, bean lifecycle, circular dependencies.
2. Spring Boot Internals
   Auto-configuration, conditional beans, starters, application startup.
3. Spring AOP and Transactions
   Proxies, propagation, isolation, rollback, transaction management.
4. Performance and Scalability
   Redis caching, connection pooling, async processing, thread pools.
5. Cloud-Native Spring Boot
   Dynamic configuration, service discovery, health checks, graceful shutdown.
6. Microservices Architecture
   Kafka, resilience, distributed transactions, idempotency and observability.

My recommendation: For a senior Java/Spring Boot interview, don't just memorize annotations. Be prepared to explain what happens internally, which Spring classes are responsible, what can fail in production, and how you would troubleshoot it.

I can also prepare a set of 50 advanced Spring Boot interview questions with detailed answers, internal diagrams, real-world scenarios, and Java code examples, targeted at 5–10 years of experience.


---


---

Garbage Collection & Memory Management – Interview Preparation

Garbage Collection (GC) and Memory Management are important interview topics, especially for Java, .NET, JavaScript, Python, and backend developer roles.

Let's cover them with interview questions, real-world scenarios, memory leak prevention, and practical examples.

1. Garbage Collection fundamentals

What is Garbage Collection?

Garbage Collection is an automatic memory management process that identifies objects that are no longer reachable by an application and reclaims their memory.

Example in Java:

java

public class Main {
    public static void main(String[] args) {
        Employee emp = new Employee();

        emp = null;
    }
}

- An Employee object is created in heap memory.
- emp references the object.
- When emp = null executes, the object becomes eligible for garbage collection if no other references exist.
- The JVM may reclaim its memory during a future GC cycle.

Important memory areas

Memory area | Purpose
Heap | Stores objects and arrays
Stack | Stores method calls and local variables
Metaspace | Stores class metadata in Java
PC Register | Tracks the current instruction
Native Method Stack | Supports native method execution

Types of Garbage Collectors in Java

- Serial GC
- Parallel GC
- G1 GC
- ZGC
- Shenandoah GC

2. Frequently asked interview questions

Basic questions

1. What is Garbage Collection?
2. Why do we need Garbage Collection?
3. What is the difference between stack and heap memory?
4. Can we force Garbage Collection in Java?
5. What is the difference between System.gc() and automatic GC?
6. What makes an object eligible for GC?
7. What is the difference between memory allocation and deallocation?
8. What is a memory leak?
9. What is OutOfMemoryError?
10. What is StackOverflowError?

Intermediate questions

11. Explain Young Generation and Old Generation.
12. What are Minor GC, Major GC, and Full GC?
13. What is the difference between strong, weak, soft, and phantom references?
14. What is Stop-The-World (STW)?
15. What is object promotion?
16. What is the role of the Survivor spaces?
17. What is object finalization, and why is it discouraged?
18. What is the difference between memory leak and memory fragmentation?
19. What is a GC root?
20. How does JVM identify unreachable objects?

Advanced questions

21. Explain G1 Garbage Collector architecture.
22. How does ZGC reduce pause times?
23. What is concurrent garbage collection?
24. What is GC tuning?
25. What is allocation pressure?
26. How do you investigate frequent Full GC?
27. What is the difference between throughput and latency in GC?
28. How can excessive object creation impact application performance?
29. How do you troubleshoot OutOfMemoryError in production?
30. How do you identify objects preventing garbage collection?

3. Real-time scenario-based interview questions

These are particularly important for experienced developers.

Scenario 1: Application memory continuously increases

Interviewer: Your application starts with 500 MB memory usage. After running for several hours, memory reaches 4 GB. What could be the reason?

Expected answer:

Possible reasons:

- Memory leak.
- Static collections retaining objects.
- Objects unnecessarily held in cache.
- Unclosed database connections.
- ThreadLocal variables retaining objects.
- List or Map continuously growing.

How would you investigate?

1. Monitor heap usage.
2. Check GC logs.
3. Capture a heap dump.
4. Analyze the heap dump using Eclipse MAT or VisualVM.
5. Identify objects consuming the most memory.
6. Check GC roots and reference chains.
7. Fix the references preventing garbage collection.

Scenario 2: Objects are not getting garbage collected

Interviewer: You have removed an object from your business logic, but memory is not released. Why?

Answer:

Because another reference may still point to that object.

Example:

java

public class MemoryExample {

    static List<Object> cache = new ArrayList<>();

    public static void main(String[] args) {
        Object obj = new Object();

        cache.add(obj);

        obj = null;
    }
}

Although obj is null, the static cache still holds a reference.

Therefore, the object is not eligible for GC.

Solution:

java

cache.clear();

Or remove unnecessary entries individually.

Scenario 3: Frequent Full GC in production

Interviewer: Your production application experiences frequent Full GC, causing performance degradation. What will you do?

Answer:

- Analyze GC logs.
- Check heap occupancy before and after GC.
- Identify excessive object allocation.
- Investigate memory leaks.
- Analyze old-generation memory usage.
- Check large object creation.
- Review heap dump.
- Evaluate GC configuration and heap sizing.

The goal is to identify the root cause rather than simply increasing heap size.

Scenario 4: OutOfMemoryError

Interviewer: Your application suddenly throws:

java

java.lang.OutOfMemoryError: Java heap space

How will you resolve it?

Answer:

1. Check application logs.
2. Capture a heap dump.
3. Analyze retained heap.
4. Identify large collections and object references.
5. Find memory leaks.
6. Optimize object creation and caching.
7. Increase heap size only if justified.

Useful JVM options:

bash

-XX:+HeapDumpOnOutOfMemoryError
-XX:HeapDumpPath=/logs/heapdump.hprof

Scenario 5: Static HashMap causes a memory leak

Interviewer: A developer stores user session information in a static HashMap. What can go wrong?

Answer:

Static variables remain reachable through their class while the class is loaded.

If session objects are never removed, they remain in memory.

Solution:

- Remove expired sessions.
- Implement cache eviction.
- Set appropriate expiration policies.
- Monitor cache size.
- Use a cache implementation with maximum size and TTL.

Scenario 6: Large file processing causes memory problems

Interviewer: Your application processes a 5 GB CSV file and throws OutOfMemoryError. How would you fix it?

Answer:

Avoid loading the entire file into memory.

Bad approach:

java

List<String> lines = Files.readAllLines(path);

Better approach:

java

try (Stream<String> lines = Files.lines(path)) {
    lines.forEach(line -> {
        process(line);
    });
}

Process data in batches and release unnecessary references.

Scenario 7: ThreadLocal memory leak

Interviewer: Your application uses ThreadLocal variables in a thread pool. Can they cause memory leaks?

Answer:

Yes.

Thread pool threads are reused. ThreadLocal values can remain associated with threads after the request finishes.

Solution:

java

private static final ThreadLocal<String> userContext =
        new ThreadLocal<>();

public void processRequest() {
    try {
        userContext.set("User123");

        // Business logic

    } finally {
        userContext.remove();
    }
}

Always clean up ThreadLocal values when they are no longer required.

Scenario 8: High CPU usage caused by GC

Interviewer: Your application CPU usage reaches 90%, and GC is consuming significant CPU. What would you check?

Answer:

- Excessive temporary object creation.
- Frequent minor GC.
- Frequent Full GC.
- Large collections.
- Unnecessary object copying.
- Inefficient caching.
- GC thread activity.

Optimize allocation patterns and evaluate the appropriate collector.

4. Memory leak prevention scenarios

Scenario | Prevention
Static collections | Remove unused objects
Cache growth | TTL and eviction policies
ThreadLocal | Always call remove()
Database connections | Use try-with-resources
Event listeners | Unregister unused listeners
Large file processing | Stream data
Unbounded queues | Configure maximum capacity
Object references | Release unnecessary references
Session management | Expire inactive sessions
Excessive object creation | Reuse objects where appropriate

5. Practical coding interview questions

Question 1: Find the memory leak

java

public class Cache {

    private static List<String> users = new ArrayList<>();

    public void addUser(String user) {
        users.add(user);
    }
}

What is the problem?

Answer: The static list keeps growing and retains all added strings.

Question 2: Identify the GC eligibility

java

Employee e1 = new Employee();
Employee e2 = e1;

e1 = null;
e2 = null;

Is the Employee object eligible for GC?

Answer: Yes, assuming no other references exist.

Question 3: Identify the issue

java

try {
    Connection connection = dataSource.getConnection();

    // Execute database operations

} catch (Exception e) {
    e.printStackTrace();
}

What is wrong?

Answer: The connection is not explicitly closed.

Better:

java

try (Connection connection = dataSource.getConnection()) {

    // Execute database operations

} catch (Exception e) {
    e.printStackTrace();
}

6. Important troubleshooting tools

Tool | Purpose
JConsole | JVM monitoring
VisualVM | Heap and CPU monitoring
Eclipse MAT | Heap dump analysis
JFR | Java Flight Recorder
jstat | GC statistics
jmap | Heap dump and heap information
jcmd | JVM diagnostic commands
GC Logs | Garbage collection analysis

Useful commands:

bash

jps -l

bash

jstat -gcutil <pid> 1000

bash

jcmd <pid> GC.heap_info

bash

jcmd <pid> GC.heap_dump /tmp/heap.hprof

7. Mock interview practice

Let's test your understanding with real-world interview scenarios.

Java GC mock interview

5 questions

Q1. An application has 2 GB heap memory. After Full GC, memory usage remains at 1.8 GB. What does this indicate?

GC is not working

A large amount of memory is still reachable or retained

Stack memory is full

CPU is overloaded

Q2. An object is assigned null, but it is not garbage collected. Why?

Java does not support GC

Another reference may still point to it

Null increases heap memory

The JVM is restarted

Q3. Which is the safest way to clean up a ThreadLocal in a thread pool?

System.gc()

Set it to null only

Call ThreadLocal.remove() in finally

Restart the thread

Q4. A service processes millions of records and experiences OutOfMemoryError. What is the best first design improvement?

Load all records into a List

Process records in batches or streams

Call System.gc() after every record

Increase thread count

Q5. Which tool is particularly useful for finding objects retaining large amounts of heap memory?

Eclipse MAT

Maven

Postman

Git

 Submit answers

8. Suggested preparation roadmap

1. Understand Heap vs Stack.
2. Learn GC fundamentals and object lifecycle.
3. Understand Young and Old Generation.
4. Study memory leaks with coding examples.
5. Practice heap dump analysis.
6. Learn GC logs and JVM diagnostic commands.
7. Practice production troubleshooting scenarios.
8. Prepare architecture-level memory optimization questions.

One important question: Which technology are you preparing for?

- Java / Spring Boot
- .NET / C#
- JavaScript / Node.js
- Python
- General memory management concepts

I can tailor the next set into 50 advanced scenario-based interview questions with answers, real production incidents, debugging approaches, and coding examples for that technology.

---
Java & Spring Boot: 50 Advanced Garbage Collection and Memory Management Interview Questions

Java interview preparation Experienced developer level

We'll focus on real-world production scenarios, coding problems, troubleshooting, and interview-ready answers.

Part 1: Garbage Collection fundamentals

1. What happens when you create an object in Java?

java

Employee emp = new Employee();

Answer:

1. JVM allocates memory for the object on the heap.
2. The reference variable emp refers to the object.
3. When the object is no longer reachable, it becomes eligible for GC.
4. The garbage collector eventually reclaims its memory.

2. What is the difference between Stack and Heap?

Stack | Heap
Stores method frames | Stores objects
Thread-specific | Shared between threads
Automatically managed | Managed by GC
Usually faster allocation | Allocation depends on object and JVM
StackOverflowError possible | OutOfMemoryError possible

3. Can we force Garbage Collection?

Answer: No. We can request GC using:

java

System.gc();

But JVM is not guaranteed to execute garbage collection immediately.

4. When does an object become eligible for GC?

When it is no longer reachable from any GC root.

java

Employee emp = new Employee();
emp = null;

Assuming no other references exist, the object is eligible for GC.

5. What are GC roots?

GC roots are starting points used by the JVM to determine which objects remain reachable.

Examples:

- References from active thread stacks.
- Static references.
- JNI references.
- References held by JVM internal structures.

Part 2: Advanced GC scenarios

6. Explain Young Generation and Old Generation.

In the traditional generational heap model:

Java heap

Young Generation

Eden

New objects

S0

Survivor

S1

Survivor

Old Generation

Long-lived objects

Simplified traditional generational heap model; collector implementations differ.

- New objects are commonly allocated in Eden.
- Objects surviving young collections may move between survivor spaces.
- Long-lived objects may be promoted to Old Generation.

7. What is Minor GC?

GC activity that collects the Young Generation in traditional generational collectors.

8. What is Full GC?

A full heap collection generally involves collecting more of the heap and may include class metadata-related activity depending on the collector and JVM.

It can cause significant application pauses.

9. What is Stop-The-World?

A period when application threads are paused so the JVM can perform certain GC operations safely.

10. What is object promotion?

Moving surviving objects from Young Generation to Old Generation.

Part 3: Real-world production scenarios

11. Production application memory increases continuously. What will you do?

Scenario: Your Spring Boot application starts with 500 MB memory and reaches 3 GB after a few hours.

Answer:

Investigate:

1. Heap usage trends.
2. GC logs.
3. Heap dump.
4. Dominator tree.
5. Retained heap.
6. Static collections.
7. Cache growth.
8. ThreadLocal references.

Useful command:

bash

jcmd <pid> GC.heap_dump /tmp/heap.hprof

Use Eclipse MAT to identify objects retaining memory.

12. Application throws OutOfMemoryError. How do you troubleshoot?

java

java.lang.OutOfMemoryError: Java heap space

Answer:

- Capture heap dump.
- Identify largest objects.
- Inspect retained references.
- Check collections and caches.
- Investigate excessive object creation.
- Verify whether the heap is undersized or leaking.
- Fix the root cause before increasing heap.

13. Why does memory not decrease after Full GC?

Possible reasons:

- Objects are still reachable.
- Static references retain objects.
- Cache entries are not removed.
- ThreadLocal values remain.
- Long-lived sessions retain objects.

Remember: memory used by live objects cannot be reclaimed by GC.

14. What happens when a static HashMap keeps growing?

java

private static final Map<String, Employee> CACHE =
    new HashMap<>();

If entries are never removed, the map retains its values.

Solution:

- Add eviction.
- Add expiration.
- Limit cache size.
- Remove unnecessary entries.

15. Can a database connection cause a memory leak?

Yes. Connections and associated resources can remain retained if they aren't closed properly.

Use:

java

try (Connection con = dataSource.getConnection()) {
    // Execute query
}

16. How can ThreadLocal cause a memory leak?

Thread pool threads are reused, and ThreadLocal values can remain attached to them.

Solution:

java

private static final ThreadLocal<String> context =
    new ThreadLocal<>();

public void process() {
    try {
        context.set("USER_CONTEXT");
        // Business logic
    } finally {
        context.remove();
    }
}

17. What happens if you load a 5 GB file into a List?

It can cause heap exhaustion.

Bad:

java

List<String> lines = Files.readAllLines(path);

Better:

java

try (Stream<String> lines = Files.lines(path)) {
    lines.forEach(this::process);
}

For production applications, use bounded batching, handle exceptions, and avoid retaining processed records.

18. Your application has frequent Full GC. What could be the reason?

- High allocation rate.
- Memory leak.
- Large object allocation.
- Undersized heap.
- Excessive cache retention.
- Inefficient application design.

Analyze GC logs and heap dumps before changing JVM settings.

19. Your application CPU reaches 90% because of GC. What do you do?

Check:

- GC frequency.
- GC duration.
- Allocation rate.
- Number of GC threads.
- Heap occupancy.
- Large object allocations.

Optimize object allocation and evaluate collector configuration.

20. What is the difference between Memory Leak and Memory Fragmentation?

Memory leak | Memory fragmentation
Unwanted objects remain reachable | Free memory is divided into smaller regions
Memory usage may grow continuously | Allocation efficiency may decrease
Caused by retained references | Related to memory allocation patterns
Fix references and lifecycle | Depends on allocator and collector

Part 4: Coding-based memory leak scenarios

21. Identify the memory leak

java

public class UserService {

    private static final List<User> users =
        new ArrayList<>();

    public void addUser(User user) {
        users.add(user);
    }
}

Answer: Static collection grows indefinitely.

Fix: Implement appropriate lifecycle management and remove entries when no longer needed.

22. Is this object eligible for GC?

java

Employee e1 = new Employee();
Employee e2 = e1;

e1 = null;

Answer: No. e2 still references the object.

23. Is this object eligible for GC?

java

Employee e1 = new Employee();
Employee e2 = e1;

e1 = null;
e2 = null;

Answer: Yes, assuming no other references exist.

24. How do you prevent resource leaks?

Use try-with-resources:

java

try (BufferedReader reader =
         new BufferedReader(new FileReader("data.txt"))) {

    String line;

    while ((line = reader.readLine()) != null) {
        System.out.println(line);
    }
}

25. Can an unbounded ExecutorService queue cause memory problems?

Yes.

If tasks arrive faster than workers process them, queued tasks can accumulate and consume heap memory.

Solution: Use bounded queues, appropriate rejection policies, and backpressure.

Part 5: Advanced JVM and GC questions

26. What are G1, ZGC, and Parallel GC?

Collector | Main characteristic
Serial GC | Simple, single-threaded collection
Parallel GC | Focuses on throughput
G1 GC | Region-based collector with pause-time goals
ZGC | Designed for very low pause times
Shenandoah | Concurrent GC designed for low pauses

27. What is G1 Garbage Collector?

G1 divides the heap into regions and prioritizes regions with more reclaimable space.

It aims to balance throughput and pause-time goals.

28. What is GC tuning?

Adjusting JVM GC-related settings to meet application requirements for:

- Throughput.
- Latency.
- Heap utilization.
- Pause duration.

29. What is allocation pressure?

When an application allocates objects rapidly, putting additional pressure on the garbage collector.

30. What is a memory leak caused by listeners?

An object can remain reachable because an event listener still references it.

Solution: Unregister listeners when they are no longer required.

Part 6: Spring Boot-specific scenarios

31. Spring singleton bean holds user-specific data. Is this safe?

Not necessarily.

java

@Service
public class UserService {

    private String currentUser;
}

Spring singleton beans are shared across requests.

Concurrent requests can overwrite this field, and user data may remain retained.

Solution: Keep request-specific state in method-local variables or properly scoped components.

32. Can Spring application caches cause memory leaks?

Yes.

Unbounded application caches can retain objects indefinitely.

Use bounded caching and expiration policies.

33. Can @Async create memory issues?

Yes.

If task submission exceeds processing capacity, queued tasks and their captured objects may consume large amounts of heap.

Use bounded executor configuration and backpressure.

34. Can Hibernate cause memory problems?

Yes.

The Hibernate persistence context can retain managed entities.

For large batch processing:

java

for (int i = 0; i < records.size(); i++) {
    entityManager.persist(records.get(i));

    if (i % 100 == 0) {
        entityManager.flush();
        entityManager.clear();
    }
}

35. Why can large API responses cause OutOfMemoryError?

Because the application may construct huge object graphs and serialize them in memory.

Solution:

- Pagination.
- Streaming responses where appropriate.
- Limit response size.
- Avoid unnecessary nested object graphs.

Part 7: Advanced production troubleshooting

36. Heap memory is normal, but container memory is high. Why?

Java processes use more than heap memory.

Examples:

- Metaspace.
- Thread stacks.
- Direct buffers.
- JIT code cache.
- Native libraries.

37. What is DirectByteBuffer?

It provides off-heap memory for NIO operations.

java

ByteBuffer buffer = ByteBuffer.allocateDirect(1024);

It is not part of the ordinary Java heap.

38. What is Metaspace?

Metaspace stores JVM class metadata in native memory.

Classloader leaks can prevent class unloading and cause Metaspace growth.

39. What happens when too many threads are created?

Thread stacks and native thread resources consume memory.

Potential result:

java

java.lang.OutOfMemoryError: unable to create native thread

40. How do you analyze GC logs?

Look for:

- GC frequency.
- Pause duration.
- Heap occupancy before and after GC.
- Allocation rate.
- Old-generation occupancy.
- Full GC events.

Java 9+ unified logging example:

bash

-Xlog:gc*:file=gc.log:time,uptime,level,tags

Part 8: Expert-level interview questions

41. What is a Dominator Tree?

A representation of object retention relationships. It helps identify objects that dominate other objects in a heap dump.

42. What is Retained Heap?

The amount of memory that would become reclaimable if a particular object were removed along with objects it exclusively retains.

43. What is WeakReference?

A reference that does not prevent its referent from being garbage collected.

java

WeakReference<Employee> ref =
    new WeakReference<>(new Employee());

44. Difference between WeakReference and SoftReference?

- WeakReference: Referent can be cleared during GC when no stronger references remain.
- SoftReference: Referent may be retained longer and cleared under memory pressure.

45. What is PhantomReference?

A reference used for post-mortem cleanup coordination after an object becomes phantom reachable. It is commonly used with ReferenceQueue.

46. Why is finalize() discouraged?

Finalization is unpredictable, can delay reclamation, and has been deprecated for removal.

Prefer try-with-resources and explicit resource cleanup.

47. What is Escape Analysis?

JIT optimization that analyzes whether an object escapes a method or thread.

It may enable optimizations such as scalar replacement.

48. What is Object Pooling?

Reusing objects rather than repeatedly creating new ones.

It can help with expensive reusable resources, but unnecessary pooling of ordinary Java objects can increase complexity and memory retention.

49. How do you reduce GC pressure in Spring Boot?

- Avoid unnecessary object creation.
- Optimize collection usage.
- Use pagination.
- Process large data in batches.
- Bound caches and queues.
- Avoid retaining request objects.
- Profile before optimizing.

50. How would you investigate a production memory leak from beginning to end?

Expected interview answer:

1. Confirm memory usage trend.
2. Identify heap versus native memory consumption.
3. Analyze GC logs.
4. Capture heap dumps safely.
5. Compare heap dumps if possible.
6. Identify dominant object types.
7. Trace GC roots and retaining references.
8. Identify the code responsible.
9. Implement the fix.
10. Load-test and monitor the application.

9. Practical commands to remember

Command | Purpose
jps -l | Find Java processes
jstat -gcutil PID 1000 | Monitor GC statistics
jcmd PID GC.heap_info | Heap information
jcmd PID GC.heap_dump file.hprof | Capture heap dump
jcmd PID Thread.print | Thread dump
jcmd PID VM.native_memory summary | Native memory information, when NMT is enabled

10. Test your interview knowledge

Let's start with a real production-level interview question.

Scenario-based question 1

Advanced

Your Spring Boot application has a 4 GB heap.

After a few hours:

- Heap usage reaches 3.8 GB.
- Full GC executes.
- Heap usage drops only to 3.5 GB.
- Application response time becomes very slow.

What would you investigate first?

A Heap dump and retained objects

Immediately increase heap to 8 GB

Restart the application

Increase the number of API threads

 Submit answer

Interview tip: Don't simply say "increase heap size." Interviewers want to know how you identify the root cause, prove it using JVM tools, fix the issue, and verify the solution under load.

---
