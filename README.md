## OrangeHRM 

This repo contains a hardened Docker Compose setup for running OrangeHRM behind Dokploy and Traefik, plus an optional local‑development overlay.

### Stack overview

- **App**: `orangehrm/orangehrm` (Apache + PHP)
- **Database**: `mariadb` (11.x by default; consider pinning to a specific 10.11/11.x tag for production)
- **Reverse proxy / HTTPS**: handled by Dokploy + Traefik

### Files

- `docker-compose.yml` – main Dokploy compose file (named as Dokploy expects)
- `docker-compose.local.yaml` – optional overlay for local Docker Desktop
- `.env.example` – template for required environment variables
- `.env` – your real secrets (git‑ignored)

### 1. Configure environment

Copy the example file and edit values:

```bash
cp .env.example .env
```

Set at minimum:

- `MYSQL_ROOT_PASSWORD` – strong root password (admin only)
- `ORANGEHRM_DATABASE_USER` – e.g. `orangehrmadmin`
- `ORANGEHRM_DATABASE_PASSWORD` – strong app password (different from root)
- `ORANGEHRM_DATABASE_NAME` – e.g. `orangehrmprod`

Never commit `.env` – only `.env.example` belongs in git.

### 2. Deploy on Dokploy

1. Create a **Docker Compose** app in Dokploy.
2. Point the code source at this Git repository.
3. Use default compose path: `./docker-compose.yml`.
4. In **Environment**, add the same variables as in `.env.example` (Dokploy writes them to `.env` for `${VAR}` substitution).
5. In **Domains**, attach your hostname (for example `internship.ourtelekom.com.sb`) to:
   - **Service**: `orangehrm`
   - **Port**: `80`
6. Keep **Isolated deployments** enabled so Traefik and this stack share a private network.
7. Deploy the app and wait for both `mariadb` and `orangehrm` containers to become healthy.

Then visit your domain (for example `https://internship.ourtelekom.com.sb`) and follow the OrangeHRM installer, using:

- Database host: `mariadb`
- Port: `3306`
- Database name: value of `ORANGEHRM_DATABASE_NAME`
- Privileged user: value of `ORANGEHRM_DATABASE_USER`
- Privileged password: value of `ORANGEHRM_DATABASE_PASSWORD`

Choose **Existing database** if the database has already been created by the MariaDB container.

### 3. Local development (optional)

For local Docker Desktop you can also use bind mounts and host ports:

```bash
docker compose -f docker-compose.yml -f docker-compose.local.yaml up -d
```

This:

- Binds HTTP/HTTPS to `127.0.0.1:8200` and `127.0.0.1:443` by default (configurable via `HTTP_*` / `HTTPS_*` in `.env`)
- Mounts:
  - `./orange` → OrangeHRM application data
  - `./db_orange` → MariaDB data

Use this only on trusted machines; in production prefer named volumes and Dokploy backups.

### 4. Security and best practices

- **Secrets**: keep all real passwords in `.env` or Dokploy Environment, never in compose YAML or git.
- **DB user**: OrangeHRM connects as the dedicated app user, not `root`.
- **Network**: MariaDB is not exposed on any host port; it is only reachable from the `orangehrm` service.
- **Hardening**:
  - `no-new-privileges` is enabled on both services.
  - For production, pin specific image tags instead of `latest` once you decide which versions to run.
- **Backups**: use Dokploy’s volume‑backup feature against the `mariadb_data` named volume.

### 5. Troubleshooting notes

- If the installer complains **“Database already exists”**, use the **Existing database** option instead of **New database**.
- If it reports **“Access denied for Privileged Database User”**, ensure Dokploy’s env values match what you type in the installer and that the MariaDB user can connect:

  ```bash
  mariadb -u "$ORANGEHRM_DATABASE_USER" -p"$ORANGEHRM_DATABASE_PASSWORD" "$ORANGEHRM_DATABASE_NAME" -e "SELECT 1;"
  ```

- For persistent installer issues, check `src/log/installer.log` inside the `orangehrm` container.
<img width="1380" height="1548" alt="orangehrm" src="https://github.com/user-attachments/assets/371ffe89-d3e7-4f45-aea8-dc1f9da77959" />
