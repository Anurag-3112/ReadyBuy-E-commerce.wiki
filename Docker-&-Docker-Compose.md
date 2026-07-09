# 🐳 Docker & Docker Compose

ReadyBuy provides first-class Docker support, allowing the entire development environment to be started with a single command.

Docker ensures every developer works with the same runtime environment, eliminating issues caused by differences in operating systems or local configurations.

---

# 📖 Why Docker?

Without Docker, every developer must manually install and configure:

- Node.js
- MongoDB
- Redis
- RabbitMQ

Different versions can lead to inconsistent behavior across development environments.

With Docker, the application and all supporting services run inside isolated containers, making setup fast, consistent, and reproducible.

---

# 🏗 Container Architecture

```
                    Docker Host
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼

    Frontend        Backend API       MongoDB
        │                │                │
        └────────────┬───┴──────┬─────────┘
                     │          │
                  Redis     RabbitMQ
```

---

# 📂 Docker Files

```
ReadyBuy/

├── docker/
│
├── frontend/
│   └── Dockerfile
│
├── backend/
│   └── Dockerfile
│
└── docker-compose.yml
```

---

# 📦 Services

The Docker Compose configuration starts the following services.

| Service | Purpose |
|----------|----------|
| Frontend | React Application |
| Backend | Express API |
| MongoDB | Database |
| Redis | Caching |
| RabbitMQ | Message Queue |

---

# 🚀 Starting the Application

From the project root:

```bash
docker compose up --build
```

Docker Compose will:

- Build application images
- Create containers
- Create a Docker network
- Start every service
- Connect all services together

---

# Running in Detached Mode

Run containers in the background.

```bash
docker compose up -d
```

---

# Viewing Running Containers

```bash
docker ps
```

Example output

```
readybuy-frontend

readybuy-backend

readybuy-mongodb

readybuy-redis

readybuy-rabbitmq
```

---

# Viewing Logs

Backend

```bash
docker compose logs backend
```

Frontend

```bash
docker compose logs frontend
```

MongoDB

```bash
docker compose logs mongodb
```

All services

```bash
docker compose logs
```

Live logs

```bash
docker compose logs -f
```

---

# Stopping Containers

```bash
docker compose down
```

---

# Removing Containers

```bash
docker compose down --volumes
```

This removes:

- Containers
- Networks
- Volumes

Use this command carefully because database data stored in Docker volumes will also be removed.

---

# Rebuilding Images

If dependencies or Dockerfiles change:

```bash
docker compose up --build
```

To rebuild without cache:

```bash
docker compose build --no-cache
```

---

# Frontend Container

The frontend container is responsible for:

- React
- Vite Development Server
- Static Asset Serving

Typical workflow

```
Browser

↓

React

↓

REST API

↓

Backend
```

---

# Backend Container

The backend container includes:

- Node.js
- Express
- JWT Authentication
- Business Logic
- API Routes

It communicates with:

- MongoDB
- Redis
- RabbitMQ
- Cloudinary

---

# MongoDB Container

Stores persistent application data.

Collections include:

```
Users

Products

Categories

Orders

Coupons

RefreshTokens
```

The backend connects using the internal Docker hostname.

Example

```
mongodb://mongodb:27017/readybuy
```

---

# Redis Container

Redis provides high-speed in-memory caching.

Typical workflow

```
API Request

↓

Redis

↓

Cache Hit

↓

Response
```

If data is not found:

```
Redis

↓

MongoDB

↓

Store in Cache

↓

Return Response
```

---

# RabbitMQ Container

RabbitMQ handles asynchronous tasks.

Example

```
Create Order

↓

Publish Message

↓

RabbitMQ

↓

Worker

↓

Send Email

↓

Update Analytics
```

This keeps API responses fast by moving long-running tasks into background workers.

---

# Docker Network

Docker Compose automatically creates a private network.

Services communicate using their service names.

Example

```
Backend

↓

mongodb

↓

redis

↓

rabbitmq
```

No IP addresses need to be configured manually.

---

# Persistent Storage

MongoDB uses Docker volumes to preserve data.

```
MongoDB

↓

Docker Volume

↓

Persistent Data
```

Even if the container is restarted, your data remains intact.

---

# Environment Variables

Docker uses the same environment variables described in the **Environment Variables** documentation.

Typical variables include:

```
MONGODB_URI

REDIS_HOST

REDIS_PORT

RABBITMQ_URL

ACCESS_TOKEN_SECRET

REFRESH_TOKEN_SECRET

CLIENT_URL
```

---

# Development Workflow

Typical workflow

```
Edit Code

↓

Docker Detects Changes

↓

Application Reloads

↓

Browser Refresh
```

This provides a smooth local development experience.

---

# Production Deployment

For production environments, Docker images can be deployed to platforms such as:

- Railway
- Render
- DigitalOcean
- AWS ECS
- Azure Container Apps
- Google Cloud Run
- Kubernetes

The same container images can be reused across development, staging, and production.

---

# Docker Compose Benefits

Using Docker Compose provides several advantages.

- One-command setup
- Consistent environments
- Easy onboarding
- Isolated dependencies
- Simplified networking
- Persistent storage
- Easier deployments

---

# Troubleshooting

## Port Already in Use

Check running services.

```bash
docker ps
```

Stop conflicting containers.

```bash
docker stop <container-id>
```

---

## Backend Cannot Connect to MongoDB

Verify MongoDB is running.

```bash
docker compose ps
```

Check logs.

```bash
docker compose logs mongodb
```

---

## Redis Connection Failed

Restart Redis.

```bash
docker compose restart redis
```

---

## RabbitMQ Connection Failed

Restart RabbitMQ.

```bash
docker compose restart rabbitmq
```

Access the management dashboard.

```
http://localhost:15672
```

---

## Container Build Failed

Rebuild without cache.

```bash
docker compose build --no-cache
```

---

## Remove Everything

To completely reset the Docker environment.

```bash
docker compose down --volumes

docker system prune -a
```

> **Warning**
>
> This removes unused images, containers, and volumes.

---

# Best Practices

- Keep images lightweight.
- Store secrets outside Docker images.
- Use environment variables for configuration.
- Use Docker volumes for persistent storage.
- Avoid hardcoding credentials.
- Rebuild images after dependency changes.
- Keep Dockerfiles optimized to reduce build times.

---

# 📚 Next Steps

Continue with the following documentation:

- Deployment
- High-Level Architecture
- Backend Architecture
- Frontend Architecture
- Authentication