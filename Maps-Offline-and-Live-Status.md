# Maps, Offline Packs & Live Status

PisteLab uses **MapLibre Native** with **100% API-key-free open map sources** — no Mapbox, Google Maps, or MapTiler keys required.

---

## 1. Basemaps, 3D Relief & Unified Map Layers Sheet (`v0.22.0`)
- **Unified Map Layers Bottom Sheet & Decluttered Map Canvas:** All map controls — **Base Map**, **3D Terrain Tilt** (`0° ↔ 52°`), **Live Lifts / Pistes / Queues**, and **Animated Precipitation Radar** — live in a single **Map Layers** bottom sheet, keeping the map canvas clean with just **3 glove-friendly buttons** (**Recenter**, **Layers**, **Fullscreen**).
- **Streamlined 1-Tap Pre-Start & 4-Group Collapsible Settings:** Before recording, start in 1 tap with a compact remembered **Discipline & Gear** pill that opens a quick picker sheet on demand. Settings are organized into **4 clean collapsible groups** (*Map & Display*, *Tracking, Watch & Safety*, *Backup, Offline & Integrations*, *App, Updates & Support*).
- **OpenFreeMap Winter Vector Basemaps:** Custom `WINTER_LIGHT` (`#EEF3F8`) and `WINTER_DARK` (`#0B1018`) vector styles with summit elevations and 3D alpine buildings.
- **Satellite & Classic OSM:** Esri World Imagery (`SATELLITE`) and standard OpenStreetMap (`STANDARD_OSM`) fallbacks.
- **3D Relief & Pitch Toggle:** Native AWS Terrain Tiles (`Mapzen Terrarium`) `raster-dem` hillshade relief with `2D / 3D` (`0° ↔ 52°`) tilt toggle inside **Map Layers** and 2-finger rotate/pitch gestures.
- **Ski Pistes & Lifts:**
  - Zero-backend default: **OpenSnowMap Pistes** (automatic **Waymarked Trails** fallback) + interactive local Overpass OSM GeoJSON (`OsmAreaCache`) carrying full piste names (`name` / `piste:name` + parent `route=piste` relations) and Tap-to-Inspect.
  - Optional self-hosted `OpenSkiData` **PMTiles v3** HTTP `Range` vector layer (`SKI_PMTILES_URL`) with 64 MB disk LRU cache.
- **Crisp Alpine Thumbnails:** History cards and Ghost Compare render fast 2-tier cached **OpenTopoMap** thumbnails (contour lines, hillshade, summits) + OSM/OpenSnowMap pistes on a clean light alpine basemap in both Light and Dark Mode.

---

## 2. One-Tap Offline Resort Packs & Deferred Enrichment
- Tap **Save offline** on the Track map to download a ~7.6 × 7.6 km resort bundle containing:
  1. MapLibre offline basemap tiles (`z11–14`)
  2. Persistent AWS Terrarium DEM elevation tiles (`z13–14`)
  3. Complete Overpass OSM piste & lift GeoJSON dataset (30-day cache)
- Manage or remove downloaded packs under **Settings → Offline Resort Packs**.
- Any ski day saved offline is automatically healed in the background via `WorkManager` (`SessionEnrichmentWorker`) as soon as connectivity returns (historical Open-Meteo weather, DEM re-fusion, and OSM piste matching).

---

## 3. Resort Explorer / Piste Completion % (`pistelab://resort`)
Track how much of a resort you have skied this season or all-time (e.g., *"Jasná: 19 of 32 pistes – 59%"*):
- **Logical OSM Deduplication:** Groups fragmented OSM `way/<id>` segments sharing the same normalized `(ref, name)` into a single logical piste or lift so completion percentages reflect real runs.
- **Hybrid Completion Matching:** Credits pistes & lifts matched via `SessionSegment`s **plus** spatial point-to-polyline overlap (`<= 35 m` piste / `<= 25 m` lift) so uninterrupted multi-piste descents check off every run you skied.
- **Interactive Completion Map & Checklists:** Highlights **skied pistes** vs. **unskied pistes** on MapLibre, breaks down completion by regional difficulty, includes **`All / SK / CZ / AT / DE / CH / IT / PL / SI / HR`** country filter chips for all **156 built-in European presets**, and surfaces cached `"completed/total · %%"` badges directly on **Season Passport** resort cards.

---

## 4. Live Open/Closed Lift & Piste Status Overlay
- Rendered on MapLibre via **3 separate constant-paint GeoJSON layers** strictly below your GPS track:
  - **Open:** Alpine Green (`#22C55E`) highlight casing
  - **Wind Hold:** Signal Amber (`#F59E0B`) dashed line
  - **Closed:** Rescue Red (`#EF4444`) dashed line
- **Animated Live Precipitation Radar Overlay (`RainViewer`, `v0.21.0`):** Toggleable live precipitation radar right on the MapLibre ski map with **Play/Pause** controls and an interactive **timeline scrubber** to track approaching snow showers and weather fronts.
- **Live Lift Queue Wait Badges & Fastest Lift Tip (`v0.21.0`):** Color-coded wait-time pills (`0–5m` green, `6–15m` amber, `15m+` red) rendered at lift bottom stations directly on the ski map (Jasná, Tatranská Lomnica, Štrbské Pleso, Starý Smokovec, etc.) plus a live **"Fastest nearby lift"** recommendation.
- **Multi-Provider Chain (155 Built-In European Feeds across 9 Countries + OSM):**
  1. **Built-in Italian Live Feeds** (25 resorts — see [Italy Live Pack](Italy-Live-Pack)).
  2. **Built-in Swiss Live Feeds** (20 resorts — see [Switzerland Live Pack](Switzerland-Live-Pack)).
  3. **Built-in Austrian Live Feeds** (24 resorts — see [Austria Live Pack](Austria-Live-Pack)).
  4. **Built-in German Live Feeds** (18 resorts — see [Germany Live Pack](Germany-Live-Pack)).
  5. **Built-in Polish Live Feeds** (20/20 live resorts — TMR, Tatry Super Ski JSON, PKL, Sudety/Beskidy SSR — see [Poland Live Pack](Poland-Live-Pack)).
  6. **Built-in Slovenian Live Feeds** (16/16 live resorts via single-request batch feed — see [Slovenia Live Pack](Slovenia-Live-Pack)).
  7. **Built-in Slovak Live Feeds** (**15/15 = 100% live resorts** — see [Slovakia Live & Pro Pack](Slovakia-Live-Pack)).
  8. **Built-in Czech Live Feeds** (11 live resorts — see [Czechia Live Pack](Czechia-Live-Pack)).
  9. **Built-in Croatian Live Feeds** (6/6 live resorts via single-request batch feed — see [Croatia Live Pack](Croatia-Live-Pack)).
  10. **OSM Operational Tags** (`piste:status`, `aerialway:status`, `disused:*`) from local OSM cache.
  11. **Honest Fallback + Wind Advisory:** When no operator feed covers a resort, PisteLab never fabricates status — it clearly informs you and shows a live Open-Meteo summit wind-hold risk advisory (`>= 18 m/s`).
  - **Instant 156-Resort Search, Pinned Favorites & Recently Viewed:** Both `ResortLiveStatusSheet` and the **Snow** tab feature instant search across all **156 built-in resorts**, with **Pinned Favorites** and **Recently Viewed** resorts always shown first alongside locale-prioritized **`All / SK / CZ / AT / DE / CH / IT / PL / SI / HR`** country filter chips.
