# Waypost Data MCP tools: business contacts, US leads and company data for AI agents

Three B2B data tools your AI assistant can call directly over MCP (Model Context Protocol). They run on Apify, so there is nothing to install or host: connect once, sign in to Apify, and your agent can find business contacts, build lead lists and research companies.

| Tool | What your agent can do | Price |
|---|---|---|
| **Website Contact Finder** | Give it company websites; get business emails, phone numbers and social links from each company's own pages. Business inboxes only, never employees' personal emails. | $1.00 per 1,000 companies with contacts found |
| **US Business Leads** | Ask for an industry and a place ("plumbers in Austin, TX", "dentists in ZIP 78701"); get US businesses with phones, websites and business emails, instantly, from 15 million businesses. | $1.00 per 1,000 leads, $3.00 per 1,000 with a business email |
| **Company Website Enricher** | Give it company domains; get tech stack, email provider, country, size hints and social links, plus optional AI industry classification (NAICS 2022), B2B/B2C and a one-line summary. | $1.80 per 1,000 companies, +$1.20 per 1,000 with AI |

Dead, blocked and empty websites, and searches that find nothing, are free. Billing goes through your Apify account (pay per result, no subscription). Apify's free plan includes monthly credit to try them, with up to 25 results per run; paid Apify plans have no limit.

## Connect

All three tools at once:

```
https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher
```

Or one tool:

```
https://mcp.apify.com/?tools=waypost-data/website-contact-finder
https://mcp.apify.com/?tools=waypost-data/us-business-leads
https://mcp.apify.com/?tools=waypost-data/company-website-enricher
```

On first connection your client opens a browser to sign in to Apify (OAuth). Clients without OAuth can send your Apify API token instead: `Authorization: Bearer <APIFY_TOKEN>`.

### Claude (claude.ai and Claude Desktop)
Settings → Connectors → **Add custom connector** → paste the URL above.

### Claude Code
```bash
claude mcp add --transport http waypost-data "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher"
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "waypost-data": {
      "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "waypost-data": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/company-website-enricher"
    }
  }
}
```

More client examples are in [`examples/`](examples/).

## Example prompts

- "Find 50 HVAC contractors in Columbus, OH with a business email, independent businesses only."
- "Get the business emails and phone numbers for these 20 websites: ..."
- "For these domains, tell me which ones run Shopify and which email provider each uses."
- "Classify these companies by NAICS industry and say whether each is B2B or B2C."

## Tools and inputs

- `waypost-data--website-contact-finder`: `websites` (list), `maxPagesPerDomain`, `verifyEmailDomains`, `includeSocials`, `countryHint`.
- `waypost-data--us-business-leads`: `industries` (plain words: plumber, dentist, realtor...), `locations` (TX, "Austin, TX" or a ZIP code), `maxResults`, `onlyWithEmail`, `findEmailsOnWebsites`, `onlyWithWebsite`, `onlyWithPhone`, `independentOnly`, `matchBusinessNames`, `minConfidencePercent`.
- `waypost-data--company-website-enricher`: `domains` (list), `aiClassify`, `maxPagesPerDomain`, `detectTech`, `dnsSignals`, `includeSocials`.

Full documentation, sample output and pricing for each tool:
- https://apify.com/waypost-data/website-contact-finder
- https://apify.com/waypost-data/us-business-leads
- https://apify.com/waypost-data/company-website-enricher

## Data policy

Public business information only. Business email addresses are company inboxes (info@, sales@, the company's own inbox); employees' personal addresses and other companies' addresses are removed. The enricher returns no emails, phone numbers or names of people. robots.txt is respected; no logins, no CAPTCHA bypassing. US Business Leads data comes from the Overture Maps Foundation (overturemaps.org; source licenses in the tool's documentation). Businesses can ask to be excluded: support@waypostdata.com.

## About

Waypost Data builds focused B2B data tools for sales, marketing and research teams, and for the AI agents that work for them. Website: https://waypostdata.com · Apify: https://apify.com/waypost-data · Support: support@waypostdata.com

This repository holds documentation and connection examples only. The tools are hosted on Apify.
