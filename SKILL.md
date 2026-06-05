---
name: production-web-platform
description: Company-wide production web platform standards for reusable full-stack applications. Use when Codex needs to create, review, extend, deploy, harden, or troubleshoot a generic Next.js + TypeScript + Prisma + PostgreSQL application using Docker, Docker Compose, Nginx, Let's Encrypt SSL, and Ubuntu VPS infrastructure, with strict rules forbidding SQLite, MongoDB, PM2, and non-persistent database storage.
---

# Production Web Platform

Use this skill as the infrastructure baseline for production-ready full-stack web projects.

This skill contains no business logic. It defines reusable engineering, database, Docker, deployment, backup, and troubleshooting standards.

## Mandatory Stack

Use:

- Next.js
- TypeScript
- Prisma
- PostgreSQL
- Docker
- Docker Compose
- Nginx
- Let's Encrypt SSL
- Ubuntu VPS

Do not use:

- SQLite
- MongoDB
- PM2

## Required Production Shape

Every production project must use separate containers:

```text
App container
PostgreSQL container
```

PostgreSQL data must be persisted by Docker Volume.

The following operations must not delete data:

- code upgrade,
- image rebuild,
- container rebuild,
- container restart,
- VPS reboot.

## Start Here

Before implementing infrastructure work:

1. Read `architecture.md` for application structure rules.
2. Read `database.md` for PostgreSQL and Prisma rules.
3. Read `docker.md` for Dockerfile and Compose standards.
4. Read `deployment.md` for Ubuntu VPS, Nginx, and SSL deployment.
5. Read `backup.md` before production changes or migrations.
6. Read `troubleshooting.md` when services fail, builds fail, or data safety is uncertain.

## Operating Principles

- Preserve production data first.
- Prefer boring, standard, observable infrastructure.
- Keep application and database processes separate.
- Keep environment configuration explicit.
- Run migrations through Prisma.
- Automate container restart with `restart: unless-stopped`.
- Never recommend destructive database-volume commands unless the user explicitly requests data deletion.

## Validation

For project code validation, prefer:

```bash
npm run lint
npm run build
```

For deployment validation, prefer:

```bash
docker compose config
docker compose ps
docker compose logs -f app
docker compose logs -f postgres
```

## Reference Files

- `architecture.md`: generic full-stack application architecture.
- `database.md`: PostgreSQL and Prisma standards.
- `docker.md`: Dockerfile, Docker Compose, volume, and container rules.
- `deployment.md`: Ubuntu VPS, Nginx, SSL, and update flow.
- `backup.md`: backup, restore, and data-safety procedures.
- `troubleshooting.md`: common operational failures and recovery steps.
