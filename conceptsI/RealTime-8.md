This is a very important microservices failure scenario.

The Order is saved in the database, but the OrderCreated event is not published to Kafka.

This creates a problem called the Dual Write Problem.

Let's understand it with a real-world example.

1. What happens?

Suppose Order Service executes:

1. Save order in Order DB.
2. Publish OrderCreated event to Kafka.

Consider this code:

java

@Transactional
public void createOrder(Order order) {

    orderRepository.save(order);

    kafkaTemplate.send(
        "order-created",
        order.getId().toString(),
        order
    );
}

Now imagine:

1. Order DB
   SuccessOrder 101 is saved.
2. Kafka
   FailureOrderCreated event is not published.
3. Downstream services
   Not notifiedInventory, Notification and Analytics services never receive the event.

Result: The order exists in the database, but other microservices don't know about it.

This creates inconsistent business state.

Also, @Transactional does not automatically roll back the database transaction when an asynchronous Kafka send fails. The Kafka send may fail after the database transaction has already committed.

2. Recommended solution: Transactional Outbox Pattern

The best solution for this scenario is the Transactional Outbox Pattern.

Instead of directly publishing an event to Kafka, save the event in an outbox_events table in the same database transaction as the order.

Architecture

Order Service

Create order

Single DB Transaction

Orders Table

Saved

Outbox Table

Saved

Both commit or both roll back.

Outbox Publisher

Reads pending events and retries publishing

Kafka Topic: order-created

Inventory

Notification

Analytics

How does it work?

1. Order Service saves the order.
2. It saves the OrderCreated event in the Outbox table.
3. Both operations happen in one database transaction.
4. A separate publisher reads pending events.
5. Publisher sends events to Kafka.
6. After successful Kafka acknowledgement, the event is marked as published.
7. If Kafka is down, the event remains pending and is retried later.

Important: Even if Kafka is unavailable for an hour, the order and its event remain safely stored in the database.

3. Complete Spring Boot implementation

Step 1: Create Outbox Entity

OutboxEvent.java

java


@Entity
@Table(name = "outbox_events")
public class OutboxEvent {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String eventType;

    private String aggregateId;

    @Column(columnDefinition = "TEXT")
    private String payload;

    private boolean published = false;

    private LocalDateTime createdAt = LocalDateTime.now();

    public OutboxEvent() {}

    public OutboxEvent(
            String eventType,
            String aggregateId,
            String payload) {

        this.eventType = eventType;
        this.aggregateId = aggregateId;
        this.payload = payload;
    }

    public Long getId() { return id; }
    public String getEventType() { return eventType; }
    public String getAggregateId() { return aggregateId; }
    public String getPayload() { return payload; }
    public boolean isPublished() { return published; }

    public void setPublished(boolean published) {
        this.published = published;
    }
}


Step 2: Create Outbox Repository

OutboxRepository.java

java


@Repository
public interface OutboxRepository
        extends JpaRepository<OutboxEvent, Long> {

    List<OutboxEvent> findTop100ByPublishedFalseOrderByIdAsc();
}


Step 3: Save Order and Event Together

OrderService.java

java


@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public OrderService(
            OrderRepository orderRepository,
            OutboxRepository outboxRepository,
            ObjectMapper objectMapper) {

        this.orderRepository = orderRepository;
        this.outboxRepository = outboxRepository;
        this.objectMapper = objectMapper;
    }

    @Transactional
    public Order createOrder(Order order)
            throws JsonProcessingException {

        // 1. Save order
        Order savedOrder = orderRepository.save(order);

        // 2. Create event
        String payload = objectMapper.writeValueAsString(
                savedOrder
        );

        OutboxEvent event = new OutboxEvent(
                "ORDER_CREATED",
                savedOrder.getId().toString(),
                payload
        );

        // 3. Save event in same database
        outboxRepository.save(event);

        return savedOrder;
    }
}


Now, if saving the outbox event fails, the order transaction also rolls back, assuming both repositories use the same database and transaction manager.

Step 4: Create Outbox Publisher

OutboxPublisher.java

This component periodically checks for unpublished events and sends them to Kafka.

java


@Component
@EnableScheduling
public class OutboxPublisher {

    private final OutboxRepository outboxRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    public OutboxPublisher(
            OutboxRepository outboxRepository,
            KafkaTemplate<String, String> kafkaTemplate) {

        this.outboxRepository = outboxRepository;
        this.kafkaTemplate = kafkaTemplate;
    }

    @Scheduled(fixedDelay = 5000)
    public void publishEvents() {

        List<OutboxEvent> events =
                outboxRepository
                    .findTop100ByPublishedFalseOrderByIdAsc();

        for (OutboxEvent event : events) {

            try {
                // Send event and wait for Kafka acknowledgement
                kafkaTemplate.send(
                    "order-created",
                    event.getAggregateId(),
                    event.getPayload()
                ).get();

                // Mark event as published
                markAsPublished(event.getId());

            } catch (Exception ex) {

                System.out.println(
                    "Kafka publishing failed. Event ID: "
                    + event.getId()
                );

                // Keep event pending for next retry
            }
        }
    }

    @Transactional
    public void markAsPublished(Long eventId) {

        OutboxEvent event = outboxRepository
                .findById(eventId)
                .orElseThrow();

        event.setPublished(true);

        outboxRepository.save(event);
    }
}


For this illustrative implementation, move markAsPublished() into a separate Spring-managed bean so its @Transactional annotation is applied through Spring's proxy. Also, production publishers should use database locking or claiming to prevent multiple instances from processing the same event simultaneously.

Step 5: Configure Kafka

application.properties

properties

spring.kafka.bootstrap-servers=localhost:9092

spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer

spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer

4. What happens if Kafka fails now?

Let's compare both approaches.

Scenario | Without Outbox | With Outbox
Order saved | Yes | Yes
Kafka fails | Event lost or requires separate recovery | Event remains pending
Application restarts | Event may be lost | Event can be retried
Kafka comes back | Manual recovery may be needed | Publisher retries
Reliable event publishing | Not guaranteed | Much stronger guarantee

Outbox solution5. One more important problem: Duplicate events

Imagine:

1. Publisher sends event to Kafka.
2. Kafka successfully receives the event.
3. Publisher crashes before marking it as published.
4. Publisher restarts.
5. The same event gets published again.

Now Kafka may contain duplicate events.

This is why we also need Idempotent Consumers.

For example, Inventory Service can maintain a processed-event table:

java

@Transactional
public void processOrderEvent(OrderEvent event) {

    if (processedEventRepository.existsById(event.eventId())) {
        return;
    }

    // Process inventory reservation
    reserveInventory(event);

    // Record successful processing
    processedEventRepository.save(
        new ProcessedEvent(event.eventId())
    );
}

The processed-event record and inventory update must happen in the same local transaction.

This ensures duplicate deliveries don't cause duplicate inventory reservations.

For production, also use:

- Unique event IDs.
- Retry with backoff.
- Dead-letter handling.
- Database locking or CDC (Change Data Capture).
- Monitoring of pending outbox events.

6. Other possible solution: CDC with Debezium

Instead of polling the Outbox table every five seconds, you can use Debezium.

Implementing the Outbox Pattern with Debezium in Java | by Jitin Kayyala | Javarevisited | Feb, 2026 | Medium

medium.com (https://medium.com/javarevisited/implementing-the-outbox-pattern-with-debezium-in-java-2b5d245b7d1f?utm_source=chatgpt.com)

Debezium monitors database changes and publishes outbox events to Kafka.

This is particularly useful for high-throughput production systems.

7. Interview-ready answer

If an interviewer asks:

"What happens if Order DB saves successfully but Kafka publishing fails?"

You can answer:

"This is called the Dual Write Problem. The database transaction may succeed while Kafka publishing fails, resulting in an order that exists in the database but whose event was never delivered to downstream services.

I would solve this using the Transactional Outbox Pattern.

Inside one local database transaction, I save both the order and an event record in the Outbox table.

A separate publisher or Debezium CDC process reads pending events and publishes them to Kafka. Once Kafka acknowledges the event, we mark it as published.

If Kafka is unavailable, the event remains in the Outbox and is retried later.

I would also implement idempotent consumers because duplicate event delivery is possible."

Remember these four concepts:

1. Dual Write Problem – Database succeeds, Kafka fails.
2. Transactional Outbox – Save business data and event together.
3. CDC / Debezium – Reliably capture and publish database changes.
4. Idempotent Consumer – Safely handle duplicate events.

The key interview takeaway: Never assume that a database transaction and a Kafka publish are automatically atomic.
