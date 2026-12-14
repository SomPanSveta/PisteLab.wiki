# Slovakia Live & Pro Pack (`v0.15.0` → `v0.21.0`)

Introduced in **`v0.15.0`**, expanded in **`v0.17.0`**, and upgraded to **100% live Slovakia coverage** in **`v0.21.0`** (`Slovakia Pro Pack`), unified alongside the **[Czechia Live Pack](Czechia-Live-Pack)**, **[Austria Live Pack](Austria-Live-Pack)**, **[Germany Live Pack](Germany-Live-Pack)**, **[Switzerland Live Pack](Switzerland-Live-Pack)**, and **[Italy Live Pack](Italy-Live-Pack)** under `All / SK / CZ / AT / DE / CH / IT` regional filter chips (**114 presets / 113 live feeds / 200+ verified webcams**), the **Slovakia Live & Pro Pack** delivers **15/15 (100%) live Slovak ski resort feeds**, **20 verified SHMÚ 1-minute weather stations**, **official 1st–3rd degree SHMÚ district weather warnings**, an **animated live precipitation radar overlay (`RainViewer`)**, **color-coded lift queue wait badges on the map**, the **Chopok North ↔ South Link Guard & Last-Lift Alert (Phone & Wear OS)**, official daily **HZS** avalanche bulletins (`SK-01`..`SK-08`), and **36 verified live HTTPS JPEG webcams** — **100% free and zero API keys required**.

---

## 1. 15/15 (100%) Built-In Live Slovak Lift, Slope & Snow Feeds

PisteLab includes **15/15 built-in zero-config Slovak live resort feeds** backed by a 10-minute memory + atomic disk cache with offline stale-cache fallback and non-poisoning retry behavior:

### A. TMR Live Feeds (4 Resorts)
- **Jasná – Nízke Tatry** (`laravel.jasna.sk/api/jasna/lanovky` & `snehove-zjazdovky`)
- **Tatranská Lomnica** (`laravel.vt.sk/api/vt/lanovky` & `snehove-zjazdovky`, section-filtered)
- **Štrbské Pleso** (`laravel.vt.sk/api/vt/lanovky` & `snehove-zjazdovky`, section-filtered)
- **Starý Smokovec – Hrebienok** (`laravel.vt.sk/api/vt/lanovky` & `snehove-zjazdovky`, section-filtered)

### B. Slovak Resort HTML & JSON Feeds (10 Resorts via `SlovakHtmlResortStatusParser`)
Pure-Kotlin parser (`BuiltInLiveFeedTarget.SlovakHtmlResort`) with parallel optional `snowUrl`/`liftsUrl` fetching and dual-endpoint partial-failure resilience:
- **Donovaly** (`parksnow.sk/files/getSlopes.php` & `getCables.php` live JSON)
- **Roháče – Spálená** (`rohacespalena.sk` slopes/lifts + snow depth)
- **Bachledka** (`bachledka.sk/zjazdovky-a-trate`)
- **Kubínska hoľa** (`kubinska.sk/stredisko/trate-a-zjazdovky/` & `/lanovky/`)
- **Snowparadise Veľká Rača** (`snowparadise.sk/zima/lyzovanie/lanovky-a-zjazdovky/`)
- **Malinô Brdo – Ružomberok** (`skipark.sk/stredisko/skipark/zjazdovky/` + `/` snow depth)
- **Winter Park Martinky** (`martinky.com`)
- **Orava Snow** (`oravasnow.sk/lanovky-a-zjazdovky/`)
- **Snowland Valčianska dolina** (`snowland.sk/zoznam-vlekov-a-zjazdoviek/`)
- **Ski Telgárt** (`telgartresort.sk/zjazdovky-a-vleky`)

### C. Vrátna Malá Fatra 3-Sector Live Feed (`holidayinfo.sk`, added in `v0.21.0`)
- **Vrátna Free Time Zone (Malá Fatra):** Live 3-sector lift, slope & snow depth feed spanning **Paseky**, **Chleb**, and **Poludňový Grúň** via `holidayinfo.sk`, bringing Slovakia to **15/15 (100%) live resorts**.

**What is displayed:**
- **Per Lift:** Live operational status (*Open* / *Closed* / *Wind Hold*), reported **queue wait time** (TMR) when published, lift type, elevation, length, and hourly capacity.
- **Live Queue Wait Badges on Map & Fastest Lift Tip (`v0.21.0`):** Color-coded wait-time pills (`0–5m` green, `6–15m` amber, `15m+` red) rendered directly at lift bottom stations on the ski map (Jasná, Tatranská Lomnica, Štrbské Pleso, Starý Smokovec, etc.), paired with a live **"Fastest nearby lift"** recommendation.
- **Per Slope:** Live *Open* / *Closed* status, **snow depth** (`cm` or `in`, converted from SI meters), **snow condition grade** (*Very good*, *Good*, *Limited*, *Unsuitable*), difficulty, length, and elevations.
- **Where it appears:** MapLibre **live status overlay** (with anti-leakage coordinate guards), **Tap-to-Inspect** (`InspectedLiveStatusCard`), and **Live Status Sheet** (`ResortLiveStatusSheet`).

---

## 2. 20 Live SHMÚ High-Mountain & Valley Weather Stations (Open Data)

Unlike forecast models, PisteLab fetches **real measured 1-minute observations** from official **SHMÚ Open Data** (`https://opendata.shmu.sk/meteorology/climate/now/data/` — all 20 stations read from a single 1-minute JSON feed with zero extra HTTP requests):

| # | SHMÚ Station (`ind_kli`) | Elevation | Primary Resort / Range Coverage |
| :---: | :--- | :---: | :--- |
| 1 | **Lomnický štít** (`11930`) | 2,635 m | High Tatras East (`SK-01`) |
| 2 | **Chopok** (`11916`) | 2,005 m | Jasná / Low Tatras (`SK-04`/`SK-05`) |
| 3 | **Skalnaté pleso** (`11931`) | 1,778 m | Tatranská Lomnica (`SK-01`) |
| 4 | **Štrbské Pleso** (`11933`) | 1,322 m | Štrbské Pleso (`SK-02`) |
| 5 | **Kojšovská hoľa** (`11958`) | 1,245 m | Volovské vrchy / East Slovakia |
| 6 | **Tatranská Javorina** (`11936`) | 1,017 m | Belianske Tatras / Bachledka (`SK-01`) |
| 7 | **Podbanské** (`11876`) | 972 m | High / Western Tatras (`SK-02`/`SK-03`) |
| 8 | **Donovaly** (`11894`) | 965 m | Donovaly / Veľká Fatra (`SK-06`) |
| 9 | **Telgárt** (`11938`) | 901 m | Ski Telgárt / Kráľova hoľa (`SK-04`) |
| 10 | **Tatranská Lomnica** (`11935`) | 835 m | High Tatras East valley (`SK-01`) |
| 11 | **Oravice** (`11919`) | 802 m | Roháče – Spálená / Západné Tatry (`SK-03`) |
| 12 | **Oravská Lesná** (`11868`) | 780 m | Orava Snow / Orava (`SK-07`) |
| 13 | **Poprad – Tatry** (`11934`) | 694 m | Poprad Basin (`SK-01`) |
| 14 | **Liesek** (`11918`) | 692 m | Orava / Západné Tatry (`SK-03`) |
| 15 | **Liptovská Osada** (`11908`) | 618 m | Donovaly / Malinô Brdo (`SK-06`) |
| 16 | **Oravský Podzámok** (`11892`) | 530 m | Kubínska hoľa (`SK-07`) |
| 17 | **Ružomberok – Štiavnička** (`11872`) | 507 m | Malinô Brdo – Ružomberok (`SK-06`) |
| 18 | **Žabokreky pri Martine** (`11893`) | 427 m | Martinky / Valčianska dolina (`SK-08`) |
| 19 | **Čadca** (`11866`) | 420 m | Snowparadise Veľká Rača / Kysuce (`SK-07`) |
| 20 | **Žilina** (`11865`) | 358 m | Vrátna / Malá Fatra (`SK-07`) |

Includes live temperature, wind speed & gusts (wind-hold risk highlight `>= 18 m/s`), compass direction, pressure (`hPa`), humidity, snow depth, visibility, automatic midnight CET folder rollover fallback, and a 5-minute memory/disk cache with offline stale display.

### Official SHMÚ District Weather Warnings & Animated Precipitation Radar (`v0.21.0`)
- **SHMÚ District Weather Warnings (1st–3rd Degree):** Official SHMÚ meteorological warnings (mountain wind, snow/ice, snow drifts, low temperatures) mapped to all **15 Slovak ski resorts** with clear severity badges and validity windows.
- **Animated Live Precipitation Radar (`RainViewer`):** Toggleable live precipitation radar overlay directly on the ski map with **Play/Pause** animation and an interactive **timeline scrubber** to track approaching snow showers and fronts in real time.

---

## 2B. Chopok North ↔ South Link Guard & Last-Lift Alert (`v0.21.0`)

Designed specifically for **Jasná – Nízke Tatry** where getting stranded on the opposite side of Chopok means a ~90-minute road detour:
- **Automatic Start-Side Detection:** Detects whether your ski session started on **Chopok North** or **Chopok South**.
- **Proactive Multi-Trigger Alerts:** Monitors your live position and alerts you if you are on the **opposite side** when:
  1. The return crossing link (**`A1`** / **`A2`**) goes on **wind hold** or **closes**,
  2. Measured **Chopok ridge wind** exceeds the safety threshold, or
  3. The **last return lift (`15:30`)** is within **45 minutes**.
- **Phone & Wear OS Haptics:** Fires a high-contrast alert banner with **tactile haptic vibration** on both your Android phone and connected **Wear OS** watch so you feel it through ski gloves.

---

## 3. Official Daily HZS Avalanche Bulletin (`laviny.sk`)

PisteLab parses the official daily **HZS / Stredisko lavínovej prevencie** EAWS CAAML v5 XML feed (`https://static.laviny.sk/bulletins/latest/sk.xml` for `sk`/`cs` and `en.xml` for other locales, honoring Per-App Language):
- Covers all **8 official Slovak EAWS regions (`SK-01`..`SK-08`)**: High Tatras East/West, Western Tatras, Low Tatras East/West, Veľká Fatra, and Krivánska & Lúčanská Malá Fatra.
- Displays **EAWS danger level shields (`1–5`)** split by elevation band, **avalanche problem chips** (wind slab, new snow, persistent weak layers, wet snow, gliding snow), a custom Canvas **8-sector Aspect Compass Rose**, danger trend, expandable official HZS commentary, and a direct `laviny.sk` link (1-hour offline disk cache).

---

## 4. 15 Built-In Slovak Resort Presets & 36 Verified Live Webcams

### Complete 15-Resort Slovak Catalog

Unified with 12 Czech, 24 Austrian, 18 German, 20 Swiss, and 25 Italian presets under `RegionalResortCatalog` (**114 presets**, **113 live feeds**) with **`All / SK / CZ / AT / DE / CH / IT`** filter chips in **Snow Forecast**, **Resort Explorer**, and **Live Status**:

| # | Resort Preset | Mountain Range | Base – Summit | Built-In Live Feed | Primary SHMÚ IDs | HZS Region |
| :---: | :--- | :--- | :---: | :--- | :---: | :---: |
| 1 | **Jasná – Nízke Tatry** | Nízke Tatry | 943 – 2,004 m | TMR Live (`jasna.sk`) | `11916, 11938` | `SK-05` |
| 2 | **Tatranská Lomnica** | Vysoké Tatry | 888 – 2,190 m | TMR Live (`vt.sk`) | `11931, 11930, 11934` | `SK-01` |
| 3 | **Štrbské Pleso** | Vysoké Tatry | 1,378 – 1,825 m | TMR Live (`vt.sk`) | `11933, 11931, 11930` | `SK-02` |
| 4 | **Starý Smokovec – Hrebienok** | Vysoké Tatry | 1,010 – 1,285 m | TMR Live (`vt.sk`) | `11931, 11933, 11934` | `SK-01` |
| 5 | **Donovaly** | Veľká Fatra / Nízke Tatry | 914 – 1,361 m | `parksnow.sk` Live JSON | `11894, 11908` | `SK-06` |
| 6 | **Roháče – Spálená** | Západné Tatry | 1,030 – 1,490 m | HTML (`rohacespalena.sk`) | `11919, 11918` | `SK-03` |
| 7 | **Bachledka** | Spišská Magura / Belianske Tatry | 820 – 1,160 m | HTML (`bachledka.sk`) | `11936, 11935` | `SK-01` |
| 8 | **Kubínska hoľa** | Oravská Magura | 720 – 1,396 m | HTML (`kubinska.sk`) | `11892, 11868` | `SK-07` |
| 9 | **Vrátna** | Malá Fatra | 600 – 1,520 m | `holidayinfo.sk` 3-Sector Live (Paseky, Chleb, Poludňový Grúň) | `11865, 11868` | `SK-07` |
| 10 | **Snowparadise Veľká Rača** | Kysucké Beskydy | 630 – 1,048 m | HTML (`snowparadise.sk`) | `11866, 11868` | `SK-07` |
| 11 | **Malinô Brdo – Ružomberok** | Veľká Fatra | 535 – 1,209 m | HTML (`skipark.sk`) | `11872, 11908` | `SK-06` |
| 12 | **Winter Park Martinky** | Lúčanská Malá Fatra | 1,150 – 1,456 m | HTML (`martinky.com`) | `11893, 11865` | `SK-08` |
| 13 | **Orava Snow** | Oravská Magura | 780 – 955 m | HTML (`oravasnow.sk`) | `11868, 11892` | `SK-07` |
| 14 | **Snowland Valčianska dolina** | Lúčanská Malá Fatra | 510 – 830 m | HTML (`snowland.sk`) | `11893, 11872` | `SK-08` |
| 15 | **Ski Telgárt** | Nízke Tatry / Muránska planina | 940 – 1,300 m | HTML (`telgartresort.sk`) | `11938, 11916` | `SK-04` |

### 36 Verified Live Slovak Webcams (5-Min JPEG Cache + Chrome Custom Tabs)

- **Jasná (5):** Chopok (2,024 m), Priehyba (1,342 m), Biela Púť (1,117 m), Kosodrevina (1,488 m), Luková (1,670 m)
- **Tatranská Lomnica (5):** Lomnické sedlo (2,190 m), Skalnaté pleso (1,751 m), Lomnický štít (2,634 m), Štart (1,173 m), Tatranská Lomnica (904 m)
- **Štrbské Pleso (2):** Solisko (1,814 m), Štrbské Pleso (1,386 m)
- **Starý Smokovec (2):** Hrebienok (1,285 m), Starý Smokovec (1,010 m)
- **Donovaly (4):** Záhradište – Buly Expres (960 m, IPCamLive), Záhradište – Vrcholovka (1,060 m, IPCamLive), Nová Hoľa – Panoráma (1,361 m, Feratel), Záhradište – Panoráma (914 m, Feratel)
- **Bachledka (4):** Bachledova dolina (820 m), Malá Franková – Furmanec (850 m), Jezersko (800 m), Spišská Magura – Chodník (1,160 m)
- **Malinô Brdo – Ružomberok (6):** Sedačka (1,209 m), Vlek panoráma (1,128 m), Vleky (926 m), Malinô Brdo (926 m), Hotel Malina (926 m), Hrabovo kabínka dojazd (560 m)
- **Winter Park Martinky (5):** Sedačková lanovka – hore (1,440 m), Svah zjazdovka 2 a 3 (1,340 m), Sedačková lanovka – dole (1,150 m), Après-ski bar zjazdovka 3 (1,245 m), Chata Dvojka zjazdovka 2 (1,310 m)
- **Ski Telgárt (3):** Tresník I. / Kráľova hoľa (1,280 m), Tresník I. – pohľad nahor (1,010 m), Stodolisko (940 m)

*(Resorts relying exclusively on JS video SDKs or HLS streams without direct verified HTTPS JPEG snapshots — Roháče, Kubínska hoľa, Veľká Rača, Orava Snow, Valčianska, Vrátna — intentionally omit broken camera thumbnails rather than showing dead previews.)*

---

## 5. 10-Day Mountain Snow Forecast (Worldwide via Open-Meteo)

Alongside Slovak live data, **Snow Forecast** (`pistelab://forecast`) provides a free 10-day alpine forecast for any resort worldwide via Open-Meteo:
- Splits hourly snowfall into **Overnight fresh snow (`16:00–08:00` after lifts close)** vs. **Daytime snowfall (`08:00–16:00`)** with 24h / 72h / 10-day totals and **Powder Alert** badges.
- Shows **summit freezing level (`0 °C`)** vs. summit elevation, **ridge wind speed & gusts** with wind-hold risk tiers, an interactive 10-day stacked snowfall + freezing-level Canvas chart, and a 2-hour offline cache.
