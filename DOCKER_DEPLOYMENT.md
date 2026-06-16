# Docker Deployment

This repo has two Docker Compose setups:

- `docker-compose.yml` for local development with hot reload.
- `docker-compose.prod.yml` for deployment-style production containers.

## Production Environment

Create `backend/.env` on the server. Do not commit this file.

```env
PORT=4000
NODE_ENV=production
CLIENT_ORIGIN=https://your-frontend-domain.com
API_BASE_URL=https://your-backend-domain.com
GITHUB_OAUTH_CALLBACK_URL=https://your-backend-domain.com/api/auth/github/callback
FIREBASE_SERVICE_ACCOUNT_JSON={"type":"service_account",...}
SMTP_HOST=smtp.example.com
SMTP_PORT=465
SMTP_SECURE=true
SMTP_USER=
SMTP_PASS=
```

Set the frontend API URL when building:

```bash
export VITE_API_BASE_URL=https://your-backend-domain.com/api
```

## Build And Run

```bash
docker compose -f docker-compose.prod.yml build
docker compose -f docker-compose.prod.yml up -d
```

The production frontend serves static files through Nginx on port `80`.
The backend runs Express with `npm start` on port `4000`.

## Check Status

```bash
docker compose -f docker-compose.prod.yml ps
docker compose -f docker-compose.prod.yml logs -f
curl http://localhost:4000/api/health
```

## Stop

```bash
docker compose -f docker-compose.prod.yml down
```

## Local Development

For local development, keep using:

```bash
docker compose up -d
```
