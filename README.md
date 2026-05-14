# Cincy Fence Company, LLC

Marketing site for Cincy Fence Company — Cincinnati's residential & commercial fence builders.

Single-page static site with GSAP scroll animations. No build step.

## Stack

- Plain HTML + CSS (no framework)
- [GSAP 3.12.5](https://gsap.com/) + ScrollTrigger via CDN
- [Geist](https://vercel.com/font) + Instrument Serif via Google Fonts

## Local preview

Open `index.html` in a browser, or serve it with anything:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy to Vercel

This repo is a static site — Vercel auto-detects and deploys with no build step.

### One-time setup

1. Push this repo to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new), import the repo.
3. Framework Preset: **Other** (Vercel will auto-detect static).
4. Build Command: *(leave empty)*
5. Output Directory: *(leave empty — defaults to project root)*
6. Click **Deploy**.

Every push to `main` redeploys automatically. PRs get preview URLs.

### Custom domain

In Vercel → Project → Settings → Domains, add `cincyfence.com` (or whatever).
Vercel gives you the DNS records to set at your registrar.

## File layout

```
.
├── index.html          # the entire site
├── assets/
│   ├── fence-aluminum.jpg
│   └── fence-vinyl.jpg
├── vercel.json         # cache headers for assets
└── README.md
```

## Edit checklist before launch

- [ ] Replace placeholder phone `(513) 555-1928` in `index.html`
- [ ] Replace placeholder email `quote@cincyfence.co`
- [ ] Confirm "Est. 2011" or update founding year
- [ ] Replace the 6 review quotes & names with real Google reviews (with permission)
- [ ] Wire the `<form>` to a real backend (Formspree, Resend, Vercel Functions, etc.)
- [ ] Add `favicon.ico` to project root
- [ ] Add Open Graph meta tags + share image
