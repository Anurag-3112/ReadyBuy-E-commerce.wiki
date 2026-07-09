# 🤝 Contributing

Thank you for your interest in contributing to ReadyBuy!

Whether you're fixing a bug, improving documentation, optimizing performance, or adding new features, your contributions are greatly appreciated.

This guide explains the development workflow, coding standards, and contribution process used in this project.

---

# Ways to Contribute

You can contribute by:

- Reporting bugs
- Fixing issues
- Improving documentation
- Adding new features
- Optimizing performance
- Writing tests
- Improving UI/UX
- Refactoring code

---

# Development Workflow

```
Fork Repository

↓

Clone Repository

↓

Create Branch

↓

Develop Feature

↓

Commit Changes

↓

Push Branch

↓

Create Pull Request

↓

Code Review

↓

Merge
```

---

# Fork the Repository

Fork the project to your GitHub account.

Then clone your fork.

```bash
git clone https://github.com/your-username/ReadyBuy.git
```

Navigate into the project.

```bash
cd ReadyBuy
```

---

# Install Dependencies

Frontend

```bash
cd frontend

npm install
```

Backend

```bash
cd backend

npm install
```

---

# Create a Branch

Always create a feature branch.

```bash
git checkout -b feature/product-search
```

Bug fixes

```bash
git checkout -b fix/cart-calculation
```

Documentation

```bash
git checkout -b docs/api-update
```

---

# Coding Standards

Please follow these practices.

## JavaScript

- Use ES6+ syntax
- Prefer `const` over `let`
- Use async/await
- Avoid nested callbacks

---

## React

- Functional components
- Hooks
- Component reusability
- Clear file organization

---

## Backend

- Thin controllers
- Business logic in services
- Database logic in repositories
- Reusable middleware

---

# Folder Structure

Follow the existing architecture.

```
modules/

auth/

products/

orders/

users/

categories/

coupons/

admin/
```

Avoid introducing inconsistent folder structures.

---

# Commit Messages

Use clear commit messages.

Good examples

```text
feat: add product search

fix: resolve coupon validation bug

docs: update installation guide

refactor: simplify order service

test: add authentication tests
```

Avoid messages like:

```text
update

changes

fix

done
```

---

# Pull Requests

Before opening a Pull Request:

- Pull the latest changes
- Resolve merge conflicts
- Run the application locally
- Ensure all tests pass
- Update documentation if required

---

# Pull Request Checklist

Before submitting:

- Feature works as expected
- No unnecessary files included
- Code follows project structure
- Documentation updated
- No console errors
- No sensitive information committed

---

# Reporting Bugs

When reporting a bug, include:

- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots (if applicable)
- Environment details

Example

```text
Operating System

Browser

Node.js Version

Project Version
```

---

# Suggesting Features

Feature requests should include:

- Problem statement
- Proposed solution
- Expected benefits
- Possible implementation approach

---

# Branch Naming

Recommended conventions

```
feature/product-search

feature/wishlist

fix/cart-total

fix/login-error

docs/wiki-update

refactor/order-service
```

---

# Code Review Guidelines

Pull requests are reviewed for:

- Code quality
- Readability
- Architecture consistency
- Performance
- Security
- Documentation

Constructive feedback is encouraged.

---

# Development Principles

ReadyBuy follows these engineering principles:

- Clean Code
- DRY (Don't Repeat Yourself)
- Single Responsibility Principle
- Separation of Concerns
- RESTful API Design
- Modular Architecture

Please follow these principles when contributing.

---

# Running the Project

Frontend

```bash
npm run dev
```

Backend

```bash
npm run dev
```

Docker

```bash
docker compose up --build
```

---

# Testing

Before submitting a Pull Request:

- Test affected functionality
- Verify existing features still work
- Check API responses
- Validate UI behavior

If automated tests are available, ensure they pass before submission.

---

# Documentation

If your contribution changes:

- APIs
- Environment variables
- Folder structure
- Features
- Installation steps

Please update the relevant documentation or wiki page.

---

# Code of Conduct

Contributors are expected to:

- Be respectful
- Provide constructive feedback
- Welcome new contributors
- Keep discussions professional
- Focus on improving the project

---

# Thank You

Thank you for helping improve ReadyBuy.

Every contribution—whether it's code, documentation, testing, or feedback—helps make the project better for everyone.

Happy coding! 🚀