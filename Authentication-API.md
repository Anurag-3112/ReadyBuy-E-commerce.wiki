# 🔐 Authentication API

The Authentication API is responsible for user registration, login, session management, JWT authentication, and secure access to protected resources.

ReadyBuy uses **JWT (JSON Web Token)** with **Access Tokens** and **Refresh Tokens** to provide secure, scalable authentication while minimizing repeated logins.

---

# Base Endpoint

```text
/api/v1/auth
```

---

# Authentication Flow

```
Register/Login

↓

Validate Credentials

↓

Generate Access Token

↓

Generate Refresh Token

↓

Return Tokens

↓

Frontend Stores Tokens

↓

Protected APIs

↓

JWT Verification
```

---

# Access Token

Access Tokens are short-lived JWTs used to authenticate API requests.

Example Header

```http
Authorization: Bearer <access_token>
```

---

# Refresh Token

Refresh Tokens are used to obtain new Access Tokens without requiring the user to log in again.

```
Access Token Expired

↓

Send Refresh Token

↓

Generate New Access Token

↓

Continue Session
```

---

# Authentication Endpoints

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| POST | `/register` | Register a new user | ❌ |
| POST | `/login` | Login | ❌ |
| POST | `/refresh-token` | Generate new access token | ❌ |
| POST | `/logout` | Logout user | 🔒 |
| GET | `/profile` | Get current user | 🔒 |

---

# Register User

Creates a new customer account.

## Endpoint

```http
POST /api/v1/auth/register
```

---

## Request Body

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "Password@123"
}
```

---

## Success Response

**201 Created**

```json
{
  "success": true,
  "message": "User registered successfully.",
  "data": {
    "user": {
      "_id": "...",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "CUSTOMER"
    }
  }
}
```

---

## Possible Errors

| Status | Reason |
|--------|--------|
| 400 | Invalid request |
| 409 | Email already exists |

---

# Login

Authenticates a user and returns JWT tokens.

## Endpoint

```http
POST /api/v1/auth/login
```

---

## Request Body

```json
{
  "email": "john@example.com",
  "password": "Password@123"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Login successful.",
  "data": {
    "user": {
      "_id": "...",
      "name": "John Doe",
      "email": "john@example.com",
      "role": "CUSTOMER"
    },
    "accessToken": "...",
    "refreshToken": "..."
  }
}
```

---

## Possible Errors

| Status | Reason |
|--------|--------|
| 400 | Invalid credentials |
| 401 | Authentication failed |

---

# Refresh Access Token

Generates a new access token using a valid refresh token.

## Endpoint

```http
POST /api/v1/auth/refresh-token
```

---

## Request Body

```json
{
  "refreshToken": "<refresh_token>"
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Access token generated successfully.",
  "data": {
    "accessToken": "..."
  }
}
```

---

## Possible Errors

| Status | Reason |
|--------|--------|
| 401 | Invalid refresh token |
| 401 | Expired refresh token |

---

# Logout

Invalidates the current refresh token and ends the user session.

🔒 **Authentication Required**

## Endpoint

```http
POST /api/v1/auth/logout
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
  "message": "Logged out successfully."
}
```

---

# Get Current User

Returns the authenticated user's profile.

🔒 **Authentication Required**

## Endpoint

```http
GET /api/v1/auth/profile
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
    "role": "CUSTOMER"
  }
}
```

---

# JWT Authentication

All protected endpoints require an access token.

Example

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

---

# Authentication Middleware

Every protected request follows this flow.

```
Request

↓

JWT Middleware

↓

Verify Token

↓

Extract User

↓

Next()

↓

Controller
```

---

# Token Lifecycle

```
Login

↓

Access Token (15 min)

↓

Refresh Token (7 days)

↓

Access Token Expires

↓

Refresh Token

↓

New Access Token
```

---

# Role-Based Authorization

ReadyBuy currently supports two roles.

```
CUSTOMER

ADMIN
```

Example

```
Authentication

↓

Read User Role

↓

Authorized?

↓

Continue
```

---

# Error Responses

Invalid Token

```json
{
  "success": false,
  "message": "Invalid token."
}
```

---

Expired Token

```json
{
  "success": false,
  "message": "Access token expired."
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

# Security Notes

Authentication includes:

- JWT Access Tokens
- Refresh Tokens
- Password Hashing (bcrypt)
- Role-Based Authorization
- Protected Routes
- Server-side Validation

Future improvements:

- Multi-Factor Authentication (MFA)
- OAuth Login (Google/GitHub)
- Device Management
- Login Notifications

---

# Related APIs

Continue with:

- 👤 User API
- 🛍 Product API
- 📂 Category API
- 🛒 Cart API
- 💳 Checkout API
- 📦 Order API
- 🎟 Coupon API
- 👨‍💼 Admin API