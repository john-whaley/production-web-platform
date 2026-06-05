# Architecture

## Purpose

Define a reusable full-stack web application architecture for production projects.

This document is infrastructure-only. Do not add domain concepts, workflows, or business-specific entities here.

## Standard Application Stack

Use:

- Next.js App Router
- TypeScript
- Prisma ORM
- PostgreSQL
- Docker and Docker Compose
- Nginx reverse proxy
- Let's Encrypt SSL
- Ubuntu VPS

## Repository Layout

Recommended structure:

```text
app/
components/
components/ui/
lib/
prisma/
prisma/migrations/
public/
scripts/
docs/
Dockerfile
docker-compose.yml
.env.example
README.md
```

## Application Layers

Keep clear boundaries:

- `app/`: pages, layouts, route handlers, server actions when appropriate.
- `components/`: reusable UI and feature components.
- `components/ui/`: local UI primitives.
- `lib/`: shared server/client-safe helpers, auth, validators, Prisma client.
- `prisma/`: schema, migrations, seed.
- `scripts/`: operational scripts used by Docker or deployment.
- `docs/`: deployment and operations documentation.

## Runtime Rules

- The app runs as a Node.js process inside the app container.
- The database runs only in the PostgreSQL container.
- The app connects to PostgreSQL over the Docker Compose service network.
- Production traffic reaches the app through Nginx.
- Nginx terminates HTTPS or delegates certificate handling through Certbot integration.

## Configuration Rules

Use environment variables for:

- `DATABASE_URL`
- authentication secrets,
- public application name,
- PostgreSQL container user,
- PostgreSQL container password,
- PostgreSQL database name.

Keep `.env.example` complete but safe. Do not put real production secrets in source control.

## Authentication Guidance

The skill does not require a specific auth implementation, but production projects should:

- store secrets in environment variables,
- use secure cookies or vetted auth libraries,
- protect write operations,
- avoid exposing default credentials in UI,
- separate admin-only operations from read-only operations.

## API Guidance

For route handlers:

- validate request bodies,
- validate route params,
- return consistent JSON responses,
- enforce authorization before writes,
- avoid leaking stack traces to clients,
- log enough information for operations without exposing secrets.

## UI Guidance

For production admin and operational interfaces:

- keep layouts dense and readable,
- make destructive actions explicit,
- show empty states and loading states,
- provide pagination for large lists,
- include total counts in paginated views,
- prefer icons from the existing icon library,
- avoid marketing layouts in operational surfaces.

## Observability Basics

At minimum, support:

- `docker compose logs -f app`
- `docker compose logs -f postgres`
- health checks for PostgreSQL,
- clear startup failures when migrations or env vars are wrong.

## Upgrade Philosophy

Code changes, image rebuilds, and container restarts must be routine operations. They must not require database re-creation and must not delete persisted data.
