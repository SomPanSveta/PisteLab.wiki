# Czechia Live Pack (`v0.16.0`)

Introduced in **`v0.16.0`** (and expanded into a unified **`SK + CZ + AT + DE` Regional Live Pack** alongside the **[Austria Live Pack](Austria-Live-Pack)** and **[Germany Live Pack](Germany-Live-Pack)**), the **Czechia Live Pack** delivers real-time lift/slope/snow operational feeds, official ČHMÚ mountain weather stations, Horská služba ČR / EAWS daily avalanche bulletins, 12 built-in Czech ski resort presets, and live mountain webcams — **100% free and zero API keys required**.

> Looking for Slovak, Austrian, or German resorts? See the companion **[Slovakia Live Pack (TMR, SHMÚ & HZS)](Slovakia-Live-Pack)**, **[Austria Live Pack (Intermaps, TMR, GeoSphere, LWD & EAWS)](Austria-Live-Pack)**, and **[Germany Live Pack (Intermaps, HTML, LWD Bayern, DWD & EAWS)](Germany-Live-Pack)** pages.

---

## 1. 11 Built-In Czech Live Lift, Slope & Snow Feeds

PisteLab includes **11 built-in zero-config Czech live resort feeds** that auto-load when panning over a covered resort on the MapLibre ski map or selecting it in `ResortLiveStatusSheet`, backed by a 10-minute memory + atomic disk cache with offline stale-cache fallback and non-poisoning retry behavior:

### A. SkiResort ČERNÁ HORA – PEC Official OpenAPI 3.1 JSON Data Hub (5 Areas)
- **Endpoint:** `https://data.skiresort.cz/api/v2/{status,lifts,slopes,weather}` (`SkiResortDataHubParser`)
- **Covered Areas:**
  1. **Černá hora – Janské Lázně** (`area:cerna-hora`)
  2. **Pec pod Sněžkou** (`area:pec`)
  3. **Velká Úpa** (`area:velka-upa`)
  4. **Černý Důl** (`area:cerny-dul`)
  5. **Svoboda nad Úpou** (`area:svoboda`)
- **Priority 0 Deterministic OSM Way ID Matching:** Extracts `externalIds.osm[]` (`"way/<id>"`) directly from Data Hub metadata and matches MapLibre OSM features deterministically (`LiveStatusFeatureMatcher`, score `1.0f`) — eliminating name-matching ambiguity even on unnamed ways.
- **Telemetry & Attribution:** Parses day/evening session deduplication, `open` / `partial` / `hold` (`weather-wind` -> `WIND_HOLD`) / `closed` / `scheduled` states, closure reasons, daily operating hours, and snow depth (`snow-depth-min` / `max` in SI `m`), displaying the mandatory attribution **`Data Hub SkiResort ČERNÁ HORA – PEC · Zdroj dat: www.holidayinfo.cz, (c) Sitour CZ`**.

### B. TMR Live Feeds (2 Resorts)
- **Špindlerův Mlýn** (`laravel.skiareal.cz/api/spindleruv-mlyn/{lanovky,snehove-zjazdovky}`)
- **Ski Ještěd** (`laravel.skijested.cz/api/jested/{lanovky,snehove-zjazdovky}`)
- Powered by generalized `BuiltInLiveFeedTarget.TmrSite` & `TmrResortStatusParser` with `Open restricted` handling (`status-3` / `prev3.png`), SI snow depth, and surface quality grades.

### C. Resilient Czech Resort HTML Parsers (5 Resorts)
- **Klínovec** (`klinovec.cz`) — responsive table deduplication + weekend schedule (`provoz so-ne` -> `SCHEDULED`)
- **Dolní Morava** (`dolnimorava.cz/sjezdovky-lanovky-a-vleky` + `/pocasi`) — parallel slope status + snow depth & lift summary counts
- **Skiareál Lipno** (`lipno.info`) — live slope status + snow depth
- **Tanvaldský Špičák** (`skijizerky.cz`) — live lifts, slopes & snow depth
- **Ski Bílá** (`skibila.cz`) — live lifts, slopes & piste snow depth range
- All HTML parsers (`CzechHtmlResortStatusParser`) live in pure Kotlin `domain/status/` and gracefully return `Result.failure` on upstream layout changes without poisoning cached data.

---

## 2. 24 Live Official ČHMÚ Mountain Weather Stations (Open Data, CC BY 4.0)

PisteLab fetches official **10-minute automatic station observations** directly from **ČHMÚ Open Data** (`https://opendata.chmi.cz/meteorology/climate/now/`), reporting live temperature (`T`), wind speed (`F`), gusts (`Fmax` with wind-hold risk highlight `>= 18 m/s`), wind direction (`D`), humidity (`H`), pressure (`P`), 10-minute precipitation (`SRA10M`), and ultrasonic **measured snow depth (`SCEa`, converted to SI `m`)**:

| Mountain Range | Verified ČHMÚ Stations (Elevation) |
| :--- | :--- |
| **Krkonoše** (6) | **Sněžka** (1,602 m), **Luční bouda** (1,413 m), **Labská bouda** (1,320 m), **Černá hora** (1,297 m), **Pec pod Sněžkou** (816 m), **Harrachov** (675 m) |
| **Jeseníky & Králický Sněžník** (5) | **Praděd** (1,490 m), **Malý Děd** (1,367 m), **Šerák** (1,328 m), **Dolní Morava – Slaměnka** (1,105 m), **Červenohorské sedlo** (1,010 m) |
| **Krušné hory** (2) | **Klínovec** (1,236 m), **Měděnec** (828 m) |
| **Šumava** (3) | **Churáňov** (1,118 m), **Horská Kvilda** (1,052 m), **Volary** (749 m) |
| **Beskydy** (3) | **Lysá hora** (1,322 m), **Bílý Kříž** (892 m), **Bílá – Salajka** (725 m) |
| **Jizerské hory** (4) | **Kořenov – Jizerka** (858 m), **Bedřichov** (777 m), **Desná – Souš** (772 m), **Liberec** (398 m) |
| **Orlické hory** (1) | **Velká Deštná** (1,105 m) |

Includes automatic UTC midnight date rollover fallback, 5-minute memory + disk cache (`cacheDir/czechia_live_cache/`), and offline stale display.

---

## 3. Official Horská služba ČR / EAWS Daily Avalanche Bulletins

PisteLab parses official daily **Horská služba ČR** bulletins published via **EAWS CAAMLv6 JSON** (`https://static.avalanche.report/eaws_bulletins/{YYYY-MM-DD}/{YYYY-MM-DD}-CZ.json`) enriched with the HS ČR raw JSON feed (`{YYYY-MM-DD}-CZ.raw.json`):
- **Covered Official Avalanche Regions:**
  - **`CZ-04`** — Krkonoše
  - **`CZ-06`** — Jeseníky (incl. Králický Sněžník)
  - **`CZ-07`** — Beskydy
  - *(Non-avalanche ranges such as Krušné hory, Šumava, Jizerské hory, and Orlické hory cleanly return `null` with 0 HTTP calls.)*
- **What is displayed:** Official 1–5 EAWS danger scale shields, **3-day forecast trend (`d1 → d2 → d3`)** & EAWS danger patterns (`DP1`..`DP10`), avalanche problem chips, critical elevation thresholds, dangerous aspects rendered on the custom Canvas 8-sector **`AvalancheAspectRose`**, expandable commentary, and direct `horskasluzba.cz` link.
- **Caching & Rollover:** Automatic CET (`Europe/Prague`) date rollover fallback before morning publication and a 1-hour offline memory + disk cache.

---

## 4. 12 Built-In Czech Resort Presets (`All / SK / CZ / AT / DE` Filter) & Live Webcams

Unified with the 15 Slovak, 24 Austrian, and 18 German presets under `RegionalResortCatalog` with OLED **`All / SK / CZ / AT / DE`** country filter chips in **Snow Forecast**, **Resort Explorer**, and **Live Status** (locale-prioritized ordering puts CZ resorts first in `cs`, DE/AT first in `de`, and SK first in `sk`):

| # | Resort Preset | Mountain Range | Base – Summit | Built-In Live Feed | Avalanche Region |
| :---: | :--- | :--- | :---: | :--- | :---: |
| 1 | **Špindlerův Mlýn** | Krkonoše | 702 – 1,235 m | TMR Live (`skiareal.cz`) | `CZ-04` |
| 2 | **Černá hora – Janské Lázně** | Krkonoše | 625 – 1,260 m | SkiResort Data Hub v2 | `CZ-04` |
| 3 | **Pec pod Sněžkou** | Krkonoše | 830 – 1,215 m | SkiResort Data Hub v2 | `CZ-04` |
| 4 | **Velká Úpa** | Krkonoše | 710 – 1,060 m | SkiResort Data Hub v2 | `CZ-04` |
| 5 | **Černý Důl** | Krkonoše | 620 – 865 m | SkiResort Data Hub v2 | `CZ-04` |
| 6 | **Ski Ještěd** | Ještědský hřbet | 540 – 1,000 m | TMR Live (`skijested.cz`) | — |
| 7 | **Klínovec** | Krušné hory | 750 – 1,244 m | HTML (`klinovec.cz`) | — |
| 8 | **Dolní Morava** | Králický Sněžník | 740 – 1,232 m | HTML (`dolnimorava.cz`) | `CZ-06` |
| 9 | **Skiareál Lipno** | Šumava | 710 – 900 m | HTML (`lipno.info`) | — |
| 10 | **Tanvaldský Špičák** | Jizerské hory | 542 – 812 m | HTML (`skijizerky.cz`) | — |
| 11 | **Kouty nad Desnou** | Jeseníky | 580 – 1,100 m | *(Open-Meteo + ČHMÚ + Webcams)* | `CZ-06` |
| 12 | **Ski Bílá** | Beskydy | 518 – 774 m | HTML (`skibila.cz`) | `CZ-07` |

- **Live Czech Webcams:** Fast 5-minute cached JPEG previews + Chrome Custom Tabs launch combining official **ČHMÚ** CC BY 4.0 mountain observatory cameras (`produkty.chmi.cz`), native **`kouty.cz`** JPEGs, and resort-embedded slope cameras via **`exports.holidayinfo.cz`** (with mandatory `Zdroj dat: www.holidayinfo.cz, (c) Sitour CZ` & `ČHMÚ Open Data (CC BY 4.0)` UI attributions).
