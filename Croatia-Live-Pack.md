# Croatia Live Pack (`HR`)

Added in **`v0.30.0`**, the **Croatia Live Pack** delivers **100% zero-API-key live mountain data** across **6 verified active Croatian ski resorts (all 6 live)**, **15 official DHMZ mountain weather & snow stations**, **16 binary-verified live HTTPS webcams**, **HGSS `112` offline SOS**, and full **Croatian (`hr` / Hrvatski)** app localization.

---

## 1. 6 Verified Active Croatian Ski Resorts (6/6 Live)

Backed by a single 15-minute cached batch request (`skiresort.info/livedatalist.json`) reporting live open/total lifts, open/total piste km, valley/summit snow depth, snow quality, and operating status:

| Resort | Region | Elevation | Lifts | Pistes |
| :--- | :--- | :---: | :---: | :---: |
| **Platak** | Gorski Kotar / Kvarner | 1,100 – 1,363 m | 7 | 6.5 km |
| **Sljeme – Medvednica** | Zagreb / Medvednica | 730 – 1,030 m | 4 | 4.0 km |
| **Čelimbaša – Mrkopalj** | Gorski Kotar | 840 – 1,075 m | 1 | 2.8 km |
| **Mukinje – Plitvice** | Plitvice Lakes / Lika | 640 – 693 m | 1 | 1.5 km |
| **Vučići – Ogulin** | Ogulin / Klek | 326 – 400 m | 3 | 0.6 km |
| **Petehovac – Delnice** | Gorski Kotar | 968 – 1,015 m | 1 | 0.4 km |

*(Permanently closed/abandoned sites such as Bjelolasica, Begovo Razdolje, and Rudnik – Tršće are intentionally excluded.)*

---

## 2. 15 Official DHMZ Mountain & Snow Stations (`vrijeme.hr`)

- Parallel fetch of **DHMZ hourly weather XML** (`https://vrijeme.hr/hrvatska_n.xml`) and **DHMZ daily snow depth XML** (`https://vrijeme.hr/snijeg_n.xml`) with 10-minute memory + disk caching and offline stale fallback.
- Reports temperature (`°C`), wind speed (`m/s`) & 16-point compass direction, humidity (`%`), station/sea-level pressure (`hPa`, normalizing mountain `*` pressure markers), **total snow depth**, and **24h new snow** in SI units.
- Covers **Zavižan (1,594 m)**, **RC Puntijarka / Sljeme (988 m)**, **Parg-Čabar (863 m)**, **Crni Lug – NP Risnjak**, **NP Plitvička jezera**, **Gospić**, **Otočac**, **Ogulin**, **Plaški**, **Bosiljevo**, **Ličko Lešće**, **Knin**, **Rijeka**, **Zagreb-Maksimir**, and **Karlovac**.

---

## 3. Honest Avalanche Handling

- Croatia is not a daily EAWS CAAMLv6 avalanche bulletin publisher (HGSS issues ad-hoc text advisories during severe snow events). PisteLab therefore **never fabricates an avalanche banner** for Croatian resorts.

---

## 4. 16 Binary-Verified Live Webcams & Croatian Localization

- **16 live HTTPS JPEG webcams** across Platak (Radeševo, Parking via `one1.space`), Sljeme – Medvednica (3 views), Petehovac – Delnice, Fužine, Skrad – Zeleni Vir, Kamačnik, Ogulin (3 views), Korenica / Plitvice, Japetić, and Plešivica.
- Full **Croatian (`hr` / Hrvatski)** translation (12th app language) with CLDR `<plurals>` (`one`, `few`, `other`) and `hr-*` locale-prioritized country ordering (`HR` first).
- **Offline Mountain Rescue SOS:** GPS inside Croatia maps to **`112` (HGSS – Hrvatska gorska služba spašavanja)**.
