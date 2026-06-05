# Troubleshooting

## First Commands

Check containers:

```bash
docker compose ps
```

Check app logs:

```bash
docker compose logs -f app
```

Check database logs:

```bash
docker compose logs -f postgres
```

Validate Compose config:

```bash
docker compose config
```

## App Cannot Connect To Database

Check:

- `DATABASE_URL` uses host `postgres` inside Docker Compose.
- `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` match.
- PostgreSQL service is healthy.
- App service depends on PostgreSQL health check.

Useful command:

```bash
docker compose exec postgres pg_isready -U postgres
```

## Migration Fails

Steps:

1. Stop and read the migration error.
2. Do not reset production.
3. Confirm backup exists.
4. Review Prisma migration SQL.
5. Fix migration forward.
6. Re-run:

```bash
docker compose exec app npx prisma migrate deploy
```

Forbidden in production:

```bash
npx prisma migrate reset
```

## Data Missing After Restart

Immediately check whether the volume exists:

```bash
docker volume ls
docker volume inspect postgres_data
```

Check `docker-compose.yml` for:

```yaml
volumes:
  postgres_data:
```

and:

```yaml
postgres:
  volumes:
    - postgres_data:/var/lib/postgresql/data
```

If `docker compose down -v` was run, the volume may have been deleted. Restore from backup.

## App Container Keeps Restarting

Check logs:

```bash
docker compose logs --tail=200 app
```

Common causes:

- missing environment variable,
- failed Prisma migration,
- invalid `DATABASE_URL`,
- build artifact missing,
- app port conflict,
- incompatible dependency change.

## PostgreSQL Container Unhealthy

Check logs:

```bash
docker compose logs --tail=200 postgres
```

Common causes:

- wrong password after volume already initialized,
- corrupted volume,
- disk full,
- permission issue,
- invalid healthcheck database/user.

Check disk:

```bash
df -h
```

## Nginx 502

Check:

- app container is running,
- app listens on port `3000`,
- Compose publishes `3000:3000`,
- Nginx proxies to `http://127.0.0.1:3000`,
- firewall allows 80/443.

Commands:

```bash
docker compose ps
curl -I http://127.0.0.1:3000
sudo nginx -t
sudo systemctl status nginx
```

## SSL Failure

Check:

```bash
sudo certbot certificates
sudo certbot renew --dry-run
sudo nginx -t
```

Common causes:

- DNS not pointing to VPS,
- port 80 blocked,
- Nginx config invalid,
- certificate renewal failed.

## Build Fails

Run:

```bash
npm run lint
npm run build
```

Then:

```bash
docker compose build --no-cache app
```

Common causes:

- missing lockfile,
- dependency mismatch,
- TypeScript error,
- Prisma Client not generated,
- environment variable required during build.

## Safe Recovery Order

1. Do not delete volumes.
2. Capture logs.
3. Create a backup if PostgreSQL is still accessible.
4. Validate Compose config.
5. Restart app only:

```bash
docker compose restart app
```

6. Restart both services if needed:

```bash
docker compose up -d
```

7. Restore from backup only when data loss or corruption is confirmed.
