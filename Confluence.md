# Confluence

A **Confluence** source indexes the pages of a Confluence Cloud site or a Confluence Data Center
instance — every space the account can
read, or exactly the spaces you name — rendering each page from Confluence's storage format to
Markdown.

| | |
|---|---|
| Speaks | **Confluence Cloud** (`https://<site>.atlassian.net/wiki`) or **Confluence Data Center 7.9 and later** (`<base URL>/rest/api`). Not Confluence Server |
| Authenticates with | Cloud: an Atlassian account e-mail and an [API token](https://id.atlassian.com/manage-profile/security/api-tokens), over HTTP Basic. Data Center: a personal access token, as a bearer |
| Kept in sync by | The Confluence REST API, re-rendering only pages whose version number changed; on Data Center, optionally a signed webhook |
| May connect to | Public addresses, and private ones only for hosts in `CONFLUENCE_ALLOWED_HOSTS` — see [below](#a-data-center-on-the-internal-network) |
| Indexed as | `<name>/<space>/<parent page>/<page>.md`, nested the way the wiki is |
| Ceiling | 5 000 pages per source |

---

## Adding one

**Add source → Confluence** on a project. Alongside the common fields — see
[Document Sources](Document-Sources) — it asks for:

| Field | Notes |
|-------|-------|
| **Deployment** | *Confluence Cloud* or *Confluence Data Center 7.9 or later*. It is not detected: the two authenticate differently, and a wrong guess would send the credential the wrong way |
| **Site URL** | Cloud: with its `/wiki` path, e.g. `https://acme.atlassian.net/wiki`. Data Center: the address your users open, **with its context path** if it has one, e.g. `https://intranet.example.com/confluence` |
| **Account e-mail** | Cloud only: the Atlassian account the API token belongs to |
| **API token** / **Personal access token** | Cloud: an API token. Data Center: a personal access token. Stored encrypted with `SECRET_KEY`; never shown again and never returned by the API |
| **Spaces** | Space keys, one per line (`ENG`, `OPS`). Leave it empty to index every space the account can read |

**Test connection** checks the site, the credential and the scope without indexing anything. Use it
before saving.

The account's own permissions are the outer boundary either way: this product never sees a page the
account cannot.

## Cloud or Data Center

- **Cloud** is the REST API under `https://<site>.atlassian.net/wiki`, with an e-mail and an API token.
- **Data Center 7.9 and later** is the REST API under `<base URL>/rest/api`, with a personal access
  token sent as a bearer. Before any credential is sent, the server's version is read from its anonymous
  application manifest; an older release, a version that cannot be read, or a server that is not
  Confluence is refused **with the version named**, on **Test connection** and on sync.
- **Confluence Server**, the product line before Data Center, is not supported. If that is what you run,
  export the space and add it as an [Upload](Upload-Source) source.

## A Data Center on the internal network

The base URL is typed by an editor and the server connects to it carrying the source's token, so where a
Confluence source may connect is bounded (ADR-0088):

- **Always refused:** loopback, link-local — the cloud metadata address `169.254.169.254` included —
  unspecified and multicast addresses, IPv4-mapped IPv6 forms of them too.
- **Refused unless allowed:** private addresses — `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`,
  `fc00::/7`.

**If your Data Center resolves to a private address, list its host in `CONFLUENCE_ALLOWED_HOSTS`** and
restart:

```
CONFLUENCE_ALLOWED_HOSTS=wiki.corp.example
```

The check runs on the address the connection actually uses — after DNS, and again on every redirect — so
neither a public-looking name that resolves inward nor a redirect to an internal address gets past it.
A refusal names the rule on the source's row and in the Test message, for example:

```
refused: `wiki.corp.example` resolves to a private address; list `wiki.corp.example` in CONFLUENCE_ALLOWED_HOSTS to allow it
```

and no request — and so no token — is sent. An address is named in the message only when it was written
as one; what an internal name resolves to is not shown. The list lifts only the private rule, and only
for the names on it; there is no switch that turns the check off. See [Configuration](Configuration).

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

On **Data Center**, a signed webhook can start a sync as soon as a page changes — see
[Push Webhooks](Push-Webhooks#confluence-data-center). It complements the sync interval; it does not
replace it. Confluence Cloud cannot send one without a Forge or Connect app, so there the sync interval
is how a source stays fresh — see [Indexing](Indexing).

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
- [Push Webhooks](Push-Webhooks) — the Data Center webhook
- [Security](Security) — how source credentials are stored, and where a source may connect
