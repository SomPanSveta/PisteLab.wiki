# Maps, Offline Packs & Live Status

PisteLab uses **MapLibre Native** with **100% API-key-free open map sources** — no Mapbox, Google Maps, or MapTiler keys required.

---

## 1. Basemaps, 3D Relief & Ski Overlays
- **OpenFreeMap Winter Vector Basemaps:** Custom `WINTER_LIGHT` (`#EEF3F8`) and `WINTER_DARK` (`#0B1018`) vector styles with summit elevations and 3D alpine buildings.
- **Satellite & Classic OSM:** Esri World Imagery (`SATELLITE`) and standard OpenStreetMap (`STANDARD_OSM`) fallbacks.
- **3D Relief & Pitch Toggle:** Native AWS Terrain Tiles (`Mapzen Terrarium`) `raster-dem` hillshade relief with 1-tap `2D / 3D` (`0° ↔ 52°`) tilt toggle and 2-finger rotate/pitch gestures.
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
- **Interactive Completion Map & Checklists:** Highlights **skied pistes** vs. **unskied pistes** on MapLibre, breaks down completion by regional difficulty, includes **`All / SK / CZ / AT / DE / CH`** country filter chips for all 89 built-in SK+CZ+AT+DE+CH presets, and surfaces cached `"completed/total · %%"` badges directly on **Season Passport** resort cards.

---

## 4. Live Open/Closed Lift & Piste Status Overlay
- Rendered on MapLibre via **3 separate constant-paint GeoJSON layers** strictly below your GPS track:
  - **Open:** Alpine Green (`#22C55E`) highlight casing
  - **Wind Hold:** Signal Amber (`#F59E0B`) dashed line
  - **Closed:** Rescue Red (`#EF4444`) dashed line
- **Multi-Provider Chain (87 Built-In SK + CZ + AT + DE + CH Feeds + Custom JSON + OSM):**
  1. **Built-in Swiss Live Feeds** (20 resorts: 16 unified **Intermaps Live JSON** resorts incl. Verbier – 4 Vallées, Jungfrau Region, Davos Klosters, Arosa Lenzerheide, Samnaun, Gstaad, Saas-Fee, Aletsch Arena, Andermatt–Sedrun–Disentis, Engelberg–Titlis, Engadin St. Moritz & more + 4 Tier-1 native feeds via `SwissNativeResortStatusParser`: Zermatt – Matterhorn, Flims Laax Falera, Adelboden–Lenk & Flumserberg — see [Switzerland Live Pack](Switzerland-Live-Pack)).
  2. **Built-in Austrian Live Feeds** (24 resorts: 21 unified **Intermaps Live JSON** resorts across East Austria, Salzburg, Kärnten, Tirol & Vorarlberg + 3 **TMR Austria** resorts: *Mölltaler Gletscher*, *Ankogel – Mallnitz*, *Muttereralm*, with German `ß -> ss` & lift/piste keyword matching — see [Austria Live Pack](Austria-Live-Pack)).
  3. **Built-in German Live Feeds** (18 resorts: 13 unified **Intermaps Live JSON** resorts incl. Zugspitze, Garmisch-Classic, Oberstdorf-Kleinwalsertal, Brauneck, Spitzingsee, Sudelfeld, Balderschwang, Grasgehren, Jenner, Feldberg, Großer Arber, Winterberg & Fichtelberg + 5 pure-Kotlin **SSR HTML** feeds via `GermanHtmlResortStatusParser`: Winklmoosalm-Steinplatte, Oberjoch, Willingen, Wurmberg & Wendelstein — see [Germany Live Pack](Germany-Live-Pack)).
  4. **Built-in Slovak Live Feeds** (14 resorts: 4 **TMR** resorts — Jasná, Tatranská Lomnica, Štrbské Pleso, Starý Smokovec — plus 10 **Slovak resort HTML/JSON** feeds via `SlovakHtmlResortStatusParser`: Donovaly, Roháče – Spálená, Bachledka, Kubínska hoľa, Snowparadise Veľká Rača, Malinô Brdo – Ružomberok, Winter Park Martinky, Orava Snow, Snowland Valčianska dolina, and Ski Telgárt — see [Slovakia Live Pack](Slovakia-Live-Pack)).
  5. **Built-in Czech Live Feeds** (11 resorts: **SkiResort Černá hora – Pec** 5-area OpenAPI 3.1 JSON Data Hub with **Priority 0 deterministic OSM Way ID matching (`externalIds.osm[]`)**, **Špindlerův Mlýn** & **Ski Ještěd** TMR Live, plus **Klínovec**, **Dolní Morava**, **Skiareál Lipno**, **Tanvaldský Špičák**, and **Ski Bílá** — see [Czechia Live Pack](Czechia-Live-Pack)).
  6. **Custom Liftie / Open Resort JSON Feed URL:** Configure any self-hosted `pirxpilot/liftie` or public resort JSON endpoint (with `{resort}` slug substitution and built-in test button) under **Settings → Live Resort Status Feed**.
  7. **OSM Operational Tags** (`piste:status`, `aerialway:status`, `disused:*`) from local OSM cache.
  8. **Honest Fallback + Wind Advisory:** When no operator feed covers a resort, PisteLab never fabricates status — it clearly informs you and shows a live Open-Meteo summit wind-hold risk advisory (`>= 18 m/s`).
  - `ResortLiveStatusSheet` includes locale-prioritized **`All / SK / CZ / AT / DE / CH`** country filter chips auto-seeded to the active resort's country for 1-tap switching across all 87 built-in feeds.
