# מה שנותר — What Remains · עמק החולה (V8)

Interactive ecological atlas of the Hula Valley, 1940s–2026.

## Run locally
Open `index.html` in a browser — no build step and no internet connection needed.
(Or serve the folder: `python3 -m http.server` and open http://localhost:8000.)

## Deploy to GitHub Pages
Push this folder's contents to a repository, then Settings → Pages → deploy from the branch root.
`.nojekyll` is included so every file is served as-is.

## Contents
- `index.html` — the complete app (React 18 + htm, no build). The species database is embedded in it
  (`<script id="species-db">`); that block is what the app reads.
- `data/hula_species_v2.json` — the same database as a separate file, for editing and reference.
  To update the app, paste the edited JSON into the `species-db` block in `index.html`.
- `vendor/js/` — React 18.3.1, ReactDOM 18.3.1, htm 3.1.1.
- `vendor/fonts/` — Noto Sans Hebrew (400/500/600) and IBM Plex Mono (400/400 italic/500), from @fontsource.

## Modes
Opens in development preview while no record is published. Add `#public` to the URL for public mode, `#dev` for preview.
