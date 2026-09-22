# MCP Tools

Every project publishes the same three tools, scoped to its own documents. They are read-only: an agent
can search and read, never write.

When a client connects, the server also sends **instructions** naming the project, how many documents and
chunks it holds, and when to use which tool — which is why you can simply ask a question instead of
telling the agent which tool to call.

---

## `search_docs`

Semantic search over the project's chunks.

| Argument | Type | Default |
|----------|------|---------|
| `query` | string (1–2000 characters) | required |
| `limit` | integer 1–20 | 5 |

Returns ranked excerpts, each with its file path, heading breadcrumb and similarity score:

```
Found 3 results for "how do I rotate the signing key" in project "handbook":

### 1. runbooks/keys.md — Runbooks > Signing keys > Rotation (score 0.612)
Rotate the signing key by generating a new pair with `keytool`, publishing the public
half to the JWKS endpoint, and keeping the previous key active for 24 hours…

### 2. security/policy.md — Security > Key material (score 0.488)
…
```

Because the breadcrumb is part of what gets embedded, a question phrased like a heading tends to find
the right section directly.

**Special answers instead of results:**

- The project has nothing indexed yet → a message saying so, and to index it.
- The project was indexed with a different embedding model → an error asking you to re-index, rather
  than confidently wrong matches.
- No match → a suggestion to rephrase or call `list_topics`.

## `list_topics`

No arguments. Returns everything the project holds, grouped by directory:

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
what was actually indexed. Very large listings are truncated with a note pointing back at `search_docs`.

A source's `language` appears only when one is set on that source (the **Language** field of the source
form — see [Document Sources](Document-Sources)). It is how an agent finds out which language to write a
query in on a multi-language project; see *Ask in the documentation's language* below.

## `read_document`

| Argument | Type |
|----------|------|
| `path` | string — exactly as shown by `search_docs` or `list_topics` |

Returns the full Markdown of one file:

```
File: api/reference/auth.md
Title: Authentication

---

# Authentication
…
```

Only paths that were **indexed for that project** are served — never an arbitrary filesystem path.
Output is capped at 512 KB, with an explicit note when a file is truncated. If the file was deleted from
disk after indexing, the tool says so and asks for a re-index.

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
- **Ask in the documentation's language.** The default model covers many languages, so one project can
  hold documentation in several of them — but a question mostly will not cross the boundary between two:
  a Turkish question finds a Turkish page and an English question finds an English one. That is a
  property of the embedding model rather than a setting you can turn on, and it is not being fixed. The
  server tells the caller what it can: `list_topics` names a source's language when one is set, and the
  instructions sent at connect time direct the agent to write its query in the language it expects the
  answer from. Keeping each language in its own source, and narrowing `search_docs` with `source` or
  `path_prefix`, works better than expecting the model to bridge the two.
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
