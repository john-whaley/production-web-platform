# Backup

## Principle

Backups are mandatory before any operation that can affect production data.

Back up before:

- production deployment,
- schema migration,
- dependency upgrade affecting persistence,
- database configuration change,
- incident recovery,
- manual database edits.

## Standard Backup

For default Compose service and database names:

```bash
docker compose exec postgres pg_dump -U postgres app_db > backup.sql
```

If the database name differs, replace `app_db`.

Timestamped backup:

```bash
docker compose exec postgres pg_dump -U postgres app_db > backup_$(date +%F_%H%M%S).sql
```

Custom user/database example:

```bash
docker compose exec postgres pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB" > backup.sql
```

## Restore

Restore:

```bash
cat backup.sql | docker compose exec -T postgres psql -U postgres app_db
```

Restart app after restore:

```bash
docker compose restart app
```

## Backup Storage

Store backups outside the application container.

Recommended:

- keep local VPS backup copy,
- copy backup to another machine or object storage,
- protect backup files because they may contain secrets and user data,
- periodically test restore in a non-production environment.

## Volume Inspection

Inspect the PostgreSQL volume:

```bash
docker volume inspect postgres_data
```

Do not rely on container filesystem paths as the only backup method.

## Dangerous Commands

These delete persisted database data when used with the production volume:

```bash
docker compose down -v
docker volume rm postgres_data
```

Use only when the user explicitly confirms permanent data deletion.

## Pre-Deployment Checklist

1. Create backup.
2. Confirm backup file exists and has non-zero size.
3. Review pending migrations.
4. Run deployment.
5. Verify containers.
6. Verify application.
7. Keep backup until the deployment is proven stable.

## Post-Restore Checklist

1. Confirm restore command completed successfully.
2. Restart app.
3. Check app logs.
4. Check PostgreSQL logs.
5. Verify critical user-facing flows.
6. Keep the restore source file until the system is stable.
