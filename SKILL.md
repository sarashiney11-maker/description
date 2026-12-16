---
name: description
description: Generate an English Amazon-style product long description from raw selling points, then render it as a paste-ready plain HTML description module using simple paragraph and bold tags. Trigger when the user provides product features, bullet points, specs (size, color, material, dimensions, load capacity, assembly, etc.) and asks for a product detail description, listing description, description copy, description paragraph block, or description HTML code for Amazon or other e-commerce listings. Outputs English Amazon copy plus plain paragraph-and-bold HTML code; does not create deployed web pages, does not generate video.
---

# Amazon Description HTML Generator

Turn raw product selling points into a structured English long description, then render it as a paste-ready plain HTML description module (`<p>` and `<strong>` tags only) for Amazon product detail pages.

## Workflow

### 1. Collect inputs

Gather: product type/category, brand name (optional), selling points/features, specs (size, color, material, dimensions, weight capacity, assembly, etc.), and target use cases.

- Ask only for missing essentials that change the copy; infer everything else from the provided points.
- Never invent specs that are not provided: dimensions, capacity, materials, certifications, counts, and colors must come from the user input. If a spec is missing, omit it rather than guessing.

### 2. Draft the English long description

Follow `references/copywriting-guide.md` for the exact skeleton, tone, compliance rules, and full worked examples.

Required structure:

1. Headline: `Why Choose Our <Product>?`
2. Feature blocks: a bold Title Case header ending in a colon, followed by one benefit-led paragraph per selling point.
3. `Product Specifications` block: list the provided specs (Size, Color, and any others given).
4. `Core Advantages`: a comma-separated list of short keyword phrases summarizing the feature blocks.

### 3. Render the Amazon-compatible HTML

Follow `references/html-rules.md` for the plain tag whitelist and forbidden elements. Use `assets/description-template.html` as the paste-ready skeleton and replace every placeholder with the drafted copy.

### 4. Deliver

- Provide the plain-text description first when the user asks for copy; otherwise deliver the HTML directly.
- Wrap the final HTML in a single code block so it can be copied into the Amazon description backend.
- Do NOT deploy to a webpage, do NOT generate video, do NOT add hotlinked images, external CSS, fonts, or JavaScript.
- If the user asks for a standalone preview webpage or a deployed link, switch to the `html` skill instead of this one.

## Resources

- `references/copywriting-guide.md` — English copy structure, writing rules, compliance bans, and two full worked examples.
- `references/html-rules.md` — Amazon description plain-tag whitelist, forbidden elements, and pre-delivery checklist.
- `assets/description-template.html` — paste-ready plain `<p>`/`<strong>` HTML boilerplate with placeholders.

## Pre-delivery checklist

- [ ] Every spec in the copy exists in the user-provided input; no invented numbers, materials, or claims.
- [ ] No unverifiable superlatives or prohibited claims (see copywriting-guide.md).
- [ ] HTML uses only `<p>`/`<strong>`/`<br>`/`<em>`; no layout tags, style attributes, `class`, `id`, or external resources.
- [ ] Tags are closed and correctly nested; no layout or styling tags remain.
- [ ] `Core Advantages` match the drafted feature blocks.
- [ ] Special characters escaped: `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;` inside text.
