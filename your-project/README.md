# SEO Backlink Page Generator — Workflow Project

This project automates the creation and deployment of SEO-optimized backlink pages across multiple hosting platforms (GitHub Pages, Netlify, Vercel, Cloudflare Pages).

## What It Does

1. Reads target sites and keywords from `workflows/backlink-pages/data/`
2. Generates SEO link pages using the HTML template in `.agents/skills/seo-link-page-generator/assets/`
3. Outputs ready-to-deploy files into `workflows/backlink-pages/output/<platform>/`
4. Provides step-by-step deployment guides in `workflows/backlink-pages/platform-guides/`

## Quick Start

```
workflows/backlink-pages/
  data/
    sites.csv      ← add your target URLs here
    keywords.csv   ← add your anchor text keywords here
  output/
    github/        ← generated files for GitHub Pages
    netlify/       ← generated files for Netlify
    vercel/        ← generated files for Vercel
    cloudflare/    ← generated files for Cloudflare Pages
  platform-guides/ ← step-by-step deploy instructions
```

## AI Agent Support

- **Claude Code** — uses `.claude/` skills and rules
- **OpenAI Codex / Codex CLI** — uses `.codex/` prompts and rules
- **Generic Agents** — uses `.agents/` skills

## Platforms Supported

| Platform | Free Tier | Custom Domain | Deploy Method |
|---|---|---|---|
| GitHub Pages | Yes | Yes | Git push |
| Netlify | Yes | Yes | Git / drag-drop |
| Vercel | Yes | Yes | Git / CLI |
| Cloudflare Pages | Yes | Yes | Git / Wrangler |

See `workflows/backlink-pages/platform-guides/` for details on each.
