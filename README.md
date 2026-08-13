# urg-aps-gmc-verify

Simple static homepage for Google Merchant Center website verification via GitHub Pages.

## Deploy

1. Create a GitHub repo (public) named `urg-aps-gmc-verify` (or any name).
2. Push this folder.
3. GitHub → **Settings → Pages → Deploy from branch `main` / root**.
4. Site URL will be like: `https://YOUR_USER.github.io/urg-aps-gmc-verify/`
5. In Merchant Center, use that URL as your website.
6. Choose **HTML tag** verification, copy the meta tag into `index.html` `<head>`, push again, then click Verify.

## HTML file method (alternate)

If Google gives you a file like `googleXXXX.html`, drop it in this folder (same level as `index.html`), push, then verify.
