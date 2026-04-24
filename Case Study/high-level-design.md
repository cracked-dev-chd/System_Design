# High-Level Design (HLD)

## 1. Architectural Strategy
We utilize an **Event-Driven Microservices Architecture**. The core philosophy is to decouple the chaotic, high-speed ingestion of orders from the slow, methodical, ACID-compliant database writes using a high-throughput message broker.

---

## 2. System Architecture Diagram (ASCII)

```text
                             [ Web / Mobile Clients ]
                                        |
                                        v
  +-------------------------------------------------------------------------+
  |                        Edge Layer (Cloudflare/AWS)                      |
  |  [ CDN - Static Assets ]    [ WAF - Bot Protection ]   [ Rate Limiter ] |
  +-------------------------------------------------------------------------+
                                        |
                                        v
                           [ Elastic Load Balancer ]
                                        |
      +---------------------------------+---------------------------------+
      |                                                                   |
      v                                                                   v
+-----------+                                                       +-----------+
| API G/W 1 |  <--- (Horizontal Scaling based on CPU) --->          | API G/W N |
+-----------+                                                       +-----------+
      |                                                                   |
      |=== (Synchronous Read Path)                 (Async Write Path) === |
      |                                                                   |
      v                                                                   v
+-------------------+                                            +-------------------+
|  Product Service  |                                            |   Order Service   |
|  (Reads Catalog)  |                                            | (Validates/Queues)|
+-------------------+                                            +-------------------+
      |                                                                   |
      |                                                                   v
      |                                                       =========================
      v                                                       [ KAFKA MESSAGE BROKER ]
+-------------------+                                         [ Topic: order_events  ]
|   Redis Cluster   | <--- (Inventory Decrements) ---         =========================
| (Pre-warmed Data) |                                                     |
+-------------------+                                                     v
                                                                 +-------------------+
                                                                 | Inventory Service |
                                                                 | (Kafka Consumer)  |
                                                                 +-------------------+
                                                                          |
                                                                          v
                                                                 +-------------------+
                                                                 | PostgreSQL Cluster|
                                                                 | (Primary - Writes)|
                                                                 +-------------------+
```

---

## 3. Core Component Deep Dive

| Component | Tech Stack | Primary Responsibility & Justification |
|:---|:---|:---|
| **API Gateway** | Kong / NGINX | Handles SSL termination, JWT validation, and per-user rate limiting. |
| **Product Service** | Node.js / Go | Fetches catalog data entirely from Redis. Optimized for extreme I/O throughput. |
| **Order Service** | Go / Java Spring | Accepts order payloads, drops an event to Kafka, and instantly returns `202 Accepted`. |
| **Message Broker**| Apache Kafka | Acts as a shock absorber. Queues millions of requests in memory/disk. |
| **Inventory Svc** | Java Spring Boot | Processes Kafka events linearly. Handles Redis decrements and PostgreSQL writes. |
| **Cache Layer** | Redis Cluster | Handles `DECR` commands which are atomic and single-threaded, preventing race conditions. |
| **Database Layer**| PostgreSQL | Sharded relational database providing strict ACID guarantees. |

---

## 4. Primary Workflows

### Workflow 1: The "Read" Path
1. Client requests product stock data `GET /products`.
2. API Gateway routes to Product Service.
3. Product Service fetches from Redis (Sub-millisecond response) and returns JSON.

### Workflow 2: The "Write" Path
1. User clicks "Buy", triggering `POST /inventory/reserve`.
2. Order Service pushes `{order_id, user_id, product_id}` to Kafka and replies `202 Accepted`.
3. Inventory Service pulls the event from Kafka and executes `DECR` on Redis.
4. If Redis stock >= 0, Inventory Service updates PostgreSQL via optimistic locking.