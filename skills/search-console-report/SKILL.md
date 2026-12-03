---
name: search-console-report
description: Turn Google Search Console data into an SEO opportunity report with the Doruva SEO tools. Use when the user asks about their Search Console performance, clicks, impressions, rankings, queries that almost rank, pages losing traffic, or indexing status.
---

# Search Console opportunity report

Use the Search Console tools to find where small changes can bring more clicks. Write in the user's language.

## Before you start

Call `gsc_list_sites`. If Search Console is not configured, explain in two or three sentences that the plugin needs a Google service account key with access to the property (set in the plugin settings), point to the setup steps the tool returns, and stop.

Pick the property that matches the user's site. Domain properties look like `sc-domain:example.com`.

## Steps

1. Call `gsc_search_analytics` for the last 28 days with `dimensions` set to `["query"]`, then again with `["page"]`. Use dates that end two or three days ago, because the newest Search Console data is incomplete.
2. If the user asks about a trend, also fetch the previous 28 days and compare.
3. Call `gsc_sitemaps` for the property.
4. For the two or three pages that matter most to the findings, call `gsc_inspect_url`.

## What to report

- **Almost ranking:** queries with an average position between about 8 and 20 and solid impressions. For each, name the page that ranks and one concrete change, such as covering the query in the title or a section heading, or adding internal links to that page.
- **Low CTR:** queries or pages in the top 5 positions whose CTR is clearly below that of similar positions in the same data. Suggest a better title or meta description.
- **Losing pages:** if you compared periods, the pages with the biggest drop in clicks, with impressions and position before and after.
- **Indexing:** sitemap errors or warnings, and inspected URLs that are not indexed, with the reason the tool gives.

Use the numbers from the tools and say which date range they cover. Do not promise ranking or traffic results.
