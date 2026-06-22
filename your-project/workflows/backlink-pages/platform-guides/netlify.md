# Netlify Deployment Guide

## Prerequisites
- Netlify account (free at netlify.com)
- Files generated in `output/netlify/`

---

## Method A — Drag and Drop (Fastest)

1. Go to [app.netlify.com](https://app.netlify.com)
2. Click **Add new site** → **Deploy manually**
3. Drag your `output/netlify/` folder onto the upload area
4. Netlify generates a random URL (e.g., `amazing-curie-123.netlify.app`)
5. Click **Site configuration** to rename or add a custom domain

## Method B — Git Deploy (Recommended for Updates)

1. Push your `output/netlify/` contents to a GitHub/GitLab repo
2. In Netlify: **Add new site** → **Import an existing project**
3. Connect your GitHub account and select the repo
4. Configure build settings:
   - **Build command**: *(leave blank — plain HTML)*
   - **Publish directory**: `output/netlify`
5. Click **Deploy site**

---

## Custom Domain Setup
1. In Netlify dashboard → **Domain management** → **Add a domain**
2. Enter your domain and click **Verify**
3. Follow DNS configuration instructions (CNAME or nameserver change)
4. Netlify auto-provisions HTTPS via Let's Encrypt (takes ~1 minute)

---

## Optional: `_headers` File
Place in `output/netlify/` to control HTTP headers:
```
/*
  X-Robots-Tag: index, follow
  Cache-Control: public, max-age=86400
  X-Frame-Options: DENY
```

## Optional: `_redirects` File
Place in `output/netlify/` for URL redirects:
```
/old-page  /new-page  301
```

---

## Post-Deploy Steps
1. Visit your Netlify URL and verify 3 random pages render correctly
2. Check that all outbound links are working
3. Submit `sitemap.xml` to Google Search Console
4. In Netlify → Site analytics, enable if available for traffic monitoring

---

**Output folder**: `workflows/backlink-pages/output/netlify/`
**Live URL pattern**: `https://{site-name}.netlify.app/{site_id}-{slug}.html`
