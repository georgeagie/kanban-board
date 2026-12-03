# kanban-backend

FastAPI + SQLAlchemy (sqlite3) API for the kanban board.

For the full project, the API routes and the frontend, read the [root README](../README.md).

## Setup

The backend uses [uv](https://docs.astral.sh/uv/) to manage its dependencies. To install them, run:

```bash
cd backend
uv sync
```

## Run

```bash
cd backend
uv run uvicorn main:app --reload --port 8000
```

- Docs: http://localhost:8000/docs
- Health: http://localhost:8000/api/health
- SQLite file: `data/kanban.db` (created on startup)
