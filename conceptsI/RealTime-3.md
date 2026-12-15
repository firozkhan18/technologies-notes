No. Product Service should not call Category Service every time it needs category information.

In a microservices architecture, making a network call for every product request creates unnecessary service dependencies and performance overhead.

I would consider Caching or Database Replication (Local Read Model) depending on how frequently category information changes.

1. What is the problem?

Suppose we have:

- Product Service – 10 million products.
- Category Service – 10,000 categories.
- Each product belongs to a category.

If Product Service calls Category Service every time, the architecture looks like this:

Customer

Product Service

Category Service

Network dependency on every request

Problems:

1. Increased API response time.
2. More network traffic.
3. Category Service becomes a bottleneck.
4. If Category Service goes down, Product Service may fail.
5. Increased infrastructure cost.

2. Solution 1: Redis caching

This is a common approach.

Instead of calling Category Service every time, Product Service caches category information in Redis.

Customer

Product Service

Redis Cache

Cache hitReturn category immediately

Category Service

Cache missFetch and cache category

Implementation using Spring Boot + Redis

Step 1: Add Redis dependency

xml

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>

Step 2: Configure Redis

application.properties

properties

spring.data.redis.host=localhost
spring.data.redis.port=6379

Step 3: Create Category DTO

Category.java

java

package com.demo.product;

public record Category(
    Long id,
    String name,
    String description
) {}

Step 4: Create Category Client

java

package com.demo.product;

import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
public class CategoryClient {

    private final RestClient restClient;

    public CategoryClient() {
        this.restClient = RestClient.builder()
            .baseUrl("http://localhost:8084")
            .build();
    }

    public Category getCategory(Long id) {
        return restClient.get()
            .uri("/categories/{id}", id)
            .retrieve()
            .body(Category.class);
    }
}

Step 5: Implement caching

CategoryService.java

java

package com.demo.product;

import org.springframework.stereotype.Service;
import org.springframework.cache.annotation.Cacheable;

@Service
public class CategoryService {

    private final CategoryClient categoryClient;

    public CategoryService(CategoryClient categoryClient) {
        this.categoryClient = categoryClient;
    }

    @Cacheable(value = "categories", key = "#id")
    public Category getCategory(Long id) {

        System.out.println("Calling Category Service");

        return categoryClient.getCategory(id);
    }
}

Step 6: Enable caching

ProductApplication.java

java

package com.demo.product;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cache.annotation.EnableCaching;

@SpringBootApplication
@EnableCaching
public class ProductApplication {

    public static void main(String[] args) {
        SpringApplication.run(ProductApplication.class, args);
    }
}

Step 7: Use Category Service in Product Service

java

package com.demo.product;

import org.springframework.stereotype.Service;

@Service
public class ProductService {

    private final CategoryService categoryService;

    public ProductService(CategoryService categoryService) {
        this.categoryService = categoryService;
    }

    public Category getProductCategory(Long categoryId) {

        return categoryService.getCategory(categoryId);
    }
}

How does this work?

Suppose Product Service requests category ID 10 three times.

Request | What happens?
First request | Calls Category Service
Second request | Reads from Redis
Third request | Reads from Redis

Result Category Service is called only when the cache misses or expires.

For production, configure a TTL, handle Redis failures, and provide a cache invalidation strategy.

3. Solution 2: Event-driven architecture (Recommended for large systems)

What if an administrator changes a category name?

For example:

- Old category: Electronics
- New category: Electronic Devices

If Product Service has cached the old category, it could return stale information.

We can solve this using Kafka or RabbitMQ.

Architecture

Category Service

Category updated

Kafka

CategoryUpdated event

Product Service

Consumes event and updates cache

Example event

json

{
    "eventType": "CATEGORY_UPDATED",
    "categoryId": 10,
    "categoryName": "Electronic Devices"
}

Product Service listens to this event and updates its Redis cache.

Example consumer:

java

@KafkaListener(
    topics = "category-updates",
    groupId = "product-service"
)
public void updateCategory(Category category) {

    redisTemplate.opsForValue().set(
        "categories::" + category.id(),
        category
    );
}

This is a simplified consumer; configure a JSON deserializer and a consistent Redis serialization strategy in a real application.

Now Product Service does not need to call Category Service for every request.

4. Solution 3: Maintain category information locally

For a large-scale e-commerce application, I would seriously consider this approach.

Product Service maintains its own local copy of the category information.

For example:

Category Service database

ID | Category Name
10 | Electronics
20 | Clothing
30 | Furniture

Product Service database

Product ID | Product Name | Category ID | Category Name
1 | Laptop | 10 | Electronics
2 | Shirt | 20 | Clothing
3 | Sofa | 30 | Furniture

When Category Service changes a category, it publishes an event through Kafka.

Product Service consumes the event and updates its local category information.

Advantages:

- No network call for every product request.
- Product Service can operate even when Category Service is down.
- Faster product listing APIs.
- Reduced dependency between services.

This is an example of the Database-per-Service pattern with Event-Driven Architecture and a local read model.

5. Which approach should you choose?

Approach | Best use case
Direct REST API | Small systems, infrequent requests
Redis caching | Frequently accessed category data
Kafka + Redis | Large systems with frequent reads
Local database read model | High-scale independent services

My recommendation for a system with millions of products:

1. Store categoryId with each product.
2. Maintain category information in a local read model.
3. Use Kafka to synchronize category changes.
4. Use Redis for frequently accessed category information.
5. Use a fallback strategy if Redis or Kafka is temporarily unavailable.

6. Interview-ready answer

"I would not make Product Service call Category Service for every request because it creates tight runtime coupling and increases latency.

Instead, I would use Redis caching for frequently accessed category information.

For a large-scale application, I would prefer event-driven architecture using Kafka. Whenever Category Service updates a category, it publishes a CategoryUpdated event. Product Service consumes that event and updates its local read model or cache.

This way, Product Service can retrieve category information independently, even if Category Service is temporarily unavailable.

I would also implement cache invalidation, event retry, and dead-letter queue handling to maintain data consistency."

Key concepts to remember- Database per Service
- Redis Caching
- Event-Driven Architecture
- Kafka
- Eventual Consistency
- Cache Invalidation
- Local Read Model
- Loose Coupling

Important interview follow-up: If Category Service goes down, should Product Service still return product information?

My answer: Yes. If category information is already available in its local read model or cache, Product Service should continue serving product requests without depending on Category Service being online.
