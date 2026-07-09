# 📡 API Overview

ReadyBuy exposes a RESTful API that powers both the customer-facing storefront and the administrator dashboard.

The API follows consistent design principles, making it predictable, scalable, and easy to integrate with frontend applications or third-party services.

---

# Base URL

Development

```text
http://localhost:5001/api/v1
```

Production

```text
https://your-api-domain.com/api/v1
```

All endpoints shown in this documentation assume the `/api/v1` prefix.

---

# API Architecture

```
Client

↓

HTTPS Request

↓

Express Router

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

JSON Response
```

---

# Request Format

The API accepts JSON requests.

Example

```http
POST /auth/login
Content-Type: application/json
```

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

---

# Response Format

Every successful response follows the same structure.

```json
{
  "success": true,
  "message": "Request completed successfully.",
  "data": {}
}
```

---

Every failed request follows the same format.

```json
{
  "success": false,
  "message": "Something went wrong."
}
```

---

# Authentication

Protected endpoints require a JWT access token.

Example

```http
Authorization: Bearer <access_token>
```

Endpoints that require authentication are marked with:

🔒 Authentication Required

Endpoints that require administrator access are marked with:

👨‍💼 Admin Only

---

# HTTP Methods

| Method | Purpose |
|---------|----------|
| GET | Retrieve data |
| POST | Create resource |
| PATCH | Update resource |
| DELETE | Delete resource |

---

# HTTP Status Codes

| Code | Meaning |
|------|----------|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Validation Failed |
| 500 | Internal Server Error |

---

# Pagination

List endpoints support pagination.

Example

```http
GET /products?page=2&limit=20
```

Query Parameters

| Parameter | Description |
|-----------|-------------|
| page | Page number |
| limit | Number of records |

---

# Searching

Many endpoints support searching.

Example

```http
GET /products?search=iphone
```

---

# Filtering

Example

```http
GET /products?category=electronics
```

Multiple filters can be combined.

---

# Sorting

Example

```http
GET /products?sort=price&order=asc
```

---

# Error Responses

Example

```json
{
  "success": false,
  "message": "Product not found."
}
```

---

# Versioning

ReadyBuy uses URI versioning.

```
/api/v1/
```

Future versions

```
/api/v2/

/api/v3/
```

---

# Rate Limiting (Planned)

Production deployments should implement rate limiting.

Example

```
100 Requests

↓

15 Minutes

↓

429 Too Many Requests
```

---

# API Modules

The API is organized into the following modules.

| Module | Base Endpoint |
|---------|---------------|
| Authentication | `/auth` |
| Users | `/users` |
| Products | `/products` |
| Categories | `/categories` |
| Cart | `/cart` |
| Checkout | `/checkout` |
| Orders | `/orders` |
| Coupons | `/coupons` |
| Admin | `/admin` |

---

# Next Documentation

Continue with:

- 🔐 Authentication API
- 👤 User API
- 🛍 Product API
- 📂 Category API
- 🛒 Cart API
- 💳 Checkout API
- 📦 Order API
- 🎟 Coupon API
- 👨‍💼 Admin API