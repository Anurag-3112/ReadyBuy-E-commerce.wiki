# 💻 Installation

This guide walks you through installing ReadyBuy for local development.

By the end of this guide, you'll have the frontend, backend, database, Redis, and RabbitMQ running on your machine.

---

# 📋 System Requirements

Ensure your system meets the following requirements.

| Software | Version |
|-----------|---------|
| Node.js | 20.x or later |
| npm | 10.x or later |
| MongoDB | 7.x or later |
| Redis | 7.x or later |
| RabbitMQ | 3.x or later |
| Git | Latest |

Optional:

- Docker
- Docker Compose

---

# 1. Clone the Repository

Clone the project from GitHub.

```bash
git clone https://github.com/your-username/ReadyBuy.git
```

Move into the project directory.

```bash
cd ReadyBuy
```

---

# 2. Install Frontend Dependencies

Navigate to the frontend.

```bash
cd frontend
```

Install packages.

```bash
npm install
```

This installs all required frontend dependencies including:

- React
- React Router
- React Query
- Axios
- Bootstrap
- React Bootstrap
- React Toastify
- Chart.js

---

# 3. Install Backend Dependencies

Open another terminal.

Navigate to the backend.

```bash
cd backend
```

Install packages.

```bash
npm install
```

This installs:

- Express
- Mongoose
- JWT
- Redis
- RabbitMQ
- Cloudinary
- Multer
- Zod
- Bcrypt

---

# 4. Configure Environment Variables

Create:

```
backend/.env
```

and

```
frontend/.env
```

Refer to the **Environment Variables** documentation for a complete explanation of every configuration option.

---

# 5. Start MongoDB

If MongoDB is installed locally:

```bash
mongod
```

Verify it is running.

Default URL:

```
mongodb://localhost:27017
```

---

# 6. Start Redis

Start Redis.

Linux/macOS

```bash
redis-server
```

Windows

Start the Redis service or Docker container.

Verify Redis is available on:

```
localhost:6379
```

---

# 7. Start RabbitMQ

Start RabbitMQ.

Linux

```bash
rabbitmq-server
```

Windows

Start the RabbitMQ service.

Default port:

```
5672
```

Management Dashboard:

```
http://localhost:15672
```

Default credentials:

```
guest

guest
```

---

# 8. Start the Backend

Navigate to:

```bash
cd backend
```

Run:

```bash
npm run dev
```

You should see something similar to:

```text
MongoDB Connected

Redis Connected

RabbitMQ Connected

Server running on port 5001
```

---

# 9. Start the Frontend

Navigate to:

```bash
cd frontend
```

Run:

```bash
npm run dev
```

Vite will start the development server.

Example:

```text
Local:

http://localhost:5173
```

---

# 10. Verify the Installation

Open the browser.

```
http://localhost:5173
```

You should be able to:

- Browse products
- Register a new account
- Login
- View product details
- Access the shopping cart

If administrator credentials are configured, you can also access:

```
/admin
```

---

# 📦 Installed Dependencies

## Frontend

```text
React

React Router

React Query

Axios

Bootstrap

React Bootstrap

Chart.js

React Toastify
```

---

## Backend

```text
Express

MongoDB

Mongoose

JWT

Redis

RabbitMQ

Cloudinary

Multer

Zod

bcrypt
```

---

# 📂 Project Structure After Installation

```
ReadyBuy/

├── frontend/
│   ├── node_modules/
│   └── .env
│
├── backend/
│   ├── node_modules/
│   └── .env
│
├── docker/
│
├── docs/
│
└── docker-compose.yml
```

---

# 🚀 Running the Application

Backend

```bash
cd backend

npm run dev
```

Frontend

```bash
cd frontend

npm run dev
```

---

# 🧪 Smoke Test

Verify the following before starting development.

| Feature | Expected |
|----------|----------|
| Frontend loads | ✅ |
| Backend starts | ✅ |
| MongoDB connected | ✅ |
| Redis connected | ✅ |
| RabbitMQ connected | ✅ |
| Registration works | ✅ |
| Login works | ✅ |
| Product list loads | ✅ |

---

# 🛠 Common Installation Issues

## Port Already in Use

If port **5001** or **5173** is already occupied, stop the conflicting application or update the port configuration.

---

## MongoDB Connection Failed

Check:

- MongoDB service is running.
- `MONGODB_URI` is correct.
- Firewall is not blocking the connection.

---

## Redis Connection Failed

Verify:

```bash
redis-cli ping
```

Expected output:

```text
PONG
```

---

## RabbitMQ Connection Failed

Verify RabbitMQ is running.

Management Dashboard:

```
http://localhost:15672
```

---

## Frontend Cannot Reach Backend

Check:

- Backend server is running.
- `VITE_API_URL` is correct.
- CORS is properly configured.

---

# 🎉 Installation Complete

Congratulations!

Your local ReadyBuy development environment is now ready.

Continue to the next guide:

- Docker & Docker Compose
- Deployment
- High-Level Architecture
- Authentication