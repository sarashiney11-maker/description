# Amazon Description HTML Rules

## Table of contents

- [Allowed tags](#allowed-tags)
- [Forbidden elements](#forbidden-elements)
- [Text escaping](#text-escaping)
- [Snippet structure](#snippet-structure)
- [Pre-delivery checklist](#pre-delivery-checklist)

## Allowed tags

Plain semantic markup only:

- `p` — one paragraph per feature block or spec line.
- `strong` — bold headline and feature header.
- `br` — line break inside a paragraph only when needed.
- `em` — italic emphasis only when needed.

No other tags by default.

## Forbidden elements

- No layout/container tags: `div`, `span`, `table`, `tr`, `td`, `th`, `h2`, `h3`, `ul`, `ol`, `li`.
- No styling: no inline `style="..."`, no `class`, no `id`.
- No `<style>`, `<script>`, `<iframe>`, `<form>`, `<link>`, `<meta>`, `<img>`, SVG, CSS `url()`, hotlinked resources, or JavaScript event handlers.
- No deployed-page wrapper: no `<!DOCTYPE>`, `<html>`, `<head>`, `<body>`.

## Text escaping

- Escape `&` as `&amp;`, `<` as `&lt;`, `>` as `&gt;` inside visible text.
- Apostrophes, quotation marks, and inch marks (`"`) stay as-is.

## Snippet structure

1. Headline: `<p><strong>Why Choose Our <Product>?</strong></p>`
2. Feature block: one `<p>` per selling point; `<strong>Header:</strong>` sits immediately before the body in the same paragraph.
3. Specs: `<p><strong>Product Specifications</strong></p>` followed by one plain `<p>Label: Value</p>` per provided spec.
4. Core Advantages: one plain `<p>Core Advantages: phrase, phrase, ...</p>`.

## Pre-delivery checklist

- Only `p`, `strong`, `br`, `em` tags appear; no styling attributes or layout tags.
- Tags are closed and correctly nested.
- Every `{{placeholder}}` has been replaced; no leftover placeholders.
- Ampersands are escaped; other characters stay as-is.
- The snippet is a standalone HTML fragment ready to paste into the Amazon description backend.
