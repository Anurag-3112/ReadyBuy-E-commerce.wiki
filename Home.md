# 🛒 ReadyBuy Wiki

Welcome to the official documentation for **ReadyBuy**, an enterprise-grade e-commerce platform built with the MERN stack.

This wiki provides comprehensive documentation covering the project's architecture, modules, deployment, engineering decisions, and development workflows.

---

# 📖 About ReadyBuy

ReadyBuy is designed to demonstrate how a modern e-commerce platform can be built using scalable software engineering practices rather than focusing solely on CRUD functionality.

The project emphasizes:

- Enterprise architecture
- Clean code principles
- Scalable backend design
- Performance optimization
- Security best practices
- Production-ready deployment

---

# ✨ Features

## Customer Features

- User Registration & Login
- JWT Authentication
- Product Browsing
- Product Search & Filtering
- Shopping Cart
- Coupon Support
- Checkout
- Order History
- Profile Management

---

## Admin Features

- Dashboard
- Product Management
- Category Management
- User Management
- Coupon Management
- Order Management
- Revenue Analytics

---

## Engineering Features

- Layered Architecture
- Repository Pattern
- Redis Caching
- RabbitMQ Integration
- Cloudinary Image Storage
- React Query
- Docker Support
- Modular Codebase

---

# 🏗 Architecture Overview

```
                    React Frontend
                           │
                    REST API (HTTPS)
                           │
                     Express Backend
                           │
        ┌─────────────┬──────────────┐
        │             │              │
     MongoDB       Redis        RabbitMQ
                           │
                      Cloudinary
```

For a detailed explanation, visit:

➡ **High-Level Architecture**

---

# 📚 Documentation

## Getting Started

- Installation
- Environment Variables
- Docker Setup
- Deployment

---

## Architecture

- High-Level Architecture
- Backend Architecture
- Frontend Architecture
- Folder Structure
- Database Design
- Request Lifecycle

---

## Core Modules

- Authentication
- Products
- Categories
- Cart
- Checkout
- Orders
- Coupons
- Admin Dashboard

---

## Infrastructure

- Redis
- RabbitMQ
- Cloudinary
- Docker

---

## Engineering

- Security
- Performance
- API Design
- Engineering Decisions
- Contributing
- Roadmap

---

# 🎯 Project Goals

ReadyBuy aims to demonstrate:

- Production-ready application structure
- Enterprise backend architecture
- Scalable frontend architecture
- Modern authentication workflows
- High-performance APIs
- Asynchronous processing
- Clean separation of concerns
- Real-world software engineering practices

---

# 🚀 Technology Stack

| Layer | Technology |
|--------|------------|
| Frontend | React 19 |
| Backend | Node.js + Express |
| Database | MongoDB |
| Cache | Redis |
| Queue | RabbitMQ |
| Media | Cloudinary |
| Authentication | JWT |
| Validation | Zod |
| Deployment | Docker |

---

# 🧭 Wiki Navigation

## 🚀 Getting Started

- Installation
- Environment Variables
- Docker
- Deployment

## 🏗 Architecture

- High-Level Architecture
- Backend Architecture
- Frontend Architecture
- Database Design
- Folder Structure

## 📦 Modules

- Authentication
- Products
- Categories
- Cart
- Checkout
- Orders
- Coupons
- Admin Dashboard

## ⚙ Infrastructure

- Redis
- RabbitMQ
- Cloudinary

## 📈 Engineering

- Performance
- Security
- API Reference
- Engineering Decisions
- Contributing
- Roadmap

---

# 🤝 Contributing

Contributions are always welcome.

Please read the **Contributing Guide** before submitting pull requests.

---

# 📄 License

ReadyBuy is released under the MIT License.