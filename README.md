# Alif Laam Meem Jewellers — Connect page

A standalone, dependency-free digital business card for **`/connect/`**. The existing root site is left untouched. The page is built with semantic HTML, responsive CSS, a tiny vanilla JavaScript enhancement and an original locally stored campaign image.

## Preview locally

From the repository root, run:

```sh
python3 -m http.server 8000 --bind 0.0.0.0
```

Open `http://localhost:8000/connect/` (or `http://localhost:8000/connect/index.html`). No install or build step is required. On Arena preview, run the server bound to `0.0.0.0`.

## Deploy at `/connect/`

Copy the entire `connect/` directory, including `assets/`, into the existing website's public/static output directory. For example, for a framework with a `public/` folder, copy it to `public/connect/`; for a static host, put it beside the existing site's output files. Deploy without replacing the existing root `index.html`. Most static hosts serve `connect/index.html` at `/connect/`. If your host does not resolve directory index files, add a rewrite from `/connect` to `/connect/index.html` (and preferably redirect `/connect` to `/connect/`).

All page styles, script and image references are relative to the `connect/` directory, so the same files also work if mounted below a site subpath. Social, Maps, directions, review and WhatsApp destinations are configured in `connect/index.html`.

## Google reviews and privacy

The prominent review link opens the supplied Google review form in a new tab. No review text, star rating, aggregate rating, or review count is displayed because no authorized Places API credential / approved review feed was provided. Google Maps is embedded at the configured showroom coordinates; the directions and place links open Google Maps. The map is provided by Google and may set its own cookies when loaded.

## Checks

This page has no build-time dependencies or API keys. Validate the static files with `python3 -m http.server`, and test the social, WhatsApp, map/directions and Google review links on desktop and mobile after deployment. External links use `target="_blank"` with `rel="noopener noreferrer"`; contact includes a `tel:` link. YouTube is intentionally omitted because it is not configured.
