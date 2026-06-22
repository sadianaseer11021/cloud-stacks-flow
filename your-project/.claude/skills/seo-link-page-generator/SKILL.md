# Claude Skill: SEO Link Page Generator

## Trigger
Invoke this skill when the user asks to:
- Generate backlink pages
- Create link pages from CSV data
- Build SEO pages for deployment
- Produce HTML output for a specific platform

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

## What This Skill Does
Reads `sites.csv` + `keywords.csv`, renders each row through `page-template.html`, validates against SEO rules, and saves output HTML files to the correct platform output folder.

## Step-by-Step Instructions for Claude

### 1. Read Input
```
workflows/backlink-pages/data/sites.csv
workflows/backlink-pages/data/keywords.csv
```

### 2. Group Keywords by site_id
Each `site_id` in sites.csv can have 1–3 rows in keywords.csv.
Select keywords in this priority order: transactional > commercial > informational > navigational.

### 3. For Each Site — Build Page Variables
| Template Variable | Source |
|---|---|
| `{{PAGE_TITLE}}` | `sites.csv → page_title` |
| `{{META_DESCRIPTION}}` | `sites.csv → meta_description` |
| `{{CANONICAL_URL}}` | Constructed from platform base URL + slug |
| `{{H1}}` | Same as page_title (slightly rephrased if needed) |
| `{{BODY_PARAGRAPH_1}}` | Write 80–120 words intro on niche |
| `{{SUBHEADING_1}}` | H2 containing secondary keyword |
| `{{BODY_PARAGRAPH_2}}` | 80–120 words expanding on subtopic |
| `{{LINK_1_*}}` | Primary keyword from keywords.csv |
| `{{SUBHEADING_2}}` | H2 for third topic area |
| `{{BODY_PARAGRAPH_3}}` | 80–120 words |
| `{{LINK_2_*}}` | Secondary keyword (if available) |
| `{{BODY_PARAGRAPH_4}}` | 60–80 words transitioning to close |
| `{{LINK_3_*}}` | Tertiary keyword (if available) |
| `{{CLOSING_PARAGRAPH}}` | 50–80 word summary paragraph |
| `{{FOOTER_TEXT}}` | Generic footer e.g. "© 2025 · Resources" |

### 4. Apply Anchor Text Rules
Reference: `.agents/skills/seo-link-page-generator/references/anchor-text-rules.md`
- Match anchor type to keyword intent
- No duplicate anchors per page
- Set `rel` per platform rules

### 5. Validate Before Saving
Reference SEO checklist in the main SKILL.md at `.agents/skills/seo-link-page-generator/SKILL.md`

### 6. Save File
Filename: `{site_id}-{niche-slug}.html`
Path: `workflows/backlink-pages/output/<platform>/`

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

## Claude-Specific Notes
- Do not ask for confirmation between pages — generate the full batch
- If a CSV row is missing required fields, skip it and report which rows were skipped at the end
- Report a summary table: pages generated, pages skipped, word count range, output path
