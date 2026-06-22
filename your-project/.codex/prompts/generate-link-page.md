# Codex Prompt: Generate Link Page

## Task
You are generating an SEO-optimized HTML backlink page. Follow all instructions below exactly.

## Inputs Available
- `workflows/backlink-pages/data/sites.csv` — target sites (site_id, url, niche, page_title, meta_description)
- `workflows/backlink-pages/data/keywords.csv` — anchor keywords (site_id, keyword, intent)
- `.agents/skills/seo-link-page-generator/assets/page-template.html` — HTML template

## Rules to Follow
1. Read `.codex/rules/seo-rules.md` before generating any content
2. Follow anchor text rules from `.agents/skills/seo-link-page-generator/references/anchor-text-rules.md`
3. Apply platform rules from `.agents/skills/seo-link-page-generator/references/platform-rules.md`

## Output Format
- One `.html` file per row in `sites.csv`
- Filename: `{site_id}-{niche-slug}.html`
- Save to: `workflows/backlink-pages/output/{platform}/`
- Replace `{platform}` with the value provided in the user's instruction (github, netlify, vercel, or cloudflare)

## Template Variable Mapping
Replace each `{{VARIABLE}}` in the template:

| Variable | Value |
|---|---|
| PAGE_TITLE | sites.csv → page_title |
| META_DESCRIPTION | sites.csv → meta_description |
| CANONICAL_URL | https://{domain}/{site_id}-{slug} |
| H1 | Slight rephrasing of page_title (same meaning) |
| BODY_PARAGRAPH_1 | 80–120 word intro paragraph about niche |
| SUBHEADING_1 | H2 containing secondary keyword |
| BODY_PARAGRAPH_2 | 80–120 words on subtopic |
| LINK_1_URL | sites.csv → url |
| LINK_1_ANCHOR | Primary keyword from keywords.csv (intent: transactional or commercial) |
| LINK_1_REL | nofollow (default) |
| LINK_1_INTRO_TEXT | A natural sentence leading into the link |
| LINK_1_SUFFIX | Punctuation or continuation after link |
| SUBHEADING_2 | H2 for related topic |
| BODY_PARAGRAPH_3 | 80–120 words |
| LINK_2_URL | sites.csv → url (same target, different landing path if available) |
| LINK_2_ANCHOR | Secondary keyword (different type from LINK_1_ANCHOR) |
| LINK_2_REL | nofollow |
| BODY_PARAGRAPH_4 | 60–80 words |
| LINK_3_* | Third keyword if available (omit block if not) |
| CLOSING_PARAGRAPH | 50–80 word summary |
| FOOTER_TEXT | © {year} · {niche} Resources |

## Validation Before Output
Run these checks. If any fail, fix the page before saving:
- [ ] Title: 50–60 chars, contains primary keyword
- [ ] Meta description: 120–160 chars, unique
- [ ] One H1, contains primary keyword
- [ ] Total body words >= 300
- [ ] 1–3 outbound links, unique anchor text
- [ ] All links use https://
- [ ] Canonical tag present

## Error Handling
If a `sites.csv` row is missing `url`, `page_title`, or `meta_description`, skip it and log:
`SKIPPED: site_id={id} — missing field: {field}`
