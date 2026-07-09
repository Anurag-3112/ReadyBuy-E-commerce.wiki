# 💳 Checkout API

The Checkout API validates the customer's cart, shipping information, inventory, and coupon before creating an order. It represents the final step in the purchasing process.

All checkout operations require authentication and perform server-side validation to ensure pricing and inventory remain accurate.

---

# Base Endpoint

```text
/api/v1/checkout
```

All Checkout API endpoints require authentication.

---

# Checkout Endpoints

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| POST | `/checkout` | Place order | 🔒 |
| POST | `/checkout/validate` | Validate checkout | 🔒 |
| GET | `/checkout/summary` | Order summary | 🔒 |

---

# Checkout Flow

```
Customer

↓

View Cart

↓

Enter Shipping Address

↓

Apply Coupon

↓

Validate Inventory

↓

Calculate Total

↓

Create Order

↓

Payment

↓

Success
```

---

# Get Checkout Summary

Returns the latest checkout summary.

🔒 Authentication Required

## Endpoint

```http
GET /api/v1/checkout/summary
```

---

## Headers

```http
Authorization: Bearer <access_token>
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "subtotal": 4500,
    "discount": 500,
    "shipping": 0,
    "total": 4000
  }
}
```

---

# Validate Checkout

Performs validation before creating an order.

This endpoint checks:

- Cart exists
- Product availability
- Stock quantity
- Coupon validity
- Shipping information

🔒 Authentication Required

## Endpoint

```http
POST /api/v1/checkout/validate
```

---

## Request Body

```json
{
  "shippingAddress": {
    "fullName": "John Doe",
    "phone": "9876543210",
    "address": "221B Baker Street",
    "city": "London",
    "state": "London",
    "postalCode": "123456",
    "country": "United Kingdom"
  },
  "couponCode": "SAVE20"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Checkout validation successful."
}
```

---

# Place Order

Creates an order from the authenticated user's cart.

🔒 Authentication Required

## Endpoint

```http
POST /api/v1/checkout
```

---

## Request Body

```json
{
  "shippingAddress": {
    "fullName": "John Doe",
    "phone": "9876543210",
    "address": "221B Baker Street",
    "city": "London",
    "state": "London",
    "postalCode": "123456",
    "country": "United Kingdom"
  },
  "paymentMethod": "COD",
  "couponCode": "SAVE20"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Order placed successfully.",
  "data": {
    "orderId": "ORD10254",
    "status": "PENDING"
  }
}
```

---

# Supported Payment Methods

Current

```
Cash On Delivery (COD)
```

Planned

```
Stripe

Razorpay

PayPal
```

---

# Shipping Address

Example object

```json
{
  "fullName": "John Doe",
  "phone": "9876543210",
  "address": "221B Baker Street",
  "city": "London",
  "state": "London",
  "postalCode": "123456",
  "country": "United Kingdom"
}
```

---

# Coupon Support

Coupons are validated during checkout.

Validation includes:

- Coupon Exists
- Active Status
- Expiry Date
- Usage Limit
- Minimum Order Amount

Example

```json
{
  "couponCode": "SAVE20"
}
```

---

# Order Calculation

The backend calculates:

```
Cart

↓

Subtotal

↓

Discount

↓

Shipping

↓

Final Total
```

Customers cannot manipulate pricing from the frontend.

---

# Inventory Validation

Inventory is validated immediately before order creation.

```
Checkout

↓

Read Cart

↓

Validate Stock

↓

Available?

↓

Create Order
```

This prevents overselling.

---

# Order Creation Workflow

```
Validate Checkout

↓

Create Order

↓

Reduce Inventory

↓

Increment Coupon Usage

↓

Clear Cart

↓

Return Success
```

---

# Request Lifecycle

```
Client

↓

Authentication

↓

Validation

↓

Checkout Controller

↓

Checkout Service

↓

Repositories

↓

MongoDB

↓

Order Created

↓

Response
```

---

# Error Responses

Cart Empty

```json
{
  "success": false,
  "message": "Cart is empty."
}
```

---

Invalid Coupon

```json
{
  "success": false,
  "message": "Coupon is invalid."
}
```

---

Insufficient Stock

```json
{
  "success": false,
  "message": "Insufficient stock available."
}
```

---

Invalid Shipping Address

```json
{
  "success": false,
  "message": "Shipping address is required."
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

# Security

The Checkout API implements:

- JWT Authentication
- Ownership Validation
- Server-side Price Calculation
- Inventory Validation
- Coupon Validation
- Input Validation

Only authenticated customers can perform checkout operations.

---

# Related APIs

Continue with:

- 📦 Order API
- 🎟 Coupon API
- 👨‍💼 Admin API
- 🛒 Cart API