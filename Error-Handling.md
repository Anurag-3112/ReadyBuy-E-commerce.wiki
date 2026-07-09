# 🚨 Error Handling

A consistent error handling strategy is essential for building reliable and maintainable applications. ReadyBuy implements centralized error handling to ensure that all API responses follow a predictable format while preventing sensitive internal information from being exposed.

Instead of handling errors individually inside controllers, all exceptions are forwarded to a global error handler responsible for logging the error and returning a standardized response.

---

# 🎯 Goals

The error handling system is designed to provide:

- Consistent API Responses
- Better Debugging
- Centralized Error Processing
- Secure Error Messages
- Improved Developer Experience
- Better Frontend Integration

---

# Error Handling Architecture

```
Client

↓

Request

↓

Route

↓

Controller

↓

Service

↓

Repository

↓

Error

↓

Global Error Handler

↓

JSON Response
```

Every unhandled exception eventually reaches the global error middleware.

---

# Error Flow

A typical request follows this flow.

```
Request

↓

Business Logic

↓

Success

↓

Response
```

If something fails

```
Request

↓

Business Logic

↓

Throw Error

↓

Global Error Handler

↓

JSON Response
```

---

# Centralized Error Handler

Instead of writing try/catch blocks everywhere, ReadyBuy uses a global error middleware.

Responsibilities

- Catch unhandled exceptions
- Log errors
- Format responses
- Hide internal implementation details
- Return appropriate HTTP status codes

---

# Standard Error Response

Every failed request follows the same response structure.

```json
{
    "success": false,
    "message": "Product not found."
}
```

This predictable format simplifies frontend error handling.

---

# Success Response

Successful requests also follow a consistent format.

```json
{
    "success": true,
    "message": "Product created successfully.",
    "data": {}
}
```

Using consistent responses reduces conditional logic on the frontend.

---

# Error Categories

ReadyBuy classifies errors into several categories.

```
Validation Errors

↓

Authentication Errors

↓

Authorization Errors

↓

Business Logic Errors

↓

Database Errors

↓

Server Errors
```

Each category maps to an appropriate HTTP status code.

---

# Validation Errors

Validation occurs before business logic.

Workflow

```
Request

↓

Zod Validation

↓

Validation Failed

↓

400 Bad Request
```

Example

```json
{
    "success": false,
    "message": "Invalid request data."
}
```

---

# Authentication Errors

Authentication errors occur when users fail to provide valid credentials.

Examples

- Missing JWT
- Invalid JWT
- Expired JWT

Response

```json
{
    "success": false,
    "message": "Authentication required."
}
```

Status Code

```
401 Unauthorized
```

---

# Authorization Errors

Authorization errors occur when authenticated users lack permission.

Example

```
Customer

↓

Admin Route

↓

403 Forbidden
```

Response

```json
{
    "success": false,
    "message": "Access denied."
}
```

---

# Resource Not Found

Returned when requested data does not exist.

Examples

- Product
- User
- Category
- Order

Response

```json
{
    "success": false,
    "message": "Resource not found."
}
```

Status Code

```
404 Not Found
```

---

# Business Logic Errors

Business rules may reject valid requests.

Examples

- Coupon expired
- Insufficient stock
- Duplicate email
- Invalid order status

Response

```json
{
    "success": false,
    "message": "Coupon has expired."
}
```

---

# Database Errors

Unexpected database issues are handled centrally.

Examples

- Connection failure
- Duplicate key
- Query failure

The client receives a generic message while detailed logs remain internal.

---

# Internal Server Errors

Unexpected exceptions result in:

```
500 Internal Server Error
```

Example

```json
{
    "success": false,
    "message": "Something went wrong."
}
```

Stack traces are never exposed in production.

---

# HTTP Status Codes

ReadyBuy uses standard HTTP status codes.

| Status | Meaning |
|---------|---------|
| 200 | Success |
| 201 | Resource Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Entity |
| 500 | Internal Server Error |

---

# Error Lifecycle

```
Request

↓

Controller

↓

Service

↓

Exception

↓

Global Error Handler

↓

JSON Response
```

This lifecycle remains consistent across all modules.

---

# Logging Errors

Errors should be logged before responding.

Typical information includes:

- Timestamp
- Route
- HTTP Method
- User ID (if available)
- Error Message
- Stack Trace

Detailed logs assist in debugging while keeping API responses safe.

---

# Production vs Development

Development

```
Detailed Error

↓

Stack Trace

↓

Console
```

Production

```
Generic Error

↓

Client

↓

Detailed Logs

↓

Server
```

Sensitive implementation details are never exposed publicly.

---

# Async Error Handling

Most backend operations use async/await.

Errors from asynchronous functions should be forwarded to the global error handler instead of being silently ignored.

This ensures consistent behavior regardless of where an exception occurs.

---

# Common Error Scenarios

Authentication

```
Invalid Token

↓

401
```

Authorization

```
Access Denied

↓

403
```

Validation

```
Invalid Input

↓

400
```

Resource

```
Not Found

↓

404
```

Unexpected

```
Server Error

↓

500
```

---

# Frontend Integration

The frontend can rely on a predictable response format.

Example

```
API Response

↓

success = false

↓

Display Toast

↓

Allow Retry
```

This keeps UI error handling simple and consistent.

---

# Best Practices

ReadyBuy follows these error handling practices.

- Centralize error handling
- Use meaningful error messages
- Return appropriate HTTP status codes
- Never expose sensitive information
- Log unexpected failures
- Validate requests before business logic
- Handle asynchronous errors consistently

---

# Future Enhancements

Planned improvements include:

- Custom Error Classes
- Structured Logging
- Correlation IDs
- Error Tracking with Sentry
- Retry Policies
- Dead Letter Queue Integration
- Distributed Tracing

---

# Benefits

The centralized error handling strategy provides:

- Consistent API responses
- Easier debugging
- Improved maintainability
- Better frontend integration
- Safer production deployments
- Cleaner controller and service code

---

# 📚 Related Documentation

Continue with:

- Logging & Monitoring
- Testing Strategy
- Future Roadmap
- API Reference