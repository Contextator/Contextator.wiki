# Document Sources

A project's documentation rarely lives in one place. A **source** is one of those places, and a project
can have as many as it needs — they are merged into a single searchable endpoint.

| Type | What it is | Kept in sync by | Page |
|------|-----------|-----------------|------|
| **Local directory** | A folder mounted on the server, scanned in place. Nothing is copied | Reading it at index time | [Local Directory Source](Local-Directory-Source) |
| **Git repository** | A shallow checkout of one branch, optionally just one subdirectory | `git fetch` at the start of every run, or a push webhook | [Git Repository Source](Git-Repository-Source) |
| **Upload** | Files, folders and archives (`.zip`, `.tar.gz`, `.rar`) unpacked on the server | Nothing to sync — you upload again when it changes | [Upload Source](Upload-Source) |
| **Notion** | Pages shared with an internal integration, rendered to Markdown | The Notion API, re-rendering only pages that changed | [Notion](Notion) |
| **Confluence** | **Cloud, or Data Center 7.9 and later.** Every page in the chosen spaces — or in every space the account can read — rendered from Confluence's storage format to Markdown, nested the way it is in the wiki | The Confluence REST API, re-rendering only pages whose version number changed; on Data Center, optionally a signed webhook | [Confluence](Confluence) |
| **Documentation site** | A documentation site already published on the web, read over HTTP from a `sitemap.xml`, an `llms.txt` or one start URL | Re-fetching the site; a `sitemap.xml` can be checked for changes in two requests | [Documentation Site Source](Documentation-Site-Source) |

An **Obsidian vault** is a folder of Markdown, so it arrives as a local directory or as an upload —
with one setting flipped. See [Obsidian Vaults](Obsidian-Vaults).

---

## The mount name

Every source has a **name**, and that name is the prefix of every path it contributes:

```
source "handbook"  contains  install.md   →  indexed as  handbook/install.md
source "api-repo"  contains  install.md   →  indexed as  api-repo/install.md
```

This is why two sources can hold the same file name without colliding, and why every search result tells
you which source it came from. It is also why **the name cannot be changed after creation** — every
indexed path and every path an agent has seen contains it. Everything else about a source can be edited.

Names follow the same rule as project names: lowercase letters, digits, `-` and `_`.

## Adding one

**Add source** on a project opens a dialog with a tab per kind. Common fields:

| Field | Notes |
|-------|-------|
| **Name** | The mount prefix. Immutable |
| **Label** | Free text shown in the list. Optional, changeable |
| **Content type** | `Plain Markdown / text`, `Obsidian vault`, `Notion export` or `OpenAPI / Swagger` — see [Content Types](Content-Types) |
| **File types** | Which extensions to index: `.md` and `.mdx` by default, optionally `.txt`, `.html`/`.htm`, `.csv`, `.docx` and `.pdf` |
| **Language** | Optional. The language the source's prose is written in, so the keyword half of search stems it. Left unset the words are indexed as written, which is what reference material wants. `list_topics` reports it when it is set. Changing it re-indexes the source |
| **Index now** | Queue a run as soon as the source is saved |

Git, Notion, Confluence and documentation-site sources also have a **Test connection** button that
checks reachability — and, where there is one, the credential — without indexing anything. Use it
before saving.

## How sources are synced

Every source is synced **at the start of every index run**, one after another, and then scanned:

1. git sources fetch the branch tip; Notion and Confluence sources pull changed pages;
   documentation-site sources fetch the site's pages; local and upload sources have nothing to fetch.
2. Each source's directory is walked for the file types it selected.
3. Paths are prefixed with the source name and handed to the indexer.

Pressing **Sync** on a single source row queues the same run as **Re-index** in the header — there is
one queue per project, not per source.

## When a source fails

A source that cannot sync **reports on its own row** and the others still index. The project's status
becomes `error` with a summary:

```
2/3 sources synced; notion: API token is invalid
```

Crucially, a source whose content could not be read **at all** keeps the documents it had already
contributed. A revoked Notion share or an unreachable git host makes a source stale, never empty. Fix
the cause and press **Sync** on that row.

## Editing and removing

Changing a setting that alters what the source yields — path, branch, subdirectory, file types, content
type — queues an index run automatically, so a source is never silently stale.

Deleting a source removes its documents, its chunks and the files it materialised. It is refused while
the project is indexing.

## What gets indexed

Only the file types the source selected: `.md` and `.mdx` by default, and optionally `.txt`,
`.html`/`.htm`, `.csv`, `.docx` and `.pdf`. **Everything becomes Markdown on the way in** — the
conversion happens once, at the edge, so the chunker, the embedder and `read_document` all see one
format.

`.yaml`, `.yml` and `.json` are not on that list: they are readable only by the **OpenAPI / Swagger**
content type, and a specification it reads becomes one document *per operation* rather than one
document. See [Content Types](Content-Types).

Always skipped:

- dotfiles and dot-directories (`.git/`, `.obsidian/`, …)
- `node_modules`, `dist`, `build`, `vendor`, `__pycache__`
- symbolic links that point outside the source
- anything matching `IGNORE_GLOBS`

Images, audio, video and other binaries are not indexed. There is no OCR either, so a file that cannot
be converted — a scanned PDF, an encrypted one, a Word file that is all images — is **refused, not
indexed**: the reason naming the file is shown on its source row, and the rest of the source indexes
normally.
