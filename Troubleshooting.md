# Troubleshooting

Start here: the dashboard's top bar tells you whether the database is up and the model is ready, and a
failing project shows its error verbatim in the detail view. The logs are
`docker compose logs -f`.

---

## Startup

### The container keeps restarting

The log line above the exit says which process died.

- *"PostgreSQL exited during startup"* — the PostgreSQL output above it explains why. Usually a data
  directory created by another PostgreSQL major version, or a bind-mounted `CONTEXTATOR_PGDATA_PATH`
  whose permissions could not be fixed. On Docker Desktop, moving the database back to a named volume
  is the reliable fix.
- *"database files are incompatible with server"* — the same line, and it has a procedure rather than
  a diagnosis. The release you pulled moved PostgreSQL across a major version and your cluster did not
  come with it. **Nothing is damaged**: roll `CONTEXTATOR_TAG` back to the version you were on, start
  again, and then follow
  [Upgrading PostgreSQL across a major version](Backup-and-Data#upgrading-postgresql-across-a-major-version).
- An invalid configuration — the server prints every problem and exits. Fix `.env` and start again.

### `The database was created with EMBEDDING_DIMENSIONS=… but the current config says …`

You changed the embedding dimensions. Either restore the old value, or start once with
`RESET_VECTORS=1` (drops every chunk) and re-index everything. See [Embedding Models](Embedding-Models).

### The dashboard says "Model loading" for a long time

The first start downloads ~470 MB. Watch `docker compose logs -f` for `downloading model file` and then
`embedding model ready`. To download less, set `EMBEDDING_DTYPE=q8` (~120 MB) before the first start.
On an air-gapped host, pre-populate the models volume and set `EMBEDDING_OFFLINE=1`.

Until the model is ready, indexing and search fail while the rest of the dashboard works.

### `Could not load the sharp module`

The lockfile was generated on another platform. Regenerate `package-lock.json` on Linux, or run
`npm install --os=linux --cpu=x64 sharp` before building the image.

---

## Signing in

### The dashboard sends me to `/setup`

This instance has no account yet. The setup code is in the log — `docker compose logs -f` — printed in
a box at every start until the first account exists. See
[Accounts and Permissions](Accounts-and-Permissions#first-run-the-setup-code).

### `That setup code is not the one in the server log`

You are reading an older box. A generated code is replaced on every restart, so use the newest one, or
set `SETUP_CODE` in `.env` and restart to fix it in place. Case, dashes and spacing do not matter.

### Signing in succeeds, then bounces straight back to `/login`

The browser is dropping the session cookie. On a plain-HTTP address — a LAN IP or hostname without TLS
— set `AUTH_COOKIE_SECURE=0` and restart. Behind a proxy that terminates TLS, set it to `1`.

### `Wrong username or password`, and I am sure it is right

The message is deliberately the same for an unknown username and a wrong password, so first check the
username exists. If it does, the account may be new with a temporary password that has since been
reset — ask whoever created it. `Too many failed attempts; this account is locked for a while` means
the lockout is running: it starts at `AUTH_LOGIN_WINDOW_MIN` minutes and doubles, up to an hour.

### Nobody can sign in at all

See [I forgot my password](FAQ#i-forgot-my-password). Short version: another admin resets it, or
`ADMIN_TOKEN` does it over the API, or `npm run reset-password -- <username>` on a source install.

### A project I know exists answers `404`

Your account is not a member of it. That is deliberate — no access and no such project answer the same
way — so ask a `root` or `admin` to add you under **Members** on the project page.

---

## Sources

### `Directory is outside the allowed document roots`

The path must resolve inside `ALLOWED_DOC_ROOTS` — inside Docker that means `/docs/...`. Either use such
a path, or mount the folder and add it to `ALLOWED_DOC_ROOTS`, then restart. See
[Local Directory Source](Local-Directory-Source).

### A git source shows an authentication error

**Test connection** reports the remote's own answer. Check that the token has read access to the
repository and has not expired. Leave **Username** empty for a Bitbucket repository or workspace access
token (the default `x-token-auth` is for those only); a **Bitbucket Cloud API token** needs your
Bitbucket username, or `x-bitbucket-api-token-auth`, in that field. A **GitLab deploy token**
needs its generated username (`gitlab+deploy-token-N`) in **Username**; the default `oauth2` is refused.
An SSH remote is not supported — see [Git Repository Source](Git-Repository-Source#ssh-is-not-supported).

### A Confluence source says ``refused: `…` resolves to a private address``

The Data Center is on the internal network. Add its host to `CONFLUENCE_ALLOWED_HOSTS` and restart —
see [Confluence](Confluence#a-data-center-on-the-internal-network). Loopback, link-local and metadata
addresses are refused whatever is listed.

### `Subdirectory "…" does not exist in the repository`

The path is relative to the repository root and is checked against the branch you configured. Confirm
both.

### `Branch "…" was not found on the remote`

Wrong branch name — `master` rather than `main` is the usual cause.

### Adding a private git, Notion or Confluence source fails on `SECRET_KEY`

Set `SECRET_KEY` (32+ characters, e.g. `openssl rand -hex 32`) and restart. It is required only once a
source needs to store a token.

### A source that used to work now says the token cannot be decrypted

`SECRET_KEY` changed. Re-enter the token for that source.

### Notion imports nothing

Nothing is shared with the integration yet. In Notion, share the pages or databases with it
(**… → Connections**). A page shared this way includes its children. See [Notion](Notion).

### Notion says no root could be read

The token is wrong or the root ids are not shared with the integration. Contextator deliberately fails
here instead of reporting an empty workspace, which would delete every page already imported.

### An upload rejected some files

The response lists what was skipped and why: an extension the source does not index, a dot-directory, a
name that is not portable across platforms, an entry that would escape the destination, or a size cap.
Adjust the source's file types, or the limits in [Configuration](Configuration).

---

## Indexing

### A project is stuck in `indexing`

Live job state lives in memory, so a restart mid-run can leave the status behind. Press **Re-index** —
the run is incremental and resumes cheaply, and the status is rewritten.

### The project is `error` but most documents are there

One source failed and the rest indexed. The message reads `2/3 sources synced; <name>: <reason>`, and
the failing source's row carries the full error. Fix it and press **Sync** on that row. Documents from a
source that could not be read are never deleted.

### Documents disappeared

Either the files really are gone from the source (a deleted file is removed from the index on the next
run), or you changed the file-type selection so they are no longer indexed. A failing sync does **not**
delete documents.

### A file is not indexed

Check, in order:

1. Its extension is selected on the source (`.md` and `.mdx` by default; `.txt`, `.html`/`.htm`,
   `.csv`, `.docx` and `.pdf` are opt-in, and `.yaml`/`.yml`/`.json` only under the OpenAPI content type).
2. It is not inside a dot-directory, `node_modules`, `dist`, `build`, `vendor` or `__pycache__`.
3. It does not match `IGNORE_GLOBS`.
4. It is not empty after the content-type transform — an empty document is skipped.
5. It is not reached through a symlink pointing outside the source.

### Indexing is slow

Embedding is CPU-bound and one project is indexed at a time. The first run of a large project is the
expensive one; subsequent runs skip unchanged files. `EMBEDDING_DTYPE=q8` or the smaller
`Xenova/all-MiniLM-L6-v2` model both speed it up.

---

## Search and clients

### The agent cannot connect

- The project name in the URL must match exactly — `Unknown project "…"` means it does not.
- From another machine, use the server's address rather than `localhost`, and check the firewall.
- A browser-based client needs its origin in `ALLOWED_ORIGINS`.

### `search_docs` says the project was indexed with another model

The server's embedding model changed. Re-index the project — the next run is automatically a full one.

### The agent finds nothing

- Confirm the project has documents and chunks in the dashboard.
- Try `list_topics` to see what was actually indexed.
- Ask a fuller question: the search is semantic, and a question carries more signal than two keywords.
- If the documentation is one enormous file with no headings, chunking has little to work with — add
  headings.

### Results are poor

- With the local model, try `CHUNK_MAX_TOKENS=250` and force a re-index ([Indexing](Indexing)).
- Split unrelated bodies of knowledge into separate projects.
- Exclude noise (journals, changelogs, templates) with `IGNORE_GLOBS`.
- Consider OpenAI embeddings for a large, prose-heavy corpus.

### A webhook returns `401 invalid_signature`

The secret in the repository settings is not the one currently stored. Copy it again from the source
dialog, or **Regenerate** and paste the new one. For a Confluence source, **New secret** in its
*Confluence webhook* box does the same; `401 not_enabled` means that webhook is turned off. See
[Push Webhooks](Push-Webhooks).

---

## Getting more detail

```bash
docker compose logs -f                    # follow everything
docker compose logs --tail=200 contextator
curl -s http://localhost:3444/api/health | jq
```

For verbose per-request logging, set `LOG_LEVEL=debug` and restart. Useful log lines:
`embedding model ready`, `indexing started`, `indexing finished` (with counts),
`indexing finished with source errors`, `source sync failed`, `mcp session opened` / `closed`.

If you are stuck, open an issue with: the version from `/api/health`, the relevant log lines, the source
type involved, and what you expected to happen.
