# MyTownDungeon — Landing Page

Single-file static landing page for the MyTownDungeon project, ready to deploy on
GitHub Pages.

## Before deploy — 2 edits

1. **Domain / email**: in `index.html`, replace `mytowndungeon.com` and
   `contact@mytowndungeon.com` with your real domain (search & replace).
2. **Screenshots**: put 2–3 game screenshots in a `screenshots/` folder named
   `01.png`, `02.png`, `03.png`. (The page still works without them, but it looks
   empty — add at least one.)
   - Recommended: 16:10 aspect, ~1600px wide, compressed to < 500 KB each.

## Deploy to GitHub Pages

```bash
# from this folder (c:\Claude\mytowndungeon-site)
git init
git add .
git commit -m "MyTownDungeon landing page"
git branch -M main
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/mytowndungeon-site.git
git push -u origin main
```

1. Create a new **public** repo on GitHub named `mytowndungeon-site` (do NOT add a
   README when creating it — this repo already has one).
2. Run the commands above (swap in your username).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** →
   Branch `main` / folder `/ (root)` → **Save**.
4. Wait ~1 minute → site is live at
   `https://<YOUR_GITHUB_USERNAME>.github.io/mytowndungeon-site/`

That URL alone is enough for the Microsoft for Startups application.

## (Optional) Connect your custom domain

If you want `https://mytowndungeon.com` instead of the github.io URL:

1. GitHub repo → **Settings → Pages → Custom domain** → enter `mytowndungeon.com`
   → Save. (This creates a `CNAME` file in the repo.)
2. In **Cloudflare → your domain → DNS**, add:
   - `CNAME` · name `www` · target `<YOUR_GITHUB_USERNAME>.github.io`
   - For the apex (`mytowndungeon.com`): `CNAME` · name `@` · target
     `<YOUR_GITHUB_USERNAME>.github.io` (Cloudflare flattens CNAME at the apex).
   - Set these records to **DNS only (grey cloud)**, not proxied — GitHub Pages
     issues its own TLS certificate.
3. Back in GitHub Pages settings, wait for the check to pass, then tick
   **Enforce HTTPS**.

DNS can take a few minutes to a couple of hours to propagate.
