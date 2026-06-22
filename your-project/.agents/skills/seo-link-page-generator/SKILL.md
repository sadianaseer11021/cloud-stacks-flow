# Skill: SEO Link Page Generator

## Purpose
Generate SEO-optimized HTML pages that contain keyword-targeted outbound links to specified target sites. These pages are used as backlink assets deployed across multiple hosting platforms.

## Batch Mode — Multi-Platform CSV

Multiple platforms ek sath run karne ke liye `batch-jobs.csv` use karo.

**File location**: `workflows/backlink-pages/data/batch-jobs.csv`

**CSV format**:
```
platform,keyword,target_url,anchor_text,status
```

**Column definitions**:

| Column | Description | Example |
|---|---|---|
| `platform` | Target platform name (github/netlify/vercel/cloudflare/firebase/bitbucket/gitlab/codeberg) | `github` |
| `keyword` | Primary SEO keyword — used for title, H1, and content focus | `IT consulting Atlanta` |
| `target_url` | The URL to link to (must be `https://`) | `https://example.com/page/` |
| `anchor_text` | Exact anchor text to use for the main outbound link | `IT Consulting Atlanta` |
| `status` | Workflow status — `pending` / `done` / `skip` | `pending` |

**Example rows**:
```csv
platform,keyword,target_url,anchor_text,status
github,Infinity Technology Consulting,https://infinitytechconsulting.com/,Infinity Technology Consulting,pending
netlify,IT consulting Atlanta,https://infinitytechconsulting.com/it-consulting-atlanta/,IT Consulting Atlanta,pending
bitbucket,cybersecurity services Atlanta,https://infinitytechconsulting.com/cybersecurity-services-atlanta/,Cybersecurity Services,pending
firebase,atlanta it outsourcing,https://infinitytechconsulting.com/remote-it-support/,atlanta it outsourcing,pending
```

**Processing rules**:
- Only process rows where `status = pending`
- After successful generation, mark row `status = done`
- Skip rows where `status = skip` or `status = done`
- Each row generates one `index.html` saved to `output/<platform>/index.html`
- Each page must be unique — same keyword on different platforms = different content, structure, and angle

## Run Prompt Template

### Single Platform
Ek platform ke liye:

```
Use seo-link-page-generator.

Keyword: [your keyword]
Target URL: [your target URL]
Anchor text: [your anchor text]
Platform: [platform name]

Important:
Create completely unique content for this platform.
Do not reuse previous platform content.
Use a different title, H1, structure, examples, and wording.
Add one natural link to the target URL with the anchor text.
Add 2-3 natural interlinks to other platform URLs from sites.csv.
Save as workflows/backlink-pages/output/[platform]/index.html.
```

### Batch — Multiple Platforms
Saari `pending` rows ek sath process karne ke liye:

```
Use seo-link-page-generator.

Read workflows/backlink-pages/data/batch-jobs.csv.
Process all rows where status = pending.

For each row:
- Use platform, keyword, target_url, anchor_text from that row.
- Create completely unique content — different title, H1, structure, examples, and wording per platform.
- Use the platform-specific writing angle defined in Unique Content Rules.
- Add one natural link to target_url using anchor_text.
- Add 2-3 natural interlinks to other target_urls from the CSV.
- Save as workflows/backlink-pages/output/[platform]/index.html.
- Mark that row status = done after saving.

Do not reuse content across platforms. Each page must be unique.
```

## Inputs
| File | Description |
|---|---|
| `workflows/backlink-pages/data/sites.csv` | Target URLs to link to |
| `workflows/backlink-pages/data/keywords.csv` | Anchor text keywords matched to each site |
| `assets/page-template.html` | HTML template to render each page |

## Output
One `.html` file per target site, saved to `workflows/backlink-pages/output/<platform>/`.

## How to Use This Skill

### Step 1 — Load Input Data
Read `sites.csv` (columns: `site_id, url, niche, page_title, meta_description`) and `keywords.csv` (columns: `site_id, keyword, intent`).

### Step 2 — Match Keywords to Sites
Join on `site_id`. Each page gets 1–3 keywords from `keywords.csv`. Apply rules from `references/anchor-text-rules.md`.

### Step 3 — Generate Page Content
For each site, render `assets/page-template.html` with:
- `{{PAGE_TITLE}}` → value from `sites.csv`
- `{{META_DESCRIPTION}}` → value from `sites.csv`
- `{{H1}}` → derived from `page_title`
- `{{BODY_CONTENT}}` → 300–600 word niche-relevant paragraph block
- `{{LINKS}}` → 1–3 anchor links using matched keywords

### Step 4 — Validate
Each page must pass:
- [ ] Unique title tag (no duplicates across all outputs)
- [ ] Meta description 120–160 characters
- [ ] H1 present and contains primary keyword
- [ ] Body content >= 300 words
- [ ] Outbound links: 1–3, each with unique anchor text
- [ ] No keyword stuffing (keyword density < 3%)

### Step 5 — Save Output
Write files to `output/<platform>/` with filename pattern: `{site_id}-{slug}.html`

## Unique Content Rules

For every run:
1. Treat keyword, target URL, anchor text, and platform as fresh inputs.
2. Never reuse the same article/content from another platform.
3. Write a unique title, meta description, H1, intro, headings, examples, and CTA.
4. Keep the topic same if keyword same ho, lekin wording, structure, headings, and examples different hon.
5. Platform-specific angle use karo:
   - GitHub: technical guide / documentation style
   - Netlify: fast business landing page style
   - Vercel: modern SaaS/service page style
   - Cloudflare: performance/security angle
   - Firebase: app/cloud support angle
   - Bitbucket/GitLab/Codeberg: developer/team operations angle
6. Main target URL par sirf 1-2 natural links do.
7. Interlink 2-3 other platform URLs naturally.
8. Exact-match anchor text ko overuse mat karo.

## SEO Checklist (Run Before Saving)
- [ ] Title tag present and unique
- [ ] Meta description present, 120–160 chars
- [ ] One H1 per page
- [ ] Body >= 300 words
- [ ] 1–3 outbound links with keyword-matched anchor text
- [ ] `rel="nofollow"` or `rel="dofollow"` set per platform rules
- [ ] No duplicate content across output files
- [ ] Canonical tag pointing to page's own URL
- [ ] Open Graph tags (og:title, og:description, og:url)
