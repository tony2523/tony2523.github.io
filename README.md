# tonyhou.com

A static HTML rebuild of [tonyhou.com](https://tonyhou.com), made to replace the
Squarespace site so it can be hosted for free on **GitHub Pages**.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole page (one screen: header, "Think Imagine Create" hero, links). |
| `styles.css` | All styling. |
| `favicon.ico` / `favicon.png` | Browser tab icon (taken from the original site). |
| `CNAME` | Tells GitHub Pages to serve the site at `tonyhou.com`. |
| `.nojekyll` | Disables GitHub's Jekyll processing (serve files exactly as-is). |

## Preview locally

```bash
cd tonyhou-website
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. **Create a repo** on GitHub (e.g. `tonyhou-website`). Public repos get Pages free.
2. **Push these files** to the `main` branch:
   ```bash
   cd tonyhou-website
   git init
   git add .
   git commit -m "Static rebuild of tonyhou.com"
   git branch -M main
   git remote add origin https://github.com/<your-username>/tonyhou-website.git
   git push -u origin main
   ```
3. In the repo: **Settings → Pages**.
   - **Source:** "Deploy from a branch"
   - **Branch:** `main` / `/ (root)` → Save
4. Wait ~1 minute. Your site appears at `https://<your-username>.github.io/tonyhou-website/`.

## Point tonyhou.com at GitHub Pages

The included `CNAME` file already requests `tonyhou.com`. To make it live:

1. **Settings → Pages → Custom domain:** enter `tonyhou.com` → Save.
2. At whoever manages your **DNS for tonyhou.com**, set these records:

   **Apex domain (`tonyhou.com`) — four A records:**
   ```
   A   @   185.199.108.153
   A   @   185.199.109.153
   A   @   185.199.110.153
   A   @   185.199.111.153
   ```
   **(optional, IPv6) four AAAA records:**
   ```
   AAAA  @  2606:50c0:8000::153
   AAAA  @  2606:50c0:8001::153
   AAAA  @  2606:50c0:8002::153
   AAAA  @  2606:50c0:8003::153
   ```
   **`www` subdomain — one CNAME:**
   ```
   CNAME  www  <your-username>.github.io
   ```
3. Back in **Settings → Pages**, tick **Enforce HTTPS** once the certificate is issued
   (can take up to ~24h after DNS propagates).

## ⚠️ Before you cancel Squarespace — check who owns the domain

- **If `tonyhou.com` is registered through Squarespace Domains:** cancelling the
  Squarespace *website* subscription is fine, but **do not let the domain
  registration lapse**. Either keep paying the (small) domain-only fee, or
  **transfer the domain out** to a registrar like Cloudflare, Namecheap, or
  Porkbun *first*. Cancelling everything would release the domain.
- **If the domain is registered elsewhere** (e.g. GoDaddy, Cloudflare): you can
  cancel Squarespace freely. Just update the DNS records above at that registrar.

Recommended order: deploy to GitHub Pages → update DNS → confirm the live site
loads at `tonyhou.com` over HTTPS → *then* cancel the Squarespace site plan.

## A note on the font

The original uses **Adobe Garamond Pro**, served via Squarespace's Adobe Fonts
(Typekit) account — which won't work once you leave Squarespace. This rebuild
uses **EB Garamond** (free, via Google Fonts), the closest faithful match. It
looks essentially identical.

If you want pixel-exact Adobe Garamond Pro:
1. Create a free [Adobe Fonts](https://fonts.adobe.com) account, make a "Web
   Project" with Adobe Garamond Pro, and copy its `<link>` embed code.
2. In `index.html`, replace the Google Fonts `<link>` with your Adobe one.
3. In `styles.css`, the `--serif` variable already lists `"Adobe Garamond Pro"`
   first, so it'll be used automatically.

## Editing content

Everything you'd want to change lives in `index.html`:
- The nav links and social icons are in `<header>`.
- The headline and paragraph are in `<section class="hero">`.
