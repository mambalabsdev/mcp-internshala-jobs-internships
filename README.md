# Internshala Jobs and Internships MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-internshala-jobs-internships/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-internshala-jobs-internships) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-internshala-jobs-internships%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-internshala-jobs-internships&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-internshala-jobs-internships)](https://www.npmjs.com/package/@mambalabsdev/mcp-internshala-jobs-internships) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-internshala-jobs-internships)](https://www.npmjs.com/package/@mambalabsdev/mcp-internshala-jobs-internships) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-internshala-jobs-internships)](https://github.com/mambalabsdev/mcp-internshala-jobs-internships/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-internshala-jobs-internships) <a href="https://serverdex.io/server/com-mambabuilt-mcp-internshala-jobs-internships?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Internshala Jobs Internships: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-internshala-jobs-internships-36078a6a/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-internshala-jobs-internships-36078a6a)


An MCP server for the Mamba Labs Internshala Jobs and Internships actor on Apify. Internshala jobs and internships by category and city, with pay and skills.

![Internshala Jobs and Internships output sample](docs/screenshots/internshala-jobs-internships.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give categories, locations, and a listing type, or Internshala listing URLs. The actor reads Internshala's public category and city listing pages and returns one row per listing: title, company, locations, salary or stipend, experience or duration, skills, categories, posted age, and the listing link. It does not open listing detail pages.

New on 2026-12-11: every row also carries `pay_monthly_inr_min` and `pay_monthly_inr_max`.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-internshala-jobs-internships": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-internshala-jobs-internships"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_internshala_listings` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Find marketing jobs in Bangalore on Internshala."
- "List work from home data science internships on Internshala."
- "Which companies are hiring freshers for sales in Mumbai on Internshala?"

## Tool

`search_internshala_listings`. One tool. Example arguments:

```json
{
  "categories": [
    "marketing"
  ],
  "locations": [
    "bangalore"
  ],
  "listing_type": "jobs",
  "max_results_per_search": 50
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `categories` | array | no | Internshala categories, for example marketing, data science, sales, or web development. Each category is one search per location and listing type. Use the words from internshala.com listing URLs. In Clay, put the column inside a one item list. |
| `locations` | array | no | Cities, for example bangalore, mumbai, or delhi, or work from home. Leave empty for all of India. |
| `listing_type` | string | no | jobs (default), internships, or both. |
| `listing_urls` | array | no | Optional. Internshala listing page URLs under internshala.com/jobs/ or /internships/, for example https://internshala.com/jobs/marketing-jobs-in-bangalore/. Search pages, detail pages, and URLs with a query string are refused, because robots.txt disallows them. |
| `max_results_per_search` | number | no | At most this many listings per search, up to 2,000. Default 100. Internshala shows about 60 listings per page. |
| `max_charge_usd` | string | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `listing-row`, one listing | $0.002 | $0.0019 | $0.0018 | $0.0017 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Searches with no listing page, pages past the end, repeats across searches, refused pages, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/internshala-jobs-internships](https://apify.com/mambalabs/internshala-jobs-internships)

## License

MIT. See [LICENSE](LICENSE).
