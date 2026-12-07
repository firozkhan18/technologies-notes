CompletableFuture in Java – In-Depth Explanation with Real-Time Scenarios
CompletableFuture is one of the most important concepts in Java concurrency and asynchronous programming, especially when working with Spring Boot, microservices, REST APIs, and high-performance applications.

If you understand CompletableFuture properly, you can build applications that execute multiple independent operations simultaneously instead of waiting for each operation to finish sequentially.

Let's understand it from basics to advanced concepts, with practical Java code and real-world scenarios.

1. What is CompletableFuture?
CompletableFuture is a class introduced in Java 8 under:

java
import java.util.concurrent.CompletableFuture;
It represents a result that may become available in the future.

In simple terms:

You submit a task for execution.

The task executes asynchronously.

Your main thread does not necessarily need to wait.

Once the task completes, you can process its result.

You can chain multiple asynchronous operations together.

Real-world example:

Imagine you are booking a flight ticket through an application.

To display the booking confirmation page, your application needs to:

Fetch flight details.

Fetch passenger details.

Fetch payment details.

Fetch hotel recommendations.

If these operations are independent, why should you execute them one after another?

You can execute all four simultaneously using CompletableFuture.

2. Why do we need CompletableFuture?
First, let's understand the problem with traditional synchronous programming.

Scenario: E-commerce product details API
Suppose your product details API needs to call three different services:

Product Service – 2 seconds

Inventory Service – 3 seconds

Review Service – 2 seconds

Approach 1: Synchronous execution

java
public ProductResponse getProductDetails(Long productId) {

    Product product = productService.getProduct(productId);

    Inventory inventory =
            inventoryService.getInventory(productId);

    List<Review> reviews =
            reviewService.getReviews(productId);

    return new ProductResponse(
        product, inventory, reviews
    );
}
Execution:

Sequential execution

Product Service

2 sec
Inventory Service

3 sec
Review Service

2 sec
Total response time

7 sec
Each service call waits for the previous service to finish.

Approach 2: Asynchronous execution using CompletableFuture
java
public ProductResponse getProductDetails(Long productId) {

    CompletableFuture<Product> productFuture =
        CompletableFuture.supplyAsync(
            () -> productService.getProduct(productId)
        );

    CompletableFuture<Inventory> inventoryFuture =
        CompletableFuture.supplyAsync(
            () -> inventoryService.getInventory(productId)
        );

    CompletableFuture<List<Review>> reviewFuture =
        CompletableFuture.supplyAsync(
            () -> reviewService.getReviews(productId)
        );

    Product product = productFuture.join();
    Inventory inventory = inventoryFuture.join();
    List<Review> reviews = reviewFuture.join();

    return new ProductResponse(product, inventory, reviews);
}
Execution:

Parallel execution

Product Service

2 sec
Inventory Service

3 sec
Review Service

2 sec
Total response time

3 sec
Assuming all three calls start together and have sufficient execution resources.
Here, all three services execute concurrently.

The response time is approximately the duration of the slowest service rather than the sum of all service durations.

Important: CompletableFuture does not automatically make every application faster. It helps when independent operations can run concurrently and your system has sufficient resources.

3. Future vs CompletableFuture
Before Java 8, Java provided the Future interface.

Example:

java
ExecutorService executor =
        Executors.newSingleThreadExecutor();

Future<Integer> future =
        executor.submit(() -> 100);

Integer result = future.get();

System.out.println(result);

executor.shutdown();
The problem with Future:

You cannot easily chain multiple asynchronous operations.

You cannot easily combine multiple futures.

You cannot attach callbacks to process the result.

Exception handling and asynchronous workflows are cumbersome.

get() blocks until the result becomes available.

CompletableFuture solves these problems.

Feature

Future

CompletableFuture

Asynchronous execution

Yes

Yes

Get result

Yes

Yes

Non-blocking callbacks

No built-in support

Yes

Chaining

No

Yes

Combine multiple tasks

Difficult

Yes

Exception handling

Limited

Yes

Manual completion

No

Yes

4. Important methods of CompletableFuture
This is the most important section. Most real-world development revolves around these methods.

4.1 supplyAsync()
Use supplyAsync() when you want to execute an asynchronous operation that returns a result.

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        return "Hello Java";
    });

System.out.println(future.join());
Output:

text
Hello Java
Real-time scenario: Fetch customer information from a database asynchronously.

java
CompletableFuture<Customer> customerFuture =
    CompletableFuture.supplyAsync(() ->
        customerRepository.findById(101L).orElseThrow()
    );
The return type is CompletableFuture<Customer> because the supplier returns a Customer.

4.2 runAsync()
Use runAsync() when you want to execute an operation asynchronously but don't need a return value.

java
CompletableFuture<Void> future =
    CompletableFuture.runAsync(() -> {
        System.out.println("Sending email...");
    });

future.join();
Real-time scenario:

After a customer places an order, send an email notification in the background.

java
CompletableFuture.runAsync(() -> {
    emailService.sendOrderConfirmation(orderId);
});
Difference:

Method

Returns a result?

supplyAsync()

Yes

runAsync()

No (Void)

4.3 thenApply()
Use thenApply() when you want to transform the result of a previous asynchronous operation.

Think of it as the map() operation in Java Streams.

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "java")
        .thenApply(name -> name.toUpperCase());

System.out.println(future.join());
Output:

text
JAVA
Real-time scenario: Fetch customer details and transform them into a customer response DTO.

java
CompletableFuture<CustomerDTO> customerFuture =
    CompletableFuture.supplyAsync(() ->
        customerService.getCustomer(101L)
    ).thenApply(customer -> {
        CustomerDTO dto = new CustomerDTO();
        dto.setId(customer.getId());
        dto.setName(customer.getName());
        return dto;
    });
Execution flow:

supplyAsync()

Fetch customer from database

thenApply()

Convert Customer into CustomerDTO

Final result

CompletableFuture

4.4 thenAccept()
Use thenAccept() when you want to consume a result but don't want to return another result.

java
CompletableFuture<Void> future =
    CompletableFuture.supplyAsync(() -> "Order placed")
        .thenAccept(message -> {
            System.out.println(message);
        });
Output:

text
Order placed
Real-time scenario:

Fetch order details and send them to a notification service.

java
CompletableFuture
    .supplyAsync(() -> orderService.getOrder(101L))
    .thenAccept(order -> notificationService.send(order));
The final future has type CompletableFuture<Void>.

4.5 thenRun()
Use thenRun() when you want to execute an operation after the previous task completes, but you don't need its result.

java
CompletableFuture.supplyAsync(() -> {
    System.out.println("Payment completed");
    return "SUCCESS";
}).thenRun(() -> {
    System.out.println("Order processing started");
});
Output:

text
Payment completed
Order processing started
Real-time scenario:

After payment processing finishes, trigger a workflow to update the order status.

Difference between thenApply, thenAccept and thenRun
Method

Input

Output

thenApply

Previous result

New result

thenAccept

Previous result

Void

thenRun

No previous result

Void

Remember this simple formula:

Apply = Transform.

Accept = Consume.

Run = Execute something.

4.6 thenApply() vs thenApplyAsync()
This is a frequently asked interview question.

thenApply():

java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApply(number -> number * 2);
The continuation may execute on the thread that completes the previous future, or another thread performing completion.

thenApplyAsync():

java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> 10)
        .thenApplyAsync(number -> number * 2);
The continuation is submitted for asynchronous execution using the default asynchronous executor.

You can also specify your own executor:

java
.thenApplyAsync(
    number -> number * 2,
    customExecutor
);
Important: Async does not necessarily mean a new thread for every operation. The executor determines how the task is scheduled. 

Oracle Documentation
+1

5. thenCompose() – Very Important
This is one of the most important methods to understand.

Use thenCompose() when the next operation itself returns a CompletableFuture.

Let's understand with a real-world example.

Scenario: Online banking application

You need to:

Fetch customer information.

Using the customer ID, fetch their bank account details.

The second operation depends on the first.

java
CompletableFuture<Customer> customerFuture =
    CompletableFuture.supplyAsync(() ->
        customerService.getCustomer(101L)
    );

CompletableFuture<Account> accountFuture =
    customerFuture.thenCompose(customer ->
        CompletableFuture.supplyAsync(() ->
            accountService.getAccount(customer.getId())
        )
    );
Here:

First task fetches Customer.

Once Customer is available, the second task starts.

The second task fetches Account.

The final result is CompletableFuture<Account>.

Why not thenApply()?
Consider this:

java
CompletableFuture<CompletableFuture<Account>> result =
    customerFuture.thenApply(customer ->
        CompletableFuture.supplyAsync(() ->
            accountService.getAccount(customer.getId())
        )
    );
Notice the nested future:

CompletableFuture<CompletableFuture<Account>>

This happens because thenApply() wraps the returned CompletableFuture inside another CompletableFuture.

With thenCompose():

java
CompletableFuture<Account> result =
    customerFuture.thenCompose(customer ->
        CompletableFuture.supplyAsync(() ->
            accountService.getAccount(customer.getId())
        )
    );
The nested future is flattened.

thenApply vs thenCompose

thenApply
CompletableFuture

CompletableFuture

Account

Nested future

thenCompose
CompletableFuture

Account

Flattened future

Interview shortcut:

thenApply() = transformation of a value.

thenCompose() = chaining another asynchronous operation.

6. thenCombine() – Combining two independent tasks
Consider a food delivery application.

You need:

Restaurant details.

Delivery partner details.

Both operations are independent.

After fetching both, combine their results into one response.

java
CompletableFuture<Restaurant> restaurantFuture =
    CompletableFuture.supplyAsync(() ->
        restaurantService.getRestaurant(101L)
    );

CompletableFuture<DeliveryPartner> deliveryFuture =
    CompletableFuture.supplyAsync(() ->
        deliveryService.getPartner(201L)
    );

CompletableFuture<DeliveryResponse> responseFuture =
    restaurantFuture.thenCombine(
        deliveryFuture,
        (restaurant, delivery) ->
            new DeliveryResponse(restaurant, delivery)
    );
Here, thenCombine() waits for both successful results and combines them.

Real-time execution flow
Restaurant API

Independent task 1

Delivery API

Independent task 2

thenCombine()

Combine both results

DeliveryResponse

7. allOf() – Wait for multiple tasks
Suppose you have five independent operations:

Fetch user.

Fetch orders.

Fetch payments.

Fetch addresses.

Fetch loyalty points.

You want to proceed only after all five operations finish.

Use CompletableFuture.allOf().

java
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(() -> userService.getUser());

CompletableFuture<List<Order>> ordersFuture =
    CompletableFuture.supplyAsync(() -> orderService.getOrders());

CompletableFuture<List<Payment>> paymentFuture =
    CompletableFuture.supplyAsync(() -> paymentService.getPayments());

CompletableFuture<List<Address>> addressFuture =
    CompletableFuture.supplyAsync(() -> addressService.getAddresses());

CompletableFuture<Integer> pointsFuture =
    CompletableFuture.supplyAsync(() -> loyaltyService.getPoints());

CompletableFuture<Void> allFuture =
    CompletableFuture.allOf(
        userFuture,
        ordersFuture,
        paymentFuture,
        addressFuture,
        pointsFuture
    );

allFuture.join();

User user = userFuture.join();
List<Order> orders = ordersFuture.join();
List<Payment> payments = paymentFuture.join();
List<Address> addresses = addressFuture.join();
Integer points = pointsFuture.join();
Important points:

allOf() returns CompletableFuture<Void>.

It waits for all supplied futures to complete.

It does not automatically collect their individual results.

You retrieve results from the original futures.

If one of the tasks fails, the combined future completes exceptionally, but the other tasks are not automatically cancelled. 

Oracle Documentation

8. anyOf() – Wait for any one task to complete
Suppose your application calls multiple payment gateway providers to obtain a response.

Payment Gateway A

Payment Gateway B

Payment Gateway C

You want to proceed with the first successful response.

You can use anyOf().

java
CompletableFuture<String> gatewayA =
    CompletableFuture.supplyAsync(() -> "Response from A");

CompletableFuture<String> gatewayB =
    CompletableFuture.supplyAsync(() -> "Response from B");

CompletableFuture<String> gatewayC =
    CompletableFuture.supplyAsync(() -> "Response from C");

CompletableFuture<Object> result =
    CompletableFuture.anyOf(
        gatewayA,
        gatewayB,
        gatewayC
    );

System.out.println(result.join());
anyOf() completes when any supplied future completes, whether normally or exceptionally.

Note that anyOf() does not guarantee the first successful result. For a first-successful strategy, you need additional failure-handling logic.

allOf() vs anyOf()
allOf()

anyOf()

Waits for all futures

Waits for any future

Returns Void

Returns Object

Useful for dashboards

Useful for racing alternative providers

Does not collect results

Returns one completed result

9. Exception handling in CompletableFuture
This is extremely important in production applications.

Imagine an e-commerce application calling an inventory service.

What happens if the inventory service is unavailable?

Your application should not crash unexpectedly. You should handle the exception and decide what response to return.

CompletableFuture provides three particularly useful methods:

9.1 exceptionally()
Use exceptionally() to provide a fallback value when an earlier stage fails.

java
CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(() -> {
        if (true) {
            throw new RuntimeException("Service unavailable");
        }

        return 100;
    }).exceptionally(ex -> {
        System.out.println("Error: " + ex.getMessage());
        return 0;
    });

System.out.println(future.join());
Output:

text
Error: java.lang.RuntimeException: Service unavailable
0
Real-time scenario: Inventory service is unavailable, so return an unknown or fallback inventory status rather than failing the entire page.

Be careful: returning zero inventory means something different from unknown inventory. Use a suitable fallback representation in real applications.

9.2 handle()
Use handle() when you want to process both success and failure cases.

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        return "Payment successful";
    }).handle((result, exception) -> {

        if (exception != null) {
            return "Payment failed";
        }

        return result;
    });

System.out.println(future.join());
It receives two arguments:

result – successful result.

exception – exception if the preceding stage failed.

Real-time scenario: Payment processing API.

java
CompletableFuture<String> paymentFuture =
    CompletableFuture.supplyAsync(() ->
        paymentService.processPayment()
    ).handle((result, exception) -> {

        if (exception != null) {
            return "PAYMENT_FAILED";
        }

        return "PAYMENT_SUCCESS";
    });
9.3 whenComplete()
Use whenComplete() when you want to perform an action after completion, usually for logging, monitoring, or auditing, without intentionally changing the successful result.

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Order completed")
        .whenComplete((result, exception) -> {

            if (exception != null) {
                System.out.println("Error occurred");
            } else {
                System.out.println("Result: " + result);
            }
        });
Real-time scenario:

Log every payment API response, whether successful or unsuccessful.

Difference between exceptionally(), handle() and whenComplete()
Method

Executes on success?

Executes on failure?

Purpose

exceptionally

No

Yes

Recover from error

handle

Yes

Yes

Transform result or recover

whenComplete

Yes

Yes

Observe/log completion

Remember:

exceptionally() = Recovery.

handle() = Transformation and recovery.

whenComplete() = Monitoring and logging.

10. get() vs join()
Both methods wait for the result of a CompletableFuture.

However, there is an important difference.

Using get():

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Hello");

String result = future.get();
get() throws checked exceptions:

InterruptedException

ExecutionException

Using join():

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> "Hello");

String result = future.join();
join() throws an unchecked CompletionException when the computation fails.

get()

join()

Blocks for result

Blocks for result

Checked exceptions

Unchecked CompletionException

Supports timed waiting

No timeout parameter

Inherited from Future

Defined by CompletableFuture

Production tip: Don't call get() or join() immediately after every asynchronous call. Doing so can eliminate the performance benefit of parallel execution.

11. Custom Thread Pool with CompletableFuture
This is a very important concept for Spring Boot applications.

By default, asynchronous CompletableFuture methods without an explicit executor use the ForkJoinPool.commonPool().

For production applications, you should consider defining a custom executor, especially for blocking I/O operations such as database calls and external REST API calls. 

Oracle Documentation

Example:

java
ExecutorService executor =
    Executors.newFixedThreadPool(10);

CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {

        return "Fetching customer data";

    }, executor);

System.out.println(future.join());

executor.shutdown();
Here:

newFixedThreadPool(10) creates a pool with ten worker threads.

Tasks are submitted to that pool.

You control the executor used for the operation.

Why do we need a custom thread pool?
Imagine your application receives 1,000 requests.

Each request calls three external services.

If you don't manage concurrency properly, too many blocking tasks can consume threads and other resources.

A custom executor lets you configure:

Thread pool size.

Queue capacity.

Thread names.

Rejection policy.

Shutdown behavior.

For production, prefer a properly configured ThreadPoolExecutor or a Spring-managed ThreadPoolTaskExecutor with an explicit queue capacity and rejection policy.

12. Real-Time Spring Boot Scenario – Complete Example
Now let's implement a practical use case.

Requirement: Product Dashboard API

When a user opens a product details page, the application needs:

Product details from Product Service.

Inventory from Inventory Service.

Reviews from Review Service.

Pricing from Pricing Service.

All four services are independent.

We want to call them concurrently and return a combined response.

Step 1: Configure Executor
java
@Configuration
public class AsyncConfig {

    @Bean(name = "productExecutor")
    public Executor productExecutor() {

        ThreadPoolTaskExecutor executor =
            new ThreadPoolTaskExecutor();

        executor.setCorePoolSize(10);
        executor.setMaxPoolSize(20);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("product-");

        executor.initialize();

        return executor;
    }
}
Step 2: Create Service
java
@Service
public class ProductDashboardService {

    @Autowired
    private ProductService productService;

    @Autowired
    private InventoryService inventoryService;

    @Autowired
    private ReviewService reviewService;

    @Autowired
    private PricingService pricingService;

    @Autowired
    @Qualifier("productExecutor")
    private Executor productExecutor;

    public CompletableFuture<Product> getProduct(Long id) {

        return CompletableFuture.supplyAsync(
            () -> productService.getProduct(id),
            productExecutor
        );
    }

    public CompletableFuture<Inventory> getInventory(Long id) {

        return CompletableFuture.supplyAsync(
            () -> inventoryService.getInventory(id),
            productExecutor
        );
    }

    public CompletableFuture<List<Review>> getReviews(Long id) {

        return CompletableFuture.supplyAsync(
            () -> reviewService.getReviews(id),
            productExecutor
        );
    }

    public CompletableFuture<Price> getPrice(Long id) {

        return CompletableFuture.supplyAsync(
            () -> pricingService.getPrice(id),
            productExecutor
        );
    }
}
Step 3: Combine all services
java
public CompletableFuture<ProductDashboardResponse>
getDashboard(Long productId) {

    CompletableFuture<Product> product =
        getProduct(productId);

    CompletableFuture<Inventory> inventory =
        getInventory(productId);

    CompletableFuture<List<Review>> reviews =
        getReviews(productId);

    CompletableFuture<Price> price =
        getPrice(productId);

    return CompletableFuture.allOf(
        product, inventory, reviews, price
    ).thenApply(ignored -> {

        return new ProductDashboardResponse(
            product.join(),
            inventory.join(),
            reviews.join(),
            price.join()
        );
    });
}
Step 4: Create Controller
java
@RestController
@RequestMapping("/products")
public class ProductController {

    @Autowired
    private ProductDashboardService dashboardService;

    @GetMapping("/{id}/dashboard")
    public CompletableFuture<ProductDashboardResponse>
    getDashboard(@PathVariable Long id) {

        return dashboardService.getDashboard(id);
    }
}
Now your API can return a CompletableFuture directly.

Spring MVC supports asynchronous request processing for this type of return value.

What happens internally?

Client sends HTTP request

GET /products/101/dashboard

Spring Controller

Invokes dashboard service

Custom Thread Pool

Submits four independent tasks

Product API

Inventory API

Review API

Pricing API

allOf()

Wait for all four operations

Build ProductDashboardResponse

HTTP response to client

Notice that Spring MVC can release the original servlet request thread while the asynchronous work is in progress, then resume response processing when the future completes.

This is different from making your application entirely non-blocking: the worker threads may still block while waiting for database or HTTP responses.

13. Timeout handling in CompletableFuture
Consider a real-time scenario:

Your application calls an external shipping service to calculate delivery charges.

Normally, the service responds within 2 seconds. But sometimes it takes 15 seconds.

You don't want your API to wait indefinitely.

Java provides two useful methods.

orTimeout()
Completes the future exceptionally if it does not finish within the specified time.

java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {

        // Simulate slow API
        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new Runtime

