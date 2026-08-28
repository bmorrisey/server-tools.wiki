# Deploying a delta-v app with server-tools

A worked example of running an application built from the Δv Engineering dev
container boilerplate on a single-box Docker VPS, with server-tools watching
it, backing it up, and deploying it.

The two projects do not overlap. delta-v is where you write the application.
server-tools is where you keep it alive. This page is the seam between them.

## Versions at the time of writing

| Project | Reference |
| --- | --- |
| delta-v | [rollinsio/delta-v-dev-container-boilerplate](https://github.com/rollinsio/delta-v-dev-container-boilerplate) |
| delta-v commit | [`8cc51e3`](https://github.com/rollinsio/delta-v-dev-container-boilerplate/commit/8cc51e39d545bc278939c9203c9f0ac6b170ec6c) (`8cc51e39d545bc278939c9203c9f0ac6b170ec6c`), 2026-04-08, "Initial commit: dev container boilerplate" |
| delta-v releases | none. There are no tags, so the commit above is the only fixed reference |
| server-tools | `main`, plus multi-image registry deploys (PR #16) |

delta-v had exactly one commit when this was written, so every file quoted
below is that commit. If the boilerplate has moved on, re-check the compose
file and the two Dockerfiles before copying anything here.

## What delta-v gives you, and what it does not

delta-v is four containers started with `make stack`: an nginx `proxy` on port
3000, a React/Vite `frontend`, a FastAPI `backend` with JWT auth and Alembic
migrations, and a `db` running PostgreSQL 17.

It is a **development** environment, and it is honest about that. Before any
of it reaches a VPS, four things in it are dev-only:

1. **The frontend is a Vite dev server.** `frontend/Dockerfile` ends in
   `CMD ["npm", "run", "dev"]`, which is `vite --host 0.0.0.0 --port 3000`.
   Production wants `vite build` output served as static files.
2. **The backend runs with `--reload`.** `backend/Dockerfile` ends in
   `uvicorn main:app ... --reload`, which watches the filesystem and restarts.
3. **The database is published to the host.** `docker-compose.yml` maps
   `5432:5432`, so Postgres is reachable from outside the box.
4. **The secrets are placeholders.** `.env.example` ships
   `POSTGRES_PASSWORD=password`, and `backend/auth.py:45` reads
   `SECRET_KEY = os.environ.get("JWT_SECRET", "dev-secret-change-me")`. That
   default signs every JWT if `JWT_SECRET` is unset.

There is also a smaller trap worth knowing about. The `db` healthcheck in
`docker-compose.yml` is hardcoded:

```yaml
test: ["CMD-SHELL", "pg_isready -U user -d deltav_db"]
```

It ignores `POSTGRES_USER` and `POSTGRES_DB`. Change those in `.env` and the
healthcheck fails forever, so `backend` never starts because it waits on
`condition: service_healthy`. The production compose below fixes it.

None of this is a criticism of the boilerplate. It is a dev container, and it
says so. It just means "deploy delta-v" always starts with "build production
images from it".

## The shape we are aiming for

```
                internet
                   |
             Caddy / nginx (your reverse proxy, TLS)
                   |
        +----------+----------+
        |                     |
    app.example.com      ops.example.com
        |                     |
   myapp-web-1            server-tools agent
   (nginx + static React)  (checks, backups, deploys, dashboard)
        |  /api/ ->
   myapp-api-1  (FastAPI + Alembic)
        |
   myapp-db-1   (PostgreSQL 17)
```

Two images ship as one release: `myapp-api` and `myapp-web`. That is why this
example needs multi-image registry deploys.

The `proxy` and `frontend` services collapse into one `web` image: an nginx
that serves the built React files and proxies `/api/` to the backend. That is
one fewer moving part than delta-v's dev shape, and it is what nginx is for.

## 1. Production Dockerfiles

Keep delta-v's dev Dockerfiles for `make stack`. Add production ones beside
them.

`backend/Dockerfile.prod`:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
RUN pip install --upgrade pip
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
# Same startup as dev, minus --reload. Migrations still run on start.
CMD ["sh", "-c", "alembic upgrade head && uvicorn main:app --host 0.0.0.0 --port 8000"]
```

Note the `COPY . .`. The dev image has no application code in it at all,
because `docker-compose.yml` bind-mounts `./backend:/app` over it. A registry
deploy has no bind mount, so the code has to be in the image.

`frontend/Dockerfile.prod`, a two-stage build that ends as the web tier:

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci || npm install
COPY . .
RUN npm run build          # tsc -b && vite build, output in /app/dist

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.prod.conf /etc/nginx/conf.d/default.conf
```

`frontend/nginx.prod.conf`, adapted from delta-v's `proxy/nginx.conf` with the
dev-server proxying and the WebSocket hot-reload headers removed:

```nginx
server {
    listen 8080;

    # Static React build. try_files sends unknown paths to index.html so
    # client-side routes survive a page refresh.
    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }

    # The trailing slash strips the /api prefix, exactly as delta-v does:
    # /api/health reaches the backend as /health.
    location /api/ {
        proxy_pass http://api:8000/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

## 2. The production compose file

This lives on the box at `/apps/myapp/docker-compose.yml`. It never builds.
Both images come from `.env`, which is the file server-tools rewrites.

```yaml
services:
  db:
    image: postgres:17-alpine
    env_file: [.env]
    restart: unless-stopped
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      # delta-v hardcodes the user and database here. Read them from the
      # environment instead, or changing POSTGRES_USER breaks the check and
      # the api service waits on it forever.
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 5
    # No ports. The database is reachable on the compose network and nowhere else.

  api:
    image: ${API_IMAGE}
    env_file: [.env]
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy

  web:
    image: ${WEB_IMAGE}
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"   # bound to loopback; your reverse proxy fronts it
    depends_on:
      - api

volumes:
  postgres_data:
```

`/apps/myapp/.env`:

```bash
POSTGRES_USER=appuser
POSTGRES_PASSWORD=<generated>
POSTGRES_DB=appdb
DATABASE_URL=postgresql://appuser:<generated>@db:5432/appdb
JWT_SECRET=<generated, not "dev-secret-change-me">
APP_METRICS_TOKEN=<generated>

# Set these to the currently deployed tags before the first deploy, so the
# first rollback has somewhere to go. server-tools rewrites these two lines
# and leaves everything else in this file alone.
API_IMAGE=ghcr.io/owner/myapp-api:v0.1.0
WEB_IMAGE=ghcr.io/owner/myapp-web:v0.1.0
```

With compose project `myapp`, the containers are `myapp-db-1`, `myapp-api-1`
and `myapp-web-1`, and the volume is `myapp_postgres_data`. Those names are
what the server-tools config refers to below.

## 3. Build and push both images

delta-v has no CI, so this is the piece you add. Both images must carry the
**same tag**, because one tag is what `server-tools deploy` takes.

`.github/workflows/release.yml` in the application repo:

```yaml
name: release
on:
  push:
    tags: ["v*"]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write }
    strategy:
      matrix:
        include:
          - name: myapp-api
            context: ./backend
            dockerfile: ./backend/Dockerfile.prod
          - name: myapp-web
            context: ./frontend
            dockerfile: ./frontend/Dockerfile.prod
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: ${{ matrix.context }}
          file: ${{ matrix.dockerfile }}
          push: true
          tags: ghcr.io/${{ github.repository_owner }}/${{ matrix.name }}:${{ github.ref_name }}
```

Pushing `v1.2.3` produces `myapp-api:v1.2.3` and `myapp-web:v1.2.3`.

The box must be logged in to the registry with `docker login ghcr.io`.
server-tools never handles registry credentials itself. If the agent runs in a
container, mount the credentials in as well:

```yaml
    volumes:
      - ~/.docker/config.json:/root/.docker/config.json:ro
```

Without it, every pull of a private image fails and the deploy reports that
nothing was changed.

## 4. The server-tools config

Everything below is ordinary server-tools configuration. See
[docs/CONFIG.md](https://github.com/bmorrisey/server-tools/blob/main/docs/CONFIG.md)
for every field.

```json
{
  "checks": [
    { "name": "myapp-http", "type": "http", "url": "https://app.example.com/api/health",
      "expectJson": { "status": "ok" }, "maxLatency": "2s" },
    { "name": "myapp-web", "type": "container", "container": "myapp-web-1" },
    { "name": "myapp-api", "type": "container", "container": "myapp-api-1" },
    { "name": "myapp-db", "type": "postgres", "container": "myapp-db-1",
      "user": "appuser", "database": "appdb", "interval": "2m" },
    { "name": "myapp-tls", "type": "tls-cert", "host": "app.example.com",
      "warnDays": 21, "failDays": 7, "interval": "6h" },
    { "name": "myapp-db-backup-fresh", "type": "backup-freshness", "target": "myapp-db",
      "warnAfter": "26h", "failAfter": "50h", "interval": "30m" }
  ],

  "backups": [
    { "name": "myapp-db", "type": "postgres", "app": "myapp",
      "container": "myapp-db-1", "user": "appuser", "database": "appdb",
      "schedule": "03:30", "passphrase": "${BACKUP_PASSPHRASE}",
      "retention": { "daily": 7, "weekly": 4, "monthly": 6 } }
  ],

  "deploys": [
    { "name": "myapp", "dir": "/apps/myapp", "project": "myapp",
      "source": "registry",
      "images": [
        { "image": "ghcr.io/owner/myapp-api", "envVar": "API_IMAGE", "services": ["api"] },
        { "image": "ghcr.io/owner/myapp-web", "envVar": "WEB_IMAGE", "services": ["web"] }
      ],
      "healthUrl": "https://app.example.com/api/health",
      "healthAttempts": 20, "healthDelay": "6s" }
  ],

  "appMetrics": [
    { "name": "myapp", "label": "My application",
      "source": { "url": "http://127.0.0.1:8080/api/internal/metrics",
                  "token": "${APP_METRICS_TOKEN}" },
      "schedule": "1h", "timeout": "10s", "retentionDays": 3650 }
  ]
}
```

Three notes on that.

**The `/api/health` check works because delta-v already serves it.**
`backend/main.py` defines `GET /health` returning `{"status": "ok"}`, and
nginx strips the `/api` prefix. Nothing was added to make this check pass.

**`db` is not in the deploy.** Only `api` and `web` carry a release tag.
Postgres is pinned to `postgres:17-alpine` in the compose file and is upgraded
deliberately, not on every deploy.

**There is no media backup here.** delta-v stores nothing on disk but the
database. If your application grows an uploads directory, add a `files`
backup target for it; if uploads go to object storage instead, declare an
`external` target so the dashboard reports the recovery you actually have.

## 5. The application metrics endpoint

Optional, and the only change to delta-v's application code. server-tools
samples one JSON document on a schedule and charts it for years. The contract
is in
[docs/METRICS.md](https://github.com/bmorrisey/server-tools/blob/main/docs/METRICS.md).

Add to `backend/main.py`:

```python
import os
from datetime import datetime, timezone

from fastapi import Depends, HTTPException, Request
from sqlalchemy import func, select

from database import get_db
from models import User

METRICS_TOKEN = os.environ["APP_METRICS_TOKEN"]


def _authorized(request: Request):
    # server-tools sends the token as "Authorization: Bearer <token>".
    if request.headers.get("authorization") != f"Bearer {METRICS_TOKEN}":
        raise HTTPException(status_code=401, detail="unauthorized")


@app.get("/internal/metrics", dependencies=[Depends(_authorized)])
def internal_metrics(db=Depends(get_db)):
    return {
        "schema": 1,
        "capturedAt": datetime.now(timezone.utc).isoformat(),
        "metrics": {
            "users_total": {
                "value": db.scalar(select(func.count()).select_from(User)),
                "label": "Users",
                "kind": "count",
                "cumulative": True,
            },
        },
    }
```

`schema` must be `1`. The agent refuses a version it does not know rather than
half-reading it. `kind` is one of `count`, `bytes`, `number`, `percent`,
`duration`, `breakdown`.

This is a slow channel by design. Hourly is the default and daily is a better
choice for most numbers. It is for the long view, not for per-second data.

## 6. Deploy

```bash
server-tools deploy myapp v1.2.3 --dry-run
server-tools deploy myapp v1.2.3
```

What happens, in order:

1. Pulls `myapp-api:v1.2.3` **and** `myapp-web:v1.2.3`. If either tag was
   never pushed, nothing on the box changes at all and the deploy says so.
2. Writes both `API_IMAGE` and `WEB_IMAGE` into `/apps/myapp/.env` in a single
   edit, leaving `POSTGRES_PASSWORD`, `JWT_SECRET` and every other line exactly
   as they were, with the file's mode and owner preserved.
3. Runs `docker compose -p myapp up -d --no-build` once. Nothing compiles on
   the box.
4. Confirms `myapp-api-1` is running the API image ID that was just pulled,
   and `myapp-web-1` the web one.
5. Polls `https://app.example.com/api/health` until it answers or gives up.
6. Checks the containers **again**, because `up` returns the moment containers
   start and cannot see one that dies five seconds later.

On any failure after step 1, `.env` goes back to the exact bytes it had
before, both references at once, and the stack comes back up on the previous
tags.

Step 4 is the one that earns its keep in a two-image app. If the web image
moved and the api image did not, `/api/health` still answers perfectly,
because the api answering it is the half that did not change. The image ID
check catches that; a health check alone never would.

## Gotchas

**A rollback does not undo a migration.** `alembic upgrade head` runs when the
api container starts. If a release migrates the schema and then fails its
health check, server-tools puts the old image back, but the database is still
on the new schema. Write migrations that the previous release can live with,
or accept that some rollbacks need `alembic downgrade -1` by hand. This is
true of any deploy tool; it is worth saying out loud because delta-v runs
migrations automatically and it is easy to forget they happened.

**Set `API_IMAGE` and `WEB_IMAGE` before the first deploy.** The first
registry deploy of an app has nothing to roll back to, and server-tools says
so rather than guessing a tag. Put the currently deployed tags in `.env` first
and you have the safety net from the start.

**Both images need the same tag.** The deploy takes one tag and applies it to
every image in the target. The CI workflow above tags both from
`github.ref_name`, so they cannot drift.

**Do not point the deploy at `db`.** Listing it under `services` for either
image would require Postgres to be running your application image, and every
deploy would fail verification and roll back.

**Keep the dev stack.** Nothing here replaces `make stack`. delta-v's compose
file, bind mounts and hot reload stay exactly as they are for local work. The
production compose file lives on the server, not in the boilerplate.

## Further reading

- [docs/CONFIG.md](https://github.com/bmorrisey/server-tools/blob/main/docs/CONFIG.md) - every config field
- [docs/DEPLOY.md](https://github.com/bmorrisey/server-tools/blob/main/docs/DEPLOY.md) - step-by-step VPS setup and reverse proxy wiring
- [docs/METRICS.md](https://github.com/bmorrisey/server-tools/blob/main/docs/METRICS.md) - the application metrics contract
- [docs/RUNBOOK.md](https://github.com/bmorrisey/server-tools/blob/main/docs/RUNBOOK.md) - restore procedures and drills
- [delta-v README](https://github.com/rollinsio/delta-v-dev-container-boilerplate/blob/8cc51e39d545bc278939c9203c9f0ac6b170ec6c/README.md) at the commit this page describes
