# PlanMyTrip — Trip Planner

A fully client-side, single-file trip planner and runs entirely in the browser.

The live app is `index.html` (current version 0.08).

Deployed at [Link to page](https://teto064.github.io/PlanMyTrip/)

## Features

- Trip and multi-day itinerary management with map view
- **Maps**: OpenStreetMap/Leaflet by default; optional Google Maps if you supply your own Google Maps JavaScript API key (entered in-app, stored only in your browser)
- Directions links to Google Maps or Naver Maps per trip
- Light/dark theme
- Local save/load via `localStorage`, plus ZIP backup export/import (JSZip)

## Running locally

Just open `index.html` in a browser (keep the `vendor/` folder next to it). No server required. Note: map *imagery* needs internet (OSM tiles); the app itself, your data, and ZIP backups work offline.

## Deploying to GitHub Pages

The repo root is the site: `index.html` and `vendor/` are committed directly, so no build step is needed.

1. Push the repo to GitHub.
2. Repository **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `/ (root)`.
3. The site appears at `https://<user>.github.io/<repo>/`.

Keep releases tidy: work on a new `index_0.0X.html`, verify, then replace `index.html` with it and move the old build into `old_versions/` (gitignored by default, so old builds never go public).

### Page security headers (already applied to `index.html`)

`index.html` ships with:

- A `Content-Security-Policy` meta tag locked to exactly the domains the app uses
  (`tile.openstreetmap.org`, `maps.googleapis.com`/Google tile hosts — all JS/CSS is
  same-origin from `vendor/`). New third-party script sources are blocked, and
  `object-src 'none'`, `base-uri 'self'`, `form-action 'none'` close classic
  injection/redirect tricks.
- `<meta name="referrer" content="strict-origin-when-cross-origin">` so your Google
  Maps API key (sent as a query param) is never leaked via the Referer header.

Note: GitHub Pages (classic branch deploys) cannot serve custom HTTP response
headers — `_headers` files are a Cloudflare Pages/Netlify feature and are ignored
here, and a meta-delivered CSP cannot set `frame-ancestors` in any case. Treat the
meta CSP as the app-level floor; if clickjacking protection ever matters, front the
site with Cloudflare Pages/Workers or add `frame-ancestors 'none'` at that edge.

## Security & privacy notes

| Aspect | Status |
|---|---|
| Backend / server code | None — nothing to exploit server-side |
| API keys in source | None. Google Maps key is user-entered at runtime and kept in the visitor's own `localStorage` |
| User data | Never leaves the browser except map tile requests (OSM) or Google Maps loads (only if the visitor adds their own key). No analytics, no tracking, no telemetry |
| CSP | Applied to `index.html` (meta tag); allow-lists only the domains the app actually uses |
| Referrer leakage | Locked down with `strict-origin-when-cross-origin` |
| Third-party scripts | **Vendored** in `vendor/` (jszip 3.10.1, leaflet 1.9.4 + marker/layer images). No CDN is contacted at runtime; SRI is unnecessary because the bytes live in this repo |
| Data at rest | Trips + optional API key live in browser `localStorage` under your Pages domain |

### Open items

1. ~~SRI / vendoring~~ — **resolved**: libraries vendored (see table above).
   Reference SHA-256 of the vendored copies (recheck after any future swap):
   see `vendor/` checksums below or run
   `sha256sum vendor/*.js vendor/*.css`.
2. **Only publish the current version.** GitHub Pages serves every committed file
   at a guessable URL, so old builds stay in `old_versions/` (gitignored) — never
   commit them to the published branch.
3. **Ask visitors to restrict their Google key** to their own domain referrer with
   daily quotas (the in-app settings dialog already says this).

### Vendored library provenance

| File | Version | Source | SHA-256 |
|---|---|---|---|
| `vendor/jszip.min.js` | 3.10.1 | https://cdn.jsdelivr.net/npm/jszip@3.10.1/dist/jszip.min.js | `acc7e41455a80765b5fd9c7ee1b8078a6d160bbbca455aeae854de65c947d59e` |
| `vendor/leaflet.min.js` | 1.9.4 | https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js | `5c9aecfc30e4564519dbdcddcc53a418227dcc7568e619e9762ddcec7609ed47` |
| `vendor/leaflet.min.css` | 1.9.4 | https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css | `b570abbda963c60b4de4b4ff4b26f9326f53fb2ccf1461fdf0955ca094fb2539` |

## Version history

| File | Notes |
|---|---|
| `old_versions/index_0.01.html` … `index_0.07.html` | Historical versions (gitignored, not deployed) |
| v0.07 | Google Maps option with graceful OSM fallback, Naver routing option, theme toggle, ZIP backup |
| v0.08 → `index.html` | Security release: vendored JSZip/Leaflet (no CDN), CSP + referrer lockdown |

## License

Add a license file if you plan to share this publicly.
