# AGENTS — Project Instructions

## Project Overview
This project automates SEO backlink page generation and multi-platform deployment. Agents operating here should read input data, apply SEO rules, generate HTML pages from the template, and route outputs to the correct platform folder.

## Available Skills
- `.agents/skills/seo-link-page-generator/` — core skill for generating link pages

## Input / Output Convention
- **Input**: `workflows/backlink-pages/data/sites.csv`, `workflows/backlink-pages/data/keywords.csv`
- **Output**: `workflows/backlink-pages/output/<platform>/` (one subfolder per platform)
- **Template**: `.agents/skills/seo-link-page-generator/assets/page-template.html`

## Rules to Follow
1. Anchor text must follow `.agents/skills/seo-link-page-generator/references/anchor-text-rules.md`
2. Platform deployment must follow `.agents/skills/seo-link-page-generator/references/platform-rules.md`
3. SEO page structure must follow `.claude/rules/seo-rules.md`

## Agent Behavior
- When asked to generate pages: read CSVs → apply rules → render template → write to output folder
- When asked to deploy: read the relevant `platform-guides/<platform>.md` and follow it step by step
- When asked to validate: check each output file against the SEO checklist in the skill SKILL.md

## Supported Platforms
- `github` → `output/github/`
- `netlify` → `output/netlify/`
- `vercel` → `output/vercel/`
- `cloudflare` → `output/cloudflare/`
