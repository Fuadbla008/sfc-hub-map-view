# AGENTS.md — sfc-hub-map-view

## Repo shape and verification
- `index.html` is the entire app: HTML, CSS, inline JS, and all hub/zonal data in one file. No `package.json`, build, test, lint, or CI config exists, and commits go straight to `main` (`origin/main` = `Fuadbla008/sfc-hub-map-view`).
- Open `index.html` in a browser to verify, or serve statically with `python -m http.server 8000`. Internet is required at runtime: Google Fonts (Noto Sans Bengali), Leaflet 1.9.4 + leaflet.markercluster 1.5.3 from jsdelivr CDN, and OSM tiles (`https://tile.openstreetmap.org/{z}/{x}/{y}.png`).

## Hub data (`const HUBS` in `index.html`)
- Hand-maintained array of `[id, name, lat, lng, phone]` tuples (795 rows, IDs 1–1046, roughly name-sorted). There is no seed script, generator, or sync with the sibling `fleet-app` repo.
- `lat`/`lng` may be `null` (10 hubs lack coordinates); `phone` can hold comma-separated numbers, notes like `IP: 5161`, or `"No phone"`.
- Keep IDs unique and rows 5 elements: `markerById` and `focusHub` look up by `id`, and `hasCoords` expects numeric-or-`null` coordinates. Most commits are single-row data fixes (name/phone/coordinate corrections or new hub rows).

## Runtime invariants
- `hubs` (all rows) drives the sidebar list, `cTotal`/`cShown`, and search (name, ID, whitespace-stripped phone, 140 ms debounce). `locatedHubs` (`hasCoords`: finite numeric `lat` and `lng`) is the only set added to `clusters` and used by `fitBounds`.
- `popupHTML()` calls `h.lat.toFixed(4)` unconditionally, so coordinate-less hubs must never reach markers/popups; their sidebar rows get `.no-loc` and clicking one shows a Bengali alert with the phone instead of flying the map.
- `renderList()` caps at `LIMIT = 300` rows per query and appends a Bengali "more hubs, use search" notice when truncated.
- `esc()` HTML-escapes hub names; `window.copyCoords` is global because popup buttons call it via inline `onclick`.
- UI text mixes English and Bengali. Dark mode is a CSS `filter` toggle (`.map-dark` on `#map`), not a second tile layer; mobile sidebar drawer activates at `<= 860px`.

## Zonal view (`const ZONES` in `index.html`)
- Sidebar tabs `#tabHub` / `#tabZone` call `setTab()`; it swaps the visible cluster layer (`clusters` vs `zoneClusters`), resets search/active state, and updates counters/labels/placeholder. `btnFit` and boot `fitActive()` fit whichever group is active.
- `ZONES` rows are `[location, name, mobile, designation]` (152 rows). They are grouped by `normKey(location)` (lowercase alphanumeric) into 129 zones; all managers at one location appear as separate cards in a single popup. `zonePopupHTML()` assumes `z.hub` exists (`z.lat.toFixed(4)`).
- Zone coordinates come from `HUBS` via `findHubForLocation()`: `ZONE_LOC_ALIASES` (normalized via `zoneAliasByKey`) for spelling/area variants, then exact normalized hub name, then a unique prefix match; unresolved locations get `.no-loc` and an alert. Add new alias entries when location spellings don't match a hub name.
- Zone search filters location, manager name, designation, and whitespace-stripped mobile; the shared `renderList()` still caps at `LIMIT = 300`.
