# Waypost Data MCP tools: business contacts, US leads, tech stacks, company data and AI visibility for AI agents

Seven tools your AI assistant can call directly over MCP (Model Context Protocol). They run on Apify, so there is nothing to install or host: connect once, sign in to Apify, and your agent can find business contacts, build lead lists (by industry, by website technology, or businesses without a website), see what any website is built with, research companies and check how AI assistants talk about a brand.

| Tool | What your agent can do | Price |
|---|---|---|
| **Website Contact Finder** | Give it company websites; get business emails, phone numbers and social links from each company's own pages. Business inboxes only, never employees' personal emails. | $1.00 per 1,000 companies with contacts found |
| **US Business Leads** | Ask for an industry and a place ("plumbers in Austin, TX", "dentists in ZIP 78701"); get US businesses with phones, websites and business emails, instantly, from 15 million businesses. | $1.00 per 1,000 leads, $3.00 per 1,000 with a business email |
| **Businesses Without Websites** | Ask for an industry and a place ("hair salons in Austin, TX"); get US businesses with no website, or only a weak web presence (a Facebook page, a free-builder subdomain), with phones, addresses, social pages and business emails. For web designers and agencies. | $3.00 per 1,000 leads, $5.00 per 1,000 with a business email |
| **US Business Leads by Website Technology** | Ask for a technology (and optionally an industry and a place): "contractors in Texas on Wix", "Shopify stores in California", "dentists in Ohio with no ad pixel"; get US businesses with phones, business emails and their site's tech stack, from our scan of 6.5 million websites. | $4.00 per 1,000 leads, $6.00 per 1,000 with a business email |
| **Website Tech Stack Lookup** | Give it domains; see what each site is built with: CMS and site builder, Shopify and its apps, hosting, CDN, email provider, analytics, ad pixels and over 450 technologies, with the evidence for each. | $1.50 per 1,000 sites whose page shows its technology |
| **Company Website Enricher** | Give it company domains; get tech stack, email provider, country, size hints and social links, plus optional AI industry classification (NAICS 2022), B2B/B2C and a one-line summary. | $1.80 per 1,000 companies, +$1.20 per 1,000 with AI |
| **AI Visibility Tracker** | Give it a brand, competitors and buyer questions; it asks ChatGPT, Claude and Perplexity (official APIs, live web search) and reports whether the brand is mentioned, its rank against competitors, cited sites and share of voice, with optional sentiment. | $0.03 per Perplexity answer, $0.06 per ChatGPT or Claude answer, +$0.01 sentiment |

Dead, blocked and empty websites, searches that find nothing, and empty AI answers are free. Billing goes through your Apify account (pay per result, no subscription). Apify's free plan includes monthly credit to try them (with small per-run limits); paid Apify plans have no such limit.

## Connect

All seven tools at once:

```
https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker
```

Or one tool:

```
https://mcp.apify.com/?tools=waypost-data/website-contact-finder
https://mcp.apify.com/?tools=waypost-data/us-business-leads
https://mcp.apify.com/?tools=waypost-data/businesses-without-websites
https://mcp.apify.com/?tools=waypost-data/business-leads-by-technology
https://mcp.apify.com/?tools=waypost-data/tech-stack-lookup
https://mcp.apify.com/?tools=waypost-data/company-website-enricher
https://mcp.apify.com/?tools=waypost-data/ai-visibility-tracker
```

On first connection your client opens a browser to sign in to Apify (OAuth). Clients without OAuth can send your Apify API token instead: `Authorization: Bearer <APIFY_TOKEN>`.

### Claude (claude.ai and Claude Desktop)
Settings → Connectors → **Add custom connector** → paste the URL above.

### Claude Code
```bash
claude mcp add --transport http waypost-data "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker"
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "waypost-data": {
      "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker"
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
      "url": "https://mcp.apify.com/?tools=waypost-data/website-contact-finder,waypost-data/us-business-leads,waypost-data/businesses-without-websites,waypost-data/business-leads-by-technology,waypost-data/tech-stack-lookup,waypost-data/company-website-enricher,waypost-data/ai-visibility-tracker"
    }
  }
}
```

More client examples are in [`examples/`](examples/).

## Example prompts

- "Find 50 HVAC contractors in Columbus, OH with a business email, independent businesses only."
- "Get the business emails and phone numbers for these 20 websites: ..."
- "Find hair salons and barbers in Austin, TX that have no website, or only a Facebook page."
- "Find 100 contractors in Texas whose website is on Wix or GoDaddy's builder, with business emails."
- "Which of these 200 domains run Shopify, and which email marketing tool does each use?"
- "Find the sites in this list that are still on Wix, Squarespace or GoDaddy's builder."
- "Classify these companies by NAICS industry and say whether each is B2B or B2C."
- "Does ChatGPT recommend our CRM when people ask for the best CRM for a small business? Compare us with Salesforce and Pipedrive across ChatGPT, Claude and Perplexity."
- "Which websites do AI assistants cite when buyers ask about project management tools?"

## Tools and inputs

- `waypost-data--website-contact-finder`: `websites` (list), `maxPagesPerDomain`, `verifyEmailDomains`, `includeSocials`, `countryHint`.
- `waypost-data--us-business-leads`: `industries` (plain words: plumber, dentist, realtor...), `locations` (TX, "Austin, TX" or a ZIP code), `maxResults`, `onlyWithEmail`, `findEmailsOnWebsites`, `onlyWithWebsite`, `onlyWithPhone`, `independentOnly`, `matchBusinessNames`, `minConfidencePercent`.
- `waypost-data--businesses-without-websites`: `industries`, `locations` (as above), `webPresence` (`no-website`, `no-website-or-weak`, `weak-presence-only`, `platform-page-only`, `free-builder-only`), `maxResults`, `onlyWithEmail`, `independentOnly`, `matchBusinessNames`, `minConfidencePercent`.
- `waypost-data--business-leads-by-technology`: `technologies` (what the site uses: WordPress, Wix, Shopify, Microsoft 365...), `technologyMatch` (any, all), `withoutTechnologies` (names, or groups such as `any ad pixel`), `industries` (optional), `locations` (state, city, ZIP or US), `maxResults`, `onlyWithEmail`, `independentOnly`, `matchBusinessNames`, `minConfidencePercent`.
- `waypost-data--tech-stack-lookup`: `domains` (list), `deepScan` (also read up to two more pages per site), `dnsLookups` (email provider and DNS host; on by default).
- `waypost-data--company-website-enricher`: `domains` (list), `aiClassify`, `maxPagesPerDomain`, `detectTech`, `dnsSignals`, `includeSocials`.
- `waypost-data--ai-visibility-tracker`: `brand`, `brandAliases`, `brandDomain`, `competitors` (list of {name, aliases, domain}), `prompts` (buyer questions), `engines` (claude, perplexity, chatgpt), `country`, `city`, `region`, `runsPerPrompt`, `brandSentiment`, `compareWithPreviousRun`, `maxAnswers`. One row per answer; the summary per engine is in the run's `SUMMARY` record.

Full documentation, sample output and pricing for each tool:
- https://apify.com/waypost-data/website-contact-finder
- https://apify.com/waypost-data/us-business-leads
- https://apify.com/waypost-data/businesses-without-websites
- https://apify.com/waypost-data/business-leads-by-technology
- https://apify.com/waypost-data/tech-stack-lookup
- https://apify.com/waypost-data/company-website-enricher
- https://apify.com/waypost-data/ai-visibility-tracker

## Data policy

Public business information only. Business email addresses are company inboxes (info@, sales@, the company's own inbox); employees' personal addresses and other companies' addresses are removed. The enricher and the tech stack lookup return no emails, phone numbers or names of people. robots.txt is respected; no logins, no CAPTCHA bypassing; social networks and Google pages are never scraped. US Business Leads, Businesses Without Websites and US Business Leads by Website Technology data comes from the Overture Maps Foundation (overturemaps.org; source licenses in each tool's documentation). The AI Visibility Tracker uses the official OpenAI, Anthropic and Perplexity APIs with live web search; it never scrapes the consumer apps, and its answers are close to, but not copies of, what the apps show. Businesses can ask to be excluded: support@waypostdata.com.

## About

Waypost Data builds focused B2B data tools for sales, marketing and research teams, and for the AI agents that work for them. Website: https://waypostdata.com · Apify: https://apify.com/waypost-data · Support: support@waypostdata.com

This repository holds documentation and connection examples only. The tools are hosted on Apify.
