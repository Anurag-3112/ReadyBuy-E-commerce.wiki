# 👨‍💼 Admin API

The Admin API provides privileged endpoints for managing the ReadyBuy platform. It enables administrators to monitor business performance, manage products, users, categories, orders, and coupons, and access analytics through a centralized dashboard.

All Admin API endpoints require authentication and administrator privileges.

---

# Base Endpoint

```text
/api/v1/admin
```

---

# Authentication

Every endpoint requires:

```http
Authorization: Bearer <access_token>
```

Only users with the **ADMIN** role can access these APIs.

---

# Admin Modules

| Module | Endpoint |
|---------|----------|
| Dashboard | `/dashboard` |
| Analytics | `/analytics` |
| Users | `/users` |
| Products | `/products` |
| Categories | `/categories` |
| Orders | `/orders` |
| Coupons | `/coupons` |

---

# Dashboard Overview

Returns summary statistics displayed on the admin dashboard.

👨‍💼 Admin Only

## Endpoint

```http
GET /api/v1/admin/dashboard
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "totalUsers": 2450,
    "totalProducts": 540,
    "totalOrders": 1320,
    "totalRevenue": 1584500
  }
}
```

---

# Analytics

Returns business insights and sales analytics.

👨‍💼 Admin Only

## Endpoint

```http
GET /api/v1/admin/analytics
```

---

## Query Parameters

| Parameter | Description |
|-----------|-------------|
| period | daily, weekly, monthly, yearly |

Example

```http
GET /api/v1/admin/analytics?period=monthly
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "sales": [],
    "topProducts": [],
    "topCategories": [],
    "monthlyRevenue": []
  }
}
```

---

# Dashboard Statistics

Dashboard includes:

- Total Revenue
- Total Orders
- Total Products
- Total Customers
- Monthly Sales
- Recent Orders
- Low Stock Products
- Top Selling Products

---

# Recent Orders

Returns recently placed orders.

## Endpoint

```http
GET /api/v1/admin/orders?sort=createdAt&order=desc&limit=10
```

---

# Low Stock Products

Returns products below the configured stock threshold.

## Endpoint

```http
GET /api/v1/admin/products?stock=low
```

---

# Product Management

Product management endpoints

| Method | Endpoint |
|---------|----------|
| GET | `/admin/products` |
| POST | `/admin/products` |
| PATCH | `/admin/products/:id` |
| DELETE | `/admin/products/:id` |

Refer to the **Product API** for request and response examples.

---

# Category Management

Category endpoints

| Method | Endpoint |
|---------|----------|
| GET | `/admin/categories` |
| POST | `/admin/categories` |
| PATCH | `/admin/categories/:id` |
| DELETE | `/admin/categories/:id` |

See the **Category API** for implementation details.

---

# User Management

User management endpoints

| Method | Endpoint |
|---------|----------|
| GET | `/admin/users` |
| GET | `/admin/users/:id` |
| PATCH | `/admin/users/:id` |
| PATCH | `/admin/users/:id/status` |
| DELETE | `/admin/users/:id` |

Supported operations

- View Users
- Search Users
- Update Roles
- Activate Accounts
- Deactivate Accounts
- Delete Users

---

# Order Management

Order endpoints

| Method | Endpoint |
|---------|----------|
| GET | `/admin/orders` |
| GET | `/admin/orders/:id` |
| PATCH | `/admin/orders/:id/status` |

Administrators can:

- View Orders
- Search Orders
- Update Status
- Track Fulfillment

---

# Coupon Management

Coupon endpoints

| Method | Endpoint |
|---------|----------|
| GET | `/admin/coupons` |
| POST | `/admin/coupons` |
| PATCH | `/admin/coupons/:id` |
| DELETE | `/admin/coupons/:id` |

Supported operations

- Create Coupons
- Edit Coupons
- Delete Coupons
- View Usage Statistics

---

# Search

Most admin resources support searching.

Examples

Users

```http
GET /admin/users?search=john
```

Products

```http
GET /admin/products?search=iphone
```

Orders

```http
GET /admin/orders?search=ORD10245
```

Coupons

```http
GET /admin/coupons?search=SAVE20
```

---

# Pagination

Large datasets support pagination.

Example

```http
GET /admin/products?page=2&limit=20
```

---

# Filtering

Examples

Products

```http
GET /admin/products?category=electronics
```

Orders

```http
GET /admin/orders?status=PROCESSING
```

Users

```http
GET /admin/users?role=CUSTOMER
```

Coupons

```http
GET /admin/coupons?status=ACTIVE
```

---

# Dashboard Architecture

```
Admin Dashboard

↓

Dashboard Controller

↓

Analytics Service

↓

Repositories

↓

MongoDB

↓

Redis Cache

↓

Response
```

Frequently requested dashboard statistics are cached using Redis to improve performance.

---

# Background Processing

Certain administrative operations publish background jobs.

Examples

```
Order Updated

↓

RabbitMQ

↓

Email Notification
```

```
Product Created

↓

Analytics Update

↓

Activity Log
```

Background processing keeps API response times low.

---

# Request Lifecycle

```
Admin

↓

JWT Authentication

↓

Role Authorization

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

# Error Responses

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

Resource Not Found

```json
{
  "success": false,
  "message": "Resource not found."
}
```

---

Validation Error

```json
{
  "success": false,
  "message": "Invalid request data."
}
```

---

# Security

The Admin API implements multiple security layers.

- JWT Authentication
- Role-Based Authorization (ADMIN)
- Input Validation
- Server-side Business Validation
- Secure File Uploads
- Ownership Verification
- Audit Logging (Planned)

Administrative endpoints are inaccessible to non-admin users.

---

# Best Practices

When integrating with the Admin API:

- Always send a valid JWT access token.
- Use pagination for large datasets.
- Apply filters to minimize response sizes.
- Handle standard API error responses consistently.
- Refresh expired access tokens before retrying requests.

---

# Related APIs

- 🔐 Authentication API
- 👤 User API
- 🛍 Product API
- 📂 Category API
- 🛒 Cart API
- 💳 Checkout API
- 📦 Order API
- 🎟 Coupon API

---

# API Documentation Complete ✅

You have now documented the complete ReadyBuy REST API, covering:

- Authentication
- Users
- Products
- Categories
- Cart
- Checkout
- Orders
- Coupons
- Admin

These pages provide a comprehensive reference for frontend developers, backend contributors, and API consumers.