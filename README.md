# Project 3: Docker Compose for Web Application and Database Deployment

## Overview
This project demonstrates how to use **Docker Compose** to deploy a simple **Node.js web application** alongside a **PostgreSQL database**. The goal is to show multi-container orchestration, basic container networking, log inspection, and clean deployment workflows using Docker Compose.

The project reflects real-world DevOps practices such as service dependency management, environment variables, persistent volumes, and internal container networking.

---

## Technologies Used
- Docker
- Docker Compose (v2)
- Node.js (Express)
- PostgreSQL (Alpine)
- Linux Containers

---

## Project Structure
```
docker-compose-project/
│
├── app/
│   ├── Dockerfile
│   ├── app.js
│   ├── package.json
│   └── package-lock.json
│
└── docker-compose.yml
```

---

## Services Description

### Web Application
- Node.js + Express application
- Runs inside a Docker container
- Internal port: `3000`
- Host port: `4000` (to avoid conflicts)

### Database
- PostgreSQL 15 (Alpine image)
- Persistent storage using Docker volumes
- Not exposed externally (internal network only)

---

## Dockerfile Summary
The web application Dockerfile:
- Uses a lightweight Alpine-based Node image
- Leverages layer caching
- Installs only production dependencies
- Exposes the required application port

---

## Docker Compose Summary
Docker Compose handles:
- Multi-service orchestration
- Container startup order
- Environment variable injection
- Automatic networking
- Volume management

---

## How to Run the Project

### Build and Start
```bash
docker compose up --build
```

### Verify Running Services
```bash
docker compose ps
```

### Test the Application
```bash
curl http://localhost:4000
```

Expected output:
```
Database connected! Current time: <timestamp>
```

---

## Logs and Debugging

### Web Logs
```bash
docker compose logs web
```

### Database Logs
```bash
docker compose logs db
```

---

## Networking Verification
Docker Compose automatically creates a bridge network and DNS.

Verification steps:
```bash
docker exec -it web_app sh
ping db
nc -zv db 5432
```

---

## Cleanup

Stop and remove containers:
```bash
docker compose down
```

Remove containers and volumes:
```bash
docker compose down -v
```

---

## Key Learnings
- Docker Compose simplifies multi-container deployments
- Service name–based networking avoids hard-coded IPs
- Alpine images help reduce image size
- Persistent volumes protect database data
- Cleanup is part of good DevOps practice

---


