# Helm — analytics dashboard

A fast, interactive analytics dashboard in the dark, precision-engineered style of Linear. Single file, no build step, no framework.

**Live demo:** https://nabenns.github.io/helm-dashboard/

## What's actually interactive (not a mockup)
- **Page routing** — Overview / Customers / Revenue switch live in the sidebar
- **Time-range filter** — 7d / 30d / 90d redraws KPIs + charts with different data
- **Customer table** — sort by any column, filter by status (Active/Trial/Churned), live text search
- **Charts** — animated SVG area chart with hover tooltips, signup bar chart, traffic-source donut, MRR-movement chart. All hand-drawn SVG, no chart library.

## Design
Built to Linear's real design tokens: `#08090a` canvas, Inter weight 510 with `cv01/ss03`, indigo `#5e6ad2` as the only chromatic accent, semi-transparent white borders, luminance-stacked surfaces. Fully responsive, `prefers-reduced-motion` aware.

## Stack
Vanilla HTML + CSS + JS. Seeded RNG for stable, organic-looking demo data.
