---
name: technical-seo-audit
description: Run a technical SEO audit of a whole website with the Doruva SEO tools and return a prioritised fix list. Use when the user asks to audit, check or review a site's SEO, find crawl or indexing problems, broken links, redirect chains, duplicate titles, or asks "what's wrong with my site's SEO".
---

# Technical SEO audit

Audit a site with the `doruva-seo` MCP tools, then report what to fix, most important first. Write the report in the user's language.

## Inputs

- A domain or start URL. If the user gives a bare domain, use `https://` and the domain.
- Optional: how many pages to crawl. Default to 50; go up to 200 only if the user asks for a deeper crawl. The crawler is capped at 500.

## Steps

1. **Access rules.** Call `check_robots` for the home page. If Googlebot is blocked from `/`, say so first: nothing else matters until that is fixed.
2. **Redirects and canonical host.** Call `check_redirects` for the home page with `check_variants` on. Flag chains longer than one hop and http/https or www/non-www variants that don't end on the same URL.
3. **Sitemaps.** Call `check_sitemap`. Note missing sitemaps, sitemaps not listed in robots.txt, invalid or future lastmod dates, and sampled URLs that redirect, return errors, are noindexed or are canonicalised elsewhere.
4. **Crawl.** Call `crawl_site` with the start URL and `max_pages`. Collect broken internal links (with the pages that link to them), redirect chains, duplicate titles and descriptions, missing titles, descriptions and H1s, noindex pages, canonical mismatches, thin pages, orphan candidates (sitemap URLs that no crawled page links to) and indexable pages missing from the sitemap. If the crawl stopped at its page or time limit, say that orphan candidates may simply be outside the crawled area.
5. **Key templates.** Call `audit_page` on the home page and on one page of each main template you saw in the crawl (for example a category, a product or an article). Do not audit every page.
6. **Speed.** Call `pagespeed` for the home page with `strategy` set to `mobile`. If the quota is exhausted, say so and continue without it.
7. **Search Console (optional).** If `gsc_list_sites` shows the site is configured, call `gsc_sitemaps` and inspect two or three important URLs with `gsc_inspect_url`. If it is not configured, skip this step and mention that connecting Search Console adds index coverage data.

## Report

Start with a three-line summary: overall state, the single most important problem, and how many issues were found.

Then list issues in three groups:

- **Fix now:** anything that blocks crawling or indexing, broken internal links, server errors, wrong canonicals, noindex on pages that should rank.
- **Fix soon:** redirect chains, duplicate or missing titles and descriptions, missing H1s, sitemap problems, poor Core Web Vitals.
- **Improve:** title and description length, image alt text, structured data gaps, internal linking.

For each issue give: what is wrong, which URLs (show up to five and say how many more), why it matters in one sentence, and the concrete fix. Quote numbers from the tool output; do not estimate.

End with what you did not check (for example pages beyond the crawl limit, or Search Console when it is not connected).

## Notes

- Tools only read public pages. Requests to private and local addresses are blocked unless the user enabled that option in the plugin settings.
- Keep crawls polite: do not raise `max_pages` above what the user asked for.
