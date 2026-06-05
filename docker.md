# Docker

## Required Shape

Production must use Docker Compose with separate services:

```text
app
postgres
```

The application and database must not run in the same container.

## Standard docker-compose.yml

Use this as the baseline:

```yaml
services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER:-postgres}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-change-me}
      POSTGRES_DB: ${POSTGRES_DB:-app_db}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-postgres} -d $${POSTGRES_DB:-app_db}"]
      interval: 10s
      timeout: 5s
      retries: 5

  app:
    build: .
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DATABASE_URL: postgresql://${POSTGRES_USER:-postgres}:${POSTGRES_PASSWORD:-change-me}@postgres:5432/${POSTGRES_DB:-app_db}?schema=public
      NODE_ENV: production
    ports:
      - "3000:3000"

volumes:
  postgres_data:
```

## Volume Rules

Required:

```yaml
volumes:
  postgres_data:
```

Required mount:

```yaml
postgres:
  volumes:
    - postgres_data:/var/lib/postgresql/data
```

Data must persist through:

- `docker compose down`,
- `docker compose build`,
- `docker compose up -d`,
- image rebuild,
- container recreate,
- VPS reboot.

Never use anonymous volumes for production PostgreSQL data.

## Restart Rules

Both services must use:

```yaml
restart: unless-stopped
```

This allows recovery after VPS reboot when Docker is enabled at boot.

## Dockerfile Rules

For Next.js projects, prefer multi-stage builds:

1. dependency install stage,
2. build stage,
3. production runtime stage.

Production runtime should:

- set `NODE_ENV=production`,
- disable telemetry when desired,
- copy only required runtime files,
- expose port `3000`,
- run migrations before starting if the project standard requires it.

Example startup script:

```sh
#!/bin/sh
set -e

npx prisma migrate deploy
npm run start
```

## Build And Start

Standard production start:

```bash
docker compose up -d --build
```

Standard update:

```bash
git pull
docker compose build
docker compose up -d
```

## Forbidden Operations

Do not run these unless explicitly deleting persisted data:

```bash
docker compose down -v
docker volume rm postgres_data
```

## Validation

Check generated Compose config:

```bash
docker compose config
```

Check containers:

```bash
docker compose ps
```

Check logs:

```bash
docker compose logs -f app
docker compose logs -f postgres
```
