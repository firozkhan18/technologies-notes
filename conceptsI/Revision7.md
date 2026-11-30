Scaling in microservices means increasing or decreasing the resources or number of instances of individual microservices to handle changes in application traffic, workload, and performance requirements.

In microservices architecture, each service can be scaled independently without scaling the entire application.

## Types of scaling in microservices

There are two main types:

### 1. Horizontal Scaling (Scale Out / Scale In)

Horizontal scaling means increasing or decreasing the number of instances (copies) of a microservice.

Example:

Suppose you have an e-commerce application with an Order Service.

- Initially, you have 2 instances of Order Service.
- During a sale, traffic increases significantly.
- You increase the instances from 2 to 10.
- When traffic decreases, you reduce them back to 2.

Difference between Horizontal Scalability vs Vertical Scaling in System Design and Microservices | by Soma | Javarevisited | Medium

[medium.com](<https://medium.com/javarevisited/difference-between-horizontal-scalability-vs-vertical-scalability-67455efc91c?utm_source=chatgpt.com>)

Advantages:

- Handles high traffic.
- Improves availability.
- Provides better fault tolerance.
- Supports automatic scaling.

### 2. Vertical Scaling (Scale Up / Scale Down)

Vertical scaling means increasing or decreasing the resources of an existing server or container.

For example:

Initially:

- 2 CPU cores
- 4 GB RAM

After scaling:

- 8 CPU cores
- 16 GB RAM

Vertical vs. Horizontal Scaling: When to Choose Each

[systemdr.systemdrd.com](<https://systemdr.systemdrd.com/p/vertical-vs-horizontal-scaling-when?utm_source=chatgpt.com>)

Advantages:

- Simple to implement.
- No need to create multiple instances.
- Can improve performance for resource-intensive services.

## Real-world microservices example

Consider an e-commerce application with these microservices:

Designing an E-commerce Platform in 45 Minutes: A Complete System Design Interview Guide

[designgurus.substack.com](<https://designgurus.substack.com/p/designing-an-e-commerce-platform?utm_source=chatgpt.com>)

| Microservice | Normal traffic | High traffic |
| --- | --- | --- |
| User Service | 2 instances | 3 instances |
| Product Service | 2 instances | 10 instances |
| Order Service | 2 instances | 8 instances |
| Payment Service | 2 instances | 4 instances |
| Inventory Service | 2 instances | 3 instances |

Here, the Product Service and Order Service receive more traffic, so we scale only those services instead of scaling the entire application.

## How is scaling implemented?

Common technologies used for microservices scaling include:

- Docker: Packages microservices into containers.
- Kubernetes: Manages containers and automatically scales service instances.
- Horizontal Pod Autoscaler (HPA): Automatically increases or decreases Kubernetes pods based on CPU, memory, or custom metrics.
- Load Balancer: Distributes incoming traffic among multiple service instances.
- Cloud platforms: AWS, Azure, and Google Cloud provide scaling capabilities.

## Horizontal vs Vertical Scaling

| Feature | Horizontal Scaling | Vertical Scaling |
| --- | --- | --- |
| Meaning | Add more instances | Increase server resources |
| Also called | Scale Out | Scale Up |
| Availability | Better fault tolerance | Limited |
| Cost | Depends on instance count | Depends on machine size |
| Microservices | Commonly preferred | Also useful |

## Interview answer

If an interviewer asks, "What is scaling in microservices?", you can answer:

"Scaling in microservices is the process of increasing or decreasing the resources or instances of individual microservices based on application demand. There are two types: horizontal scaling, where we add more instances of a service, and vertical scaling, where we increase the CPU and memory of an existing instance. Microservices support independent scaling, meaning we can scale only the services experiencing high traffic without affecting other services."

Important point: One of the biggest advantages of microservices over monolithic architecture is that we can scale individual services independently based on their workload.

---
The main difference between Horizontal Scaling and Vertical Scaling is how we increase the capacity of an application or server to handle more traffic.

## 1. Horizontal Scaling (Scale Out)

Horizontal scaling means adding more servers or instances to handle increased traffic.

For example:

Suppose your Order Service is running on 2 instances.

When traffic increases, you add more instances.

Vertical vs. Horizontal Scaling: When to Choose Each

[systemdr.systemdrd.com](<https://systemdr.systemdrd.com/p/vertical-vs-horizontal-scaling-when?utm_source=chatgpt.com>)

- Initially: 2 instances.
- High traffic: 5 instances.
- Very high traffic: 10 instances.

All instances share the workload using a load balancer.

## 2. Vertical Scaling (Scale Up)

Vertical scaling means increasing the CPU, RAM, or other resources of an existing server.

For example:

Initially:

- 2 CPU cores
- 4 GB RAM

After scaling:

- 8 CPU cores
- 16 GB RAM

Vertical vs. Horizontal Scaling: When to Choose Each

[systemdr.systemdrd.com](<https://systemdr.systemdrd.com/p/vertical-vs-horizontal-scaling-when?utm_source=chatgpt.com>)

Here, we improve the capacity of the existing server instead of adding more servers.

## 3. Key Differences

| Feature | Horizontal Scaling | Vertical Scaling |
| --- | --- | --- |
| Meaning | Add more servers | Increase server capacity |
| Also called | Scale Out | Scale Up |
| CPU/RAM | Added across instances | Increased on existing server |
| Availability | Better fault tolerance | Can have a single point of failure |
| Downtime | Usually minimal | May require downtime |
| Limitation | Coordination and distributed-system complexity | Hardware capacity limit |
| Example | 2 servers → 10 servers | 4 GB RAM → 16 GB RAM |

## 4. Real-world microservices example

Suppose you have an e-commerce application:

- User Service
- Product Service
- Order Service
- Payment Service

During a big sale, Product Service receives 1 lakh requests per minute, while User Service receives only 5,000 requests per minute.

Using horizontal scaling:

- Product Service: Increase from 2 to 10 instances.
- User Service: Keep 2 instances.
- Order Service: Increase from 2 to 6 instances.

This allows independent scaling of each microservice.

Using vertical scaling:

- Increase Product Service server resources from 2 CPU cores and 4 GB RAM to 8 CPU cores and 16 GB RAM.

## 5. Interview answer

If an interviewer asks the difference, you can say:

"Horizontal scaling means adding more instances or servers to distribute the workload, whereas vertical scaling means increasing the resources like CPU and RAM of an existing server. Horizontal scaling is generally preferred in microservices because it supports independent scaling, better fault tolerance, and high availability."

Remember for interviews- Horizontal = Add more machines.
- Vertical = Increase machine power.

Simple trick: Horizontal means adding more people to do the work; vertical means making one person more powerful.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Mon, Nov 9, 5:50 AM
to me

In Kubernetes, we scale a microservice by increasing or decreasing the number of Pods running that microservice, or by increasing the CPU and memory resources allocated to those Pods.

Kubernetes supports both horizontal and vertical scaling.

The most commonly used approach in microservices is Horizontal Pod Autoscaler (HPA).

## 1. Horizontal Scaling using Kubernetes

Suppose you have an Order Service deployed in Kubernetes.

Initially, you have 2 Pods running your Order Service.

When application traffic increases, Kubernetes can automatically increase the number of Pods to handle the load.

Kubernetes Made Easy: A Beginner’s Roadmap to Container Orchestration

[blog.bytebytego.com](<https://blog.bytebytego.com/p/kubernetes-made-easy-a-beginners?utm_source=chatgpt.com>)

For example:

- Normal traffic: 2 Pods.
- Increased traffic: 5 Pods.
- Very high traffic: 10 Pods.
- Traffic decreases: Back to 2 Pods.

### Step 1: Create a Kubernetes Deployment

yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: order-service:1.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
```

Here:

- `replicas: 2` means Kubernetes runs 2 Pods.
- `requests` specifies the resources requested by each container.
- `limits` specifies the maximum resources each container can use.

### Step 2: Create Horizontal Pod Autoscaler (HPA)

Now configure Kubernetes to automatically scale the Order Service based on CPU utilization.

yaml

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

Explanation:

- `minReplicas: 2` → Minimum 2 Pods.
- `maxReplicas: 10` → Maximum 10 Pods.
- `averageUtilization: 70` → Target average CPU utilization is 70% of requested CPU.

Kubernetes automatically adjusts the number of Pods based on the observed CPU utilization.

### Step 3: Apply the configuration

bash

```bash
kubectl apply -f deployment.yaml

kubectl apply -f hpa.yaml
```

Check the running Pods:

bash

```bash
kubectl get pods
```

Check autoscaling status:

bash

```bash
kubectl get hpa
```

Kubernetes will monitor CPU utilization and adjust the replica count when necessary.

## 2. Manual scaling using kubectl

You can also scale a microservice manually without creating an HPA.

bash

```bash
kubectl scale deployment order-service --replicas=5
```

This increases the Order Service Pods to 5.

To verify:

bash

```bash
kubectl get deployment
kubectl get pods
```

This is called manual horizontal scaling.

Kubernetes

+1

## 3. Vertical Scaling using Kubernetes (VPA)

Vertical scaling increases CPU and memory resources assigned to existing workload Pods.

For example:

yaml

```yaml
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "2"
    memory: "2Gi"
```

Kubernetes also provides Vertical Pod Autoscaler (VPA), which can recommend or automatically adjust resource requests. VPA needs to be installed separately.

Kubernetes

## 4. Important Kubernetes components for scaling

| Component | Responsibility |
| --- | --- |
| Deployment | Manages application Pods |
| ReplicaSet | Maintains desired Pod count |
| HPA | Automatically increases/decreases Pods |
| VPA | Adjusts CPU and memory requests |
| Metrics Server | Provides CPU and memory metrics |
| Cluster Autoscaler | Adds or removes cluster nodes |

## 5. How automatic scaling works

Comparing HPA and KEDA: Choosing the Right Tool for Kubernetes Autoscaling - Rafay Product Documentation

[docs.rafay.co](<https://docs.rafay.co/blog/2025/05/20/comparing-hpa-and-keda-choosing-the-right-tool-for-kubernetes-autoscaling/?utm_source=chatgpt.com>)

The process is:

1. Users send requests to the application.
2. CPU utilization increases.
3. Metrics Server collects resource metrics.
4. HPA checks CPU utilization against the configured target.
5. HPA increases the desired replica count.
6. Deployment and ReplicaSet create additional Pods.
7. When traffic decreases, HPA reduces the number of Pods.

Important: HPA cannot create additional cluster capacity by itself. If the cluster has insufficient resources, you may also need Cluster Autoscaler to add nodes.

## 6\. Interview answer

If an interviewer asks, "How do you scale a microservice in Kubernetes?", you can answer:

"In Kubernetes, we primarily use Horizontal Pod Autoscaler (HPA) to scale microservices. First, we deploy our microservice using a Deployment. Then we configure HPA with minimum replicas, maximum replicas, and CPU or memory utilization thresholds. Kubernetes monitors resource utilization through Metrics Server and automatically increases or decreases the number of Pods based on application demand. For vertical scaling, we can use Vertical Pod Autoscaler (VPA) to adjust CPU and memory resources."

Remember these three commands:

bash

```bash
# Scale manually
kubectl scale deployment order-service --replicas=5

# Check Pods
kubectl get pods

# Check autoscaling
kubectl get hpa
```

Official documentation: [Kubernetes HPA](<https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/?utm_source=chatgpt.com>) · [Kubernetes Autoscaling](<https://kubernetes.io/docs/concepts/workloads/autoscaling/?utm_source=chatgpt.com>).

---

This is a very common real-world microservices and Kubernetes interview question.

If a service scales from 5 Pods to 20 Pods, but throughput does not improve, it means adding more Pods is not solving the actual performance bottleneck.

In simple words, more Pods do not always mean more throughput.

Let's understand the possible reasons.

## 1. Database is the bottleneck

This is one of the most common reasons.

Suppose your Order Service has 5 Pods, and all 5 connect to the same database.

Initially:

- 5 Pods process requests.
- Database handles 1,000 queries per second.

Now you scale to 20 Pods:

- 20 Pods send database queries.
- Database is already at maximum capacity.
- Database queries become slower.
- Overall throughput remains almost the same.

Kubernetes Feels Too Hard Because Concurrency Is Misunderstood | by The Concurrent Mind | Feb, 2026 | Medium

[medium.com](<https://medium.com/%40kp9810113/kubernetes-feels-too-hard-because-concurrency-is-misunderstood-e9f3caf862eb?utm_source=chatgpt.com>)

Solution:

- Optimize slow SQL queries.
- Add database indexes.
- Use connection pooling.
- Implement caching using Redis.
- Consider database read replicas or sharding where appropriate.

## 2. Shared resource bottleneck

All 20 Pods might depend on the same limited resource.

Examples:

- External API.
- Shared database.
- Message broker.
- Redis cache.
- Network bandwidth.

Even though the number of Pods increases, the shared resource becomes the bottleneck.

Solution: Identify the shared resource and optimize or scale it.

## 3. CPU or Memory limitations

Your Kubernetes cluster might not have enough CPU or memory to run all 20 Pods efficiently.

For example:

| Metric | 5 Pods | 20 Pods |
| --- | --- | --- |
| Requested CPU per Pod | 500m | 500m |
| Total requested CPU | 2.5 cores | 10 cores |
| Available cluster CPU | 4 cores | 4 cores |

The additional Pods may remain pending or experience CPU throttling.

Solution:

- Check node capacity.
- Monitor CPU throttling.
- Check Pod resource requests and limits.
- Configure Cluster Autoscaler if necessary.

## 4. Thread Pool or Connection Pool limitation

Suppose your Java Spring Boot application uses a database connection pool.

Each Pod allows only 10 database connections.

With 5 Pods:

- Total possible connections = 50.

With 20 Pods:

- Total possible connections = 200.

If the database supports only 50 active connections efficiently, adding Pods creates more contention rather than improving throughput.

Solution:

- Tune HikariCP connection pool settings.
- Check database connection limits.
- Optimize thread pools.
- Avoid creating excessive concurrent requests.

## 5. Load Balancer issue

Sometimes traffic is not distributed evenly across all Pods.

For example:

- Pod 1 receives 80% of traffic.
- Other Pods receive very little traffic.

Even though you have 20 Pods, some Pods remain overloaded.

Solution:

- Check Kubernetes Service configuration.
- Check Ingress or load balancer behavior.
- Monitor request distribution across Pods.
- Investigate sticky sessions if enabled.

## 6. Locking and concurrency issues

Suppose multiple requests update the same database record or shared resource.

They may need to wait for locks.

Adding more Pods can increase contention and waiting time.

Solution:

- Reduce shared-state dependencies.
- Optimize transaction duration.
- Reduce lock contention.
- Use asynchronous processing where appropriate.

## 7. How would you troubleshoot this in Kubernetes?

I would investigate in this order:

| Step | What to check | Command / Tool |
| --- | --- | --- |
| 1 | Pod status | `kubectl get pods` |
| 2 | CPU and memory | `kubectl top pods` |
| 3 | Node capacity | `kubectl top nodes` |
| 4 | Pod logs | `kubectl logs` |
| 5 | HPA status | `kubectl get hpa` |
| 6 | Application latency | Prometheus / Grafana |
| 7 | Database performance | Database monitoring |
| 8 | Thread and connection pools | Application metrics |

## 8. Real-world example

Imagine your Order Service processes 1,000 requests per second with 5 Pods.

After scaling to 20 Pods:

Before scaling

Pods

5

Throughput

# 1,000 RPS

After scaling

Pods

20

Throughput

# 1,000 RPS

No throughput improvementPossible reason: Database is already saturated.

The problem is not necessarily the number of Pods. The database is limiting the overall processing capacity.

## 9\. Interview-ready answer

You can answer like this:

"When a microservice scales from 5 Pods to 20 Pods but throughput does not improve, I suspect a bottleneck outside the number of application instances. It could be database connection limits, slow SQL queries, CPU throttling, thread pool limitations, network constraints, external API rate limits, or lock contention.

I would use Prometheus and Grafana to monitor CPU, memory, latency, and request rates. I would also analyze database performance, connection pool utilization, and application thread pools.

My goal would be to identify the actual bottleneck rather than blindly increasing the number of Pods."

## Test your understanding

Interview question:

Your application has 20 Pods. CPU utilization is only 20%, but response time is very high. What would you investigate first?

database Database query latency and connection pool

Increase Pods from 20 to 50

Increase CPU limits

Restart all Pods

 ---

 When a microservice depends on a single database, scaling becomes challenging because even if we increase application Pods from 5 to 20 or 50, all Pods still depend on the same database.

The database can become the bottleneck.

The solution is to scale the application and database together, while reducing unnecessary database load.

Let's understand this with a real-world example.

## 1. Understand the problem

Suppose you have an Order Service deployed in Kubernetes.

Your Microservices Are Secretly Killing Your Database. Here’s How to Stop the Massacre | by The Latency Gambler | Medium

[medium.com](<https://medium.com/%40kanishks772/your-microservices-are-secretly-killing-your-database-heres-how-to-stop-the-massacre-273bb0066264?utm_source=chatgpt.com>)

Initially:

- 5 Order Service Pods.
- 1 Database.
- Each Pod processes 100 requests per second.
- Total theoretical application capacity: 500 requests per second.

Now you scale to 20 Pods.

- 20 Order Service Pods.
- Same 1 Database.
- Database cannot handle the increased query load.

As a result, throughput might remain unchanged.

## 2. Solutions to scale the service

### 1. Database Connection Pooling

Instead of allowing every request to create a new database connection, use connection pooling.

For example, in Spring Boot, we commonly use HikariCP.

yaml

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 10
      minimum-idle: 2
      connection-timeout: 30000
```

Benefits:

- Reuses database connections.
- Reduces connection creation overhead.
- Controls the number of concurrent database connections.

Important: If you have 20 Pods and each allows 10 connections, you could have 200 connections. Make sure the database can handle that total.

### 2. Implement Caching using Redis

This is one of the most effective approaches.

Suppose the Product Service frequently retrieves product details.

Without caching:

Every request → Application Pod → Database.

With Redis:

Application Pod → Redis → Database (only on cache miss).

How Uber Uses Integrated Redis Cache to Serve 40M Reads/Second?

[blog.bytebytego.com](<https://blog.bytebytego.com/p/how-uber-uses-integrated-redis-cache?utm_source=chatgpt.com>)

Benefits:

- Reduces database queries.
- Improves response time.
- Reduces database load.
- Improves application throughput.

For example, frequently accessed product information can be cached in Redis.

### 3. Database Read Replicas

If your application performs many read operations, use database read replicas.

Scaling Read-Heavy Applications with Read Replicas (Without Breaking Freshness) | by Venu Yeggadi | Medium

[medium.com](<https://medium.com/%40yeggadivenu/scaling-read-heavy-applications-with-read-replicas-without-breaking-freshness-7489506598dd?utm_source=chatgpt.com>)

Architecture:

- Primary Database: Handles write operations.
- Read Replica 1: Handles read operations.
- Read Replica 2: Handles read operations.

Example:

| Operation | Database |
| --- | --- |
| Create Order | Primary |
| Update Order | Primary |
| Get Order Details | Read Replica |
| Get Product Details | Read Replica |

Benefits:

- Distributes read traffic.
- Reduces load on the primary database.
- Improves read scalability.

Note: Replication can be asynchronous, so read replicas may temporarily return stale data.

### 4. Optimize Database Queries

Sometimes the problem is not database capacity but inefficient SQL queries.

For example:

sql

```sql
SELECT * FROM orders;
```

This might retrieve thousands of unnecessary records.

Instead, use pagination:

sql

```sql
SELECT id, order_status, total_amount
FROM orders
LIMIT 20 OFFSET 0;
```

Other optimizations:

- Create appropriate indexes.
- Avoid N+1 query problems.
- Analyze slow queries.
- Reduce unnecessary joins.
- Use batch operations where appropriate.

### 5. Asynchronous Processing using Kafka or RabbitMQ

Suppose your Order Service needs to:

1. Save an order.
2. Update inventory.
3. Send an email.
4. Generate an invoice.

Doing everything synchronously increases request processing time and database pressure.

Instead, use asynchronous messaging.

How I Learned System Design by Breaking Everything | by techWithNeer | Medium

[medium.com](<https://medium.com/%40neerupujari5/how-i-learned-system-design-by-breaking-everything-e6f5e9bb3858?utm_source=chatgpt.com>)

For example:

- Order Service saves the order.
- It publishes an OrderCreated event.
- Inventory Service processes inventory updates.
- Notification Service sends an email.

This helps distribute work and smooth traffic spikes.

Important: Asynchronous processing does not eliminate database load. Each consumer still needs an appropriate database capacity and concurrency limit.

### 6. Database Sharding (When Necessary)

If one database cannot handle the overall data and workload, you can partition data across multiple databases.

For example:

- Database 1: Customer IDs 1–100000.
- Database 2: Customer IDs 100001–200000.
- Database 3: Customer IDs 200001–300000.

50 System Design Patterns Every Engineer Should Know in 90 Minutes \[2026 Edition\]

[designgurus.substack.com](<https://designgurus.substack.com/p/50-system-design-patterns-every-engineer?utm_source=chatgpt.com>)

Benefits:

- Distributes database workload.
- Improves scalability.
- Reduces load on individual database servers.

However, sharding increases application complexity, so it should generally be considered after simpler optimizations.

## 3. Recommended architecture

A scalable architecture might look like this:

The Only System Design Interview Framework You Need in 2026 | by Suresh Kumar Ariya Gowder | Think in AI Agents | Mar, 2026 | Medium

[medium.com](<https://medium.com/system-design-mastery-series/the-only-system-design-interview-framework-you-need-in-2026-931639038930?utm_source=chatgpt.com>)

| Component | Responsibility |
| --- | --- |
| Kubernetes HPA | Scales application Pods |
| Redis | Reduces database reads |
| HikariCP | Manages database connections |
| Kafka | Handles asynchronous processing |
| Read Replicas | Distributes read traffic |
| Primary Database | Handles writes |
| Prometheus/Grafana | Monitors application and database performance |

## 4. What would I do in a real production environment?

I would follow this order:

1. Identify whether the bottleneck is CPU, database queries, connections, or locks.
2. Optimize slow database queries and add appropriate indexes.
3. Configure connection pooling with sensible limits.
4. Introduce Redis caching for frequently accessed data.
5. Add read replicas if read traffic is high.
6. Use Kafka for workloads that can be processed asynchronously.
7. Consider database sharding if the database still cannot handle the workload.

## 5\. Interview-ready answer

If the interviewer asks:

"How do you scale a microservice that depends on a single database?"

You can answer:

"First, I would identify whether the database is the actual bottleneck. Simply increasing application Pods won't improve throughput if all Pods depend on a single database.

I would optimize SQL queries, implement connection pooling using HikariCP, and introduce Redis caching to reduce database load. If the application has heavy read traffic, I would introduce database read replicas. For asynchronous operations, I would use Kafka or RabbitMQ to distribute processing.

If the database still becomes a bottleneck, I would consider database partitioning or sharding.

The key is to scale the entire architecture, not just the application layer."

## 6\. Follow-up interview question

Suppose you have 20 Kubernetes Pods, and each Pod has a HikariCP maximum pool size of 20. Your database supports only 200 connections. What problem can occur, and how would you solve it?

Think about this scenario before answering. It tests whether you understand the relationship between Kubernetes scaling and database connection limits.

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Mon, Nov 9, 5:56 AM
to me

A stateless microservice is a microservice that does not store client-specific session or request state inside its own application instance between requests.

Each incoming request is handled independently. The service does not depend on remembering what happened during a previous request.

Let's understand with a real-world example.

## 1. What is a stateless microservice?

Suppose you have an Order Service running with 3 Pods in Kubernetes.

A user sends a request to create an order.

- Request 1 goes to Pod 1.
- Request 2 goes to Pod 2.
- Request 3 goes to Pod 3.

All Pods can process the requests because they don't depend on session information stored inside a particular Pod.

Day 52: Kubernetes and Containerization for Task Schedulers

[javatsc.substack.com](<https://javatsc.substack.com/p/day-52-kubernetes-and-containerization?utm_source=chatgpt.com>)

The important point is that the application's required state is stored externally, such as in:

- Database
- Redis
- Distributed cache
- External session store

## 2. Stateless vs Stateful Microservices

### Stateless microservice

Suppose a user logs into an application.

The authentication information is represented using a JWT token.

Every request sends the token:

http

```http
GET /orders
Authorization: Bearer <JWT_TOKEN>
```

The service validates the token and processes the request.

It doesn't need to remember which Pod handled the previous request.

### Stateful microservice

Suppose a service stores the user's session directly in application memory.

For example:

java

```java
Map<String, UserSession> sessions = new HashMap<>();
```

Now imagine:

1. User logs in through Pod 1.
2. Session is stored in Pod 1 memory.
3. Next request goes to Pod 2.
4. Pod 2 does not know about that session.

This can cause authentication or session-related problems.

A Quick Crash Course on Stateful vs Stateless Architecture - nc

[neuralcodex.com](<https://neuralcodex.com/crash-course-stateful-vs-stateless-architecture/?utm_source=chatgpt.com>)

## 3\. Why are stateless microservices important?

There are several advantages.

1\. Easy horizontal scaling

You can increase Pods from 5 to 20 without worrying about transferring local session information.

2\. Better fault tolerance

If Pod 1 crashes, another Pod can handle the next request because the required state is stored externally.

3\. Load balancing becomes easier

Requests can be distributed across any available Pod.

4\. Easy deployment

You can restart or replace Pods without losing application session data stored in external systems.

5\. Better Kubernetes compatibility

Kubernetes can create, terminate, and reschedule Pods dynamically.

## 4\. How to implement stateless microservices in Spring Boot?

Here are some common approaches:

| Requirement | Solution |
| --- | --- |
| Authentication | JWT |
| Session management | Redis |
| Application data | Database |
| Caching | Redis |
| File storage | S3 / Cloud Storage |
| Communication | REST APIs / Kafka |

For example, JWT-based authentication:

java

```java
@GetMapping("/orders")
public ResponseEntity<?> getOrders(
    @RequestHeader("Authorization") String token) {

    // Validate JWT token
    // Extract user information
    // Fetch orders from database

    return ResponseEntity.ok("Orders fetched");
}
```

The application validates each request independently instead of depending on a session stored in local memory.

Note: JWT itself is not automatically secure or stateless in every design. For example, server-side token revocation lists introduce external state.

## 5\. Real-world Kubernetes example

Suppose your application has 3 Order Service Pods.

Stateless vs. Stateful: The “Short-Term Memory” Mistake That Kills Cloud Scaling | by Sharad Bharadwaj | Medium

[isharadbharadwaj.medium.com](<https://isharadbharadwaj.medium.com/stateless-vs-stateful-the-short-term-memory-and-the-secret-to-cloud-scaling-83270a3d04fd?utm_source=chatgpt.com>)

| Scenario | What happens? |
| --- | --- |
| Pod 1 crashes | Pod 2 or Pod 3 handles requests |
| Traffic increases | Kubernetes creates additional Pods |
| Pod restarts | Session data remains in external storage |
| Load balancing | Requests can go to any available Pod |

This is why stateless architecture works very well with Kubernetes.

## 6\. Interview-ready answer

If the interviewer asks, "What is a stateless microservice, and why is it important?"

You can answer:

"A stateless microservice is a service that does not maintain client-specific session state in its local application memory between requests. Instead, required state is stored in external systems like databases or Redis.

It is important because it makes horizontal scaling easier, improves fault tolerance, simplifies load balancing, and allows Kubernetes to create or terminate Pods without affecting user sessions.

For example, in Spring Boot, we can use JWT for authentication and Redis or a database for storing shared state."

## 7\. Important interview follow-up

Question: If a microservice is stateless, does that mean it cannot use a database?

Correct conceptNo. A stateless microservice can absolutely use a database.

The difference is:

- Stateless: Does not depend on local in-memory session state between requests.
- Stateful: Maintains state that subsequent requests depend on, often in local memory or another persistent state mechanism.

Remember: Stateless does not mean the application has no data. It means the application does not rely on its own local memory to remember client state between requests.

---

To calculate how many instances (Pods) are needed for a microservice, we estimate the application's workload and determine how much traffic one instance can handle while meeting performance requirements.

The most important factors are:

Expected incoming requests per second (RPS).

Requests per second one Pod can handle.

CPU and memory utilization.

Average response time and latency targets.

Expected traffic spikes.

Required availability and redundancy.

1. Basic formula
The simplest formula is:

Number of Pods=Total Incoming RPSCapacity per Pod\text{Number of Pods} = \frac{\text{Total Incoming RPS}} {\text{Capacity per Pod}}
Then account for a safety margin and target utilization.

N=⌈λ×SC×U⌉N = \left\lceil \frac{\lambda \times S} {C \times U} \right\rceil
Where:

NN = Required number of Pods.

λ\lambda = Incoming requests per second.

SS = Safety factor.

CC = Maximum tested RPS per Pod.

UU = Target utilization (e.g. 0.70).

2. Real-world example
Suppose you have an Order Service.

Requirements:

Incoming traffic = 10,000 requests/second.

One Pod handles = 500 requests/second at acceptable latency.

Target utilization = 70%.

Safety factor = 1.2 (20% additional capacity).

Calculation:

N=⌈10000×1.2500×0.70⌉N = \left\lceil \frac{10000 \times 1.2}{500 \times 0.70} \right\rceil
N=⌈34.28⌉N = \lceil 34.28 \rceil
35 Pods required
So, you should provision approximately 35 Pods under these assumptions.

3. Calculate instances based on CPU utilization
In Kubernetes, you can also estimate Pods based on CPU.

Suppose:

Each Pod uses 500m CPU at normal workload.

Expected total CPU demand is 10 cores.

Target CPU utilization is 70%.

If each Pod has a CPU request of 1 core:

N=101×0.70N = \frac{10}{1 \times 0.70}
N=14.28≈15 PodsN = 14.28 \approx 15 \text{ Pods}
So, approximately 15 Pods are needed to handle the expected CPU workload.

4. How Kubernetes calculates the number of Pods
Kubernetes Horizontal Pod Autoscaler (HPA) uses a formula like this:

Desired Replicas=⌈Current Replicas×Current MetricTarget Metric⌉\text{Desired Replicas} = \left\lceil \text{Current Replicas} \times \frac{\text{Current Metric}} {\text{Target Metric}} \right\rceil
Example:

Current Pods = 5.

Current CPU utilization = 90%.

Target CPU utilization = 60%.

N=⌈5×9060⌉N = \left\lceil 5 \times \frac{90}{60} \right\rceil
N=8N = 8
8 desired Pods
Kubernetes will try to increase the number of Pods from 5 to 8.

5. How to configure this in Kubernetes
yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 3
  maxReplicas: 50
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
Here:

Minimum Pods = 3.

Maximum Pods = 50.

Target CPU utilization = 70%.

Kubernetes automatically adjusts the number of Pods based on CPU utilization.

6. Important: Don't calculate instances using CPU alone
In real production applications, you should consider multiple metrics.

Metric

What to consider

CPU

Processing capacity

Memory

Memory consumption per Pod

RPS

Requests handled per second

Latency

Response time

Database

Connection and query capacity

Network

Incoming and outgoing traffic

Availability

Extra capacity for failures

For example, even if CPU utilization is only 30%, the application might be waiting for database connections.

In that situation, adding more Pods might not improve throughput.

A good production approach is to calculate capacity using load testing, validate CPU and memory requirements, and check database capacity before deciding the final replica count.

7. Interview-ready answer
If an interviewer asks, "How do you calculate how many instances are required?", you can say:

"I first identify the expected incoming traffic and determine how many requests one instance can handle through load testing while maintaining acceptable response times.

Then I calculate the required instances using incoming RPS divided by per-instance capacity, accounting for target utilization and additional safety capacity.

I also consider CPU, memory, database connections, and availability requirements.

In Kubernetes, I configure HPA with minimum and maximum replicas and use CPU, memory, or custom metrics to scale automatically."

8. Test your understanding
Interview question:

Your application receives 8,000 requests per second. One Pod can handle 400 requests per second, and you want to maintain 80% utilization.

How many Pods do you need?

10 Pods
20 20 Pods
25 Pods
30 Pods
Submit answer 

---

Firoz Khan <mr.firozkhan1980@gmail.com>
Mon, Nov 9, 6:01 AM
to me

Absolutely\! Let's prepare real-world, scenario-based Microservices + Kubernetes interview questions with answers, focusing on the kind of problems asked in mid-level and senior Java/Spring Boot developer interviews.

I'll include practical production scenarios, troubleshooting approaches, architecture decisions, and interview-ready answers.

# Microservices & Kubernetes: Scenario-Based Interview Questions

## 1. Scaling and Performance Scenarios

### Q1. Your microservice receives 10,000 requests per second. How would you handle this traffic?

Answer:

I would follow these steps:

1. Deploy multiple instances of the microservice using Kubernetes.
2. Configure Horizontal Pod Autoscaler (HPA).
3. Use a load balancer to distribute incoming traffic.
4. Implement Redis caching to reduce database calls.
5. Optimize database queries and connection pooling.
6. Use Prometheus and Grafana to monitor performance.

Important: I would first perform load testing to identify the maximum requests per second one Pod can handle.

### Q2. Your service scales from 5 Pods to 20 Pods, but throughput does not improve. Why?

Answer:

Possible reasons include:

- Database bottleneck.
- Connection pool exhaustion.
- CPU throttling.
- Thread pool limitations.
- External API rate limits.
- Network bottlenecks.
- Database lock contention.

I would monitor application metrics, database performance, and connection pool utilization to identify the bottleneck.

### Q3. Your application has 20 Pods, but CPU utilization is only 20%. However, response time is very high. How would you troubleshoot?

Answer:

Low CPU utilization with high latency often indicates that requests are waiting for something.

I would investigate:

- Slow database queries.
- Database connection pool exhaustion.
- External API response times.
- Thread pool exhaustion.
- Lock contention.
- Network latency.

I would use distributed tracing with tools such as Jaeger or OpenTelemetry to identify where requests are spending time.

### Q4. How do you decide the minimum and maximum number of Pods?

Answer:

I consider:

- Expected traffic.
- Requests per second per Pod.
- CPU and memory requirements.
- Load testing results.
- Traffic spikes.
- Availability requirements.

For example, if 10 Pods are required during normal traffic, I might configure:

yaml

```yaml
minReplicas: 5
maxReplicas: 30
```

The actual values should be based on load testing and failure-capacity requirements.

## 2. Database and Data Management Scenarios

### Q5. Your microservice has 20 Pods, and all Pods connect to a single database. The database reaches its maximum connection limit. What would you do?

Answer:

I would:

1. Configure HikariCP connection pooling.
2. Reduce unnecessary database connections.
3. Optimize SQL queries.
4. Introduce Redis caching.
5. Add read replicas for read-heavy workloads.
6. Monitor total connections across all Pods.

For example:

If each Pod allows 20 connections:

$$
20 \times 20 = 400
$$

The application could potentially create 400 database connections.

If the database supports only 200 connections, this configuration can cause connection failures.

I would adjust the pool size according to the database capacity and workload.

### Q6. Your application is experiencing slow database queries. How would you improve performance?

Answer:

I would:

- Analyze slow query logs.
- Create appropriate database indexes.
- Avoid unnecessary joins.
- Resolve N+1 query problems.
- Implement pagination.
- Use query execution plans.
- Introduce caching for frequently accessed data.

### Q7. Two users update the same order simultaneously. How do you prevent data inconsistency?

Answer:

I would use concurrency-control mechanisms.

Common approaches:

- Optimistic locking using a version column.
- Pessimistic locking using database locks.
- Proper transaction management.

Example using Spring Data JPA:

java

```java
@Version
private Long version;
```

If two transactions update the same record, optimistic locking helps prevent one update from silently overwriting the other.

### Q8. Your application saves an order successfully, but payment processing fails. How do you handle this?

Answer:

I would use the Saga pattern.

The order and payment operations are separate transactions.

For example:

1. Order Service creates an order with PENDING status.
2. Payment Service processes payment.
3. If payment succeeds, order status becomes CONFIRMED.
4. If payment fails, a compensating transaction cancels the order.

This helps maintain consistency across distributed services.

Cloud-native data patterns - .NET | Microsoft Learn

[learn.microsoft.com](<https://learn.microsoft.com/en-us/dotnet/architecture/cloud-native/distributed-data?utm_source=chatgpt.com>)

## 3. Kubernetes and Deployment Scenarios

### Q9. One of your Kubernetes Pods crashes in production. What happens?

Answer:

If the Pod is managed by a Deployment, Kubernetes detects that the actual number of Pods is below the desired replica count.

The ReplicaSet creates a replacement Pod.

I would investigate:

bash

```bash
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

Possible reasons:

- OutOfMemoryError.
- Application exception.
- Failed health checks.
- Resource limits.
- Container startup failure.

### Q10. Your application works locally but fails after deployment to Kubernetes. What would you check?

Answer:

I would investigate:

1. Environment variables.
2. ConfigMaps and Secrets.
3. Container image configuration.
4. Application port.
5. Service configuration.
6. Network policies.
7. Database connectivity.
8. Resource limits.

I would also check:

bash

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get events
```

### Q11. Your application takes 60 seconds to start. Kubernetes keeps restarting it. How would you fix this?

Answer:

I would configure appropriate Kubernetes probes.

- Startup Probe: Gives the application sufficient time to start.
- Liveness Probe: Checks whether the application is alive.
- Readiness Probe: Checks whether the application is ready to receive traffic.

Example:

yaml

```yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  failureThreshold: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  periodSeconds: 10
```

The startup probe prevents liveness and readiness checks from interfering while the application is starting.

### Q12. You need to deploy a new version without downtime. How would you do it?

Answer:

I would use Kubernetes Rolling Updates.

For example:

yaml

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Kubernetes creates new Pods before terminating old ones, subject to available cluster resources and readiness checks.

I would also configure:

- Readiness probes.
- Graceful shutdown.
- Appropriate termination grace periods.
- Backward-compatible database changes.

## 4. Microservices Communication Scenarios

### Q13. Service A calls Service B, but Service B is unavailable. How do you handle this?

Answer:

I would implement:

- Timeout.
- Retry with exponential backoff.
- Circuit Breaker.
- Fallback mechanism.

For example, using Resilience4j:

java

```java
@CircuitBreaker(
    name = "paymentService",
    fallbackMethod = "paymentFallback"
)
public String processPayment() {
    return paymentClient.process();
}
```

If Payment Service continuously fails, the circuit breaker prevents repeated calls and allows the system to recover.

### Q14. Your microservice receives duplicate requests. How do you prevent duplicate processing?

Answer:

I would implement idempotency.

For example, when creating a payment, the client sends an idempotency key.

The service stores that key and its result.

If the same request arrives again, the service returns the existing result instead of processing the payment again.

This is particularly important for payment and order operations.

### Q15. Your application has 10 microservices. How do you trace a request across all services?

Answer:

I would implement distributed tracing using OpenTelemetry.

Each request carries a trace ID across services.

For example:

text

```text
API Gateway
    |
    v
Order Service
    |
    v
Payment Service
    |
    v
Inventory Service
```

With distributed tracing, I can identify:

- Which service is slow.
- Where failures occur.
- How much time each service consumes.
- Which downstream dependency is causing latency.

Tools include Jaeger, Zipkin, and Grafana Tempo.

## 5\. Architecture and Design Scenarios

### Q16. Your monolithic application is becoming difficult to maintain. How would you migrate it to microservices?

Answer:

I would follow the Strangler Pattern.

1. Identify business capabilities.
2. Separate modules into independent services.
3. Extract one service at a time.
4. Route relevant requests to the new service.
5. Gradually reduce functionality in the monolith.
6. Monitor and validate each migration.

I would avoid migrating everything at once because that increases deployment and operational risk.

### Q17. Two microservices need to share data. Should they use the same database?

Answer:

Ideally, each microservice should own its own data.

For example:

- Order Service → Order Database.
- Payment Service → Payment Database.
- Inventory Service → Inventory Database.

They should communicate through APIs or messaging rather than directly accessing each other's database tables.

This reduces coupling and allows independent evolution.

### Q18. One microservice is producing Kafka messages faster than another service can consume them. What would you do?

Answer:

I would investigate Kafka consumer lag.

Possible solutions:

- Increase consumer instances.
- Increase partitions when appropriate.
- Optimize consumer processing.
- Batch message processing.
- Implement backpressure.
- Monitor consumer lag.

I would also check whether the downstream database is the actual bottleneck before increasing consumers.

# 6\. Important scenario-based questions to practice

These are additional questions worth preparing for interviews.

| No. | Interview question | Main concept |
| --- | --- | --- |
| 19 | What happens if Redis goes down? | Cache resilience |
| 20 | How do you prevent cascading failures? | Circuit breaker |
| 21 | How do you handle distributed transactions? | Saga pattern |
| 22 | How do you ensure Kafka messages aren't lost? | Durability |
| 23 | How do you handle out-of-order Kafka events? | Event ordering |
| 24 | How do you secure communication between services? | OAuth2, mTLS |
| 25 | How do you manage API versioning? | Backward compatibility |
| 26 | How do you handle a sudden traffic spike? | Autoscaling |
| 27 | What happens if Kubernetes nodes fail? | High availability |
| 28 | How do you debug memory leaks? | Heap dump, profiling |
| 29 | How do you handle graceful shutdown? | Lifecycle management |
| 30 | How do you ensure eventual consistency? | Event-driven architecture |

# 7\. Let's practice like a real interview

Instead of just reading answers, I recommend practicing one scenario at a time.

I'll ask you a question, you answer it, and I'll evaluate your answer like a technical interviewer.

Mock interview

Intermediate

Question 1 of 5 · Scaling and performance

Your Order Service has 10 Pods. Suddenly, traffic increases 10 times. HPA scales to 30 Pods, but response time increases from 200 ms to 5 seconds. How would you troubleshoot this?

 Submit my answer for evaluation Previous Next question

My recommendation: Focus particularly on Kubernetes scaling, database bottlenecks, Kafka, Resilience4j, distributed transactions, and production troubleshooting. These topics help demonstrate practical microservices experience rather than just theoretical knowledge.
