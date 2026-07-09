# 📦 Order Module

The Order Module manages the complete lifecycle of customer purchases after checkout. It is responsible for creating orders, tracking order status, maintaining order history, and enabling administrators to manage order fulfillment.

Every successful checkout creates a new order, making this module one of the most critical components of ReadyBuy.

---

# 🎯 Responsibilities

The Order Module is responsible for:

- Order Creation
- Order History
- Order Details
- Order Status Updates
- Inventory Synchronization
- Customer Order Tracking
- Admin Order Management
- Revenue Reporting

---

# 🏗 Module Architecture

```
Customer

↓

Authentication

↓

Order Routes

↓

Validation

↓

Controller

↓

Order Service

↓

Repository

↓

MongoDB

↓

RabbitMQ

↓

Notification Worker
```

---

# Module Structure

```
orders/

├── order.model.js

├── order.validation.js

├── order.repository.js

├── order.service.js

├── order.controller.js

└── order.routes.js
```

Each layer has a clearly defined responsibility, ensuring maintainable and scalable code.

---

# Order Entity

Each order contains:

```
_id

orderNumber

user

items

shippingAddress

paymentMethod

paymentStatus

coupon

subtotal

discount

totalAmount

orderStatus

createdAt

updatedAt
```

---

# Order Lifecycle

Every order moves through a predefined lifecycle.

```
Checkout

↓

Order Created

↓

Pending

↓

Processing

↓

Shipped

↓

Delivered
```

Cancelled orders follow a different path.

```
Pending

↓

Cancelled
```

---

# Order Creation

Orders are created immediately after successful checkout.

Workflow

```
Checkout

↓

Validate Cart

↓

Validate Inventory

↓

Create Order

↓

Reduce Stock

↓

Clear Cart

↓

Publish Event

↓

Return Success
```

---

# Order Status

ReadyBuy currently supports the following statuses.

```
PENDING

PROCESSING

SHIPPED

DELIVERED

CANCELLED
```

Each status represents a different stage of fulfillment.

---

# Customer Workflow

```
Browse Products

↓

Add to Cart

↓

Checkout

↓

Order Created

↓

View Order History

↓

Track Order
```

Customers can view all their previous purchases from their account dashboard.

---

# Administrator Workflow

```
Admin Login

↓

Dashboard

↓

View Orders

↓

Open Order

↓

Update Status

↓

Save Changes
```

Administrators can manage the complete fulfillment process.

---

# Order Details

Each order stores a snapshot of purchased items.

Example

```
Order

├── Products

├── Quantity

├── Unit Price

├── Discount

├── Shipping Address

├── Coupon

├── Total Amount

└── Order Status
```

Storing snapshots ensures historical accuracy even if products change later.

---

# Order History

Customers can retrieve their complete purchase history.

Example

```
Customer

↓

GET /orders

↓

Authentication

↓

Order Repository

↓

MongoDB

↓

Order List
```

Order history supports pagination for improved performance.

---

# Order Tracking

Customers can check the current order status.

Example

```
Order

↓

PENDING

↓

PROCESSING

↓

SHIPPED

↓

DELIVERED
```

Future versions may include shipment tracking information.

---

# Inventory Synchronization

Once an order is created:

```
Order Created

↓

Reduce Product Stock

↓

Save Product

↓

Inventory Updated
```

This prevents overselling and keeps inventory accurate.

---

# Order Repository

Repository responsibilities include:

- Create Order
- Find Order
- Update Status
- Order History
- Pagination
- Revenue Aggregation

Typical methods

```
create()

findById()

findByUser()

findAll()

updateStatus()

aggregateRevenue()
```

---

# Order Service

Business logic includes:

- Order Validation
- Inventory Update
- Coupon Processing
- Revenue Calculation
- Status Updates
- Event Publishing

The Service layer coordinates interactions with Product, Coupon, and Cart modules.

---

# Order Controller

Responsibilities

- Receive Request
- Call Service
- Return JSON Response

Controllers never perform:

- Inventory updates
- Revenue calculations
- Database queries

---

# API Endpoints

## Customer

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/orders` | Order history |
| GET | `/orders/:id` | Order details |

---

## Administrator

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/admin/orders` | List all orders |
| GET | `/admin/orders/:id` | Order details |
| PATCH | `/admin/orders/:id/status` | Update order status |

---

# Request Lifecycle

```
Client

↓

GET /orders

↓

Authentication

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

# RabbitMQ Integration

After an order is created, background tasks are triggered.

```
Order Created

↓

Publish Event

↓

RabbitMQ

↓

Worker

↓

Send Confirmation Email

↓

Update Analytics

↓

Log Activity
```

This keeps the checkout response fast while handling secondary tasks asynchronously.

---

# Revenue Reporting

The Order Module supplies data for the Analytics Dashboard.

Typical metrics include:

- Total Orders
- Revenue
- Average Order Value
- Monthly Sales
- Top Customers

Revenue calculations are performed using MongoDB aggregation pipelines.

---

# Validation

Incoming requests are validated before processing.

Validation includes:

- Valid order ID
- Valid status transition
- Authenticated customer
- Authorized administrator

Invalid requests never reach the business logic.

---

# Security

The Order Module implements:

- JWT Authentication
- Role-Based Authorization
- Ownership Validation
- Input Validation

Customers can only access their own orders.

Administrators can manage all orders.

---

# Error Handling

Example response

```json
{
    "success": false,
    "message": "Order not found."
}
```

Common errors

- Order not found
- Unauthorized access
- Invalid status
- Invalid order ID
- Order already delivered

---

# Engineering Decisions

The Order Module follows:

- Layered Architecture
- Repository Pattern
- Service Layer Pattern
- Event-Driven Processing
- RESTful API Design

Separating business logic from persistence improves maintainability and simplifies future enhancements.

---

# Future Enhancements

Planned improvements include:

- Shipment Tracking
- Return & Refund Management
- Partial Deliveries
- Invoice Generation
- Order Timeline
- SMS Notifications
- Multi-Warehouse Fulfillment
- Estimated Delivery Dates

---

# Benefits

The Order Module provides:

- Reliable order management
- Consistent order lifecycle
- Accurate inventory synchronization
- Scalable fulfillment process
- Event-driven background processing
- Production-ready architecture

---

# 📚 Related Documentation

Continue with:

- Coupon Module
- Admin Dashboard
- Analytics Module
- RabbitMQ
- Checkout Module
- API Reference