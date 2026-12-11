# Janus

> **Disclaimer — personal project**
>
> This is a personal project, provided **"as is"** and **without warranty of any kind**, express or implied. To the maximum extent permitted by law, I **reject any and all liability** for any loss, damage, data loss, security incident, downtime or other harm arising from the use, deployment, modification or misconfiguration of this software, its images or this documentation.
>
> Support is provided only on a **voluntary, best-effort basis**, when I am able and willing to do so. It is not guaranteed and may stop at any time. You are responsible for reviewing the security, licensing and compliance of your own deployment and for keeping your own backups.

Janus is a modular IT asset inventory: a searchable catalogue, a visual location tree (site → building → floor → room → desk) and one place where every device, its state and its assignment live.

This repository distributes the **published Docker images** and the documentation needed to run them. The application source is maintained in a private repository.

![Janus sign-in](screenshots/01-login.jpeg)

## What it does

- **Inventory for any asset type** — categories define the fields, so monitors, laptops, switches, phones or printers share one list without a table per type.
- **Locations as a tree** — sites, buildings, floors, rooms and desks; every place shows the assets assigned directly to it, grouped behind an asset count and expandable in place. Assets can be moved to another location or unassigned without deleting them.
- **Catalogue** — nested categories, a global field dictionary and per-category containment.
- **Effective location** — an asset inherits the location of its container, so a card inside a rack inside a room is still found from the room.
- **States, search and filters** — state, location, free text and category-aware columns.
- **Sessions and permissions** — httpOnly cookie sessions, groups with per-module read/manage levels and a superuser for metadata.
- **Plans and photos** — one plan per site/building/floor and one photo per place, stored in PostgreSQL.
- **Logical network** (included module) — VLANs, subnets and an address grid.

![Inventory categories](screenshots/02-inventory.jpeg)

| Assets | Asset form |
| --- | --- |
| ![Assets inventory](screenshots/03-assets.jpeg) | ![Asset form](screenshots/05-asset-form.jpeg) |

| Locations with assigned assets | Catalogue |
| --- | --- |
| ![Locations tree](screenshots/04-locations.jpeg) | ![Catalogue](screenshots/06-catalogue.jpeg) |

## Quick start

Requirements: Docker Engine or Docker Desktop with Compose v2.

```bash
cp .env.example .env
# Edit .env and set a JANUS_JWT_SECRET of at least 32 bytes:
#   openssl rand -base64 48

docker compose up -d
```

Open <http://localhost:8080>.

The first start creates the superuser `admin@janus.local` and prints a temporary password **once** in the backend log:

```bash
docker compose logs janus | grep -A2 "superuser created"
```

Sign in, change the password, and explore the security and network example data. The asset catalogue starts empty; the screenshots below use a separate demo dataset. The default compose profile runs in development mode, seeds the example users and network, and logs email instead of sending it. It is not a production configuration.

### Published image

| Image | Purpose |
| --- | --- |
| `ghcr.io/sanju-es/asgard-janus:<tag>` | One container with the Go API, the embedded migrations and the compiled Vue client served by nginx; `/api` is proxied internally |

Pin `JANUS_VERSION` in `.env` to a released tag; `latest` is convenient for a first look but not for production. The compose file pulls this image and starts PostgreSQL 16 alongside it.

## Configuration

| Variable | Default in the demo compose | Notes |
| --- | --- | --- |
| `JANUS_HTTP_PORT` | `8080` | Host port of the web client |
| `JANUS_PUBLIC_URL` | `http://localhost:8080` | Public origin used in links and CORS |
| `JANUS_JWT_SECRET` | — | **Required**, at least 32 bytes, no whitespace |
| `JANUS_ENV` | `dev` | `production` enables the hardening rules |
| `JANUS_SECURE_COOKIE` | `false` | Must be `true` behind HTTPS |
| `JANUS_SEED_EXAMPLE` | `true` | Demo seed; refused in production |
| `JANUS_MAIL_TRANSPORT` | `log` | `smtp` is required in production |
| `JANUS_ADMIN_EMAIL` | `admin@janus.local` | Bootstrap superuser |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `janus` / — / `janus` | Bundled database; the password is required |

See [`.env.example`](.env.example) for the full demo profile.

## Production checklist

- Put the web client behind **HTTPS** and set `JANUS_ENV=production` and `JANUS_SECURE_COOKIE=true`.
- Use a random `JANUS_JWT_SECRET` (32+ bytes) and a strong database password.
- Configure SMTP (`JANUS_MAIL_TRANSPORT=smtp`, host, port, user, password, from); the log transport is development-only.
- Disable the demo seed (`JANUS_SEED_EXAMPLE=false`) and do not publish the database port.
- Pin image tags and take PostgreSQL backups of the `janus_pgdata` volume.
- The container listens on 8080; terminate TLS in front of it (reverse proxy or ingress) and forward `/` and `/api`.
- Keep the admin account and the bootstrap password out of the repository; rotate credentials after the first login.
- Review the security findings recorded in the private source repository before exposing the service.

## Architecture

```
browser ──► janus image (nginx :8080 ──/api──► Go API :8081) ──► PostgreSQL 16
```

One application container holds the web client and the API; the database is the only separate service. The API applies the embedded migrations on startup (`JANUS_MIGRATE=true`), bootstraps the superuser when the database is empty and optionally seeds the example dataset. Uploaded photos and plans live in PostgreSQL, so the database volume is the only stateful volume.

## Repository scope

This public repository contains only:

- the published image references and the Compose file;
- the runtime documentation and screenshots in this README;
- the ISC [LICENSE](LICENSE).

It does **not** contain the application source, credentials or production data. The screenshots use fictional demo data.

## License

Released under the [ISC License](LICENSE). The images and this documentation are distributed under the same terms; the source code is maintained in a private repository. Third-party components keep their own licences.
