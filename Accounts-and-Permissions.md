# Accounts and Permissions

The dashboard and the admin API are behind a personal account. Everyone who uses this instance signs
in as themselves, and what they can do follows from their role.

- [First run: the setup code](#first-run-the-setup-code)
- [Signing in](#signing-in)
- [Federated sign-in (OIDC SSO)](#federated-sign-in-oidc-sso)
- [Roles](#roles)
- [The Users page](#the-users-page)
- [Members of one project](#members-of-one-project)
- [Passwords](#passwords)
- [Sessions](#sessions)
- [API tokens: your own scoped credential](#api-tokens-your-own-scoped-credential)
- [`ADMIN_TOKEN`: access for scripts](#admin_token-access-for-scripts)
- [When nobody can sign in](#when-nobody-can-sign-in)
- [What accounts do not cover](#what-accounts-do-not-cover)

---

## First run: the setup code

A brand-new instance has no accounts, so the first thing it asks for is a **setup code**. Its only job
is to make sure the operator, and not whoever reaches the server first, claims the first account.

Start the server and watch the log:

```bash
docker compose logs -f
```

While no account exists, every start prints a box:

```
┌─ Contextator first-run setup ───────────────────────────────────────────┐
│ No user accounts exist yet; the dashboard is waiting for its first one. │
│                                                                         │
│   Open   http://localhost:3444/setup                                    │
│   Code   KRTW-9MHD-2PQF                                                 │
│                                                                         │
│ A new code is printed on every start until that first account exists.   │
└─────────────────────────────────────────────────────────────────────────┘
```

Open **http://localhost:3444/setup** — the dashboard redirects you there anyway — and fill in the form:

| Field | What to enter |
|-------|---------------|
| **Setup code** | The code from the box. Case, dashes and spacing are ignored, so type it however it reads |
| **Username** | Lowercase letters, digits, `.`, `-` or `_`, 2–63 characters, starting with a letter or digit |
| **Display name** | Optional; what the top bar shows instead of the username |
| **Password** | At least 12 characters. Nothing else is required of it |

**Create the root account** makes the account, signs you in, and closes setup. From then on `/setup`
redirects to `/login` and the code means nothing — there is nothing here to rotate later.

### Choosing the code yourself

Set it in `.env` before the first start and you never have to go looking for it:

```bash
SETUP_CODE=ekip-kurulum-2026
```

A code you chose is never echoed into the log; the box says to use the one from your `.env`. Clear the
variable and restart to have a fresh one generated and printed instead.

> **Lost the code?** Restart the server. A new one is printed on every start until the first account
> exists — that is the whole recovery story.

## Signing in

`/login` asks for a username and a password, and nothing else. A few things it does on purpose:

- **A wrong password and an unknown username give the same answer** — *Wrong username or password* —
  after the same amount of work, so the form cannot be used to find out who has an account here.
- **A disabled account is told so** (*This account is disabled*) once the password is right.
- **Too many attempts are slowed down twice over.** Per IP address, `AUTH_LOGIN_MAX_ATTEMPTS` failures
  inside `AUTH_LOGIN_WINDOW_MIN` minutes get a `429` with a `Retry-After`. Per account, the same
  threshold starts a lockout that doubles each further attempt, capped at an hour.
- **A temporary password sends you straight to `/change-password`** and nothing else works until you
  replace it.

Signing in sets one cookie, `contextator_session`. It is `HttpOnly`, `SameSite=Lax`, scoped to `/`, and
`Secure` whenever the instance is served over HTTPS.

> **On a plain-HTTP LAN address, set `AUTH_COOKIE_SECURE=0`.** Otherwise the browser is told to keep the
> cookie for HTTPS only, drops it, and the dashboard bounces back to `/login` forever.

## Federated sign-in (OIDC SSO)

If the operator has set `OIDC_ISSUER_URL`, `/login` shows a second button — labelled
`OIDC_BUTTON_LABEL` (*Single sign-on* by default) — next to the username-and-password form. The
password form never goes away: this is an additional door, not a replacement for the first one.

A few things worth knowing before you rely on it:

- **It signs you into an account that already exists here, matched to your identity at the provider.**
  Matching is by the provider's own subject identifier, not by your e-mail address, so changing your
  e-mail at the provider does not disconnect you and cannot accidentally connect you to someone else's
  account.
- **Whether a new account can be created this way at all is the operator's choice**
  (`OIDC_AUTO_PROVISION`), and it is off by default. If it is off and nobody has linked your identity to
  an account here yet, signing in through the provider is refused. If you already have a local account,
  sign in with it once and connect the provider yourself — see
  [Linking or unlinking your own account](#linking-or-unlinking-your-own-account) below; if you do not,
  ask an admin to add you first, the same as any other account.
- **When it is on, a role is assigned automatically** (`OIDC_DEFAULT_ROLE`, `member` or `admin`), the
  same as if an admin had picked it on the [Users page](#the-users-page). It is never `root`: the first
  account on any instance is always created through [setup](#first-run-the-setup-code), with a local
  password.
- **Once signed in, a federated account works exactly like any other** — the [role table](#roles)
  applies the same way, tokens and sessions behave the same way, and nothing about what you can reach
  depends on how you signed in.
- **If the identity provider is unreachable, local password sign-in is unaffected.** The two doors do
  not depend on each other.

### Linking or unlinking your own account

Once signed in — by password or by the provider — every non-root account can connect or disconnect its
own federated identity from the account page (`#/~tokens`, the same page as your API tokens, under
**Single sign-on**). Connecting starts the identical provider redirect the login button uses, but links
the identity it comes back with to your *current* session instead of signing you into whichever account
already owns it; disconnecting removes it immediately, and also revokes every session and API token the
account holds — including the session doing the disconnecting — so you land back at the login screen and
sign in with your password again afterward.

- **An account with a linked identity cannot be promoted to root.** The root account cannot link an
  identity provider in the first place — the control never appears for it in the dashboard, and the API
  refuses the attempt (`403 root_local_only`) even called directly — and the reverse direction is guarded
  too: granting `root` to an account that still has a linked identity is refused
  (`409 root_requires_unlink`) on the Users page and at the API, so an account only reaches `root` after
  unlinking. Unlinking is never refused, and is exactly the step that clears the way — an admin who wants
  to promote a linked account disconnects it (or asks its owner to) first. As a second line of defence, a
  session's role and sign-in method are also re-read on every request, so if an account somehow did reach
  `root` while still linked, a session opened over SSO for it would be signed out on its very next
  request rather than allowed to act as root.
- **Linking a provider identity that is already linked to a different account is refused, not merged.**
  Each identity belongs to exactly one account.

There is nothing to configure from the dashboard for the provider itself — `OIDC_*` variables are set by
the operator in the instance's environment. See [Configuration](https://github.com/Contextator/Contextator#configuration)
for the full list.

## Roles

There are three **instance roles**, and on top of them a per-project role for members:

| | root | admin | editor | viewer |
|---|:--:|:--:|:--:|:--:|
| See the project list | all | all | its own | its own |
| Create / delete a project | ✓ | ✓ | – | – |
| Re-index (incremental or full) | ✓ | ✓ | ✓ | – |
| See a project's sources | ✓ | ✓ | ✓ | ✓ |
| Add, edit, delete, sync or test a source | ✓ | ✓ | ✓ | – |
| Upload and delete files | ✓ | ✓ | ✓ | – |
| See and regenerate a webhook secret | ✓ | ✓ | ✓ | – |
| See a project's MCP tokens | ✓ | ✓ | ✓ | ✓ |
| Mint and revoke an MCP token | ✓ | ✓ | ✓ | – |
| Require an MCP token, or make the endpoint open again | ✓ | ✓ | – | – |
| See a project's members | ✓ | ✓ | ✓ | ✓ |
| Add, change or remove a member | ✓ | ✓ | – | – |
| Manage accounts | ✓ | ✓ (not root ones) | – | – |

`editor` and `viewer` are **memberships, not roles**: the third instance role is `member`, and a
`member` account gets `viewer` or `editor` on each project it is added to. `root` and `admin` reach
every project without being listed on any of them.

Three rules hold no matter who asks:

- **The last active root account cannot be deleted, demoted or disabled.** An instance can never lock
  itself out of its own user management.
- **An admin cannot touch a root account** and cannot hand out the `root` role. Only another root can.
- **Nobody can disable, demote or delete themselves.**

### A project you cannot see does not exist

A `member` sees only the projects it is listed on — in the project list, and in every URL. Asking for
one it has no access to answers `404`, the same as a project that was never created, so project ids
cannot be probed by trying them.

### The buttons are not the rule

The dashboard hides what you may not do, but every rule is enforced again on the server, from one
table that covers routes by their method and shape rather than one by one. A button brought back with
the browser's developer tools still answers `403`.

## The Users page

Open the account menu in the top right and choose **Users** (`#/~users`). It is there for `root` and
`admin` accounts only.

One row per account: its username and display name, its role, whether it is **active**, **disabled** or
has a **password change pending**, how many projects it reaches, and when it last signed in.

| Button | What it does |
|--------|--------------|
| **New user** | Creates an account — see below |
| **Edit** | Display name, e-mail, role, and the active switch |
| **Reset password** | Hands out a new temporary password and signs that account out everywhere |
| **Disable** / **Enable** | A disabled account cannot sign in, and its open sessions end at once |
| **Delete** | Removes the account, its sessions and its memberships. Click twice to confirm |

A button you are not allowed to press is greyed out and says why when you hover it: *the last active
root account cannot be removed, demoted or disabled*, *you cannot change your own role or disable
yourself*, *only a root account can change another root account*.

### Creating an account

**New user** asks for:

| Field | Notes |
|-------|-------|
| **Username** | Lowercase, 2–63 characters. It cannot be changed afterwards |
| **Display name**, **E-mail** | Optional |
| **Role** | `member` or `admin`. `root` appears only if you are root yourself |
| **Password** | Leave it empty and the server generates one; **Generate** fills one in for you |
| **Must change password at first sign-in** | On by default |

The password is shown **once**, in a dialog with a copy button, and is never recoverable afterwards.
Send it to the person however you send such things; they replace it the first time they sign in.

For a `member`, creating the account is only half the job — it reaches nothing until you add it to a
project.

## Members of one project

Select a project and scroll to **Members**. This panel is about `member` accounts: `root` and `admin`
are not listed there because they already reach every project.

- **Add member** offers the active `member` accounts that are not on this project yet. If the list is
  empty, create one on the [Users page](#the-users-page) first.
- The role dropdown on each row switches between **viewer** and **editor**:
  - **viewer** — reads the project: its sources, its documents, its index history, its MCP tokens.
  - **editor** — everything a viewer does, plus adding, editing, syncing and deleting sources,
    uploading and deleting files, re-indexing, and minting or revoking MCP tokens.
- **Remove** takes the account off the project. It stops seeing the project at all.

Only `root` and `admin` can add, change or remove a member; anyone else sees the list read-only.

> **Membership governs the dashboard, not the MCP endpoint.** A `viewer` on a project and a stranger
> with the project's URL read exactly the same documents through `/mcp/<project-name>`, unless the
> project requires a token — see [Projects](Projects#mcp-access).

## Passwords

`PASSWORD_MIN_LENGTH` (12 by default) is the only rule, along with two obvious refusals: a password
cannot be the username, and a new one cannot be the old one. No composition rules, no blocklist, 128
characters at most.

Passwords are stored as salted `scrypt` hashes. They are never written to the log, never returned by
the API, and cannot be turned back into the password — not by you, not by anyone with a copy of the
database. That is why a forgotten password is replaced rather than looked up.

### Changing your own

Account menu → **Change password**. It asks for the current one, then the new one twice. Saving it
signs out **every other session of your account** and keeps the one you are using.

### Temporary passwords

An account created with a temporary password, or reset with one, carries `must change password` until
it is replaced. While that stands, the person can sign in and change the password and nothing else —
every other page and endpoint answers *Choose a new password before using the dashboard*.

## Sessions

A sign-in is a row in the database, not just a cookie, which is what makes signing someone out
actually take effect. Only a hash of the session token is stored.

| | Default | Setting |
|---|---|---|
| Idle before you must sign in again | 12 hours | `AUTH_SESSION_IDLE_MS` |
| Longest a session can live, however actively used | 30 days | `AUTH_SESSION_TTL_DAYS` |

Sessions end early when:

| What happened | Which sessions end |
|---------------|--------------------|
| You changed your own password | Every other session of your account |
| An admin reset an account's password | All of that account's |
| An account was disabled or deleted | All of that account's |
| An account was demoted to a lower role | All of that account's (a promotion does not) |
| **Sign out** in the account menu | The one you are using |

A role change applies immediately in any case — the role is read from the database on every request,
not frozen into the session.

The dashboard has no page listing your own open sessions; the API does, at `GET /api/auth/sessions`,
along with `DELETE /api/auth/sessions?scope=others|all` to end them. See
[Admin API](Admin-API#setup-and-sign-in).

## API tokens: your own scoped credential

*API tokens* in the account menu (`#/~tokens`) mints a bearer credential — `Authorization: Bearer
ctxk_…` — that belongs to your account and can never do more than you can. Unlike `ADMIN_TOKEN` it
is:

- **Named.** So you can tell "ci-reindex" from "old laptop script" a year from now.
- **Scoped.** You pick exactly which routes it may call, written the same way the policy table
  itself is — `POST /api/projects/:id/reindex`, for instance, and nothing else. Adding a route your
  own role cannot reach is not refused at creation, but it never matters: every request re-checks
  your *live* role, so such an entry just never matches anything.
- **Optionally restricted to one project.** Leave it unset and the token reaches every project you
  can; set it and the token is refused everywhere else. Deleting that project deletes the token with
  it.
- **Optionally time-limited.** Give it an expiry date and it stops working on its own.
- **Revocable on its own**, from the same page, without touching anyone else's access or restarting
  anything — takes effect on your very next request.

The secret is shown once, at creation, and never again; only its first eight characters and its name
are shown afterward. See [Admin API](Admin-API#api-tokens) for the request shape.

This is the credential to reach for when a script or a CI job needs its own access: narrower than
`ADMIN_TOKEN`, and one you can take back without anyone else noticing.

## `ADMIN_TOKEN`: access for scripts

`ADMIN_TOKEN` is still there and still works, but it is not the dashboard's lock any more. It is
**machine access to `/api/*`** — `Authorization: Bearer <token>` — acting with `root` permissions, for
scripts, CI and cron jobs that have no person behind them. **Prefer an API token above** for anything
that does not genuinely need the whole instance: it can be scoped down, and revoked without an
environment-variable edit and a restart.

```bash
curl -s http://localhost:3444/api/projects -H "Authorization: Bearer $ADMIN_TOKEN" | jq
```

- **Do not paste it into a browser.** The dashboard does not accept it and has nowhere to put it;
  people sign in with an account. Treat the token like a root password.
- It has no account behind it, so the endpoints that are about *your* account — changing a password,
  listing your own sessions — refuse it with `403 token_has_no_account`.
- It is exempt from the same-site check that guards cookie requests, because a bearer token is not
  something another site can make your browser send.

Leave it unset if nothing scripted needs the API.

## When nobody can sign in

In order of how much you have to reach for:

1. **Another root or admin account.** Users page → **Reset password** on the locked-out account.
2. **`ADMIN_TOKEN`.** Set it in `.env`, `docker compose up -d`, and hand out a new password over the
   API — this is the escape hatch that needs no account at all:

   ```bash
   export API=http://localhost:3444/api
   ID=$(curl -s $API/users -H "Authorization: Bearer $ADMIN_TOKEN" | jq -r '.[] | select(.username=="alice") | .id')
   curl -s -X POST $API/users/$ID/password -H "Authorization: Bearer $ADMIN_TOKEN" \
     -H 'content-type: application/json' -d '{}' | jq -r .temporaryPassword
   ```

   The same token can create a fresh `root` account with `POST /api/users` if every account is gone.
   See [Admin API](Admin-API#accounts).
3. **The reset script**, on an installation run from source:

   ```bash
   npm run reset-password -- alice
   ```

   It takes the username as its only argument and asks nothing else. It talks to the database
   directly, so it needs neither a session nor `ADMIN_TOKEN` — only the `.env` that points at the
   database. It prints the account and a new password once, marks it as needing a change, re-enables
   the account if it was disabled, clears any lockout, and revokes every session it had. Given a name
   that does not exist, it lists the accounts that do.

   ```
     Account:   alice (admin)
     Password:  hT4mQpbWnK9rXdzLvCuA

     Shown once. Sign in with it; the dashboard will ask for a new one straight away.
   ```

   The script is not part of the Docker image — it needs the repository and its development
   dependencies — so on a container install use `ADMIN_TOKEN` above.

If an instance has no accounts at all, it goes back to asking for a setup code: restart it and open
`/setup`.

## What accounts do not cover

Accounts govern the dashboard and the admin API. They reach `/mcp/*` only in **account required**
mode: otherwise an endpoint is open, or behind one of that project's own tokens, and neither state
knows anything about who you are here. A `viewer` membership grants nothing there, and an MCP token grants everything in its project to
whoever holds it.

Both doors, side by side: [Security](Security).
