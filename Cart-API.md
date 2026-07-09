# 🛒 Cart API

The Cart API allows authenticated customers to manage their shopping cart before proceeding to checkout. It supports adding products, updating quantities, removing items, viewing the cart, and clearing the cart.

The cart is persisted in the database, allowing customers to continue shopping across multiple sessions and devices.

---

# Base Endpoint

```text
/api/v1/cart
```

All Cart API endpoints require authentication.

---

# Cart Endpoints

| Method | Endpoint | Description | Auth |
|---------|----------|-------------|------|
| GET | `/cart` | Get current cart | 🔒 |
| POST | `/cart/items` | Add item to cart | 🔒 |
| PATCH | `/cart/items/:productId` | Update item quantity | 🔒 |
| DELETE | `/cart/items/:productId` | Remove item | 🔒 |
| DELETE | `/cart` | Clear cart | 🔒 |

---

# Get Cart

Returns the authenticated user's shopping cart.

🔒 Authentication Required

## Endpoint

```http
GET /api/v1/cart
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
    "items": [],
    "subtotal": 2500,
    "discount": 500,
    "total": 2000
  }
}
```

---

# Add Item to Cart

Adds a product to the shopping cart.

🔒 Authentication Required

## Endpoint

```http
POST /api/v1/cart/items
```

---

## Request Body

```json
{
  "productId": "665efc...",
  "quantity": 2
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Product added to cart successfully."
}
```

---

# Update Quantity

Updates the quantity of a cart item.

🔒 Authentication Required

## Endpoint

```http
PATCH /api/v1/cart/items/:productId
```

---

## Request Body

```json
{
  "quantity": 3
}
```

---

## Success Response

```json
{
  "success": true,
  "message": "Cart updated successfully."
}
```

---

# Remove Item

Removes a product from the cart.

🔒 Authentication Required

## Endpoint

```http
DELETE /api/v1/cart/items/:productId
```

---

## Success Response

```json
{
  "success": true,
  "message": "Item removed from cart."
}
```

---

# Clear Cart

Removes all products from the current cart.

🔒 Authentication Required

## Endpoint

```http
DELETE /api/v1/cart
```

---

## Success Response

```json
{
  "success": true,
  "message": "Cart cleared successfully."
}
```

---

# Cart Object

```json
{
  "_id": "...",
  "user": "...",
  "items": [
    {
      "product": "...",
      "quantity": 2,
      "price": 999
    }
  ],
  "subtotal": 1998,
  "discount": 0,
  "total": 1998,
  "updatedAt": "..."
}
```

---

# Cart Item Object

```json
{
  "product": {
    "_id": "...",
    "name": "Wireless Mouse",
    "price": 999,
    "images": []
  },
  "quantity": 2,
  "subtotal": 1998
}
```

---

# Cart Calculations

The backend recalculates totals whenever the cart changes.

```
Items

↓

Subtotal

↓

Coupon Discount

↓

Shipping (Future)

↓

Final Total
```

The frontend should never calculate the final payable amount.

---

# Inventory Validation

Every cart operation validates product inventory.

Workflow

```
Add Product

↓

Product Exists?

↓

Stock Available?

↓

Update Cart

↓

Response
```

Requests exceeding available stock are rejected.

---

# Request Lifecycle

```
Client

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

Updated Cart

↓

Response
```

---

# Error Responses

Product Not Found

```json
{
  "success": false,
  "message": "Product not found."
}
```

---

Insufficient Stock

```json
{
  "success": false,
  "message": "Insufficient stock available."
}
```

---

Empty Cart

```json
{
  "success": false,
  "message": "Cart is empty."
}
```

---

Validation Error

```json
{
  "success": false,
  "message": "Invalid quantity."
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

# Security

The Cart API implements:

- JWT Authentication
- User Ownership Validation
- Product Validation
- Stock Validation
- Server-side Price Calculation

Customers can only access their own carts.

---

# Related APIs

Continue with:

- 💳 Checkout API
- 📦 Order API
- 🎟 Coupon API
- 👨‍💼 Admin API