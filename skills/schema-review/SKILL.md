---
name: schema-review
description: Check a page's JSON-LD structured data with the Doruva SEO tools and write corrected markup. Use when the user asks about schema, structured data, rich results, JSON-LD errors, or wants schema for an article, product, local business, FAQ or breadcrumb.
---

# Structured data review

Validate the page's JSON-LD and give the user corrected, ready-to-paste markup.

## Steps

1. Call `validate_schema` with the URL. If the user pasted JSON-LD instead of a URL, pass it as `json_ld`.
2. Call `audit_page` with the URL to see what the page actually shows (title, headings, visible text, images), so the markup matches the visible content.

## What to report

- Each JSON-LD block the tool found: its `@type`s, parse errors with line and column, and missing required or recommended properties.
- Mismatches between the markup and the page, for example a product price in the markup that is not on the page, or an article headline that differs from the H1.
- Duplicate or conflicting entities, such as two `Organization` nodes with different names.

Then write one corrected JSON-LD block that:

- uses a single `@graph` with stable `@id` values when there is more than one entity;
- includes only facts that are visible on the page or that the user gave you;
- leaves a clear `TODO` instead of inventing values such as prices, ratings, addresses or dates.

Tell the user to test the result in Google's Rich Results Test and the Schema.org validator before publishing, and that valid markup makes a page eligible for rich results but does not guarantee them.
