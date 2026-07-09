# 📂 Category Module

The Category Module organizes products into logical groups, making it easier for customers to browse products and for administrators to manage the product catalog.

Each product belongs to a category, allowing efficient navigation, filtering, and search across the platform.

---

# 🎯 Responsibilities

The Category Module is responsible for:

- Category CRUD
- Category Images
- Product Organization
- Product Filtering
- Category Search
- Category Status
- Category Visibility
- Pagination

---

# 🏗 Module Architecture

```
Client

↓

Routes

↓

Authentication (Admin Only)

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

Cloudinary
```

---

# Module Structure

```
categories/

├── category.model.js

├── category.validation.js

├── category.repository.js

├── category.service.js

├── category.controller.js

└── category.routes.js
```

Every layer follows the same architecture as other backend modules.

---

# Category Entity

Each category contains:

```
_id

name

slug

description

image

status

createdAt

updatedAt
```

---

# Category Lifecycle

```
Admin

↓

Create Category

↓

Upload Image

↓

Cloudinary

↓

Save Category

↓

MongoDB

↓

Visible to Customers
```

---

# Category Creation

Creating a category involves several validation steps.

```
Create Category

↓

Validate Request

↓

Generate Slug

↓

Upload Image

↓

Save Category

↓

Return Response
```

---

# Category Images

Images are uploaded to Cloudinary.

Workflow

```
Upload Image

↓

Cloudinary

↓

Image URL

↓

MongoDB

↓

Frontend
```

Benefits

- Global CDN
- Image optimization
- Reduced server storage
- Faster loading

---

# Category Status

Categories can be enabled or disabled.

```
ACTIVE

INACTIVE
```

Inactive categories remain in the database but are hidden from customers.

---

# Category Search

Administrators can search categories by:

- Name
- Slug
- Status

Example

```
GET /admin/categories?search=electronics
```

---

# Product Organization

Categories help organize products.

Example

```
Electronics

├── Mobile Phones

├── Laptops

├── Tablets
```

or

```
Fashion

├── Men

├── Women

├── Kids
```

Each product references one category.

---

# Category Filtering

Customers can filter products using categories.

Workflow

```
Homepage

↓

Select Category

↓

Products API

↓

MongoDB

↓

Filtered Products
```

Example

```
GET /products?category=electronics
```

---

# Pagination

Category lists support pagination.

Example

```
GET /admin/categories?page=1&limit=20
```

Benefits

- Reduced response size
- Better performance
- Easier navigation

---

# Category Repository

Repository responsibilities include:

- Create
- Update
- Delete
- Search
- Pagination
- Find by Slug
- Find by ID

Typical methods

```
findBySlug()

findByName()

findAll()

paginate()

update()

delete()
```

---

# Category Service

The Service layer handles business rules.

Responsibilities

- Duplicate validation
- Slug generation
- Image handling
- Status management
- Product association

No database queries exist directly inside the Service layer.

---

# Category Controller

Controllers remain lightweight.

Responsibilities

- Receive request
- Call service
- Return JSON response

Controllers never:

- Upload images
- Generate slugs
- Execute MongoDB queries

---

# Category Relationships

```
Category

│

├── Product

├── Product

├── Product

└── Product
```

One category can contain multiple products.

---

# API Endpoints

## Public

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/categories` | Get all categories |
| GET | `/categories/:slug` | Category details |

---

## Administrator

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | `/admin/categories` | Create category |
| PATCH | `/admin/categories/:id` | Update category |
| DELETE | `/admin/categories/:id` | Delete category |

---

# Request Lifecycle

```
Client

↓

GET /categories

↓

Controller

↓

Service

↓

Repository

↓

Redis

↓

MongoDB

↓

Response
```

---

# Redis Integration

Frequently requested categories are cached.

```
Client

↓

Redis

↓

Cache Hit

↓

Response
```

Cache miss

```
Redis

↓

MongoDB

↓

Update Cache

↓

Return Response
```

Benefits

- Reduced database load
- Faster navigation
- Better scalability

---

# Validation

Incoming requests are validated using Zod.

Validation includes:

- Category name required
- Unique category name
- Valid image
- Status validation

---

# Security

Administrative operations require:

- JWT Authentication
- Admin Authorization
- Input Validation

Customers can only retrieve active categories.

---

# Error Handling

Example response

```json
{
    "success": false,
    "message": "Category not found."
}
```

Common errors

- Category already exists
- Invalid image
- Duplicate slug
- Category not found
- Unauthorized access

---

# Engineering Decisions

The Category Module follows:

- Layered Architecture
- Repository Pattern
- RESTful API Design
- Cloudinary Image Storage
- Redis Caching
- Zod Validation

These decisions keep the module scalable and maintainable.

---

# Future Enhancements

Planned improvements include:

- Nested Categories
- Parent–Child Categories
- Category Analytics
- Drag-and-Drop Sorting
- Featured Categories
- Category SEO Metadata
- Category Icons

---

# Benefits

The Category Module provides:

- Better product organization
- Efficient filtering
- Consistent navigation
- Scalable catalog management
- Optimized image handling
- Fast API responses

---

# 📚 Related Documentation

Continue with:

- Cart Module
- Checkout Module
- Order Module
- Coupon Module
- Admin Dashboard
- Product Module