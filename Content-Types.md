# Content Types

Documentation exported from another tool is Markdown, but with that tool's own syntax in it. A source's
**content type** (sometimes called its flavor) applies a small transform so an agent reads plain
Markdown.

| Content type | Use it for | What it does |
|--------------|-----------|--------------|
| **Plain Markdown / text** | Everything normal | Nothing |
| **Obsidian vault** | An Obsidian vault, however it arrived | Rewrites `[[wikilinks]]`, callouts and comments — see [Obsidian Vaults](Obsidian-Vaults) |
| **Notion export** | A Notion *Export → Markdown & CSV* zip | Strips the 32-character page id Notion appends to file and folder names, and fixes the links pointing at them |
| **OpenAPI / Swagger** | A source holding API specifications | Reads `.yaml`, `.yml` and `.json` as specifications and turns **one file into one document per operation** |

The transform runs on the way into the chunker. **Your files are never modified** — not the mounted
folder, not the git checkout, not the uploaded tree.

---

## Obsidian

The full table of rewrites is on the [Obsidian Vaults](Obsidian-Vaults) page. In short: every wikilink
form becomes a standard Markdown link, `> [!NOTE]` becomes `> **Note:**` so the callout kind stays
searchable, and `%%comments%%` are removed.

## Notion export

Notion exports name files and folders like this:

```
Getting started 1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d.md
Engineering 9f8e7d6c5b4a39281706f5e4d3c2b1a0/Runbook 0a1b2c3d….md
```

With the **Notion export** content type, the id is removed from every path segment and from the links
that point at those files, so documents read as:

```
Getting started.md
Engineering/Runbook.md
```

For the live API route instead of a zip, see [Notion](Notion).

---

## OpenAPI / Swagger

This is the one content type that does something a transform cannot: it says a file is **not one
document**. A specification becomes one document per `(method, path)` pair, because that is the unit an
agent asks about — nobody searches for "the API", they search for "how do I delete a pet", and a single
4 000-line document that contains the answer three hundred times over retrieves for every question and
answers none of them.

It is also why this is a content type rather than a file type. A `.pdf` is a PDF whatever anyone
believes about it, so it is read by its extension. A `.yaml` is not anything in particular — a CI
config, a Helm values file, a test fixture — so no extension can imply this reader. The operator
choosing this content type is the only thing that can, which is why **`.yaml`, `.yml` and `.json` are
selectable only under it**: a plain source cannot be talked into parsing its lockfile as an API.

Two details worth knowing:

- **Only the structured files expand.** A `README.md` sitting beside the specifications is an ordinary
  Markdown document and stays on the one-file-one-document path.
- **A specification that cannot be parsed is refused by name**, the way an unconvertible `.pdf` is: the
  reason is shown on the source's row and the rest of the source indexes normally.

---

## Changing the content type later

Just edit the source and pick another one. There is a subtlety Contextator handles for you:

Contextator decides what to re-embed by hashing each file's **raw bytes**, before the transform. That
means changing the content type would never reach a file whose bytes did not change. So changing it
**drops that source's stored hashes and queues an index run**, and every file is re-processed with the
new transform.

The practical consequence: changing the content type of a large source costs a full re-embed of it.
Changing anything else does not.

## Picking the right one

- The dashboard's **Obsidian vault** tab selects the Obsidian content type for you.
- A Notion export zip needs **Upload files** with **Notion export** selected — the tab does not imply it.
- **OpenAPI / Swagger** must be chosen deliberately; nothing infers it, and it is what makes `.yaml`,
  `.yml` and `.json` selectable in **File types** at all.
- If in doubt, leave it on **Plain Markdown / text**. The transforms only help when the syntax is
  actually present; they never improve ordinary Markdown.
