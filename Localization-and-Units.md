# Localization, Units & Global Offline SOS

PisteLab is engineered from day one for international ski travel with **12 full languages**, **SI-in-core / localized-in-UI units**, **regional piste colors**, **dynamic TTS**, and **offline-first Mountain Rescue SOS**.

---

## 1. 12-Language Per-App Localization

Switch languages directly under **Settings → Language** independently of your phone's system language (Android 8–16 via `AppCompatDelegate.setApplicationLocales`):

| # | Language | Code | Android Directory |
| :---: | :--- | :---: | :--- |
| 1 | **English (Default)** | `en` | `res/values/` |
| 2 | **Slovenčina** | `sk` | `res/values-sk/` |
| 3 | **Čeština** | `cs` | `res/values-cs/` |
| 4 | **Polski** | `pl` | `res/values-pl/` |
| 5 | **Slovenščina** | `sl` | `res/values-sl/` |
| 6 | **Hrvatski** | `hr` | `res/values-hr/` |
| 7 | **Deutsch** | `de` | `res/values-de/` |
| 8 | **Français** | `fr` | `res/values-fr/` |
| 9 | **Italiano** | `it` | `res/values-it/` |
| 10 | **Español** | `es` | `res/values-es/` |
| 11 | **日本語 (Japanese)** | `ja` | `res/values-ja/` |
| 12 | **简体中文 (Chinese)** | `zh-CN` | `res/values-zh-rCN/` |

Every build runs `LocalizationIntegrityTest` to guarantee 100% key parity, matching positional placeholders (`%1$d`, `%2$s`), valid CLDR `<plurals>` categories (including Slovenian dual `two` and Slavic `few`), and proper apostrophe escaping across all 12 locales.

---

## 2. Measurement Units (`UnitFormatter`)
- **System Default**, **Metric** (`km`, `m`, `km/h`, `°C`, `cm`), or **Imperial** (`mi`, `ft`, `mph`, `°F`, `in`), plus independent **Slope Unit** (`°` vs. `%`) and **Display Font Scale** (`S` / `M` / `L`).
- All numbers use locale-aware formatting (`12,4` in SK/DE/FR vs. `12.4` in EN/JA) with tabular numerals (`tnum`) to eliminate jitter during live speed updates.

---

## 3. Regional Piste Difficulty Mapping (`PisteDifficultyMapper`)
Database and domain layers store raw OSM tags (`novice`, `easy`, `intermediate`, `advanced`, `expert`, `freeride`). The UI and MapLibre styles adapt colors and colorblind-friendly shapes automatically by GPS (`AUTO_BY_GPS`) or manual override:
- **Europe:** Green / Blue / Red / Black Diamond (white OLED outline) / Orange Freeride
- **North America:** Green Circle / Blue Square / Black Diamond / Double Black Diamond
- **Japan:** Green / Red / Black / Double Black

---

## 4. Global Offline Mountain Rescue SOS (`EmergencyResolver`)

Accessible in 1 tap from the Track dock, Home Screen Widget, or `pistelab://sos` — works **100% offline** using built-in geographic bounds:

| Country | Primary Rescue Number | Rescue Service | Secondary |
| :--- | :---: | :--- | :---: |
| **Slovakia (`SK`)** | **`18300`** | Horská záchranná služba | `112` |
| **Czechia (`CZ`)** | **`1210`** | Horská služba ČR | `112` |
| **Austria (`AT`)** | **`140`** | Bergrettung | `112` |
| **Italy (`IT`)** | **`118`** | Soccorso Alpino | `112` |
| **Switzerland (`CH`)** | **`1414`** | Rega | `112` |
| **Poland (`PL`)** | **`985`** | TOPR / GOPR | `112` |
| **Slovenia (`SI`)** | **`112`** | GRS (Gorska reševalna zveza) | `112` |
| **Croatia (`HR`)** | **`112`** | HGSS (Hrvatska gorska služba spašavanja) | `112` |
| **US / Canada (`US`/`CA`)** | **`911`** | Ski Patrol / Emergency | `911` |
| **Japan (`JP`)** | **`110`** | Mountain Rescue / Police | `119` |
| **Rest of World** | **`112`** | International Emergency | `112` |

The SOS card displays your GPS coordinates simultaneously in **Decimal Degrees (DD)** and **DMS**, shows altitude **always including meters** (for helicopter rescue crews even when Imperial `ft` is active), names the nearest OSM piste when cached, and dials via `ACTION_DIAL` (safe against accidental pocket calls).
