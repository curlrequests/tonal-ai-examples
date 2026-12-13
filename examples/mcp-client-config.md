# Connecting an MCP client

Server: `https://mcp.retone.fit/mcp` (Streamable HTTP). Registry name: `fit.retone/tonal` in the [official MCP Registry](https://registry.modelcontextprotocol.io/).

## OAuth (recommended)

Clients that support remote MCP servers with OAuth only need the URL. The client opens re:tone's sign-in page; sign in with your re:tone account and choose Allow. Claude's custom connectors and its directory listing work this way.

Cursor (`.cursor/mcp.json` or the global `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "retone": {
      "url": "https://mcp.retone.fit/mcp"
    }
  }
}
```

## API key

For your own agent or a client without OAuth, create a personal key in re:tone (Agent Access, in the profile menu) and send it as a Bearer token:

```json
{
  "mcpServers": {
    "retone": {
      "url": "https://mcp.retone.fit/mcp",
      "headers": { "Authorization": "Bearer rt_live_YOUR_KEY" }
    }
  }
}
```

Treat the key, and re:tone's connector URL, like a password: either one can read your training data. You can revoke keys in re:tone at any time.

Quick check with curl (lists the tools):

```sh
curl -s https://mcp.retone.fit/mcp \
  -H "Authorization: Bearer $RETONE_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"curl","version":"1"}}}'
```

Full MCP clients then send `notifications/initialized` and `tools/list` with the `mcp-session-id` header the server returns.
