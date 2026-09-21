# Connecting AI Clients

Each project is one URL. Point a client at it and the agent gains three documentation tools — no other
configuration, no API key, no plugin.

```
http://localhost:3444/mcp/<project-name>
```

A new project requires a token, so most of the snippets below are the token form: creating a project
mints its first one and shows it once. The dashboard's **Connect an agent** panel prints every snippet
filled in with the real URL, ready to copy — including the `Authorization` header when the project
requires a token. Replace `demo` with your project name in the examples, and `ctxm_9f3a…` with the
token you were shown.

---

## Claude Code

```bash
claude mcp add --transport http demo-docs http://localhost:3444/mcp/demo
```

If the project requires a token, add the header:

```bash
claude mcp add --transport http demo-docs http://localhost:3444/mcp/demo \
  --header "Authorization: Bearer ctxm_9f3a…"
```

Check it worked:

```bash
claude mcp list
```

Then just ask a question about your documentation — Claude Code decides to call `search_docs` on its own,
because the server describes what it holds.

## Cursor

`~/.cursor/mcp.json` for every project, or `.cursor/mcp.json` inside one repository:

```json
{
  "mcpServers": {
    "demo-docs": { "url": "http://localhost:3444/mcp/demo" }
  }
}
```

With a token:

```json
{
  "mcpServers": {
    "demo-docs": {
      "url": "http://localhost:3444/mcp/demo",
      "headers": { "Authorization": "Bearer ctxm_9f3a…" }
    }
  }
}
```

Restart Cursor, then check **Settings → MCP** for a green indicator.

## Claude Desktop

Claude Desktop speaks stdio, so it needs a bridge. In `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "demo-docs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "http://localhost:3444/mcp/demo"]
    }
  }
}
```

With a token, `mcp-remote` passes it on with `--header`:

```json
{
  "mcpServers": {
    "demo-docs": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote", "http://localhost:3444/mcp/demo",
        "--header", "Authorization: Bearer ctxm_9f3a…"
      ]
    }
  }
}
```

Restart Claude Desktop. The tools appear under the connectors icon.

Config file locations: macOS `~/Library/Application Support/Claude/claude_desktop_config.json`,
Windows `%APPDATA%\Claude\claude_desktop_config.json`.

## Any other MCP client

Give it the URL. Contextator serves **both** MCP transports on the same address and picks by what the
client sends:

- **Streamable HTTP** (current clients): `POST` an `initialize` request; the session id comes back in
  the `mcp-session-id` header.
- **HTTP + SSE** (protocol `2024-11-05`, older clients): `GET` the URL; the server answers with an
  `endpoint` event pointing at `/mcp/demo/messages?sessionId=…`.

No configuration switches between them.

## Projects that require a token

A project whose **MCP access** is **token required** answers every request without a valid token with
`401` and a `www-authenticate: Bearer realm="<project-name>"` header, whichever transport the client
uses. Mint the token on the project page — it is shown once — and send it as an ordinary header:

```
Authorization: Bearer ctxm_9f3a…
```

- The header is checked on **every** `/mcp/*` request. On the legacy SSE transport that means the `GET`
  that opens the stream *and* the `POST`s to `/mcp/demo/messages`, so a client that can set a header on
  only one of the two cannot connect. A browser `EventSource` is the usual case — leave those projects
  open, or put the whole instance behind an authenticating proxy.
- Tokens are per project. A client connected to two token-protected projects needs one for each.
- Revoking a token cuts its client off immediately, mid-session; so does switching a project from
  **open** to **token required**. Reconnecting with a current token is all that is needed.

Where the switch lives and who may flip it: [Projects](Projects#mcp-access).

## Several projects at once

Add one entry per project. They stay isolated — an agent connected to both simply has two sets of tools,
and a search in one never returns documents from the other.

```json
{
  "mcpServers": {
    "billing-docs": { "url": "http://localhost:3444/mcp/billing" },
    "mobile-docs":  { "url": "http://localhost:3444/mcp/mobile" }
  }
}
```

---

## Connecting from another machine

1. Make sure the server is reachable from off the host at all: `docker compose` publishes the port on
   `127.0.0.1` only, so set `CONTEXTATOR_BIND=0.0.0.0` in `.env` and restart — see
   [Installation](Installation). Leave `HOST=0.0.0.0` as it is; that is the interface inside the
   container.
2. Use the server's address, not `localhost`: `http://docs.internal:3444/mcp/demo`.
3. Behind a reverse proxy, set `PUBLIC_BASE_URL` so the dashboard prints the right URLs, and disable
   response buffering — see [Installation](Installation#behind-a-reverse-proxy).

> **An open project is open to whoever can reach the port.** A new project requires a token, but while
> a project's **MCP access** is **open**, anyone who can reach the port reads every document indexed in
> it. Require a token on the project page, keep the port on
> a private network, or put authentication in front of it — see [Security](Security). Signing in to
> the dashboard is a separate door: accounts and roles govern `/api/*`, never `/mcp/*`.

## Verifying without an agent

A smoke test ships with the repository. From a source checkout:

```bash
npm install
npm run smoke -- http://localhost:3444/mcp/demo "how do I re-index"
npm run smoke -- http://localhost:3444/mcp/demo "kurulum" --sse   # exercise the legacy transport
```

It performs a real MCP handshake, lists the tools and runs a search. It cannot send an `Authorization`
header, so a project that requires a token answers it `401` — check that one with `curl` instead:

```bash
curl -s -i -X POST http://localhost:3444/mcp/demo \
  -H "Authorization: Bearer ctxm_9f3a…" \
  -H 'content-type: application/json' -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl","version":"0"}}}'
```

## If it does not connect

| Symptom | Check |
|---------|-------|
| `Unknown project "…"` | The project name in the URL, exactly as the dashboard shows it |
| The client connects but finds nothing | The project has been indexed — the dashboard shows the document and chunk counts |
| "indexed with another model" | Re-index the project ([Embedding Models](Embedding-Models)) |
| Works locally, not from another machine | `HOST`, firewall, and whether you used the machine's address rather than `localhost` |
| A browser-based client is refused | Add its origin to `ALLOWED_ORIGINS` |
| `401 This project requires an MCP token` | The project is in **token required** mode and the client is sending no `Authorization` header |
| `401 Unknown or revoked MCP token` | The token was revoked, or belongs to another project. Mint a fresh one on the project page |

More in [Troubleshooting](Troubleshooting).
