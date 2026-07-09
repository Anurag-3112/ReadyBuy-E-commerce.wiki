# ⚙️ Backend Architecture

The ReadyBuy backend is built using a **modular layered architecture** that separates routing, business logic, data access, and infrastructure concerns.

This architecture keeps the codebase clean, scalable, testable, and easy to maintain as the application grows.

---

# 📖 Overview

The backend is responsible for:

- Authentication & Authorization
- Business Logic
- Data Validation
- Database Operations
- File Uploads
- Caching
- Asynchronous Processing
- REST API

Instead of placing all logic inside controllers, each concern is delegated to a dedicated layer.

---

# 🏗 Backend Technology Stack

| Technology | Purpose |
|------------|---------|
| Node.js | JavaScript Runtime |
| Express.js | REST API Framework |
| MongoDB | Database |
| Mongoose | ODM |
| JWT | Authentication |
| Zod | Request Validation |
| bcrypt | Password Hashing |
| Redis | Caching |
| RabbitMQ | Background Jobs |
| Cloudinary | Image Storage |
| Multer | File Upload |

---

# 📂 Project Structure

```
backend/

├── src/
│
├── config/
│
├── shared/
│   ├── middleware/
│   ├── validators/
│   ├── utils/
│   ├── constants/
│   └── errors/
│
├── modules/
│
│   ├── auth/
│   ├── users/
│   ├── products/
│   ├── categories/
│   ├── orders/
│   ├── coupons/
│   ├── admin/
│   └── uploads/
│
├── app.js
│
└── server.js
```

---

# 📦 Module Structure

Every module follows the exact same architecture.

Example:

```
products/

product.model.js

product.validation.js

product.repository.js

product.service.js

product.controller.js

product.routes.js
```

This consistency makes it easy to understand and extend the codebase.

---

# 🏛 Layered Architecture

Every request flows through the following layers.

```
Client

↓

Route

↓

Middleware

↓

Controller

↓

Service

↓

Repository

↓

MongoDB
```

Each layer has a single responsibility.

---

# 1️⃣ Routes Layer

The Routes layer defines the application's API endpoints.

Example

```
GET /products

POST /products

PATCH /products/:id

DELETE /products/:id
```

Responsibilities

- Register API endpoints
- Attach middleware
- Forward requests to controllers

Routes **never contain business logic**.

Example

```javascript
router.post(
    "/",
    authenticate,
    authorize("ADMIN"),
    validate(createProductSchema),
    createProductController
);
```

---

# 2️⃣ Middleware Layer

Middleware executes before controllers.

Typical middleware includes:

- Authentication
- Authorization
- Validation
- File Upload
- Error Handling

Example request flow

```
Request

↓

Authentication

↓

Authorization

↓

Validation

↓

Controller
```

Benefits

- Reusable
- Consistent
- Keeps controllers clean

---

# Authentication Middleware

Responsibilities

- Read JWT
- Verify token
- Extract user
- Attach user to request

```
Authorization

↓

Verify JWT

↓

req.user

↓

Next()
```

---

# Authorization Middleware

Role-based authorization prevents unauthorized access.

Example

```
Customer

↓

Denied

↓

Admin Route
```

```
Admin

↓

Allowed

↓

Controller
```

---

# Validation Middleware

All incoming requests are validated using **Zod**.

Example

```
Request

↓

Validate

↓

Success

↓

Controller
```

Invalid requests never reach business logic.

---

# 3️⃣ Controller Layer

Controllers are intentionally lightweight.

Responsibilities

- Read request
- Call service
- Return response

Controllers should **not**:

- Access MongoDB
- Calculate totals
- Apply coupons
- Generate JWTs

Example

```
Request

↓

Controller

↓

Service

↓

Response
```

---

# 4️⃣ Service Layer

The Service layer contains the application's business rules.

Typical responsibilities

- Product creation
- Coupon validation
- JWT generation
- Order calculation
- Stock validation
- Permission checks

Example

```
Controller

↓

Service

↓

Repository
```

The service layer is independent of Express.

This makes it easier to unit test.

---

# Example Business Logic

```
Create Order

↓

Validate User

↓

Validate Stock

↓

Apply Coupon

↓

Calculate Total

↓

Create Order

↓

Reduce Inventory

↓

Publish RabbitMQ Event
```

Everything above belongs inside the Service layer.

---

# 5️⃣ Repository Layer

Repositories are responsible for database communication.

Only repositories interact with MongoDB.

Responsibilities

- CRUD operations
- Aggregation
- Pagination
- Filtering
- Searching

Example

```
Repository

↓

MongoDB

↓

Return Result
```

Example methods

```
findById()

findOne()

create()

update()

delete()

aggregate()

paginate()
```

---

# Why Use Repositories?

Instead of

```
Controller

↓

MongoDB
```

ReadyBuy uses

```
Controller

↓

Service

↓

Repository

↓

MongoDB
```

Benefits

- Cleaner code
- Easier testing
- Easier migration
- Better organization

---

# Database Layer

MongoDB stores persistent application data.

Collections

```
Users

Products

Categories

Orders

Coupons

RefreshTokens
```

Each collection has a dedicated Mongoose model.

---

# Request Lifecycle

A typical request flows through every layer.

```
React

↓

Axios

↓

Express Route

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

Repository

↓

Service

↓

Controller

↓

JSON Response
```

Every endpoint follows this lifecycle.

---

# Error Handling

Errors are centralized.

```
Controller

↓

Throw Error

↓

Global Error Middleware

↓

JSON Response
```

Example response

```json
{
    "success": false,
    "message": "Product not found."
}
```

Benefits

- Consistent API responses
- Less duplicate code
- Easier debugging

---

# API Response Structure

Success

```json
{
    "success": true,
    "message": "Product created successfully.",
    "data": {}
}
```

Error

```json
{
    "success": false,
    "message": "Validation failed."
}
```

A consistent response format simplifies frontend integration.

---

# Dependency Flow

The backend enforces one-way dependencies.

```
Routes

↓

Controllers

↓

Services

↓

Repositories

↓

Database
```

A lower layer never depends on a higher layer.

This keeps the architecture predictable and maintainable.

---

# Module Communication

Modules communicate through services rather than directly accessing each other's repositories.

Example

```
Order Service

↓

Product Service

↓

Inventory Validation
```

This reduces coupling between modules.

---

# Background Processing

Some operations are handled asynchronously.

```
Create Order

↓

Save Database

↓

Publish Event

↓

RabbitMQ

↓

Worker

↓

Send Email

↓

Update Analytics
```

Advantages

- Faster response times
- Better scalability
- Decoupled architecture

---

# Caching Strategy

Frequently accessed data is cached.

```
API Request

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

Response
```

Resources typically cached

- Products
- Categories
- Dashboard Statistics

---

# Security Pipeline

Every protected request passes through multiple security checks.

```
Request

↓

CORS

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

Database
```

Implemented security

- JWT Authentication
- Refresh Tokens
- Password Hashing
- RBAC
- Zod Validation

Planned improvements

- Helmet
- Rate Limiting
- CSRF Protection
- XSS Prevention

---

# Backend Design Principles

ReadyBuy follows several software engineering principles.

- Separation of Concerns
- Single Responsibility Principle
- DRY
- Layered Architecture
- Repository Pattern
- Service Layer Pattern
- Modular Design
- RESTful API Design

---

# Benefits of This Architecture

- Easy to understand
- Easy to test
- Easy to extend
- Consistent structure
- Reusable business logic
- Cleaner controllers
- Better scalability
- Production-ready design

---

# 📚 Related Documentation

Continue with:

- Frontend Architecture
- Authentication
- Database Design
- API Reference
- Redis Caching
- RabbitMQ
- Security
- Performance Optimization