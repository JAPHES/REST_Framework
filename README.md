# RESTAPI (Django + Django REST Framework)

A simple Django REST API for creating and listing `Item` records.

## Tech Stack
- Python
- Django 6.0.1
- Django REST Framework
- SQLite (default Django database)

## Project Structure
```text
RESTAPI/
|-- manage.py
|-- db.sqlite3
|-- RESTAPI/
|   |-- settings.py
|   |-- urls.py
|-- api/
|   |-- urls.py
|   |-- views.py
|   |-- serializers.py
|-- base/
|   |-- models.py
|   |-- migrations/
```

## Features
- `GET /` returns all items
- `POST /add/` creates a new item

## Data Model
`Item` (defined in `base/models.py`):
- `name` (`CharField`, max length 200)
- `created` (`DateTimeField`, auto-set on create)

## Setup
1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install django djangorestframework
```

3. Run migrations:

```bash
python manage.py migrate
```

4. Start development server:

```bash
python manage.py runserver
```

Server runs at `http://127.0.0.1:8000/`.

## API Endpoints

### 1) Get all items
- Method: `GET`
- URL: `/`
- Example:

```bash
curl http://127.0.0.1:8000/
```

Response example:

```json
[
  {
    "id": 1,
    "name": "Sample item",
    "created": "2026-02-22T23:40:00Z"
  }
]
```

### 2) Add item
- Method: `POST`
- URL: `/add/`
- Body: JSON
- Example:

```bash
curl -X POST http://127.0.0.1:8000/add/ \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Buy milk\"}"
```

Response example:

```json
{
  "id": 2,
  "name": "Buy milk",
  "created": "2026-02-22T23:41:10Z"
}
```

## Common Issues

### `no such table: django_session`
Database migrations have not been applied (or DB file is empty). Run:

```bash
python manage.py migrate
```

### `ModuleNotFoundError` for app imports
Use local import style in app URLs/views where appropriate, for example:

```python
from . import views
```

## Development Notes
- Root URL config (`RESTAPI/urls.py`) includes `api.urls`.
- `api/views.py` uses function-based DRF views with `@api_view`.
