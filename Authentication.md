# 🔐 Authentication

Authentication is one of the core components of ReadyBuy. It is built using **JSON Web Tokens (JWT)** with **Access Tokens** and **Refresh Tokens** to provide a secure and scalable authentication system.

The authentication module supports user registration, login, persistent sessions, role-based authorization, and protected routes while following modern security best practices.

---

# 🎯 Goals

The authentication system is designed to provide:

- Secure user registration
- Secure login
- Password hashing
- JWT-based authentication
- Refresh token rotation
- Persistent login
- Role-Based Access Control (RBAC)
- Protected API routes
- Scalable authentication architecture

---

# 🏗 Authentication Architecture

```
Client

↓

Login Request

↓

Express Route

↓

Validation

↓

Controller

↓

Authentication Service

↓

User Repository

↓

MongoDB

↓

Generate JWT

↓

Generate Refresh Token

↓

Return Tokens
```

---

# Authentication Components

The authentication module consists of several components.

```
auth/

├── auth.routes.js

├── auth.controller.js

├── auth.service.js

├── auth.repository.js

├── auth.validation.js

└── auth.middleware.js
```

Each file has a dedicated responsibility.

---

# User Registration

During registration the backend performs several validation steps before creating a new account.

Workflow

```
User

↓

Register

↓

Validate Input

↓

Check Existing Email

↓

Hash Password

↓

Create User

↓

Generate Tokens

↓

Return Response
```

---

# Registration Validation

Before creating a user, the system validates:

- Name
- Email
- Password
- Duplicate Email

Example request

```json
{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "StrongPassword123"
}
```

---

# Password Hashing

Passwords are never stored as plain text.

Workflow

```
Password

↓

bcrypt

↓

Hashed Password

↓

MongoDB
```

Example

```
password123

↓

$2b$10$...
```

Only the hashed password is stored.

---

# User Login

The login process verifies user credentials before generating authentication tokens.

Workflow

```
User

↓

Email

Password

↓

Validate User

↓

Compare Password

↓

Generate Tokens

↓

Return User + Tokens
```

---

# Login Request

Example

```json
{
    "email": "john@example.com",
    "password": "StrongPassword123"
}
```

---

# Login Response

```json
{
    "success": true,
    "message": "Login successful.",
    "data": {
        "user": {},
        "accessToken": "...",
        "refreshToken": "..."
    }
}
```

---

# JWT Authentication

ReadyBuy uses two different JWT tokens.

| Token | Purpose |
|--------|----------|
| Access Token | Authenticate API requests |
| Refresh Token | Generate new Access Tokens |

---

# Access Token

Access tokens are short-lived.

Typical lifetime

```
15 minutes
```

Every protected request includes

```
Authorization

Bearer <access_token>
```

---

# Refresh Token

Refresh tokens are long-lived.

Typical lifetime

```
7 days
```

When an access token expires:

```
Access Token Expired

↓

Refresh Token

↓

Validate

↓

Generate New Access Token

↓

Continue Session
```

Users remain logged in without entering credentials again.

---

# Refresh Token Rotation

ReadyBuy supports refresh token rotation.

Workflow

```
Login

↓

Refresh Token A

↓

Refresh Request

↓

Invalidate Token A

↓

Generate Token B

↓

Return Token B
```

Benefits

- Better security
- Reduced token theft risk
- Session management

---

# Authentication Middleware

Every protected route uses authentication middleware.

```
Request

↓

Read Authorization Header

↓

Verify JWT

↓

Extract User

↓

Attach req.user

↓

Next()
```

Invalid tokens immediately return an unauthorized response.

---

# Authorization Header

Protected endpoints require:

```http
Authorization: Bearer <access_token>
```

Requests without a valid token are rejected.

---

# Protected Routes

Public routes

```
Register

Login

Products

Categories
```

Protected routes

```
Profile

Cart

Checkout

Orders
```

Admin routes

```
Dashboard

Products CRUD

Categories CRUD

Coupons

Users

Analytics
```

---

# Role-Based Access Control (RBAC)

ReadyBuy supports multiple user roles.

```
Customer

↓

Browse Products

Cart

Checkout

Orders
```

---

```
Admin

↓

Dashboard

Products

Users

Orders

Coupons

Analytics
```

Authorization is handled separately from authentication.

---

# Authorization Workflow

```
Authenticate User

↓

Read User Role

↓

Compare Required Role

↓

Allow Request
```

If the role does not match:

```
403 Forbidden
```

---

# Authentication Lifecycle

```
User

↓

Register

↓

Login

↓

Receive Tokens

↓

Store Access Token

↓

Protected Requests

↓

Access Token Expires

↓

Refresh Token

↓

New Access Token

↓

Continue Session
```

---

# Logout

Logging out invalidates the refresh token.

Workflow

```
User

↓

Logout

↓

Delete Refresh Token

↓

Remove Client Tokens

↓

Session Ended
```

Future requests require authentication again.

---

# Persistent Login

Users remain signed in by using refresh tokens.

```
Browser Refresh

↓

Access Token Missing

↓

Refresh Token

↓

Generate New Access Token

↓

Continue
```

This improves user experience while maintaining security.

---

# Authentication Database

Relevant collections

```
Users

RefreshTokens
```

Users store account information.

RefreshTokens manage active user sessions.

---

# Password Security

Passwords are protected using bcrypt.

Advantages

- One-way hashing
- Salt generation
- Resistant to rainbow table attacks

Passwords are never decrypted.

---

# Validation

Incoming authentication requests are validated using Zod.

Examples

Registration

- Name required
- Valid email
- Strong password

Login

- Valid email
- Password required

Invalid requests never reach the service layer.

---

# Common Authentication Errors

## Invalid Credentials

```json
{
    "success": false,
    "message": "Invalid email or password."
}
```

---

## Unauthorized

```json
{
    "success": false,
    "message": "Authentication required."
}
```

---

## Forbidden

```json
{
    "success": false,
    "message": "Access denied."
}
```

---

## Expired Token

```json
{
    "success": false,
    "message": "Token expired."
}
```

The frontend should automatically request a new access token using the refresh token.

---

# Security Best Practices

ReadyBuy follows several authentication best practices.

Implemented

- Password hashing
- JWT
- Refresh Tokens
- RBAC
- Protected Routes
- Input Validation

Recommended Enhancements

- HTTP-only Cookies
- Secure Cookies
- CSRF Protection
- Device Management
- Session Expiration
- Multi-Factor Authentication (MFA)
- Login Rate Limiting

---

# Authentication Flow Diagram

```
Register/Login

↓

Validate Request

↓

Authentication Service

↓

Database

↓

Generate Access Token

↓

Generate Refresh Token

↓

Return Tokens

↓

Authenticated Session

↓

Protected API Requests

↓

Access Token Expires

↓

Refresh Token

↓

New Access Token

↓

Continue Session
```

---

# Benefits of This Design

The authentication architecture provides:

- Stateless authentication
- Scalable API security
- Short-lived access tokens
- Long-lived sessions
- Clean separation of authentication and authorization
- Easy integration with frontend applications
- Production-ready security model

---

# 📚 Related Documentation

Continue with:

- User Management
- Product Module
- Cart Module
- Checkout Module
- Order Module
- Coupon Module
- Security
- API Reference