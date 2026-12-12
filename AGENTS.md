# AGENTS.md — Creator Dashboard

## Stack Rules (apply to every part)

- Use ONLY HTML + Tailwind CSS v4. No React, Vue, Svelte, Alpine, jQuery, Bootstrap or any other framework. No JavaScript.
- Tailwind v4 through the official CLI (`@tailwindcss/cli`). Do NOT use cdn.tailwindcss.com, the @tailwindcss/browser script, a tailwind.config.js file, or v3 directives (`@tailwind base/components/utilities`). In v4 the CSS entry is `@import "tailwindcss";` and design tokens go in an `@theme { }` block.
- Charts: Charts.css (CSS-only), installed with npm. It is the ONLY non-Tailwind CSS allowed.
- No custom CSS classes. No `style=""` except the CSS variables Charts.css needs (--size, --start, --color).
- If any instruction conflicts with these rules, STOP and inform.

## Component Contracts

### KPI Card
- `<article>` element
- Contains: label, big value, delta badge (▲/▼ + % + text, never colour alone), comparison line
- Identical classes in every card

### Widget Box
- `<section aria-labelledby>` element
- Contains: `<h3>` header row + body
- Body contains `<figure>` + `<figcaption>` for charts

### Data Table
- Wrapper `<div>` with `overflow-x-auto`
- Contains `<table>` with `<caption>`, `<thead>`, `<th scope="col">`
- Numbers are right-aligned with `tabular-nums`

### Page Outline
- One `<h1>`
- `<header>`
- `<aside>` with `<nav>`
- `<main>` with 3 `<section>`s (one `<h2>` each)
- `<footer>`

### Breakpoints
- Mobile-first approach
- Only sm, md, lg, xl breakpoints

## Colour rules

- **Palette**: The @theme block defines the full colour palette. Never hardcode hex values in className strings (no `*-[#abc]` arbitrary values). Use only the custom tokens: `forest`, `brand`, `brand-dark`, `mint`, `mint-soft`, `lime`, `page`, `line`, `ink`, `muted`, `product-a`, `product-b`, `product-c`, `instagram`, `tiktok`, `youtube`, `danger`, `warning`, `success`.
- **60/30/10**: Background = `page` (60 %), cards/surfaces = `white` (30 %), accent = `brand` (10 %). Sidebar uses `forest`.
- **Products and platforms** use dedicated tokens by name (never generic colours): `product-a`, `product-b`, `product-c` for product bars; `instagram`, `tiktok`, `youtube` for platform bars.
- **Status never by colour alone**: Always pair semantic colour (danger, warning, success) with a text label or icon (▲ ▼ ■) so meaning is clear without colour perception.
- **Lime** (`lime`) is used only on dark backgrounds (forest sidebar) for focus outlines. Do not use lime as a text or background colour on white/light surfaces.
- **Built-in palette** (`red-*`, `green-*`, `yellow-*`, etc.) is allowed only for tinted background variants when no @theme token exists (e.g. `bg-red-50` for a red-tinted badge background). In those cases, pair with a @theme text colour like `text-danger`.