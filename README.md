# Doruva SEO plugin for Claude

Technical SEO tools and step-by-step audit skills for Claude. Ask things like *"audit example.com and tell me what to fix first"*, *"review the SEO of this page for the keyword 'running shoes'"* or *"which of my queries almost rank on page one?"* and Claude runs the checks, reads the results and gives you a prioritised fix list.

Made by [Doruva](https://doruva.com). Free and open source (GPL-2.0-or-later).

## What's inside

**MCP server: Doruva SEO** ([source](https://github.com/doruva/doruva-seo-mcp), [PyPI](https://pypi.org/project/doruva-seo-mcp/)) with 11 tools:

| Tool | What it does |
| --- | --- |
| `audit_page` | On-page report: title and meta description with estimated pixel widths, canonical, meta robots and X-Robots-Tag, headings, Open Graph and X cards, images, JSON-LD, and a prioritised fix list |
| `crawl_site` | Polite, robots.txt-aware crawl (default 50 pages, capped at 500): broken internal links, redirect chains, duplicate titles and descriptions, missing H1s, noindex pages, canonical mismatches, pages missing from the sitemap |
| `validate_schema` | Extracts and checks JSON-LD structured data, including `@graph` |
| `check_robots` | Reads robots.txt and decides whether a crawler may fetch a URL |
| `check_sitemap` | Finds, parses and sanity-checks XML sitemaps |
| `check_redirects` | Follows a redirect chain hop by hop and checks host and scheme variants |
| `pagespeed` | Core Web Vitals and Lighthouse results from Google PageSpeed Insights |
| `gsc_list_sites`, `gsc_search_analytics`, `gsc_inspect_url`, `gsc_sitemaps` | Google Search Console performance, URL inspection and sitemaps (optional, needs a service account key) |

**Skills** that teach Claude how to use the tools well:

- `technical-seo-audit`: a whole-site audit in a fixed order, reported as *fix now / fix soon / improve*
- `page-seo-review`: one page, with copy-ready title and meta description suggestions that fit Google's pixel limits
- `schema-review`: JSON-LD problems plus corrected, ready-to-paste markup that only uses facts from the page
- `search-console-report`: queries that almost rank, low click-through rates, pages losing clicks and indexing problems

## Requirements

The server is a Python package that the plugin starts with [uv](https://docs.astral.sh/uv/getting-started/installation/) (`uvx doruva-seo-mcp==1.0.0`). Install uv once; uv downloads Python and the package the first time the plugin starts.

The plugin runs where local MCP servers run: Claude Code, and Cowork sessions on your own computer. Claude chat in the browser does not start local servers.

## Settings

All settings are optional and appear when you enable the plugin:

- **PageSpeed Insights API key**: raises the PageSpeed quota. Without it the shared public quota is used, which can run out.
- **Search Console service account key**: path to a Google service account JSON key that has been added as a user on your Search Console property. Needed only for the `gsc_*` tools. Setup steps: [Search Console setup](https://github.com/doruva/doruva-seo-mcp#google-search-console-setup).
- **Allow local and private addresses**: off by default. Turn it on to audit a local development site such as `http://localhost:8080`.

## What the plugin runs, sends and fetches

- **Runs:** `uvx doruva-seo-mcp==1.0.0`, which downloads the pinned `doruva-seo-mcp` package and its dependencies from PyPI and starts it on your computer. Nothing else is executed. The skills are plain instructions.
- **Fetches:** the web pages, robots.txt files and sitemaps you ask about, directly from your computer, with a `DoruvaSEO-MCP` user agent. Requests to private, loopback, link-local and cloud metadata addresses are blocked unless you enable the local-address setting. Responses are size and time limited.
- **Sends to Google, only when you use these tools:** the URL you ask about to the PageSpeed Insights API (`pagespeed`), and Search Console API requests for your property, signed with your own key (`gsc_*`).
- **Sends to Doruva:** nothing. There is no telemetry and no account. Your API key and service account key stay on your computer.

Full details: [privacy policy](https://github.com/doruva/doruva-seo-mcp/blob/main/PRIVACY.md).

## Install

From the Claude plugin directory once it is listed, or in Claude Code:

```bash
claude --plugin-dir ./doruva-seo-plugin
```

## License

GPL-2.0-or-later. See [LICENSE](LICENSE). Copyright Doruva.
