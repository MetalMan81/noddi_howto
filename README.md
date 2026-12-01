# meetnoddi.com

The public website for noddi, served by GitHub Pages. The quick-start card's
QR code points to **https://meetnoddi.com/guide**, so keep `guide/index.html`
at that path. Everything else can change.

- `index.html`: the home page.
- `guide/index.html`: the owner's guide (setup, faces, settings, gestures).
- `guide/img/`: the face clips (animated WebP, from `tools/face_preview` in
  the firmware repo) and settings page screenshots.
- `CNAME`: the custom domain. Don't delete it.

## Publishing (once)

1. On GitHub, create a **public** repository named `MetalMan81.github.io`
   and push this folder to its `main` branch.
2. In the repository: **Settings > Pages > Build and deployment**, source
   **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Under **Custom domain**, enter `meetnoddi.com` and save.
4. At your domain registrar, add these DNS records for `meetnoddi.com`:
   - Four `A` records for `@`: `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
   - A `CNAME` record for `www` pointing to `metalman81.github.io`
5. Once GitHub shows the DNS check passing (minutes to a few hours), tick
   **Enforce HTTPS**.

## Editing later

Edit `guide/index.html` (on GitHub's website or locally), commit, and the
site updates in about a minute. Printed cards don't need to change.
