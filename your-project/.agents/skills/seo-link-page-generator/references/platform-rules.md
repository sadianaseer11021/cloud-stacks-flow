# Platform Deployment Rules

Rules governing how generated link pages must be configured for each hosting platform.

---

## GitHub Pages

- **Repo type**: Public repo required for free tier custom domain
- **Branch**: Deploy from `main` or `gh-pages` branch
- **Root file**: Must include `index.html` at repo root or inside `/docs` folder
- **Custom domain**: Add `CNAME` file with domain name (no `https://`)
- **HTTPS**: Enforced automatically — all links in pages must use `https://`
- **Output folder**: `workflows/backlink-pages/output/github/`
- **File naming**: `index.html` for root; subpages as `<slug>/index.html` (clean URLs)
- **Config file**: `_config.yml` (if using Jekyll) or none for plain HTML
- **robots.txt**: Place in repo root to control crawling

---

## Netlify

- **Deploy method**: Drag-and-drop folder OR connect Git repo
- **Publish directory**: Set to `output/netlify/` when using Git deploy
- **Custom domain**: Configure in Netlify Dashboard > Domain Settings
- **HTTPS**: Auto-provisioned via Let's Encrypt
- **Redirects**: Use `_redirects` file in publish dir (e.g., `/* /index.html 200` for SPA)
- **Headers**: Use `_headers` file to set `X-Robots-Tag`, `Cache-Control`, etc.
- **Output folder**: `workflows/backlink-pages/output/netlify/`
- **robots.txt**: Place in publish directory root
- **netlify.toml** (optional): For build commands, environment variables, headers

---

## Vercel

- **Deploy method**: `vercel` CLI or Git integration
- **Framework**: Set to "Other" (plain HTML — no build step)
- **Root directory**: Point to `output/vercel/`
- **Custom domain**: Add in Vercel Dashboard > Domains
- **HTTPS**: Automatic
- **vercel.json**: Use for rewrites, redirects, and headers
  ```json
  {
    "cleanUrls": true,
    "trailingSlash": false,
    "headers": [
      {
        "source": "/(.*)",
        "headers": [{ "key": "X-Robots-Tag", "value": "index, follow" }]
      }
    ]
  }
  ```
- **Output folder**: `workflows/backlink-pages/output/vercel/`

---

## Cloudflare Pages

- **Deploy method**: Connect GitHub/GitLab repo OR `wrangler pages deploy`
- **Build command**: Leave blank for plain HTML
- **Build output directory**: `output/cloudflare`
- **Custom domain**: Add in Cloudflare Dashboard > Pages > Custom Domains
- **HTTPS**: Enforced via Cloudflare proxy
- **_headers file**: Use for custom HTTP headers (same syntax as Netlify)
- **_redirects file**: Use for URL redirects (same syntax as Netlify)
- **Output folder**: `workflows/backlink-pages/output/cloudflare/`
- **Note**: Cloudflare Pages has a 20,000 file limit per deployment on free tier

---

## General Rules (All Platforms)

1. All output pages must be valid HTML5
2. All external links must use `https://`
3. Include `robots.txt` allowing all crawlers unless specifically required otherwise
4. Include `sitemap.xml` listing all generated pages
5. All pages must load under 3 seconds (no large unoptimized assets)
6. Do not include JavaScript trackers unless explicitly requested
