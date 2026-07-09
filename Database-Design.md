# 🗄 Database Design

The ReadyBuy database is designed using MongoDB and follows a document-oriented approach. Each collection represents a major business entity, while relationships are maintained using document references where appropriate.

The schema is designed to support scalability, efficient querying, and future expansion without major structural changes.

---

# 🎯 Goals

The database design aims to provide:

- Efficient data retrieval
- Minimal duplication
- Easy scalability
- Flexible schema evolution
- Strong relationship management
- High read performance
- Clean separation between business entities

---

# Database Overview

```
                MongoDB

                  │

    ┌─────────────┼─────────────┐

    ▼             ▼             ▼

 Users        Products     Categories

    │             │

    │             ▼

    │          Orders

    │             ▲

    │             │

 RefreshTokens  Coupons
```

---

# Collections

ReadyBuy currently contains the following collections.

| Collection | Purpose |
|------------|----------|
| Users | Customer & Admin Accounts |
| Products | Product Catalog |
| Categories | Product Categories |
| Orders | Customer Orders |
| Coupons | Promotional Discounts |
| RefreshTokens | Authentication Sessions |

---

# Users Collection

Stores account information.

```
{
    _id,

    name,

    email,

    password,

    role,

    status,

    profileImage,

    createdAt,

    updatedAt
}
```

Relationships

```
User

├── Orders

├── Refresh Tokens

└── Cart (Future)
```

---

# Products Collection

Stores all products available for purchase.

```
{
    _id,

    name,

    slug,

    description,

    brand,

    category,

    price,

    discountPrice,

    images,

    stock,

    featured,

    status,

    createdAt
}
```

Relationships

```
Product

↓

Category
```

---

# Categories Collection

Stores product categories.

```
{
    _id,

    name,

    slug,

    image,

    status
}
```

One category can contain many products.

---

# Orders Collection

Stores completed purchases.

```
{
    _id,

    orderNumber,

    user,

    items,

    shippingAddress,

    paymentMethod,

    paymentStatus,

    coupon,

    subtotal,

    discount,

    totalAmount,

    orderStatus,

    createdAt
}
```

Relationships

```
Order

├── User

├── Products

└── Coupon
```

---

# Coupons Collection

```
{
    _id,

    code,

    discountType,

    discountValue,

    minimumOrderAmount,

    usageLimit,

    usedCount,

    expiryDate,

    status
}
```

---

# Refresh Tokens Collection

Stores active login sessions.

```
{
    _id,

    user,

    token,

    expiresAt,

    createdAt
}
```

Using a separate collection allows multiple active sessions and secure logout.

---

# Relationships

```
User

│

├──────── Orders

│

├──────── RefreshTokens

│

└──────── Cart (Future)
```

---

```
Category

│

└──────── Products
```

---

```
Coupon

│

└──────── Orders
```

---

# Referencing Strategy

ReadyBuy primarily uses MongoDB ObjectId references.

Example

```
Product

↓

category: ObjectId
```

Instead of embedding entire documents, references reduce duplication and simplify updates.

---

# Indexing Strategy

Important indexes include:

Users

- email
- role

Products

- slug
- category
- featured

Orders

- user
- orderStatus
- createdAt

Coupons

- code
- expiryDate

Indexes improve:

- Search
- Filtering
- Sorting
- Pagination

---

# Aggregation

MongoDB aggregation pipelines are used for analytics.

Examples

- Monthly Revenue
- Top Selling Products
- Sales by Category
- Customer Statistics

Aggregation keeps reporting efficient without loading unnecessary data into application memory.

---

# Pagination

Large collections use pagination.

Example

```
GET /products?page=2&limit=20
```

Benefits

- Faster responses
- Reduced memory usage
- Better frontend performance

---

# Data Integrity

The Service layer validates all business rules before writing to the database.

Examples

- Product stock
- Coupon validity
- User permissions
- Order totals

This keeps database records consistent.

---

# Future Collections

The database is designed to support additional collections without major schema changes.

Potential additions include:

- Reviews
- Wishlist
- Inventory
- Notifications
- Payments
- Vendors
- Returns
- Audit Logs

---

# Design Principles

The database follows several principles.

- Normalized references where appropriate
- Minimal duplication
- Document-oriented modeling
- Efficient indexing
- Aggregation for analytics
- Flexible schema evolution

---

# Benefits

The database design provides:

- High scalability
- Efficient querying
- Clean relationships
- Easy maintenance
- Production-ready organization

---

# 📚 Related Documentation

Continue with:

- Redis Caching
- RabbitMQ Integration
- Cloudinary Integration
- Security
- Performance Optimization