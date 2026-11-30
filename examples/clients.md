# Connecting Waypost Data tools to MCP clients

Server URL (all three tools):

```
https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher
```

Sign in to Apify when your client asks (OAuth), or send `Authorization: Bearer <APIFY_TOKEN>`.

## Claude (claude.ai, Claude Desktop)
Settings → Connectors → Add custom connector → paste the URL.

## Claude Code
```bash
claude mcp add --transport http waypost-data "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher"
```

## Cursor: `~/.cursor/mcp.json`
```json
{ "mcpServers": { "waypost-data": { "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher" } } }
```

## VS Code: `.vscode/mcp.json`
```json
{ "servers": { "waypost-data": { "type": "http", "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher" } } }
```

## With an API token instead of sign-in (any client that supports headers)
```json
{
  "mcpServers": {
    "waypost-data": {
      "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```
Get a token in Apify Console → Settings → API & Integrations. Keep it secret.

## Clients that only run local (stdio) servers
Use the `mcp-remote` bridge:
```json
{ "mcpServers": { "waypost-data": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher"] } } }
```
