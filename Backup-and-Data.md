# Backup and Data

Where everything is stored, what survives what, and how to back it up.

---

## What is stored where

| What | Path in the container | Default volume | Override |
|------|-----------------------|----------------|----------|
| Database: projects, documents, embeddings, run history | `/var/lib/postgresql/data` | `contextator-pgdata` | `CONTEXTATOR_PGDATA_VOLUME` or `CONTEXTATOR_PGDATA_PATH` |
| Downloaded embedding models | `/app/.cache/models` | `contextator-models` | `CONTEXTATOR_MODELS_VOLUME` / `..._PATH` |
| Materialised sources: uploads, git checkouts, Notion pulls | `/data` | `contextator-data` | `CONTEXTATOR_DATA_VOLUME` / `..._PATH` |
| Your documentation | `/docs` (read-only) | – | `DOCS_HOST_PATH` |

## What survives what

| Action | Data |
|--------|------|
| `docker compose down` | **Kept** |
| `docker compose pull && docker compose up -d` | **Kept** |
| `docker rm contextator`, image upgrades | **Kept** |
| `docker compose down -v` | **Deleted** |
| `docker volume rm contextator-pgdata` | **Deleted** |

Your own documentation is never modified: `/docs` is mounted read-only and local sources are scanned in
place.

> **On an installation that set `DATABASE_URL`, the first row is not yours to back up from here.**
> There is no cluster in the container: `/var/lib/postgresql/data` stays empty (and the `-slim` image
> has no such mount at all), the `docker exec … pg_dump` commands below reach nothing, and everything
> the database holds is covered by whatever covers the server you named. The other three rows are
> unchanged, and `contextator-data` still needs backing up either way — an uploaded source's content is
> not in the database at all. See
> [Bringing your own PostgreSQL](Installation#bringing-your-own-postgresql). `npm run backup` still
> runs on that topology and says so in its output — it will dump the server you named, which may
> already be covered by a backup regime of its own, and it carries the upload files either way.
>
> **On the `-slim` image it refuses instead**, because that image carries no PostgreSQL and therefore
> no `pg_dump`. It says so by name. Dump that server where it runs, with its own client tools, and
> archive `contextator-data` separately.

## Storing data in host directories

Instead of named volumes:

```bash
CONTEXTATOR_PGDATA_PATH=/srv/contextator/pgdata     # Linux: put the database on a chosen disk
CONTEXTATOR_MODELS_PATH=D:/contextator/models       # Windows (forward slashes)
CONTEXTATOR_DATA_PATH=/srv/contextator/data
```

Directories are created on first start and their ownership is fixed automatically. Named volumes remain
the faster choice for the database on Docker Desktop; if `initdb` reports permission errors on a host
directory, switch that one mount back to a volume.

---

## Backing up

**One command, and it takes more than the database.**

```bash
docker exec contextator npm run backup -- /data/backups/contextator-$(date +%F).tar.gz
docker cp contextator:/data/backups/contextator-$(date +%F).tar.gz .
```

The command creates the directory it is given. Restoring needs one more line, because `docker cp`
does not create anything — see below.

Copy that file off this machine. A backup sitting on the same disk as the thing it backs up is a
rollback, not a backup.

### What is in the archive

| | |
|---|---|
| `database.dump` | Every project, source, document, chunk, embedding, account, session, MCP token, audit event and logged search — including the **encrypted** git and Notion tokens |
| `data/…` | The files of every **upload** source. For uploads this is the only copy in existence; git checkouts and Notion pulls are not in here because they can be re-cloned and re-pulled |
| `manifest.json` | What the archive is, what is in it, and which `SECRET_KEY` it needs. It is the first entry, so it can be read without unpacking the rest |
| `README.txt` | The same thing in prose, for whoever opens the archive in a year |

The command prints a summary as it goes, and the last three lines of it are the ones to read.

### `SECRET_KEY` is not in the archive, on purpose

The archive records a **fingerprint** of your `SECRET_KEY`, never the key. A backup carrying the key
would be your whole instance in one file — which is exactly what encrypting the source tokens was
meant to prevent.

So **keep `.env` somewhere the archive is not.** Without the key, a restored instance comes back with
every private git repository and Notion integration holding a token it cannot read, and each one has to
be re-entered by hand. The restore below will not let that happen quietly.

### The model cache

No need to back it up; it re-downloads.

### On a schedule

There is no scheduler inside Contextator — the command is a command, and your host's cron runs it. A
nightly job is four lines:

```bash
#!/usr/bin/env bash
set -euo pipefail
stamp=$(date +%F)
docker exec contextator npm run backup -- "/data/backups/contextator-$stamp.tar.gz"
docker cp "contextator:/data/backups/contextator-$stamp.tar.gz" /srv/backups/
docker exec contextator rm -f "/data/backups/contextator-$stamp.tar.gz"
find /srv/backups -name 'contextator-*.tar.gz' -mtime +14 -delete
```

`set -e` on the first line matters: without it a failed backup is followed by a successful `find` that
deletes the fortnight it was supposed to replace. And check the job's output occasionally — a backup
nobody reads the log of is one that stopped working on a date nobody can name.

---

## Restoring

```bash
# The directory first — on a fresh installation nothing has created it yet, and `docker cp` into a
# directory that is not there answers `no such directory`.
docker exec contextator sh -c 'mkdir -p /data/backups'
docker cp contextator-2026-09-22.tar.gz contextator:/data/backups/

# Reads the manifest, checks everything, writes nothing:
docker exec contextator npm run restore -- /data/backups/contextator-2026-09-22.tar.gz --check

docker exec contextator npm run restore -- /data/backups/contextator-2026-09-22.tar.gz
docker compose restart contextator
```

**A restore replaces what is there.** It is the right thing on a fresh install and a destructive thing
on a live one, and the command does not ask. `--check` is how you look first.

**`SECRET_KEY` has to be the one the backup was taken under**, and you are told at the start rather
than at the end:

```
The SECRET_KEY in this environment is not the one this backup was taken under, and 1 source in this
backup holds a credential encrypted under it. The backup needs the key whose fingerprint is 9e92cc0d…;
this environment's is 471c5011…. Nothing has been written.
```

Nothing is written when that happens — the database you were restoring over is still there, so you can
find the right key and try again. (If the backup holds no encrypted source credentials there is nothing
for a wrong key to cost, and the restore goes ahead and says so.)

### If you only want the database

The two commands underneath are unchanged and still work:

```bash
docker exec contextator pg_dump -U contextator -Fc contextator > contextator.dump
docker exec -i contextator pg_restore -U contextator -d contextator --clean --if-exists < contextator.dump
```

They do not carry the upload files and they do not check your key — which is why the command above
exists.

---

## Upgrading PostgreSQL across a major version

Pulling a Contextator release whose PostgreSQL major version changed — 16 to 17, say — will **not**
start: the cluster in your volume was written by the old major and the new one refuses to read it.

```
FATAL:  database files are incompatible with server
DETAIL: The data directory was initialized by PostgreSQL version 16, which is not compatible with
        this version 17.11.
```

Nothing is damaged when that happens. Roll `CONTEXTATOR_TAG` back to the version you were on, start it
again, and then do it in this order:

```bash
# 1. Back up on the version you are still running.
docker exec contextator npm run backup -- /data/backups/pre-pg17.tar.gz
docker cp contextator:/data/backups/pre-pg17.tar.gz .

# 2. Stop, and park the old cluster volume rather than deleting it — it is your way back.
docker compose down

PGVOL=${CONTEXTATOR_PGDATA_VOLUME:-contextator-pgdata}   # whatever your .env names; default shown

# One chain: if any link fails — the volume is not there, the copy is short, the copy is not a
# PostgreSQL 16 cluster — the deletion at the end is never reached. Paste the whole block.
# The deletion is the LAST link on purpose: nothing after it can fail, so if you see STOPPED the
# volume is still there. Step 3 recreates it (Compose creates a named volume it cannot find).
docker volume inspect "$PGVOL" >/dev/null &&
  docker volume create "$PGVOL-pg16" &&
  docker run --rm -v "$PGVOL":/from -v "$PGVOL-pg16":/to alpine sh -c 'cp -a /from/. /to/' &&
  [ "$(docker run --rm -v "$PGVOL-pg16":/to alpine cat /to/PG_VERSION 2>/dev/null)" = "16" ] &&
  docker volume rm "$PGVOL" ||
  printf '%s\n' \
    "STOPPED: see the error above." \
    "$PGVOL has NOT been removed: the removal is the last link of that chain, so it was either" \
    "never reached or refused by Docker. The parked copy $PGVOL-pg16 may or may not exist and" \
    "may or may not be complete — nothing depends on it yet." \
    "Fix the error and run this block again; it is safe to repeat."

# 3. Pull the new image. It creates a fresh, empty cluster.
docker compose pull && docker compose up -d

# 4. Put the instance back.
docker exec contextator sh -c 'mkdir -p /data/backups'
docker cp pre-pg17.tar.gz contextator:/data/backups/
docker exec contextator npm run restore -- /data/backups/pre-pg17.tar.gz --check
docker exec contextator npm run restore -- /data/backups/pre-pg17.tar.gz
docker compose restart contextator
```

> **`docker volume inspect` and the `PG_VERSION` comparison are the two that stop this going wrong,
> and they are inside the `&&` chain so that pasting the block is safe.** `docker run -v <name>:/from`
> **creates an empty volume** when that name does not exist and says nothing about it, so a typo or a
> `CONTEXTATOR_PGDATA_VOLUME` you forgot about would copy nothing into your parked volume — and the
> line after it would delete the only real copy.
>
> **Read what `STOPPED:` actually says.** It is the `||` of a chain, so it prints when *any* link
> fails, and it tells you which side of the deletion you are on: in step 2 the deletion is the last
> link, so stopping means the volume is still there; in the rollback the emptying and the refilling
> are one command, so stopping means the parked copy is fine and the live volume may be half-written.
> A message that said "nothing has been deleted" in both places would be wrong in one of them.
>
> If you store the database in a host directory (`CONTEXTATOR_PGDATA_PATH`) there is no volume: copy
> that directory aside with `cp -a` on the host, check it, and empty it instead.

Have `.env` in front of you: step 4 needs the same `SECRET_KEY`. Most of the time is the vector index
being rebuilt, so allow for it on a large instance. Going the other way — restoring a newer major's
backup into an older server — is refused, so plan the rollback as the parked volume rather than as the
archive.

**Rolling back** is step 2 in reverse, and it is a copy: Docker has no `volume rename`. Put
`CONTEXTATOR_TAG` back to the version you were on, then — one chain again, so the parked cluster is
confirmed to exist before anything is deleted:

```bash
docker compose down
# The emptying and the refilling are one container command, so no link here deletes something the
# next link then fails to replace. `$PGVOL-pg16` is only ever read.
docker volume inspect "$PGVOL-pg16" >/dev/null &&
  docker run --rm -v "$PGVOL-pg16":/from -v "$PGVOL":/to alpine \
    sh -c 'find /to -mindepth 1 -delete && cp -a /from/. /to/' &&
  docker compose up -d ||
  printf '%s\n' \
    "STOPPED: see the error above." \
    "Nothing in this block writes to $PGVOL-pg16 — it is only read — so the cluster you are" \
    "rolling back to is whatever it was before you started." \
    "$PGVOL may be untouched, emptied, or half-written depending on where this stopped, so do NOT" \
    "start the old image against it yet. Fix the error and run this block again: it empties and" \
    "refills $PGVOL from scratch, so repeating it is safe."
```

That returns you to the moment you took the backup — anything indexed after it is re-indexed.

## Inspecting the database

The embedded PostgreSQL is not published, so go through the container:

```bash
docker exec -it contextator psql -U contextator
```

```sql
\dt                                        -- tables
SELECT name, status, document_count, chunk_count FROM projects;
SELECT name, type, status, document_count FROM document_sources;
SELECT relative_path, title, chunk_count FROM documents ORDER BY relative_path LIMIT 20;
```

## Changing the database password

`POSTGRES_PASSWORD` is applied only when the cluster is first created. Later:

```bash
docker exec -it contextator psql -U contextator -c "ALTER USER contextator PASSWORD 'new-password'"
```

Then update `.env` before the next start.

## Moving to another machine

1. `npm run backup` and copy the archive across.
2. Copy `.env` (including `SECRET_KEY`) and your documentation.
3. Start Contextator on the new host, then — the directory does not exist yet on a host that has
   never taken a backup:
   ```bash
   docker exec contextator sh -c 'mkdir -p /data/backups'
   docker cp contextator-2026-09-22.tar.gz contextator:/data/backups/
   docker exec contextator npm run restore -- /data/backups/contextator-2026-09-22.tar.gz
   docker compose restart contextator
   ```
4. Update the URLs your agents point at — or set `PUBLIC_BASE_URL` and keep them stable behind a proxy.

To move **one project** rather than the whole instance, use the per-project export instead — see
[Projects](Projects). A backup is the installation; an export is one project's documents.

## Disk usage

- The embedding model: ~470 MB (`fp32`) or ~120 MB (`q8`), once.
- The database: dominated by the vectors — 384 floats per chunk plus the chunk text. A few thousand
  documents is typically in the hundreds of megabytes.
- Materialised sources: as large as the uploads, checkouts and Notion pages themselves.
