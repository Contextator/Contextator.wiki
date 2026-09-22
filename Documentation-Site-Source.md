# Documentation Site Source

Index a documentation site that is already published on the web. Contextator reads the site the way a
search engine would — fetching pages over HTTP, converting them to Markdown and indexing them — so a
product whose documentation you do not own, or whose repository you do not have, is still searchable
next to your own.

This is the only source type that reaches a host nobody here has an account with. That is why five
ceilings are enforced on every run rather than offered as advice, and why `robots.txt` is obeyed by
default.

---

## Adding one

**Add source → Documentation site**

| Field | Example | Notes |
|-------|---------|-------|
| **Name** | `example-docs` | The mount prefix. Immutable |
| **Entry point** | `https://docs.example.com/sitemap.xml` | A `sitemap.xml`, an `llms.txt`, or the page a crawl starts from |
| **Entry format** | *Detect from the document* | Detection is the default. Set it by hand when detection refuses |
| **File types** | `.html`, `.md`, `.txt` | The driver writes whatever the site served, so all three are on by default |

Press **Test connection** before saving. This source type stores no credential, so the question the
button answers is the one that matters here: does that entry point actually hold anything?

## The three entry formats

| Entry point | What it means |
|-------------|---------------|
| **`sitemap.xml`** | Every URL the sitemap lists. A `<sitemapindex>` is followed into the sitemaps it names |
| **`llms.txt`** | The Markdown links in the file are the pages |
| **A single page URL** | Crawled from that page, staying **on that host and at or below that path** |

The crawl's second half is what keeps a documentation source from becoming a web crawl: an entry point
of `https://acme.example/docs/` means the documentation, not the blog and not the pricing page. The
scheme is not compared, so a site that links to itself over `http` from an `https` page is still one
site.

**Detection reads the document, not the URL.** A file called `sitemap.xml` that is really a landing
page is a landing page. When the entry point is not recognisably any of the three, the source
**refuses and names the Entry format field** rather than guessing — guessing produces a source that
indexes one page, or none, and reports success. Set *Entry format* by hand in that case.

## Public pages only — there is no login

No credential is stored on this source type at all. A documentation site behind SSO, a customer portal,
a staging site behind basic auth: none of them is in scope. Half a login flow would be a connector that
fails in a way nobody can diagnose, so it is not offered.

## No headless browser, and no blank documents either

A page a browser renders from JavaScript serves `<div id="root"></div>` to everything that is not a
browser. Such a page is **refused by name on the source's row** — *no text outside its scripts and
styles* — rather than indexed as a document that exists, matches nothing and reads as empty.

## The five ceilings

All five are instance settings, the same for every web source on the installation. Three of them are
counts a run can reach — pages, depth and the time budget — and reaching one **stops the run and says
which** on the source's row, because a site that looks indexed and is two thirds indexed answers "not in
the documentation" about pages that exist. The other two are not reached but obeyed throughout: the
delay paces every request, and `robots.txt` decides which URLs are requested at all.

| Setting | Default | What it bounds |
|---------|---------|----------------|
| `WEB_MAX_PAGES` | `1000` | Pages one source **fetches** in a run; also how many nested sitemaps it may read |
| `WEB_MAX_DEPTH` | `10` | Links followed from the entry point; also how deep a `<sitemapindex>` tree is followed |
| `WEB_REQUEST_DELAY_MS` | `500` | Minimum gap between two requests. Requests are never concurrent |
| `WEB_CRAWL_BUDGET_MS` | `900000` (15 min) | Total time one run may spend fetching |
| `WEB_RESPECT_ROBOTS` | `1` | Whether `robots.txt` is read and obeyed |

**`WEB_MAX_PAGES` counts pages fetched, not pages indexed**, and the difference is the point of the
setting. A page that was refused — a JavaScript shell with no text in it, a 404 from a stale sitemap, a
connection that failed — was still served by somebody's web server. Counting only what was kept would
mean the worse a site behaves the less the ceiling bounds it. A URL that was never requested is never
charged: one `robots.txt` disallowed, or one on another host, is a decision taken before anything
leaves the server.

The same number also bounds **how many nested sitemaps** one run may read. `WEB_MAX_DEPTH` bounds how
deep a `<sitemapindex>` tree goes and nothing bounded how wide, so an index naming fifty thousand
children would be fifty thousand requests before a single page URL existed for the page ceiling to
charge. A source allowed to fetch *n* pages may read at most *n* listings to find them.

`WEB_MAX_DEPTH` applies to the two shapes that have a depth: a crawl from a single start URL, walked
breadth-first, and the nesting of a `<sitemapindex>`. A flat `sitemap.xml` or `llms.txt` is a list, not
a tree, and is bounded by its own length and by `WEB_MAX_PAGES`.

`WEB_CRAWL_BUDGET_MS` is the only ceiling that is a clock rather than a count, because a count cannot
bound one: a thousand pages behind a server that answers in forty seconds each is eleven hours. It also
bounds a single hung request — the per-request timeout is the smaller of 30 seconds and whatever is
left of the budget.

Raise nothing before narrowing the source. Pointing it at a smaller part of the site, or splitting it
across several sources, is the better answer to a ceiling that was reached.

## `robots.txt`

Obeyed by default, and obeying it is what makes this a crawler you can run without asking first.

- A `Crawl-delay` in the site's `robots.txt` **raises** the pacing when it asks for more than
  `WEB_REQUEST_DELAY_MS`. It never lowers it, and `Crawl-delay: 0` is not permission to go faster.
- A `robots.txt` that **cannot be read at all** — a 5xx, a connection error — fails the sync rather
  than being treated as permission.
- A **404 is permission**: a site with no `robots.txt` has disallowed nothing.
- `WEB_RESPECT_ROBOTS=0` exists for one case, an operator crawling their own staging site that
  disallows everything to keep it out of search engines. Set it to `0` only for a site that is yours.

## How a URL becomes a path

The URL's shape is kept, because the path is what an agent is shown in a search result:

```
https://docs.example.com/guide/install        →  example-docs/guide/install.html
https://docs.example.com/guide/               →  example-docs/guide/index.html
https://docs.example.com/guide/install.md     →  example-docs/guide/install.md
https://docs.example.com/search?lang=tr       →  example-docs/search--168ffacb.html
```

**The content type decides the extension, not the URL.** The same path served as HTML is `.html`, and
served as Markdown — which is what an `llms.txt` site publishes beside each page — is `.md`. The one tie
is `text/plain`, which is what most static hosts serve a `.md` file as, and that tie is broken on the
URL's own suffix: a `text/plain` response at a URL ending in `.md`, `.markdown` or `.mdx` is written as
`.md`, anything else as `.txt`. A content type that is none of these — `application/octet-stream`, say —
is not a page this source can read, and it is refused by name rather than guessed at.

A query string becomes eight characters of hash on the end rather than part of the name, because `?v=2`
and `?lang=tr` are different pages that need different files and no ordering of a query's parameters is
stable enough to put in a file name.

## Keeping it fresh

Only a `sitemap.xml` can be checked for freshness **without walking the site**, and that check costs
two requests: `robots.txt`, then the sitemap. What it compares is the newest `<lastmod>` the sitemap
states, beside the number of entries — so a sitemap that carries no `<lastmod>` at all has nothing to
compare and the site is re-fetched like any other. An `llms.txt` source and a crawl source have no
equivalent either and re-fetch on every run. A sitemap that dates its entries is the cheapest shape to
point a source at.

`robots.txt` is deliberately **not cached** between runs or between checks. A site that adds a
`Disallow` would otherwise keep being crawled under rules that were read once and kept, which is the
wrong way round for a file whose whole purpose is to be re-read.

## Common problems

| Symptom | Cause and fix |
|---------|---------------|
| The source refuses and names **Entry format** | Detection could not tell what the entry point is — a sitemap that redirects to a landing page, an `llms.txt` served as HTML. Set the format by hand |
| Pages refused as having *no text outside its scripts and styles* | The site renders from JavaScript. There is no headless browser; look for a `sitemap.xml` or an `llms.txt` that points at server-rendered pages, or index the documentation's repository as a [Git Repository Source](Git-Repository-Source) instead |
| The run stopped at a ceiling | The row names which one — pages, depth or the time budget. Narrow the entry point or split the site across sources before raising the setting |
| The sync failed on `robots.txt` | It could not be read at all (5xx or a connection error), which is not treated as permission. A 404 would have been fine |
| Pages refused as *served as …, which is not a page this source can read* | The host sends a content type this source does not read — `application/octet-stream` on a `.md` file is the common one. Only HTML, Markdown and plain text are read; fix the host's content type, or point the source at the HTML pages instead |
| *…yielded no page this source could index, but it already holds N document(s). Refusing to delete them* | The run indexed nothing while the source already had documents — a sitemap a CDN briefly answered with a landing page, a renamed `llms.txt`. The sync **fails and keeps the documents** rather than deleting them as gone. Check the entry point, then **Sync** again |
| Nothing is indexed and `robots.txt` disallows everything | A staging site that hides from search engines. If the site is yours, `WEB_RESPECT_ROBOTS=0` is the one case that setting exists for |
| A page behind a login is missing | Public pages only; no credential is stored on this source type. Export the documentation and add it as an [Upload Source](Upload-Source) |

## Notes and limits

- One entry point per source. To index two sections under different rules, add two sources with
  different names.
- Requests are serial — the driver never has two in flight — so a large site is paced, not parallel.
- The five ceilings are instance-wide (`WEB_*` in `.env`, see [Configuration](Configuration)); they are
  not per-source settings.
- Nothing is ever written to the site. Contextator only ever fetches.
