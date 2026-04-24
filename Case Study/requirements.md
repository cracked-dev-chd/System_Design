# System Requirements Document: Flash Sale Ecommerce Architecture

## 1. Executive Summary
This document outlines the requirements for a high-throughput, low-latency Flash Sale Ecommerce System designed to handle extreme traffic spikes ("thundering herd" scenarios) without compromising data integrity or user experience.

---

## 2. Functional Requirements (FRs)

| ID | Feature | Description | Priority |
|:---|:---|:---|:---|
| **FR1** | **Catalog Browsing** | Users must be able to view flash sale products, including metadata (price, description) and real-time available stock. | P0 (Critical) |
| **FR2** | **Order Placement** | Millions of users must be able to click "Buy" simultaneously at the exact second the sale starts. | P0 (Critical) |
| **FR3** | **Inventory Reservation** | The system must temporarily reserve inventory (e.g., for 5 minutes) upon order placement before final payment. | P0 (Critical) |
| **FR4** | **Async Notification** | Users must be placed in a fair queue and notified asynchronously (via polling or WebSockets) of their order status. | P1 (High) |
| **FR5** | **Payment Integration** | System must process payments and handle success/failure callbacks to finalize or rollback inventory. | P0 (Critical) |

---

## 3. Non-Functional Requirements (NFRs)

| Category | Requirement Specification | Metric / SLA |
|:---|:---|:---|
| **Scalability** | Must absorb traffic going from 1k to 2M concurrent users within 10 seconds. | Auto-scale under 30s. |
| **Consistency** | Strict data consistency for inventory. **Zero overselling permitted.** | 100% ACID compliance on writes. |
| **Latency** | Read latency (catalog) must be nearly instantaneous. Write acceptance (queueing) must be extremely fast. | Reads < 10ms. Writes < 50ms. |
| **Availability** | The edge network and catalog view must not crash, even if the purchasing backend is overwhelmed. | 99.99% Uptime (Four Nines). |
| **Security** | Must prevent botnets from hoarding inventory and protect against DDoS attacks. | WAF + Rate Limiting per IP/User. |

---

## 4. Capacity Estimation & Napkin Math

**Assumptions:**
* Target Audience: 5 Million registered users.
* Expected concurrent users at sale start: 2 Million.
* Total flash sale inventory: 100,000 items across 50 SKUs.

| Metric | Calculation | Estimated Value |
|:---|:---|:---|
| **Peak Read QPS** | 2M users hitting refresh 1 time/sec | `~2,000,000 QPS` |
| **Peak Write QPS** | 2M users clicking buy simultaneously | `~2,000,000 QPS` (Bursty) |
| **Cache Bandwidth** | 2M QPS * 2KB payload | `~4 GB/sec` |
| **Kafka Ingestion** | 2M events * 1KB payload | `~2 GB/sec` network I/O |