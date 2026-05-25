# cigar.online Vercel Deployment

## Files included
- `index.html` — renamed from uploaded `index.html.html`
- `logo.png` — generated from uploaded shield logo
- favicon set — favicon.ico, 16x16, 32x32, Apple Touch Icon, Android icons
- `og-image.jpg` — 1200×630 social preview image
- `robots.txt`
- `sitemap.xml`
- `vercel.json`

## Analytics IDs
Real Google Analytics, Google Tag Manager, and Microsoft Clarity IDs cannot be generated without access to your accounts.

Create them here:
1. Google Analytics 4: Admin → Data streams → Web → Measurement ID. Replace `G-XXXXXXXXXX`.
2. Google Tag Manager: Create container → Web. Replace `GTM-XXXXXXX`.
3. Microsoft Clarity: Create project → copy Project ID. Replace `XXXXXXXXXX`.

## Deploy
```bash
npm i -g vercel
cd cigar_online_vercel
vercel login
vercel --prod
```

## Domain
In Vercel: Project → Settings → Domains → Add:
- `cigar.online`
- `www.cigar.online`

DNS at your registrar:
```txt
A      @      76.76.21.21
CNAME  www    cname.vercel-dns.com
```
