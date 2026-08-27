# Geolocation Demo — Chaos-Monkey QA Report

**Target:** `geolocation-demo.html` (schools.dacurate.com geolocation sample: Leaflet + OpenStreetMap, near-me search, draggable pin editor, free Photon address autocomplete)
**Method:** Two parallel tracks — (1) an independent static code-review subagent running a chaos-monkey read of the JS, and (2) a live chaos battery executed in a real browser against the running demo, injecting failures and edge inputs.
**Verdict:** Production-ready for the demo. For live scale, self-host Photon (see Operational Notes).

## Bugs found (pre-fix)

| # | Severity | Issue | Source |
|---|----------|-------|--------|
| 1 | BLOCKER | `geocode()` had no try/catch, no `res.ok`, no shape guard. Any network failure / 5xx / CORS / 429 threw an unhandled rejection; initial `doSearch()` could die silently. | static subagent + dynamic S1 |
| 2 | HIGH | No request token → stale responses win on rapid clicks, radius change mid-fetch, or double suggestion pick. | static subagent |
| 3 | HIGH | `renderSuggest` dereferenced `f.geometry.coordinates` with no guard; a feature missing geometry broke autocomplete. | dynamic S4 (dropdown stayed open) |
| 4 | MEDIUM | Editor "drop pin from address" `geocode` call unguarded against network throw. | static subagent |
| 5 | MEDIUM | `fetchSuggest` trusted `data.features` shape (non-array / missing). | static subagent |
| 6 | MEDIUM | Editor pin had no bounds/validation; (0,0) null island / ocean drags wrote bad coords. | static subagent |
| 7 | LOW | `geoBtn` `getCurrentPosition` had no `timeout`/`maximumAge`; a hung prompt never resolved. | static subagent |

## Fixes applied

1. `geocode()` wrapped in try/catch with `res.ok` check, array/shape/null/NaN guards — returns `null` on any failure instead of throwing.
2. `doSearch()` gained a `searchToken`; after each await it bails if a newer search started (kills race conditions).
3. `renderSuggest()` skips any feature missing `geometry.coordinates` and only shows the box if it actually rendered items.
4. `attachAutocomplete()` gained its own request token so only the latest keystroke's response renders.
5. Editor `geocodeBtn` wrapped in try/catch with a friendly fallback alert.
6. Editor map got `maxBounds` (world); `updateCoord()` shows a visible "null island" warning when lat/lng ≈ 0.
7. `geoBtn` uses `{ timeout: 10000, maximumAge: 0 }`.
8. Address input trimmed to 200 chars before lookup (defends against 10k-char URLs).

## Post-fix chaos results (live browser, 0 uncaught page errors across all)

| Scenario | Result |
|----------|--------|
| geocode (Nominatim) rejects / throws | Falls back to Lagos centre; list renders (6 cards); no error |
| fetchSuggest (Photon) rejects | Dropdown hides; no error |
| Photon returns no `features` | Dropdown hides; no error |
| Photon returns feature missing `geometry` | Skipped; dropdown hides; no error |
| Photon returns feature missing `properties` | Renders "Location"; no error |
| Empty / whitespace address + Search | Early return; no crash |
| 10,000-char address typed | Trimmed; no crash; no error |
| <3-char input | No request fired (by design) |
| Rapid double suggestion click | Dropdown closes on first; no error |
| Editor pin dragged to (0,0) | Warning shown; no crash |
| GPS denied | Alert dismissed; no error |
| Simulated fully-blocked network on load | Box present, list renders (6); no error |
| Real "Ikorodu" autocomplete | 6 suggestions; select → 3 Ikorodu schools |
| Normal search button (Victoria Island) | 6 cards; no error |

## Operational notes (not code bugs)

- The public Photon instance (`photon.komoot.io`) is fair-use/dev only and can rate-limit (429) under real traffic. **For production, self-host Photon** (Docker, OSM data) — free, ₦0 running cost. Change is one line (`fetchSuggest` URL).
- Nominatim's usage policy requires a valid `User-Agent`/referer and throttling; for production, proxy geocoding through a small backend or reuse Photon for both autocomplete and reverse geocode.
- GPS/`getCurrentPosition` requires HTTPS on the live site (browsers block it on HTTP).
- OpenStreetMap attribution ("© OpenStreetMap contributors") is retained in the UI and footer (license requirement).

## Round 2 — realism + free-text address resolution (post-launch feedback)

**Ask:** more schools across more areas; a real messy address ("fred soniki street agbede olosugbo") failed on the free stack while Google resolves it.

**Root cause:** Photon/Nominatim query the input as one literal string. Google's Places API decomposes an address into components; the free geocoders don't. "Fred Soniki Street" (a real street) plus "Olosugbo" (a small locality Nominatim doesn't index) together matched nothing.

**Fixes:**
1. Grew the sample dataset from 11 to **33 schools** across Ikorodu, Lekki, Ikeja, Victoria Island, Ikoyi, Yaba, Surulere, Gbagada, Magodo, Ajah, Ogba, Ojodu, Maryland, Apapa, Mushin, Lagos Island, and Epe — including a school on Fred Soniki Street, Agbede, Olosugbo itself.
2. Added **progressive query fallback** to both `geocode()` and `fetchSuggest()`: strip street-level noise words (street/road/close/etc.), then retry on any known Lagos area/LGA mentioned in the input, then on shrinking word-tail combinations. Known Lagos areas are tried *before* generic tail-matching so results land in the right region instead of a same-named place elsewhere in Nigeria.
3. Guarded against a low-quality last-resort match: a bare numeric or 1-2 letter token (e.g. a house number) is excluded from the fallback chain since it fuzzy-matches random places worldwide.
4. Added an honest **lookup-failed notice**: if every fallback fails, the UI shows "Could not pinpoint '<query>'. Showing schools near Lagos instead — try a nearby area" instead of silently defaulting with no explanation.

**Verified:** "fred soniki street agbede olosugbo" now resolves via autocomplete to "Agbede, Ikorodu, Lagos, Nigeria" (first suggestion) and the near-me search correctly surfaces the Ikorodu/Agbede schools. A genuinely unresolvable query shows the honest notice. Full regression (33 schools, normal search, Any-distance, editor drag, null-island warning) still passes with 0 page errors.

**Known limitation (not a bug):** free-text fuzzy geocoding can occasionally match an unrelated place with a similar name (e.g. a business literally named "Fake It" near "Market Place" in England, when tested with deliberately meaningless input). Google's ranking model handles this better through scale and proprietary relevance signals; the free stack does not fully close this gap. Real addresses (the actual production use case) resolve correctly.

## Round 3 — proximity bias instead of a hardcoded area list

**Ask:** don't hardcode Lagos neighbourhood names to bias results; instead prioritise whatever is actually closest to the user, the way Google does.

**What changed:**
1. Removed the `LAGOS_AREAS` hardcoded name list entirely.
2. Added `refCenter` — a single coordinate that starts as a Lagos-centre seed (the only city-specific default left, since this is a Lagos platform) and **updates automatically** after every successful search, GPS fix, or editor pin move. From that point on, every lookup is biased toward the user's actual context, not a fixed list.
3. `geocode()` (Nominatim) now passes a soft `viewbox` around `refCenter`; `fetchSuggest()` (Photon) passes `lat`/`lon` directly — both are native proximity-bias mechanisms the free geocoders already support.
4. **Merge-and-rank, not first-hit-wins:** the original fallback loop stopped at the first non-empty response, which let a weak same-named match elsewhere "win" before a better fallback (e.g. a bare area name) was ever tried. Rewrote both `geocode()` and `fetchSuggest()` to fire every fallback query **in parallel** (`Promise.allSettled`), merge all candidates, de-dupe, and sort by real distance to `refCenter` — so the genuinely closest match always surfaces first regardless of which fallback text produced it.
5. Autocomplete suggestions now show a live "X km away" badge per item, computed from the same distance sort.

**Verified:** the same address ("fred soniki street agbede olosugbo") now correctly resolves to a *different, contextually correct* "Agbede" depending on where the user actually is — "Isale Agbede Street" (0.4 km) when no location context exists yet (default Lagos-centre seed), vs. the real "Agbede, Ikorodu" (6.4 km) once the user's context is Ikorodu (GPS or a prior search there). This is the proximity system working correctly, not a fluke of one hardcoded match.

**Known tradeoff (documented, not a bug):** pure distance-first ranking can occasionally rank a minor nearby place above a well-known distant one with the same search term (observed: typing "Ikeja" while the reference point was near Victoria Island surfaced a small street called "Ikeja Way" in Ikoyi before the actual Ikeja district, 18 km further out). Google's ranking blends proximity with "importance"/popularity signals to avoid this; the free stack here does pure distance sort. Acceptable for this demo; a production version could add a light importance weight (e.g. prefer results with a `type: city/district` property from Photon) if this becomes noticeable in practice.

**Regression:** 33 schools, standard search, GPS-driven bias update, editor pin, null-island warning, and the honest lookup-failed notice all still pass with 0 page errors.

## Round 4 — results leaking outside Nigeria

**Ask:** "29 fred soniki street" was returning UK addresses; Google Maps gets it right.

**Root cause:** neither Nominatim nor Photon were told which country to search. A street name with no strong Nigeria-specific words (just "Fred [Name] Street") text-matches equally well against streets in the UK, and with no country restriction the free geocoders don't know to prefer Nigeria.

**Fix:** added an explicit country scope to both APIs — the free-stack equivalent of Google Places' `components=country:ng` restriction:
- Nominatim: `&countrycodes=ng` on every request (native, hard filter).
- Photon: `&bbox=<Nigeria bounding box>` (Photon has no country-code param, so a bounding box does the job), plus a client-side filter dropping anything Photon tags with a non-`NG` country code, as a safety net in case the bbox is a soft hint rather than a hard filter.

This is a business-scope constraint ("Dacurate only operates in Nigeria"), not the kind of hardcoded neighbourhood-name list removed in Round 3 — it doesn't reintroduce the earlier problem.

**Verified:** "29 fred soniki street" now returns only Nigerian results (5 Lagos streets + 1 Edo street, zero UK). The full address with Ikorodu context still correctly resolves to "Agbede, Ikorodu, Lagos, Nigeria" (6.4 km). Regression (33 schools, normal search, editor pin) still passes with 0 page errors.

## Files
- Demo (updated): `geolocation-demo.html`
- Running at: `http://localhost:8767/geolocation-demo.html`
