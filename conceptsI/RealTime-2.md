I would implement Pagination, Sorting, Filtering, and Database Optimization instead of returning all 10 million products in a single API response.

Returning 10 million products causes:

- High memory consumption.
- Slow API response.
- Database performance issues.
- Large network payloads.
- Possible application crashes or timeouts.

The solution is to return products in smaller batches.

1. Expected architecture

Customer / Frontend

Requests products

Product Service

Pagination + Filtering + Sorting

Database

Fetch only requested records

Paginated Response

Example: 20 products per request

2. Complete Spring Boot solution

We'll use:

- Spring Boot 3
- Spring Data JPA
- MySQL
- Spring Pageable
- Sorting and filtering

Project structure

text

product-service/
│
├── src/main/java/com/demo/product/
│   ├── ProductApplication.java
│   ├── Product.java
│   ├── ProductRepository.java
│   ├── ProductService.java
│   └── ProductController.java
│
└── src/main/resources/
    └── application.properties

3. Maven dependencies

pom.xml

xml


<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
 https://maven.apache.org/xsd/maven-4.0.0.xsd">

    <modelVersion>4.0.0</modelVersion>

    <groupId>com.demo</groupId>
    <artifactId>product-service</artifactId>
    <version>1.0.0</version>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.5</version>
        <relativePath/>
    </parent>

    <properties>
        <java.version>17</java.version>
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
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
    </dependencies>
</project>


4. Product Entity

Product.java

java


package com.demo.product;

import jakarta.persistence.*;

@Entity
@Table(
    name = "products",
    indexes = {
        @Index(name = "idx_product_name", columnList = "name"),
        @Index(name = "idx_product_category", columnList = "category")
    }
)
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private String category;

    private double price;

    public Product() {}

    public Product(String name, String category, double price) {
        this.name = name;
        this.category = category;
        this.price = price;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public String getCategory() {
        return category;
    }

    public double getPrice() {
        return price;
    }
}


5. Product Repository

ProductRepository.java

Spring Data JPA provides pagination automatically.

java


package com.demo.product;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;

public interface ProductRepository
        extends JpaRepository<Product, Long> {

    Page<Product> findByCategory(
            String category,
            Pageable pageable
    );
}


6. Product Service

ProductService.java

This layer handles pagination and sorting.

java


package com.demo.product;

import org.springframework.stereotype.Service;
import org.springframework.data.domain.*;

@Service
public class ProductService {

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    public Page<Product> getProducts(
            int page,
            int size,
            String sortBy,
            String direction,
            String category) {

        // Prevent excessive page sizes
        size = Math.min(Math.max(size, 1), 100);
        page = Math.max(page, 0);

        Sort.Direction sortDirection =
                direction.equalsIgnoreCase("desc")
                ? Sort.Direction.DESC
                : Sort.Direction.ASC;

        Pageable pageable = PageRequest.of(
                page,
                size,
                Sort.by(sortDirection, sortBy)
        );

        if (category != null && !category.isBlank()) {
            return repository.findByCategory(
                    category, pageable
            );
        }

        return repository.findAll(pageable);
    }
}


7. Product Controller

ProductController.java

java


package com.demo.product;

import org.springframework.web.bind.annotation.*;
import org.springframework.data.domain.Page;

@RestController
@RequestMapping("/products")
public class ProductController {

    private final ProductService service;

    public ProductController(ProductService service) {
        this.service = service;
    }

    @GetMapping
    public Page<Product> getProducts(

            @RequestParam(defaultValue = "0")
            int page,

            @RequestParam(defaultValue = "20")
            int size,

            @RequestParam(defaultValue = "id")
            String sortBy,

            @RequestParam(defaultValue = "asc")
            String direction,

            @RequestParam(required = false)
            String category
    ) {

        return service.getProducts(
                page,
                size,
                sortBy,
                direction,
                category
        );
    }
}


8. Database configuration

application.properties

properties

server.port=8082

spring.application.name=product-service

spring.datasource.url=jdbc:mysql://localhost:3306/productdb
spring.datasource.username=root
spring.datasource.password=root

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

Create database:

sql

CREATE DATABASE productdb;

9. Test using Postman

Now we can retrieve products in smaller batches.

Scenario A: First 20 products

GEThttp://localhost:8082/products?page=0&size=20

Returns products 1–20.

Scenario B: Next 20 products

http://localhost:8082/products?page=1&size=20

Returns products 21–40.

Scenario C: Sort products by price

http://localhost:8082/products?page=0&size=20&sortBy=price&direction=asc

Returns the first 20 products sorted by price.

Scenario D: Filter products by category

http://localhost:8082/products?page=0&size=20&category=Electronics

Returns only Electronics products.

Scenario E: Filter and sort together

http://localhost:8082/products?page=0&size=20&category=Electronics&sortBy=price&direction=desc

Returns Electronics products sorted by highest price first.

10. Example API response

json

{
    "content": [
        {
            "id": 1,
            "name": "Laptop",
            "category": "Electronics",
            "price": 50000.0
        },
        {
            "id": 2,
            "name": "Mobile",
            "category": "Electronics",
            "price": 20000.0
        }
    ],
    "pageable": {
        "pageNumber": 0,
        "pageSize": 20
    },
    "totalElements": 10000000,
    "totalPages": 500000,
    "last": false,
    "first": true,
    "numberOfElements": 20
}

11. What about 10 million records? Additional optimizations

Pagination is the starting point, but for 10 million products, I would also consider:

Optimization | Why?
Database indexes | Faster filtering and sorting
Cursor pagination | Avoid expensive deep OFFSET queries
Redis caching | Reduce repeated database queries
DTO projection | Fetch only required columns
Connection pooling | Manage database connections efficiently
Elasticsearch / OpenSearch | Advanced product search
Read replicas | Distribute read traffic

12. Important: Offset vs Cursor Pagination

There are two common approaches.

Offset pagination

http

GET /products?page=0&size=20

- Simple to implement.
- Good for normal-sized datasets.
- Deep pages can become slow because the database must skip many rows.

Cursor pagination

http

GET /products?afterId=5000&size=20

SQL example:

sql

SELECT *
FROM products
WHERE id > 5000
ORDER BY id
LIMIT 20;

- More efficient for deep pagination.
- Works well with indexed cursor columns.
- Better suited to very large datasets and continuous scrolling.

For 10 million products, I would generally consider cursor-based pagination for high-volume browsing APIs. If users need arbitrary page numbers, offset pagination may still be appropriate.

13. Interview-ready answer

If an interviewer asks this question, you can answer:

"I would not return all 10 million products in one API response. I would implement pagination using Spring Data JPA Pageable, with a default page size of 20 and a maximum limit of 100.

I would also support sorting and filtering, add proper database indexes, and use Redis caching for frequently accessed products.

For deep pagination, I would consider cursor-based pagination instead of OFFSET because OFFSET becomes expensive for large datasets.

I would also monitor query execution time, response size, and database load."

Key concept Pagination + Database Optimization + Caching + Cursor-based Pagination

This is how you make a Product Service scalable when dealing with millions of records.
