# TableTurn

TableTurn - Restaurant Ordering and Kitchen Management System.

## Phase 1 - Ordering and Kitchen Core

### Week 1 - Initial Project Setup

The initial backend setup includes:

- Node.js 22
- TypeScript
- Express.js
- Docker
- Docker Compose
- Health-check API

## Prerequisites

- Git
- Node.js 22 (for local development)
- Docker Desktop with Docker Compose

## Clone the Repository

```bash
git clone https://github.com/saiaditya0211-ai/tableturn.git
cd tableturn
```

## Run Using Docker

Make sure Docker Desktop is running.

```bash
docker compose up --build -d
```

Check the container status:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs api
```

Stop the application:

```bash
docker compose down
```

## Run Without Docker

```bash
cd backend
npm ci
npm run dev
```

## Build and Run

```bash
npm run build
npm start
```

## Health-check Endpoint

Method: GET

URL: http://localhost:3000/health

Expected HTTP Status: 200 OK

Expected Response:

```json
{
  "ok": true
}
```

## Project Structure

```text
tableturn/
├── backend/
│   ├── src/
│   │   └── app.ts
│   ├── .dockerignore
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   └── tsconfig.json
├── docs/
├── compose.yaml
├── .gitignore
└── README.md
```

## Staging Deployment

The TableTurn backend is deployed on Render using Docker.

- **Service Name:** tableturn-staging
- **Hosting Platform:** Render
- **Deployment Branch:** main
- **Runtime:** Docker
- **Node.js Version:** 22
- **Backend Framework:** Express with TypeScript
- **Auto-Deploy:** Enabled

### Staging URL

https://tableturn-staging-lcd9.onrender.com

### Health Check Endpoint

https://tableturn-staging-lcd9.onrender.com/health

### Verify Deployment

```bash
curl -i https://tableturn-staging-lcd9.onrender.com/health
```

Expected HTTP Status: `200 OK`

Expected Response:

```json
{
  "ok": true
}
```

### Deployment Status

- Local backend: Verified
- Docker build and container: Verified
- Docker health check: Passed
- Render staging deployment: Successful
- Public health endpoint: Verified

Note: The staging service uses Render's free instance and may take additional time to respond after a period of inactivity.
