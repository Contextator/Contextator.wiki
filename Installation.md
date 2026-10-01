# Installation

Contextator ships as **one Docker image** containing PostgreSQL 16 with pgvector and the Node.js
application. There is no separate database to install and no migration step: the schema is created and
kept up to date on every start.

If you already run a PostgreSQL — a managed service, an HA pair, a server your backups and monitoring
already cover — one line of `.env` points the same container at it instead, and a `-slim` tag carries
the application without a database at all. See
[Bringing your own PostgreSQL](#bringing-your-own-postgresql).

- [Requirements](#requirements)
- [Docker Compose with the published image (recommended)](#docker-compose-with-the-published-image-recommended)
- [Bringing your own PostgreSQL](#bringing-your-own-postgresql)
- [Plain `docker run`](#plain-docker-run)
- [Build the image yourself](#build-the-image-yourself)
- [The first account](#the-first-account)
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
| CPU | Any x86-64 or ARM64 CPU. No GPU is needed or used. The published image is built for `linux/amd64` and `linux/arm64`, so it runs on Apple Silicon without emulation |
| Network | Only for the one-time model download and for remote sources (git, Notion). Air-gapped installs are possible — see [Embedding Models](Embedding-Models) |

Runs on Linux, macOS and Docker Desktop for Windows (WSL 2 backend).

---

## Docker Compose with the published image (recommended)

No clone needed — just the compose file and the annotated environment template:

```bash
mkdir contextator && cd contextator
curl -fsSLO https://raw.githubusercontent.com/Contextator/Contextator/main/docker-compose.yml
curl -fsSLO https://raw.githubusercontent.com/Contextator/Contextator/main/.env.example
cp .env.example .env
```

Edit `.env` — at minimum, point it at your documentation:

```bash
DOCS_HOST_PATH=/path/to/your/docs     # mounted read-only at /docs in the container
PORT=3444                             # host port
CONTEXTATOR_BIND=127.0.0.1            # which host interface that port is published on
SETUP_CODE=                           # optional: pick the first-run code yourself
```

**The port is published on `127.0.0.1` only.** The dashboard and every MCP endpoint answer on the
machine the container runs on and nowhere else, so an installation on a laptop or an office server
does not appear on the network it happens to be plugged into. To publish it on the network
deliberately, set `CONTEXTATOR_BIND=0.0.0.0` and put a TLS-terminating reverse proxy or a VPN in
front of it — see [Behind a reverse proxy](#behind-a-reverse-proxy) and [Security](Security).

Then:

```bash
docker compose up -d
docker compose logs -f                # wait for "embedding model ready"
```

Open **http://localhost:3444/** and create the first account — see [The first account](#the-first-account).

### What the compose file does

- Pulls and runs one container named `contextator`, publishing `${CONTEXTATOR_BIND}:${PORT}:3444` —
  `127.0.0.1:3444:3444` unless you change either. The published image is `contextator/contextator`.
- Creates three volumes that survive `docker compose down`, upgrades and container removal:
  `contextator-pgdata` (the database), `contextator-models` (downloaded models) and
  `contextator-data` (uploaded files, git checkouts, Notion pulls).
- Mounts `DOCS_HOST_PATH` read-only at `/docs`.
- Restarts the container unless you stopped it (`restart: unless-stopped`).

`HOST` inside the container stays `0.0.0.0` and should be left there: that is the interface the
application listens on *inside* the container, and Docker cannot forward a published port to a
process that listens only on the container's own loopback. Which host interface the port appears on
is `CONTEXTATOR_BIND`, and nothing else.

Inside the container, PostgreSQL listens only on `127.0.0.1` and is not published — see
[Backup and Data](Backup-and-Data) for how to reach it when you need to.

---

## Bringing your own PostgreSQL

**The single container above is the default, and most installations should stay on it.** There is
nothing to provision, nothing to connect, and one thing to back up. This section is for the
installations that already have a database.

### The same image, against your server

Put a `DATABASE_URL` in `.env` and run the same compose file:

```bash
DATABASE_URL=postgres://user:password@db.example.com:5432/contextator
docker compose up -d
```

The container then starts **no PostgreSQL of its own**. It connects to the server you named, creates
and migrates its schema there at startup, and the `contextator-pgdata` volume is created and stays
empty. Nothing else changes: same image, same command, same volumes for models and materialised
sources, same everything above.

The startup log says which of the two it chose, with the password cut out of the connection string:

```
[contextator] database: external — postgres://db.example.com:5432/contextator
[contextator] the PostgreSQL embedded in this image is not started; backing that database up is yours
```

### The `-slim` image, which carries no database

Every published tag from `0.2.0` on has a `-slim` twin — `latest-slim`, `0.2-slim`, `0.2.0-slim` — containing the
application and no PostgreSQL. On a `-slim` image `DATABASE_URL` is
required rather than optional: started without one the container **exits immediately** and says what
it wanted, rather than waiting for a database that was never built into it.

```bash
curl -fsSLO https://raw.githubusercontent.com/Contextator/Contextator/main/docker-compose.slim.yml
curl -fsSL -o .env https://raw.githubusercontent.com/Contextator/Contextator/main/.env.example
# set DATABASE_URL (and SETUP_CODE, DOCS_HOST_PATH) in .env
docker compose -f docker-compose.slim.yml up -d
```

`docker-compose.slim.yml` is a complete file rather than an overlay on `docker-compose.yml`, because
the difference between the two topologies is a mount that has to be *absent* and Compose can only ever
add mounts, never remove them.

### What the server has to be

| | |
|---|---|
| Version | **PostgreSQL 16 or newer** |
| Extension | **pgvector**, installed or installable by the role in the URL — the first start runs `CREATE EXTENSION IF NOT EXISTS vector`. On a managed service that usually means a role such as `rds_superuser` or `cloudsqlsuperuser`, or enabling the extension on the instance beforehand |
| Database | One of its own. It may be empty — the schema is created and migrated at every start |

### Backups become yours

`docker exec contextator pg_dump …` ([Backup and Data](Backup-and-Data)) dumps the **embedded**
database and reaches nothing else, so on this topology everything the database holds — projects,
documents, embeddings, accounts, sessions, MCP tokens, the audit and query logs — is covered by
whatever covers your server, and by nothing this image ships. The `contextator-data` volume still
needs backing up on both topologies: an uploaded source's content is not in the database at all.

### Checking which database an instance is on

Signed in, `GET /api/health` carries `database.mode` — `embedded` or `external` — and for an
administrator `database.target`, the host, port and database name (never the password).

> **Upgrading from an older `.env`?** `.env.example` used to ship a live
> `DATABASE_URL=postgres://contextator:contextator@localhost:5432/contextator` for running from source.
> The container now reads that line where it used to clear it, and it would tell your container not to
> start its own PostgreSQL and to connect to its own loopback, where nothing is listening. **Clear
> `DATABASE_URL` in `.env` before upgrading**, unless you are deliberately naming an external database.
> The container warns about exactly this address in its startup log.

### Running on Kubernetes

For a Kubernetes cluster instead of a single Docker host, `charts/contextator/` in the repository is a
Helm chart for the same `-slim` + external-database topology above:

```sh
helm install ctx ./charts/contextator \
  --set database.url="postgres://user:password@db.example.com:5432/contextator" \
  --set-string image.tag="0.2.0-slim"
```

It deploys exactly one Pod (no `replicaCount` — MCP sessions and the indexer both live in that one
process, so a second replica would not share either) and, like the `-slim` image, refuses to install
without `DATABASE_URL` or an equivalent Secret. `image.tag` has no default either, because a tag without the `-slim` suffix is the embedded-PostgreSQL
image, the wrong topology for this chart. `contextator/contextator` publishes `0.2.0-slim`, `0.2-slim`
and `latest-slim`; to run a build of your own, build the `slim` target, push it to your own registry
and point `image.repository` and `image.tag` at it.
`SECRET_KEY` is never plaintext in the chart's values: either point it at a Secret you
manage, or let the chart generate and keep one stable across upgrades. See `charts/contextator/README.md`
in the repository for the full install guide — persistence, probes, security context, and measured
resource sizing — and ADR-0078 for the reasoning.

---

## Plain `docker run`

Without Compose, mount the same four paths yourself:

```bash
docker run -d --name contextator -p 127.0.0.1:3444:3444 \
  -e SETUP_CODE=whatever-you-like \
  -v contextator-pgdata:/var/lib/postgresql/data \
  -v contextator-models:/app/.cache/models \
  -v contextator-data:/data \
  -v /path/to/your/docs:/docs:ro \
  contextator/contextator
```

`-p 127.0.0.1:3444:3444` is the plain-`docker run` spelling of the same default: drop the
`127.0.0.1:` to publish the port on every interface, deliberately and with something in front of it.

For the `-slim` image there is no cluster volume and `DATABASE_URL` is required:

```bash
docker run -d --name contextator -p 127.0.0.1:3444:3444 \
  -e SETUP_CODE=whatever-you-like \
  -e DATABASE_URL=postgres://user:password@db.example.com:5432/contextator \
  -v contextator-models:/app/.cache/models \
  -v contextator-data:/data \
  -v /path/to/your/docs:/docs:ro \
  contextator/contextator:latest-slim
```

Add any other settings with `-e` — see [Configuration](Configuration).

---

## Build the image yourself

The compose file above pulls `contextator/contextator`. To build it from source instead — to try a
change to the `Dockerfile`, or on an architecture the published image does not cover — clone the
repository and layer the build override on top:

```bash
git clone https://github.com/Contextator/Contextator.git contextator && cd contextator
cp .env.example .env
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

`docker-compose.build.yml` builds the image from the checked-out source and tags it
`contextator/contextator:source` — deliberately not `latest`. Compose's default `pull_policy` is
`missing`, so a shared tag would make the two workflows clobber each other silently: build once, and a
later plain `docker compose up -d` would keep running your old local build under the published name
instead of pulling the real one. Everything else — volumes, environment, ports — is exactly what
`docker-compose.yml` defines.

The `Dockerfile` has two targets: `full` (the default, with the embedded PostgreSQL) and `slim`
(the application alone). `docker build .` with no `--target` builds `full`; build the other with
`docker build --target slim -t contextator/contextator:source-slim .`.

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

Publishing this server beyond the machine it runs on — `CONTEXTATOR_BIND=0.0.0.0` — is the moment to
put a proxy in front of it. A new project's MCP endpoint requires a token, but a project you have
deliberately made **open** is readable by anyone who can reach its URL ([Security](Security)), so
close the projects that should not be public and terminate authentication in front of the rest.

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

Requires Node.js 22 or newer — the floor in `package.json`'s `engines`, and the version the container ships — and a PostgreSQL 16 with the `vector` extension.

---

## Upgrading

```bash
docker compose pull
docker compose up -d
```

Building from source instead: `git pull`, then
`docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build`.

The schema is brought up to date automatically at startup. Your data is in volumes and is untouched by
an upgrade. The only upgrade that needs a decision from you is a change of embedding dimensions — see
[Embedding Models](Embedding-Models).

**Tags.** `latest` always points at the newest stable release; `0.2` tracks the latest patch inside the
`0.2.x` line; `0.2.0` is one exact, immutable release. Pin a versioned tag for anything you upgrade
deliberately by setting `CONTEXTATOR_TAG` in `.env` (e.g. `CONTEXTATOR_TAG=0.2.0`) — this is read at
every start, not only the first.

---

## Uninstalling

```bash
docker compose down            # stops and removes the container — DATA IS KEPT
docker compose down -v         # also deletes the volumes — DATA IS GONE
```

Your original documentation is never modified: `/docs` is mounted read-only, and local directory
sources are scanned in place rather than copied.
