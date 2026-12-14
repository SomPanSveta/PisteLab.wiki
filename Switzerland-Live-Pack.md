# Switzerland Live Pack (`v0.19.0`)

Introduced in **`v0.19.0`**, the **Switzerland Live Pack (Variant B)** expands PisteLab into a unified **`SK + CZ + AT + DE + CH` Regional Live Pack** delivering **20 built-in Swiss ski resorts — ALL 20 with live lift, slope & snow operational feeds**, **367 official Swiss mountain weather & snow stations** (**207 high-alpine SLF IMIS** stations + **160 MeteoSwiss 10-minute SwissMetNet** stations + daily total/new snow depth), official **WSL SLF Davos EAWS CAAMLv6** daily avalanche bulletins (all **133 `CH-*` micro-regions** in 4 languages: `en`, `de`, `fr`, `it`), and **40 binary-verified live HTTPS JPEG webcams** — **100% free and zero API keys required**.

> Looking for Slovak, Czech, Austrian, or German resorts? See **[Slovakia Live Pack (TMR, SHMÚ & HZS)](Slovakia-Live-Pack)**, **[Czechia Live Pack (Data Hub, TMR, ČHMÚ & HS ČR)](Czechia-Live-Pack)**, **[Austria Live Pack (Intermaps, TMR, GeoSphere, LWD & EAWS)](Austria-Live-Pack)**, and **[Germany Live Pack (Intermaps, HTML, LWD Bayern, DWD & EAWS)](Germany-Live-Pack)**.

---

## 1. 20 Built-In Swiss Resorts — All 20 with Live Lift, Slope & Snow Feeds

PisteLab includes **20 built-in zero-config Swiss resort presets** unified with Slovakia (15), Czechia (12), Austria (24), and Germany (18) under `RegionalResortCatalog` (**89 regional presets**, **87 built-in live feeds**) with locale-prioritized **`All / SK / CZ / AT / DE / CH`** filter chips in **Snow Forecast**, **Resort Explorer**, and the **Live Status Bottom Sheet** (auto-seeded to the active resort's country).

All feeds use a 10-minute memory + atomic disk cache with offline stale-cache fallback and multilingual lift/piste keyword matching (`LiveStatusFeatureMatcher`):

### A. Unified Intermaps Live JSON Feeds (16 Resorts)
- **Endpoints:** `https://winter.intermaps.com/<slug>/data?lang=en` (`IntermapsResortStatusParser`)
- **Live States:** Parses `OPEN`, `CLOSED`, wind-hold (`WIND_HOLD`), and `SCHEDULED` states directly onto MapLibre overlays, Tap-to-Inspect (`InspectedLiveStatusCard`), and `ResortLiveStatusSheet`.

### B. Tier-1 Native Feeds (4 Resorts via `SwissNativeResortStatusParser`)
- **Zermatt – Matterhorn**
- **Flims Laax Falera**
- **Adelboden–Lenk**
- **Flumserberg**

### Complete 20-Resort Swiss Catalog

| # | Swiss Resort Preset | Live Feed Provider |
| :---: | :--- | :--- |
| 1 | **Zermatt – Matterhorn** | Tier-1 Native (`SwissNativeResortStatusParser`) |
| 2 | **Flims Laax Falera** | Tier-1 Native (`SwissNativeResortStatusParser`) |
| 3 | **Adelboden–Lenk** | Tier-1 Native (`SwissNativeResortStatusParser`) |
| 4 | **Flumserberg** | Tier-1 Native (`SwissNativeResortStatusParser`) |
| 5 | **Verbier – 4 Vallées** | Intermaps Live JSON |
| 6 | **Jungfrau Region** | Intermaps Live JSON |
| 7 | **Davos Klosters** | Intermaps Live JSON |
| 8 | **Arosa Lenzerheide** | Intermaps Live JSON |
| 9 | **Samnaun – Silvretta Arena** | Intermaps Live JSON |
| 10 | **Gstaad** | Intermaps Live JSON |
| 11 | **Saas-Fee / Saastal** | Intermaps Live JSON |
| 12 | **Aletsch Arena** | Intermaps Live JSON |
| 13 | **Andermatt–Sedrun–Disentis** | Intermaps Live JSON |
| 14 | **Toggenburg** | Intermaps Live JSON |
| 15 | **Engelberg–Titlis** | Intermaps Live JSON |
| 16 | **Engadin St. Moritz** | Intermaps Live JSON |
| 17 | **Corvatsch / Furtschellas** | Intermaps Live JSON |
| 18 | **Hoch-Ybrig** | Intermaps Live JSON |
| 19 | **Grächen** | Intermaps Live JSON |
| 20 | **Lauchernalp – Lötschental** | Intermaps Live JSON |

---

## 2. Official Swiss Mountain Weather & Alpine Snow Stations (367 Stations)

### A. 207 High-Alpine SLF IMIS Stations (`measurement-api.slf.ch`)
Fetched directly from the **WSL Institute for Snow and Avalanche Research SLF** (`SlfImisStationParser`, `SwitzerlandWeatherRepository`), providing high-alpine telemetry across the Swiss Alps:
- Measured air temperature, wind speed & gusts (`>= 18 m/s` wind-hold risk highlight), wind direction, and daily total/new snow depth in strict SI units (`m`, `m/s`, `°C`, `degrees`).

### B. 160 MeteoSwiss 10-Minute SwissMetNet Stations (`data.geo.admin.ch` `VQHA80.csv`)
Fetched directly from **MeteoSwiss / Federal Office of Meteorology and Climatology** (`MeteoSwissStationParser`) via `data.geo.admin.ch` (`VQHA80.csv`), delivering 10-minute mountain and valley observations (temperature, wind/gusts, pressure, humidity, precipitation) merged with daily total and new snow depth measurements and backed by offline stale-cache fallback.

---

## 3. Official Swiss EAWS CAAMLv6 Avalanche Bulletins (`WSL SLF Davos`)

Powered by the shared pure-Kotlin **`EawsCaamlv6AvalancheParser`**, **`SwissAvalancheCatalog`**, and **`SwitzerlandAvalancheRepository`**:
- **Endpoint:** `https://aws.slf.ch/api/bulletin/caaml/{en,de,fr,it}/json` (1-hour offline cache in `cacheDir/switzerland_live_cache/`).
- **Coverage:** All **133 Swiss micro-regions (`CH-*`)** across the Swiss Alps and Jura.
- **4 Native Languages:** Automatically selects **`en`**, **`de`**, **`fr`**, or **`it`** to match PisteLab's active Per-App Language (with English fallback for other locales).
- Displays official 1–5 EAWS danger shields, avalanche problems, critical elevation bands, custom 8-sector **`AvalancheAspectRose`**, expandable commentary, off-season expiration handling, and mandatory **WSL SLF Davos** attribution.

---

## 4. 40 Binary-Verified Live HTTPS JPEG Swiss Webcams

Fast 5-minute cached JPEG previews + 1-tap Chrome Custom Tabs launch across all 20 Swiss resorts (`SwissStationsAndWebcams`, `WebcamPreviewRepository`):
- **Providers:** **Roundshot**, **Feratel**, **Panomax**, **`sky-cam.ch`**, and official resort cameras.
- **Total Regional Webcam Coverage:** **150+ verified live webcams** across Slovakia (36), Czechia, Austria, Germany (40), and Switzerland (40).
