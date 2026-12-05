# savvi_howto

The savvi pals website and owner's guide, served by GitHub Pages at
**https://metalman81.github.io/savvi_howto/** (the guide is at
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

## Moving from the old noddi address (one time)

Quick-start cards printed before the rename point to
`https://metalman81.github.io/noddi_howto/guide`. GitHub Pages does **not**
forward a renamed repo's site, so:

1. On GitHub, rename the repo `noddi_howto` to `savvi_howto`
   (**Settings > General > Repository name**) and push this folder to it.
2. Create a new, small public repo named `noddi_howto`, add the files in
   `_old-address-redirect/` (keeping the `guide/` folder), and turn on
   GitHub Pages for it (**Settings > Pages**, branch `main`, `/ (root)`).
   Anyone scanning an old card then lands on the new guide.

Don't do the same for the firmware repo: rename `noddi-firmware` to
`savvi-firmware` and leave the old name unused, so GitHub keeps forwarding
the old address that clocks sold before the rename check for updates.
