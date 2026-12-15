Saga Pattern in Microservices – Real-world E-commerce Example

The Saga Pattern is used to manage a business transaction that involves multiple microservices, where each service has its own database.

It helps maintain business consistency when one service succeeds but another service fails.

Let's understand it with a real-world example: A customer places an order, payment succeeds, but inventory reservation fails.

1. The real-world scenario

Imagine a customer purchases a laptop for ₹50,000.

Three microservices are involved:

- Order Service
- Payment Service
- Inventory Service

Each service has its own database.

E-commerce order workflow

Order Service

Creates order: PENDING

Payment Service

Payment successful₹50,000 deducted

Inventory Service

Reservation failedLaptop out of stock

Compensation: Refund Payment

Payment Service reverses the charge

Order Service

Order cancelledCustomer receives cancellation notification

The important point:

Payment succeeded, but inventory failed.

We cannot simply leave the customer with deducted money and no order.

We need to execute a compensating transaction.

That is exactly where the Saga Pattern is useful.

2. What is a Saga Pattern?

A Saga is a sequence of local transactions performed across multiple microservices.

Each service:

1. Performs its own database transaction.
2. Publishes or returns the result.
3. Triggers the next transaction.

If a later transaction fails, the system executes compensating transactions to undo the business effects of previously completed transactions.

For example:

Step | Service | Action | Result
1 | Order | Create order | Success
2 | Payment | Deduct payment | Success
3 | Inventory | Reserve stock | Failed
4 | Payment | Refund money | Success
5 | Order | Cancel order | Success

Notice that compensation does not literally roll back the database transaction. It performs a new business operation to reverse its effect.

3. Two types of Saga Pattern

There are two major approaches.

A. Choreography-based Saga

In choreography, there is no central coordinator.

Each microservice listens for events and publishes the next event.

Data Management Patterns for Microservice Architectures. | by Harish Balakrishnar | Medium

medium.com (https://medium.com/%40bharishx/data-management-patterns-for-microservice-architectures-7045bbd9e053?utm_source=chatgpt.com)

Example workflow:

1. Order Service creates an order and publishes OrderCreated.
2. Payment Service listens to OrderCreated.
3. Payment Service processes payment and publishes PaymentCompleted.
4. Inventory Service listens to PaymentCompleted.
5. Inventory Service fails to reserve stock and publishes InventoryReservationFailed.
6. Payment Service listens to the failure event and refunds the payment.
7. Order Service listens to the failure event and cancels the order.

Example events:

json

{
    "eventType": "OrderCreated",
    "orderId": 101,
    "amount": 50000
}

json

{
    "eventType": "PaymentCompleted",
    "orderId": 101,
    "paymentId": 501
}

json

{
    "eventType": "InventoryReservationFailed",
    "orderId": 101,
    "reason": "Out of stock"
}

Advantages:

- Loose coupling.
- No central coordinator.
- Good for relatively simple event-driven workflows.

Disadvantages:

- Difficult to understand when many services participate.
- Event dependencies become complicated.
- Debugging distributed workflows can be challenging.

B. Orchestration-based Saga

In orchestration, one central component controls the complete workflow.

This component is called the Saga Orchestrator.

Data Management Patterns for Microservice Architectures. | by Harish Balakrishnar | Medium

medium.com (https://medium.com/%40bharishx/data-management-patterns-for-microservice-architectures-7045bbd9e053?utm_source=chatgpt.com)

The orchestrator decides which service to call next.

Example:

1. Orchestrator tells Order Service to create an order.
2. Orchestrator tells Payment Service to process payment.
3. Orchestrator tells Inventory Service to reserve stock.
4. Inventory Service returns failure.
5. Orchestrator tells Payment Service to refund money.
6. Orchestrator tells Order Service to cancel the order.

Advantages:

- Centralized workflow management.
- Easier to understand complex business processes.
- Easier to track transaction status.
- Compensation logic is easier to organize.

Disadvantages:

- Orchestrator adds complexity.
- It needs reliable persistence and recovery.
- It can become a bottleneck if poorly designed.

4. Choreography vs Orchestration

Feature | Choreography | Orchestration
Coordinator | No | Yes
Communication | Events | Commands and responses/events
Workflow control | Distributed | Centralized
Complexity | Harder as workflow grows | Easier to visualize
Best for | Simple workflows | Complex workflows

For a complex e-commerce order process, I would generally prefer orchestration because the workflow and compensation steps are easier to manage centrally.

5. Complete Saga execution flow

Let's look at what happens in both success and failure scenarios.

Scenario A: Everything succeeds

1. Order Service → Create order (PENDING)
2. Payment Service → Payment successful
3. Inventory Service → Stock reserved
4. Order Service → Update status (CONFIRMED)
5. Notification Service → Send confirmation email

Final status: ORDER CONFIRMEDScenario B: Inventory fails

1. Order Service → Create order (PENDING)
2. Payment Service → Payment successful
3. Inventory Service → Reservation failed
4. Payment Service → Refund payment
5. Order Service → Update status (CANCELLED)
6. Notification Service → Notify customer

Final status: ORDER CANCELLED

6. How would you implement Saga using Spring Boot and Kafka?

A simplified orchestration architecture could look like this:

text

order-service
     |
     v
saga-orchestrator
     |
     |----> payment-service
     |           |
     |           v
     |       Payment Success
     |
     |----> inventory-service
     |           |
     |           v
     |       Reservation Failed
     |
     |----> payment-service
     |           |
     |           v
     |       Refund Payment
     |
     |----> order-service
                 |
                 v
             Cancel Order

Example orchestrator logic:

java

@Service
public class OrderSagaOrchestrator {

    public void executeSaga(Long orderId) {

        try {

            // Step 1: Process payment
            paymentService.processPayment(orderId);

            // Step 2: Reserve inventory
            inventoryService.reserveStock(orderId);

            // Step 3: Confirm order
            orderService.confirmOrder(orderId);

        } catch (Exception exception) {

            // Compensation 1: Refund payment
            paymentService.refundPayment(orderId);

            // Compensation 2: Cancel order
            orderService.cancelOrder(orderId);
        }
    }
}

This is illustrative synchronous orchestration logic, not production-ready Saga code. In a real implementation, the orchestrator must persist its state and each step's outcome, handle timeouts and duplicate messages, and resume safely after a crash.

For production, I would use:

- Kafka for asynchronous communication.
- A persistent Saga state machine.
- Idempotency keys for payment and inventory operations.
- Retry with exponential backoff.
- Dead-letter queues for messages that cannot be processed.
- Compensation handling for failed transactions.

Also, compensation itself can fail. For example, a refund provider may be unavailable. In that case, the Saga should remain in a state such as REFUND_PENDING and retry or escalate rather than incorrectly marking the transaction fully compensated.

7. Important Saga states

A typical order workflow might use these states:

Status | Meaning
PENDING | Order created
PAYMENT_PROCESSING | Payment in progress
PAYMENT_COMPLETED | Payment successful
INVENTORY_RESERVED | Stock reserved
CONFIRMED | Order completed
COMPENSATING | Reversing completed operations
REFUND_PENDING | Refund still pending
CANCELLED | Order cancelled and compensation completed

8. When should you use Saga?

Use Saga when:

- A business transaction spans multiple microservices.
- Each microservice owns its own database.
- You cannot use a single ACID database transaction across all services.
- You need to recover from partial failures.
- You need compensating business operations.

Examples include:

- E-commerce order processing.
- Travel booking (flight + hotel).
- Banking transfers between services.
- Loan approval workflows.
- Insurance claim processing.

9. Interview-ready answer

If an interviewer asks, "Explain the Saga Pattern with a real-world example", you can say:

"The Saga Pattern manages distributed transactions across multiple microservices without using a single distributed database transaction.

For example, when a customer places an order, Order Service creates the order, Payment Service processes payment, and Inventory Service reserves stock.

Suppose payment succeeds but inventory reservation fails. We cannot simply roll back the payment database transaction. Instead, we execute a compensating transaction by refunding the customer and cancelling the order.

There are two approaches: choreography, where services communicate through events, and orchestration, where a central Saga orchestrator controls the workflow.

For complex e-commerce workflows, I would generally prefer orchestration because it makes transaction states, failure handling, and compensation easier to manage."

Remember this important distinction:

- Normal database transaction → Rollback.
- Saga transaction → Compensating transaction.

Saga does not guarantee that all services execute atomically. It provides eventual business consistency.

10. Test your understanding

Saga Pattern – Interview Quiz

1. Payment succeeds, but inventory reservation fails. What should happen?

Delete payment database record

Execute payment refund as compensation

Ignore inventory failure

2. Who controls the workflow in orchestration-based Saga?

Kafka broker

Saga Orchestrator

Database

3. Does Saga provide a single ACID transaction across all microservices?

Yes

No, it provides eventual consistency

Only with Kafka

Submit answers
