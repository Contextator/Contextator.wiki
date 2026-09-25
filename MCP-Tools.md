# MCP Tools

Every project publishes the same three tools, scoped to its own documents. They are read-only: an agent
can search and read, never write.

When a client connects, the server also sends **instructions** naming the project, how many documents and
chunks it holds, and when to use which tool — which is why you can simply ask a question instead of
telling the agent which tool to call.

---

## `search_docs`

Hybrid search over the project's chunks: meaning and exact wording are searched at once and fused by
rank, so `HALYARD_DISPATCH_TIMEOUT` finds its page as readily as a question does.

| Argument | Type | Default |
|----------|------|---------|
| `query` | string (1–2000 characters) | required |
| `limit` | integer 1–20 | 5 |
| `source` | string (≤64 characters) — one source name, the first segment of the paths `list_topics` shows | every source |
| `path_prefix` | string (≤512 characters) — e.g. `handbook/operations` | the whole project |
| `version` | string (1–64 characters) — an exact release label as the project set it, e.g. `v3` | every version |

The last three narrow the search and are all optional; omitting them searches everything, as it always
did. An unknown `source` or `version` is answered with the ones this project actually has, never with an
empty page — there is no ordering and no `latest`. A `path_prefix` that is not usable is answered the
same way, with an example.

Returns ranked excerpts, each with its file path, heading breadcrumb and similarity score:

```
Found 3 results for "how do I rotate the signing key" in project "handbook":

### 1. runbooks/keys.md — Runbooks > Signing keys > Rotation (score 0.871)
Rotate the signing key by generating a new pair with `keytool`, publishing the public
half to the JWKS endpoint, and keeping the previous key active for 24 hours…

### 2. security/policy.md — Security > Key material (score 0.842)
…
```

Because the breadcrumb is part of what gets embedded, a question phrased like a heading tends to find
the right section directly.

**Special answers instead of results:**

- The project has nothing indexed yet → a message saying so, and to index it.
- The project was indexed with a different embedding model → an error asking you to re-index, rather
  than confidently wrong matches.
- Nothing clears the relevance floor — the project's own if a manager set one, else the server's, a
  cosine similarity of `0.82` by default → *no good match*, naming whose floor it was, and a pointer at
  `list_topics`, rather than the least bad hit it found. See [Embedding Models](Embedding-Models) for
  what the numbers mean.

## `list_topics`

| Argument | Type | Default |
|----------|------|---------|
| `cursor` | string (≤2048 characters) — the `next_cursor` a previous listing ended with | start at the beginning |
| `limit` | integer 1–1000 — documents per page | 200 |

Returns the project's documents grouped by source and directory:

```
Project "handbook": 84 documents, 412 chunks
Sources (the first path segment): policies (local), api (git: API reference, language: english), notion (notion)

policies/ — 12 documents, 61 chunks
  • policies/onboarding.md — Onboarding (9 chunks)
  • policies/travel.md — Travel policy (4 chunks)

api/reference/ — 31 documents, 180 chunks
  • api/reference/auth.md — Authentication (12 chunks)
  …
```

Useful to an agent that wants to know what exists before searching, and to you when you want to check
what was actually indexed.

**It is paginated, not truncated.** One call returns 200 documents unless `limit` says otherwise (at
most 1 000); when more remain the answer ends with a `next_cursor` value to pass back as `cursor` for
the following page. A cursor this tool did not issue is refused by name rather than silently restarted.

A source's `language` appears only when one is set on that source (the **Language** field of the source
form — see [Document Sources](Document-Sources)). It is how an agent finds out which language to write a
query in on a multi-language project; see *Ask in the documentation's language* below.

## `read_document`

| Argument | Type | Default |
|----------|------|---------|
| `path` | string (1–1024 characters) — exactly as shown by `search_docs` or `list_topics` | required |
| `heading` | string (≤512 characters) — a heading breadcrumb out of a search result, e.g. `Guide > Install > Docker` | the whole document |
| `from`, `to` | integer — a chunk range, 0-based and inclusive | the whole document |
| `max_tokens` | integer 200–20000 | 4000 |

Returns the full Markdown of one file:

```
File: api/reference/auth.md
Title: Authentication

---

# Authentication
…
```

Pass `heading` with a breadcrumb from a search result to read only that section and the subsections
under it, or `from`/`to` for a chunk range — either is far cheaper than a whole page.

Only paths that were **indexed for that project** are served — never an arbitrary filesystem path. The
file is served from the database rather than the disk, so it still reads after the file moved. Output is
capped at `max_tokens`, and the note says where it cut and how to ask for the rest.

---

## Structured output

**Off unless the operator turns it on.** `MCP_STRUCTURED_OUTPUT=1` has each tool declare an `outputSchema`
and return its answer a second time as `structuredContent` — the same results, status and fenced text as
fields, for a client that wants to read them rather than parse prose. The text answer is identical either
way. It is off by default because Claude Code, when a result carries `structuredContent`, hands its model
that and drops the text
([anthropics/claude-code#55677](https://github.com/anthropics/claude-code/issues/55677),
[#79944](https://github.com/anthropics/claude-code/issues/79944)), so the guidance written into each answer
would reach it only as a JSON field. Off, every tool definition and every answer is byte for byte what it
was before the setting existed. Independently of it, every project's indexed documents are also MCP
resources (`contextator://<project>/<source>/<path>`), listed and read behind the same auth and never
beyond what `read_document` can reach.

---

## Paths and sources

Every path begins with the name of the source it came from:

```
handbook/install.md      ← source "handbook"
api-repo/install.md      ← source "api-repo"
```

That is what tells you where an answer came from, and what lets two sources hold the same file name.
See [Document Sources](Document-Sources).

## Getting better answers

- **Ask questions, not keywords.** The search is semantic; a full question carries more signal than two
  words.
- **Ask in the documentation's language.** The default model covers 100, so one project can
  hold documentation in several of them — but a question mostly will not cross the boundary between two:
  a Turkish question finds a Turkish page and an English question finds an English one. That is a
  property of the embedding model rather than a setting you can turn on, and it is not being fixed. The
  server tells the caller what it can: `list_topics` names a source's language when one is set, and the
  instructions sent at connect time direct the agent to write its query in the language it expects the
  answer from. Keeping each language in its own source, and telling the agent which source to search,
  works better than expecting the model to bridge the two.
- **Raise `limit`** when a topic is spread over many files — an agent can ask for up to 20 excerpts.
- **Structure your documentation with headings.** Chunks are cut at headings and carry their breadcrumb,
  so good headings directly improve retrieval.
- **Keep unrelated bodies of knowledge in separate projects.** Precision drops when one endpoint mixes
  a handbook, an API reference and a journal.
- **Tell the agent to cite the file path.** The server already asks it to; it is worth reinforcing in
  your own prompt.

## What the tools cannot do

- Write, edit or delete anything.
- See another project's documents.
- Read files that were not indexed.
- Trigger an index run. Indexing is an operator action — dashboard, API or webhook.
