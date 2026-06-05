# Database

## Standard

Use PostgreSQL for every project.

Use Prisma as the ORM and migration tool.

Do not use:

- SQLite
- MongoDB

## Prisma Configuration

Use a PostgreSQL datasource:

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}
```

Generate Prisma Client during builds:

```bash
npx prisma generate
```

Apply production migrations with:

```bash
npx prisma migrate deploy
```

Use development migrations with:

```bash
npx prisma migrate dev
```

## DATABASE_URL

Local example:

```text
DATABASE_URL="postgresql://postgres:password@localhost:5432/app_db?schema=public"
```

Docker Compose app-container example:

```text
DATABASE_URL="postgresql://postgres:password@postgres:5432/app_db?schema=public"
```

Inside Docker Compose, the hostname should be the PostgreSQL service name, usually `postgres`.

## Schema Rules

- Model durable data explicitly in Prisma.
- Use PostgreSQL-native constraints for critical integrity.
- Add indexes for common lookup paths.
- Use foreign keys with deliberate delete behavior.
- Prefer additive migrations.
- Treat destructive migrations as high risk.

## Migration Rules

Before production migration:

1. Create a database backup.
2. Review the generated SQL.
3. Confirm the migration is compatible with existing data.
4. Deploy with `npx prisma migrate deploy`.
5. Verify app logs and database logs.

Never reset production data to fix a migration.

Do not run:

```bash
npx prisma migrate reset
```

against production.

## Seed Rules

Seed scripts may create initial operational users or configuration, but must:

- read secrets from environment variables,
- avoid hardcoded production passwords,
- be idempotent where possible,
- be safe to rerun.

Recommended command:

```bash
npm run db:seed
```

Docker example:

```bash
docker compose exec app npm run db:seed
```

## Data Persistence

PostgreSQL data must live in Docker Volume, not in the app container filesystem.

Compose volume standard:

```yaml
volumes:
  postgres_data:
```

PostgreSQL mount standard:

```yaml
services:
  postgres:
    volumes:
      - postgres_data:/var/lib/postgresql/data
```

This volume must survive:

- app image rebuild,
- PostgreSQL container recreate,
- `docker compose down`,
- VPS reboot.

## Backup Requirement

Backup before:

- production code update,
- schema migration,
- dependency upgrade affecting data access,
- database configuration change,
- incident recovery attempt.

See `backup.md`.
