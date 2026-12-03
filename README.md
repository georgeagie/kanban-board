# Kanban Board

A kanban board that runs on your own computer. A FastAPI backend stores the tasks in a SQLite file. A React frontend shows the tasks in three columns.

## Features

- The board has three columns: **To Do**, **In Progress** and **Done**.
- You can add a task with a title and an optional description. A new task goes to the bottom of **To Do**.
- You can edit the title and the description of a task in a dialog.
- You can delete a task.
- You can drag a task by its handle (`⋮⋮`). You can drop it in a new place in its column, or in a different column.
- When you move or delete a task, the board changes immediately. If the API call fails, the board goes back to its last state and shows an error.
- Each column shows its number of tasks.
- The backend stores the tasks and their order in a SQLite file. The tasks stay after a restart.

## Tech stack

| Part | Tools |
| --- | --- |
| Backend | Python 3.12, FastAPI, Pydantic, SQLAlchemy 2, SQLite, Uvicorn, uv |
| Frontend | React 19, TypeScript, Vite 8, dnd-kit, axios, oxlint |

## Getting started

### Prerequisites

- [uv](https://docs.astral.sh/uv/) for the backend. The backend uses Python 3.12 (see `backend/.python-version`).
- Node.js `^20.19.0` or `>=22.12.0`, and npm. Vite 8 needs one of these Node.js versions.

### 1. Start the backend

```bash
cd backend
uv sync
uv run uvicorn main:app --reload --port 8000
```

The API is at http://localhost:8000. The interactive API docs are at http://localhost:8000/docs.

### 2. Start the frontend

Open a second terminal. Then run these commands:

```bash
cd frontend
npm ci
npm run dev
```

Open http://localhost:5173 in your browser. The Vite dev server sends all `/api` requests to the backend on port 8000. If the backend does not run, the page shows `Could not load tasks. Is the API running?`.

### Other frontend commands

| Command | What it does |
| --- | --- |
| `npm run build` | Checks the types with `tsc -b`, then builds the app into `frontend/dist/`. |
| `npm run lint` | Runs oxlint on the frontend code. |
| `npm run preview` | Serves the built app from `frontend/dist/` on http://localhost:4173. |

## API

All routes start with `/api`.

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/api/health` | Returns `{"status": "ok"}`. |
| `GET` | `/api/tasks` | Returns all tasks as `{"tasks": [...]}`. The optional `status` query parameter returns only one column. |
| `POST` | `/api/tasks` | Creates a task at the bottom of its column. Returns `201`. |
| `GET` | `/api/tasks/{task_id}` | Returns one task. |
| `PATCH` | `/api/tasks/{task_id}` | Changes the title, the description, the column, or the position of a task. |
| `DELETE` | `/api/tasks/{task_id}` | Deletes a task. Returns `204`. |

If the task does not exist, the three `/api/tasks/{task_id}` routes return `404`.

### Task fields

| Field | Type | Notes |
| --- | --- | --- |
| `id` | integer | The database sets it. |
| `title` | string | 1 to 255 characters. Required for `POST`. |
| `description` | string | An empty string by default. |
| `status` | string | `todo`, `in_progress` or `done`. `todo` by default. |
| `position` | integer | The order in the column, from 0. The server sets it for `POST`. |
| `created_at` | datetime | The server sets it. |
| `updated_at` | datetime | The server sets it. |

`POST` accepts `title`, `description` and `status`. `PATCH` accepts any of `title`, `description`, `status` and `position`. When `PATCH` moves a task, the server renumbers the other tasks in the old column and in the new column. If `position` is larger than the number of tasks in the column, the task goes to the bottom.

### Example

```bash
curl -X POST http://localhost:8000/api/tasks \
  -H 'Content-Type: application/json' \
  -d '{"title": "Write the README"}'

curl -X PATCH http://localhost:8000/api/tasks/1 \
  -H 'Content-Type: application/json' \
  -d '{"status": "in_progress", "position": 0}'
```

## Data storage

The backend stores the tasks in `backend/data/kanban.db`, a SQLite file. If the `backend/data/` folder or the `tasks` table does not exist, the backend creates it at startup.

Git does not track the database. The root `.gitignore` lists `backend/data/` and `*.db`.

To start with an empty board, stop the backend and delete `backend/data/kanban.db`.

## Project structure

```text
kanban-board/
├── backend/
│   ├── main.py              # FastAPI app, CORS rules and routers
│   ├── db/__init__.py       # SQLite engine, sessions and table setup
│   ├── models/__init__.py   # Task table and TaskStatus values
│   ├── schemas/__init__.py  # Pydantic request and response models
│   ├── routers/
│   │   ├── health.py        # GET /api/health
│   │   └── tasks.py         # /api/tasks routes
│   ├── services/tasks.py    # Task queries and position logic
│   ├── pyproject.toml       # Python dependencies
│   └── uv.lock
└── frontend/
    ├── index.html
    ├── vite.config.ts       # Dev server and /api proxy
    ├── package.json
    ├── public/favicon.svg
    └── src/
        ├── main.tsx         # React entry point
        ├── App.tsx          # Board state and API calls
        ├── types.ts         # Task types and the column list
        ├── api/             # axios client and task requests
        └── components/      # Board, Column, TaskCard, NewTaskForm, EditTaskModal
```

## Known limits

- The project is for local use. The backend accepts browser requests (CORS) only from `http://localhost:5173` and `http://127.0.0.1:5173`.
- There is no user login or access control.
- There is only one board.
- The repository has no automated tests.
- There is no migration tool. The backend creates missing tables, but it does not change a table that exists.
