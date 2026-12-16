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
git clone https://github.com/jhansicodes/tableturn.git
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

Platform: Render

Staging URL: Pending deployment.
