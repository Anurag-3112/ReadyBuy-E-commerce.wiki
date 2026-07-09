# 🎟 Coupon Module

The Coupon Module enables administrators to create and manage promotional discounts while allowing customers to apply valid coupons during checkout.

It is designed to support multiple discount types, enforce business rules, prevent misuse, and integrate seamlessly with the Checkout and Order modules.

---

# 🎯 Responsibilities

The Coupon Module is responsible for:

- Coupon Creation
- Coupon Validation
- Coupon Management
- Discount Calculation
- Usage Tracking
- Expiration Management
- Minimum Order Validation
- Coupon Analytics

---

# 🏗 Module Architecture

```
Customer

↓

Checkout

↓

Coupon Route

↓

Validation

↓

Controller

↓

Coupon Service

↓

Repository

↓

MongoDB
```

---

# Module Structure

```
coupons/

├── coupon.model.js

├── coupon.validation.js

├── coupon.repository.js

├── coupon.service.js

├── coupon.controller.js

└── coupon.routes.js
```

Every layer has a dedicated responsibility, following the same architecture used throughout ReadyBuy.

---

# Coupon Entity

Each coupon contains the following information.

```
_id

code

discountType

discountValue

minimumOrderAmount

maximumDiscount

usageLimit

usedCount

expiryDate

status

createdAt

updatedAt
```

---

# Coupon Types

ReadyBuy currently supports two discount types.

## Percentage Discount

```
SAVE20

↓

20% OFF
```

---

## Fixed Discount

```
FLAT500

↓

₹500 OFF
```

Both coupon types are processed using the same validation workflow.

---

# Coupon Lifecycle

```
Admin

↓

Create Coupon

↓

Publish Coupon

↓

Customer Applies Coupon

↓

Validate Coupon

↓

Calculate Discount

↓

Place Order

↓

Increase Usage Count
```

---

# Coupon Creation

Creating a coupon involves several validation steps.

```
Create Coupon

↓

Validate Request

↓

Generate Code

↓

Check Duplicate

↓

Save Coupon

↓

Return Response
```

---

# Coupon Validation

Coupons are validated before they are applied.

Validation checks include:

- Coupon exists
- Coupon is active
- Coupon has not expired
- Usage limit not exceeded
- Minimum order amount satisfied

Workflow

```
Coupon Code

↓

Find Coupon

↓

Validate

↓

Calculate Discount

↓

Return Result
```

---

# Minimum Order Validation

Some coupons require a minimum purchase amount.

Example

```
Coupon

↓

Minimum Order

₹2,000

↓

Cart Total

₹1,500

↓

Coupon Rejected
```

---

# Usage Limit

Coupons can be limited.

Example

```
Usage Limit

100

↓

Current Usage

100

↓

Coupon Expired
```

This prevents unlimited coupon usage.

---

# Expiration

Coupons automatically become invalid after the expiry date.

```
Current Date

↓

Expiry Date

↓

Expired?

↓

Reject Coupon
```

---

# Discount Calculation

Example Percentage Coupon

```
Cart Total

₹5,000

↓

20%

↓

Discount

₹1,000

↓

Final Total

₹4,000
```

---

Example Fixed Coupon

```
Cart Total

₹5,000

↓

₹500 Discount

↓

Final Total

₹4,500
```

---

# Maximum Discount

Percentage coupons may include a maximum discount limit.

Example

```
20% OFF

↓

Discount

₹3,000

↓

Maximum Allowed

₹1,500

↓

Apply

₹1,500
```

This prevents excessive discounts on large orders.

---

# Coupon Workflow

```
Customer

↓

Checkout

↓

Enter Coupon

↓

Validate

↓

Apply Discount

↓

Update Order Summary

↓

Place Order
```

---

# Coupon Repository

Repository responsibilities include:

- Create Coupon
- Find Coupon
- Update Coupon
- Delete Coupon
- Search Coupons
- Pagination
- Increment Usage Count

Typical methods

```
create()

findByCode()

findAll()

update()

delete()

incrementUsage()
```

---

# Coupon Service

Business logic handled by the Service layer includes:

- Coupon validation
- Discount calculation
- Expiry validation
- Usage validation
- Minimum order validation
- Status validation

The Service layer contains all coupon rules.

---

# Coupon Controller

Responsibilities

- Receive request
- Validate input
- Call service
- Return response

Controllers never:

- Calculate discounts
- Execute database queries
- Modify coupon usage directly

---

# Coupon Status

Coupons can have different statuses.

```
ACTIVE

INACTIVE

EXPIRED
```

Only active coupons can be applied.

---

# API Endpoints

## Customer

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/coupons/apply` | Validate and apply coupon |

---

## Administrator

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/admin/coupons` | List coupons |
| POST | `/admin/coupons` | Create coupon |
| PATCH | `/admin/coupons/:id` | Update coupon |
| DELETE | `/admin/coupons/:id` | Delete coupon |

---

# Request Lifecycle

```
Customer

↓

POST /coupons/apply

↓

Authentication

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

# Integration with Checkout

Coupons are validated before the order is created.

```
Checkout

↓

Coupon Validation

↓

Calculate Discount

↓

Update Total

↓

Create Order
```

Only valid coupons affect the final price.

---

# Usage Tracking

Every successful order increments the coupon usage count.

```
Order Created

↓

Coupon Applied

↓

Increment usedCount

↓

Save Coupon
```

This ensures accurate usage statistics.

---

# Validation

Incoming requests are validated using Zod.

Validation includes:

- Coupon code required
- Discount value > 0
- Valid expiry date
- Valid usage limit
- Valid discount type

Invalid requests are rejected before reaching business logic.

---

# Security

Administrative operations require:

- JWT Authentication
- Admin Authorization
- Input Validation

Customers can only validate and apply coupons.

They cannot create or modify them.

---

# Error Handling

Example response

```json
{
    "success": false,
    "message": "Coupon has expired."
}
```

Common errors

- Coupon not found
- Coupon expired
- Usage limit exceeded
- Minimum order not reached
- Coupon inactive
- Invalid coupon code

---

# Engineering Decisions

The Coupon Module follows:

- Layered Architecture
- Repository Pattern
- Service Layer Pattern
- RESTful API Design
- Server-side Discount Calculation

Calculating discounts on the server prevents client-side manipulation.

---

# Future Enhancements

Planned improvements include:

- Buy One Get One (BOGO)
- Category-Specific Coupons
- Product-Specific Coupons
- Customer-Specific Coupons
- First Order Discounts
- Referral Coupons
- Free Shipping Coupons
- Automatic Coupon Suggestions

---

# Benefits

The Coupon Module provides:

- Flexible promotional campaigns
- Secure discount validation
- Server-side pricing integrity
- Accurate usage tracking
- Scalable coupon management
- Consistent API design

---

# 📚 Related Documentation

Continue with:

- Admin Dashboard
- Analytics Module
- Checkout Module
- Order Module
- API Reference
- Security