# Confluence

A **Confluence** source indexes the pages of a Confluence Cloud site — every space the account can
read, or exactly the spaces you name — rendering each page from Confluence's storage format to
Markdown.

| | |
|---|---|
| Speaks | **Confluence Cloud only**, the REST API under `https://<site>.atlassian.net/wiki` |
| Authenticates with | An Atlassian account e-mail and an [API token](https://id.atlassian.com/manage-profile/security/api-tokens), over HTTP Basic |
| Kept in sync by | The Confluence REST API, re-rendering only pages whose version number changed |
| Indexed as | `<name>/<space>/<parent page>/<page>.md`, nested the way the wiki is |
| Ceiling | 5 000 pages per source |

---

## Adding one

**Add source → Confluence** on a project. Alongside the common fields — see
[Document Sources](Document-Sources) — it asks for:

| Field | Notes |
|-------|-------|
| **Site URL** | With its `/wiki` path, e.g. `https://acme.atlassian.net/wiki` |
| **E-mail** | The Atlassian account the API token belongs to |
| **API token** | Stored encrypted with `SECRET_KEY`. It is never shown again and never returned by the API |
| **Spaces** | Space keys, one per line (`ENG`, `OPS`). Leave it empty to index every space the account can read |

**Test connection** checks the site, the credential and the scope without indexing anything. Use it
before saving.

The account's own permissions are the outer boundary either way: this product never sees a page the
account cannot.

## Cloud, and not Data Center

**Confluence Data Center and Server are not supported.** They publish a different API at a different
base path and authenticate with a personal access token as a bearer. Nothing here inspects your URL and
rejects a Data Center site — you would get a `404` from the API, reported verbatim by **Test
connection** — so the limit is written down rather than discovered.

If that is what you run, the honest workaround today is to **export the space and add it as an
[Upload](Upload-Source) source**.

## What a page becomes

Confluence's storage format is XHTML plus Confluence's own `ac:` and `ri:` namespaces. It goes through
the same HTML→Markdown transform `.html` files do — see [Content Types](Content-Types) — so tables,
code blocks, task lists and admonitions survive as structure.

- **Macros are unwrapped.** The prose inside an expand or a panel is indexed; the macro's own
  configuration is not.
- **Admonitions keep the word that made them admonitions**, so a note still reads as a note.
- **Code blocks survive.** They live inside `<![CDATA[…]]>`, which an ordinary HTML parser drops on the
  floor; that is handled before the transform runs rather than after.

## How it stays fresh

A scheduled consideration of a Confluence source is **one HTTPS request**: one CQL search over exactly
the spaces the run indexes, which reports how many pages there are and when the newest was touched. If
neither number moved, nothing is fetched.

- A sync that finds nothing changed is one listing request per fifty pages.
- A sync that finds one page changed is that, plus one body read.
- A first full pull is one listing per fifty pages plus one body read per page.

What the pair of numbers cannot see is an edit and a deletion inside one interval that happen to leave
both where they were. The answer to that is **Sync now**.

There is **no Confluence webhook yet**. The sync interval is how a Confluence source stays fresh — see
[Indexing](Indexing).

## Limits worth knowing before you point it at a large wiki

- **One source indexes at most 5 000 pages.** A larger wiki is indexed up to the ceiling and the run
  says so, in those words, on the source's row. Split it across several sources by naming fewer spaces
  on each; the scheduled check reports the space's real total beside the number indexed.
- **If one of several named spaces stops answering, nothing is deleted.** A renamed space key, or a
  permission withdrawn from the account, reads to the API as a space with no pages rather than as an
  error — so a configured space that held documents a moment ago and offers none now **fails the sync**,
  naming the space, instead of quietly deleting its documents. With **Spaces** left empty there is no
  list of what should be there and that check cannot be made; name your spaces if you want it.
- **A page that cannot be rendered is a complaint, not a failed sync.** A request that failed is a
  failed sync. The two are kept apart so a rate-limited first pull cannot report success over a third of
  a missing wiki.

## See also

- [Document Sources](Document-Sources) — the mount name, syncing and failure behaviour common to every source
- [Content Types](Content-Types) — the HTML→Markdown transform this source reuses
- [Security](Security) — how source credentials are stored
