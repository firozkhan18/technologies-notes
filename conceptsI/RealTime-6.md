In microservices architecture, multiple microservices should generally not share the same database because it creates tight coupling between services.

The recommended approach is the Database per Service pattern, where each microservice owns and manages its own database.

Let's understand with a real-world e-commerce example.

1. What happens when multiple services share one database?

Imagine an e-commerce application with three microservices:

- Product Service
- Order Service
- Payment Service

All three services access the same database.

Product

Service

Order

Service

Payment

Service

Shared Database

Products

Orders

Payments

Tight coupling

Initially, this architecture may work, but it creates several problems as the application grows.

2. Five major problems

Problem 1: Tight coupling

Suppose the Product Service changes its database table.

Old structure:

sql

products
---------
id
name
price

New structure:

sql

products
---------
id
product_name
product_price
category_id

Now Order Service and Payment Service might also need changes if they directly query the old table or depend on its schema.

This means one service's database changes can affect other services.

Solution: Each service should control its own schema and expose data through APIs or events.

Problem 2: Independent deployment becomes difficult

Suppose you want to deploy Product Service independently.

But Product Service requires a database schema migration that affects Order Service.

Now you may need to coordinate deployment of both services.

This defeats one of the main benefits of microservices: independent deployment.

Solution: Each service should own its database schema and migrations.

Problem 3: Performance bottleneck

Suppose:

- Product Service receives 10,000 requests per second.
- Order Service receives 5,000 requests per second.
- Payment Service receives 3,000 requests per second.

All services access the same database.

Product Service — 10,000 requests/sec

Order Service — 5,000 requests/sec

Payment Service — 3,000 requests/sec

One shared database

Potential bottleneck

The database may experience:

- Connection pool exhaustion.
- Lock contention.
- Slow queries.
- Increased CPU and memory consumption.

Solution: Separate databases allow independent scaling and workload optimization.

Problem 4: Security and data ownership

Suppose Payment Service only needs payment information.

But it has direct access to the shared database containing:

- Customer information.
- Product information.
- Order information.
- Payment information.

This increases the risk of unauthorized access or accidental data modification.

Solution: Give each service access only to the data it owns.

Problem 5: Different database requirements

Different services may need different database technologies.

For example:

Service | Database
Product Service | MySQL
Order Service | PostgreSQL
Payment Service | PostgreSQL
Analytics Service | MongoDB or a data warehouse

If every service shares one database, choosing the best storage technology for each workload becomes difficult.

3. Recommended architecture: Database per Service

Instead of sharing one database, each service owns its own database.

Product

Service

Product DB

Order

Service

Order DB

Payment

Service

Payment DB

Independent data ownership

Now:

- Product Service manages Product DB.
- Order Service manages Order DB.
- Payment Service manages Payment DB.

If Order Service needs product information, it communicates with Product Service through REST or consumes product events.

It does not directly query Product DB.

4. But how do services share data?

This is a very important interview question.

Suppose Order Service needs the product name and price.

There are two approaches.

Approach A: REST API

Order Service calls Product Service.

java

Product product = restClient.get()
    .uri("http://product-service/products/{id}", productId)
    .retrieve()
    .body(Product.class);

Product Service retrieves the information from its own database and returns it.

Approach B: Event-driven communication

Product Service publishes an event when product information changes.

json

{
    "eventType": "PRODUCT_UPDATED",
    "productId": 101,
    "name": "Laptop",
    "price": 50000
}

Order Service consumes this event and maintains its own local copy if needed.

This is called a local read model.

One important detail: Order Service should also save a snapshot of the product name and price at the time an order is placed. Historical orders should not change just because the product's current price changes.

5. What about transactions across multiple databases?

This is another important reason why sharing a database is sometimes tempting.

Suppose:

1. Order Service creates an order.
2. Payment Service processes payment.
3. Inventory Service reserves stock.

If these services use separate databases, one traditional database transaction cannot atomically commit all three.

How do we handle this?

We use patterns such as:

- Saga Pattern – manages distributed business transactions.
- Transactional Outbox – reliably publishes events after local database changes.
- Event-driven architecture – coordinates services asynchronously.

For example, if payment succeeds but inventory reservation fails, Saga executes a refund as a compensating transaction.

6. Can multiple microservices ever share the same physical database server?

Yes! There is an important distinction.

Sharing a physical database server is not necessarily the problem.

Sharing the same database tables and allowing multiple services to directly modify each other's data is the problem.

For example:

Setup | Recommendation
Same MySQL server, separate databases | Good
Same database server, separate schemas with strict ownership | Can be acceptable
Same tables accessed by multiple services | Avoid
One service directly modifying another service's tables | Avoid

The important principle is logical data ownership, not necessarily separate physical database servers.

7. Interview-ready answer

If the interviewer asks, "Why shouldn't multiple microservices share the same database?", answer:

"In microservices architecture, we generally follow the Database per Service pattern.

If multiple services share the same database, it creates tight coupling because one service's schema changes can affect other services.

It also makes independent deployment difficult, creates database performance bottlenecks, increases security risks, and prevents services from choosing their own database technologies.

Instead, each microservice should own its database and expose data through REST APIs or asynchronous events using Kafka or RabbitMQ.

For distributed transactions across multiple services, we can use the Saga Pattern.

The goal is to achieve loose coupling, independent deployment, independent scalability, and clear data ownership."

Remember this interview principle:

One microservice should own its data. Other microservices can access that data through contracts (APIs or events), not by directly accessing its database tables.

8. Test your understanding

Microservices interview quiz

1. Order Service wants to access Product DB directly. Is this recommended?

Yes, it is faster

No, use Product Service API or events

Only in production

2. Can Product and Order databases run on the same MySQL server?

Never

Yes, with separate logical ownership

Only if they share tables

3. How would you handle a transaction involving Order, Payment and Inventory databases?

Single local JDBC transaction

Saga Pattern

Directly update all databases

Submit answers
