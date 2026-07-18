# Portfolio Django API

A Django REST Framework backend for a personal portfolio website. It stores projects, project details, cover images, and gallery images, then exposes them through a small REST API consumed by the Vue frontend in [`MichelN5/Portfolio`](https://github.com/MichelN5/Portfolio).

## Main Features

- List all portfolio projects
- Retrieve one project by its slug
- Return gallery images linked to a project
- Manage portfolio content through Django models and the admin panel
- Serve uploaded media during local development
- Provide authentication routes through Djoser

## Tech Stack

- Python 3
- Django 3.2.2
- Django REST Framework 3.12.4
- SQLite
- Pillow for image handling
- django-cors-headers
- Djoser and token authentication

## Project Structure

```text
PortolioDjango/
├── Projects/             # Models, serializers, views, and API routes
├── portfolio_django/     # Main Django settings and URL configuration
├── manage.py
└── requirements.txt
```

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/MichelN5/PortolioDjango.git
cd PortolioDjango
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

On Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Apply database migrations

```bash
python manage.py migrate
```

### 5. Create an administrator account

```bash
python manage.py createsuperuser
```

### 6. Start the development server

```bash
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/`, and the admin panel at `http://127.0.0.1:8000/admin/`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/projects` | Return every portfolio project |
| `GET` | `/projects/<slug>` | Return one project by slug |
| `GET` | `/projectimg/<project_slug>` | Return gallery images for a project |
| Various | `/api/v1/` | Djoser authentication routes |

## Data Models

### Project

Stores the project name, cover image, slug, description, source-code URL, and website URL.

### ProjectImage

Stores additional gallery images associated with a project through a foreign key.

## Frontend Integration

The Vue frontend sends Axios requests to this API. When running both projects locally, configure the frontend API base URL to:

```text
http://127.0.0.1:8000/
```

Also make sure the frontend origin is included in `CORS_ALLOWED_ORIGINS` in the Django settings.

## Production Notes

Before deploying this project:

- Move `SECRET_KEY` into an environment variable
- Set `DEBUG = False`
- Configure `ALLOWED_HOSTS`
- Configure the correct CORS origins
- Use a production-ready database when appropriate
- Configure static and uploaded media storage

## Related Repository

- Vue frontend: [`MichelN5/Portfolio`](https://github.com/MichelN5/Portfolio)
