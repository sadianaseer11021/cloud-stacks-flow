# Vercel Deployment Guide

## Prerequisites
- Vercel account (free at vercel.com)
- Node.js installed (for Vercel CLI)
- Files generated in `output/vercel/`

---

## Method A — Vercel CLI (Recommended)

### Install CLI
```bash
npm install -g vercel
```

### Login
```bash
vercel login
```

### Deploy
```bash
cd workflows/backlink-pages/output/vercel
vercel
```

When prompted:
- **Set up and deploy?** → `Y`
- **Which scope?** → Select your account
- **Link to existing project?** → `N` (for first deploy)
- **Project name?** → Enter a name (e.g., `my-link-pages`)
- **In which directory is your code located?** → `.` (current dir)
- **Want to modify these settings?** → `N`

Vercel deploys and gives you a URL like `my-link-pages.vercel.app`.

### Subsequent Deploys (After Updating Files)
```bash
cd workflows/backlink-pages/output/vercel
vercel --prod
```

---

## Method B — Git Integration

1. Push `output/vercel/` contents to a GitHub repo
2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import your GitHub repo
4. Configure:
   - **Framework Preset**: Other
   - **Root Directory**: `output/vercel`
   - **Build command**: *(leave blank)*
   - **Output directory**: `.`
5. Click **Deploy**

---

## Custom Domain
1. In Vercel Dashboard → your project → **Domains**
2. Click **Add** and enter your domain
3. Follow DNS instructions (add CNAME or A records as shown)
4. HTTPS is automatic

---

## Optional: `vercel.json` Config
Place in `output/vercel/` for fine-tuned settings:
```json
{
  "cleanUrls": true,
  "trailingSlash": false,
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Robots-Tag", "value": "index, follow" },
        { "key": "Cache-Control", "value": "public, max-age=86400" }
      ]
    }
  ]
}
```

---

## Post-Deploy
1. Verify pages at your Vercel URL
2. Check outbound links are functional
3. Submit `sitemap.xml` to Google Search Console

---

**Output folder**: `workflows/backlink-pages/output/vercel/`
**Live URL pattern**: `https://{project}.vercel.app/{site_id}-{slug}`
