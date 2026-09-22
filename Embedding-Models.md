# Embedding Models

An embedding model turns text into a vector so that similar meanings land close together. Contextator
runs one **locally on your CPU** by default — no API key, no account, nothing leaving the machine — and
can use OpenAI instead if you prefer.

---

## The default

| | |
|---|---|
| Model | `Xenova/paraphrase-multilingual-MiniLM-L12-v2` |
| Dimensions | 384 |
| Languages | Many, including Turkish. A question mostly will not cross the boundary between two, so ask in the language of the page that answers it |
| Download | ~470 MB once (`fp32`), cached in a Docker volume |
| Runs on | CPU. No GPU is used or needed |

### Smaller and faster options

```bash
EMBEDDING_DTYPE=q8                       # same model, ~120 MB, quantized
```

```bash
EMBEDDING_MODEL=Xenova/all-MiniLM-L6-v2  # English-only, ~90 MB, also 384 dimensions
EMBEDDING_DIMENSIONS=384
```

Any transformers.js feature-extraction model works. `EMBEDDING_DIMENSIONS` **must** match what the model
produces — if it does not, the server tells you the correct number.

## Using OpenAI instead

```bash
EMBEDDING_PROVIDER=openai
OPENAI_API_KEY=sk-…
OPENAI_EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIMENSIONS=1536
RESET_VECTORS=1        # only for the first start after the change — see below
```

Better retrieval on long chunks and a much larger input window, at the cost of an API call per chunk
indexed and per query asked. Your documentation text is sent to OpenAI; if that is not acceptable, stay
local.

---

## Changing the model

### Same dimensions (e.g. between the two MiniLM models)

1. Change `EMBEDDING_MODEL`.
2. Restart.
3. Re-index each project.

Contextator records which model indexed each project. When the server's model differs, the next run is
automatically a **full** re-index, and `search_docs` refuses to search that project until then — with a
message saying exactly that, rather than returning confidently wrong results.

### Different dimensions (e.g. moving to OpenAI's 1536)

The vector column's width is fixed when the database is created, so this is a one-time destructive step:

1. Set the provider, key and `EMBEDDING_DIMENSIONS`.
2. Start **once** with `RESET_VECTORS=1`. Every chunk and document is dropped and the column is re-typed.
3. Remove `RESET_VECTORS` (or set it back to `0`).
4. Re-index every project.

Without the flag, the server refuses to start and prints this instruction:

```
The database was created with EMBEDDING_DIMENSIONS=384 but the current config says 1536.
Either set EMBEDDING_DIMENSIONS=384, or start once with RESET_VECTORS=1
(drops every indexed chunk; all projects must be re-indexed), or wipe the pgdata volume.
```

---

## How search actually works

1. Your question is embedded with the same model that indexed the documents.
2. PostgreSQL finds the nearest chunks by cosine similarity, using an HNSW index, scoped to that project.
3. The top matches are returned with their file path, heading breadcrumb and score.

Scores are cosine similarities: higher is better, and values in the 0.4–0.8 range are typical for a good
match on documentation. They are comparable within one project and one model, and meaningless across
different models.

## Air-gapped installations

The only outbound request a default installation makes is the one-time model download. To remove even
that:

1. Pre-populate the models volume (`/app/.cache/models`) with the model files — for example by running
   once on a connected host and copying the volume.
2. Set `EMBEDDING_OFFLINE=1`.

The server will then never attempt a download, and will fail loudly if the model is missing.

## Performance notes

- Embedding is CPU-bound and is the slow part of indexing; that is why one project is indexed at a time.
- `EMBEDDING_BATCH_SIZE` (default 16) controls how many chunks are embedded per call.
- A query embeds exactly one short text, so search latency is dominated by the database, not the model.
- The model is loaded in the background at startup — the dashboard works while it loads, but indexing
  and search wait for it.
