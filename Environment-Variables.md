# 🌍 Environment Variables

ReadyBuy uses environment variables to configure services, credentials, and runtime behavior without hardcoding sensitive information into the source code.

This guide explains every environment variable used by the project and provides recommendations for local development and production deployments.

> **Important**
>
> Never commit `.env` files to Git. Sensitive information such as API keys, JWT secrets, and database credentials should remain private.

---

# 📁 Environment Files

ReadyBuy uses separate environment files for the frontend and backend.

```
ReadyBuy/

├── frontend/
│   └── .env
│
└── backend/
    └── .env
```

---

# 🔧 Backend Environment Variables

Create the following file:

```
backend/.env
```

Example configuration:

```env
# Server
PORT=5001
NODE_ENV=development

# Database
MONGODB_URI=mongodb://localhost:27017/readybuy

# JWT
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret

ACCESS_TOKEN_EXPIRES=15m
REFRESH_TOKEN_EXPIRES=7d

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# RabbitMQ
RABBITMQ_URL=amqp://localhost

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Client
CLIENT_URL=http://localhost:5173
```

---

# 📋 Variable Reference

## Server Configuration

### PORT

The port on which the backend server runs.

Example

```env
PORT=5001
```

Default

```
5001
```

---

### NODE_ENV

Specifies the application environment.

Possible values

```
development

production

test
```

Example

```env
NODE_ENV=development
```

---

# 🗄 Database Configuration

## MONGODB_URI

MongoDB connection string.

Local development

```env
MONGODB_URI=mongodb://localhost:27017/readybuy
```

Production

```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/readybuy
```

---

# 🔐 JWT Configuration

ReadyBuy uses JWT Access Tokens and Refresh Tokens.

## ACCESS_TOKEN_SECRET

Secret used to sign access tokens.

```env
ACCESS_TOKEN_SECRET=your_super_secret_key
```

Generate a long random value for production.

---

## REFRESH_TOKEN_SECRET

Secret used to sign refresh tokens.

```env
REFRESH_TOKEN_SECRET=another_long_secret_key
```

Use a different value than the access token secret.

---

## ACCESS_TOKEN_EXPIRES

Access token lifetime.

Example

```env
ACCESS_TOKEN_EXPIRES=15m
```

Recommended

```
15m
```

---

## REFRESH_TOKEN_EXPIRES

Refresh token lifetime.

Example

```env
REFRESH_TOKEN_EXPIRES=7d
```

Recommended

```
7d
```

---

# ⚡ Redis Configuration

Redis is used for caching frequently requested data.

## REDIS_HOST

```env
REDIS_HOST=localhost
```

---

## REDIS_PORT

```env
REDIS_PORT=6379
```

Production deployments may use hosted Redis providers such as Upstash.

---

# 🐰 RabbitMQ Configuration

RabbitMQ handles asynchronous background jobs.

```env
RABBITMQ_URL=amqp://localhost
```

Example cloud provider

```
amqps://username:password@host/vhost
```

---

# ☁ Cloudinary Configuration

Cloudinary stores and optimizes uploaded images.

Required variables

```env
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

These values are available from your Cloudinary dashboard.

Cloudinary is responsible for:

- Product images
- Category images
- Automatic optimization
- CDN delivery
- Responsive image generation

---

# 🌐 Frontend Environment Variables

Create:

```
frontend/.env
```

Example

```env
VITE_API_URL=http://localhost:5001/api/v1
```

---

# 📋 Frontend Variable Reference

## VITE_API_URL

Base URL of the backend API.

Development

```env
VITE_API_URL=http://localhost:5001/api/v1
```

Production

```env
VITE_API_URL=https://your-api-domain.com/api/v1
```

---

# 🚀 Development Configuration

Typical local setup

```text
Frontend

http://localhost:5173

↓

Backend

http://localhost:5001

↓

MongoDB

localhost:27017

↓

Redis

localhost:6379

↓

RabbitMQ

localhost:5672
```

---

# ☁ Production Configuration

Example production setup

```env
NODE_ENV=production

PORT=5001

MONGODB_URI=mongodb+srv://...

ACCESS_TOKEN_SECRET=...

REFRESH_TOKEN_SECRET=...

REDIS_HOST=your-redis-host

REDIS_PORT=6379

RABBITMQ_URL=amqps://...

CLIENT_URL=https://readybuy.vercel.app
```

Frontend

```env
VITE_API_URL=https://api.readybuy.com/api/v1
```

---

# 🔒 Security Best Practices

Follow these recommendations when configuring environment variables.

- Never commit `.env` files.
- Use long, randomly generated JWT secrets.
- Use different secrets for access and refresh tokens.
- Rotate secrets periodically.
- Store secrets in deployment platforms using their secret management systems.
- Restrict Cloudinary API credentials.
- Use HTTPS in production.
- Limit database access to trusted IP addresses.

---

# 🚫 Common Mistakes

## Missing `.env` File

The application may fail to start if required variables are missing.

---

## Incorrect API URL

Ensure the frontend points to the correct backend URL.

Example

```env
VITE_API_URL=http://localhost:5001/api/v1
```

---

## Invalid MongoDB URI

Double-check:

- Username
- Password
- Database name
- Network access
- Connection string

---

## Invalid JWT Secret

Avoid weak secrets like:

```text
123456

password

secret
```

Instead, generate long random values.

---

## Cloudinary Credentials

Ensure all three values are configured.

```env
CLOUDINARY_CLOUD_NAME=

CLOUDINARY_API_KEY=

CLOUDINARY_API_SECRET=
```

Missing any of them will prevent image uploads.

---

# 📚 Next Steps

Your environment variables are now configured.

Continue with:

- Installation
- Docker & Docker Compose
- Deployment
- High-Level Architecture
- Authentication