# Germany Live Pack (`v0.18.0`)

Introduced in **`v0.18.0`**, the **Germany Live Pack (Variant B)** expands PisteLab into a unified **`SK + CZ + AT + DE` Regional Live Pack** delivering **18 built-in German ski resorts — ALL 18 with live lift, slope & snow operational feeds**, **33 official German weather & alpine snow stations** (**20 LWD Bayern** high-alpine 10-minute stations + **13 DWD Open Data** mountain stations), official **Lawinenwarndienst Bayern EAWS CAAMLv6** daily avalanche bulletins (all 10 Bavarian micro-regions `DE-BY-11`..`DE-BY-60`), and **40 verified direct HTTPS JPEG webcams** — **100% free and zero API keys required**.

> Looking for Slovak, Czech, or Austrian resorts? See **[Slovakia Live Pack (TMR, SHMÚ & HZS)](Slovakia-Live-Pack)**, **[Czechia Live Pack (Data Hub, TMR, ČHMÚ & HS ČR)](Czechia-Live-Pack)**, and **[Austria Live Pack (Intermaps, TMR, GeoSphere, LWD & EAWS)](Austria-Live-Pack)**.

---

## 1. 18 Built-In German Resorts — All 18 with Live Lift, Slope & Snow Feeds

PisteLab includes **18 built-in zero-config German resort presets** unified with Slovakia (15), Czechia (12), and Austria (24) under `RegionalResortCatalog` (**69 regional presets**, **67 built-in live feeds**) with locale-prioritized **`All / SK / CZ / AT / DE`** filter chips in **Snow Forecast**, **Resort Explorer**, and the **Live Status Bottom Sheet** (auto-seeded to the active resort's country).

All feeds use a 10-minute memory + atomic disk cache with offline stale-cache fallback and German `ß -> ss` lift/piste keyword matching (`LiveStatusFeatureMatcher`):

### A. Unified Intermaps Live JSON Feeds (13 Resorts)
- **Endpoints:** `https://winter.intermaps.com/<slug>/data?lang=en` (`IntermapsResortStatusParser`)
- **Live States:** Parses `OPEN`, `CLOSED`, wind-hold (`WIND_HOLD`), and `SCHEDULED` states directly onto MapLibre overlays, Tap-to-Inspect (`InspectedLiveStatusCard`), and `ResortLiveStatusSheet`.

### B. Pure-Kotlin SSR HTML Feeds (5 Resorts via `GermanHtmlResortStatusParser`)
- **Winklmoosalm-Steinplatte** (`winklmoosalm.de/anlagen`)
- **Oberjoch (Bad Hindelang)** (`bergbahnen-hindelang-oberjoch.de/status/`)
- **Willingen (Sauerland)** (`skigebiet-willingen.de/news-vom-skigebiet/lift-und-pistenstatus/`) — includes per-lift SI snow depth & floodlight status
- **Wurmberg / Braunlage** (`wurmberg-seilbahn.de/uebersicht-lifte-pisten.html`)
- **Wendelstein** (`wendelsteinbahn.de/wetter`) — includes Seilbahn/Zahnradbahn wind-hold & revision notices + SI snow depth

### Complete 18-Resort German Catalog

| Cluster | # | German Resort Preset | Live Feed Provider | Avalanche Region |
| :--- | :---: | :--- | :--- | :---: |
| **Bavarian Alps** (12) | 1 | **Zugspitze (Zugspitzplatt)** | Intermaps Live (`zugspitzplatt`) | `DE-BY-30` |
| | 2 | **Garmisch-Classic** | Intermaps Live (`zugspitzbahn_garmisch`) | `DE-BY-30` |
| | 3 | **Oberstdorf-Kleinwalsertal** | Intermaps Live (`oberstdorf_kleinwalsertal`) | `DE-BY-12` |
| | 4 | **Brauneck-Lenggries** | Intermaps Live (`brauneck`) | `DE-BY-41` |
| | 5 | **Spitzingsee-Tegernsee** | Intermaps Live (`spitzingsee`) | `DE-BY-42` |
| | 6 | **Sudelfeld-Bayrischzell** | Intermaps Live (`sudelfeld`) | `DE-BY-43` |
| | 7 | **Balderschwang** | Intermaps Live (`hoernerdoerfer`) | `DE-BY-11` |
| | 8 | **Grasgehren** | Intermaps Live (`hoernerdoerfer`) | `DE-BY-11` |
| | 9 | **Jenner (Berchtesgaden)** | Intermaps Live (`jennerbahn`) | `DE-BY-60` |
| | 10 | **Winklmoosalm-Steinplatte** | SSR HTML (`winklmoosalm.de`) | `DE-BY-52` |
| | 11 | **Oberjoch (Bad Hindelang)** | SSR HTML (`bergbahnen-hindelang-oberjoch.de`) | `DE-BY-12` |
| | 12 | **Wendelstein** | SSR HTML (`wendelsteinbahn.de`) | `DE-BY-43` |
| **Mittelgebirge** (6) | 13 | **Feldberg (Schwarzwald)** | Intermaps Live (`feldberg`) | — |
| | 14 | **Großer Arber** | Intermaps Live (`arber`) | — |
| | 15 | **Winterberg Skiliftkarussell** | Intermaps Live (`winterberg`) | — |
| | 16 | **Fichtelberg / Oberwiesenthal** | Intermaps Live (`fichtelberg`) | — |
| | 17 | **Willingen (Sauerland)** | SSR HTML (`skigebiet-willingen.de`) | — |
| | 18 | **Wurmberg / Braunlage** | SSR HTML (`wurmberg-seilbahn.de`) | — |

---

## 2. 33 Official German Weather & Alpine Snow Stations

### A. 20 LWD Bayern High-Alpine 10-Minute Stations (`api-la-dok.bayern.de`)
Fetched directly from the official **Lawinenwarndienst Bayern** API (`LwdBayernStationParser`, `GermanyWeatherRepository`), reporting 10-minute measured total snow depth (`HS` in SI meters), computed **24-hour new snow (`HSD24`)**, air & snow-surface temperature, wind speed & gusts (`>= 18 m/s` wind-hold risk highlight), and wind direction across all 20 Bavarian high-alpine complexes:
- *Zugspitze (2,960 / 2,420 m)*, *Funtenseetauern / Kühroint (2,520 / 1,420 m)*, *Karwendel (2,340 / 2,300 m)*, *Nebelhorn (2,220 / 2,075 m)*, *Fellhorn (1,960 / 1,610 m)*, *Wendelstein (1,838 / 1,580 m)*, *Osterfelder (1,800 m)*, *Reiteralpe (1,755 m)*, *Tegelberg (1,720 m)*, *Hochgrat / Hörmoos (1,720 m)*, *Schneibsteinhaus / Jenner (1,670 m)*, *Rauschberg (1,635 m)*, *Brecherspitz / Spitzingsee (1,625 m)*, *Herzogstand (1,625 m)*, *Dürrnbachhorn (1,580 m)*, *Brauneck (1,550 m)*, *Kampenwand (1,520 m)*, *Pürschling (1,370 m)*, *Schwarzenberg (1,355 m)*, and *Lenggrieser Hütte (1,340 m)*.

### B. 13 DWD Open Data Mountain Stations (`opendata.dwd.de` POI CSV)
Fetched directly from **Deutscher Wetterdienst (DWD)** Open Data POI CSV (`DwdPoiCsvParser`, CC BY 4.0 / GeoNutzV) with concurrent fetch, co-located station merging, and 15-minute cache:
- **Zugspitze** (`10961`, 2,960 m), **Feldberg / Schwarzwald** (`10908`, 1,486 m), **Großer Arber** (`10791`, 1,446 m), **Fichtelberg** (`10578`, 1,213 m), **Brocken** (`10453`, 1,142 m), **Hohenpeißenberg** (`10962`, 977 m), **Schmücke / Thüringer Wald** (`10552`, 937 m), **Wasserkuppe** (`10544`, 921 m), **Zinnwald-Georgenfeld** (`10582`, 877 m), **Kahler Asten / Winterberg** (`10427`, 839 m), **Oberstdorf** (`10948`, 810 m), **Kleiner Feldberg / Taunus** (`10635`, 805 m), and **Garmisch-Partenkirchen** (`10963`, 719 m).

---

## 3. Official Bavarian EAWS CAAMLv6 Avalanche Bulletins (`DE-BY`)

Powered by the shared pure-Kotlin **`EawsCaamlv6AvalancheParser`**, **`GermanAvalancheCatalog`**, and **`GermanyAvalancheRepository`**:
- **Primary Endpoint:** `https://static.de-by.lawinen-warnung.eu/bulletins/latest/DE-BY_{de,en}_CAAMLv6.json` (with EAWS daily archive fallback and 1-hour offline cache in `cacheDir/germany_live_cache/`).
- **All 10 Bavarian Micro-Regions (`DE-BY-11`..`DE-BY-60`):**
  - `DE-BY-11` Allgäu Prealps · `DE-BY-12` Allgäu Alps Central · `DE-BY-20` Ammergau Alps North · `DE-BY-30` Werdenfels Alps · `DE-BY-41` Bavarian Prealps West · `DE-BY-42` Bavarian Prealps Central · `DE-BY-43` Bavarian Prealps East · `DE-BY-51` Chiemgau Alps West · `DE-BY-52` Chiemgau Alps East · `DE-BY-60` Berchtesgaden Alps.
- *(Non-alpine Mittelgebirge resorts cleanly return `null` with 0 HTTP calls.)*
- Displays official 1–5 EAWS danger shields, avalanche problems, critical elevations, custom 8-sector **`AvalancheAspectRose`**, expandable commentary in DE/EN, off-season expiration handling, and mandatory **Lawinenwarndienst Bayern** attribution (`https://lawinenwarndienst.bayern.de/`).

---

## 4. 40 Verified Direct HTTPS JPEG German Webcams

Fast 5-minute cached JPEG previews + 1-tap Chrome Custom Tabs launch across all Bavarian Alps and Mittelgebirge resorts (`GermanStationsAndWebcams`, `WebcamPreviewRepository`):
- **`foto-webcam.eu`:** Compliant uncropped 16:9 rendering (`ContentScale.Fit`) with mandatory clickable **`www.foto-webcam.eu`** attribution (*Wendelstein*, *Jenner*, *Balderschwang*, *Großer Arber*, *Ettelsberg / Willingen*, and more).
- **Feratel & Official Resort Cameras:** Verified direct HTTPS JPEG snapshots across *Zugspitze*, *Garmisch-Classic*, *Oberstdorf*, *Brauneck*, *Spitzingsee*, *Sudelfeld*, *Winklmoosalm*, *Oberjoch*, *Feldberg*, *Winterberg / Kahler Asten*, *Fichtelberg*, and *Wurmberg*.
