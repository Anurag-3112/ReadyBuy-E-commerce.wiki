# 👤 User Module

The User Module manages customer accounts, user profiles, and administrator operations related to platform users.

It serves as the central source of user information and integrates with the Authentication, Order, and Admin modules.

---

# 🎯 Responsibilities

The User Module is responsible for:

- User Registration
- User Profile Management
- User Search
- User Status Management
- Role Management
- Account Updates
- User Deletion
- Admin User Management

---

# 🏗 Module Architecture

```
Client

↓

Routes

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

Repository

↓

MongoDB
```

---

# Module Structure

```
users/

├── user.model.js

├── user.validation.js

├── user.repository.js

├── user.service.js

├── user.controller.js

└── user.routes.js
```

Every layer has a single responsibility.

---

# User Model

A user contains information required for authentication, authorization, and account management.

Example fields

```
_id

name

email

password

role

status

profileImage

createdAt

updatedAt
```

---

# User Roles

ReadyBuy currently supports two roles.

```
CUSTOMER

ADMIN
```

### Customer

Customers can:

- Browse Products
- Manage Cart
- Checkout
- View Orders
- Update Profile

---

### Admin

Administrators can additionally:

- Manage Users
- Manage Products
- Manage Categories
- Manage Orders
- Manage Coupons
- View Analytics

---

# User Status

Each user has an account status.

```
ACTIVE

INACTIVE

BLOCKED
```

Inactive or blocked users cannot authenticate until their account is reactivated.

---

# Customer Workflow

```
Register

↓

Login

↓

Browse Products

↓

Update Profile

↓

Place Orders

↓

Logout
```

---

# Administrator Workflow

```
Admin Login

↓

View Users

↓

Search Users

↓

Update Role

↓

Deactivate User

↓

Delete User
```

---

# User Registration

Registration is handled by the Authentication Module but creates a User document.

Workflow

```
Register Request

↓

Validate

↓

Hash Password

↓

Create User

↓

Return Tokens
```

---

# View Profile

Authenticated users can retrieve their own profile.

```
Client

↓

GET /users/profile

↓

Authentication

↓

User Service

↓

Repository

↓

MongoDB

↓

Profile Data
```

---

# Update Profile

Customers can update selected account information.

Supported fields include:

- Name
- Profile Image
- Phone Number (future)
- Address (future)

Sensitive fields such as role and password require dedicated endpoints.

---

# Password Updates

Password changes follow a secure process.

```
Current Password

↓

Verify Password

↓

Hash New Password

↓

Update Database
```

Passwords are always stored using bcrypt.

---

# User Search

Administrators can search users by:

- Name
- Email
- Role
- Status

Searching is combined with pagination to efficiently handle large datasets.

---

# Pagination

Large user datasets are paginated.

Example

```
GET /admin/users?page=2&limit=20
```

Benefits

- Faster responses
- Reduced memory usage
- Improved UI performance

---

# Role Management

Administrators can change user roles.

Workflow

```
Admin

↓

Select User

↓

Choose Role

↓

Validate

↓

Update Database
```

Only authorized administrators can modify user roles.

---

# Account Status Management

Administrators can enable or disable accounts.

```
Admin

↓

Deactivate User

↓

Update Status

↓

Login Prevented
```

Deactivation preserves historical data while preventing future access.

---

# Delete User

Deleting a user should be handled carefully.

Recommended workflow

```
Admin

↓

Soft Delete

↓

Hide Account

↓

Preserve Orders
```

Soft deletion prevents orphaned records and maintains order history.

---

# Relationships

```
User

├── Orders

├── Cart

├── Refresh Tokens

└── Reviews (Future)
```

The User Module acts as the parent for several related entities.

---

# API Endpoints

## Customer

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/users/profile` | Get current profile |
| PATCH | `/users/profile` | Update profile |
| PATCH | `/users/password` | Change password |

---

## Administrator

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/admin/users` | List users |
| GET | `/admin/users/:id` | User details |
| PATCH | `/admin/users/:id` | Update user |
| DELETE | `/admin/users/:id` | Delete user |

---

# Validation

All incoming requests are validated before reaching the service layer.

Examples

Create User

- Valid name
- Valid email
- Strong password

Update User

- Valid fields only
- Role validation
- Status validation

---

# Security

The User Module enforces multiple security layers.

- JWT Authentication
- Role-Based Authorization
- Password Hashing
- Input Validation
- Protected Routes

Future improvements

- Multi-Factor Authentication
- Audit Logs
- Login History
- Device Management

---

# Error Handling

Example response

```json
{
    "success": false,
    "message": "User not found."
}
```

Common errors

- User already exists
- Invalid role
- Unauthorized access
- Invalid password
- User not found

---

# Engineering Decisions

The User Module follows several design principles.

- Single Responsibility Principle
- Layered Architecture
- Repository Pattern
- Service Layer Pattern
- RESTful API Design

Business logic remains inside the service layer, while database access is isolated within repositories.

---

# Future Enhancements

Planned improvements include:

- Email Verification
- Password Reset
- Two-Factor Authentication
- User Preferences
- Notification Settings
- Address Book
- Multiple Shipping Addresses
- Account Activity Logs

---

# Benefits

This architecture provides:

- Secure account management
- Easy administration
- Scalable user operations
- Maintainable code structure
- Consistent API design

---

# 📚 Related Documentation

Continue with:

- Product Module
- Category Module
- Cart Module
- Checkout Module
- Order Module
- Coupon Module
- Admin Dashboard