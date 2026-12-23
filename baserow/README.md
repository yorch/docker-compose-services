# Baserow

Open-source no-code database and application builder, an alternative to Airtable.

## Features

- Spreadsheet-like databases with grid, gallery, form, kanban and calendar views
- Application builder, automations and dashboards
- REST API and webhooks
- External PostgreSQL (with pgvector) and Redis

## Quick Start

The image comes from the [yorch/baserow](https://github.com/yorch/baserow) fork on GHCR. The
fork publishes `develop-latest` from `main` and version tags on release tags. If the
packages are private, log in first with `docker login ghcr.io`.

The rolling `develop-latest` image is `linux/amd64`; the compose file pins that
platform, so on Apple Silicon Docker runs it through emulation. Expect the first
startup migrations to be slow, while later starts are normal.

```bash
# Creates .env and generates the secrets
../setup-env.sh baserow

# Dev - web app on http://localhost:3080
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Behind Traefik - HTTPS through the reverse proxy
docker compose -f docker-compose.yml -f docker-compose.for-traefik.yml up -d
```

For Traefik, set `DOMAIN` and `BASEROW_PUBLIC_URL=https://<DOMAIN>` in `.env` first.
The overlay joins an external network that must already exist. Create it once per host:

```bash
../traefik3/setup.sh   # docker network create traefik
```

The first start runs the database migrations and can take several minutes. Traefik does
not route to the container until its health check passes. Follow progress with
`docker compose -f docker-compose.yml -f docker-compose.dev.yml logs -f baserow` and
wait for `Baserow is now available`.

### Create the admin account, then close signups

**The first account registered becomes the instance admin**, so register as soon as the
instance is up. Public signup stays open after that. To close it, go to
**Admin > Settings** and turn off new account creation. There is no environment
variable for this.

## Services

| Service   | Description                                                    |
| --------- | -------------------------------------------------------------- |
| `baserow` | All-in-one image: web frontend, API, background workers, Caddy |
| `db`      | PostgreSQL 15 with pgvector                                    |
| `redis`   | Task queue, cache and realtime updates                         |

## Environment Variables

| Variable                    | Description                                                          | Default                         |
| --------------------------- | -------------------------------------------------------------------- | ------------------------------- |
| `DOMAIN`                    | Hostname Traefik routes to Baserow (Traefik only)                    | -                               |
| `BASEROW_PUBLIC_URL`        | Address used in the browser (**required**)                           | -                               |
| `BASEROW_VERSION`           | Image tag: `develop-latest` from the fork's `main`, or a release tag | `develop-latest`                |
| `BASEROW_IMAGE`             | Image repository                                                     | `ghcr.io/yorch/baserow/baserow` |
| `SECRET_KEY`                | Application secret (**required**)                                    | -                               |
| `BASEROW_JWT_SIGNING_KEY`   | Signs login tokens (**required**)                                    | -                               |
| `DATABASE_NAME`             | Database name                                                        | `baserow`                       |
| `DATABASE_USER`             | Database user                                                        | `baserow`                       |
| `DATABASE_PASSWORD`         | Database password (**required**)                                     | -                               |
| `REDIS_PASSWORD`            | Redis password (**required**, URL-safe characters)                   | -                               |
| `BASEROW_AMOUNT_OF_WORKERS` | Background worker processes                                          | `1`                             |
| `SYNC_TEMPLATES_ON_STARTUP` | Import the bundled templates on startup                              | `true`                          |
| `EMAIL_SMTP`                | Any value enables SMTP                                               | -                               |
| `EMAIL_SMTP_HOST`           | SMTP host                                                            | -                               |
| `EMAIL_SMTP_PORT`           | SMTP port                                                            | `587`                           |
| `EMAIL_SMTP_USER`           | SMTP username                                                        | -                               |
| `EMAIL_SMTP_PASSWORD`       | SMTP password                                                        | -                               |
| `EMAIL_SMTP_USE_TLS`        | Any value enables STARTTLS                                           | -                               |
| `EMAIL_SMTP_USE_SSL`        | Any value enables implicit TLS (not together with `USE_TLS`)         | -                               |
| `FROM_EMAIL`                | Sender address                                                       | `no-reply@localhost`            |
| `BASEROW_PORT`              | Host port in the dev overlay. Match it in `BASEROW_PUBLIC_URL`       | `3080`                          |
| `DEV_BIND_IP`               | Host interface for the dev overlay's Postgres and Redis              | `127.0.0.1`                     |

## Volumes

| Host Path         | Container Path             | Description                 |
| ----------------- | -------------------------- | --------------------------- |
| `./data/baserow`  | `/baserow/data`            | Uploaded files, Caddy state |
| `./data/postgres` | `/var/lib/postgresql/data` | Database data               |
| `./data/redis`    | `/data`                    | Redis persistence           |

## Backups and upgrades

Back up the database and the uploaded files together:

```bash
docker compose exec db sh -c 'pg_dump -U "$POSTGRES_USER" -Fc "$POSTGRES_DB"' > baserow.dump
sudo tar czf baserow-files.tar.gz data/baserow
```

The `docker compose exec` form needs the compose files recorded once, for example with
`../mode.sh . dev`.

To upgrade, back up first, change `BASEROW_VERSION`, then run `up -d` again. Migrations
run on startup. Do not move Postgres off version 15 without a dump and restore.

## Links

- [Baserow website](https://baserow.io/)
- [Install with Docker](https://baserow.io/docs/installation%2Finstall-with-docker)
- [Configuration reference](https://baserow.io/docs/installation%2Fconfiguration)
- [Fork repository](https://github.com/yorch/baserow)
- [Upstream repository](https://github.com/baserow/baserow)
