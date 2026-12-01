# Cal.diy

Self-hosted scheduling and booking pages, the MIT-licensed community edition of Cal.com.

## Features

- Public booking pages with event types and availability schedules
- Calendar and video conferencing integrations from the app store
- Setup wizard that creates the first admin account
- PostgreSQL included; database migrations run on every start

## About the image

Upstream [calcom/cal.diy](https://github.com/calcom/cal.diy) publishes **no Docker
image** ([issue #28995](https://github.com/calcom/cal.diy/issues/28995)), so this stack
uses a build from the community fork
[OpenCal-Community/cal.diy](https://github.com/OpenCal-Community/cal.diy), pinned by
digest. It is a third party that will handle your calendar credentials, so decide
whether you trust it.

What was checked when pinning `v7.0.1` (commit `66fd441`):

- Compared with upstream, that commit differs only in two CI files
  (`.github/actions/docker-build-and-test/action.yml` and
  `.github/workflows/release-docker.yaml`).
- The pinned digest appears in the fork's public GitHub Actions release run.
- The image itself carries no signature or provenance attestation, and its contents
  were not rebuilt and compared.

The release pushed the amd64 and ARM64 builds to the same tag, and amd64 won. **On
ARM64** set `CALDIY_IMAGE` to the ARM digest shown in `.env.sample`. That manifest has
no tag of its own, so the registry could remove it later.

To change versions, check the new tag the same way and update the digest in
`docker-compose.yml`, `docker-compose.dev.yml` and `.env.sample`.

## Quick Start

```bash
# Creates .env and generates the secrets
../setup-env.sh cal-diy

# Dev - web app on http://localhost:3000
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# Dev + Prisma Studio (opt-in profile) on 127.0.0.1:5555
docker compose -f docker-compose.yml -f docker-compose.dev.yml --profile studio up -d

# Behind Traefik - HTTPS through the reverse proxy
docker compose -f docker-compose.yml -f docker-compose.for-traefik.yml up -d
```

For Traefik, set `DOMAIN` and `NEXT_PUBLIC_WEBAPP_URL=https://<DOMAIN>` in `.env`
first. The overlay joins an external network that must already exist. Create it once
per host:

```bash
../traefik3/setup.sh   # docker network create traefik
```

The first start takes a few minutes: it rewrites the built-in URL, migrates the
database and seeds the app store. Traefik does not route to the container until its
health check passes.

### Create the admin account right away

Open `<NEXT_PUBLIC_WEBAPP_URL>/auth/setup`. While the database has no users, **anyone
who can reach the instance can create the admin**, so do this as soon as it is up. The
password needs at least 15 characters with a number and mixed case. The "Connect your
Calendar" step can be skipped by going to `/event-types`.

Public signup is disabled by default (`NEXT_PUBLIC_DISABLE_SIGNUP=true`).

## Scheduled jobs

This stack runs no scheduler. Upstream relies on an external one to call these
endpoints (for example from the host's crontab):

| Endpoint                                   | Method | Suggested schedule | Authorization header   |
| ------------------------------------------ | ------ | ------------------ | ---------------------- |
| `/api/tasks/cron`                          | GET    | every minute       | `Bearer <CRON_SECRET>` |
| `/api/tasks/cleanup`                       | GET    | daily              | `Bearer <CRON_SECRET>` |
| `/api/cron/calendar-subscriptions`         | GET    | every 5 minutes    | `Bearer <CRON_SECRET>` |
| `/api/cron/calendar-subscriptions-cleanup` | GET    | daily              | `Bearer <CRON_SECRET>` |
| `/api/cron/selected-calendars`             | GET    | every 5 minutes    | `Bearer <CRON_SECRET>` |
| `/api/cron/bookingReminder`                | POST   | every 15 minutes   | `<CRON_API_KEY>`       |
| `/api/cron/webhookTriggers`                | POST   | every minute       | `<CRON_API_KEY>`       |
| `/api/cron/changeTimeZone`                 | POST   | hourly             | `<CRON_API_KEY>`       |

```bash
curl -fsS -H "Authorization: Bearer $CRON_SECRET" https://cal.example.com/api/tasks/cron
```

## Not included

The API v2 service (`apps/api/v2`) has no published image and is not part of this
stack, so neither is Redis, which only that service uses.

## Environment Variables

| Variable                     | Description                                                                | Default                             |
| ---------------------------- | -------------------------------------------------------------------------- | ----------------------------------- |
| `DOMAIN`                     | Hostname Traefik routes to Cal.diy (Traefik only)                          | -                                   |
| `NEXT_PUBLIC_WEBAPP_URL`     | Public URL, no trailing slash (**required**)                               | -                                   |
| `NEXTAUTH_URL`               | Auth server URL                                                            | `<NEXT_PUBLIC_WEBAPP_URL>/api/auth` |
| `CALDIY_IMAGE`               | Image override, needed on ARM64                                            | pinned amd64 `v7.0.1`               |
| `NEXTAUTH_SECRET`            | Session secret (**required**, `openssl rand -hex 32`)                      | -                                   |
| `CALENDSO_ENCRYPTION_KEY`    | Encrypts app credentials (**required**, exactly 32 chars, never change it) | -                                   |
| `CRON_API_KEY`               | Key for `/api/cron` endpoints (**required**)                               | -                                   |
| `CRON_SECRET`                | Bearer token for `/api/tasks` and calendar cron endpoints (**required**)   | -                                   |
| `POSTGRES_USER`              | Database user                                                              | `calcom`                            |
| `POSTGRES_PASSWORD`          | Database password (**required**, URL-safe characters)                      | -                                   |
| `POSTGRES_DB`                | Database name                                                              | `calcom`                            |
| `NEXT_PUBLIC_DISABLE_SIGNUP` | `true` closes public registration                                          | `true`                              |
| `CALCOM_TELEMETRY_DISABLED`  | `1` disables usage telemetry                                               | `1`                                 |
| `EMAIL_FROM`                 | Sender address                                                             | -                                   |
| `EMAIL_FROM_NAME`            | Sender name                                                                | `Cal.diy`                           |
| `EMAIL_SERVER_HOST`          | SMTP host                                                                  | -                                   |
| `EMAIL_SERVER_PORT`          | SMTP port (`465` uses implicit TLS)                                        | `587`                               |
| `EMAIL_SERVER_USER`          | SMTP username                                                              | -                                   |
| `EMAIL_SERVER_PASSWORD`      | SMTP password                                                              | -                                   |
| `GOOGLE_API_CREDENTIALS`     | Google OAuth client JSON, for Google Calendar                              | -                                   |
| `GOOGLE_LOGIN_ENABLED`       | Allow signing in with Google                                               | `false`                             |
| `CALDIY_PORT`                | Host port in the dev overlay. Match it in `NEXT_PUBLIC_WEBAPP_URL`         | `3000`                              |
| `DEV_BIND_IP`                | Host interface for the dev overlay's Postgres and Prisma Studio            | `127.0.0.1`                         |

## Volumes

| Host Path         | Container Path        | Description   |
| ----------------- | --------------------- | ------------- |
| `./data/postgres` | `/var/lib/postgresql` | Database data |

Back up the database together with `CALENDSO_ENCRYPTION_KEY`; one is of little use
without the other.

## Links

- [Cal.diy (upstream)](https://github.com/calcom/cal.diy)
- [Community fork that publishes the image](https://github.com/OpenCal-Community/cal.diy)
- [Docker Hub image](https://hub.docker.com/r/opencalcommunity/cal.diy)
