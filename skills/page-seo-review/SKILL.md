---
name: page-seo-review
description: Review the on-page SEO of a single URL with the Doruva SEO tools and propose a better title, meta description and fixes. Use when the user shares one page and asks to check its SEO, improve its title or description, or optimise it for a keyword.
---

# Page SEO review

Review one page and give concrete, copy-ready improvements. Write in the user's language, and write suggested titles and descriptions in the page's language.

## Steps

1. Call `audit_page` with the URL.
2. Call `validate_schema` with the same URL.
3. If the user cares about speed or the audit shows a slow response, call `pagespeed` with `strategy` set to `mobile`.
4. If the user named a target keyword, check where it appears in the title, H1, other headings, URL and meta description.

## What to report

- **Indexability:** status code, meta robots, X-Robots-Tag and canonical. If the page is not indexable, say this first.
- **Title:** the current title with its character count and estimated pixel width from the tool. Suggest two alternatives that stay under about 580 px, put the main topic or keyword first and read naturally.
- **Meta description:** the current one with its pixel width. Suggest one alternative under about 920 px that says what the page offers and why to click.
- **Headings:** exactly one H1 that matches the page topic, and no skipped levels.
- **Social tags:** missing Open Graph or X card tags.
- **Images:** images without alt text, and whether they look decorative or meaningful.
- **Structured data:** errors and missing recommended properties from `validate_schema`.
- **Speed:** the Core Web Vitals and lab metrics `pagespeed` returns, if you ran it, with the top one or two opportunities.

Finish with a short checklist of changes in priority order. Use the numbers the tools return; do not guess pixel widths or scores.
