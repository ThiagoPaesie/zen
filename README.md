

## Outbox Pattern

Guarantee that DB writes and event publishes happen atomically.

### Problem
```java
transaction {
    orderRepo.save(order);      // ✅ Committed
    events.publish(...);         // ❌ Crash before → event lost
}
```

### Solution: Outbox Table
```sql
CREATE TABLE outbox (
  id BIGSERIAL PRIMARY KEY,
  type VARCHAR(64) NOT NULL,
  payload JSONB NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  published BOOLEAN DEFAULT FALSE
);
```

```java
@Transactional
public void createOrder(CreateOrder cmd) {
    Order order = new Order(cmd);
    orderRepo.save(order);
    outboxRepo.save(OutboxEvent.builder()
        .type("order.created")
        .payload(toJson(order))
        .build());
    // Both in same transaction — atomic!
}

// Separate process polls outbox and publishes
@Scheduled(fixedDelay = 1000)
public void publishOutbox() {
    outboxRepo.findUnpublished(limit=100).forEach(e -> {
        events.publish(e.getType(), e.getPayload());
        outboxRepo.markPublished(e.getId());
    });
}
```

zen uses this pattern internally — look for `OutboxService`.
