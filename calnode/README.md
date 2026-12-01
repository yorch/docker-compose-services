# Calnode

Lean, self-hostable scheduling and booking pages: a single Go binary with SQLite, an alternative to Calendly and Cal.com.

## Features

- Event types, availability rules and team routing (fixed, round-robin, collective)
- Google Calendar, Microsoft 365 and CalDAV calendars
- Self-serve reschedule and cancel links, branded emails and webhooks
- REST API and an MCP server for AI agents
- No separate database, cache or queue: one container and one `./data` folder

## Quick Start

```bash
# Creates .env and generates the secrets
../setup-env.sh calnode

# Dev - web app on http://localhost:3000
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Behind Traefik - HTTPS through the reverse proxy
docker compose -f docker-compose.yml -f docker-compose.for-traefik.yml up -d
```

For Traefik, set `DOMAIN` and `BASE_URL=https://<DOMAIN>` in `.env` first. The overlay
joins an external network that must already exist. Create it once per host:

```bash
../traefik3/setup.sh   # docker network create traefik
```

### Create the owner account right away

Open the site; it redirects to `/admin/` and offers first-run setup. **Until the owner
account exists, anyone who can reach the instance can create it**, so do this as soon as
the container is healthy. After that, other users join by invitation only.

### Keep the secrets

`./setup-env.sh` fills `CALNODE_ENCRYPTION_KEY` and `CALNODE_RECOVERY_SECRET`. The first
seals everything the app stores for you (SMTP and OAuth secrets); without it the
database cannot be read back. **Copy both somewhere other than this server.** The
recovery secret is only useful if it is kept apart from `.env`.

## Behind a reverse proxy

The proxy must forward the original `Host` header, because the app compares it with the
request's `Origin` and answers admin writes with `403` otherwise. Traefik does this by
default. The Traefik overlay also sets `TRUSTED_PROXY_CIDRS` to the private ranges so
rate limits apply per visitor.

## Backups

The database lives in `./data/calnode.db` in WAL mode, so copying it while the app runs
is not a reliable backup. Set `LITESTREAM_REPLICA_URL` (and, for providers other than AWS
S3, `LITESTREAM_ENDPOINT`) to replicate it continuously to a private S3-compatible bucket.
An empty `./data` is restored from the replica on start. The replica holds the database
but **not** the encryption key. Keep `CALNODE_ENCRYPTION_KEY` as described above.

## Environment Variables

| Variable                       | Description                                                          | Default                                   |
| ------------------------------ | -------------------------------------------------------------------- | ----------------------------------------- |
| `DOMAIN`                       | Hostname Traefik routes to Calnode (Traefik only)                    | -                                         |
| `BASE_URL`                     | Public URL with scheme (**required**)                                | -                                         |
| `CALNODE_VERSION`              | Image tag                                                            | `0.14.0`                                  |
| `CALNODE_ENCRYPTION_KEY`       | Seals stored secrets (**required**, never lose it)                   | -                                         |
| `CALNODE_RECOVERY_SECRET`      | Escrow for the data key (**required**, store it elsewhere)           | -                                         |
| `EMAIL_SMTP_HOST`              | SMTP host; empty skips email                                         | -                                         |
| `EMAIL_SMTP_PORT`              | SMTP port                                                            | `587`                                     |
| `EMAIL_SMTP_USER`              | SMTP username                                                        | -                                         |
| `EMAIL_SMTP_PASS`              | SMTP password                                                        | -                                         |
| `EMAIL_SMTP_STARTTLS`          | STARTTLS, for port 587                                               | `true`                                    |
| `EMAIL_SMTP_TLS`               | Implicit TLS, for port 465                                           | `false`                                   |
| `EMAIL_FROM_ADDRESS`           | Sender address                                                       | `bookings@localhost`                      |
| `EMAIL_FROM_NAME`              | Sender name                                                          | `Calnode`                                 |
| `GOOGLE_CLIENT_ID`             | Google OAuth client ID                                               | -                                         |
| `GOOGLE_CLIENT_SECRET`         | Google OAuth client secret                                           | -                                         |
| `MICROSOFT_CLIENT_ID`          | Microsoft OAuth client ID                                            | -                                         |
| `MICROSOFT_CLIENT_SECRET`      | Microsoft OAuth client secret                                        | -                                         |
| `MICROSOFT_TENANT`             | Entra tenant, or `common` for any account                            | `common`                                  |
| `LITESTREAM_REPLICA_URL`       | Backup target, for example `s3://bucket/calnode`; empty turns it off | -                                         |
| `LITESTREAM_ACCESS_KEY_ID`     | Backup bucket access key                                             | -                                         |
| `LITESTREAM_SECRET_ACCESS_KEY` | Backup bucket secret key                                             | -                                         |
| `LITESTREAM_ENDPOINT`          | S3 endpoint, for providers other than AWS                            | -                                         |
| `LITESTREAM_REGION`            | Bucket region, if the provider needs one                             | -                                         |
| `TRUSTED_PROXY_CIDRS`          | Networks whose `X-Forwarded-For` is believed (Traefik overlay)       | `10.0.0.0/8,172.16.0.0/12,192.168.0.0/16` |
| `CALNODE_PORT`                 | Host port in the dev overlay. Match it in `BASE_URL`                 | `3000`                                    |

Settings that Calnode also exposes in its admin pages (email, Google) can be set there
instead. An environment variable wins over a stored setting.

## Volumes

| Host Path | Container Path | Description                    |
| --------- | -------------- | ------------------------------ |
| `./data`  | `/data`        | SQLite database (`calnode.db`) |

## Links

- [Calnode](https://github.com/Calnode/calnode)
- [Deployment guide](https://github.com/Calnode/calnode/blob/main/DEPLOY.md)
- [Container images](https://github.com/Calnode/calnode/pkgs/container/calnode)
