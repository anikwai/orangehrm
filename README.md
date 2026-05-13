## OrangeHRM on Dokploy

Hardened Docker Compose setup for OrangeHRM behind Dokploy + Traefik, with optional local dev overlay.

### Stack

- **App**: `orangehrm/orangehrm` (Apache + PHP)
- **Database**: `mariadb` (11.x)
- **Proxy**: Dokploy + Traefik

### Files

- `docker-compose.yml` – main Dokploy compose file
- `docker-compose.local.yaml` – local Docker Desktop overlay
- `.env.example` – env template
- `.env` – real secrets (git-ignored)

### 1. Configure env

```bash
cp .env.example .env
```

Required vars:

- `MYSQL_ROOT_PASSWORD`
- `ORANGEHRM_DATABASE_USER`
- `ORANGEHRM_DATABASE_PASSWORD`
- `ORANGEHRM_DATABASE_NAME`

Never commit `.env`.

### 2. Deploy on Dokploy

1. Create a **Docker Compose** app in Dokploy, point at this repo.
2. Compose path: `./docker-compose.yml`.
3. Add env vars from `.env.example` in Dokploy's **Environment** tab.
4. Attach your domain to service `orangehrm` on port `80`.
5. Keep **Isolated deployments** enabled.
6. Deploy and wait for both containers to become healthy.

Visit your domain and run the OrangeHRM installer:

| Field | Value |
|---|---|
| Database host | `mariadb` |
| Port | `3306` |
| Database name | `$ORANGEHRM_DATABASE_NAME` |
| Privileged user | `$ORANGEHRM_DATABASE_USER` |
| Privileged password | `$ORANGEHRM_DATABASE_PASSWORD` |

Choose **Existing database** if the container already created it.

### 3. Local dev (optional)

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yaml up -d
```

Binds HTTP/HTTPS to `127.0.0.1:8200` / `127.0.0.1:443` (configurable via `HTTP_*` / `HTTPS_*` in `.env`). Mounts `./orange` and `./db_orange` for app and DB data.

### 4. Security

- Keep secrets in `.env` or Dokploy, never in git.
- DB connects as app user, not `root`.
- MariaDB is not exposed on any host port.
- `no-new-privileges` enabled on all services.
- Pin image tags for production.
- Backup `mariadb_data` via Dokploy volume backup.

### 5. Troubleshooting

- **"Database already exists"** → use **Existing database** option.
- **"Access denied"** → verify env vars match and test connectivity:
  ```bash
  mariadb -u "$ORANGEHRM_DATABASE_USER" -p"$ORANGEHRM_DATABASE_PASSWORD" "$ORANGEHRM_DATABASE_NAME" -e "SELECT 1;"
  ```
- Check `src/log/installer.log` inside the container for persistent issues.

### Installer screenshot

![OrangeHRM Starter installer progress](./assets/orangehrm-installer-screenshot.png)

### OrangeHRM Logo

![OrangeHRM Logo](./orangehrm.png)

