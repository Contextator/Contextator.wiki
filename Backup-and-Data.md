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

<!-- MIRRORED-FROM backup-and-restore: ../Contextator/README.md -->

```bash
docker exec contextator npm run backup -- /data/backups/contextator-$(date +%F).tar.gz
docker cp contextator:/data/backups/contextator-$(date +%F).tar.gz .
```

<!-- /MIRRORED-FROM -->

The command creates the directory it is given. Restoring needs one more line, because `docker cp`
does not create anything — see below.

Copy that file off this machine. A backup sitting on the same disk as the thing it backs up is a
rollback, not a backup.

### What is in the archive

| | |
|---|---|
| `database.dump` | Every project, source, document, chunk, embedding, account, session, MCP token, audit event and logged search — including the **encrypted** git, Notion and Confluence tokens |
| `data/…` | The files of every **upload** source. For uploads this is the only copy in existence; git checkouts and Notion pulls are not in here because they can be re-cloned and re-pulled |
| `manifest.json` | What the archive is, what is in it, and which `SECRET_KEY` it needs. It is the first entry, so it can be read without unpacking the rest |
| `README.txt` | The same thing in prose, for whoever opens the archive in a year |

The command prints a summary as it goes, and the lines about `SECRET_KEY` at the end of it are the
ones to read.

### A backup holds project creation and deletion

`pg_dump` reads the database in one snapshot, and every project has its own HNSW index: creating a
project builds it with `CREATE INDEX CONCURRENTLY`, deleting one drops it with `DROP INDEX
CONCURRENTLY`, and both wait for every transaction open when they start. Creating, deleting or importing
a project during a backup therefore returns when the backup finishes. Nothing fails, and searches and
indexing into existing projects are not held. Schedule the backup away from the hours projects are
created.

The same indexes are most of a restore's time: one is rebuilt per project, and each scans every chunk in
the instance to find its own project's rows, so a restore is sized by the instance and the project count
together.

### `SECRET_KEY` is not in the archive, on purpose

The archive records a **fingerprint** of your `SECRET_KEY`, never the key. A backup carrying the key
would be your whole instance in one file — which is exactly what encrypting the source tokens was
meant to prevent.

So **keep `.env` somewhere the archive is not.** Without the key, a restored instance comes back with
every private git repository, Notion integration and Confluence source holding a token it cannot read,
and each one has to be re-entered by hand. The restore below will not let that happen quietly.

**And keep the retired key until its retention expires.** `SECRET_KEY` can be rotated —
[Security](Security#rotating-secret_key) is the four-step runbook — and what invalidates an older
archive is retiring the old key (removing `SECRET_KEY_PREVIOUS`) and then discarding it, not the
rotation by itself. Every archive taken before the rotation that carries a source's sync credential —
a private git, Notion or Confluence token — encrypted under it stops being restorable once that key is
gone. The fingerprint in that older archive names a key the instance no longer holds, and for that
archive the restore refuses before it writes — an archive with no such credential restores anyway. It
is right to refuse where it does: the credential inside that dump was encrypted with the key that was
retired and discarded and cannot be re-derived.
A rotation is bracketed by backups in three steps, in this order — see
[Security](Security#rotating-secret_key) for the full runbook:

1. **Before the rotation, a normal backup** (`npm run backup`), under the current key.
2. **After `npm run rotate-secret` reports every row converted, and before `SECRET_KEY_PREVIOUS` is
   removed, a fresh archive under the new key.** It is the oldest archive the rotated instance can
   restore.
3. **The retired key stays in the secret store** — labelled, and not beside the archives — until the
   retention of the oldest archive taken before the rotation expires. Only then is it discarded.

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

<!-- MIRRORED-FROM backup-and-restore: ../Contextator/README.md -->

```bash
# The directory first — on a fresh installation nothing has created it yet, and `docker cp` into a
# directory that is not there answers `no such directory`.
docker exec contextator sh -c 'mkdir -p /data/backups'
docker cp contextator-2026-09-22.tar.gz contextator:/data/backups/

# Reads the manifest and every refusal, writes nothing:
docker exec contextator npm run restore -- /data/backups/contextator-2026-09-22.tar.gz --check
docker exec contextator npm run restore -- /data/backups/contextator-2026-09-22.tar.gz
docker compose restart contextator
```

<!-- /MIRRORED-FROM -->

**A restore replaces what is there.** It is the right thing on a fresh install and a destructive thing
on a live one, and the command does not ask. `--check` is how you look first.

**`SECRET_KEY` has to be the one the backup was taken under**, and you are told at the start rather
than at the end:

```
The SECRET_KEY in this environment is not the one this backup was taken under, and 1 source in this
backup holds a sync credential encrypted under it. The backup needs the key whose fingerprint is
9e92cc0d…; this environment's is 471c5011…. Restoring anyway would put back credentials that can never
be decrypted, and each one would have to be issued again by its provider and re-entered here by hand.
Nothing has been written.
```

Nothing is written when that happens — the database you were restoring over is still there, so you can
find the right key and try again.

**A webhook secret is not what stops it.** Webhook secrets are encrypted under the key too, but this
side can establish them again: the restore counts them, tells you how many came back unreadable, and
goes ahead. For a git source you regenerate the secret in the source dialog and paste the new one into
the repository's webhook settings. For a Notion source there is nothing to regenerate — Notion mints
that secret — so you open a fresh verification window in the source dialog and have Notion send its
verification token again. Only a *sync credential* — the token the provider issued and you typed
in — stops a restore, because that one exists nowhere this instance can reach. So a backup
from an instance of public repositories restores under any key, webhooks or no webhooks, and says the
key differs.

**Only a source type that uses a credential counts** — `git`, `notion` and `confluence`. An older release
also stored a `secret` given to a `local`, `upload` or `web` source, which nothing ever read; such a secret
does not stop a restore. A backup taken before the archive recorded which types it counted is judged on the
rows of its own dump, still before anything is written, and says how many of each it found. After the
restore, those unused secrets are removed and the restore prints how many it dropped. The admin API no
longer accepts one (`400 invalid_request`).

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

**Nothing is damaged when that happens.** The old cluster is untouched and the old image still reads
it. **If that is where you are right now**, put `CONTEXTATOR_TAG` back to the major you were on,
`docker compose up -d`, and you are exactly where you were — then do the upgrade below, in order, on
the running old image. Do **not** start with the rollback block: that one restores a *parked copy* of
the cluster, and on an accidental pull no copy has been made yet.

> **This block is a mirror, and its source is the repository.** The commands below are kept
> byte-identical to the *Upgrading PostgreSQL across a major version* section of
> [`README.md`](https://github.com/Contextator/Contextator), which ships with the version of the code
> you are running and is reviewed in the pull request that changes `backup` and `restore`. When the
> two ever disagree, **the README is right** — it is versioned with the code and this page is not.
> Checked identical on 2026-09-23.
>
> It is a mirror rather than a link because this wiki is published and that section is not yet on
> `main`: a page that sent you somewhere you cannot reach would be worse than the stale copy it
> replaced. See ADR-0074.

**Find out what your cluster volume is actually called before anything else.** Step 3 removes it by
name, and `docker run -v <name>:/from` **creates an empty volume when that name does not exist, without
an error** — so a typo, or a `CONTEXTATOR_PGDATA_VOLUME` you had forgotten about, would copy nothing
into the parked volume and the line after it would delete the only real copy. On an instance that keeps
the cluster in a host directory (`CONTEXTATOR_PGDATA_PATH`) there is no volume in any of this: copy the
directory aside with `cp -a` on the host, check the copy, and empty the original instead.

Step 3 is **one `&&` chain** rather than a list with a warning between the lines, and that is the whole
of the protection: `docker volume inspect` fails on a name that is not there, `cp -a` fails on a full
disk, the `PG_VERSION` comparison fails on a short copy — and any of those stops the chain **before**
`docker volume rm`. **The removal is deliberately the last link**, so "stopped" and "nothing was
removed" are the same sentence. Paste the whole block.

**Read what `STOPPED:` actually says, because the two blocks say different things on purpose.** Each is
the `||` of a chain, so it prints when *any* link fails, and what is true at that moment depends on
which side of the deletion it stopped on. In step 3 the deletion is the last link, so stopping means
the volume is still there. In the rollback it cannot be last — the volume has to be emptied before it
can be refilled — so the emptying and the refilling are one container command, and the message states
the only thing true in every failure of that chain: the parked copy was only read.

<!-- MIRRORED-FROM postgres-major-upgrade: ../Contextator/README.md -->

```bash
PGVOL=${CONTEXTATOR_PGDATA_VOLUME:-contextator-pgdata}   # from your .env; the default is shown
OLD=16                                                   # the major you are leaving
```

```bash
# 1. On the OLD image, still running. Take it when no project is indexing.
#    No mkdir here: `backup` creates the directory it is given. Step 5 needs one, because
#    `docker cp` does not.
docker exec contextator npm run backup -- /data/backups/pre-pg17.tar.gz
docker cp contextator:/data/backups/pre-pg17.tar.gz .     # off this host, not beside the volume

# 2. Stop the old container. KEEP its cluster — it is the rollback.
docker compose down

# 3. Copy the old cluster aside, CHECK THE COPY, and only then remove the original.
#    Step 4 recreates the volume — Compose creates a named volume it does not find — so there is
#    no `docker volume create "$PGVOL"` here to be the link after the deletion.
docker volume inspect "$PGVOL" >/dev/null &&
  docker volume create "$PGVOL-pg$OLD" &&
  docker run --rm -v "$PGVOL":/from -v "$PGVOL-pg$OLD":/to alpine sh -c 'cp -a /from/. /to/' &&
  [ "$(docker run --rm -v "$PGVOL-pg$OLD":/to alpine cat /to/PG_VERSION 2>/dev/null)" = "$OLD" ] &&
  docker volume rm "$PGVOL" ||
  printf '%s\n' \
    "STOPPED: see the error above." \
    "$PGVOL has NOT been removed: the removal is the last link of that chain, so it was either" \
    "never reached or refused by Docker. The parked copy $PGVOL-pg$OLD may or may not exist and" \
    "may or may not be complete — nothing depends on it yet." \
    "Fix the error and run this block again; it is safe to repeat."

# 4. Pull the new image and start it. It initdb's the empty volume and creates an empty schema.
docker compose pull && docker compose up -d
docker exec contextator psql -U contextator -c 'select version()'

# 5. Put the instance back.
docker exec contextator sh -c 'mkdir -p /data/backups'
docker cp pre-pg17.tar.gz contextator:/data/backups/
docker exec contextator npm run restore -- /data/backups/pre-pg17.tar.gz --check
docker exec contextator npm run restore -- /data/backups/pre-pg17.tar.gz
docker compose restart contextator
```

**The rollback is step 3 in reverse, and it is a copy rather than a rename** — Docker has no
`volume rename`. Put `CONTEXTATOR_TAG` back to the version you were on, then:

```bash
# Re-stated here on purpose: a rollback is run later, and often in a shell that never saw step 1.
PGVOL=${CONTEXTATOR_PGDATA_VOLUME:-contextator-pgdata}
OLD=16

docker compose down
# The emptying and the refilling are one container command, so no link here deletes something the
# next link then fails to replace. `$PGVOL-pg$OLD` is only ever read.
docker volume inspect "$PGVOL-pg$OLD" >/dev/null &&
  docker run --rm -v "$PGVOL-pg$OLD":/from -v "$PGVOL":/to alpine \
    sh -c 'find /to -mindepth 1 -delete && cp -a /from/. /to/' &&
  docker compose up -d ||
  printf '%s\n' \
    "STOPPED: see the error above." \
    "Nothing in this block writes to $PGVOL-pg$OLD — it is only read — so the cluster you are" \
    "rolling back to is whatever it was before you started." \
    "$PGVOL may be untouched, emptied, or half-written depending on where this stopped, so do NOT" \
    "start the old image against it yet. Fix the error and run this block again: it empties and" \
    "refills $PGVOL from scratch, so repeating it is safe."
```

<!-- /MIRRORED-FROM -->

That throws away whatever the new major had in it, which after step 5 is the restored instance — so it
is a rollback to the moment of step 1 and not to the moment you run it. Anything indexed in between is
re-indexed.

**Three things to know before you start.**

- **`SECRET_KEY` has to be the same on the other side.** It is not in the archive, and the restore stops
  before writing anything if the key is missing or different. Have `.env` in front of you — and if you
  have rotated `SECRET_KEY` since this archive was taken, `.env` now holds the *wrong* key: a
  pre-rotation archive can only be restored with the key it was taken under, so put the retired key
  back for the restore or take a fresh backup before you start.
- **The restore rebuilds every index**, which is most of the wall clock. Size the window from the
  instance's total chunk count, not from the dump's size.
- **The restore refuses the other direction.** A dump taken from 17 will not go into a 16 server, and it
  says so before writing rather than half-applying. So the way back is the *parked volume*, not the dump.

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
2. Copy `.env` (including `SECRET_KEY`) and your documentation. It must be the key the archive was
   taken under: if you rotated `SECRET_KEY` after taking it, `.env` now holds the new key and the
   restore will refuse the archive — copy the retired key across instead, or take a fresh backup on
   the old host first.
3. Start Contextator on the new host, then — the directory does not exist yet on a host that has
   never taken a backup:
   ```bash
   docker exec contextator sh -c 'mkdir -p /data/backups'
   docker cp contextator-2026-09-22.tar.gz contextator:/data/backups/
   # Reads the manifest and every refusal, writes nothing:
   docker exec contextator npm run restore -- /data/backups/contextator-2026-09-22.tar.gz --check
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
