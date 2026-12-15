Preventing Duplicate Payments – Idempotency in Microservices

The standard solution is Idempotency Keys.

In a payment system, the same API request may arrive multiple times because of:

- Customer double-clicking the Pay button.
- Network timeout.
- Client retrying the request.
- API Gateway retrying a request.
- Payment Service processing a message more than once.

We must ensure that the customer is charged only once, even if the same payment request is received multiple times.

Let's understand with a real-world example.

1. Real-world scenario

A customer purchases a laptop worth ₹50,000.

The frontend sends:

http

POST /api/payments

json

{
  "orderId": 101,
  "amount": 50000,
  "currency": "INR"
}

Payment Service processes the request successfully.

But the network times out before the response reaches the customer.

The frontend assumes payment failed and retries.

Without protection:

Customer

Clicks Pay

Request 1

₹50,000 charged

Request 2

₹50,000 charged again

Total charged: ₹1,00,000

This is a serious financial problem.

2. Solution: Idempotency Key

The frontend generates a unique key for each logical payment operation.

Example:

http

POST /api/payments
Idempotency-Key: payment-order-101

Request body:

json

{
  "orderId": 101,
  "amount": 50000,
  "currency": "INR"
}

If the customer retries the same payment, the frontend sends the same idempotency key.

http

POST /api/payments
Idempotency-Key: payment-order-101

Payment Service checks whether this key has already been processed.

- If new → Process payment.
- If already completed → Return the previous result.
- If currently processing → Return an in-progress response.

Payment API

Receives request with Idempotency-Key

Check Payment DB

Does this key already exist?

New keyProcess payment

Existing keyReturn saved result

3. Database design

Create a payments table.

Column | Purpose
id | Payment ID
idempotency_key | Unique request key
order_id | Order ID
amount | Payment amount
status | Payment status
response | Saved payment response

Example SQL:

sql

CREATE TABLE payments (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    idempotency_key VARCHAR(100) NOT NULL UNIQUE,
    order_id BIGINT NOT NULL,
    amount DECIMAL(12,2) NOT NULL,
    status VARCHAR(30) NOT NULL,
    response TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

The most important part is:

sql

UNIQUE (idempotency_key)

Why?

Suppose two identical requests arrive simultaneously.

Both requests might check the database and find no existing payment.

Without a database uniqueness constraint, both could create payments.

The unique constraint ensures that only one request can claim that idempotency key.

4. Spring Boot implementation

Step 1: Payment Entity

java

@Entity
@Table(
    name = "payments",
    uniqueConstraints = {
        @UniqueConstraint(
            columnNames = "idempotencyKey"
        )
    }
)
public class Payment {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String idempotencyKey;

    private Long orderId;

    private BigDecimal amount;

    private String status;

    @Column(columnDefinition = "TEXT")
    private String response;

    // Getters and setters
}

Step 2: Repository

java

@Repository
public interface PaymentRepository
        extends JpaRepository<Payment, Long> {

    Optional<Payment> findByIdempotencyKey(
        String idempotencyKey
    );
}

Step 3: Payment Service

The following illustrates the core flow. In production, the payment record must be claimed atomically, and gateway calls must use their own idempotency mechanism.

java

@Service
public class PaymentService {

    private final PaymentRepository paymentRepository;
    private final PaymentGateway paymentGateway;

    public PaymentService(
            PaymentRepository paymentRepository,
            PaymentGateway paymentGateway) {

        this.paymentRepository = paymentRepository;
        this.paymentGateway = paymentGateway;
    }

    public PaymentResponse processPayment(
            String idempotencyKey,
            PaymentRequest request) {

        // 1. Check existing payment
        Optional<Payment> existing =
            paymentRepository.findByIdempotencyKey(
                idempotencyKey
            );

        if (existing.isPresent()) {

            Payment payment = existing.get();

            // 2. Return previous result
            if ("SUCCESS".equals(payment.getStatus())) {
                return new PaymentResponse(
                    payment.getId(),
                    "SUCCESS",
                    "Payment already processed"
                );
            }

            if ("PROCESSING".equals(payment.getStatus())) {
                return new PaymentResponse(
                    payment.getId(),
                    "PROCESSING",
                    "Payment is being processed"
                );
            }
        }

        // 3. Claim key using a unique database constraint
        Payment payment = new Payment();

        payment.setIdempotencyKey(idempotencyKey);
        payment.setOrderId(request.getOrderId());
        payment.setAmount(request.getAmount());
        payment.setStatus("PROCESSING");

        paymentRepository.saveAndFlush(payment);

        // 4. Call payment gateway with the SAME key
        GatewayResult result = paymentGateway.charge(
            request.getAmount(),
            idempotencyKey
        );

        // 5. Save final result
        payment.setStatus(
            result.isSuccess() ? "SUCCESS" : "FAILED"
        );

        payment.setResponse(result.getMessage());

        paymentRepository.save(payment);

        return new PaymentResponse(
            payment.getId(),
            payment.getStatus(),
            result.getMessage()
        );
    }
}

Important production improvements to this illustrative code:

- The initial check and insert must handle a concurrent unique-key conflict. The losing request should read the existing record rather than create another payment.
- Verify that the same key is not being reused with a different order or amount. Store a request fingerprint and return HTTP 409 Conflict on mismatch.
- Use separate short database transactions to claim the payment and save its final result. Do not hold a database transaction open while waiting for the external gateway.
- Send the same idempotency key to the payment gateway. This protects against the gateway charging successfully while your service crashes before saving SUCCESS.
- Treat timeouts as an unknown outcome, not automatically as payment failure. Reconcile with the gateway before retrying a charge.

5. What happens when two requests arrive simultaneously?

This is where database constraints become extremely important.

Two identical requests arrive

Same Idempotency-Key

Request 1

Wins insert

Request 2

Unique conflict

One payment operation

Request 2 reads the existing payment status

The unique database constraint is essential because checking for an existing key alone is not sufficient under concurrent requests.

6. What if Payment Service crashes after charging the customer?

This is an important senior-level interview question.

Consider:

1. Payment Service calls the payment gateway.
2. Gateway successfully charges ₹50,000.
3. Payment Service crashes before updating the database.
4. Customer retries the request.

Our database still says PROCESSING.

How do we prevent another charge?

Solution: Pass the same idempotency key to the payment gateway.

For example:

java

paymentGateway.charge(
    amount,
    idempotencyKey
);

The payment gateway should recognize the same key and return the original transaction result instead of charging again.

If the gateway does not support idempotency, implement payment reconciliation using the gateway's transaction reference and status APIs before attempting another charge.

7. Important concepts to remember

Concept | Purpose
Idempotency Key | Identifies the same logical request
Unique Constraint | Prevents concurrent duplicate records
Payment Status | Tracks processing and completion
Idempotent Consumer | Prevents duplicate event processing
Payment Gateway Idempotency | Prevents duplicate external charges
Reconciliation | Resolves uncertain payment outcomes

8. Interview-ready answer

If an interviewer asks, "How do you prevent duplicate payments?", answer:

"I would implement idempotency using a unique Idempotency-Key.

The client generates a unique key for each logical payment operation and sends it with the request. If the same request is retried, it sends the same key.

Payment Service checks the database for that key. If the payment already succeeded, it returns the previously stored response instead of processing another payment.

I would enforce a unique constraint on the idempotency key to handle concurrent requests.

Additionally, I would pass the same idempotency key to the external payment gateway because the service might crash after the gateway charges the customer but before saving the result.

For production, I would also handle PROCESSING states, request validation, retries, and payment reconciliation."

Golden rule:

One logical payment request = One idempotency key = One payment operation.

Even if the client retries 10 times, the customer should be charged only once.

9. Test your understanding

Payment idempotency quiz

1. Two requests with the same idempotency key arrive simultaneously. What protects the database?

Java synchronized

Database unique constraint

Kafka partition

2. Payment gateway charges successfully, but Payment Service crashes before saving SUCCESS. What should you do?

Charge again with a new key

Retry with the same gateway idempotency key or reconcile

Mark payment failed immediately

3. Customer starts a genuinely new payment attempt after a previous payment failed. What should happen?

Always reuse the previous key

Generate a new key for the new logical attempt

Delete the old payment record

Submit answers
