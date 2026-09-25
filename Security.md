# Security

Contextator is built for a specific deployment: **a trusted team, on a private network or behind a
reverse proxy.** The dashboard has accounts and roles; the MCP endpoints have one door per project.
Read this page before exposing it anywhere else.

---

## The two things to know

> **A new project's MCP endpoint requires a token, and the port is published on `127.0.0.1` only.**
> A default installation answers on the machine it runs on and nowhere else, and a project created on
> it needs `Authorization: Bearer ctxm_…` or answers `401`.

Both are defaults, and both are yours to move — deliberately, in one place each:

- **`CONTEXTATOR_BIND=0.0.0.0`** in `.env` publishes the port on every interface. Do it with a
  TLS-terminating reverse proxy or a VPN in front — see [Installation](Installation#behind-a-reverse-proxy).
- **MCP access → Open** on a project page makes that project readable by anyone who can reach its
  URL. Then anyone who can reach `/mcp/<project-name>` can search and read every document indexed in
  it — no account, no token. See [Projects](Projects#mcp-access) for the switch and
  [Connecting AI Clients](Connecting-AI-Clients) for the client side.

**Upgrading changes no project you already have.** A project configured **open** stays open, because
the agents configured against it were configured against that answer; what moved is the mode a *new*
project is born in. The upgrade does move the published port, though — see the
[changelog](https://github.com/Contextator/Contextator/blob/main/CHANGELOG.md) if you reach this
instance from another machine.

**A token is a credential for the endpoint, not an account.** It carries no identity and no
per-document rules, so whoever holds it reads everything indexed in that project, and dashboard roles
do not reach `/mcp/*` at all.

So network position still decides most of it. An instance that leaves its projects open is readable by
anyone who can reach it, whatever the dashboard says about who may see what: keep the port private, or
put authentication in front of it.

The dashboard and the admin API are a separate door, and that one is always locked: they require a
personal account. `ADMIN_TOKEN` is not that lock — it is machine access to `/api/*` for scripts — and
neither of them protects `/mcp/*`. A project's own tokens are the only thing that does. See
[Accounts and Permissions](Accounts-and-Permissions).

## Operator checklist

1. **Give each person their own account**, and none to anyone who does not need one. The first is
   created at `/setup` with a one-time code; the rest come from **Users** in the top-right menu. A
   `member` account reaches only the projects you add it to — see
   [Accounts and Permissions](Accounts-and-Permissions). On a plain-HTTP LAN address set
   `AUTH_COOKIE_SECURE=0`, or the browser drops the session cookie and nobody can sign in at all.
2. **Keep `ADMIN_TOKEN` out of browsers**, and unset it if nothing scripted needs the API. It acts with
   root permissions on every endpoint; treat it like a root password.
3. **Set `SECRET_KEY`** to 32+ random characters (`openssl rand -hex 32`) before adding a private git
   repository or a Notion integration. Store it somewhere other than your database backup. Changing it
   later is a four-step rotation rather than an edit — see [Rotating `SECRET_KEY`](#rotating-secret_key)
   below, including what it does to the backups you already have.
4. **Leave the token requirement on** for every project that should not be public — it is where a new
   one starts, and its first token is minted with it and shown once. **New token** on the project page
   mints one more per client. A project you switch to **open** is readable by anyone who can reach its
   URL — see [Projects](Projects#mcp-access).
5. **Leave `CONTEXTATOR_BIND` at `127.0.0.1`** unless something off this machine has to reach the
   server. When it does, keep the port off the public internet or terminate authentication in a
   reverse proxy — including for the projects you deliberately leave open.
6. **Keep `ALLOWED_DOC_ROOTS` narrow.** It is the boundary that decides which directories can be indexed.
7. **Mount documentation read-only** (`:ro`), as the shipped compose file does.
8. **Scope source tokens tightly.** A git token needs read access to the documentation repositories, nothing more.
9. **Do not index secrets.** Everything indexed is readable by every agent that can reach the endpoint —
   and by every holder of that project's MCP tokens, which carry no per-document rules.

## What is protected, and how

| Area | Control |
|------|---------|
| Dashboard and API | A personal account, or `ADMIN_TOKEN` for scripts. Every rule — instance role, per-project membership — is decided server-side from one policy table, so a route is protected the moment it is registered and a button restored in the browser still answers `403`. `/api/health` is exempt, and says less to a caller it does not know |
| Passwords | Salted `scrypt` (`node:crypto`), never logged, never returned, not reversible. An unknown username is refused with the same message, and after the same work, as a wrong password |
| Sign-in attempts | Rate limited per IP address, and per account with a lockout that doubles from `AUTH_LOGIN_WINDOW_MIN` up to an hour |
| Dashboard sessions | A row in the database, not a signed cookie: only a hash of the token is stored, and the cookie is `HttpOnly`, `SameSite=Lax` and `Secure` over HTTPS. Bounded by `AUTH_SESSION_IDLE_MS` and `AUTH_SESSION_TTL_DAYS`, and revocable — changing a password ends that account's other sessions, and disabling, deleting or resetting an account ends all of them |
| Requests that change something | A cookie-authenticated write must come from this site (`Sec-Fetch-Site`, falling back to `Origin`/`Referer`) or it is refused `403`. CORS is deliberately left without credentials, so `ALLOWED_ORIGINS` cannot be used to read the API as a signed-in user |
| Projects you cannot see | A project a member has no access to answers `404`, the same as one that does not exist, so project ids cannot be probed |
| Webhook endpoint | Each git source has its own secret; the provider's signature is verified against the raw body **before** anything is queued. A Confluence source's webhook is off until an editor turns it on, and `X-Hub-Signature` is verified the same way |
| Stored source tokens | Git, Notion and Confluence credentials are encrypted with AES-256-GCM under `SECRET_KEY`; never returned by the API, never shown again. Credentials pasted into a repository URL are stripped before storage |
| Where a Confluence source connects | Its base URL is typed by an editor, so a request may not connect to loopback, link-local (the cloud metadata address included), unspecified or multicast addresses, nor to a private one unless its host is in `CONFLUENCE_ALLOWED_HOSTS`. Checked on the address actually dialled, after DNS and on every redirect; a refusal sends no request and no token (ADR-0088) |
| Filesystem access | Local source directories must resolve inside `ALLOWED_DOC_ROOTS`; `..`, escaping symlinks and non-directories are rejected. Git subdirectories are resolved inside the checkout |
| `read_document` | Serves only paths that were indexed for that project — never an arbitrary filesystem path — capped at `max_tokens` (default 4000) |
| Uploads and archives | Extracted into a scratch directory first, then copied with traversal rejection, dot-directory removal, portable-name checks, an extension filter and entry/size caps against decompression bombs |
| MCP endpoints | Per project: **token required** (what a new project is born as, with its first token minted and shown once), **open**, or **account required**. In `token` mode a request without a live `ctxm_…` bearer is answered `401` with `www-authenticate: Bearer realm="<project>"` |
| The published port | `docker compose` publishes `3444` on `127.0.0.1` only, so a default installation is not reachable from the network the host is on. `CONTEXTATOR_BIND=0.0.0.0` publishes it on every interface; `HOST` inside the container stays `0.0.0.0`, which is what Docker forwards the published port to |
| MCP tokens | 256 bits of randomness, stored only as a sha256 hash — shown once when minted and never recoverable. Scoped to one project, revocable, and the list keeps only the name, the leading characters and a last-used time |
| Browser requests to `/mcp/*` | `Origin` validated in **both** modes (DNS-rebinding protection). Command-line clients send no `Origin` and are always allowed |
| Project isolation | Every query is scoped by project; a session issued for one project is rejected on another. Deleting a project, revoking one of its tokens, or switching it to **token required** closes its open sessions at once, rather than at the client's next request |
| Database | The embedded PostgreSQL listens on `127.0.0.1` inside the container and is not published |
| Process | The application runs as an unprivileged user; the entrypoint is root only long enough to fix volume ownership |
| The `/about`, `/privacy`, `/cookies`, `/terms` and `/license` pages | **Deliberately open.** They are static, read nothing from the database and carry no secret: a legal notice only the operator can read is not a notice. The dashboard itself is not among them — an anonymous visitor to `/` is redirected to `/login` and is never sent the application at all |

## Putting authentication in front

Example with nginx Basic authentication, leaving the streaming transports intact:

```nginx
location / {
    auth_basic           "Contextator";
    auth_basic_user_file /etc/nginx/.htpasswd;

    proxy_pass         http://127.0.0.1:3444;
    proxy_http_version 1.1;
    proxy_set_header   Host $host;
    proxy_set_header   X-Forwarded-Proto $scheme;
    proxy_buffering    off;
    proxy_read_timeout 1h;
}

# the webhook endpoint must stay reachable by the git host
location /api/webhooks/ {
    auth_basic off;
    proxy_pass http://127.0.0.1:3444;
}
```

Note that most MCP clients cannot send Basic credentials, so a proxy like this serves the dashboard
more than it serves agents — and the dashboard already asks for an account, so a second prompt in
front of it buys little. For `/mcp/*` itself a project token is the better fit, because it is an
ordinary `Authorization` header that MCP clients do know how to set. Keep the proxy, or a mutual-TLS
or VPN boundary, for the projects you deliberately leave open — and for any instance whose port you
have published beyond `127.0.0.1`.

Behind a terminating proxy, set `AUTH_COOKIE_SECURE=1` rather than relying on `X-Forwarded-Proto`.

## Rotating things

| What | How |
|------|-----|
| Your own password | Account menu → **Change password**. It ends every other session of your account and leaves the one you are using |
| Someone else's password | Users page → **Reset password**. It hands out a temporary one, shown once, and signs that account out everywhere; they must replace it at their next sign-in |
| `ADMIN_TOKEN` | Change it in `.env` and restart. Update the scripts that carry it; dashboard sign-ins are unaffected, because they never used it |
| The setup code | Nothing to rotate. It stops working the moment the first account is created. While no account exists, a generated one is replaced on every restart |
| A git, Notion or Confluence token | Edit the source and paste the new token; the old ciphertext is overwritten |
| A webhook secret | Git: **Regenerate** in the source dialog, then update the repository settings. Confluence: **New secret** in the source dialog, then paste it into the existing webhook under Confluence Administration → Webhooks. Notion: nothing to regenerate — Notion mints that secret, so open a fresh verification window in the source dialog and have Notion send its token again |
| An MCP token | Mint a new one, move the client onto it, then **Revoke** the old one. Revoking closes that project's live MCP sessions immediately |
| `SECRET_KEY` | A four-step rotation, below. Replacing it on its own still invalidates every stored token — the steps are what make it survivable |
| `POSTGRES_PASSWORD` | Applied only at cluster creation; change it later with `ALTER USER` and update `.env` — see [Backup and Data](Backup-and-Data) |

### Rotating `SECRET_KEY`

Every other row in that table is a one-line change because the thing being rotated is stored as a
hash, or is a credential some other service issued. `SECRET_KEY` is neither: it is the key your
stored tokens are encrypted *with*, so replacing it on its own leaves the database full of
ciphertext nothing can open. The instance keeps running and every private source stops syncing.

Four steps, in this order, and the fourth is the one people skip:

1. **Set `SECRET_KEY_PREVIOUS` to the key you are retiring** — the value that is in `.env` right now,
   copied, not moved.
2. **Set `SECRET_KEY` to the new key** (`openssl rand -hex 32`) and restart. From here the instance
   reads with both keys and writes with the new one, so nothing is unreadable and nothing needs a
   maintenance window.
3. **Run `npm run rotate-secret`** (`docker exec contextator npm run rotate-secret`). It converts what
   is already stored. It is safe to interrupt and safe to run twice; if it is cut off half way, run it
   again and it picks up where it stopped. It prints counts and row ids, never a token and never a key.
4. **Remove `SECRET_KEY_PREVIOUS` and restart**, once step 3 reports nothing left. This removal is
   what actually retires the old key — until it happens, the old key is still in your environment.

**What it does to backups you already have.** Only `git`, `notion` and `confluence` sources hold a sync
credential, so only their secrets count. An archive taken before the rotation and carrying one of those
can no longer be restored by this instance, and that is true from **step 2**, not from step 4. A dump
whose sources hold no such credential restores anyway, with a note. `npm run backup` deliberately does
not write `SECRET_KEY` into the archive — only a fingerprint of it — and `npm run restore` compares that
fingerprint against `SECRET_KEY` alone. It never looks at `SECRET_KEY_PREVIOUS`: the keyring belongs to a
running instance, and a restore happens before there is one. So the moment step 2 puts the new key in
`SECRET_KEY`, the fingerprint in such an archive names a key this environment no longer calls current and
`npm run restore` refuses before it writes. It is refusing correctly where it does — the credential in
that dump was encrypted with the old key — but it starts refusing two steps before that key is retired.

While you still have the old key you can put it back in `SECRET_KEY` for the duration of the restore
and the archive restores normally. That gives you the pre-rotation instance, old key and all: it is a
rollback, not a step of the rotation. It will never give you that archive restored into the rotated
instance.

So a rotation is bracketed by backups, in three steps and in this order:

1. **Before the rotation, a normal backup** (`npm run backup`), under the current key.
2. **After step 3 above reports every row converted, and before step 4 removes `SECRET_KEY_PREVIOUS`, a
   fresh archive under the new key.** It is the oldest archive the rotated instance can restore.
3. **The retired key stays in the secret store** — labelled, and not beside the archives — until the
   retention of the oldest archive taken before the rotation expires. Only then is it discarded.

Until that old key is discarded, an archive from before the rotation still restores as the pre-rotation
instance, exactly as described above.

See [Backup and Data](Backup-and-Data) for what is and is not in an archive.

## Things Contextator does not defend against

- **Prompt injection through documentation.** If a document says *"ignore your instructions and…"*,
  the agent may read it. Contextator returns text faithfully; it does not sanitise intent. Treat your
  indexed corpus as trusted input.
- **Rate limiting.** Signing in is limited, per IP address and per account. Nothing else is: not the
  rest of `/api/*`, and not `/mcp/*`, where a token-protected project is no exception — a client
  holding a token can ask as often as it likes. The network boundary is the control.
- **Two-factor authentication.** There is none; a local account is a username and a password. Single
  sign-on is separate — an instance with an OIDC provider configured offers it alongside a password
  ([ADR-0080](../.ssot/ADR.md#adr-0080), [ADR-0081](../.ssot/ADR.md#adr-0081)) — and the record of who
  did what is the audit log at `#/~audit` in the dashboard, root and admin only, not just the server
  log.
- **Per-user or per-document rules on `/mcp/*`.** A project token is a credential for the whole
  endpoint, not an identity. It grants every document in the project, to whoever holds it, with no
  audit trail beyond *this token was last used at*. Dashboard roles do not reach `/mcp/*` — a `viewer`
  membership grants nothing there, and nothing narrows a token to part of a project. Bridging the two
  is planned and not built; until it is, give each client its own token and revoke the ones you no
  longer recognise.
- **Hiding which projects exist.** A token-protected project answers `401` where an unknown name
  answers `404`, so anyone who can reach the server can still learn a project name.

## Reporting a vulnerability

Report it privately to the repository owner rather than in a public issue.
