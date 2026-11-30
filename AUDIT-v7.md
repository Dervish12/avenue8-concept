# AUDIT v7: deep end-to-end audit (29 Nov 2026)

Method: `tools/audit7.mjs` (headless Chromium, SwiftShader) visits every section at **1280×800, 390×844, 360×780, 844×390 (landscape)**. It logs console errors, duplicate ids, unnamed buttons, tap targets under 32 px, text under 11 px, horizontal overflow and overlapping fixed UI, and takes section plus modal screenshots (`audit-v7/<viewport>/`). Then a manual review of the 3D scenes (explore, walk, podium) and of the copy and meta. The data check is `npm run verify-data`.

Severity: **C** critical · **M** major · **m** minor. Status: ✅ fixed in v7 · ◐ partial · ⏳ open.

| # | Area | Finding | Sev | Status |
|---|---|---|---|---|
| 1 | a | Console errors / page errors at all 4 viewports | none found | ✅ (0) |
| 2 | a | Duplicate DOM ids | none found | ✅ (0) |
| 3 | a | Room names and areas duplicated in i18n, 3D labels and the modal with drifting values (fixed in v6.6, single `units.json`) | C | ✅ (verify-data: 104 rooms, 0 FAIL) |
| 4 | a | Traced room shapes up to ±40% off the PDF areas | M | ✅ all within ±10.5%, FAIL gate at ±15% |
| 5 | a | Amenity labels leaked into the walk-mode "what you see" list | m | ✅ filtered (`!l.amen`) |
| 6 | g | Buttons without an accessible name (`#wkMode`, `#uClose`) | M | ✅ aria-label / aria-live |
| 7 | b | Header over light sections: page titles ran under the logo/nav (location, contact, plans; desktop and mobile) | M | ✅ frosted header bar in `hdr-ink` mode plus a dark gradient on dark sections (mobile) |
| 8 | b | Header nav / AZ-EN switch: 16 px tall tap targets at 10.5 px | M | ✅ 12–14 px padding (≥40 px hit area), 11 px |
| 9 | b | Mobile time-of-day buttons 10 px text, 28 px tall | M | ✅ 40 px tall, 11.5 px |
| 10 | b | Mobile unit chips A–F 34×34 px | m | ✅ 40×40 |
| 11 | b | Plans floor rows 26 px tall on touch | m | ✅ min 34 px |
| 12 | b | Landscape phone (844×390): floor tag box overlapped the apartment copy; build title overlapped the meter | M | ✅ landscape rules: tag hidden, copy shortened, meter moved up |
| 13 | b | No safe-area handling (notch / home bar) | M | ✅ `viewport-fit=cover` + `env(safe-area-inset-top)` on the header |
| 14 | b | Horizontal overflow at 360/390 | none found | ✅ (0 px) |
| 15 | b | Plan modal scroll on mobile (content reachable, close visible) | checked | ✅ |
| 16 | b | 3D attribution line overlaps the scroll hint in explore (all viewports) | m | ✅ v7.1: right-aligned 30vw on desktop; top-left under the logo on mobile (re-audit 390/360: no overlap) |
| 17 | b | Amenities carousel cards cut at the right edge on mobile (intended peek, but there is no swipe affordance) | m | ✅ v7.1: animated cue "scroll down, cards move sideways" (mobile) |
| 18 | c | Ceiling height: brochure "4-metre ceilings" | checked | ✅ 4.0 m floors 4–23, 4.5 m DX/PH (`ceilFor`) |
| 19 | c | A walk start: wardrobe panel filling the left 20%, oversized pendant | M | ✅ (v6.7) |
| 20 | c | Skirting, LED cove, door headers, sheer curtains, rugs/art present; kitchen/bath fixture fidelity vs the PDF renders is approximate (CC0 assets) | m | ◐ |
| 21 | d | Neighbour too close in the default A view: OSM says 20 floors (67.5 m), ~23 m from the facade; default start floor raised to 22 (above it) | M | ✅ |
| 22 | d | Sea visibility by orientation and floor follows the OSM coast and real tower bearings; no blank views found on the floors sampled (22, 29, 30) | checked | ✅ |
| 23 | e | Ground floor / podium commerce **not represented at all** in 3D | C | ✅ new `podium.js`: entrance canopy + lit "AVENUE 8" sign on Afiyəddin Cəlilov küç. (lobby, 24/7 reception), restaurant/coworking terraces with umbrellas at street level, labelled. a.pdf names no retail shops, so none are invented. |
| 24 | f | Courtyard / podium landscaping per a.pdf (padel court, playground, yoga garden, landscaped court, paths, seating) missing; the podium was only random trees | C | ✅ padel court with glass walls, playground (slide/swing), yoga deck + pergola, reflecting pool, a paved loop with bollard lamps (glow at night) and benches; trees keep clear of the amenities. Layout is illustrative: a.pdf gives no site plan. |
| 25 | e/f | Amenities not explorable | M | ✅ "Həyət və podium (3D)" / "Courtyard & podium (3D)" button in explore: orbitable top-down podium view, labels, works day/sunset/night |
| 26 | g | SEO: English-only description, no canonical / og / twitter / theme-color / apple-touch-icon | M | ✅ AZ description + full og/twitter set, canonical, theme-color, icons |
| 27 | g | Film grain overlay on all modes (looked like noise in day mode) | M | ✅ removed (v6.4) |
| 28 | g | Walk hint text over the time pill | m | ✅ moved up, fades after 7 s |
| 29 | perf | DX2 first frame stall (8–9 s on SwiftShader) | M | ✅ v7.1: interior lights are a fixed pool of 6 (unit/level changes no longer recompile every shader: 179 → 118 programs), and a warm-up render uploads all buffers behind the loader. First frames are now 32/43/78 ms (were 9295 ms). A smaller idle-time hitch from view precompute remains on software GL. |
| 30 | b | Mobile portrait room transitions can end facing a wall | M | ✅ v7.1: view scoring uses the real horizontal FOV of the screen (portrait ≈ ±25° instead of ±45°) and needs ≥ 2.8 m clear in the centre on narrow screens |
| 31 | a | PDF internal sum warnings (DX2 Δ0.14 m², PH Δ4.15 m²): source inconsistency in b.pdf, reported but not "fixed" | m | ◐ documented |

**Summary:** 31 rows. 3 critical, all fixed (#3, #23, #24). 14 major: 12 fixed, 2 open (#29 DX2 first-frame stall, #30 portrait walls; next chunk). 8 minor: 4 fixed, 2 partial (#20, #31), 2 open (#16, #17). 6 are checks with nothing to fix (#1, #2, #14, #15, #18, #22).

Screenshots: `screenshots-v6/pe1-court-day.png`, `pe2-court-night.png`, `pf2-court-sunset.png`, `pe3-location.png` (frosted header), `audit-v7/{d1280,m390,m360,m844l}/*.png`.

## v7.1 / v8 additions (29 Nov 2026, review of pf2/pe2)
| # | Area | Finding | Sev | Status |
|---|---|---|---|---|
| 32 | f | Courtyard trees were faceted, near-black low-poly blobs | M | ✅ instanced trees: smooth lumpy crowns (vertex-colour AO) + alpha leaf cards (procedural CC0 leaf texture), thin trunks, varied greens, 2 crown variants |
| 33 | f | Courtyard ground read as a dark void | M | ✅ textured lawn (mowing stripes), stone paving border + plazas under every amenity, white coping on the podium edge, raised planters with shrubs |
| 34 | d | Sunset and night exteriors too dark/murky | M | ✅ golden hour: sun ≥ 7° for lighting, hemi 0.42 warm, exposure 0.56. Night: moonlight key 0.55, sky/city glow fill 0.34, lighter night sky. Path light pools, bollards, pool glow. |
| 35 | b | In courtyard mode the floor picker, stats and ladder covered the view | M | ✅ hidden; a courtyard panel lists the amenities, with a back button |
| 36 | b | AZ/EN switch and BAXIŞA YAZIL collided with the tower switch at the top right (short desktop) | M | ✅ ruler moved below the header; ladder height clamps to the viewport |
| 37 | b | Mobile re-audit 390/360 after the CSS changes | check | ✅ 0 console errors, 0 overflow. Time pill and chips are no longer flagged. The only overlap (attribution × floor tag) is fixed. Remaining flags: 9.5–10.5 px uppercase kickers (design choice) and range inputs 28 px tall (thumbs are larger). |
| 38 | e/f | Arrival journey (t18u) | feature | ◐ v8.0: street entrance → lobby → lift (panel, ride) → corridor doors → unit walk → back; courtyard eye-level walk |
| 39 | e/f | Arrival framing (review of v8.1 b2/b3/b4/b6) | fix | ✓ v8.2: the lobby start faces the desk and the bronze wall, clear of the columns; warm soft light with bronze-edged coffers; lit bronze cab, and the HUD reads "Lift · Qüllə N"; the corridor start is centred down the leg; the courtyard start is on the loop path facing the towers, with exposure ×0.8 and fog ×0.25 at eye level; labels are hidden near the edges; mobile action buttons fixed |
| 40 | e/f | Arrival polish v8.3 | fix | ✓ v8.3: the step out of a unit looks down the longer corridor stretch with the door at your side; foreground planting beds frame the courtyard start; lobby return frame from the lift bank; journey video v8.3 |
| 41 | e/f | Arrival polish v8.4 | fix | ✓ v8.4: courtyard planting in 7 layered beds (leaf-card shrubs in 8 greens, grasses, groundcover, flowers), pulled in for portrait screens and checked at 390 and at sunset; the unit walk entered from the arrival starts with its side panels collapsed; softer, non-metallic cab glow; starting the arrival closes the realist 360 overlay and lands in explore |
| 42 | a | Duplex upper-floor flicker (DX1/DX2, user report) | P0 bug | ✓ v8.5: the slab band between the two duplex levels was coplanar with the upper interior floor (white z-fighting shards). It now sits 0.04–0.30 m below. The stair now uses the real 4.9 m floor-to-floor and ends one riser short, the balustrade is clipped under the upper floor, and the upper slab fits above the lower ceiling. Verified DX1/DX2/PH at several angles on desktop and at 390 |
| 43 | b/c/d/e | Daytime realism, Baku context, tower facades, v8.4 leftovers (user request) | look | ◐ (v8.6.1: courtyard foliage/paving darker, outdoor grade, roof palette) v8.6: clearer, deeper sky, key sun vs a weaker cyan fill, scene-linear contrast (milky veil removed), dusty-olive parks; two new facade families (Soviet panel blocks with loggias and AC units; stone-pier towers) plus normal-mapped relief on all textured facades; towers with warm champagne-bronze glass, 1.25 m mullions, rounder slab noses, drapes of planting; softer courtyard grasses; panelled bronze/oak cab; arrival actions top-right on short landscape screens |
