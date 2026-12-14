# Slovakia Live Pack (`v0.15.0`)

Introduced in **`v0.15.0`** (and unified with the **`v0.16.0` [Czechia Live Pack](Czechia-Live-Pack)** and **`v0.17.0` [Austria Live Pack](Austria-Live-Pack)** under `All / SK / CZ / AT` regional filter chips), the **Slovakia Live Pack** delivers real-time operational data, official mountain weather station measurements, daily avalanche bulletins, resort presets, and live webcams tailored for Slovak ski resorts — **100% free and zero API keys required**.

---

## 1. Live TMR Lifts, Slopes, Snow Depth & Wait Times

PisteLab includes built-in live feeds for the 4 Slovak TMR resorts:
- **Jasná – Nízke Tatry** (`laravel.jasna.sk/api/jasna/lanovky` & `snehove-zjazdovky`)
- **Tatranská Lomnica** (`laravel.vt.sk/api/vt/lanovky` & `snehove-zjazdovky`, section-filtered)
- **Štrbské Pleso** (`laravel.vt.sk/api/vt/lanovky` & `snehove-zjazdovky`, section-filtered)
- **Starý Smokovec – Hrebienok** (`laravel.vt.sk/api/vt/lanovky` & `snehove-zjazdovky`, section-filtered)

**What is displayed:**
- **Per Lift:** Live operational status (*Open* / *Closed* / *Wind Hold*), reported **queue wait time** when published, lift type, elevation, length, and hourly capacity.
- **Per Slope:** Live *Open* / *Closed* status, **snow depth on that exact piste** (`cm` or `in`), **snow condition grade** (*Very good*, *Good*, *Limited*, *Unsuitable*), difficulty, length, and start/finish elevations.
- **Where it appears:**
  - Directly on the **MapLibre live status overlay** (auto-loads when panning over a Slovak TMR resort, with anti-leakage coordinate guards so nearby resorts never contaminate each other).
  - Inside **Tap-to-Inspect** (`InspectedLiveStatusCard`) when tapping any lift or piste on the map.
  - Inside **Live Status Sheet** (`ResortLiveStatusSheet`) with 1-tap Slovak TMR switcher chips, Open Lifts/Pistes/Snow summary tiles, and compact SHMÚ/HZS badges.
- **Caching & Resilience:** 10-minute memory + atomic disk cache (`status_tmr_<key>`) with offline stale-cache fallback and non-poisoning retry behavior on transient outages.

---

## 2. Live SHMÚ High-Mountain Weather Stations (Open Data)

Unlike forecast models, PisteLab fetches **real measured 1-minute observations** from official **SHMÚ Open Data** (`https://opendata.shmu.sk/meteorology/climate/now/data/`):

| Resort Coverage | SHMÚ Station (`ind_kli`) | Elevation | Live Measured Telemetry |
| :--- | :--- | :---: | :--- |
| **Jasná – Nízke Tatry** | **Chopok** (`11916`) | 2,005 m | Live temp, average & gust wind + compass direction (wind-hold risk highlight `>= 18 m/s`), pressure (`hPa`), humidity |
| **Tatranská Lomnica** | **Lomnický štít** (`11930`) & **Skalnaté pleso** (`11931`) | 2,635 m / 1,778 m | Live temp, ridge wind/gusts, **measured snow depth**, pressure |
| **Štrbské Pleso** | **Štrbské Pleso** (`11933`) | 1,322 m | Live temp, wind/gusts, **measured snow depth**, **visibility (`m`/`km`/`mi`)** for fog detection, pressure |
| **Regional Surroundings** | **Poprad – Tatry** (`11934`), **Liesek** (`11918`), **Oravská Lesná** (`11868`), **Telgárt** (`11938`) | 692 – 901 m | Valley & Orava/Tatry reference observations |

Includes automatic midnight CET folder rollover fallback and a 5-minute memory/disk cache with offline stale display.

---

## 3. Official Daily HZS Avalanche Bulletin (`laviny.sk`)

PisteLab parses the official daily **HZS / Stredisko lavínovej prevencie** EAWS CAAML XML feed (`https://static.laviny.sk/bulletins/latest/sk.xml` for `sk`/`cs` and `en.xml` for other locales, honoring Per-App Language):
- Covers all **8 official Slovak EAWS regions (`SK-01`..`SK-08`)**: High Tatras East/West, Western Tatras, Low Tatras East/West, Veľká Fatra, and Krivánska & Lúčanská Malá Fatra.
- Displays **EAWS danger level shields (`1–5`)** split by elevation band, **avalanche problem chips** (wind slab, new snow, persistent weak layers, wet snow, gliding snow), a custom Canvas **8-sector Aspect Compass Rose**, danger trend, expandable official HZS commentary, and a direct `laviny.sk` link (1-hour offline disk cache).

---

## 4. 9 Built-In Slovak Resort Presets & 14 Live Webcams

- **9 1-Tap Presets** (`SlovakResortCatalog`, unified with 12 Czech and 24 Austrian presets in `RegionalResortCatalog` with **`All / SK / CZ / AT`** filter chips) surfaced in **Snow Forecast**, local offline search, and **Resort Explorer** with verified summit/base coordinates & elevations:
  1. **Jasná – Nízke Tatry** (2,004 m / 943 m)
  2. **Tatranská Lomnica** (2,190 m / 888 m)
  3. **Štrbské Pleso** (1,825 m / 1,378 m)
  4. **Starý Smokovec – Hrebienok** (1,285 m / 1,010 m)
  5. **Donovaly** (1,361 m / 914 m)
  6. **Roháče – Spálená** (1,490 m / 1,030 m)
  7. **Bachledka** (1,160 m / 820 m)
  8. **Kubínska hoľa** (1,396 m / 720 m)
  9. **Vrátna** (1,520 m / 600 m)
- **14 Live Resort Webcams** with 5-minute cached JPEG thumbnail previews + 1-tap Chrome Custom Tabs launch:
  - **Jasná:** Chopok (2,024 m), Priehyba (1,342 m), Biela Púť (1,117 m), Kosodrevina (1,488 m), Luková (1,670 m)
  - **Vysoké Tatry:** Lomnické sedlo (2,190 m), Skalnaté pleso (1,751 m), Lomnický štít (2,634 m), Štart (1,173 m), Tatranská Lomnica (904 m), Solisko (1,814 m), Štrbské Pleso (1,386 m), Hrebienok (1,285 m), Starý Smokovec (1,010 m)

---

## 5. 10-Day Mountain Snow Forecast (Worldwide via Open-Meteo)

Alongside Slovak live data, **Snow Forecast** (`pistelab://forecast`) provides a free 10-day alpine forecast for any resort worldwide via Open-Meteo:
- Splits hourly snowfall into **Overnight fresh snow (`16:00–08:00` after lifts close)** vs. **Daytime snowfall (`08:00–16:00`)** with 24h / 72h / 10-day totals and **Powder Alert** badges.
- Shows **summit freezing level (`0 °C`)** vs. summit elevation, **ridge wind speed & gusts** with wind-hold risk tiers, an interactive 10-day stacked snowfall + freezing-level Canvas chart, and a 2-hour offline cache.
