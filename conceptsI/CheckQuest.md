Log in

Advanced Spring Boot Interview Questions – Internal Working & Implementation
These are advanced Spring Boot interview questions commonly asked for senior Java developers, lead engineers, and backend architects.

I'll explain each topic in three parts:

Internal working – what happens behind the scenes.

Implementation – how to implement it in a real application.

Interview perspective – important points to explain to an interviewer.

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
SpringApplication.run()

Creates the SpringApplication instance and starts the application lifecycle.

Prepare Environment

Loads application.properties/application.yml, environment variables, system properties and command-line arguments.

Create ApplicationContext

Creates the appropriate context, such as AnnotationConfigServletWebServerApplicationContext for a servlet application.

Load Bean Definitions

Scans components and registers bean definitions from configuration classes and auto-configurations.

Refresh ApplicationContext

Processes bean factories, applies BeanFactoryPostProcessors, registers BeanPostProcessors and creates non-lazy singleton beans.

Auto-Configuration

Configures beans based on classpath dependencies, properties and existing beans.

Start Embedded Server

Starts embedded Tomcat, Jetty or Undertow, depending on the application configuration.

Application Ready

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

@Component

@Service

@Repository

@Controller

@RestController

3. @EnableAutoConfiguration

Enables Spring Boot's automatic configuration mechanism.

For example, if Spring Boot detects:

Spring MVC on the classpath.

An embedded servlet container.

No existing custom MVC configuration that disables the relevant defaults.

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

Annotation

Purpose

@ConditionalOnClass

Class exists in classpath

@ConditionalOnMissingBean

Bean does not already exist

@ConditionalOnBean

Another bean exists

@ConditionalOnProperty

Property matches expected value

@ConditionalOnResource

Resource exists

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

BeanFactory

ApplicationContext

BeanDefinition

BeanPostProcessor

DependencyDescriptor

AutowireCapableBeanFactory

Bean creation lifecycle
How Spring creates and injects beans
Bean scanning: Spring discovers PaymentService and PaymentRepository.

BeanDefinition registration: Stores metadata about bean classes, scopes and dependencies.

Bean instantiation: Creates the required objects.

Dependency resolution: Identifies constructor parameters and finds matching beans.

Dependency injection: Injects resolved dependencies into the constructor.

Bean initialization: Executes aware callbacks, before-initialization processors, initialization callbacks and after-initialization processors.

Bean ready: The initialized bean becomes available for use.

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

Inspects bean fields, constructors and methods.

Identifies injection points.

Resolves dependencies from the BeanFactory.

Injects matching bean instances using reflection where applicable.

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

A depends on B.

B depends on A.

For certain singleton beans using setter or field injection, Spring can resolve circular dependencies using early singleton references and its three-level singleton cache.

The caches are:

singletonObjects

earlySingletonObjects

singletonFactories

However, constructor-based circular dependencies cannot be resolved this way and generally result in BeanCurrentlyInCreationException.

Interview takeaway: Prefer constructor injection because it makes dependencies explicit, supports immutability and exposes circular dependencies early.

3. How would you implement a custom Spring Boot Starter?
Suppose multiple microservices need the same functionality:

Common logging.

Common exception handling.

Redis configuration.

Authentication utilities.

Custom auditing.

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

First request: Redis cache miss.

Spring executes the method.

Database returns customer.

Result is stored in Redis.

Subsequent requests: cached result is returned without executing the method.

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
Annotation

Purpose

@EnableCaching

Enables Spring Cache

@Cacheable

Reads cache or executes method

@CachePut

Always executes and updates cache

@CacheEvict

Removes cached data

@Caching

Combines multiple cache operations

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

Exception handling around cache access.

A fallback cache implementation.

A circuit breaker.

Graceful degradation to database reads.

Q: What is cache stampede?

When a popular cache entry expires, multiple requests may simultaneously query the database to rebuild it.

Solutions:

Distributed locking.

Cache warming.

TTL randomization.

Request coalescing.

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

spring-cloud-starter-config

spring-boot-starter-actuator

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

Mounted ConfigMap files can be updated eventually.

Environment variables sourced from ConfigMaps do not update in an already running process.

Spring Boot does not automatically rebind all properties just because a mounted file changes.

You need a refresh mechanism or a file watcher/configuration reload implementation.

Which approach would you choose?
Requirement

Recommended approach

Centralized configuration

Spring Cloud Config

Dynamic bean refresh

@RefreshScope

Kubernetes-native configuration

ConfigMaps

Configuration event broadcasting

Spring Cloud Bus

Immediate application-specific updates

Custom configuration management

Important: Not all configuration changes can be applied without restarting. For example, changing server ports, database connection pool architecture or certain infrastructure-level beans may require recreation or restart.

Also, protect actuator refresh endpoints with authentication and network restrictions.

6. How would you implement graceful shutdown so that in-flight requests complete before the application stops?
Imagine your application is processing 100 requests when Kubernetes sends a termination signal.

If the application stops immediately, requests may fail.

Graceful shutdown ensures that:

The application stops accepting new requests.

Existing requests are allowed to complete.

The application waits for a configured period.

Remaining resources are closed.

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

The embedded web server begins graceful shutdown.

The server stops accepting new requests.

Existing requests are allowed to finish.

Spring's lifecycle processor waits for shutdown phases to complete, subject to the configured timeout.

The ApplicationContext closes.

Beans receive their destruction callbacks.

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

Readiness probes.

Load balancer deregistration.

Pod termination handling.

Long-running asynchronous tasks.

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

Question

Key concept to explain

How does Spring create proxy objects?

JDK dynamic proxies and CGLIB

How does @Transactional work internally?

AOP proxies and transaction interceptors

Why does @Transactional fail during self-invocation?

Proxy bypass

How does Spring resolve bean ambiguity?

@Primary, @Qualifier

What is the difference between BeanFactory and ApplicationContext?

Dependency injection and application infrastructure

How does Spring handle multiple application profiles?

Environment and PropertySources

How do you prevent duplicate Kafka message processing?

Idempotency and deduplication

How do you handle distributed transactions?

Saga pattern and outbox pattern

How does Spring Boot auto-configuration get selected?

Conditional annotations and imports

How do you troubleshoot slow application startup?

Startup metrics, lazy initialization and bean analysis

Recommended interview preparation order
Senior Spring Boot preparation roadmap
Spring Core Internals

IoC, DI, BeanFactory, ApplicationContext, bean lifecycle, circular dependencies.

Spring Boot Internals

Auto-configuration, conditional beans, starters, application startup.

Spring AOP and Transactions

Proxies, propagation, isolation, rollback, transaction management.

Performance and Scalability

Redis caching, connection pooling, async processing, thread pools.

Cloud-Native Spring Boot

Dynamic configuration, service discovery, health checks, graceful shutdown.

Microservices Architecture

Kafka, resilience, distributed transactions, idempotency and observability.

My recommendation: For a senior Java/Spring Boot interview, don't just memorize annotations. Be prepared to explain what happens internally, which Spring classes are responsible, what can fail in production, and how you would troubleshoot it.

I can also prepare a set of 50 advanced Spring Boot interview questions with detailed answers, internal diagrams, real-world scenarios, and Java code examples, targeted at 5–10 years of experience.



50 Advanced Spring Boot Interview Questions & Answers
Senior Java Developer – 5 to 10 Years
This preparation set focuses on questions asked for Senior Java Developers, Spring Boot Developers, Technical Leads and Microservices Architects.

The answers cover internal implementation, Java code, architecture, production scenarios and common interviewer follow-ups.

Section 1: Spring Core and Internal Architecture
1. What is the difference between BeanFactory and ApplicationContext?
BeanFactory

Basic IoC container.

Supports dependency injection and bean lifecycle.

Typically creates beans lazily.

ApplicationContext

Extends BeanFactory.

Supports event publishing, internationalization and resource loading.

Provides additional enterprise application features.

By default, eagerly creates non-lazy singleton beans during context refresh.

java
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

MyService service = context.getBean(MyService.class);
Interview follow-up: Which one does Spring Boot use?

Answer: Spring Boot applications typically use an ApplicationContext implementation appropriate to the application type.

2. Explain the complete Spring Bean lifecycle.
The major lifecycle stages are:

Bean definition registration.

Bean instantiation.

Dependency injection.

Aware callbacks.

BeanPostProcessor before initialization.

Initialization callbacks.

BeanPostProcessor after initialization.

Bean becomes available for use.

Destruction callbacks when the context closes.

Example:

java
@Component
public class MyService implements InitializingBean,
                                  DisposableBean {

    @PostConstruct
    public void init() {
        System.out.println("Initializing");
    }

    @Override
    public void afterPropertiesSet() {
        System.out.println("After properties set");
    }

    @PreDestroy
    public void cleanup() {
        System.out.println("Cleanup");
    }

    @Override
    public void destroy() {
        System.out.println("Destroying");
    }
}
3. What is the difference between @Component, @Service, @Repository and @Controller?
Annotation

Purpose

@Component

Generic Spring-managed bean

@Service

Business logic

@Repository

Persistence layer and exception translation

@Controller

MVC controller

@RestController

REST controller

All are component stereotypes, but they communicate architectural intent and some provide additional behavior.

4. How does @Autowired work internally?
Spring uses AutowiredAnnotationBeanPostProcessor.

It:

Inspects constructors, fields and methods.

Identifies injection points.

Resolves matching beans.

Injects dependencies.

Spring resolves dependencies using bean metadata and type/qualifier information.

5. What is the difference between singleton and prototype scope?
Singleton: One bean instance per Spring IoC container.

Prototype: A new instance is created each time the container is asked for that bean.

java
@Component
@Scope("prototype")
public class MyPrototypeBean {
}
Important: Spring does not manage the complete destruction lifecycle of prototype instances after handing them to clients.

6. How does Spring resolve circular dependencies?
Example:

java
@Service
class A {
    @Autowired
    B b;
}

@Service
class B {
    @Autowired
    A a;
}
For eligible singleton beans, Spring can use three-level singleton caching:

singletonObjects

earlySingletonObjects

singletonFactories

Constructor-based circular dependencies cannot be resolved this way.

Best solution: redesign the dependency relationship.

7. What is the difference between @Primary and @Qualifier?
@Primary establishes a preferred candidate.

@Qualifier explicitly narrows the candidate selection.

java
@Service
@Primary
class PaymentServiceA implements PaymentService {
}
java
@Autowired
public OrderService(
    @Qualifier("paymentServiceB")
    PaymentService service) {
}
8. How does @Lazy work?
It delays bean initialization until the bean is first requested.

java
@Lazy
@Component
public class HeavyService {
}
It is useful for expensive initialization, but it doesn't automatically solve architectural dependency problems.

9. What is the difference between @Bean and @Component?
@Component is typically used on classes discovered through component scanning.

@Bean is used on methods inside configuration classes to explicitly register objects.

java
@Configuration
public class AppConfig {

    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper();
    }
}
10. How does Spring create proxy objects?
Spring AOP commonly uses:

JDK dynamic proxies for interface-based proxying.

CGLIB subclass-based proxies when class-based proxying is needed.

Proxies intercept method calls to apply cross-cutting behavior such as transactions, caching and security.

Section 2: Spring Boot Internals
11. What happens internally when Spring Boot starts?
Main entry point:

java
SpringApplication.run(Application.class, args);
Major operations:

Create SpringApplication.

Prepare environment.

Create ApplicationContext.

Load bean definitions.

Refresh ApplicationContext.

Process auto-configuration.

Instantiate required singleton beans.

Start embedded web server.

Publish application-ready events.

Execute ApplicationRunner and CommandLineRunner.

12. How does Spring Boot auto-configuration work?
Spring Boot uses conditional configuration classes.

Example:

java
@AutoConfiguration
@ConditionalOnClass(RedisTemplate.class)
public class CustomRedisAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public CustomRedisService redisService() {
        return new CustomRedisService();
    }
}
The configuration is activated when its conditions match.

13. What is the difference between @Configuration and @Component?
@Component registers a class as a bean.

@Configuration marks a class as a source of bean definitions.

With the default full configuration mode, Spring enhances configuration classes to intercept calls between @Bean methods and preserve container-managed singleton behavior.

14. How do you implement a custom Spring Boot starter?
Typical steps:

Create starter Maven module.

Implement auto-configuration.

Add @ConditionalOnClass.

Add @ConditionalOnMissingBean.

Implement configuration properties.

Register the auto-configuration in AutoConfiguration.imports.

Publish the dependency.

Example:

java
@AutoConfiguration
@EnableConfigurationProperties(MyProperties.class)
public class MyAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    public MyService myService(MyProperties properties) {
        return new MyService(properties);
    }
}
15. What is the difference between CommandLineRunner and ApplicationRunner?
Both execute after the application context has been refreshed and the application is ready to run.

java
@Component
public class StartupRunner implements CommandLineRunner {

    @Override
    public void run(String... args) {
        System.out.println("Application started");
    }
}
ApplicationRunner provides parsed arguments through ApplicationArguments.

16. What are Spring Boot profiles?
Profiles allow environment-specific configuration.

yaml
spring:
  profiles:
    active: dev
Files:

text
application-dev.yml
application-qa.yml
application-prod.yml
Use:

java
@Profile("prod")
@Bean
public PaymentClient productionClient() {
    return new PaymentClient();
}
17. What is the difference between @Value and @ConfigurationProperties?
@Value injects individual property values.

@ConfigurationProperties binds a group of properties into a structured object.

java
@ConfigurationProperties(prefix = "payment")
public class PaymentProperties {
    private int timeout;
    private int retryCount;

    // Getters and setters
}
For larger configurations, prefer @ConfigurationProperties.

18. How do you troubleshoot Spring Boot startup failures?
My approach:

Check the root cause in the exception stack trace.

Check missing dependencies.

Check bean creation errors.

Check circular dependencies.

Check configuration and profiles.

Check database connectivity.

Enable auto-configuration diagnostics.

Run:

bash
java -jar application.jar --debug
This provides the auto-configuration condition evaluation report.

19. What are ApplicationContext events?
Spring publishes lifecycle events such as:

ContextRefreshedEvent

ContextStartedEvent

ContextStoppedEvent

ContextClosedEvent

ApplicationReadyEvent

ApplicationFailedEvent

Example:

java
@Component
public class ApplicationListenerExample {

    @EventListener
    public void onReady(ApplicationReadyEvent event) {
        System.out.println("Application is ready");
    }
}
20. How do you implement dynamic configuration without restarting?
Use Spring Cloud Config and Spring Cloud Context.

java
@Component
@RefreshScope
@ConfigurationProperties(prefix = "payment")
public class PaymentProperties {

    private int retryCount;

    // Getter and setter
}
Trigger:

http
POST /actuator/refresh
For multiple services, Spring Cloud Bus can broadcast refresh events.

Section 3: Spring Transactions and AOP
21. How does @Transactional work internally?
Spring uses AOP proxies.

Execution flow:

Client calls service
Spring transaction proxy
TransactionInterceptor
Begin transaction
Execute business method
Commit
Rollback
Example:

java
@Transactional
public void transferMoney() {
    debitAccount();
    creditAccount();
}
22. Why does @Transactional not work during self-invocation?
Example:

java
@Service
public class OrderService {

    public void process() {
        saveOrder();
    }

    @Transactional
    public void saveOrder() {
        // Database operation
    }
}
The call to saveOrder() happens inside the same object and bypasses the Spring proxy.

Solutions:

Move transactional logic into another Spring bean.

Invoke through a properly
