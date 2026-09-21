# Deploying to Vercel

This folder is a plain static site. No build step, no framework.

Pages:
- `index.html` — landing
- `about.html`
- `goodreads.html`, `di-circle.html`, `queer-arts.html` — case studies

## Easiest: drag & drop

1. Download this folder (the `deploy` zip).
2. Unzip it.
3. Go to https://vercel.com/new → scroll to the bottom → **Deploy a folder** / drag the unzipped folder onto the drop zone.
4. Vercel gives you a `*.vercel.app` URL in ~20 seconds.

## Or: Vercel CLI

```bash
npm i -g vercel
cd deploy
vercel        # preview URL
vercel --prod # production URL
```

When asked for settings: framework = **Other**, build command = *(leave empty)*, output directory = `./`.

## Or: GitHub (best if you'll keep editing)

1. Create a new GitHub repo, push the contents of this folder to the root.
2. On Vercel: **Add New → Project → import that repo**.
3. Framework preset: **Other**. No build command. Output directory: `./`.
4. Every push auto-deploys.

## Custom domain

Vercel project → Settings → Domains → add e.g. `alysecho.com`, then point the registrar's
nameservers (or an A/CNAME record) at Vercel as instructed on that screen.

## Notes

- Everything is relative-path, so it works from any subfolder or domain.
- Google Fonts and Spotify embeds load from the network — fine on any HTTPS host.
- To update the site later, re-export from the design project and replace these files.
