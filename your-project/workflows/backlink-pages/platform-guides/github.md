# GitHub Pages Deployment Guide

## Prerequisites
- GitHub account (free)
- Git installed locally
- Files generated in `output/github/`

---

## Step 1 — Create a New Repository
1. Go to github.com → click **New repository**
2. Name it anything (e.g., `my-link-pages`)
3. Set to **Public** (required for GitHub Pages on free accounts)
4. Do NOT initialize with README (you'll push your own files)
5. Click **Create repository**

## Step 2 — Push Your Files

```bash
cd workflows/backlink-pages/output/github
git init
git add .
git commit -m "Initial link pages"
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

## Step 3 — Enable GitHub Pages
1. Go to your repo on GitHub
2. Click **Settings** → scroll to **Pages** (left sidebar)
3. Under **Source**, select: `Deploy from a branch`
4. Branch: `main` | Folder: `/ (root)`
5. Click **Save**
6. Your site will be live at: `https://YOUR_USERNAME.github.io/YOUR_REPO/`

## Step 4 — Custom Domain (Optional)
1. In `output/github/`, create a file named `CNAME` containing only your domain:
   ```
   yourdomain.com
   ```
2. Commit and push the `CNAME` file
3. In your domain registrar, add a CNAME DNS record:
   - Name: `www` → Points to: `YOUR_USERNAME.github.io`
   - Or for apex domain: add 4 A records pointing to GitHub's IPs:
     ```
     185.199.108.153
     185.199.109.153
     185.199.110.153
     185.199.111.153
     ```
4. Back in GitHub Pages settings, enter your custom domain and check **Enforce HTTPS**

## Step 5 — Submit Sitemap to Google Search Console
1. Go to search.google.com/search-console
2. Add your GitHub Pages URL as a property
3. Go to Sitemaps → Enter `sitemap.xml` → Submit

## Troubleshooting
- Pages not updating? Wait 2–5 minutes after push; GitHub Pages deploys are not instant
- Custom domain not working? DNS propagation can take up to 48 hours
- 404 on pages? Make sure files are at root level (not in a subfolder) or that your paths are correct

---

**Output folder**: `workflows/backlink-pages/output/github/`
**Live URL pattern**: `https://{username}.github.io/{repo}/{site_id}-{slug}.html`
