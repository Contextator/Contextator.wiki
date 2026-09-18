# Quick Start

From nothing to an agent answering questions about your documentation. Budget ten minutes, most of
which is the one-time embedding-model download.

**You need:** Docker with Compose, and a folder of Markdown files. That is all — the database ships
inside the container.

---

## 1. Start the server

```bash
git clone https://github.com/Tunedness/Contextator.git contextator && cd contextator
cp .env.example .env
docker compose up -d
docker compose logs -f          # wait for "embedding model ready"
```

The first start does two slow things once: it initialises the database, and it downloads the embedding
model (~470 MB by default; see [Embedding Models](Embedding-Models) for the smaller option). Both are
stored in Docker volumes, so every later start takes seconds.

By default the folder `./docs` is mounted read-only into the container at `/docs`, and it contains a
small demo. To use your own documentation instead, set it in `.env` before starting:

```bash
DOCS_HOST_PATH=/path/to/your/docs
```

## 2. Create a project

Open **http://localhost:3444/** and press **New project** (or just type `n`).

| Field | What to enter |
|-------|---------------|
| **Project name** | `demo` — lowercase letters, digits, `-` and `_`. This becomes your URL: `/mcp/demo` |
| **Documentation directory** | `demo` (relative to the allowed root `/docs`, so this means `/docs/demo`) |
| **Index now** | Leave it checked |

Press **Create project**. The project appears in the list and its status moves through
`queued → syncing → embedding → idle`. A few hundred Markdown files take a minute or two on the first
run; later runs only touch what changed.

> Leaving the directory empty is fine too — you can add git repositories, uploads or Notion afterwards
> with **Add source**. See [Document Sources](Document-Sources).

## 3. Connect your agent

Select the project and find the **Connect an agent** panel. It prints a ready-to-paste snippet for each
client. For Claude Code:

```bash
claude mcp add --transport http demo-docs http://localhost:3444/mcp/demo
```

For Cursor, put this in `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (per repository):

```json
{ "mcpServers": { "demo-docs": { "url": "http://localhost:3444/mcp/demo" } } }
```

Claude Desktop needs a stdio bridge; the snippet is on the [Connecting AI Clients](Connecting-AI-Clients)
page along with everything else.

## 4. Ask a question

Ask your agent something your documentation answers:

> *How do I re-index a project?*

The agent calls `search_docs`, gets back the most relevant excerpts with their file paths and heading
breadcrumbs, and answers from them. If it needs the whole file it calls `read_document`. If it wants to
know what exists at all, it calls `list_topics`. You do not have to tell it which tool to use — the
server describes itself.

You can verify the endpoint without an agent at all:

```bash
npm install && npm run smoke -- http://localhost:3444/mcp/demo "how do I re-index"
```

---

## What next

- **Add more documentation.** A project can hold several sources at once — see
  [Document Sources](Document-Sources).
- **Keep it in sync automatically.** A push webhook re-indexes the moment someone merges:
  [Push Webhooks](Push-Webhooks).
- **Lock down the dashboard.** If anyone else can reach the port, set `ADMIN_TOKEN` —
  see [Security](Security).
- **Tune retrieval.** With the local model, `CHUNK_MAX_TOKENS=250` usually retrieves slightly better
  than the default; see [Indexing](Indexing).
