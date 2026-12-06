# Task Manager

A full-stack web application for planning your day: tasks with due dates, notes and activities.

## Features

- Create, edit and delete **tasks** with due dates, mark them as done
- Add **notes** and log **activities** with dates
- REST API with a health-check endpoint (`/health`)
- Database schema managed with **Alembic** migrations

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite, JavaScript |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic |
| Database | PostgreSQL 15, Alembic migrations |
| Infrastructure | Docker, Docker Compose |

## Project structure

```
backend/    FastAPI app (models, schemas, routers), Alembic migrations, Dockerfile
frontend/   React + Vite single-page app, Dockerfile
docker-compose.yml   backend, frontend and PostgreSQL services
```

## Run locally

Requirements: Docker and Docker Compose.

1. Create `backend/.env` with the database connection settings.
2. Start all services:

```bash
docker compose up --build
```

3. Apply database migrations:

```bash
docker compose exec backend alembic upgrade head
```

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend API | http://localhost:8000 |
| API docs (Swagger) | http://localhost:8000/docs |

## API

| Method | Endpoint | Description |
|---|---|---|
| GET, POST | `/tasks` | List and create tasks |
| PUT, DELETE | `/tasks/{id}` | Update or delete a task |
| PATCH | `/tasks/{id}/toggle` | Switch a task between todo and done |
| GET, POST | `/notes` | List and create notes |
| PUT, DELETE | `/notes/{id}` | Update or delete a note |
| GET, POST | `/activities` | List and create activities |
| PUT, DELETE | `/activities/{id}` | Update or delete an activity |
| GET | `/health` | Health check |
