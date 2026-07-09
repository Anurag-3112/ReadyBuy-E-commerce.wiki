# 👤 User API

The User API allows authenticated users to manage their profiles while providing administrators with tools to manage customer accounts.

Customers can view and update their own profile, whereas administrators have additional permissions to list users, update roles, manage account status, and delete users.

---

# Base Endpoint

```text
/api/v1/users
```

Administrator endpoints

```text
/api/v1/admin/users
```

---

# User Roles

ReadyBuy supports two user roles.

```
CUSTOMER

ADMIN
```

Permissions are enforced using Role-Based Access Control (RBAC).

---

# User Endpoints

## Customer

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/profile` | Get current profile | 🔒 |
| PATCH | `/profile` | Update profile | 🔒 |
| PATCH | `/password` | Change password | 🔒 |

---

## Administrator

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/admin/users` | List users | 👨‍💼 |
| GET | `/admin/users/:id` | User details | 👨‍💼 |
| PATCH | `/admin/users/:id` | Update user | 👨‍💼 |
| PATCH | `/admin/users/:id/status` | Update status | 👨‍💼 |
| DELETE | `/admin/users/:id` | Delete user | 👨‍💼 |

---

# Get Current Profile

Returns information about the authenticated user.

🔒 Authentication Required

## Endpoint

```http
GET /api/v1/users/profile
```

---

## Headers

```http
Authorization: Bearer <access_token>
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "_id": "...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "CUSTOMER",
    "status": "ACTIVE"
  }
}
```

---

# Update Profile

Allows users to update their personal information.

🔒 Authentication Required

## Endpoint

```http
PATCH /api/v1/users/profile
```

---

## Request Body

```json
{
  "name": "John Doe",
  "phone": "9876543210"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Profile updated successfully."
}
```

---

# Change Password

Allows authenticated users to change their password.

🔒 Authentication Required

## Endpoint

```http
PATCH /api/v1/users/password
```

---

## Request Body

```json
{
  "currentPassword": "OldPassword123",
  "newPassword": "NewPassword123"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Password changed successfully."
}
```

---

# Get All Users

Returns a paginated list of users.

👨‍💼 Admin Only

## Endpoint

```http
GET /api/v1/admin/users
```

---

## Query Parameters

| Parameter | Description |
|-----------|-------------|
| page | Page number |
| limit | Records per page |
| search | Search by name/email |
| role | Filter by role |
| status | Filter by status |

Example

```http
GET /api/v1/admin/users?page=1&limit=20&role=CUSTOMER
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "users": [],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150
    }
  }
}
```

---

# Get User Details

Returns details of a specific user.

👨‍💼 Admin Only

## Endpoint

```http
GET /api/v1/admin/users/:id
```

---

## Success Response

```json
{
  "success": true,
  "data": {
    "_id": "...",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "CUSTOMER",
    "status": "ACTIVE"
  }
}
```

---

# Update User

Updates user information.

👨‍💼 Admin Only

## Endpoint

```http
PATCH /api/v1/admin/users/:id
```

---

## Request Body

```json
{
  "name": "John Doe",
  "role": "ADMIN"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "User updated successfully."
}
```

---

# Update User Status

Activates or deactivates a user account.

👨‍💼 Admin Only

## Endpoint

```http
PATCH /api/v1/admin/users/:id/status
```

---

## Request Body

```json
{
  "status": "INACTIVE"
}
```

Possible values

```
ACTIVE

INACTIVE
```

---

## Success Response

```json
{
  "success": true,
  "message": "User status updated successfully."
}
```

---

# Delete User

Deletes a user account.

👨‍💼 Admin Only

## Endpoint

```http
DELETE /api/v1/admin/users/:id
```

---

## Success Response

```json
{
  "success": true,
  "message": "User deleted successfully."
}
```

---

# User Object

Example user resource

```json
{
  "_id": "...",
  "name": "John Doe",
  "email": "john@example.com",
  "role": "CUSTOMER",
  "status": "ACTIVE",
  "createdAt": "...",
  "updatedAt": "..."
}
```

---

# Request Lifecycle

```
Client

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

↓

Response
```

---

# Pagination

Large user lists support pagination.

Example

```http
GET /admin/users?page=2&limit=25
```

---

# Searching

Search users by:

- Name
- Email

Example

```http
GET /admin/users?search=john
```

---

# Filtering

Supported filters

```http
GET /admin/users?role=ADMIN
```

```http
GET /admin/users?status=ACTIVE
```

Filters may be combined.

---

# Error Responses

Validation Error

```json
{
  "success": false,
  "message": "Invalid request data."
}
```

---

User Not Found

```json
{
  "success": false,
  "message": "User not found."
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

The User API implements:

- JWT Authentication
- Role-Based Authorization
- Password Hashing (bcrypt)
- Input Validation
- Ownership Validation

Only administrators can manage other users.

Customers can only access and update their own profiles.

---

# Related APIs

Continue with:

- 🛍 Product API
- 📂 Category API
- 🛒 Cart API
- 💳 Checkout API
- 📦 Order API
- 🎟 Coupon API
- 👨‍💼 Admin API