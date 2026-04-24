# Low-Level Design (LLD)

## 1. Relational Database Schema (PostgreSQL)

### Table: `users`

| Column Name | Data Type    | Constraints      | Description          |
| :---------- | :----------- | :--------------- | :------------------- |
| `id`        | UUID         | PRIMARY KEY      | Unique user ID.      |
| `email`     | VARCHAR(255) | UNIQUE, NOT NULL | User login email.    |
| `status`    | VARCHAR(50)  | DEFAULT 'ACTIVE' | User account status. |

### Table: `inventory`

| Column Name       | Data Type | Constraints                              | Description                      |
| :---------------- | :-------- | :--------------------------------------- | :------------------------------- |
| `product_id`      | UUID      | PRIMARY KEY                              | Foreign key to product metadata. |
| `total_stock`     | INT       | NOT NULL, `CHECK (total_stock >= 0)`     | Absolute total items available.  |
| `available_stock` | INT       | NOT NULL, `CHECK (available_stock >= 0)` | Items left to be bought.         |
| `version`         | INT       | NOT NULL, DEFAULT 1                      | Used for Optimistic Locking.     |

- **Index:** `CREATE INDEX idx_inv_avail ON inventory(product_id) WHERE available_stock > 0;`

### Table: `orders`

| Column Name  | Data Type   | Constraints   | Description                            |
| :----------- | :---------- | :------------ | :------------------------------------- |
| `order_id`   | UUID        | PRIMARY KEY   | Unique identifier for the order.       |
| `user_id`    | UUID        | FOREIGN KEY   | References `users.id`.                 |
| `product_id` | UUID        | FOREIGN KEY   | References `inventory.product_id`.     |
| `status`     | VARCHAR(50) | NOT NULL      | `QUEUED`, `RESERVED`, `PAID`, `FAILED` |
| `created_at` | TIMESTAMP   | DEFAULT NOW() | Time of order generation.              |

---

## 2. Redis Key-Value Schema

| Key Structure          | Data Type | Example Value              | Expiration (TTL)  | Use Case                                |
| :--------------------- | :-------- | :------------------------- | :---------------- | :-------------------------------------- |
| `sale:prod:{id}:stock` | Integer   | `500`                      | None (Pre-warmed) | Atomic inventory decrements via `DECR`. |
| `sale:prod:{id}:info`  | Hash      | `{name: "TV", price: 299}` | 24 Hours          | Rapid catalog fetching.                 |
| `sale:user:{id}:limit` | String    | `1`                        | 5 Seconds         | Rate limiting token.                    |

---

## 3. Core Logic Implementation (Java Spring Boot)

```java
@Service
public class InventoryProcessorService {

    @Autowired private StringRedisTemplate redisTemplate;
    @Autowired private InventoryRepository dbRepo;
    @Autowired private KafkaTemplate<String, Event> kafkaTemplate;

    @Transactional
    @KafkaListener(topics = "order_events", groupId = "inventory_group")
    public void processOrder(OrderEvent event) {
        String stockKey = "sale:prod:" + event.getProductId() + ":stock";

        // 1. Atomic Decrement in Redis
        Long remainingStock = redisTemplate.opsForValue().decrement(stockKey);

        if (remainingStock != null && remainingStock >= 0) {
            // 2. Update PostgreSQL safely using Optimistic Locking
            int updatedRows = dbRepo.deductStockOptimistic(event.getProductId());

            if (updatedRows > 0) {
                kafkaTemplate.send("order_status_updates", new StatusEvent(event.getOrderId(), "RESERVED"));
            } else {
                // Version mismatch (Race Condition). Rollback Redis.
                redisTemplate.opsForValue().increment(stockKey);
                kafkaTemplate.send("order_status_updates", new StatusEvent(event.getOrderId(), "FAILED_RETRY"));
            }
        } else {
            // 3. Out of stock. Rollback to 0.
            redisTemplate.opsForValue().increment(stockKey);
            kafkaTemplate.send("order_status_updates", new StatusEvent(event.getOrderId(), "OUT_OF_STOCK"));
        }
    }
}
```
