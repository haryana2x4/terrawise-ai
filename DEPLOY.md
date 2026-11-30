# Deployment Guide

## 1. Environment Variables

Copy `.env.example` to `.env` and configure production secrets (at least 32 characters each):

```ini
FLASK_ENV=production
SECRET_KEY=<generate-with-python-secrets-token-urlsafe-32>
JWT_SECRET_KEY=<generate-with-python-secrets-token-urlsafe-32>
DATABASE_URL=sqlite:////data/kshetra.db
CORS_ORIGINS=https://kshetra.org.in

# Optional AI provider and Agmarknet keys
ASSISTANT_PROVIDER=auto
GEMINI_API_KEY=
OPENAI_API_KEY=
AGMARKNET_API_KEY=
SUPPORT_CONTACT=
```

In production mode (`FLASK_ENV=production`), `ProductionConfig.validate_production()` refuses startup if `SECRET_KEY` or `JWT_SECRET_KEY` is missing, shorter than 32 characters, or uses a development prefix.

## 2. Docker Compose

```bash
# Build and start the backend API and telemetry worker
docker compose up -d --build

# Create the initial administrator account
docker exec -it kshetra-backend flask create-admin --admin-id ADMIN --name "District Officer"
```

## 3. Reverse Proxy & TLS

- **Caddy:** Use [deploy/Caddyfile](deploy/Caddyfile) to serve `frontend/dist` and proxy `/api/*`, `/healthz`, and `/readyz` to `backend:5000`.
- **Nginx:** Use [deploy/nginx.conf](deploy/nginx.conf).

## 4. Database Backups & Restore

- `backend/worker.py` runs periodic online SQLite backups (`sqlite3.Connection.backup`) into `./backups/`, retaining the latest 7 snapshots.
- Manual backup and restore:

```bash
python scripts/backup_db.py
python scripts/restore_db.py backups/kshetra_backup_YYYYMMDD_HHMMSS.db
```
