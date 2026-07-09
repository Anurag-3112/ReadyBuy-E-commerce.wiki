# 🛍 Product API

The Product API provides endpoints for browsing, searching, filtering, and managing products. It serves both customers and administrators while following RESTful principles and a consistent response format.

Customers can browse the catalog, while administrators can create, update, and manage products.

---

# Base Endpoint

```text
/api/v1/products
```

Administrator endpoints

```text
/api/v1/admin/products
```

---

# Product Endpoints

## Public

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/products` | Get products | ❌ |
| GET | `/products/:slug` | Product details | ❌ |

---

## Administrator

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| POST | `/admin/products` | Create product | 👨‍💼 |
| PATCH | `/admin/products/:id` | Update product | 👨‍💼 |
| DELETE | `/admin/products/:id` | Delete product | 👨‍💼 |

---

# Get Products

Returns a paginated list of products.

## Endpoint

```http
GET /api/v1/products
```

---

## Query Parameters

| Parameter | Description |
|-----------|-------------|
| page | Page number |
| limit | Records per page |
| search | Search keyword |
| category | Category filter |
| brand | Brand filter |
| featured | Featured products |
| sort | Sort field |
| order | asc / desc |

---

## Example

```http
GET /api/v1/products?page=1&limit=12
```

---

Search

```http
GET /api/v1/products?search=iphone
```

---

Category Filter

```http
GET /api/v1/products?category=electronics
```

---

Sorting

```http
GET /api/v1/products?sort=price&order=asc
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "products": [],
    "pagination": {
      "page": 1,
      "limit": 12,
      "total": 120
    }
  }
}
```

---

# Get Product Details

Returns a single product.

## Endpoint

```http
GET /api/v1/products/:slug
```

---

Example

```http
GET /api/v1/products/iphone-15-pro
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "_id": "...",
    "name": "iPhone 15 Pro",
    "slug": "iphone-15-pro",
    "price": 99999,
    "category": {},
    "images": []
  }
}
```

---

# Create Product

Creates a new product.

👨‍💼 Admin Only

## Endpoint

```http
POST /api/v1/admin/products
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
  "name": "iPhone 15 Pro",
  "description": "Flagship smartphone",
  "price": 99999,
  "brand": "Apple",
  "category": "categoryId",
  "stock": 50,
  "featured": true
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Product created successfully."
}
```

---

# Update Product

Updates an existing product.

👨‍💼 Admin Only

## Endpoint

```http
PATCH /api/v1/admin/products/:id
```

---

## Request Body

```json
{
  "price": 94999,
  "stock": 75
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Product updated successfully."
}
```

---

# Delete Product

Deletes a product.

👨‍💼 Admin Only

## Endpoint

```http
DELETE /api/v1/admin/products/:id
```

---

## Success Response

```json
{
  "success": true,
  "message": "Product deleted successfully."
}
```

---

# Product Object

```json
{
  "_id": "...",
  "name": "iPhone 15 Pro",
  "slug": "iphone-15-pro",
  "description": "Flagship smartphone",
  "brand": "Apple",
  "category": "...",
  "price": 99999,
  "discountPrice": 94999,
  "images": [],
  "stock": 50,
  "featured": true,
  "status": "ACTIVE",
  "createdAt": "...",
  "updatedAt": "..."
}
```

---

# Searching

Supported search fields

- Product Name
- Brand
- Slug

Example

```http
GET /products?search=apple
```

---

# Filtering

Supported filters

- Category
- Brand
- Featured
- Price Range
- Status

Example

```http
GET /products?category=electronics&brand=apple
```

---

# Sorting

Available sorting options

```http
GET /products?sort=price&order=asc
```

```http
GET /products?sort=createdAt&order=desc
```

```http
GET /products?sort=name&order=asc
```

---

# Pagination

Example

```http
GET /products?page=2&limit=20
```

Response

```json
{
  "page": 2,
  "limit": 20,
  "total": 140,
  "totalPages": 7
}
```

---

# Request Lifecycle

```
Client

↓

Authentication (Admin Only)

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

Product Not Found

```json
{
  "success": false,
  "message": "Product not found."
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

The Product API includes:

- JWT Authentication
- Role-Based Authorization
- Zod Validation
- Cloudinary Image Upload
- Server-side Validation

Only administrators can create, update, or delete products.

---

# Related APIs

Continue with:

- 📂 Category API
- 🛒 Cart API
- 💳 Checkout API
- 📦 Order API
- 🎟 Coupon API
- 👨‍💼 Admin API