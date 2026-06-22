# Cloudflare Pages Deployment Guide

## Prerequisites
- Cloudflare account (free at cloudflare.com)
- Node.js installed (for Wrangler CLI)
- Files generated in `output/cloudflare/`

---

## Method A — Wrangler CLI (Recommended)

### Install Wrangler
```bash
npm install -g wrangler
```

### Login
```bash
wrangler login
```

### Create Project and Deploy
```bash
npx wrangler pages deploy workflows/backlink-pages/output/cloudflare --project-name=my-link-pages
```

On first run, Wrangler creates the project automatically. Subsequent deploys use the same command.

Your site will be live at: `https://my-link-pages.pages.dev`

---

## Method B — Git Integration

1. Push `output/cloudflare/` contents to a GitHub or GitLab repo
2. Go to [Cloudflare Dashboard](https://dash.cloudflare.com) → **Workers & Pages** → **Create application** → **Pages** → **Connect to Git**
3. Select your repo
4. Configure build settings:
   - **Build command**: *(leave blank)*
   - **Build output directory**: `output/cloudflare`
5. Click **Save and Deploy**

---

## Method C — Direct Upload (No CLI)

1. In Cloudflare Dashboard → **Workers & Pages** → **Create application** → **Pages** → **Upload assets**
2. Enter a project name
3. Drag and drop the entire `output/cloudflare/` folder
4. Click **Deploy site**

---

## Custom Domain
1. In Cloudflare Dashboard → your Pages project → **Custom domains**
2. Click **Set up a custom domain**
3. Enter your domain (must already be on Cloudflare or you'll need to add it)
4. Follow instructions to add CNAME record
5. HTTPS is enforced automatically via Cloudflare

---

## Optional: `_headers` File
Place in `output/cloudflare/` to control HTTP headers:
```
/*
  X-Robots-Tag: index, follow
  Cache-Control: public, max-age=86400
```

## Optional: `_redirects` File
Place in `output/cloudflare/` for URL redirects (same syntax as Netlify):
```
/old-page  /new-page  301
```

---

## Free Tier Limits
- 500 builds per month
- 20,000 files per deployment
- 25 MB max file size per asset
- Unlimited requests and bandwidth

---

## Post-Deploy
1. Visit your `.pages.dev` URL and verify pages render
2. Check outbound links are working
3. Submit `sitemap.xml` to Google Search Console
4. Enable **Cloudflare Web Analytics** (free) for traffic data

---

**Output folder**: `workflows/backlink-pages/output/cloudflare/`
**Live URL pattern**: `https://{project}.pages.dev/{site_id}-{slug}.html`
