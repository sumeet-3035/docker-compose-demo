# 🐳 Docker Compose WordPress + MySQL Demo

This project demonstrates how to deploy a multi-container application using **Docker Compose**. It sets up a fully functional **WordPress** website connected to a **MySQL** database using a single `docker-compose.yml` configuration file.

The project showcases container orchestration, service networking, persistent storage, and environment variable configuration.

---

## 🚀 Technologies Used

- Docker
- Docker Compose
- YAML
- WordPress (Official Docker Image)
- MySQL (Official Docker Image)

---

## 📦 Project Architecture

This setup consists of two main services:

### 1️⃣ WordPress Service
- Uses the official WordPress Docker image
- Exposes port `80` to access the website in the browser
- Connects to the MySQL container via Docker internal network
- Configured using environment variables

### 2️⃣ MySQL Service
- Uses the official MySQL Docker image
- Stores persistent data using Docker volumes
- Configured with:
  - Database name
  - Username
  - Password
  - Root password

---

## 🔧 Features

- Multi-container setup managed by Docker Compose
- Service-to-service communication via Docker network
- Persistent database storage using volumes
- Environment variable configuration
- One-command deployment

---

## ▶️ How to Run the Project

Make sure Docker and Docker Compose are installed.

```bash
docker-compose up -d