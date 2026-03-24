# Vaca-main

> **Vaca** is a full-cycle job aggregation platform tailored for the Ukrainian tech market.  
> This monorepo combines a Go microservices backend and a React frontend into a single unified system.

---

## 📦 Repository Structure

```
Vaca-main/
├── Vaca-backend/  # Backend — microservices (Go)
├── Vaca-front/    # Frontend — React SPA
└── Vaca-shared/   # Shared — common code reused across services
```

---

## ✨ Features

- 🔍 **Smart search** — Elasticsearch with fuzzy matching for typo-tolerant queries on job titles and locations
- ⚡ **Async scraping** — background scraping tasks dispatched via RabbitMQ, status tracked in Redis
- 🧹 **Normalized data** — raw listings from multiple sources processed into a clean, unified format
- 🗄️ **Dual storage** — PostgreSQL for persistence, Elasticsearch for full-text search
- 🖥️ **React UI** — clean interface to search, filter, and browse vacancies

---

## 🏗️ Architecture

<img width="8192" height="6190" alt="image" src="https://github.com/user-attachments/assets/97106421-3e59-4cac-93ea-c52c1341489d" />


### Services (Backend)

| Service | Description |
|---|---|
| **Coordinator Service** | API Gateway: Manages REST requests, orchestrates task queuing via Redis, and serves as the main entry point for the frontend. |
| **Scrapers** | Highly concurrent Go-based workers utilizing Colly to extract raw job listings from multiple sources (Djinni, DOU, LinkedIn).s |
| **Data Processor Service** | Normalizes raw incoming data into a unified schema and persists it to PostgreSQL for storage and Elasticsearch for indexing. |
| **Auth Validator Service** | Handles JWT-based authentication, user registration, and validates access permissions across all protected endpoints. |
| **Notification Service** | Monitors new vacancies and dispatches instant updates to users via Telegram Bots or Email based on their filters. |
| **Search Service** | Provides high-speed full-text search and complex filtering capabilities (stack, location, requirements) leveraging Elasticsearch. |
| **State Service** | Maintains the current state of scraping tasks, system health, and tracks which vacancies have already been processed to avoid duplicates. |

---

## 🛠️ Core Stack

### Backend
![Go](https://img.shields.io/badge/Go-1.22+-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### Frontend
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

---

## 🚀 Quick Start

### Prerequisites

- Docker + Docker Compose
- Git
- Go

### Run Backend (Docker Compose)

```bash
# 1. Clone the monorepo
git clone https://github.com/ReilEgor/Vaca-main
cd Vaca-main/Vaca/deployments

# 2. Create and fill .env with environment variables
touch .env

# 3. Start all services
docker-compose up --build
```

Wait ~30–90 seconds for all services to become healthy.

### Run Frontend

```bash
cd Vaca-main/Vaca-front

# Install dependencies
npm install

# Start dev server
npm run dev
```

---

## 🔌 API Reference

### Endpoints
<img width="1311" height="688" alt="image" src="https://github.com/user-attachments/assets/e40f0164-d6b7-4573-8553-f611a5353a81" />
<img width="895" height="729" alt="image" src="https://github.com/user-attachments/assets/33e9a8b4-6304-44e3-8c95-8d552846fbee" />
<img width="1041" height="734" alt="image" src="https://github.com/user-attachments/assets/c59ff241-212f-432c-bb9b-7b990f037377" />
<img width="811" height="727" alt="image" src="https://github.com/user-attachments/assets/d9ab3cce-e0b0-43f4-a82b-000260bd5ce4" />

---

## 📋 Environment Variables

| Parameter | Example Value |
|---|---|
| `POSTGRES_USER` | `postgres` |
| `POSTGRES_PASSWORD` | `secure_db_pass_2026` |
| `POSTGRES_DB` | `service_db` |
| `DATA_PROCESSOR_DB_URL` | `postgres://example:example@postgres:5432/example_db?sslmode=disable` |
| `RABBITMQ_USER` | `guest` |
| `RABBITMQ_PASS` | `guest` |
| `RABBIT_URL` | `amqp://guest:guest@rabbitmq:5672/` |
| `ELASTICSEARCH_HOST` | `elasticsearch` |
| `ELASTICSEARCH_PORT` | `9200` |
| `ELASTICSEARCH_URL` | `http://elasticsearch:9200` |
| `REDIS_HOST` | `redis` |
| `REDIS_PORT` | `6379` |
| `REDIS_PASSWORD` | `secure_db_pass_2026` |
| `HTTP_PORT` | `8080` |

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

**Developed by [YehorReil](https://github.com/ReilEgor)**
