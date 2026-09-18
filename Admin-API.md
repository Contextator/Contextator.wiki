# Admin API

Everything the dashboard can do is a JSON REST call — the dashboard is just a client of this API. Use it
for scripted setup, scheduled re-indexing, or monitoring.

**Base URL** `http://localhost:3444/api` · **Auth** `Authorization: Bearer $ADMIN_TOKEN` when
`ADMIN_TOKEN` is set (`/api/health` is exempt).

```bash
export API=http://localhost:3444/api
export TOKEN=your-admin-token
curl -s $API/projects -H "Authorization: Bearer $TOKEN" | jq
```

---

## Health

```bash
curl -s $API/health | jq
```

```json
{
  "ok": true,
  "version": "0.1.0",
  "uptimeSec": 3610,
  "db": "up",
  "embeddings": {
    "id": "local:Xenova/paraphrase-multilingual-MiniLM-L12-v2:fp32",
    "provider": "local", "model": "Xenova/paraphrase-multilingual-MiniLM-L12-v2",
    "dimensions": 384, "dtype": "fp32", "ready": true
  },
  "sessions": { "total": 2, "streamable": 2, "sse": 0 },
  "allowedDocRoots": ["/docs"],
  "dataDir": "/data",
  "secretKeyConfigured": true,
  "uploads": { "maxFileBytes": 52428800, "maxFilesPerRequest": 500, "maxArchiveBytes": 268435456 }
}
```

Good liveness probe: `ok === true && db === "up"`. Good readiness probe: also `embeddings.ready`.

## Projects

| Method & path | Description |
|---------------|-------------|
| `GET /api/projects` | All projects with counts, `mcpUrl` and the live indexing `job` |
| `POST /api/projects` | `{ "name": "demo", "rootPath": "/docs/demo", "index": true }` → `201`. `rootPath` is optional and creates a first local source |
| `GET /api/projects/:id/status` | One project plus its job |
| `POST /api/projects/:id/reindex?force=true` | Queue a run → `202 { job }` |
| `GET /api/projects/:id/runs` | Recent index runs, newest first |
| `DELETE /api/projects/:id` | Delete the project → `204` (`409` while indexing) |

```bash
# create and index
curl -s -X POST $API/projects -H "Authorization: Bearer $TOKEN" \
  -H 'content-type: application/json' \
  -d '{"name":"handbook","rootPath":"/docs/handbook","index":true}' | jq

# re-index everything, every night
for id in $(curl -s $API/projects -H "Authorization: Bearer $TOKEN" | jq -r '.[].id'); do
  curl -s -X POST "$API/projects/$id/reindex" -H "Authorization: Bearer $TOKEN" > /dev/null
done
```

### Watching a job

`GET /api/projects` includes a `job` for any project with a live run:

```json
{ "phase": "embedding", "filesTotal": 84, "filesDone": 31, "filesSkipped": 22,
  "filesRemoved": 0, "chunksDone": 96,
  "sources": [{ "name": "handbook", "type": "local", "status": "synced" }],
  "queue": null }
```

`phase` is one of `queued`, `syncing`, `scanning`, `embedding`, `finalizing`, `done`, `error`. A queued
job carries `queue.aheadProjectName`.

## Sources

| Method & path | Description |
|---------------|-------------|
| `GET /api/projects/:id/sources` | The project's sources. Secrets are never returned — only `hasSecret` |
| `POST /api/projects/:id/sources` | Add a source |
| `PATCH /api/projects/:id/sources/:sid` | Change label, content type, config or token (`"secret": null` removes it). Type and name are immutable |
| `DELETE /api/projects/:id/sources/:sid` | Remove it, its documents and its files (`409` while indexing) |
| `POST /api/projects/:id/sources/:sid/sync` | Queue a run → `202 { job }` |
| `POST /api/projects/:id/sources/:sid/test` | Connectivity check → `{ ok, message }` |
| `POST /api/projects/:id/sources/:sid/webhook-secret` | Rotate the push-webhook secret (git only) |

Adding a git source:

```bash
curl -s -X POST $API/projects/$PROJECT_ID/sources \
  -H "Authorization: Bearer $TOKEN" -H 'content-type: application/json' \
  -d '{
        "type": "git",
        "name": "api-docs",
        "label": "API reference",
        "config": { "url": "https://github.com/org/repo.git", "branch": "main", "subdir": "docs" },
        "secret": "ghp_…",
        "index": true
      }' | jq
```

`config` by type:

| Type | Keys |
|------|------|
| `local` | `path`, `extensions` |
| `git` | `url`, `branch`, `subdir`, `username`, `provider`, `extensions` |
| `upload` | `extensions` |
| `notion` | `rootIds`, `extensions` |

## Uploads

| Method & path | Description |
|---------------|-------------|
| `POST /api/projects/:id/sources/:sid/uploads` | Open a session → `{ session }` |
| `POST …/uploads/:session/files` | `multipart/form-data`; each part's `filename` is the path inside the source. Archives are unpacked server-side |
| `POST …/uploads/:session/commit?mode=add\|replace` | Move the staged files in and queue a run → `202` |
| `DELETE …/uploads/:session` | Discard the staged upload |
| `GET /api/projects/:id/sources/:sid/files` | List an upload source's files |
| `DELETE /api/projects/:id/sources/:sid/files?path=…` | Delete one and re-index |

```bash
SESSION=$(curl -s -X POST $API/projects/$P/sources/$S/uploads -H "Authorization: Bearer $TOKEN" | jq -r .session)
curl -s -X POST "$API/projects/$P/sources/$S/uploads/$SESSION/files" \
     -H "Authorization: Bearer $TOKEN" -F 'file=@guide.md;filename=guides/guide.md'
curl -s -X POST "$API/projects/$P/sources/$S/uploads/$SESSION/commit?mode=add" \
     -H "Authorization: Bearer $TOKEN"
```

## Webhooks

`POST /api/webhooks/git/:sourceId` — authenticated by the per-source secret, **not** by `ADMIN_TOKEN`.
See [Push Webhooks](Push-Webhooks).

## Errors

| Status | Meaning |
|--------|---------|
| `400` | Validation failed, or an invalid request (bad path, missing `SECRET_KEY`) — `message` explains |
| `401` | Missing or wrong admin token |
| `404` | Unknown project, source or session |
| `409` | Duplicate name, or the project is indexing |
| `500` | Internal error — the response says only that; the details are in the logs |

All errors are JSON: `{ "error": "conflict", "message": "…" }`.

## Notes

- Secrets are never returned by any endpoint; a source only reports `hasSecret`.
- `POST /api/projects/:id/reindex` is safe to call often: indexing is incremental.
- The API is bound to the same port as the dashboard and the MCP endpoints, so anything that can reach
  one can reach the others — set `ADMIN_TOKEN` accordingly ([Security](Security)).
