# tonyhou.com

Static HTML rebuild of [tonyhou.com](https://tonyhou.com), replacing the old
Squarespace site with a free, self-contained site on **GitHub Pages**.

**Status:** live at **https://tony2523.github.io** · custom domain `tonyhou.com`
pending DNS (see below).

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire page — header, "Think Imagine Create" hero, links. SVG icons and the menu script are inline. |
| `styles.css` | All styling. |
| `favicon.ico` / `favicon.png` | Browser-tab icon (bundled locally — nothing loads from Squarespace). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is (no Jekyll build). |

The only external request the page makes is to **Google Fonts** for the EB
Garamond typeface (see [Font](#font)). Everything else is served from this repo.

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## How it's deployed

- **Repo:** `tony2523.github.io` (a GitHub "user site").
- **Live branch:** `master` — GitHub Pages publishes from its root automatically.
- **Backup:** the previous 2019 portfolio site is preserved on the `archive-2019`
  branch.

To publish a change: commit and push to `master`; Pages redeploys in ~1 minute.

## Go live on tonyhou.com

The domain is registered at **GoDaddy** and currently still points at Squarespace.
To switch it to GitHub Pages:

**1. Add these DNS records at GoDaddy** (tonyhou.com → DNS → Manage DNS).
Delete the existing `@` A records that point to Squarespace (`198.x`) first.

```
A      @     185.199.108.153
A      @     185.199.109.153
A      @     185.199.110.153
A      @     185.199.111.153
CNAME  www   tony2523.github.io
```

Optional IPv6 — add as `AAAA` records on host `@`:
`2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`

**2. Set the custom domain on GitHub:** repo → Settings → Pages → Custom domain →
`tonyhou.com` → Save. (This recreates a `CNAME` file in the repo.)

**3. Enforce HTTPS:** tick the box once GitHub finishes issuing the certificate
(minutes to a few hours after DNS propagates).

**4. Cancel Squarespace** — only after `https://tonyhou.com` loads this site.
Keep the GoDaddy domain registration; cancel just the Squarespace site plan.

## Font

The original used **Adobe Garamond Pro** via Squarespace's Adobe Fonts account,
which stops working off Squarespace. This rebuild uses **EB Garamond** (free, via
Google Fonts) — a faithful, near-identical match.

For pixel-exact Adobe Garamond Pro: create a free
[Adobe Fonts](https://fonts.adobe.com) web project with Adobe Garamond Pro, swap
the Google Fonts `<link>` in `index.html` for the Adobe one. The `--serif`
variable in `styles.css` already lists `"Adobe Garamond Pro"` first, so it's used
automatically once available.

## Editing content

Everything editable is in `index.html`:
- Nav links and social icons — in `<header>`.
- Headline and paragraph — in `<section class="hero">`.
