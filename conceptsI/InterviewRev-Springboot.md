# Spring Boot Interview Questions and Answers – Complete Guide

Here is a comprehensive collection of Spring Boot interview questions covering all major topics, from beginner to advanced level. It includes theoretical, practical, scenario-based, coding, microservices, and experienced-level questions.

Useful for Java developers preparing for fresher, 2–3 years, 3–5 years, and 5+ years interviews.

# 1. Spring Boot Basic Interview Questions

Q1. What is Spring Boot?

Spring Boot is a Java-based framework built on top of the Spring Framework. It simplifies application development by providing:

- Auto-configuration.
- Embedded servers.
- Starter dependencies.
- Production-ready features.
- Minimal XML configuration.

Q2. What are the advantages of Spring Boot?

- Reduces boilerplate configuration.
- Provides embedded Tomcat, Jetty, and Undertow.
- Simplifies dependency management.
- Supports microservices.
- Provides Actuator for monitoring.
- Makes application deployment easier.

Q3. Difference between Spring and Spring Boot?

| Spring | Spring Boot |
| --- | --- |
| Requires more configuration | Minimal configuration |
| External server often required | Embedded server available |
| Dependency management is manual | Starter dependencies |
| No default auto-configuration | Auto-configuration |
| More setup | Faster development |

Q4. What is the main annotation in Spring Boot?

`@SpringBootApplication`

It combines three annotations:

- `@Configuration`
- `@EnableAutoConfiguration`
- `@ComponentScan`

Q5. What is the Spring Boot application entry point?

java

```java
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {
        SpringApplication.run(
            MyApplication.class, args);
    }
}
```

Q6. What is auto-configuration?

Spring Boot automatically configures beans based on:

- Dependencies available in the classpath.
- Existing beans.
- Application properties.
- Configuration conditions.

Q7. What are Spring Boot starters?

Starters are predefined dependency collections.

Examples:

- `spring-boot-starter-web`
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-security`
- `spring-boot-starter-validation`
- `spring-boot-starter-test`
- `spring-boot-starter-actuator`

Q8. What is an embedded server?

An embedded server runs inside the Spring Boot application.

Examples:

- Tomcat
- Jetty
- Undertow

Q9. What is the default port of Spring Boot?

Default port is `8080`.

Change it using:

properties

```properties
server.port=9090
```

Q10. What is the difference between application.properties and application.yml?

Both configure Spring Boot applications.

Properties:

properties

```properties
server.port=8081
spring.application.name=demo
```

YAML:

yaml

```yaml
server:
  port: 8081

spring:
  application:
    name: demo
```

# 2. Spring Core and Dependency Injection

Q11. What is IoC?

IoC stands for Inversion of Control. It means Spring manages object creation and dependency management instead of developers creating everything manually.

Q12. What is Dependency Injection?

Dependency Injection is a design pattern in which required dependencies are provided by the Spring container.

Q13. What are the types of Dependency Injection?

1. Constructor injection.
2. Setter injection.
3. Field injection.

Q14. Which dependency injection is recommended?

Constructor injection because:

- Supports immutability.
- Makes dependencies mandatory.
- Improves unit testing.
- Avoids reflection-based field injection.

Example:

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

Q15. What is a Spring Bean?

A Spring Bean is an object managed by the Spring IoC container.

Q16. What is the difference between @Component, @Service, and @Repository?

| Annotation | Purpose |
| --- | --- |
| `@Component` | General Spring bean |
| `@Service` | Business logic |
| `@Repository` | Database layer |
| `@Controller` | MVC controller |
| `@RestController` | REST API controller |

Q17. What is @Autowired?

It tells Spring to inject a matching bean into a dependency.

Q18. What is @Qualifier?

It identifies which bean should be injected when multiple beans of the same type exist.

java

```java
@Autowired
@Qualifier("emailService")
private NotificationService service;
```

Q19. What is @Primary?

It specifies the default bean when multiple beans of the same type exist.

Q20. What are bean scopes in Spring?

- Singleton: One bean instance per container and bean definition.
- Prototype: New instance whenever requested from the container.
- Request: One instance per HTTP request.
- Session: One instance per HTTP session.
- Application: One instance per ServletContext.
- WebSocket: One instance per WebSocket session.

# 3. Spring Boot Annotations

Q21. What is @SpringBootApplication?

Main annotation used to enable Spring Boot configuration, auto-configuration, and component scanning.

Q22. What is @RestController?

Combination of `@Controller` and `@ResponseBody`.

It is commonly used to develop REST APIs.

Q23. What is @RequestMapping?

Maps HTTP requests to controller methods or classes.

Q24. Difference between @GetMapping and @PostMapping?

- `@GetMapping`: Retrieves resources.
- `@PostMapping`: Creates resources or performs operations.

Q25. What is @PathVariable?

Extracts values from URL paths.

java

```java
@GetMapping("/users/{id}")
public String getUser(@PathVariable Long id) {
    return "User ID: " + id;
}
```

Q26. What is @RequestParam?

Extracts query parameters.

java

```java
@GetMapping("/users")
public String getUser(@RequestParam String name) {
    return name;
}
```

Q27. Difference between @RequestBody and @ResponseBody?

- `@RequestBody`: Converts incoming request data into a Java object.
- `@ResponseBody`: Converts a Java return value into the HTTP response body.

Q28. What is @Configuration?

Marks a class as a source of Spring bean definitions.

Q29. What is @Bean?

Defines a bean manually inside a configuration class.

java

```java
@Configuration
public class AppConfig {

    @Bean
    public ObjectMapper objectMapper() {
        return new ObjectMapper();
    }
}
```

Q30. What is @Value?

Used to inject values from configuration files.

java

```java
@Value("${server.port}")
private int port;
```

# 4. REST API Interview Questions

Q31. What is REST API?

REST stands for Representational State Transfer. It is an architectural style for developing network-based services.

Q32. What are HTTP methods?

| Method | Purpose |
| --- | --- |
| GET | Retrieve data |
| POST | Create/process data |
| PUT | Replace resource |
| PATCH | Partially update resource |
| DELETE | Delete resource |

Q33. What are common HTTP status codes?

| Code | Meaning |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 409 | Conflict |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

Q34. How do you create a REST API in Spring Boot?

java

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/{id}")
    public String getUser(@PathVariable Long id) {
        return "User: " + id;
    }

    @PostMapping
    public String createUser() {
        return "User created";
    }
}
```

Q35. What is ResponseEntity?

ResponseEntity represents the complete HTTP response, including:

- Response body.
- HTTP status.
- Headers.

java

```java
return ResponseEntity
        .status(HttpStatus.CREATED)
        .body("User created");
```

Q36. What is the difference between PUT and PATCH?

- PUT generally replaces the complete resource representation.
- PATCH updates selected fields.

Q37. What is content negotiation?

It allows clients and servers to determine the response format, such as JSON or XML, using HTTP headers.

# 5. Spring Boot Exception Handling

Q38. How do you handle exceptions globally?

Using `@ControllerAdvice` and `@ExceptionHandler`.

java

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(
        ResourceNotFoundException.class)
    public ResponseEntity<String> handleException(
            ResourceNotFoundException ex) {

        return ResponseEntity
                .status(HttpStatus.NOT_FOUND)
                .body(ex.getMessage());
    }
}
```

Q39. What is @ControllerAdvice?

It provides centralized exception handling and other controller-wide functionality.

Q40. Difference between @ControllerAdvice and @RestControllerAdvice?

- `@ControllerAdvice`: Centralized controller advice.
- `@RestControllerAdvice`: Also applies response-body behavior by default.

Q41. What is a custom exception?

An exception created by developers to represent application-specific errors.

java

```java
public class UserNotFoundException
        extends RuntimeException {

    public UserNotFoundException(String message) {
        super(message);
    }
}
```

# 6. Spring Data JPA and Hibernate

Q42. What is JPA?

Java Persistence API is a specification for ORM-based persistence in Java.

Q43. What is Hibernate?

Hibernate is an ORM framework and one of the popular JPA implementations.

Q44. Difference between JPA and Hibernate?

| JPA | Hibernate |
| --- | --- |
| Specification | Implementation |
| Defines persistence APIs | Provides ORM functionality |
| Vendor-independent API | Hibernate-specific features |

Q45. What is Spring Data JPA?

It simplifies database operations using repository interfaces.

Q46. What is JpaRepository?

It provides built-in methods such as:

- `save()`
- `findById()`
- `findAll()`
- `deleteById()`
- `existsById()`

Q47. Difference between CrudRepository and JpaRepository?

`CrudRepository` provides basic CRUD operations, while `JpaRepository` extends repository functionality with JPA-specific operations, including flushing and batch-related capabilities.

Q48. What is @Entity?

Marks a Java class as a database entity.

Q49. What is @Id?

Defines the primary key.

Q50. What is @GeneratedValue?

Defines how primary key values are generated.

java

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

Q51. What are entity relationships?

- One-to-One.
- One-to-Many.
- Many-to-One.
- Many-to-Many.

Q52. What is lazy loading?

Related entities are loaded when accessed rather than immediately.

Q53. What is eager loading?

Related entities are fetched immediately according to the fetch strategy.

Q54. What is the N+1 problem?

It occurs when one query retrieves parent records and additional queries are executed for each parent's related records.

Solutions:

- JOIN FETCH.
- Entity graphs.
- DTO projections.
- Appropriate batch fetching.

Q55. What is @Query?

Used to write custom JPQL or native SQL queries.

java

```java
@Query("SELECT u FROM User u WHERE u.email = :email")
User findByEmail(@Param("email") String email);
```

Q56. What is the difference between save() and saveAndFlush()?

- `save()`: Persists or merges an entity; SQL execution may be delayed.
- `saveAndFlush()`: Saves and synchronizes pending changes with the database immediately.

Q57. What is @Transactional?

Manages database transactions.

Important properties:

- Atomicity.
- Consistency.
- Isolation.
- Durability.

Q58. What is transaction propagation?

It defines how transactions behave when transactional methods call other transactional methods.

Common types:

- REQUIRED.
- REQUIRES\_NEW.
- SUPPORTS.
- NOT\_SUPPORTED.
- MANDATORY.
- NEVER.
- NESTED.

# 7. Spring Boot Validation

Q59. How do you validate request data?

Using Bean Validation annotations and `@Valid`.

java

```java
public class UserRequest {

    @NotBlank
    private String name;

    @Email
    private String email;

    @Min(18)
    private int age;
}
```

Controller:

java

```java
@PostMapping("/users")
public String createUser(
        @Valid @RequestBody UserRequest request) {

    return "User created";
}
```

Q60. Difference between @NotNull, @NotEmpty, and @NotBlank?

| Annotation | Meaning |
| --- | --- |
| @NotNull | Value cannot be null |
| @NotEmpty | Cannot be null or empty |
| @NotBlank | Cannot be null, empty, or whitespace-only |

Q61. What is @Validated?

It supports validation at Spring-managed method and class boundaries, including validation groups.

# 8. Spring Security and JWT

Q62. What is Spring Security?

A framework that provides authentication, authorization, and protection for Spring applications.

Q63. Difference between authentication and authorization?

- Authentication: Who are you?
- Authorization: What are you allowed to access?

Q64. What is JWT?

JWT stands for JSON Web Token. It is a compact token format commonly used for stateless authentication.

Q65. What are the three parts of JWT?

1. Header.
2. Payload.
3. Signature.

Q66. How does JWT authentication work?

1. User submits login credentials.
2. Server validates credentials.
3. Server creates a signed token.
4. Client stores the token securely.
5. Client sends the token in subsequent requests.
6. Server validates the token.

Q67. What is SecurityFilterChain?

It defines the HTTP security configuration and filter chain in modern Spring Security.

Q68. What is BCryptPasswordEncoder?

It hashes passwords using the BCrypt algorithm.

Q69. What is CSRF?

Cross-Site Request Forgery is an attack in which an authenticated user's browser is tricked into making an unwanted request.

Q70. What is CORS?

Cross-Origin Resource Sharing controls which external origins can access resources.

# 9. Spring Boot Microservices

Q71. What are microservices?

Microservices are an architectural style where an application is divided into independently deployable services.

Q72. What are the advantages of microservices?

- Independent deployment.
- Independent scaling.
- Technology flexibility.
- Better service isolation.
- Easier ownership of individual business domains.

Q73. What is API Gateway?

An API Gateway provides a single entry point for clients to access multiple backend services.

Q74. What is service discovery?

It allows services to dynamically discover other service instances.

Examples:

- Eureka.
- Consul.
- Kubernetes service discovery.

Q75. What is Eureka Server?

A service registry used in Spring Cloud Netflix applications.

Q76. What is OpenFeign?

A declarative HTTP client that simplifies communication between microservices.

java

```java
@FeignClient(name = "payment-service")
public interface PaymentClient {

    @GetMapping("/payments/{id}")
    String getPayment(@PathVariable Long id);
}
```

Q77. What is a Circuit Breaker?

It prevents repeated calls to a failing service and helps avoid cascading failures.

Resilience4j is a popular implementation.

Q78. What are Circuit Breaker states?

- CLOSED.
- OPEN.
- HALF\_OPEN.

Q79. What is distributed tracing?

It tracks requests as they travel through multiple microservices.

Examples:

- Micrometer Tracing.
- Zipkin.
- OpenTelemetry.

Q80. What is centralized configuration?

It manages application configurations from a common configuration source.

Spring Cloud Config is one solution.

Q81. What is load balancing?

It distributes incoming requests across multiple service instances.

Q82. What is the difference between synchronous and asynchronous communication?

- Synchronous: Caller waits for the response.
- Asynchronous: Caller can continue without waiting for immediate processing.

Q83. What is Kafka?

Apache Kafka is a distributed event-streaming platform used for messaging and event-driven architectures.

Q84. What is the Saga pattern?

A distributed transaction management pattern in which a business operation consists of multiple local transactions with compensating actions.

# 10. Spring Boot Actuator and Monitoring

Q85. What is Spring Boot Actuator?

It provides production-ready monitoring and management endpoints.

Q86. What are important Actuator endpoints?

| Endpoint | Purpose |
| --- | --- |
| `/actuator/health` | Health information |
| `/actuator/info` | Application information |
| `/actuator/metrics` | Application metrics |
| `/actuator/env` | Environment properties |
| `/actuator/beans` | Spring beans |
| `/actuator/mappings` | Request mappings |

Q87. How do you enable Actuator?

Add dependency:

xml

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Configure exposure:

properties

```properties
management.endpoints.web.exposure.include=health,info,metrics
```

Q88. What is the difference between liveness and readiness?

- Liveness: Indicates whether the application should be restarted.
- Readiness: Indicates whether the application is ready to receive traffic.

# 11. Spring Boot Profiles and Configuration

Q89. What are Spring Profiles?

Profiles allow different configurations for different environments.

Examples:

- Dev.
- QA.
- UAT.
- Production.

Q90. How do you activate a profile?

properties

```properties
spring.profiles.active=dev
```

Q91. What is @Profile?

It conditionally registers beans based on the active profile.

java

```java
@Bean
@Profile("dev")
public DataSource devDataSource() {
    return createDevDataSource();
}
```

Q92. What is @ConfigurationProperties?

It binds external configuration values to Java objects.

java

```java
@ConfigurationProperties(prefix = "app")
public class AppProperties {

    private String name;
    private String version;

    // Getters and setters
}
```

# 12. Spring Boot Testing

Q93. What is unit testing?

Testing an individual class or method independently.

Q94. What is Mockito?

A Java mocking framework used to create mock objects for testing.

Q95. What is @MockBean?

In Spring Boot versions that support it, it replaces a bean in the application context with a Mockito mock. In newer Spring Framework-based testing setups, `@MockitoBean` is the replacement to know.

Q96. What is @SpringBootTest?

Loads the Spring application context for integration testing.

Q97. Difference between @Mock and @InjectMocks?

- `@Mock`: Creates a mock dependency.
- `@InjectMocks`: Creates the class under test and injects its mocks.

Q98. What is @WebMvcTest?

Loads a limited Spring MVC test context, typically for testing controllers.

Q99. What is TestRestTemplate?

A test-oriented HTTP client used for integration testing Spring Boot applications.

# 13. Advanced Spring Boot Interview Questions

Q100. What is the Spring Bean lifecycle?

1. Bean instantiation.
2. Dependency injection.
3. Aware callbacks.
4. Bean post-processing before initialization.
5. Initialization callbacks.
6. Bean post-processing after initialization.
7. Bean destruction.

Q101. What is ApplicationContext?

It is the central Spring container responsible for managing beans and providing additional enterprise features.

Q102. Difference between BeanFactory and ApplicationContext?

ApplicationContext extends BeanFactory and provides additional functionality such as events, internationalization, and integration with Spring infrastructure.

Q103. What is AOP?

Aspect-Oriented Programming separates cross-cutting concerns such as logging, security, and transaction management.

Q104. What are advice types in Spring AOP?

- Before.
- After.
- After Returning.
- After Throwing.
- Around.

Q105. What is a Spring proxy?

A proxy is an object that intercepts method calls to apply additional behavior, such as transactions or security.

Q106. Why does @Transactional sometimes not work?

Common reasons:

- Self-invocation bypasses the Spring proxy.
- Method is not called through the proxy.
- Incorrect transaction manager.
- Checked exceptions do not trigger rollback by default.
- Method visibility or proxy configuration limitations.

Q107. What is conditional bean creation?

Spring Boot uses conditional annotations to create beans only when specific conditions are satisfied.

Examples:

- `@ConditionalOnClass`
- `@ConditionalOnMissingBean`
- `@ConditionalOnProperty`
- `@ConditionalOnBean`

Q108. What is CommandLineRunner?

An interface used to execute code after the Spring application context has started.

Q109. What is ApplicationRunner?

Similar to CommandLineRunner, but provides parsed application arguments through `ApplicationArguments`.

Q110. What is the difference between CommandLineRunner and ApplicationRunner?

- CommandLineRunner receives a `String[]`.
- ApplicationRunner receives an `ApplicationArguments` object.

# 14. Scenario-Based Spring Boot Interview Questions

These are especially important for experienced developers.

Q111. Your API is taking 10 seconds to respond. How will you troubleshoot it?

Expected answer:

- Check application logs.
- Analyze database query performance.
- Check SQL execution time.
- Identify external API delays.
- Check thread pool utilization.
- Review JVM memory and CPU.
- Use distributed tracing.
- Add caching where appropriate.

Q112. How do you handle multiple requests updating the same database record?

Use:

- Optimistic locking with `@Version`.
- Pessimistic locking.
- Database transaction isolation.
- Appropriate retry mechanisms.

Q113. How do you prevent duplicate API requests?

Use idempotency keys, unique database constraints, and appropriate transaction handling.

Q114. What happens if one microservice goes down?

Use:

- Circuit breaker.
- Timeout.
- Retry with backoff.
- Fallback where appropriate.
- Monitoring and alerting.

Q115. How do you secure REST APIs?

- Spring Security.
- JWT or OAuth 2.0.
- Role-based authorization.
- HTTPS.
- Input validation.
- Rate limiting.
- Secure password hashing.

Q116. How do you improve Spring Boot application performance?

- Optimize database queries.
- Use connection pooling.
- Implement caching.
- Avoid unnecessary object creation.
- Use pagination.
- Tune JVM and thread pools.
- Use asynchronous processing where appropriate.

Q117. How do you handle large amounts of database data?

Use:

- Pagination.
- Batch processing.
- Streaming where suitable.
- Database indexing.
- Projections.
- Query optimization.

Q118. How do you handle failures when saving data to two different microservices?

Use Saga patterns, transactional outbox, retries, and compensating transactions depending on the business requirements.

# 15. Spring Boot Coding Interview Questions

Practice these coding questions:

| No. | Coding question | Difficulty |
| --- | --- | --- |
| 1 | Create CRUD REST APIs | Easy |
| 2 | Create User Registration API | Easy |
| 3 | Implement global exception handling | Easy |
| 4 | Implement pagination and sorting | Medium |
| 5 | Implement custom JPA query | Medium |
| 6 | Implement JWT authentication | Medium |
| 7 | Implement role-based authorization | Medium |
| 8 | Implement file upload and download | Medium |
| 9 | Implement entity relationships | Medium |
| 10 | Implement caching using Redis | Medium |
| 11 | Implement Feign Client | Medium |
| 12 | Implement Circuit Breaker | Advanced |
| 13 | Implement Kafka producer and consumer | Advanced |
| 14 | Implement distributed tracing | Advanced |
| 15 | Implement Saga pattern | Advanced |

# 16. Most Important Spring Boot Differences

These comparisons are frequently asked in interviews.

| Topic 1 | Topic 2 |
| --- | --- |
| @Component | @Bean |
| @Controller | @RestController |
| @Autowired | @Qualifier |
| @Primary | @Qualifier |
| @RequestParam | @PathVariable |
| @RequestBody | @ResponseBody |
| @ControllerAdvice | @RestControllerAdvice |
| save() | saveAndFlush() |
| get() | load() in JPA-related contexts |
| LAZY | EAGER |
| CrudRepository | JpaRepository |
| PUT | PATCH |
| Authentication | Authorization |
| Spring MVC | Spring WebFlux |
| @Mock | @InjectMocks |
| @SpringBootTest | @WebMvcTest |

# 17. Interview Preparation Roadmap

## 30-day Spring Boot preparation plan

Your preparation progress

# 0/16

Week 1 – Core fundamentals

[ ]Spring Framework and Spring Boot basics

[ ]IoC, DI, Bean lifecycle and scopes

[ ]Spring annotations

[ ]REST API and HTTP methods

Week 2 – Database and security

[ ]Spring Data JPA and Hibernate

[ ]SQL joins and relationships

[ ]Exception handling and validation

[ ]Spring Security and JWT

Week 3 – Advanced concepts

[ ]Microservices architecture

[ ]Feign Client and API Gateway

[ ]Kafka and Circuit Breaker

[ ]Actuator, profiles and caching

Week 4 – Practical preparation

[ ]Build one complete CRUD project

[ ]Write unit and integration tests

[ ]Practice scenario-based questions

[ ]Attend mock interviews and revise differences

# 18. Interview Questions by Experience Level

| Experience | Important topics |
| --- | --- |
| Fresher | Java, Spring Boot basics, REST API, CRUD, SQL |
| 1–2 years | JPA, Hibernate, annotations, exception handling, validation |
| 2–3 years | JWT, Security, transactions, microservices, testing |
| 3–5 years | Kafka, Redis, performance, design patterns, microservices |
| 5+ years | System design, distributed transactions, scalability, architecture |

## Test your Spring Boot knowledge

5-question practice test

Beginner–Intermediate

1. Which annotation enables Spring Boot auto-configuration?

@EnableWebMvc

@EnableAutoConfiguration

@Component

@Bean

2. Which injection is generally recommended?

Field injection

Setter injection

Constructor injection

Static injection

3. Which annotation is used for global REST exception handling?

@RestControllerAdvice

@Autowired

@Entity

@Configuration

4. Which JPA annotation supports optimistic locking?

@Id

@Version

@Transient

@JoinColumn

5. What are the states of a circuit breaker?

START, STOP, WAIT

OPEN, CLOSED, HALF\_OPEN

ON, OFF, PAUSE

READY, RUNNING, STOPPED

 Submit answers

My recommendation: Don't just memorize definitions. Prepare one real Spring Boot project with Controller, Service, Repository, DTO, Entity, Validation, Exception Handling, JWT Security, JPA, and MySQL. Be ready to explain the complete request-to-database flow.

I can also prepare a Spring Boot 300+ interview questions and answers set, including detailed answers, real-time project scenarios, and coding questions for 3–5 years of experience.
