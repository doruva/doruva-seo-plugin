# Doruva SEO plugin for Claude

Technical SEO tools and step-by-step audit skills for Claude. Ask things like *"audit example.com and tell me what to fix first"*, *"review the SEO of this page for the keyword 'running shoes'"* or *"which of my queries almost rank on page one?"* and Claude runs the checks, reads the results and gives you a prioritised fix list.

Made by [Doruva](https://doruva.com). Free and open source (GPL-2.0-or-later).

## What's inside

**Connector: Doruva SEO**, Doruva's hosted MCP server at `https://mcp.doruva.com/seo` ([source](https://github.com/doruva/doruva-seo-mcp)), with seven read-only tools:

| Tool | What it does |
| --- | --- |
| `audit_page` | On-page report: title and meta description with estimated pixel widths, canonical, meta robots and X-Robots-Tag, headings, Open Graph and X cards, images, JSON-LD, and a prioritised fix list |
| `crawl_site` | Polite, robots.txt-aware crawl (up to 100 pages per call): broken internal links, redirect chains, duplicate titles and descriptions, missing H1s, noindex pages, canonical mismatches, pages missing from the sitemap |
| `validate_schema` | Extracts and checks JSON-LD structured data, including `@graph` |
| `check_robots` | Reads robots.txt and decides whether a crawler may fetch a URL |
| `check_sitemap` | Finds, parses and sanity-checks XML sitemaps |
| `check_redirects` | Follows a redirect chain hop by hop and checks host and scheme variants |
| `pagespeed` | Core Web Vitals and Lighthouse results from Google PageSpeed Insights |

**Skills** that teach Claude how to use the tools well:

- `technical-seo-audit`: a whole-site audit in a fixed order, reported as *fix now / fix soon / improve*
- `page-seo-review`: one page, with copy-ready title and meta description suggestions that fit Google's pixel limits
- `schema-review`: JSON-LD problems plus corrected, ready-to-paste markup that only uses facts from the page

No installation, account or API key is needed. The plugin works in Claude chat, Cowork and Claude Code.

## Fair use

The hosted server is free. To keep it fast for everyone it allows 30 tool calls a minute and 10 crawls an hour per user, and crawls of up to 100 pages. For larger crawls, local development sites or Google Search Console data, run the open-source server on your own computer: see [doruva-seo-mcp](https://github.com/doruva/doruva-seo-mcp#install).

## What the plugin runs, sends and fetches

- **Runs:** nothing on your computer. The skills are plain instructions, and the tools run on Doruva's hosted server.
- **Sends to Doruva's server:** the tool calls Claude makes, which contain the URLs you ask about and tool options. The server does not log or store them; see the privacy policy.
- **Fetches:** Doruva's server fetches the public pages, robots.txt files and sitemaps you ask about, with the `DoruvaSEO-MCP` user agent. Private and local network addresses are refused.
- **Third parties:** traffic passes through Cloudflare. The `pagespeed` tool sends the tested URL to Google PageSpeed Insights.
- **Not collected:** no account, cookies, tracking, conversation data or file access.

Privacy policy: [doruva-seo-mcp/PRIVACY.md](https://github.com/doruva/doruva-seo-mcp/blob/main/PRIVACY.md#hosted-server)

## Support

Email bilgi@doruva.com or open an issue at [doruva/doruva-seo-mcp](https://github.com/doruva/doruva-seo-mcp/issues).

## License

GPL-2.0-or-later. See [LICENSE](LICENSE). Copyright Doruva.
