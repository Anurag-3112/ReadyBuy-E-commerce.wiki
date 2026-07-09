# 🛒 Cart Module

The Cart Module enables customers to add products to a temporary shopping cart before placing an order. It acts as a bridge between product discovery and the checkout process while ensuring pricing, inventory, and coupon calculations remain accurate.

The cart is designed to provide a seamless shopping experience with persistent storage, automatic total calculations, and real-time updates.

---

# 🎯 Responsibilities

The Cart Module is responsible for:

- Add Products to Cart
- Remove Products
- Update Quantity
- View Cart
- Persistent Cart
- Price Calculation
- Stock Validation
- Coupon Preview
- Cart Summary

---

# 🏗 Module Architecture

```
Client

↓

Authentication

↓

Routes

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
cart/

├── cart.model.js

├── cart.validation.js

├── cart.repository.js

├── cart.service.js

├── cart.controller.js

└── cart.routes.js
```

Every layer follows the same architectural principles used throughout ReadyBuy.

---

# Cart Entity

A cart belongs to one user and contains multiple cart items.

```
Cart

├── user

├── items

├── subtotal

├── discount

├── total

├── coupon

├── createdAt

└── updatedAt
```

---

# Cart Item

Each cart item contains:

```
Product

↓

Quantity

↓

Unit Price

↓

Subtotal
```

---

# Cart Lifecycle

```
Browse Products

↓

Add Product

↓

Update Cart

↓

Calculate Totals

↓

Apply Coupon (Optional)

↓

Checkout

↓

Create Order

↓

Clear Cart
```

---

# Add to Cart

When a customer clicks **Add to Cart**, several validations occur.

```
Customer

↓

Select Product

↓

Validate Product

↓

Check Stock

↓

Already Exists?

↓

Increase Quantity

OR

Create New Item

↓

Save Cart
```

---

# Quantity Management

Customers can modify product quantities.

```
Increase Quantity

↓

Validate Stock

↓

Update Cart

↓

Recalculate Total
```

```
Decrease Quantity

↓

Quantity > 1

↓

Update Cart

↓

Recalculate Total
```

If quantity becomes zero, the item is removed automatically.

---

# Remove Item

Removing an item follows a simple workflow.

```
Customer

↓

Remove Product

↓

Delete Cart Item

↓

Recalculate Totals

↓

Return Updated Cart
```

---

# Persistent Cart

The shopping cart is stored in MongoDB.

Benefits

- Survives browser refresh
- Available across devices
- Preserved after login
- Easier order recovery

---

# Cart Validation

Every cart update validates:

- Product exists
- Product is active
- Stock is available
- Quantity is valid

Invalid requests are rejected before updating the database.

---

# Cart Calculations

Every modification recalculates:

```
Subtotal

↓

Discount

↓

Coupon

↓

Shipping (Future)

↓

Final Total
```

Example

```
Products

₹4,500

↓

Coupon

-₹500

↓

Total

₹4,000
```

---

# Cart Summary

A cart summary contains:

```
Total Items

Subtotal

Discount

Coupon

Final Amount
```

The frontend displays this summary during checkout.

---

# Inventory Validation

Before adding or updating quantities, inventory is checked.

```
Customer

↓

Requested Quantity

↓

Available Stock

↓

Allowed?

↓

Update Cart
```

This prevents overselling.

---

# Coupon Preview

Coupons can be previewed before checkout.

Workflow

```
Coupon Code

↓

Validate Coupon

↓

Calculate Discount

↓

Update Cart Summary
```

The actual coupon validation is finalized during checkout.

---

# Cart Repository

Repository responsibilities include:

- Find Cart
- Create Cart
- Update Cart
- Remove Items
- Delete Cart
- Save Cart

Typical methods

```
findByUser()

addItem()

updateItem()

removeItem()

clearCart()

save()
```

---

# Cart Service

Business logic handled by the service layer includes:

- Quantity validation
- Stock validation
- Total calculation
- Coupon calculation
- Cart creation
- Cart cleanup

No MongoDB queries exist directly inside the service layer.

---

# Cart Controller

Responsibilities

- Receive request
- Validate input
- Call service
- Return response

Controllers never perform:

- Price calculations
- Inventory validation
- Database operations

---

# Cart Workflow

```
Customer

↓

Browse Product

↓

Add to Cart

↓

Cart Service

↓

MongoDB

↓

Updated Cart

↓

Frontend Refresh
```

---

# Checkout Integration

The cart provides all required information to the Checkout Module.

```
Cart

↓

Checkout

↓

Validate Stock

↓

Validate Coupon

↓

Create Order
```

---

# API Endpoints

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | `/cart` | Get current cart |
| POST | `/cart/items` | Add product |
| PATCH | `/cart/items/:productId` | Update quantity |
| DELETE | `/cart/items/:productId` | Remove item |
| DELETE | `/cart` | Clear cart |

---

# Request Lifecycle

```
Client

↓

POST /cart/items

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

# Security

Cart operations require authentication.

Security measures include:

- JWT Authentication
- User Ownership Validation
- Input Validation
- Stock Validation

Customers can only access their own carts.

---

# Error Handling

Example response

```json
{
    "success": false,
    "message": "Insufficient stock available."
}
```

Common errors

- Product not found
- Product unavailable
- Invalid quantity
- Empty cart
- Unauthorized access

---

# Engineering Decisions

The Cart Module follows:

- Layered Architecture
- Repository Pattern
- Service Layer Pattern
- RESTful API Design
- Persistent Cart Storage

Business rules remain inside the Service layer, ensuring controllers remain lightweight.

---

# Future Enhancements

Planned improvements include:

- Guest Cart
- Cart Synchronization
- Save for Later
- Multiple Wishlists
- Shipping Estimation
- Recently Viewed Products
- Abandoned Cart Recovery
- Cart Sharing

---

# Benefits

The Cart Module provides:

- Persistent shopping experience
- Accurate pricing
- Inventory validation
- Fast checkout preparation
- Scalable architecture
- Consistent API responses

---

# 📚 Related Documentation

Continue with:

- Checkout Module
- Order Module
- Coupon Module
- Product Module
- Authentication
- API Reference