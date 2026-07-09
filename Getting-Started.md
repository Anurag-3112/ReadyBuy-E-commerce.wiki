# 🚀 Getting Started

Welcome to the ReadyBuy setup guide.

This guide walks you through everything required to run the project locally, from cloning the repository to launching the frontend and backend.

---

# 📋 Prerequisites

Before setting up ReadyBuy, ensure the following software is installed on your machine.

| Software | Recommended Version |
|-----------|---------------------|
| Node.js | 20.x or later |
| npm | 10.x or later |
| Git | Latest |
| MongoDB | 7.x or later |
| Redis | 7.x or later |
| RabbitMQ | 3.x or later |
| Docker *(Optional)* | Latest |
| Docker Compose *(Optional)* | Latest |

Verify your installation:

```bash
node -v
npm -v
git --version
```

---

# 📥 Clone the Repository

Clone the project from GitHub.

```bash
git clone https://github.com/your-username/ReadyBuy.git
```

Navigate into the project.

```bash
cd ReadyBuy
```

---

# 📂 Repository Structure

```
ReadyBuy/

├── frontend/
│
├── backend/
│
├── docs/
│
├── docker/
│
├── docker-compose.yml
│
└── README.md
```

Each directory has a dedicated responsibility.

| Directory | Description |
|------------|-------------|
| frontend | React application |
| backend | Express API server |
| docs | Images and project documentation |
| docker | Docker configuration |
| README.md | Project overview |

---

# 🏗 Project Architecture

ReadyBuy follows a modular architecture.

```
Frontend (React)

↓

REST API

↓

Backend (Express)

↓

Services

↓

Repositories

↓

MongoDB
```

Additional infrastructure:

- Redis
- RabbitMQ
- Cloudinary

---

# ⚙ Required Services

ReadyBuy relies on several external services.

| Service | Purpose |
|----------|---------|
| MongoDB | Primary Database |
| Redis | API Caching |
| RabbitMQ | Background Jobs |
| Cloudinary | Image Storage |

Only MongoDB is mandatory for basic development.

Redis and RabbitMQ can be enabled as you work on advanced features.

---

# 📦 Install Dependencies

## Frontend

```bash
cd frontend

npm install
```

---

## Backend

```bash
cd backend

npm install
```

---

# 🌍 Configure Environment Variables

Create the following files.

```
backend/.env

frontend/.env
```

The required environment variables are documented in the **Environment Variables** page.

---

# ▶ Running the Project

Open two terminals.

## Terminal 1

```bash
cd backend

npm run dev
```

---

## Terminal 2

```bash
cd frontend

npm run dev
```

---

# 🌐 Default URLs

| Application | URL |
|--------------|-----|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:5001 |

---

# 🐳 Running with Docker

ReadyBuy also supports Docker Compose.

From the project root:

```bash
docker compose up --build
```

This starts:

- Frontend
- Backend
- MongoDB
- Redis
- RabbitMQ

See the **Docker** page for a complete guide.

---

# 🧪 Verify the Installation

After starting the project:

- Open the frontend.
- Register a new account.
- Login successfully.
- Browse products.
- Access the admin panel using an administrator account.
- Verify backend logs show successful database connections.

If everything works correctly, your development environment is ready.

---

# 📚 Next Steps

Continue with the following guides:

- Environment Variables
- Installation
- Docker
- Deployment
- High-Level Architecture

---

# 🆘 Troubleshooting

### MongoDB connection failed

- Ensure MongoDB is running.
- Verify the connection string in `backend/.env`.

---

### Redis connection failed

- Ensure Redis is running.
- Verify host and port configuration.

---

### RabbitMQ connection failed

- Confirm RabbitMQ service is running.
- Check the connection URL.

---

### Frontend cannot connect to backend

Verify:

- Backend server is running.
- `VITE_API_URL` points to the correct API.
- CORS configuration allows frontend requests.

---

# 🎉 You're Ready!

Your development environment is now set up.

Continue to the **Environment Variables** page to configure all required services before building or deploying ReadyBuy.