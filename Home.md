# Welcome to the PisteLab Wiki

[![Latest Release](https://img.shields.io/github/v/release/SomPanSveta/PisteLab?style=for-the-badge&label=Latest%20Release&color=00E5FF)](https://github.com/SomPanSveta/PisteLab/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/SomPanSveta/PisteLab/total?style=for-the-badge&label=Total%20Downloads&color=00C853)](https://github.com/SomPanSveta/PisteLab/releases)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/sompansveta)

**PisteLab** is a native Android & Wear OS winter sports telemetry application built with Kotlin, Jetpack Compose, Material 3, Room, Hilt, and MapLibre Native. Designed for direct-sunlight readability on snow (**Snow Light** and pure `#000000` **OLED Dark** themes) and glove-friendly control in freezing temperatures, PisteLab runs **100% free, ad-free, account-free, and API-key-free out of the box** across **9 European countries (156 resorts · 155 live feeds · 300+ webcams)** and **12 languages**.

- **Current Version:** `v0.30.0` (`versionCode = 59`)
- **Official Website & Install Guide:** [sompansveta.github.io/PisteLab](https://sompansveta.github.io/PisteLab/) · [Privacy Policy](https://sompansveta.github.io/PisteLab/privacy.html)
- **Download Phone & Wear OS APKs / Play AABs:** [GitHub Releases](https://github.com/SomPanSveta/PisteLab/releases/latest)

---

## Wiki Contents

| Page | What You Will Find |
| :--- | :--- |
| **[Installation & Updates](Installation-and-Updates)** | GitHub & Google Play flavors, 2-step Android APK install, built-in 1-tap SHA-256 updater, Obtainium, IzzyOnDroid, and Wear OS watch installation |
| **[Features & 6 Winter Disciplines](Features-and-Winter-Disciplines)** | 4 bottom tabs (**Track · History · Snow · Settings**), 1-tap Pre-Start, Alpine/Snowboard/Telemark/Ski Tour/Cross-Country/Snowshoe profiles, Live Piste HUD, IMU turns, Ghost Compare, E2EE Groups (+24h extension), Replay/MP4, Health Connect, GPS Diagnostics |
| **[Slovakia Live & Pro Pack (15/15 Live, SHMÚ Warnings, Radar & Chopok Guard)](Slovakia-Live-Pack)** | **15/15 (100%)** built-in Slovak live lift/slope/snow feeds, 20 SHMÚ 1-min weather stations + official 1st–3rd degree SHMÚ district warnings, animated `RainViewer` precipitation radar, map lift queue wait badges, Chopok North ↔ South Link Guard, HZS `laviny.sk` avalanche bulletins (`SK-01`..`SK-08`) & 36 verified live webcams |
| **[Czechia Live Pack (Data Hub, TMR, ČHMÚ & HS ČR)](Czechia-Live-Pack)** | 11 built-in Czech live feeds (SkiResort Černá hora – Pec Data Hub v2 with OSM Way ID matching, Špindlerův Mlýn, Ještěd, Klínovec, Dolní Morava, Lipno, Tanvaldský Špičák, Bílá), 24 ČHMÚ mountain stations, HS ČR / EAWS avalanche bulletins, 12 CZ presets & live webcams |
| **[Austria Live Pack (Intermaps, TMR, GeoSphere, LWD & EAWS)](Austria-Live-Pack)** | 24 built-in Austrian resorts (24/24 live: 21 Intermaps + 3 TMR AT), 31 GeoSphere Austria TAWES + 266 LWD Tirol snow stations, 7-state Austrian EAWS/ALBINA avalanche bulletins (141 micro-regions) & 35+ verified live webcams |
| **[Germany Live Pack (Intermaps, HTML, LWD Bayern, DWD & EAWS)](Germany-Live-Pack)** | 18 built-in German resorts (18/18 live: 13 Intermaps + 5 SSR HTML), 33 official stations (20 LWD Bayern + 13 DWD Open Data), Lawinenwarndienst Bayern EAWS bulletins (`DE-BY-11`..`DE-BY-60`) & 40 verified webcams |
| **[Switzerland Live Pack (Intermaps, Native, SLF IMIS, MeteoSwiss & SLF EAWS)](Switzerland-Live-Pack)** | 20 built-in Swiss resorts (20/20 live: 16 Intermaps + 4 Tier-1 native feeds), 207 SLF IMIS + 160 MeteoSwiss stations, WSL SLF Davos EAWS bulletins (133 `CH-*` micro-regions) & 40 verified webcams |
| **[Italy Live Pack (Intermaps, ODH CC0, Native, 1,000+ Stations & Euregio/AINEVA EAWS)](Italy-Live-Pack)** | 25 built-in Italian resorts (25/25 live: 6 Intermaps + 11 ODH South Tyrol CC0 + 8 Tier-1 native feeds), 1,000+ official stations, Euregio + AINEVA + Livigno EAWS bulletins (119 micro-regions) & 50 verified webcams |
| **[Poland Live Pack (TMR, Tatry Super Ski, PKL, IMGW-PIB & TOPR/GOPR)](Poland-Live-Pack)** | 20 built-in Polish resorts (20/20 live), 37 IMGW-PIB mountain & snow stations, TOPR (`PL-12`) & GOPR (`PL-01..03`) EAWS avalanche bulletins & 36 verified webcams |
| **[Slovenia Live Pack (16 Live Resorts, ARSO Stations & EAWS Bulletins)](Slovenia-Live-Pack)** | 16 built-in Slovenian resorts (16/16 live), 24 ARSO 10-min mountain & snow stations, ARSO / EAWS Slovenia avalanche bulletins (8 `SI-*` micro-regions, SL/EN) & 46 verified webcams |
| **[Croatia Live Pack (6 Live Resorts, DHMZ Stations & 16 Webcams)](Croatia-Live-Pack)** | 6 active Croatian resorts (6/6 live: Platak, Sljeme, Čelimbaša, Mukinje, Vučići, Petehovac), 15 DHMZ hourly weather + daily snow stations & 16 verified webcams |
| **[Maps, Offline Packs & Live Status](Maps-Offline-and-Live-Status)** | Unified **Map Layers** bottom sheet, instant 156-resort search across 9 countries (`SK`, `CZ`, `AT`, `DE`, `CH`, `IT`, `PL`, `SI`, `HR`), API-key-free OpenFreeMap 2D/3D ski maps, AWS Terrarium relief, animated `RainViewer` radar, live lift queue wait badges, 1-tap offline packs, Resort Explorer %, and 155 built-in live feeds |
| **[Cloud Backup, Import & Export](Cloud-Backup-Import-Export)** | Automatic Cloud Backup (Google Drive SAF file, synced folder rotation, HTTPS WebDAV), lossless `.zip` backup, GPX 1.1 & binary `.fit` batch import/export, Strava Web & OAuth upload, CSV export |
| **[Wear OS App (Companion & Standalone)](Wear-OS-App)** | Companion OLED HUD, wrist HR streaming, Chopok North ↔ South Link Guard haptic alerts, ProtoLayout Tile, and full **Standalone Watch GPS Recording** with automatic GZIP Data Layer phone sync |
| **[Architecture & Telemetry Engine](Architecture-and-Telemetry-Engine)** | Clean Architecture + MVI, pure-Kotlin SI-unit `domain/`, Room DB `version = 1`, Physics Engine v2 (EGM96 + barometer + Terrarium DEM + 5-state segmentation), 570 unit/integration tests |
| **[Localization, Units & SOS](Localization-and-Units)** | **12-language** Per-App Language support (incl. Slovenian `sl` & Croatian `hr`), SI core vs. Metric/Imperial UI, EU/US/JP piste difficulty colors, dynamic TTS, and global offline Mountain Rescue SOS |
| **[FAQ & Troubleshooting](FAQ-and-Troubleshooting)** | OEM battery optimization (Xiaomi, Samsung, Huawei, OnePlus, vivo), Wear OS / Xiaomi Watch compatibility, GPS accuracy tips, and privacy guarantees |

---

## Visual Overview

| Live Tracking & 2D/3D Ski Map | Session Overview & Day Efficiency | Snow Forecast & Morning Brief |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/SomPanSveta/PisteLab/main/docs/screenshots/01-live-tracking-map.jpg" alt="Live Tracking and Ski Map" width="230" /> | <img src="https://raw.githubusercontent.com/SomPanSveta/PisteLab/main/docs/screenshots/02-session-overview-efficiency.jpg" alt="Session Overview and Efficiency" width="230" /> | <img src="https://raw.githubusercontent.com/SomPanSveta/PisteLab/main/docs/screenshots/06-snow-forecast-morning-brief.jpg" alt="Snow Forecast and Morning Brief" width="230" /> |

| Top Pistes & Lifts | Run Detail & IMU Turn Technique | Ghost Run Comparison |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/SomPanSveta/PisteLab/main/docs/screenshots/03-top-pistes-and-lifts.jpg" alt="Top Pistes and Lifts" width="230" /> | <img src="https://raw.githubusercontent.com/SomPanSveta/PisteLab/main/docs/screenshots/04-run-detail-turn-technique.jpg" alt="Run Detail and Turn Technique" width="230" /> | <img src="https://raw.githubusercontent.com/SomPanSveta/PisteLab/main/docs/screenshots/05-ghost-run-comparison.png" alt="Ghost Run Comparison" width="230" /> |
