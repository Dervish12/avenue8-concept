# Avenue 8 — cinematic concept site (v5.1)

Unofficial concept for the Avenue 8 towers, Baku (avenue8.az). Live: https://dervish12.github.io/avenue8-concept/

## Run / build
    npm i && npm run dev            # development
    npx vite build                  # → www/ (published as-is to GitHub Pages)
    cd www && python3 -m http.server 8093   # must be served over HTTP (WebGL)

## Optional: Google Photorealistic 3D Tiles
By default the surroundings are built **only from open data** (OpenStreetMap etc.) and the site makes **no Google requests**.
With a Google Maps Platform key the city is replaced by Google's Photorealistic 3D Tiles (photogrammetry), and the concept towers stay in place.

1. In Google Cloud Console create a project, enable billing and enable the **Map Tiles API**.
2. Create an API key and restrict it:
   * *Application restrictions* → **Websites (HTTP referrers)** → add `https://dervish12.github.io/*`
     (and `http://localhost:8093/*` if you test locally).
   * *API restrictions* → **Restrict key** → only **Map Tiles API**.
3. Enable the key in either way:
   * open `https://dervish12.github.io/avenue8-concept/?gkey=YOUR_KEY` once. The key is stored in that browser's localStorage and removed from the address bar. `?gkey=off` clears it.
   * or set it for everyone in `config.js` (served next to index.html; source `public/config.js`):
     `window.A8_CONFIG = { googleKey: 'YOUR_KEY' };` — a referrer-restricted browser key is meant to be public, but anyone can see it, so keep the restriction and a quota cap.
4. While the tiles are on, the Google logo and the live data attributions are shown bottom-left, as the Map Tiles API policies require. Do not hide them.
   If the key is rejected (400/403) the site falls back to the OSM city automatically and forgets the stored key.

Notes: the tiles are aligned to the scene origin (lat 40.379557, lon 49.871409) and height-calibrated by ray-casting the ground beside the plot. Today's buildings on the plot are flattened so they don't cut through the concept towers. Lighting/time-of-day only dims the photo textures. The mode is lazy-loaded (`3d-tiles-renderer`, about 450 KB) only when a key is present. **Not yet tested with a real key.**

## Data sources and licences
* Buildings, roads, parks, coast: © OpenStreetMap contributors, ODbL (OSM API, 2026). Heights from `height`/`building:levels`; the rest are estimated.
* Key nearby heights: Wikipedia "List of tallest buildings in Azerbaijan" (CC BY-SA 4.0), Skyscraper Center, Wikidata (CC0).
* Facade colours of key nearby buildings were matched by eye to openly licensed Wikimedia Commons photos. Per-item file, author and licence: `assets/osm/realism-sources.json`. OSM near the plot has no `building:colour`/`material` tags (checked 2026-11-29). Mapillary was not used (it needs an access token).
* Terrain: AWS Terrain Tiles (Mapzen, SRTM etc.). Imagery: EOX Sentinel-2 cloudless 2016 (CC BY 4.0, contains modified Copernicus Sentinel data).
* Heydar Aliyev Center outline: OSM; 74.1 m highest point: the Center's published figures. The roof form is stylised.
* Unit plans and areas: official avenue8.az PDFs. The walls are traced automatically, so they are approximate.

## Assumptions (also shown in the site's "i" panel)
North orientation of the plans; which floor gets which type is illustrative; furniture and materials are a concept; most facades are procedural; the Crescent La Luna ring and HAC roof are stylised; Port Baku North/South towers are matched to OSM footprints by position.
