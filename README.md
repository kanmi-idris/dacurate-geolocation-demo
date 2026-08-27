# schools.dacurate.com — Geolocation Demo

A working, self-contained proof of concept for the geolocation and mapping architecture quoted for **schools.dacurate.com**: near-me school search, a List/Map toggle, a draggable school-location pin editor, and free address autocomplete — with **no Google Maps and no paid API key**.

## Live demo

Open `index.html` directly in any browser, or serve it locally:

```bash
python3 -m http.server 8080
# then open http://localhost:8080/index.html
```

If GitHub Pages is enabled on this repo, it's also live at:
`https://<owner>.github.io/<repo>/`

## What it proves

| Feature | Stack |
|---|---|
| Map rendering | [Leaflet](https://leafletjs.com/) + OpenStreetMap tiles |
| Near-me search & distance | Haversine formula, computed client-side (no Distance Matrix API) |
| Address autocomplete | [Photon](https://photon.komoot.io/) (OpenStreetMap geocoder) |
| Address → coordinates | [Nominatim](https://nominatim.org/) (OpenStreetMap geocoder) |
| School location editor | Draggable Leaflet marker, writes lat/lng directly |

**Mapping cost on this stack: ₦0, permanently.**

## Design decisions worth knowing

- **Proximity-first ranking, not a hardcoded area list.** A single `refCenter` coordinate tracks the user's actual context (updates on every successful search, GPS fix, or pin move) and is passed to both geocoders as a bias. Every fallback query is fired in parallel and the results are merged and sorted by real distance — the closest match always wins, not just whichever query answered first.
- **Country-scoped.** Both geocoders are restricted to Nigeria (`countrycodes=ng` on Nominatim, a Nigeria bounding box on Photon) so a same-named street elsewhere in the world can't outrank the correct local result.
- **Progressive query fallback.** Messy free-text addresses (e.g. `"29 fred soniki street agbede olosugbo"`) are retried against progressively simpler queries — stripping street-level noise words, then trying word combinations — since the free geocoders (unlike Google Places) don't decompose an address into structured components on their own.
- **Honest failure state.** If every fallback genuinely fails to resolve, the UI shows a clear notice instead of silently defaulting with no explanation.
- **Hardened against real-world failure.** Network failures, malformed API responses, GPS denial, and null-island/out-of-bounds pin drags are all handled without crashing — see `QA-REPORT.md` for the full chaos-testing pass.

## Going to production

1. Replace the `SCHOOLS` array in `index.html` with the live Turso query (4,331 listings).
2. Self-host [Photon](https://github.com/komoot/photon) (a single Docker container on OSM data) instead of the public instance — the public instance is fair-use/dev only and will rate-limit under real traffic. Still free, still ₦0 running cost.
3. Put Nominatim usage behind a small backend proxy to respect its usage policy (max 1 req/sec, valid User-Agent) if not also self-hosting it.
4. GPS (`getCurrentPosition`) requires HTTPS in production — it's blocked over plain HTTP by browsers.

## QA

See `QA-REPORT.md` for the full chaos-monkey testing pass: network failure injection, malformed API responses, edge-case inputs, rapid interactions, GPS denial, off-map pin drags, and the proximity/country-scoping fixes — all verified against the live demo with zero uncaught errors.

---
Built by molaidrislabs for Dacurate.
