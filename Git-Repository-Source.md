# Git Repository Source

This page moved to the Contextator website: **[Git Repository Source](https://contextator.com/en/docs/git-repository-source/)**.

Indexing documentation straight from a git repository — private repos, provider tokens, how syncing and push-triggered re-indexing work.

A git server on the internal network must be listed in `GIT_ALLOWED_HOSTS`; from 0.3.1 such a source stops working until it is. See **[A git server on the internal network](https://contextator.com/en/docs/git-repository-source/#a-git-server-on-the-internal-network)**. From 0.3.2, a response from the remote larger than `GIT_MAX_PACK_BYTES` (256 MiB by default) fails the sync with an error that names this setting. See **[How large a response may be](https://contextator.com/en/docs/git-repository-source/#how-large-a-response-may-be)**.

The wiki no longer duplicates this content — the site page above is the current, maintained version.
