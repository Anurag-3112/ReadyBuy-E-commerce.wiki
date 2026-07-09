# 📂 Category API

The Category API manages product categories used throughout the ReadyBuy platform. Categories help organize the product catalog, simplify navigation, and enable customers to filter products efficiently.

Customers can retrieve category information, while administrators can create, update, and manage categories.

---

# Base Endpoint

```text
/api/v1/categories
```

Administrator endpoints

```text
/api/v1/admin/categories
```

---

# Category Endpoints

## Public

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/categories` | Get all categories | ❌ |
| GET | `/categories/:slug` | Get category details | ❌ |

---

## Administrator

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| POST | `/admin/categories` | Create category | 👨‍💼 |
| PATCH | `/admin/categories/:id` | Update category | 👨‍💼 |
| DELETE | `/admin/categories/:id` | Delete category | 👨‍💼 |

---

# Get Categories

Returns all active categories.

## Endpoint

```http
GET /api/v1/categories
```

---

## Query Parameters

| Parameter | Description |
|-----------|-------------|
| page | Page number |
| limit | Number of records |
| search | Search by category name |
| status | Filter by status |

---

## Example

```http
GET /api/v1/categories?page=1&limit=20
```

---

Search

```http
GET /api/v1/categories?search=electronics
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "categories": [],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 12
    }
  }
}
```

---

# Get Category Details

Returns details of a single category.

## Endpoint

```http
GET /api/v1/categories/:slug
```

---

Example

```http
GET /api/v1/categories/electronics
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "_id": "...",
    "name": "Electronics",
    "slug": "electronics",
    "image": "https://...",
    "status": "ACTIVE"
  }
}
```

---

# Create Category

Creates a new category.

👨‍💼 Admin Only

## Endpoint

```http
POST /api/v1/admin/categories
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
  "name": "Electronics",
  "description": "Electronic devices and accessories",
  "status": "ACTIVE"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Category created successfully."
}
```

---

# Update Category

Updates an existing category.

👨‍💼 Admin Only

## Endpoint

```http
PATCH /api/v1/admin/categories/:id
```

---

## Request Body

```json
{
  "name": "Consumer Electronics",
  "status": "ACTIVE"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Category updated successfully."
}
```

---

# Delete Category

Deletes a category.

👨‍💼 Admin Only

## Endpoint

```http
DELETE /api/v1/admin/categories/:id
```

---

## Success Response

```json
{
  "success": true,
  "message": "Category deleted successfully."
}
```

---

# Category Object

```json
{
  "_id": "...",
  "name": "Electronics",
  "slug": "electronics",
  "description": "Electronic devices and accessories",
  "image": "https://...",
  "status": "ACTIVE",
  "createdAt": "...",
  "updatedAt": "..."
}
```

---

# Searching

Categories can be searched by:

- Name
- Slug

Example

```http
GET /categories?search=electronics
```

---

# Filtering

Supported filters

- Status

Example

```http
GET /categories?status=ACTIVE
```

---

# Pagination

Example

```http
GET /categories?page=2&limit=10
```

Response

```json
{
  "page": 2,
  "limit": 10,
  "total": 35,
  "totalPages": 4
}
```

---

# Image Upload

Category images are uploaded to Cloudinary during creation or update.

Workflow

```
Upload Image

↓

Cloudinary

↓

Image URL

↓

Database

↓

Response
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

Category Not Found

```json
{
  "success": false,
  "message": "Category not found."
}
```

---

Duplicate Category

```json
{
  "success": false,
  "message": "Category already exists."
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

The Category API includes:

- JWT Authentication
- Role-Based Authorization
- Input Validation
- Cloudinary Image Upload
- Server-side Validation

Only administrators can create, update, or delete categories.

---

# Related APIs

Continue with:

- 🛒 Cart API
- 💳 Checkout API
- 📦 Order API
- 🎟 Coupon API
- 👨‍💼 Admin API