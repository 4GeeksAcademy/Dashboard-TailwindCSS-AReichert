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