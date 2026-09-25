# Configuration

Everything is an environment variable. With Compose, put them in `.env` next to `docker-compose.yml`;
the shipped [`.env.example`](https://github.com/Contextator/Contextator/blob/main/.env.example) is the
annotated full list.

Configuration is validated at startup. If something is wrong, the server prints every problem and
exits rather than starting in a half-working state.

---

## Server

| Variable | Default | What it does |
|----------|---------|--------------|
| `PORT` | `3444` | The port the application listens on |
| `HOST` | `0.0.0.0` | Bind address **inside** the container. Leave it: Docker cannot forward a published port to a process listening only on the container's own loopback. Which host interface the port appears on is `CONTEXTATOR_BIND` below |
| `CONTEXTATOR_BIND` | `127.0.0.1` | Which host interface `docker compose` publishes the port on (docker-compose only; the application never reads it). The default answers on the machine the container runs on and nowhere else. `0.0.0.0` publishes it on every interface — do that with a TLS-terminating reverse proxy or a VPN in front, and set `TRUST_PROXY` and `PUBLIC_BASE_URL` to match |
| `LOG_LEVEL` | `info` | `fatal`…`trace`. Per-request logging turns on at `debug` |
| `PUBLIC_BASE_URL` | – | e.g. `https://docs.example.com`. Used for the URLs shown in the dashboard when behind a proxy |
| `ALLOWED_ORIGINS` | – | Comma-separated browser origins allowed to call `/mcp/*`. Non-browser clients are always allowed |
| `SESSION_IDLE_TTL_MS` | `1800000` | Idle Streamable HTTP **transport** sessions are closed after 30 minutes. Dashboard sign-ins are separate — that is `AUTH_SESSION_IDLE_MS` |
| `MCP_STRUCTURED_OUTPUT` | `0` | `1` makes the MCP tools publish an `outputSchema` and return `structuredContent` beside the unchanged text answer. Off by default because Claude Code reads the structured content instead of the text when both are there — see [MCP Tools](MCP-Tools#structured-output). The `contextator://` resources do not depend on it |

## Accounts and sessions

People sign in to the dashboard with their own account; these settings shape how that works. See
[Accounts and Permissions](Accounts-and-Permissions).

| Variable | Default | What it does |
|----------|---------|--------------|
| `SETUP_CODE` | – | The one-time code `/setup` asks for before the first account exists. Set it and you never have to read it out of the log; leave it empty and the server generates one and prints it at every start until that account is created. Ignored from then on. Case, dashes and punctuation are ignored when it is checked, so give it enough letters and digits rather than relying on punctuation |
| `ADMIN_TOKEN` | – | **Machine access** to `/api/*` via `Authorization: Bearer …`, acting with root permissions — for scripts and CI. Browsers sign in with an account instead; treat this like a root password and never paste it into one. **Does not protect `/mcp/*`** |
| `AUTH_SESSION_IDLE_MS` | `43200000` (12 h) | A dashboard session unused for this long has to sign in again. Refreshed while the dashboard is in use |
| `AUTH_SESSION_TTL_DAYS` | `30` | Hard ceiling on a session's life, however actively it is used. Must not be shorter than `AUTH_SESSION_IDLE_MS` |
| `AUTH_COOKIE_SECURE` | `auto` | `auto` sets the `Secure` flag when the request arrives over HTTPS. Force it with `1` behind a terminating proxy; use `0` for a plain-HTTP LAN install, or the browser drops the cookie and sign-in loops back to `/login` |
| `AUTH_LOGIN_MAX_ATTEMPTS` | `10` | Failed sign-ins per account and per IP address before a lockout or a `429` |
| `AUTH_LOGIN_WINDOW_MIN` | `15` | The IP window in minutes, and the first step of the account lockout — which doubles from there, capped at an hour |
| `PASSWORD_MIN_LENGTH` | `12` | Applies to every password, temporary ones included. No composition rules are imposed |

## Database

| Variable | Default | What it does |
|----------|---------|--------------|
| `POSTGRES_PASSWORD` | `contextator` | Password of the embedded PostgreSQL. Applied when the cluster is first created; changing it later needs `ALTER USER` — see [Backup and Data](Backup-and-Data). Unread once `DATABASE_URL` is set, where the credentials are in that URL |
| `DATABASE_URL` | – (the embedded PostgreSQL) | **Where the database is.** Empty — the shipped default — means the PostgreSQL embedded in the image, which the entrypoint starts and points the application at. Set it and the container starts no PostgreSQL at all and connects to the server you named; required on the `-slim` tags, which carry none. See [Bringing your own PostgreSQL](Installation#bringing-your-own-postgresql), including that its backups become yours. The same line is what `npm run dev` reads when you run from source |
| `RESET_VECTORS` | `0` | One-time destructive reset when changing embedding dimensions — see [Embedding Models](Embedding-Models) |

## Storage (Compose only)

| Variable | Default | What it does |
|----------|---------|--------------|
| `CONTEXTATOR_PGDATA_VOLUME` | `contextator-pgdata` | Volume name for the database |
| `CONTEXTATOR_MODELS_VOLUME` | `contextator-models` | Volume name for downloaded models |
| `CONTEXTATOR_DATA_VOLUME` | `contextator-data` | Volume name for materialised sources |
| `CONTEXTATOR_PGDATA_PATH` | – | Absolute host directory used **instead of** the volume above |
| `CONTEXTATOR_MODELS_PATH` | – | Same, for models |
| `CONTEXTATOR_DATA_PATH` | – | Same, for materialised sources |
| `DOCS_HOST_PATH` | `./docs` | Host folder mounted read-only at `/docs` |

Examples:

```bash
CONTEXTATOR_PGDATA_PATH=/srv/contextator/pgdata     # Linux: keep the database on a chosen disk
CONTEXTATOR_MODELS_PATH=D:/contextator/models       # Windows host directory (forward slashes)
CONTEXTATOR_PGDATA_VOLUME=contextator-pgdata-v2     # or simply another named volume
```

## Documents

| Variable | Default | What it does |
|----------|---------|--------------|
| `ALLOWED_DOC_ROOTS` | `/docs` | Comma-separated. A local directory source **must** live inside one of these. This is a real security boundary — see [Security](Security) |
| `IGNORE_GLOBS` | – | Comma-separated globs skipped while indexing, e.g. `**/CHANGELOG.md,drafts/**`. Applies to every source |
| `CONFLUENCE_ALLOWED_HOSTS` | – | Comma-separated host names (or IP literals) a Confluence source may reach **on a private address** (`10/8`, `172.16/12`, `192.168/16`, `fc00::/7`), e.g. `wiki.corp.example`. Needed for a Data Center on the internal network; loopback, link-local (`169.254.169.254`), unspecified and multicast stay refused whatever is listed. Checked on the connected address and on every redirect (ADR-0088) — see [Confluence](Confluence#a-data-center-on-the-internal-network) |
| `DATA_DIR` | `.data` (`/data` in the container) | Writable directory holding git checkouts, uploads and Notion pulls |
| `SECRET_KEY` | – | At least 32 characters (`openssl rand -hex 32`). Encrypts git, Notion and Confluence tokens at rest. Needed only once such a source exists; changing it invalidates stored tokens |

## Uploads

| Variable | Default | What it does |
|----------|---------|--------------|
| `UPLOAD_MAX_FILE_BYTES` | `52428800` (50 MB) | Per uploaded file |
| `UPLOAD_MAX_FILES_PER_REQUEST` | `500` | The dashboard splits large folders across requests by itself |
| `UPLOAD_MAX_ARCHIVE_BYTES` | `268435456` (256 MB) | Per uploaded archive |
| `ARCHIVE_MAX_ENTRIES` | `20000` | Guard applied while extracting |
| `ARCHIVE_MAX_TOTAL_BYTES` | `1073741824` (1 GB) | Guard applied while extracting |

## Web sources

What a [documentation site source](Documentation-Site-Source) may do to a host nobody here has an
account with. All five are instance-wide, not per-source. Three of them — `WEB_MAX_PAGES`,
`WEB_MAX_DEPTH` and `WEB_CRAWL_BUDGET_MS` — are counts a run can reach, and reaching one stops the run
and says which on the source's row. The other two are obeyed throughout a run rather than reached.

| Variable | Default | What it does |
|----------|---------|--------------|
| `WEB_MAX_PAGES` | `1000` | Pages one source **fetches** in a run — not pages indexed. Also bounds how many nested sitemaps a `<sitemapindex>` run may read |
| `WEB_MAX_DEPTH` | `10` | Links followed from the entry point of a crawl, and how deep a `<sitemapindex>` tree is followed. A flat `sitemap.xml` or `llms.txt` is not depth-limited |
| `WEB_REQUEST_DELAY_MS` | `500` | Minimum gap between two requests. Requests are never concurrent, so this is the whole of the load one source puts on a host |
| `WEB_CRAWL_BUDGET_MS` | `900000` (15 min) | Total time one run may spend fetching. Also caps a single request at the smaller of 30 s and what is left |
| `WEB_RESPECT_ROBOTS` | `1` | Whether `robots.txt` is read and obeyed. `0` exists for one case: your own staging site that disallows everything |

## Embeddings

| Variable | Default | What it does |
|----------|---------|--------------|
| `EMBEDDING_PROVIDER` | `local` | `local` (CPU, no API key) or `openai` |
| `EMBEDDING_MODEL` | `Xenova/multilingual-e5-small` | Any transformers.js feature-extraction model. English-only and faster: `Xenova/all-MiniLM-L6-v2`. Both are 384-d. **An instance indexed under the older default is re-indexed automatically on the next run** — [`.env.example`](https://github.com/Contextator/Contextator/blob/main/.env.example) names that model and what it cost (128 tokens read, not 512). See [Embedding Models](Embedding-Models) |
| `EMBEDDING_DIMENSIONS` | `384` | **Must match the model.** `1536` for `text-embedding-3-small` |
| `EMBEDDING_DTYPE` | `fp32` | The artefact to download: `fp32` (~470 MB), `fp16` (~235 MB) or `q8` (quantized, ~120 MB). All three exist for the models named above; a model without the artefact for the dtype you pick fails the download with a 404 |
| `EMBEDDING_BATCH_SIZE` | `16` | Chunks embedded per batch |
| `MODEL_CACHE_DIR` | `.cache/models` | `/app/.cache/models` inside the container |
| `EMBEDDING_OFFLINE` | `0` | `1` forbids model downloads (air-gapped hosts with a pre-populated cache) |
| `OPENAI_API_KEY` | – | Required when the provider is `openai` |
| `OPENAI_EMBEDDING_MODEL` | `text-embedding-3-small` | |

## Chunking

| Variable | Default | What it does |
|----------|---------|--------------|
| `CHUNK_MAX_TOKENS` | `400` | Approximate tokens per chunk (tokens ≈ characters ÷ 4) |
| `CHUNK_OVERLAP_TOKENS` | `50` | Overlap between consecutive chunks of one section. Must be smaller than `CHUNK_MAX_TOKENS` |

> **Worth knowing:** MiniLM-class models only look at roughly the first 128–256 word pieces of each
> input, so with the local models `CHUNK_MAX_TOKENS=250` usually retrieves slightly better. 400+ suits
> OpenAI's 8k window. Changing this only affects files indexed afterwards — force a re-index to apply
> it everywhere. See [Indexing](Indexing).

---

## Applying changes

```bash
docker compose up -d      # recreates the container with the new .env
```

Most settings take effect immediately. Three need a little more:

- `EMBEDDING_MODEL` — the next index run becomes a full re-index automatically.
- `EMBEDDING_DIMENSIONS` — requires `RESET_VECTORS=1` once; see [Embedding Models](Embedding-Models).
- `CHUNK_MAX_TOKENS` / `CHUNK_OVERLAP_TOKENS` — apply to newly indexed files; use **Force re-index** to
  rebuild everything.

## Checking what is live

`GET /api/health` reports the running configuration: database status, embedding provider, model,
dimensions, dtype and readiness, open MCP sessions, allowed document roots, the data directory, whether
`SECRET_KEY` is configured, and the upload limits. The dashboard's top bar shows the important ones.

It answers with less detail the less it knows about the caller: an anonymous request — a monitor, or
the container's own health check — gets `ok`, the version, the database status and whether setup is
still pending, and nothing that describes the machine. Sign in, or use `ADMIN_TOKEN`, for the rest.
