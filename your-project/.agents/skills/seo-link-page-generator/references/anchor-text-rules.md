# Anchor Text Rules

Rules for selecting and applying anchor text to outbound links on generated backlink pages.

---

## Anchor Text Types

| Type | Description | Example | Max % of Links |
|---|---|---|---|
| Exact Match | Keyword exactly matches target page topic | "buy running shoes" | 20% |
| Partial Match | Keyword partially matches topic | "best running shoes online" | 30% |
| Branded | Site name or brand | "Nike Store" | 20% |
| Naked URL | Raw URL as anchor | "example.com" | 10% |
| Generic | Non-descriptive text | "click here", "read more" | 10% |
| Long-tail | Full phrase / question | "where to buy running shoes for beginners" | 10% |

---

## Selection Rules

1. **One anchor type per link** — do not mix exact + partial on the same `<a>` tag
2. **No duplicate anchors on a single page** — every link on the page must have different anchor text
3. **No duplicate anchors across pages** — the same anchor text should not appear on more than 2 pages in the same output batch
4. **Primary keyword = first link** — the first outbound link on each page should use the primary keyword from `keywords.csv`
5. **Exact match limit** — no more than 1 exact-match anchor per page
6. **Avoid over-optimization** — if a page has 3 links, use: 1 exact/partial + 1 branded + 1 generic or long-tail

---

## Forbidden Anchors

- Do not use anchor text that is purely numbers or special characters
- Do not use misleading anchors (anchor says "discount" but link goes to unrelated page)
- Do not use anchors longer than 10 words
- Do not use anchors that are identical to the page's H1

---

## Formatting Rules

- Anchor text must be wrapped in `<a href="..." rel="...">...</a>`
- `rel` attribute:
  - Use `rel="dofollow"` only when explicitly allowed by platform rules
  - Default to `rel="nofollow"` for all outbound links unless instructed otherwise
  - For sponsored/affiliate links always use `rel="sponsored nofollow"`
- Links must open in the same tab (`target` omitted) unless the brief specifies otherwise
- Anchor text must be natural-sounding within the surrounding sentence

---

## Keyword Matching Logic

From `keywords.csv`:
- `intent = informational` → use long-tail or partial match anchor
- `intent = commercial` → use exact match or partial match anchor
- `intent = navigational` → use branded anchor
- `intent = transactional` → use exact match anchor (one per page max)

---

## Example (Correct)
```html
<p>
  If you're looking for the best options, check out this 
  <a href="https://example.com/shoes" rel="nofollow">guide to running shoes</a> 
  or visit the <a href="https://example.com" rel="nofollow">Nike Store</a> directly.
</p>
```

## Example (Incorrect — Do Not Do This)
```html
<!-- Duplicate anchor text on same page -->
<a href="https://example.com/shoes" rel="nofollow">buy running shoes</a>
<a href="https://example.com/sale" rel="nofollow">buy running shoes</a>
```
