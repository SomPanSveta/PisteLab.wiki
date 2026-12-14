# Italy Live Pack (`v0.20.0`)

Introduced in **`v0.20.0`**, the **Italy Live Pack** expands PisteLab into a unified **`SK + CZ + AT + DE + CH + IT` Regional Live Pack** delivering **25 built-in Italian ski resorts — ALL 25 with live lift, slope & snow operational feeds**, **1,000+ official Italian alpine weather & snow stations** across 5 official regional networks (**Open Data Hub South Tyrol**, **MeteoTrentino**, **Centro Funzionale Valle d'Aosta**, **ARPA Lombardia**, and **ARPA Piemonte**), official **Italian EAWS CAAMLv6** daily avalanche bulletins covering **119 Alpine micro-regions** (**Euregio Tirol–South Tyrol–Trentino**, **AINEVA**, and **Livigno**), and **50 binary-verified live HTTPS JPEG webcams** (2 per resort) — **100% free and zero API keys required**.

> Looking for Slovak, Czech, Austrian, German, or Swiss resorts? See **[Slovakia Live Pack (TMR, SHMÚ & HZS)](Slovakia-Live-Pack)**, **[Czechia Live Pack (Data Hub, TMR, ČHMÚ & HS ČR)](Czechia-Live-Pack)**, **[Austria Live Pack (Intermaps, TMR, GeoSphere, LWD & EAWS)](Austria-Live-Pack)**, **[Germany Live Pack (Intermaps, HTML, LWD Bayern, DWD & EAWS)](Germany-Live-Pack)**, and **[Switzerland Live Pack (Intermaps, Native, SLF IMIS, MeteoSwiss & SLF EAWS)](Switzerland-Live-Pack)**.

---

## 1. 25 Built-In Italian Resorts — All 25 with Live Lift, Slope & Snow Feeds

PisteLab includes **25 built-in zero-config Italian resort presets** unified with Slovakia (15), Czechia (12), Austria (24), Germany (18), and Switzerland (20) under `RegionalResortCatalog` (**114 regional presets**, **112 built-in live feeds**) with locale-prioritized **`All / SK / CZ / AT / DE / CH / IT`** filter chips in **Snow Forecast**, **Resort Explorer**, and the **Live Status Bottom Sheet** (auto-seeded to the active resort's country).

All feeds use a 10-minute memory + atomic disk cache with offline stale-cache fallback and multilingual lift/piste keyword matching (`LiveStatusFeatureMatcher`):

### A. Unified Intermaps Live JSON Feeds (6 Resorts)
- **Endpoints:** `https://winter.intermaps.com/<slug>/data?lang=en` (`IntermapsResortStatusParser`)
- **Coverage:** **Kronplatz – Plan de Corones**, **3 Zinnen Dolomites**, **Sulden am Ortler – Solda**, **Meran 2000**, **Ratschings–Jaufen**, and **Tarvisio – Monte Lussari**.

### B. Open Data Hub South Tyrol CC0 JSON Feeds (11 Resorts)
- **Parser:** `ItalianNativeResortStatusParser` consuming **Open Data Hub South Tyrol** CC0 open JSON feeds.
- **Coverage:** **Val Gardena – Alpe di Siusi**, **Alta Badia**, **Cortina d'Ampezzo**, **Arabba – Marmolada**, **Val di Fassa – Carezza**, **Val di Fiemme – Obereggen**, **Ski Civetta**, **San Martino di Castrozza – Rolle**, **Rio Pusteria – Gitschberg Jochtal / Plose**, **Schnalstal Glacier – Val Senales**, and **Skiworld Ahrntal**.

### C. Tier-1 Native Feeds (8 Resorts via `ItalianNativeResortStatusParser`)
- **Coverage:** **Madonna di Campiglio – Pinzolo – Folgarida**, **Ponte di Legno – Tonale – Presena**, **Paganella Ski**, **Livigno**, **Bormio Ski**, **Breuil-Cervinia – Valtournenche**, **La Thuile – Espace San Bernardo**, and **Pila**.

### Complete 25-Resort Italian Catalog

| # | Italian Resort Preset | Live Feed Provider |
| :---: | :--- | :--- |
| 1 | **Kronplatz – Plan de Corones** | Intermaps Live JSON |
| 2 | **3 Zinnen Dolomites** | Intermaps Live JSON |
| 3 | **Sulden am Ortler – Solda** | Intermaps Live JSON |
| 4 | **Meran 2000** | Intermaps Live JSON |
| 5 | **Ratschings–Jaufen** | Intermaps Live JSON |
| 6 | **Tarvisio – Monte Lussari** | Intermaps Live JSON |
| 7 | **Val Gardena – Alpe di Siusi** | Open Data Hub South Tyrol CC0 JSON |
| 8 | **Alta Badia** | Open Data Hub South Tyrol CC0 JSON |
| 9 | **Cortina d'Ampezzo** | Open Data Hub South Tyrol CC0 JSON |
| 10 | **Arabba – Marmolada** | Open Data Hub South Tyrol CC0 JSON |
| 11 | **Val di Fassa – Carezza** | Open Data Hub South Tyrol CC0 JSON |
| 12 | **Val di Fiemme – Obereggen** | Open Data Hub South Tyrol CC0 JSON |
| 13 | **Ski Civetta** | Open Data Hub South Tyrol CC0 JSON |
| 14 | **San Martino di Castrozza – Rolle** | Open Data Hub South Tyrol CC0 JSON |
| 15 | **Rio Pusteria – Gitschberg Jochtal / Plose** | Open Data Hub South Tyrol CC0 JSON |
| 16 | **Schnalstal Glacier – Val Senales** | Open Data Hub South Tyrol CC0 JSON |
| 17 | **Skiworld Ahrntal** | Open Data Hub South Tyrol CC0 JSON |
| 18 | **Madonna di Campiglio – Pinzolo – Folgarida** | Tier-1 Native (`ItalianNativeResortStatusParser`) |
| 19 | **Ponte di Legno – Tonale – Presena** | Tier-1 Native (`ItalianNativeResortStatusParser`) |
| 20 | **Paganella Ski** | Tier-1 Native (`ItalianNativeResortStatusParser`) |
| 21 | **Livigno** | Tier-1 Native (`ItalianNativeResortStatusParser`) |
| 22 | **Bormio Ski** | Tier-1 Native (`ItalianNativeResortStatusParser`) |
| 23 | **Breuil-Cervinia – Valtournenche** | Tier-1 Native (`ItalianNativeResortStatusParser`) |
| 24 | **La Thuile – Espace San Bernardo** | Tier-1 Native (`ItalianNativeResortStatusParser`) |
| 25 | **Pila** | Tier-1 Native (`ItalianNativeResortStatusParser`) |

---

## 2. Official Italian Alpine Weather & Snow Stations (1,000+ Live Stations)

Powered by region-targeted queries in **`ItalyWeatherRepository`** and pure-Kotlin SI-unit parsers (`OdhSouthTyrolStationParser`, `VdaCentroFunzionaleStationParser`, `ArpaLombardiaStationParser`, `ArpaPiemonteStationParser`), backed by a 15-minute telemetry cache (`cacheDir/italy_live_cache/`), 24-hour station registry cache, and offline stale-cache fallback:

1. **Open Data Hub South Tyrol:** **274 live stations** (ODH Mobility v2 `MeteoStation/*/latest`) + **81 ski snow points** (ODH Tourism `Weather/Measuringpoint`).
2. **MeteoTrentino:** Official Trentino weather stations and **55 Trentino snow fields** (`listaStazioniJson`, `listaCampiNeveJson`, `tuttiUltimiRilieviNeve` XML).
3. **Centro Funzionale Valle d'Aosta:** **92 official alpine stations** up to **3,100 m** (`stazioni_anagrafica.csv` + `stazioni_dati.csv`).
4. **ARPA Lombardia:** **317 active stations / 50 snow sensors** via Lombardy Open Data (`nf78-nj6b` sensor registry + filtered `647i-nhxk` live values).
5. **ARPA Piemonte:** **374 stations / 79 snow sensors** via ARPA Piemonte Realtime (`pie_anag` registry + targeted nearest-station `data_pie` telemetry).

All observations are normalized to strict SI units (`°C`, `m/s` with `>= 18 m/s` wind-hold risk highlight, `m` snow depth, `hPa`, `%`, `degrees`) before UI formatting.

---

## 3. Official Italian EAWS CAAMLv6 Avalanche Bulletins (119 Micro-Regions)

Powered by the shared pure-Kotlin **`EawsCaamlv6AvalancheParser`**, **`ItalianAvalancheCatalog`**, **`ItalianAvalancheScope`**, and **`ItalyAvalancheRepository`** (1-hour offline cache in `cacheDir/italy_live_cache/`):

- **Euregio Tirol–South Tyrol–Trentino (50 micro-regions):**
  - South Tyrol (**`IT-32-BZ`**, 29 micro-regions) & Trentino (**`IT-32-TN`**, 21 micro-regions) via `static.avalanche.report/bulletins/latest/{SCOPE}_{lang}_CAAMLv6.json` (`en`, `de`, `it`, `fr`).
- **AINEVA (68 micro-regions):**
  - Piedmont (**`IT-21`**), Valle d'Aosta (**`IT-23`**), Lombardy (**`IT-25`**), Veneto (**`IT-34`**), Friuli-Venezia Giulia (**`IT-36`**), and Marche (**`IT-57`**) via `bollettini.aineva.it/albina_files/latest/{SCOPE}_{lang}_CAAMLv6.json`.
- **Livigno (`IT-25-SO-LI`, 1 micro-region):**
  - Dedicated Livigno EAWS CAAMLv6 bulletin (`static.avalanche.report/eaws_bulletins/{date}/{date}-IT-25-SO-LI.json`) with automatic fallback to AINEVA Lombardy (`IT-25`).
- Displays official 1–5 EAWS danger shields, avalanche problems, critical elevation bands, custom 8-sector **`AvalancheAspectRose`**, expandable commentary, off-season expiration handling, and official provider attribution.

---

## 4. 50 Binary-Verified Live HTTPS JPEG Italian Webcams

Fast 5-minute cached JPEG previews + 1-tap Chrome Custom Tabs launch with **2 binary-verified cameras per resort across all 25 Italian resorts** (`ItalianStationsAndWebcams`, `WebcamPreviewRepository`):
- **Providers:** **Panomax**, **Feratel**, **`foto-webcam.eu`** (16:9 uncropped `ContentScale.Fit` with clickable attribution), and official resort cameras.
- **Total Regional Webcam Coverage:** **200+ verified live webcams** across Slovakia (36), Czechia, Austria, Germany (40), Switzerland (40), and Italy (50).
