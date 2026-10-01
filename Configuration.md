# Configuration

This page moved to the Contextator website: **[Configuration](https://contextator.com/en/docs/configuration/)**.

Every environment variable Contextator reads — server, accounts and sessions, database, storage, documents, uploads, embeddings, search and ranking, sync, observability and chunking — plus running behind a reverse proxy.

Scheduled syncing is configured under **[Sync](https://contextator.com/en/docs/configuration/#sync)**, including `SYNC_MAX_SKIP_HOURS`: the longest a scheduled source may be skipped as "unchanged" before it is synced anyway (24 hours by default, `0` turns the bound off).

The wiki no longer duplicates this content — the site page above is the current, maintained version.
