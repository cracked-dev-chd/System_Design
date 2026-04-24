# API Design Specification

## Base Configuration
* **Base URL:** `https://api.flashsale.com/v1`
* **Content-Type:** `application/json`
* **Authentication:** Bearer JWT required.

---

## 1. `GET /products`
Fetches the active flash sale catalog. Heavily cached via Redis.

**Request:**
```bash
curl -X GET "[https://api.flashsale.com/v1/products?limit=20&page=1](https://api.flashsale.com/v1/products?limit=20&page=1)" \
     -H "Authorization: Bearer eyJhbGci..."
```

**Response Payload (200 OK):**
```json
{
  "success": true,
  "data": [
    {
      "product_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
      "name": "Sony WH-1000XM5 Headphones",
      "flash_price": 199.99,
      "available_stock": 1500
    }
  ],
  "pagination": { "current_page": 1, "total_pages": 3 }
}
```

---

## 2. `POST /inventory/reserve`
Attempts to place an order. Uses idempotency keys to prevent duplicate charges.

**Request:**
```bash
curl -X POST "[https://api.flashsale.com/v1/inventory/reserve](https://api.flashsale.com/v1/inventory/reserve)" \
     -H "Authorization: Bearer eyJhbGci..." \
     -H "X-Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000" \
     -H "Content-Type: application/json" \
     -d '{"product_id": "9b1deb4d", "quantity": 1}'
```

**Response Payload (202 Accepted):**
```json
{
  "success": true,
  "status_code": 202,
  "message": "Order request received and queued for processing.",
  "data": {
    "order_id": "ord_88776655",
    "status_url": "/v1/orders/ord_88776655/status"
  }
}
```

---

## 3. `GET /orders/{order_id}/status`
Client polling endpoint to check order status.

**Response Payload (200 OK):**
```json
{
  "success": true,
  "data": {
    "order_id": "ord_88776655",
    "status": "RESERVED_AWAITING_PAYMENT",
    "checkout_url": "[https://checkout.flashsale.com/pay/ord_88776655](https://checkout.flashsale.com/pay/ord_88776655)"
  }
}
```

---

## Standard Status Codes

| HTTP Status | Scenario | Client Action |
|:---|:---|:---|
| `200 OK` | Request completed successfully. | Render data. |
| `202 Accepted` | Order queued in Kafka. | Begin polling status endpoint. |
| `400 Bad Req` | Invalid payload constraints. | Show UI validation error. |
| `409 Conflict` | Redis counter hit zero. | Show "Sold Out" UI state. |
| `429 Too Many` | Rate limit breached. | Block UI button temporarily. |
| `503 Service Unav`| Kafka queue saturated. | Implement exponential backoff retry. |