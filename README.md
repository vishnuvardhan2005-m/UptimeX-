# UptimeX

A production-oriented website monitoring and observability platform.

## Overview

UptimeX provides real-time website monitoring, response time tracking, HTTP status code auditing, uptime percentage analytics, SSL certificate monitoring, and instant incident alerting. Built progressively with full-stack best practices, high visual polish, and DevOps scalability in mind.

---

## Current Stack

### Frontend
- **Framework**: [React](https://react.dev/) (v18+)
- **Build Tool**: [Vite](https://vitejs.dev/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Routing**: [React Router](https://reactrouter.com/) (v6+)
- **HTTP Client**: [Axios](https://axios-http.com/)

### Backend
- **Runtime**: [Node.js](https://nodejs.org/)
- **Framework**: [Express.js](https://expressjs.com/)
- **Architecture**: Modular REST API (Controllers, Services, Routes, Middleware)
- **Security & Logging**: Helmet, CORS, Morgan

### Database
- **Database**: [MongoDB](https://www.mongodb.com/)
- **ODM**: [Mongoose](https://mongoosejs.com/)

---

## Current Architecture

UptimeX follows a strict separation of concerns between the decoupled frontend client and REST backend server, engineered for independent scaling and containerization.

```text
UptimeX/
├── client/                 # React SPA (Vite, Tailwind CSS, Axios)
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/     # UI, Common, Layout components
│   │   ├── pages/          # Page components (Landing / Dashboard)
│   │   ├── services/       # Axios API client setup & services
│   │   ├── routes/         # Router definitions
│   │   ├── layouts/        # Layout wrappers
│   │   ├── hooks/          # Custom React hooks
│   │   ├── context/        # Application context
│   │   ├── utils/          # Helper utilities
│   │   └── constants/      # App constants
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
│
├── server/                 # Express REST API (Node.js, Mongoose)
│   ├── src/
│   │   ├── config/         # Database & app configuration
│   │   ├── controllers/    # Request controllers
│   │   ├── middleware/     # Error & custom middleware
│   │   ├── models/         # Database models (Mongoose schemas)
│   │   ├── routes/         # Express API routes
│   │   ├── services/       # Business logic services
│   │   ├── utils/          # Utility functions
│   │   ├── validators/     # Input validation schemas
│   │   ├── workers/        # Monitoring background workers (reserved)
│   │   ├── app.js          # Express app configuration & middleware
│   │   └── server.js       # Entry point & DB connection listener
│   ├── .env.example
│   └── package.json
│
├── .gitignore
├── README.md
└── package.json
```

---

## Development Setup

Follow these steps to set up and run UptimeX on your local machine:

### 1. Clone the repository
```bash
git clone <repository-url>
cd UptimeX
```

### 2. Install backend dependencies
```bash
cd server
npm install
```

### 3. Install frontend dependencies
```bash
cd ../client
npm install
```

### 4. Configure Environment Variables
Create `.env` files for both server and client based on the provided templates:

**Backend (`server/.env`):**
```env
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/uptimex
CLIENT_URL=http://localhost:5173
```

**Frontend (`client/.env`):**
```env
VITE_API_URL=http://localhost:5000/api
```

### 5. Start MongoDB
Ensure MongoDB is running locally on port 27017 or update `MONGO_URI` with your connection string.

### 6. Start the Backend Server
```bash
# From server/ directory
npm run dev
```
The server will start on `http://localhost:5000`.

### 7. Start the Frontend Client
```bash
# From client/ directory
npm run dev
```
The frontend application will start on `http://localhost:5173`.

---

## API Health Check

Verify the API server is operational:

**Endpoint:** `GET /api/health`

**Sample Response (`200 OK`):**
```json
{
  "success": true,
  "message": "UptimeX API is running",
  "environment": "development",
  "timestamp": "2026-08-17T20:52:16.000Z"
}
```

This endpoint is used for status monitoring, Docker container health checks, load balancer probes, and CI/CD verification.

---

## Roadmap

- [x] **Day 1 — Architecture & Setup** (Modular Client/Server structure, Health API, DB connection foundation, Tailwind UI)
- [ ] **Day 2 — Backend Foundation** (Global error handling, logging, schema validation, standard response wrappers)
- [ ] **Day 3 — Authentication** (User model, JWT auth, Register/Login endpoints, Protected routes)
- [ ] **Day 4 — Website Monitoring CRUD** (Monitor model, CRUD endpoints, input validation)
- [ ] **Day 5 — Monitoring Engine** (HTTP ping worker, response time recorder, status code logger)
- [ ] **Day 6 — Dashboard** (Real-time analytics, response time charts, uptime percentage breakdown)
- [ ] **Day 7 — Frontend/Backend Integration** (Full state management, notifications, settings)
- [ ] **Redis** (Caching & job queues)
- [ ] **Background Workers** (Distributed monitoring agents)
- [ ] **Docker** (Multi-stage container builds)
- [ ] **Docker Compose** (Local multi-container orchestration)
- [ ] **CI/CD** (GitHub Actions workflows)
- [ ] **Nginx** (Reverse proxy & SSL termination)
- [ ] **Cloud Deployment** (Production hosting)
- [ ] **Prometheus** (Metrics collection)
- [ ] **Grafana** (Observability dashboards)
- [ ] **Production Hardening** (Rate limiting, security headers, cluster mode)
