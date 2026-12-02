# Connecting Waypost Data tools to MCP clients

Server URL (all seven tools):

```
https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker
```

Sign in to Apify when your client asks (OAuth), or send `Authorization: Bearer <APIFY_TOKEN>`.

## Claude (claude.ai, Claude Desktop)
Settings → Connectors → Add custom connector → paste the URL.

## Claude Code
```bash
claude mcp add --transport http waypost-data "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker"
```

## Cursor: `~/.cursor/mcp.json`
```json
{ "mcpServers": { "waypost-data": { "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker" } } }
```

## VS Code: `.vscode/mcp.json`
```json
{ "servers": { "waypost-data": { "type": "http", "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker" } } }
```

## With an API token instead of sign-in (any client that supports headers)
```json
{
  "mcpServers": {
    "waypost-data": {
      "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```
Get a token in Apify Console → Settings → API & Integrations. Keep it secret.

## Clients that only run local (stdio) servers
Use the `mcp-remote` bridge:
```json
{ "mcpServers": { "waypost-data": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker"] } } }
```
