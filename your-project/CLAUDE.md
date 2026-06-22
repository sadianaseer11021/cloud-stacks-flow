# SEO Backlink Page Generator — Full Workflow

## What This System Does
Automatically generates 1500+ word SEO backlink pages for 16 hosting platforms, then deploys them — all from simple inputs. Each page has a logo, brand color theme, unique content, and a circular interlink structure.

---

## HOW TO START — Claude Will Ask Everything

When user says **"new project"** or **"start"** or **"campaign shuru karo"**, Claude must follow this exact conversation flow:

---

### STEP 1 — Check Credentials (One-Time Only)

Read `workflows/backlink-pages/data/credentials.csv`.

**If credentials.csv has empty field1_value columns (not yet filled):**
→ Say to user:
> "Pehle ek baar apne platform accounts ki details chahiye. Yeh sirf ek baar save hongi — agli baar seedha project details se shuru karein ge.
>
> Please share karein:"
>
> 1. **GitHub** — Personal Access Token + GitHub username
> 2. **Netlify** — API Token (app.netlify.com → User Settings → Personal Access Tokens)
> 3. **Vercel** — API Token (vercel.com → Settings → Tokens)
> 4. **Cloudflare** — API Token + Account ID
> 5. **GitLab** — Username + Personal Access Token
> 6. **Bitbucket** — Username + App Password
> 7. **Firebase** — Project ID (firebase login browser se ho jayega)
> 8. **Render** — API Token
> 9. **Replit** — API Token
> 10. **Amazon S3** — Access Key + Secret Key + Bucket Name + Region
> 11. **Codeberg** — Username + Token
> 12. **InfinityFree** — FTP Host + Username + Password
> 13. **Kesug** — FTP Host + Username + Password
> 14. **Loveable** — Email + Password
> 15. **LovesToBlog** — FTP Host + Username + Password
> 16. **Wuaze** — FTP Host + Username + Password

→ User shares credentials → Save them into `credentials.csv` → Confirm saved.

**If credentials.csv already has values filled:**
→ Skip credential step. Go directly to Step 2.

---

### STEP 2 — Collect Project Details

Ask user:
> "Project ki details share karein:"
> 1. **Target Site URL** — (e.g. https://yoursite.com/)
> 2. **KWD (Brand Keyword)** — (e.g. Hairelle Fashion) — yahi anchor text hoga money site link ka
> 3. **Niche** — (e.g. women hairstyle ideas)
> 4. **Logo** — image share karein ya file path batayein

---

### STEP 3 — Process Logo

- Save logo to: `workflows/backlink-pages/assets/images/[brand-slug]-logo.[ext]`
- Read logo image → identify dominant brand color (hex code)
- This color will be used for: H2 headings, links, link-block borders across all pages

---

### STEP 4 — Generate 16 HTML Pages

For each of the 16 platforms:
- Write **1500+ words** of unique niche content
- Use platform-specific writing angle (see Platform Angles section)
- Apply **2 mandatory link blocks:**
  - **Link 1:** `[TARGET URL]` with anchor = `[KWD]` (exact, no variations)
  - **Link 2:** Next platform in interlink wheel with generic anchor
- Apply logo color CSS theme (white background always)
- Embed logo image at top center
- Include: unique title, meta description, canonical URL, OG tags
- Copy logo file into each platform output folder
- Create robots.txt + sitemap.xml in each platform folder
- Save to: `output/[platform]/index.html`

After all 16 done → tell user:
> "✅ Sab 16 pages ban gaye. Ab deploy karta hoon — ek ek karke."

---

### STEP 5 — Auto Deploy (One by One)

Read `credentials.csv`. For each platform in order:

1. Install required CLI tool if not installed (via npm or system installer)
2. Authenticate using saved credentials
3. Deploy files from `output/[platform]/` folder
4. Report live URL to user
5. Move to next platform

**Deployment methods:**

| Platform | Method | CLI Install |
|---|---|---|
| github | `git init` → `git push` → enable Pages via gh API | already installed |
| netlify | `netlify deploy --prod` | `npm i -g netlify-cli` |
| vercel | `vercel --prod` | `npm i -g vercel` |
| cloudflare | `wrangler pages deploy` | `npm i -g wrangler` |
| gitlab | `git push` to gitlab remote | already installed |
| bitbucket | `git push` to bitbucket remote | already installed |
| firebase | `firebase deploy` | `npm i -g firebase-tools` |
| render | API call to create/update service | curl/gh API |
| replit | API upload | curl API |
| amazon | `aws s3 sync` | `pip install awscli` |
| codeberg | `git push` to codeberg remote | already installed |
| infinityfree | FTP upload via curl | curl already available |
| kesug | FTP upload via curl | curl already available |
| loveable | API/dashboard upload | curl API |
| lovestoblog | FTP upload via curl | curl already available |
| wuaze | FTP upload via curl | curl already available |

After all 16 deployed → update `batch-jobs.csv` with status=done and live URLs.

---

### STEP 6 — Final Report

Show user a summary table:

| Platform | Status | Live URL |
|---|---|---|
| github | ✅ Live | https://... |
| netlify | ✅ Live | https://... |
| ... | ... | ... |

Then open all 16 URLs in browser one by one using `Start-Process`.

---

## FOR NEW PROJECT (Credentials Already Saved)

Same flow — but skip Step 1 (credentials already in credentials.csv).
Go straight to Step 2 (project details) → generate → deploy.

---

## WHEN SHARING WITH SOMEONE ELSE

Files to share:
- `credentials.template.csv` — empty template (tell them to fill it)
- All other project/workflow files

The other person:
1. Fills `credentials.csv` with their own accounts (one time)
2. Says "new project" to Claude
3. Claude skips credential step (already filled) → asks project details → generates → deploys automatically

---

## Platform Angles (Unique Content Per Platform)
- **github** — technical / documentation style
- **netlify** — lifestyle landing page style
- **vercel** — modern editorial / trend style
- **cloudflare** — trusted authority style
- **gitlab** — community / shared resource style
- **bitbucket** — personal profile / planning style
- **firebase** — digital hub style
- **render** — results-focused style
- **replit** — creative / exploratory style
- **amazon** — curated / review style
- **codeberg** — open knowledge style
- **infinityfree** — free access / no gatekeeping style
- **kesug** — weekly / seasonal fresh content style
- **loveable** — beauty / self-love style
- **lovestoblog** — personal diary / honest blog style
- **wuaze** — trending / modern style

## Interlink Wheel (Circular — 16 platforms)
github → netlify → vercel → cloudflare → gitlab → bitbucket → firebase → render → replit → amazon → codeberg → infinityfree → kesug → loveable → lovestoblog → wuaze → **back to github**

## Credentials Files
- `data/credentials.csv` — private, never commit to git, never share
- `data/credentials.template.csv` — shareable empty template
- Check credentials.csv before every new project to decide if Step 1 is needed

## Content Rules (Always Apply)
- Minimum 1500 words per page
- White background (#fff) always
- Logo color = CSS theme color for all pages
- KWD = exact anchor text on Link 1 only
- Generic anchor on Link 2 (interlink)
- Unique content per platform — no reuse
- Logo image on every page (top center, max-width 220px)
