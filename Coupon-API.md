# 🎟 Coupon API

The Coupon API allows customers to validate and apply discount coupons during checkout while enabling administrators to create, manage, and monitor promotional campaigns.

Coupons support both percentage-based and fixed discounts with configurable validation rules such as expiration dates, usage limits, and minimum order values.

---

# Base Endpoint

```text
/api/v1/coupons
```

Administrator endpoints

```text
/api/v1/admin/coupons
```

---

# Coupon Endpoints

## Customer

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| POST | `/coupons/apply` | Apply coupon | 🔒 |

---

## Administrator

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/admin/coupons` | Get all coupons | 👨‍💼 |
| GET | `/admin/coupons/:id` | Get coupon details | 👨‍💼 |
| POST | `/admin/coupons` | Create coupon | 👨‍💼 |
| PATCH | `/admin/coupons/:id` | Update coupon | 👨‍💼 |
| DELETE | `/admin/coupons/:id` | Delete coupon | 👨‍💼 |

---

# Apply Coupon

Validates a coupon and calculates the discount.

🔒 Authentication Required

## Endpoint

```http
POST /api/v1/coupons/apply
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
  "couponCode": "SAVE20"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Coupon applied successfully.",
  "data": {
    "coupon": {
      "code": "SAVE20",
      "discountType": "PERCENTAGE",
      "discountValue": 20
    },
    "discount": 500,
    "finalAmount": 2000
  }
}
```

---

# Get All Coupons

Returns a paginated list of coupons.

👨‍💼 Admin Only

## Endpoint

```http
GET /api/v1/admin/coupons
```

---

## Query Parameters

| Parameter | Description |
|-----------|-------------|
| page | Page number |
| limit | Records per page |
| search | Search coupon code |
| status | Filter by status |

---

## Example

```http
GET /api/v1/admin/coupons?page=1&limit=20
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "coupons": [],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 15
    }
  }
}
```

---

# Get Coupon Details

Returns complete coupon information.

👨‍💼 Admin Only

## Endpoint

```http
GET /api/v1/admin/coupons/:id
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "_id": "...",
    "code": "SAVE20",
    "discountType": "PERCENTAGE",
    "discountValue": 20,
    "usageLimit": 100,
    "usedCount": 12,
    "status": "ACTIVE"
  }
}
```

---

# Create Coupon

Creates a new coupon.

👨‍💼 Admin Only

## Endpoint

```http
POST /api/v1/admin/coupons
```

---

## Request Body

```json
{
  "code": "SAVE20",
  "discountType": "PERCENTAGE",
  "discountValue": 20,
  "minimumOrderAmount": 2000,
  "maximumDiscount": 1000,
  "usageLimit": 100,
  "expiryDate": "2026-12-31"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Coupon created successfully."
}
```

---

# Update Coupon

Updates an existing coupon.

👨‍💼 Admin Only

## Endpoint

```http
PATCH /api/v1/admin/coupons/:id
```

---

## Request Body

```json
{
  "status": "INACTIVE"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Coupon updated successfully."
}
```

---

# Delete Coupon

Deletes a coupon.

👨‍💼 Admin Only

## Endpoint

```http
DELETE /api/v1/admin/coupons/:id
```

---

## Success Response

```json
{
  "success": true,
  "message": "Coupon deleted successfully."
}
```

---

# Coupon Object

```json
{
  "_id": "...",
  "code": "SAVE20",
  "discountType": "PERCENTAGE",
  "discountValue": 20,
  "minimumOrderAmount": 2000,
  "maximumDiscount": 1000,
  "usageLimit": 100,
  "usedCount": 12,
  "expiryDate": "2026-12-31",
  "status": "ACTIVE",
  "createdAt": "...",
  "updatedAt": "..."
}
```

---

# Supported Discount Types

Percentage

```
SAVE20

↓

20% OFF
```

---

Fixed

```
FLAT500

↓

₹500 OFF
```

---

# Coupon Validation Rules

Before applying a coupon, the backend validates:

- Coupon exists
- Coupon is active
- Coupon has not expired
- Usage limit not exceeded
- Minimum order amount satisfied

Only valid coupons are accepted.

---

# Searching

Administrators can search coupons by:

- Coupon Code

Example

```http
GET /admin/coupons?search=SAVE20
```

---

# Filtering

Supported filters

- Status
- Discount Type

Example

```http
GET /admin/coupons?status=ACTIVE
```

---

# Pagination

Example

```http
GET /admin/coupons?page=2&limit=10
```

---

# Coupon Lifecycle

```
Admin Creates Coupon

↓

Customer Applies Coupon

↓

Validation

↓

Order Created

↓

Increment Usage Count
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

Controller

↓

Coupon Service

↓

Repository

↓

MongoDB

↓

Response
```

---

# Error Responses

Coupon Not Found

```json
{
  "success": false,
  "message": "Coupon not found."
}
```

---

Coupon Expired

```json
{
  "success": false,
  "message": "Coupon has expired."
}
```

---

Usage Limit Exceeded

```json
{
  "success": false,
  "message": "Coupon usage limit exceeded."
}
```

---

Minimum Order Not Met

```json
{
  "success": false,
  "message": "Minimum order amount not reached."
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

The Coupon API implements:

- JWT Authentication
- Role-Based Authorization
- Server-side Discount Calculation
- Coupon Validation
- Input Validation

Customers can only apply coupons.

Only administrators can create, update, or delete coupons.

---

# Related APIs

Continue with:

- 👨‍💼 Admin API
- 📦 Order API
- 💳 Checkout API
- 🛒 Cart API