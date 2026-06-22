# Codex Prompt: Deploy to Platform

## Task
Deploy the generated HTML files from `workflows/backlink-pages/output/{platform}/` to the specified hosting platform.

## Pre-Deployment Checklist
Before deploying, verify:
- [ ] All HTML files in the output folder pass SEO validation (title, meta, H1, body >= 300 words)
- [ ] `robots.txt` exists in the output folder
- [ ] `sitemap.xml` exists in the output folder and lists all pages
- [ ] No file has a duplicate title or meta description compared to others in the batch

## Platform-Specific Instructions

### GitHub Pages
1. Create a new GitHub repository (public)
2. Copy all files from `output/github/` to the repo root
3. Enable GitHub Pages: Settings → Pages → Source: `main` branch, `/ (root)`
4. If using a custom domain: add a `CNAME` file with your domain, then configure DNS
5. Guide: `workflows/backlink-pages/platform-guides/github.md`

### Netlify
1. Go to netlify.com → Add new site → Deploy manually
2. Drag the `output/netlify/` folder onto the deploy area
3. Or: connect your repo and set publish directory to `output/netlify`
4. Configure custom domain in Domain Settings if needed
5. Guide: `workflows/backlink-pages/platform-guides/netlify.md`

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel --cwd workflows/backlink-pages/output/vercel`
3. Follow prompts: Framework = Other, Build command = none, Output dir = .
4. Assign custom domain in Vercel Dashboard
5. Guide: `workflows/backlink-pages/platform-guides/vercel.md`

### Cloudflare Pages
1. Cloudflare Dashboard → Pages → Create a project
2. Connect GitHub repo or use Direct Upload
3. For direct upload: `npx wrangler pages deploy output/cloudflare --project-name=<project>`
4. Assign custom domain under Custom Domains tab
5. Guide: `workflows/backlink-pages/platform-guides/cloudflare.md`

## Post-Deploy Verification
After deployment:
- [ ] Visit 3 random pages and confirm they render correctly
- [ ] Check that all outbound links work (no 404s)
- [ ] Confirm HTTPS is active
- [ ] Submit sitemap to Google Search Console
