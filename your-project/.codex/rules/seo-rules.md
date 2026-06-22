# SEO Rules for Codex

These rules mirror `.claude/rules/seo-rules.md` and must be applied when generating or validating any link page.

## Required Page Elements

| Element | Rule |
|---|---|
| `<title>` | Unique, 50–60 chars, contains primary keyword |
| `<meta name="description">` | Unique, 120–160 chars, contains keyword |
| `<link rel="canonical">` | Self-referencing canonical on every page |
| `<h1>` | Exactly one per page, contains primary keyword |
| `<h2>` | At least 2 per page, contain secondary keywords |
| Body text | Minimum 300 words, max keyword density 2.5% |
| Outbound links | 1–3 per page, unique anchors, all `https://` |
| Open Graph | og:title, og:description, og:url, og:type required |

## Content Rules
- Body content must be unique per page — no copy-paste across pages
- No keyword lists or unnatural keyword insertions
- Do not mention the page is auto-generated
- First 100 words must naturally include the primary keyword

## Link Rules
- Max 3 outbound links per page
- No duplicate anchor text on same page
- No duplicate anchor text used on more than 2 pages in the same batch
- `rel="nofollow"` on all outbound links by default
- All href values must start with `https://`

## Files Required in Output Folder
- `robots.txt` — allow all crawlers
- `sitemap.xml` — list all generated pages with `<lastmod>` = today's date

## Rejection Criteria
Skip and log any page that fails:
- title > 60 chars OR < 50 chars
- meta description > 160 OR < 120 chars
- 0 H1 or more than 1 H1
- body < 300 words
- 0 outbound links or more than 3
- duplicate anchor text within page
- any link URL not starting with `https://`
