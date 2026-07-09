# 📦 Order API

The Order API allows customers to view their purchase history and track individual orders, while administrators can manage all orders, update fulfillment status, and monitor order activity.

Orders are created during checkout and become the permanent record of every completed purchase.

---

# Base Endpoint

```text
/api/v1/orders
```

Administrator endpoints

```text
/api/v1/admin/orders
```

---

# Order Endpoints

## Customer

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/orders` | Get my orders | 🔒 |
| GET | `/orders/:id` | Get order details | 🔒 |

---

## Administrator

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/admin/orders` | Get all orders | 👨‍💼 |
| GET | `/admin/orders/:id` | Get order details | 👨‍💼 |
| PATCH | `/admin/orders/:id/status` | Update order status | 👨‍💼 |

---

# Get My Orders

Returns all orders belonging to the authenticated customer.

🔒 Authentication Required

## Endpoint

```http
GET /api/v1/orders
```

---

## Headers

```http
Authorization: Bearer <access_token>
```

---

## Query Parameters

| Parameter | Description |
|-----------|-------------|
| page | Page number |
| limit | Records per page |
| status | Filter by order status |
| sort | Sort field |
| order | asc / desc |

---

## Example

```http
GET /api/v1/orders?page=1&limit=10
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "orders": [],
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": 25
    }
  }
}
```

---

# Get Order Details

Returns complete information for a specific order.

🔒 Authentication Required

## Endpoint

```http
GET /api/v1/orders/:id
```

---

Example

```http
GET /api/v1/orders/ORD10254
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "orderNumber": "ORD10254",
    "status": "PROCESSING",
    "items": [],
    "shippingAddress": {},
    "totalAmount": 4500
  }
}
```

---

# Get All Orders

Returns a paginated list of all customer orders.

👨‍💼 Admin Only

## Endpoint

```http
GET /api/v1/admin/orders
```

---

## Query Parameters

| Parameter | Description |
|-----------|-------------|
| page | Page number |
| limit | Records per page |
| search | Order number or customer |
| status | Filter by status |
| sort | Sort field |

---

## Example

```http
GET /api/v1/admin/orders?page=1&limit=20
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "orders": [],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 245
    }
  }
}
```

---

# Update Order Status

Updates the fulfillment status of an order.

👨‍💼 Admin Only

## Endpoint

```http
PATCH /api/v1/admin/orders/:id/status
```

---

## Headers

```http
Authorization: Bearer <access_token>
```

---

## Request Body

```json
{
  "status": "SHIPPED"
}
```

---

## Supported Statuses

```
PENDING

PROCESSING

SHIPPED

DELIVERED

CANCELLED
```

---

## Success Response

```json
{
  "success": true,
  "message": "Order status updated successfully."
}
```

---

# Order Object

```json
{
  "_id": "...",
  "orderNumber": "ORD10254",
  "user": "...",
  "items": [],
  "shippingAddress": {},
  "paymentMethod": "COD",
  "paymentStatus": "PENDING",
  "coupon": null,
  "subtotal": 5000,
  "discount": 500,
  "totalAmount": 4500,
  "orderStatus": "PROCESSING",
  "createdAt": "...",
  "updatedAt": "..."
}
```

---

# Order Item Object

```json
{
  "product": {
    "_id": "...",
    "name": "Wireless Mouse"
  },
  "price": 999,
  "quantity": 2,
  "subtotal": 1998
}
```

---

# Order Lifecycle

```
Checkout

↓

PENDING

↓

PROCESSING

↓

SHIPPED

↓

DELIVERED
```

Cancelled orders follow a separate workflow.

```
PENDING

↓

CANCELLED
```

---

# Searching

Administrators can search by:

- Order Number
- Customer Name
- Customer Email

Example

```http
GET /admin/orders?search=ORD10254
```

---

# Filtering

Supported filters

- Status
- Date
- Payment Status

Example

```http
GET /admin/orders?status=PROCESSING
```

---

# Pagination

Example

```http
GET /admin/orders?page=2&limit=25
```

---

# Request Lifecycle

```
Client

↓

Authentication

↓

Authorization

↓

Validation

↓

Controller

↓

Service

↓

Repository

↓

MongoDB

↓

Response
```

---

# Background Processing

After an order is created, background jobs are published.

```
Order Created

↓

RabbitMQ

↓

Email Worker

↓

Analytics Worker

↓

Logging Worker
```

These operations execute asynchronously to improve response times.

---

# Error Responses

Order Not Found

```json
{
  "success": false,
  "message": "Order not found."
}
```

---

Invalid Status

```json
{
  "success": false,
  "message": "Invalid order status."
}
```

---

Unauthorized

```json
{
  "success": false,
  "message": "Authentication required."
}
```

---

Forbidden

```json
{
  "success": false,
  "message": "Access denied."
}
```

---

# Security

The Order API implements:

- JWT Authentication
- Role-Based Authorization
- Ownership Validation
- Server-side Validation
- Status Validation

Customers can only access their own orders.

Administrators can manage all orders.

---

# Related APIs

Continue with:

- 🎟 Coupon API
- 👨‍💼 Admin API
- 💳 Checkout API
- 🛒 Cart API