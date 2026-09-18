# Installation

Contextator ships as **one Docker image** containing PostgreSQL 16 with pgvector and the Node.js
application. There is no separate database to install and no migration step: the schema is created and
kept up to date on every start.

- [Requirements](#requirements)
- [Docker Compose (recommended)](#docker-compose-recommended)
- [The first account](#the-first-account)
- [Plain Docker](#plain-docker)
- [Behind a reverse proxy](#behind-a-reverse-proxy)
- [From source, without Docker](#from-source-without-docker)
- [Upgrading](#upgrading)
- [Uninstalling](#uninstalling)

---

## Requirements

| | |
|---|---|
| Docker | Any recent version with Compose v2 (`docker compose`, not `docker-compose`) |
| Disk | ~1 GB for the image, ~470 MB for the default embedding model (~120 MB with `EMBEDDING_DTYPE=q8`), plus your documents and their vectors |
| RAM | 2 GB is comfortable; embedding is CPU-bound, not memory-hungry |
| CPU | Any x86-64 or ARM64 CPU. No GPU is needed or used |
| Network | Only for the one-time model download and for remote sources (git, Notion). Air-gapped installs are possible — see [Embedding Models](Embedding-Models) |

Runs on Linux, macOS and Docker Desktop for Windows (WSL 2 backend).

---

## Docker Compose (recommended)

```bash
git clone https://github.com/Contextator/Contextator.git contextator && cd contextator
cp .env.example .env
```

Edit `.env` — at minimum, point it at your documentation:

```bash
DOCS_HOST_PATH=/path/to/your/docs     # mounted read-only at /docs in the container
PORT=3444                             # host port
SETUP_CODE=                           # optional: pick the first-run code yourself
```

Then:

```bash
docker compose up -d
docker compose logs -f                # wait for "embedding model ready"
```

Open **http://localhost:3444/** and create the first account — see below.

### What the compose file does

- Builds and runs one container named `contextator`, publishing `${PORT}:3444`.
- Creates three volumes that survive `docker compose down`, rebuilds and container removal:
  `contextator-pgdata` (the database), `contextator-models` (downloaded models) and
  `contextator-data` (uploaded files, git checkouts, Notion pulls).
- Mounts `DOCS_HOST_PATH` read-only at `/docs`.
- Restarts the container unless you stopped it (`restart: unless-stopped`).

Inside the container, PostgreSQL listens only on `127.0.0.1` and is not published — see
[Backup and Data](Backup-and-Data) for how to reach it when you need to.

---

## Plain Docker

Without Compose, mount the same four paths yourself:

```bash
docker build -t contextator .
docker run -d --name contextator -p 3444:3444 \
  -v contextator-pgdata:/var/lib/postgresql/data \
  -v contextator-models:/app/.cache/models \
  -v contextator-data:/data \
  -v /path/to/your/docs:/docs:ro \
  -e POSTGRES_PASSWORD=change-me \
  contextator
```

Add any other settings with `-e` — see [Configuration](Configuration).

---

## The first account

The dashboard requires an account, and a fresh installation has none. Until the first one exists, every
start prints a one-time **setup code** on stdout:

```
┌─ Contextator first-run setup ───────────────────────────────────────────┐
│ No user accounts exist yet; the dashboard is waiting for its first one. │
│                                                                         │
│   Open   http://localhost:3444/setup                                    │
│   Code   KRTW-9MHD-2PQF                                                 │
│                                                                         │
│ A new code is printed on every start until that first account exists.   │
└─────────────────────────────────────────────────────────────────────────┘
```

`docker compose logs -f` shows it. Open `/setup` — `/` redirects there by itself — and give the code, a
username and a password of at least 12 characters. That account is `root`, and creating it closes setup
for good; there is nothing left to rotate.

Set `SETUP_CODE` in `.env` to choose the code instead, the same way you would choose
`POSTGRES_PASSWORD`. A code you chose is not echoed into the log. If a generated one is lost, restart
the server and read the new one.

Everything after that — more accounts, roles, per-project members — is on
[Accounts and Permissions](Accounts-and-Permissions).

> **Serving the dashboard over plain HTTP** on a LAN address? Set `AUTH_COOKIE_SECURE=0`, or browsers
> drop the session cookie and sign-in loops back to `/login`.

---

## Behind a reverse proxy

A project's MCP endpoint is **open** unless you require a token on it ([Security](Security)). If the
server is reachable by anyone you do not trust, close the projects that should not be public and
terminate authentication in front of the rest.

Three things to get right:

1. **Do not buffer responses.** The legacy SSE transport is a long-lived stream.
2. **Tell the dashboard its public URL** so the snippets it prints are correct.
3. **Pin the cookie flag.** The proxy terminates TLS, so the application only learns the scheme from
   `X-Forwarded-Proto`. Say it outright instead:

```bash
PUBLIC_BASE_URL=https://docs.example.com
AUTH_COOKIE_SECURE=1
```

An nginx location that works:

```nginx
location / {
    proxy_pass http://127.0.0.1:3444;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_read_timeout 1h;
}
```

If browsers on another origin must reach `/mcp/*`, list that origin in `ALLOWED_ORIGINS`. Command-line
clients send no `Origin` header and are always allowed.

---

## From source, without Docker

Useful for development or when you already run PostgreSQL.

```bash
docker compose -f docker-compose.dev.yml up -d   # PostgreSQL 16 + pgvector on localhost:5432
cp .env.example .env
```

In `.env`:

```bash
DATABASE_URL=postgres://contextator:contextator@localhost:5432/contextator
ALLOWED_DOC_ROOTS=/home/me/docs          # or C:/Users/me/docs on Windows
DATA_DIR=.data                           # git checkouts, uploads and Notion pulls
SECRET_KEY=                              # only needed for private repositories / Notion
```

Then:

```bash
npm install
npm run dev        # tsx watch → http://localhost:3444
npm test           # unit tests
npm run typecheck
```

Requires Node.js 20 or newer (the container ships 22) and a PostgreSQL 16 with the `vector` extension.

---

## Upgrading

```bash
git pull
docker compose up -d --build
```

The schema is brought up to date automatically at startup. Your data is in volumes and is untouched by
a rebuild. The only upgrade that needs a decision from you is a change of embedding dimensions — see
[Embedding Models](Embedding-Models).

---

## Uninstalling

```bash
docker compose down            # stops and removes the container — DATA IS KEPT
docker compose down -v         # also deletes the volumes — DATA IS GONE
```

Your original documentation is never modified: `/docs` is mounted read-only, and local directory
sources are scanned in place rather than copied.
