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
> [Bringing your own PostgreSQL](Installation#bringing-your-own-postgresql).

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

### The database

```bash
docker exec contextator pg_dump -U contextator -Fc contextator > contextator.dump
```

That dump contains every project, source, document, chunk, embedding and run record — including the
**encrypted** git and Notion tokens.

### The materialised sources

Uploaded files and Notion pulls live in the `contextator-data` volume, and for uploads **that is the
only copy**. Back it up too:

```bash
docker run --rm -v contextator-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/contextator-data.tar.gz -C /data .
```

Git checkouts in the same volume are re-clonable, so losing them only costs a re-clone.

### Your configuration

Keep `.env` — in particular `SECRET_KEY`, without which the stored tokens in a restored dump cannot be
decrypted. Store it separately from the dump.

### The model cache

No need to back it up; it re-downloads.

---

## Restoring

```bash
# into a running container
docker exec -i contextator pg_restore -U contextator -d contextator --clean --if-exists < contextator.dump

# the data volume
docker run --rm -v contextator-data:/data -v "$PWD":/backup alpine \
  sh -c "rm -rf /data/* && tar xzf /backup/contextator-data.tar.gz -C /data"
```

Then restart the container. If you restored with a different `SECRET_KEY`, every source with a stored
token reports a decryption error — re-enter the tokens in the dashboard.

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

1. `pg_dump` the database and archive the `contextator-data` volume.
2. Copy `.env` (including `SECRET_KEY`) and your documentation.
3. Start Contextator on the new host, restore both, restart.
4. Update the URLs your agents point at — or set `PUBLIC_BASE_URL` and keep them stable behind a proxy.

## Disk usage

- The embedding model: ~470 MB (`fp32`) or ~120 MB (`q8`), once.
- The database: dominated by the vectors — 384 floats per chunk plus the chunk text. A few thousand
  documents is typically in the hundreds of megabytes.
- Materialised sources: as large as the uploads, checkouts and Notion pages themselves.
