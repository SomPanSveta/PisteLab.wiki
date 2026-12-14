# Austria Live Pack (`v0.17.0`)

Introduced in **`v0.17.0`**, the **Austria Live Pack** expands PisteLab into a unified **`SK + CZ + AT` Regional Live Pack** delivering **24 built-in Austrian ski resorts — ALL 24 with live lift & slope operational feeds**, official **GeoSphere Austria TAWES** & **LWD Tirol** alpine weather/snow stations, **7-state Austrian EAWS / ALBINA** daily avalanche bulletins (141 micro-regions), and **35+ verified live Austrian webcams** — **100% free and zero API keys required**.

> Looking for Slovak, Czech, or German resorts? See the companion **[Slovakia Live Pack (TMR, SHMÚ & HZS)](Slovakia-Live-Pack)**, **[Czechia Live Pack (Data Hub, TMR, ČHMÚ & HS ČR)](Czechia-Live-Pack)**, and **[Germany Live Pack (Intermaps, HTML, LWD Bayern, DWD & EAWS)](Germany-Live-Pack)** pages.

---

## 1. 24 Built-In Austrian Resorts — All 24 with Live Lift & Slope Feeds

PisteLab includes **24 built-in zero-config Austrian resort presets** unified with Slovakia (15), Czechia (12), and Germany (18) under `RegionalResortCatalog` (**69 regional presets**, **67 built-in live feeds**) with locale-prioritized **`All / SK / CZ / AT / DE`** filter chips in **Snow Forecast**, **Resort Explorer**, and the **Live Status Bottom Sheet** (auto-seeded to the active resort's country).

All feeds feature a 10-minute memory + atomic disk cache with offline stale-cache fallback and non-poisoning retry behavior, plus German `ß -> ss` normalization and German lift/piste keyword matching (`LiveStatusFeatureMatcher`):

### A. Unified Intermaps Live JSON Feeds (21 Resorts)
- **Endpoints:** `https://winter.intermaps.com/<slug>/data?lang=en` and `https://zillertal.intermaps.com/zillertalarena/data?lang=en` (`IntermapsResortStatusParser`)
- **Live States:** Parses `OPEN`, `CLOSED`, wind-hold (`closed_atmos` -> `WIND_HOLD`), `SCHEDULED`, and avalanche closures directly onto MapLibre overlays, Tap-to-Inspect (`InspectedLiveStatusCard`), and `ResortLiveStatusSheet`.

### B. TMR Austria Live Feeds (3 Resorts)
- **Mölltaler Gletscher** (`laravel.moelltaler-gletscher.at/api/molltaler/{lanovky,snehove-zjazdovky}`)
- **Ankogel – Mallnitz** (`laravel.moelltaler-gletscher.at/api/ankogel/{lanovky,snehove-zjazdovky}`)
- **Muttereralm** (`laravel.muttereralm.at/api/muttereralm/{lanovky,snehove-zjazdovky}`)
- Powered by generalized `BuiltInLiveFeedTarget.TmrSite` & `TmrResortStatusParser` with per-slope SI snow depth and surface quality grades.

### Complete 24-Resort Austrian Catalog

| Cluster | # | Austrian Resort Preset | Live Feed Provider | Avalanche State |
| :--- | :---: | :--- | :--- | :---: |
| **East Austria** (8) | 1 | **Stuhleck** | Intermaps Live (`stuhleck`) | `AT-06` (STMK) |
| | 2 | **Semmering – Hirschenkogel** | Intermaps Live (`semmering`) | `AT-03` (NÖ) |
| | 3 | **Hochkar** | Intermaps Live (`hochkar`) | `AT-03` (NÖ) |
| | 4 | **Lackenhof am Ötscher** | Intermaps Live (`oetscher`) | `AT-03` (NÖ) |
| | 5 | **Schladming – Dachstein (Planai / 4-Berge)** | Intermaps Live (`schladming_dachstein`) | `AT-06` (STMK) |
| | 6 | **Kreischberg** | Intermaps Live (`kreischberg`) | `AT-06` (STMK) |
| | 7 | **Dachstein West** | Intermaps Live (`dachstein_west`) | `AT-04` (OÖ) |
| | 8 | **Hinterstoder** | Intermaps Live (`hinterstoder`) | `AT-04` (OÖ) |
| **Salzburg & Kärnten** (8) | 9 | **Obertauern** | Intermaps Live (`obertauern`) | `AT-05` (SBG) |
| | 10 | **Snow Space Salzburg (Ski amadé)** | Intermaps Live (`salzburger_sportwelt`) | `AT-05` (SBG) |
| | 11 | **Saalbach Hinterglemm Leogang Fieberbrunn** | Intermaps Live (`saalbach_hinterglemm_leogang_fieberbrunn`) | `AT-05` (SBG) |
| | 12 | **Kitzsteinhorn – Kaprun** | Intermaps Live (`kitzsteinhorn`) | `AT-05` (SBG) |
| | 13 | **Zell am See – Kaprun** | Intermaps Live (`zell_am_see`) | `AT-05` (SBG) |
| | 14 | **Nassfeld** | Intermaps Live (`nassfeld`) | `AT-02` (KTN) |
| | 15 | **Mölltaler Gletscher** | TMR Live (`moelltaler-gletscher.at`) | `AT-02` (KTN) |
| | 16 | **Ankogel – Mallnitz** | TMR Live (`ankogel-ski.at`) | `AT-02` (KTN) |
| **Tirol & Vorarlberg** (8) | 17 | **Kitzbühel (KitzSki)** | Intermaps Live (`kitzski`) | `AT-07` (TIROL) |
| | 18 | **Sölden** | Intermaps Live (`soelden`) | `AT-07` (TIROL) |
| | 19 | **Ischgl – Silvretta Arena** | Intermaps Live (`silvretta_arena`) | `AT-07` (TIROL) |
| | 20 | **Ski Arlberg** | Intermaps Live (`skiarlberg`) | `AT-07` / `AT-08` |
| | 21 | **Zillertal Arena** | Intermaps Live (`zillertalarena`) | `AT-07` (TIROL) |
| | 22 | **Hintertuxer Gletscher** | Intermaps Live (`hintertuxer_gletscher`) | `AT-07` (TIROL) |
| | 23 | **SkiWelt Wilder Kaiser – Brixental** | Intermaps Live (`skiwelt`) | `AT-07` (TIROL) |
| | 24 | **Muttereralm** | TMR Live (`muttereralm.at`) | `AT-07` (TIROL) |

---

## 2. Official Austrian Mountain Weather & High-Alpine Snow Stations

### A. 31 Verified GeoSphere Austria TAWES Alpine Stations (`tawes-v1-10min`, CC BY 4.0)
Fetched directly from the **GeoSphere Austria Open Data Hub** (`GeoSphereTawesParser`, `AustriaWeatherRepository`), reporting live 10-minute temperature, wind speed & gusts (wind-hold risk highlight `>= 18 m/s`), direction, humidity, air pressure, precipitation, and snow depth across all 7 Austrian Alpine federal states:

| Federal State | Verified GeoSphere Austria TAWES Stations (Elevation) |
| :--- | :--- |
| **Tirol (`AT-07`)** (8) | **Brunnenkogel / Ötztaler Alpen** (3,437 m), **Pitztaler Gletscher** (2,864 m), **Ischgl / Idalpe** (2,327 m), **Patscherkofel** (2,251 m), **Galzig** (2,079 m), **Obergurgl** (1,941 m), **Hahnenkamm / Ehrenbachhöhe** (1,794 m), **Hintertux / Zillertal** (1,505 m) |
| **Salzburg (`AT-05`)** (6) | **Sonnblick** (3,109 m), **Rudolfshütte-Alpinzentrum** (2,317 m), **Schmittenhöhe** (1,956 m), **Obertauern** (1,772 m), **Loferer Alm** (1,619 m), **Saalbach** (975 m) |
| **Vorarlberg (`AT-08`)** (4) | **Valluga** (2,805 m), **Laterns / Gapfohl** (1,559 m), **Warth** (1,478 m), **Gaschurn** (985 m) |
| **Steiermark (`AT-06`)** (4) | **Schöckl** (1,443 m), **Stolzalpe** (1,291 m), **Präbichl** (1,215 m), **Ramsau / Dachstein** (1,207 m) |
| **Kärnten (`AT-02`)** (4) | **Villacher Alpe** (2,117 m), **Katschberg** (1,635 m), **Kanzelhöhe** (1,520 m), **Flattnitz** (1,437 m) |
| **Oberösterreich (`AT-04`)** (3) | **Dachstein-Hunerkogel** (2,700 m), **Dachstein-Schladminger Gletscher** (2,520 m), **Feuerkogel** (1,618 m) |
| **Niederösterreich (`AT-03`)** (2) | **Rax / Seilbahn-Bergstation** (1,547 m), **Semmering / Pass** (988 m) |

### B. 266 Live LWD Tirol High-Alpine Snow & Wind Stations (CC BY 4.0)
- **Endpoint:** `https://static.avalanche.report/weather_stations/stations.geojson` (`LwdSnowStationParser`)
- Indexes **266 live Tyrolean summit & ridge stations** adding measured **total snow depth (`HS`)** and **24-hour new snow (`HSD24`)** in SI meters alongside wind and air/snow-surface temperature.

---

## 3. Official 7-State Austrian EAWS / ALBINA Avalanche Bulletins (141 Micro-Regions)

Powered by the shared pure-Kotlin **`EawsCaamlv6AvalancheParser`** and **`AustrianAvalancheCatalog`** (with interstate border disambiguation anchors and unified EAWS archive fallback):
- **Kärnten (`AT-02`)** — `de`, `en`, `it`, `fr`, `es`, `sl`
- **Niederösterreich (`AT-03`)** — `de`, `en`
- **Oberösterreich (`AT-04`)** — `de`, `en`
- **Salzburg (`AT-05`)** — `de`, `en`
- **Steiermark (`AT-06`)** — `de`, `en`, `it`
- **Tirol (`AT-07`)** — `de`, `en`, `it`, `fr`, `es`, `sl`
- **Vorarlberg (`AT-08`)** — `de`, `en`
- Displays official 1–5 EAWS danger shields split by elevation band, avalanche problem chips, critical elevation thresholds, dangerous aspects on the custom Canvas 8-sector **`AvalancheAspectRose`**, expandable commentary, and direct federal warning-service portal links (1-hour offline disk cache in `cacheDir/austria_live_cache/`).

---

## 4. 35+ Verified Live Austrian Webcams

Fast 5-minute cached JPEG previews + 1-tap Chrome Custom Tabs launch across all major Austrian regions (`AustrianStationsAndWebcams`, `WebcamSourceProvider`):
- **`foto-webcam.eu`:** Compliant uncropped 16:9 rendering (`ContentScale.Fit`) with mandatory clickable **`www.foto-webcam.eu`** attribution.
- **Direct Resort & TMR Cameras:** Official high-resolution snapshots for *Muttereralm*, *Saalbach*, *Ischgl*, *SkiWelt*, and more.
- **Feratel & Panomax:** Verified summit & valley snapshot streams with explicit provider attribution.
