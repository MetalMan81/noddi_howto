# noddi_howto

The noddi website and owner's guide, served by GitHub Pages at
**https://metalman81.github.io/noddi_howto/** (the guide is at
`guide/`).

- `index.html`: the home page.
- `guide/index.html`: the owner's guide (setup, faces, settings, gestures).
- `guide/img/`: the face clips (animated WebP, from `tools/face_preview` in
  the firmware repo) and settings page screenshots.

Links between pages are relative, so the site works at any address.

## Publishing

GitHub Pages deploys from the `main` branch, folder `/ (root)`
(**Settings > Pages**). Edit `guide/index.html` (on GitHub's website or
locally), commit, and the site updates in about a minute.

To use a custom domain later, enter it under **Settings > Pages > Custom
domain**, add the DNS records GitHub lists, then tick **Enforce HTTPS**.
