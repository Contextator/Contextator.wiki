# Dashboard Tour

The dashboard at **http://localhost:3444/** is where everything is managed. It is a plain web page —
no login unless you set `ADMIN_TOKEN`, no build step, and it polls so you can watch indexing happen.

---

## Top bar

The status pills tell you whether the server is healthy before you look at anything else:

| Pill | Meaning |
|------|---------|
| **Database up / down** | The embedded PostgreSQL is reachable |
| **Model ready / loading** | The embedding model is loaded. On a first start this says *loading* while it downloads — indexing and search do not work until it is ready |
| `local · Xenova/paraphrase-… · 384d` | The embedding provider, model and vector dimensions currently in use |
| `n open sessions` | MCP clients connected right now |
| `v0.1.0` | The running version |

## Project list (left)

Every project with its live status: `idle`, `indexing`, `queued` or `error`. Each row shows the number
of sources, the document and chunk counts and when it was last indexed. While a project indexes, the
row grows a progress bar with the current phase, files done and chunks embedded. A queued project tells
you which project it is waiting for.

- **Filter projects** — type to narrow the list.
- **New project** (or press `n`) — opens the creation dialog.

## Project detail (right)

### Header
The project name, its status, and the **MCP URL** with a copy button — this is the string you paste into
your agent's configuration. Next to it, the names of the project's sources.

Three actions:

| Button | What it does |
|--------|--------------|
| **Re-index** | Queues an incremental run: sync every source, re-embed only what changed |
| **Force re-index** | Drops every chunk of the project and rebuilds from scratch |
| **Delete** | Removes the project, its documents, chunks and files. Click twice to confirm |

While a run is in progress a callout shows the phase, the progress bar, how many files were unchanged
and how many chunks were embedded. If the last run failed, a red callout shows the error verbatim.

### Statistics
Documents (and across how many sources), chunks, when it was last indexed (with what that run changed),
and the embedding model. If the project was indexed with a different model than the server now runs,
a warning appears here and search is refused until you re-index.

### Document sources
One row per source: its mount name, where it comes from, its content type, document count, when it last
synced, and its own status. Each row carries:

| Action | Available for | What it does |
|--------|---------------|--------------|
| **Test** | git, Notion | Checks the connection without indexing anything |
| **Sync** | all | Queues an index run (every source syncs at the start of one) |
| **Edit** / **Files** | all | Opens the source dialog; for uploads, lists and manages the stored files |
| **Delete** | all | Removes the source, its documents and its files. Click twice to confirm |

**Add source** opens a dialog with one tab per kind — Local directory, Git repository, Upload files,
Obsidian vault, Notion. See [Document Sources](Document-Sources).

### Connect an agent
Copy-paste snippets for Claude Code, Cursor, Claude Desktop and legacy SSE clients, filled in with this
project's real URL. See [Connecting AI Clients](Connecting-AI-Clients).

### Tools exposed to the agent
A reminder of the three tools every project publishes: `search_docs`, `list_topics`, `read_document`.
See [MCP Tools](MCP-Tools).

### Index runs
The recent run history, newest first: when, incremental or force, what changed
(`12 unchanged · 3 updated · 1 removed`), and how long it took. Failed runs show their error. This
survives restarts, unlike the live progress view.

---

## Keyboard and small conveniences

- `n` opens **New project** (when no dialog is open).
- `Esc` closes a dialog.
- The selected project is in the URL hash (`#/my-project`), so you can bookmark or share a link to it.
- Destructive buttons require a second click, and the confirmation expires after a few seconds.
- Copy buttons fall back to a manual selection if the browser blocks the clipboard on a plain-HTTP LAN
  address.

## Footer

Every page of the dashboard ends with the same two-part footer. On the left, the copyright line with the
running version: *Copyright © 2026 Contextator v0.1.0 is a Tunedness production.* On the right, five
pages that open as ordinary URLs and need no admin token:

| Page | What it is |
|------|-----------|
| [`/about`](http://localhost:3444/about) | What Contextator is, how it works, and who builds it |
| [`/privacy`](http://localhost:3444/privacy) | What your installation stores, and the outbound calls the software can make |
| [`/cookies`](http://localhost:3444/cookies) | There are none; the one value kept in your browser is the admin token |
| [`/terms`](http://localhost:3444/terms) | Warranty disclaimer and what running an instance makes you responsible for |
| [`/license`](http://localhost:3444/license) | The AGPL in short, the full text at `/license.txt`, and the third-party components |

They are public on purpose: a legal notice only the operator can read is not a notice. They expose no
project data and reach neither the database nor the API.

## If a token is required

When the server runs with `ADMIN_TOKEN` set, the dashboard shows a lock screen once and stores the
token in that browser only. The health pills stay visible behind it. If the token is rejected, the
screen says so — check `ADMIN_TOKEN` on the server. The MCP endpoints are unaffected by this token.
