# Connecting AI Clients

Each project is one URL. Point a client at it and the agent gains three documentation tools — no other
configuration, no API key, no plugin.

```
http://localhost:3444/mcp/<project-name>
```

The dashboard's **Connect an agent** panel prints every snippet below filled in with the real URL, ready
to copy. Replace `demo` with your project name in the examples.

---

## Claude Code

```bash
claude mcp add --transport http demo-docs http://localhost:3444/mcp/demo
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

1. Make sure the server is reachable: `HOST=0.0.0.0` (the default) and the port is open.
2. Use the server's address, not `localhost`: `http://docs.internal:3444/mcp/demo`.
3. Behind a reverse proxy, set `PUBLIC_BASE_URL` so the dashboard prints the right URLs, and disable
   response buffering — see [Installation](Installation#behind-a-reverse-proxy).

> **The MCP endpoints are not authenticated.** Anyone who can reach the port can read every project's
> documentation. Keep it on a private network or put authentication in front of it — see
> [Security](Security). Setting `ADMIN_TOKEN` protects the dashboard, not `/mcp/*`.

## Verifying without an agent

A smoke test ships with the repository:

```bash
npm install
npm run smoke -- http://localhost:3444/mcp/demo "how do I re-index"
npm run smoke -- http://localhost:3444/mcp/demo "kurulum" --sse   # exercise the legacy transport
```

It performs a real MCP handshake, lists the tools and runs a search.

## If it does not connect

| Symptom | Check |
|---------|-------|
| `Unknown project "…"` | The project name in the URL, exactly as the dashboard shows it |
| The client connects but finds nothing | The project has been indexed — the dashboard shows the document and chunk counts |
| "indexed with another model" | Re-index the project ([Embedding Models](Embedding-Models)) |
| Works locally, not from another machine | `HOST`, firewall, and whether you used the machine's address rather than `localhost` |
| A browser-based client is refused | Add its origin to `ALLOWED_ORIGINS` |

More in [Troubleshooting](Troubleshooting).
