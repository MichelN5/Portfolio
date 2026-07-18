# Portfiolio Docker Setup

This project is dockerized as two services:

- `backend`: Django REST API on `http://localhost:8000`
- `frontend`: Vue app served by Nginx on `http://localhost:8080`

## Run Everything

```bash
docker compose up -d --build
```

Open the app at:

```text
http://localhost:8080
```

The backend API is available at:

```text
http://localhost:8000
```

## Stop Everything

```bash
docker compose down
```

## View Logs

```bash
docker compose logs -f
```

The backend uses the existing SQLite database and `media/` folder through bind mounts, so local data stays in `PortfolioDjango/`.
