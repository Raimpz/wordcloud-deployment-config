# WordCloud - Deployment & Setup

A microservices application for analyzing text files and generating word clouds.

- [Core API](https://github.com/Raimpz/wordcloud-core-api)
- [Worker Service](https://github.com/Raimpz/wordcloud-worker-service)
- [Frontend](https://github.com/Raimpz/wordcloud-frontend)

## Architecture

```
┌──────────────┐     HTTP      ┌───────────────┐    RabbitMQ    ┌────────────────┐
│   Frontend   │ ───────────── │   Core API    │ ────────────── │ Worker Service │
│  (React/TS)  │               │ (Spring Boot) │                │ (Spring Boot)  │
└──────────────┘               └──────┬────────┘                └───────┬────────┘
                                      │                                 │
                                      └───────── PostgreSQL ────────────┘
```

- **core-api** — REST API for document upload, status, and word statistics (Spring Boot, Java 21)
- **worker-service** — Asynchronous text processor consuming from RabbitMQ (Spring Boot, Java 21)
- **frontend-app** — Web UI for uploads and word cloud visualization (React 19, Vite, TypeScript)
- **Infrastructure** — PostgreSQL 15 (database), RabbitMQ 3 (message queue)

## Prerequisites

- [Git](https://git-scm.com/)
- [Docker](https://www.docker.com/) & Docker Compose

For local single-service development:
- [Java 21](https://adoptium.net/) (Temurin recommended)
- [Node.js 22](https://nodejs.org/)

## Quick Start (Full Stack with Docker)

### 1. Create project directory and clone all repositories

```bash
mkdir -p ~/wordcloud && cd ~/wordcloud
git clone git@github.com:Raimpz/wordcloud-core-api.git core-api
git clone git@github.com:Raimpz/wordcloud-worker-service.git worker-service
git clone git@github.com:Raimpz/wordcloud-frontend.git frontend-app
git clone git@github.com:Raimpz/wordcloud-deployment-config.git deployment-config
```

### 2. Configure environment

```bash
cd deployment-config
cp .env.example .env
# Edit .env if you need to change defaults
```

### 3. Start everything

```bash
docker compose up --build
```

### 4. Access the application

| Service             | URL                          |
|---------------------|------------------------------|
| Frontend            | http://localhost:3000         |
| Core API            | http://localhost:8080         |
| RabbitMQ Management | http://localhost:15672        |

## Local Development (Single Service)

When working on a single microservice, you only need the infrastructure (PostgreSQL + RabbitMQ) running in Docker.

### 1. Start infrastructure only

```bash
cd deployment-config
docker compose -f docker-compose.infra.yml up
```

### 2. Run the service you're working on

See the individual service READMEs:
- [Core API](../core-api/README.md) — `./gradlew bootRun`
- [Worker Service](../worker-service/README.md) — `./gradlew bootRun`
- [Frontend](../frontend-app/README.md) — `npm run dev`

## Environment Variables

| Variable              | Default                                          | Description                    |
|-----------------------|--------------------------------------------------|--------------------------------|
| `POSTGRES_DB`         | `wordcloud`                                      | PostgreSQL database name       |
| `POSTGRES_USER`       | `user`                                           | PostgreSQL username            |
| `POSTGRES_PASSWORD`   | `password`                                       | PostgreSQL password            |
| `RABBITMQ_USER`       | `guest`                                          | RabbitMQ username              |
| `RABBITMQ_PASSWORD`   | `guest`                                          | RabbitMQ password              |
| `CORS_ALLOWED_ORIGINS`| `http://localhost:3000`                          | Allowed CORS origins (core-api)|
| `VITE_API_BASE_URL`   | `http://localhost:8080/api/documents`            | Backend API URL (frontend)     |

## Stopping

```bash
# Stop services (keep data)
docker compose down

# Stop services and remove database volume
docker compose down -v
```
