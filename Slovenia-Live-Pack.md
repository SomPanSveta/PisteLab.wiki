# Slovenia Live Pack (`SI`)

Added in **`v0.29.0`**, the **Slovenia Live Pack** delivers **100% zero-API-key live mountain data** across **16 Slovenian ski resorts (all 16 live)**, **24 official ARSO mountain weather & snow stations**, **official ARSO / EAWS Slovenia avalanche bulletins**, **46 binary-verified live HTTPS webcams**, and full **Slovenian (`sl` / Slovenščina)** app localization.

---

## 1. 16 Built-In Slovenian Ski Resorts (16/16 Live)

Backed by a single 15-minute cached batch request (`skiresort.info/livedatalist.json`) reporting live open/total lifts, open/total piste km, valley/summit snow depth, snow quality, and operating status:

- **Julian Alps & Karawanks:** Kranjska Gora, Vogel – Bohinj, Kanin – Sella Nevea, Soriška Planina, Straža Bled
- **Kamnik–Savinja Alps & Gorenjska:** Krvavec, Golte, Velika Planina, Stari Vrh, Cerkno
- **Pohorje & Eastern Slovenia:** Mariborsko Pohorje – Areh, Rogla, Kope, Trije Kralji, Ribniško Pohorje, Gače

---

## 2. 24 Official ARSO Mountain Weather & Snow Stations

- Parallel fetch of **ARSO 10-minute AMS XML** (`observationAms_si_latest.xml`) and **ARSO Synoptic XML** (`observation_si_latest.xml`) from `meteo.arso.gov.si` with 10-minute memory + disk caching and stale fallback.
- Covers high-alpine & resort stations including **Kredarica (2,514 m)**, **Kanin (2,260 m)**, **Krvavec (1,740 m)**, **Vogel**, **Rogla**, **Uršlja gora**, **Vršič**, **Rudno polje**, **Pavličevo sedlo**, and **Rateče** (temperature, humidity, wind, gusts, pressure, and snow depth in SI units).

---

## 3. Official ARSO / EAWS Slovenia Avalanche Bulletins

- Daily **CAAMLv6 JSON** bulletins (`SI_sl_CAAMLv6.json` / `SI_en_CAAMLv6.json`) automatically matched to the user's app language across all **8 Slovenian Alpine micro-regions**:
  - `SI-1` .. `SI-4`, `SI-6` .. `SI-8`, `SI-10` (Julian Alps, Kamnik–Savinja Alps, Karawanks, Western/Eastern Pohorje, etc.).
- Displays danger scale (1–5), elevation bands, avalanche problems, 8-sector Aspect Rose, and snowpack commentary.

---

## 4. 46 Binary-Verified Live Webcams & Localization

- **46 live HTTPS JPEG webcams** (40 resort cameras via `cdn.whatsupcams.com` + 6 ARSO high-alpine peak cameras including Kredarica, Pokljuka, Zelenica, Uršlja gora, and Pavličevo sedlo).
- Full **Slovenian (`sl`)** translation with CLDR dual `<plurals>` (`one`, `two`, `few`, `other`) and `sl-*` locale-prioritized country ordering (`SI` first).
- **Offline Mountain Rescue SOS:** GPS inside Slovenia maps to **`112` (GRS – Gorska reševalna zveza Slovenije)**.
