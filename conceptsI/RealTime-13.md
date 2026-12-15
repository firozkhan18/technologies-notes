An API Gateway is the single entry point through which clients access multiple microservices.

Instead of allowing frontend applications to call every microservice directly, they call the API Gateway, which routes requests to the appropriate service.

Let's understand with a real-world e-commerce example using Spring Boot.

1. Without API Gateway

Suppose your application has five microservices:

- Product Service
- Order Service
- Payment Service
- Inventory Service
- User Service

The frontend must know the URL of every service.

Frontend Application

Product Service

Order Service

Payment Service

Inventory Service

User Service

Problems:

1. Frontend must manage multiple service URLs.
2. Authentication logic may be duplicated.
3. Rate limiting must be implemented across services.
4. CORS configuration becomes more complicated.
5. Changing service URLs can require frontend changes.
6. Monitoring and traffic management become harder.

2. With API Gateway

Now introduce an API Gateway.

The frontend communicates with only one URL.

Frontend Application

One API endpoint

API Gateway

Authentication • Routing • Rate limiting • Logging

Product Service

Order Service

Payment Service

Inventory Service

User Service

For example:

text

Frontend
   |
   v
API Gateway
   |
   |---- /products/**  ---> Product Service
   |
   |---- /orders/**    ---> Order Service
   |
   |---- /payments/**  ---> Payment Service
   |
   |---- /inventory/** ---> Inventory Service
   |
   |---- /users/**     ---> User Service

Now the frontend doesn't need to know the internal service URLs.

3. Why do we need API Gateway?

There are seven important responsibilities.

1. Request routing

Gateway identifies which microservice should receive the request.

Example:

http

GET /products/101

Gateway routes it to:

text

Product Service

2. Authentication and authorization

Gateway can validate JWT tokens before forwarding requests.

Example:

text

Client sends JWT
       |
       v
API Gateway
       |
       v
Validate token
       |
       |---- Invalid ---> HTTP 401
       |
       |---- Valid ----> Forward request

Important: Individual services must still enforce their own authorization rules. Gateway authentication alone should not be the only security boundary.

3. Rate limiting

Suppose a client sends 10,000 requests per second.

Gateway can limit excessive traffic.

Example:

text

Maximum 100 requests per minute
per client/API key

Redis can maintain distributed rate-limit counters.

4. Load balancing

Suppose Product Service has three instances.

text

API Gateway
     |
     |---- Product Instance 1
     |---- Product Instance 2
     |---- Product Instance 3

Requests can be distributed across healthy instances.

5. Logging and monitoring

Gateway can record:

- Request URL.
- HTTP status.
- Response time.
- Client information.
- Correlation ID.

This helps debug distributed applications.

6. CORS handling

Gateway can centralize cross-origin request configuration for frontend applications.

7. Response aggregation

Suppose a product details page needs:

- Product information.
- Inventory information.
- Review information.

Instead of frontend making three calls, the Gateway can expose an aggregated endpoint.

However, complex business aggregation is often better implemented in a dedicated Backend-for-Frontend (BFF) or application service rather than placing too much business logic in the Gateway.

4. Complete Spring Boot API Gateway example

Let's implement this using Spring Cloud Gateway.

Step 1: Create API Gateway project

Project structure:

text

api-gateway/
 ├── src/main/java/com/demo/gateway/
 │    └── ApiGatewayApplication.java
 ├── src/main/resources/
 │    └── application.yml
 └── pom.xml

Step 2: pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>api-gateway</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.5</version>
    </parent>

    <properties>
        <java.version>17</java.version>
        <spring-cloud.version>2024.0.1</spring-cloud.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.cloud</groupId>
                <artifactId>spring-cloud-dependencies</artifactId>
                <version>${spring-cloud.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-starter-gateway</artifactId>
        </dependency>

        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>

</project>


This example uses the reactive Spring Cloud Gateway starter.

Step 3: Main application

ApiGatewayApplication.java

java

package com.demo.gateway;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ApiGatewayApplication {

    public static void main(String[] args) {

        SpringApplication.run(
            ApiGatewayApplication.class,
            args
        );
    }
}

Step 4: Configure routes

application.yml

yaml

server:
  port: 8080

spring:
  application:
    name: api-gateway

  cloud:
    gateway:
      routes:

        - id: product-service
          uri: http://localhost:8081
          predicates:
            - Path=/products/**

        - id: order-service
          uri: http://localhost:8083
          predicates:
            - Path=/orders/**

        - id: inventory-service
          uri: http://localhost:8082
          predicates:
            - Path=/inventory/**

        - id: user-service
          uri: http://localhost:8084
          predicates:
            - Path=/users/**

management:
  endpoints:
    web:
      exposure:
        include: health,metrics,gateway

Step 5: Run API Gateway

bash

mvn spring-boot:run

Now the Gateway runs on port 8080.

Instead of calling Product Service directly:

http

GET http://localhost:8081/products/101

Call:

http

GET http://localhost:8080/products/101

Gateway automatically forwards the request to Product Service.

One entry point5. API Gateway vs Load Balancer

These two are often confused in interviews.

API Gateway | Load Balancer
Routes requests to services | Distributes requests across instances
Can authenticate requests | Primarily handles traffic distribution
Can apply rate limits | May support connection/request limits
Can transform requests | Usually focuses on distribution
Can aggregate responses | Generally does not aggregate business responses

They can work together.

6. API Gateway vs Service Discovery

API Gateway | Service Discovery
Entry point for clients | Finds available service instances
Routes external requests | Provides service locations
Handles cross-cutting concerns | Helps services locate each other
Example: Spring Cloud Gateway | Example: Eureka

For example, Gateway can use Eureka to discover Product Service dynamically rather than hardcoding localhost:8081.

7. When should you NOT use an API Gateway?

An API Gateway is not mandatory for every application.

For example:

- A small monolithic application may not need one.
- Internal service-to-service communication may use service discovery directly.
- A Gateway should not contain complex business logic.
- It should not become a single point of failure; deploy multiple Gateway instances and monitor them.

8. Interview-ready answer

If the interviewer asks, "Why do we need an API Gateway in microservices?", answer:

"An API Gateway provides a single entry point for clients to access multiple microservices.

Without it, clients need to know individual service URLs, and cross-cutting concerns such as authentication, rate limiting, logging and routing may be duplicated.

Using Spring Cloud Gateway, we can route requests to appropriate services, validate tokens, apply rate limits, manage CORS and centralize monitoring.

It also hides internal service URLs from external clients.

I would deploy multiple Gateway instances behind a load balancer to avoid a single point of failure.

The Gateway handles cross-cutting concerns, while business logic remains inside individual microservices."

9. Test your understanding

API Gateway interview quiz

1. What is the primary responsibility of API Gateway?

Store all microservice data

Provide a single entry point and route requests

Replace all microservices

2. Which Spring Boot technology can implement an API Gateway?

Spring Cloud Gateway

Spring Data JPA

Hibernate

3. Should we put all business logic inside API Gateway?

Yes

No, business logic should remain in appropriate services

Only payment logic

4. What happens if the only Gateway instance crashes?

Nothing happens

External requests may fail

All databases automatically recover

Submit answers

Remember: API Gateway = Single entry point + Routing + Security + Rate Limiting + Monitoring.
