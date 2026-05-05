# LeoBot Deployment & Migration Guide

This guide contains crucial steps, gotchas, and known workarounds for deploying LeoBot on a new instance using this Docker Compose infrastructure. It is based on lessons learned during the migration to the `eu-2` instance.

## 1. Prerequisites
- **Docker**: Install Docker Engine.
- **Docker Compose**: You MUST use Docker Compose v2+ (e.g., v2.24.5). The default `apt` version on older Ubuntu (v1.29.2) has compatibility issues with modern Docker engines, resulting in a `KeyError: 'ContainerConfig'` during build/recreate.

## 2. Repository & Submodules
Clone this repository and ensure the `app` submodule is properly initialized:

You need to install the github CLI and run `gh auth login` with HTTPS authentication before cloning this repo, as it is protected.  
```bash
git clone https://github.com/MiscHosting/LeoBot-Infra.git
cd LeoBot-Infra
```
```bash
git submodule sync
git submodule update --init --recursive
```

## 3. Infrastructure Configuration Fixes
Before building or starting the containers, verify these configurations:

- **Database Persistence**: Ensure `docker-compose.yml` has a volume mapped for PostgreSQL data. Otherwise, the database will be wiped whenever the container restarts!
  Under the `postgres` service, add:
  ```yaml
      volumes:
        - pg-socket:/var/run/postgresql/
        - pg-data:/var/lib/postgresql/data
  ```
  And define `pg-data:` under the root `volumes:` block.

- **GUI Socket Path**: Ensure `config/gui.conf` uses the absolute socket path so it maps correctly to the shared Docker volume, instead of the default local `/app/` path:
  ```ini
  socket_path = /gui-socket/gui.sock
  ```

## 4. App Codebase Fixes (Inside `app/`)
- **Dependency Pinning**: In `app/requirements.txt`, pin psycopg to less than 3.2 (i.e., `psycopg[pool]<3.2`). Version 3.2+ renamed `pgconn_encoding` to `conn_encoding`, which causes an `ImportError` in `data/cursor.py` and immediately crashes the registry and GUI servers.
- **Missing Base Skins**: The GUI server will crash on the `/me` command with `TypeError: join() argument must be str` if the fallback skin is missing. Ensure that the `app/skins/base/` and `app/skins/sample/` directories exist and contain their respective `skin.json` files. If they were missed by git, copy them manually.

## 5. Database Restoration
If migrating data from an old instance:
1. Start only Postgres: `docker-compose up -d postgres`
2. **Missing Roles**: Before running `pg_restore`, ensure any custom roles that own specific schemas exist (e.g., if the `analytics` schema is owned by `chengxin`, the restore will fail).
   ```bash
   docker exec -i postgres psql -U appuser -d postgres -c "CREATE USER chengxin;"
   ```
3. Restore the dump: `docker exec -i postgres pg_restore -U appuser -d lion_data < backup.dump`
