# Deployment

## Target Environment

Use:

```text
Ubuntu VPS
Docker Engine
Docker Compose plugin
Nginx
Let's Encrypt SSL
PostgreSQL container
App container
```

Do not use PM2 for production.

## Ubuntu Preparation

Update the system:

```bash
sudo apt update
sudo apt upgrade -y
```

Install base packages:

```bash
sudo apt install -y ca-certificates curl gnupg nginx
```

Install Docker Engine and Compose plugin using Docker's official Ubuntu repository.

Enable Docker autostart:

```bash
sudo systemctl enable docker
```

Optionally allow the current user to run Docker:

```bash
sudo usermod -aG docker $USER
```

Log out and back in after changing groups.

Verify:

```bash
docker --version
docker compose version
```

## First Deploy

On the VPS:

```bash
cd /path/to/project
cp .env.example .env
docker compose up -d --build
```

If the project has a seed command:

```bash
docker compose exec app npm run db:seed
```

Check status:

```bash
docker compose ps
docker compose logs -f app
```

## Nginx Reverse Proxy

Proxy public traffic to the app container port published on localhost:

```nginx
server {
    listen 80;
    server_name example.com www.example.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Enable:

```bash
sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled/app
sudo nginx -t
sudo systemctl reload nginx
```

## SSL

Install Certbot:

```bash
sudo apt install -y certbot python3-certbot-nginx
```

Issue certificates:

```bash
sudo certbot --nginx -d example.com -d www.example.com
```

Verify renewal:

```bash
sudo certbot renew --dry-run
```

## Production Update

Recommended update:

```bash
git pull
docker compose build
docker compose up -d
```

Also acceptable:

```bash
git pull
docker compose up -d --build
```

Because PostgreSQL uses Docker Volume, these actions must not delete data.

## Reboot Recovery

Required conditions:

- Docker service enabled with `sudo systemctl enable docker`.
- `app` service has `restart: unless-stopped`.
- `postgres` service has `restart: unless-stopped`.
- PostgreSQL data is in Docker Volume.
- Nginx is enabled as a system service.

Expected after VPS reboot:

- PostgreSQL container starts.
- App container starts.
- Nginx serves the site.
- HTTPS remains valid.
- Persisted data remains.

## Deployment Acceptance

Scenario 1:

```bash
docker compose down
docker compose up -d
```

Expected: data remains.

Scenario 2:

```bash
git pull
docker compose up -d --build
```

Expected: data remains.

Scenario 3:

```text
VPS reboot
Docker starts
Containers recover
Nginx serves HTTPS
Data remains
```
