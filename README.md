# FastAPI Todo API

A simple FastAPI-based Todo application backed by MongoDB.

## Overview

This project exposes a basic Todo CRUD API using FastAPI and MongoDB. It supports:
- List all todos
- Create a new todo
- Update an existing todo
- Soft-delete a todo

## Requirements

- Python 3.10+ (or compatible)
- FastAPI
- Uvicorn
- PyMongo

## Installation

1. Create and activate a Python virtual environment:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install fastapi uvicorn pymongo
```

3. Configure MongoDB connection in `configration.py`.

> Note: The current code reads the MongoDB URI directly from `configration.py`. For production use, move sensitive credentials into environment variables or a secure configuration mechanism.

## Running the app

From the project root:

```powershell
uvicorn main:app --reload
```

The API will be available at `http://127.0.0.1:8000`.

## API Endpoints

### GET /
List all todos that are not deleted.

Response example:
```json
[
  {
    "id": "6429f4dc...",
    "title": "Example",
    "description": "Todo description",
    "status": false,
    "creation": 1681140000,
    "updated_at": 1681140000
  }
]
```

### POST /
Create a new todo.

Request body example:
```json
{
  "title": "Buy groceries",
  "description": "Milk, bread, eggs",
  "is_completed": false
}
```

### PUT /{task_id}
Update an existing todo by its MongoDB `_id`.

Request body example:
```json
{
  "title": "Buy groceries",
  "description": "Milk, bread, eggs",
  "is_completed": true
}
```

### DELETE /{task_id}
Soft-delete a todo by setting `is_deleted` to `true`.

## Data Model

`Todo` model fields:
- `title` (string)
- `description` (string)
- `is_completed` (boolean)
- `is_deleted` (boolean)
- `updated_at` (int timestamp)
- `creation` (int timestamp)

## Notes

- `configration.py` currently contains the MongoDB URI configuration.
- The app uses soft deletion; deleted tasks remain in the database with `is_deleted = true`.
- The root router is registered in `main.py`.
