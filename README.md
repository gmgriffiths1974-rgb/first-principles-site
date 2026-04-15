# First Principles Deconstructor — Landing Page

## Deploy to Vercel

1. Push this folder to a new GitHub repo (or use Vercel CLI)
2. Connect the repo in Vercel dashboard → New Project
3. Settings are already in vercel.json — no build step needed
4. Enable Vercel Analytics in the project dashboard (Settings → Analytics → Enable)
5. Done. Your landing page is live.

## Tracking

- **Page views**: Vercel Analytics (auto-tracked via the script tag in index.html)
- **Download clicks**: Custom event `skill_download` tracked via Vercel Web Analytics
- View all metrics in your Vercel dashboard under the Analytics tab

## Custom domain (optional)

In Vercel dashboard → Settings → Domains, add a custom domain.
Options: a subdomain of mind-sweep.app (e.g. tools.mind-sweep.app) or a standalone domain.

## Files

- `public/index.html` — the landing page
- `public/first-principles.skill` — the downloadable skill file
- `vercel.json` — Vercel deployment config
