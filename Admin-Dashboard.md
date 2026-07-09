# 👨‍💼 Admin Dashboard

The Admin Dashboard is the central management interface of ReadyBuy. It enables administrators to monitor business performance, manage platform resources, and perform operational tasks from a single location.

The dashboard is designed to provide real-time insights into the platform while maintaining a clean, modular, and scalable architecture.

---

# 🎯 Responsibilities

The Admin Dashboard is responsible for:

- Business Analytics
- Product Management
- Category Management
- User Management
- Order Management
- Coupon Management
- Inventory Monitoring
- Sales Reporting

---

# 🏗 Dashboard Architecture

```
Admin

↓

Authentication

↓

Authorization

↓

Admin Routes

↓

Controller

↓

Service

↓

Repositories

↓

MongoDB

↓

Redis

↓

Dashboard Response
```

Only authenticated administrators can access dashboard resources.

---

# Dashboard Modules

```
Admin Dashboard

│

├── Overview

├── Products

├── Categories

├── Orders

├── Users

├── Coupons

├── Analytics

└── Settings (Future)
```

Each module is independent and follows the same backend architecture.

---

# Dashboard Overview

The dashboard home provides a high-level summary of the business.

Typical metrics include:

- Total Revenue
- Total Orders
- Total Products
- Total Categories
- Total Customers
- Active Coupons

Example

```
Dashboard

├── Revenue

├── Orders

├── Products

├── Customers

└── Recent Activity
```

---

# Dashboard Workflow

```
Admin Login

↓

Dashboard

↓

Fetch Statistics

↓

Redis Cache

↓

MongoDB

↓

Return Dashboard Data
```

Frequently accessed statistics are cached for better performance.

---

# Statistics Cards

The dashboard displays key business metrics.

Example cards

```
Revenue

₹245,000
```

```
Orders

1,245
```

```
Customers

684
```

```
Products

126
```

These values update automatically as new data becomes available.

---

# Analytics Dashboard

The Analytics section provides business intelligence.

Available statistics

- Revenue
- Orders
- Customers
- Products
- Coupon Usage

Future metrics

- Conversion Rate
- Customer Retention
- Average Order Value
- Cart Abandonment

---

# Revenue Analytics

Revenue data is generated using MongoDB aggregation.

Example

```
Orders

↓

Aggregation

↓

Monthly Revenue

↓

Dashboard
```

Supported views

- Daily
- Weekly
- Monthly
- Yearly

---

# Sales Charts

Charts help administrators visualize business trends.

Examples

```
Monthly Revenue

↓

Bar Chart
```

```
Orders

↓

Line Chart
```

```
Categories

↓

Pie Chart
```

The frontend uses Chart.js for visualization.

---

# Recent Orders

The dashboard displays the latest customer orders.

Information shown

- Order Number
- Customer
- Total
- Status
- Date

Example

```
#RB1024

John Doe

₹2,450

Processing
```

Administrators can quickly navigate to detailed order pages.

---

# Low Stock Monitoring

Products with low inventory are highlighted.

Workflow

```
Product

↓

Stock < Threshold

↓

Dashboard Alert
```

Benefits

- Prevent stock shortages
- Improve inventory planning
- Faster restocking

---

# Product Management

Administrators can manage products directly from the dashboard.

Features

- Create Product
- Edit Product
- Delete Product
- Search
- Filter
- Pagination

Workflow

```
Dashboard

↓

Products

↓

Create

↓

Save

↓

Product Available
```

---

# Category Management

Administrators can:

- Create Categories
- Edit Categories
- Delete Categories
- Upload Images
- Manage Status

All operations use the Category Module.

---

# Order Management

Administrators can:

- View Orders
- Search Orders
- Update Status
- View Customer Details

Workflow

```
Dashboard

↓

Orders

↓

Select Order

↓

Update Status

↓

Save
```

---

# User Management

The dashboard provides complete user administration.

Features

- Search Users
- View Profiles
- Update Roles
- Activate Users
- Deactivate Users
- Delete Users

Only administrators have access to these operations.

---

# Coupon Management

Administrators can manage promotional campaigns.

Available actions

- Create Coupon
- Edit Coupon
- Delete Coupon
- Activate
- Deactivate
- View Usage

Coupon statistics help evaluate campaign performance.

---

# Dashboard Repository

Repositories provide dashboard data using MongoDB aggregation.

Typical operations

```
Revenue

↓

Aggregate Orders

↓

Monthly Statistics
```

Repository responsibilities include:

- Dashboard Statistics
- Revenue Aggregation
- Order Counts
- Product Counts
- User Counts

---

# Dashboard Service

The Service layer coordinates multiple modules.

Responsibilities

- Aggregate Statistics
- Business Calculations
- Dashboard Summary
- Analytics Processing
- Cache Management

The service layer combines information from:

- Orders
- Products
- Users
- Categories
- Coupons

---

# Dashboard Controller

Controllers remain lightweight.

Responsibilities

- Receive Request
- Call Dashboard Service
- Return Response

Controllers never execute aggregation queries directly.

---

# API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/admin/dashboard` | Dashboard Overview |
| GET | `/admin/stats` | Business Statistics |
| GET | `/admin/analytics` | Analytics Data |
| GET | `/admin/revenue` | Revenue Report |

Additional module endpoints

```
/admin/products

/admin/orders

/admin/users

/admin/categories

/admin/coupons
```

---

# Request Lifecycle

```
Admin

↓

GET /admin/dashboard

↓

Authentication

↓

Authorization

↓

Controller

↓

Dashboard Service

↓

Repositories

↓

Redis

↓

MongoDB

↓

Response
```

---

# Redis Integration

Dashboard statistics are cached.

```
Dashboard Request

↓

Redis

↓

Cache Hit

↓

Return Statistics
```

Cache miss

```
Redis

↓

MongoDB

↓

Aggregation

↓

Store Cache

↓

Return Response
```

Caching significantly improves dashboard performance.

---

# Security

Dashboard access requires:

- JWT Authentication
- Admin Role
- Input Validation

Customers cannot access administrative endpoints.

---

# Error Handling

Example response

```json
{
    "success": false,
    "message": "Access denied."
}
```

Common errors

- Unauthorized
- Invalid Token
- Dashboard Data Unavailable
- Aggregation Failure

---

# Engineering Decisions

The Admin Dashboard follows:

- Layered Architecture
- Repository Pattern
- Service Layer Pattern
- MongoDB Aggregation
- Redis Caching
- RESTful API Design

Separating analytics from business logic keeps the dashboard scalable and maintainable.

---

# Future Enhancements

Planned improvements include:

- Real-Time Dashboard
- Live Sales Monitoring
- Inventory Forecasting
- Customer Insights
- Export Reports (PDF/Excel)
- Custom Dashboard Widgets
- Audit Logs
- Notification Center
- Role-Based Dashboard Permissions

---

# Benefits

The Admin Dashboard provides:

- Centralized administration
- Real-time business insights
- Efficient resource management
- Fast analytics through caching
- Scalable reporting architecture
- Production-ready monitoring

---

# 📚 Related Documentation

Continue with:

- API Reference
- Redis Caching
- RabbitMQ Integration
- Cloudinary Integration
- Security
- Performance Optimization
- Database Design