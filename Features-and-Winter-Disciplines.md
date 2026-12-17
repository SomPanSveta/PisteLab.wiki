# Features & 6 Winter Disciplines

PisteLab combines high-precision sensor fusion, resort intelligence, and glove-friendly winter UX across **four bottom navigation tabs**: **Track · History · Snow · Settings** (with a 1-tap **Ski Group** shortcut directly in the Track header).

---

## 1. Six Winter Disciplines (`SkiMode`)

Choose your discipline from the scrollable pre-start chip bar (persisted as your default, synced to Quick Settings Tile and Wear OS) or reclassify any recorded/imported session post-recording with full metric recalculation:

| Discipline | Segmentation & Vertical Mode | Key Telemetry & Integrations |
| :--- | :--- | :--- |
| **Alpine Skiing** | Lift-served Mode A (per-run net drop) · `SKIING` / `LIFT` / `QUEUE` / `IDLE` | Live Piste & Lift HUD, IMU carved turns, Ghost Compare, Strava `AlpineSki`, FIT `13` |
| **Snowboard** | Lift-served Mode A (per-run net drop) · `SKIING` / `LIFT` / `QUEUE` / `IDLE` | Dedicated icon & filter, Health Connect `EXERCISE_TYPE_SNOWBOARDING`, Strava `Snowboard`, FIT `14` |
| **Telemark** | Lift-served Mode A (per-run net drop) · `SKIING` / `LIFT` / `QUEUE` / `IDLE` | Dedicated icon, filter & stats, lossless `<pistelab:mode>` GPX round-trip |
| **Ski Touring (Skialp)** | Human-powered Mode B (directional hysteresis) · `SKINNING` + `SKIING` | Live **VAM (`m/h`)**, total ascent, avalanche **30°+ slope tiers**, Strava `BackcountrySki`, FIT `13/37` |
| **Cross-Country (Nordic)** | Continuous endurance Mode B · active travel `>= 0.90 m/s`, no false `LIFT`/`QUEUE`, flat loops `>= 100 m` retained | Clean active distance, pace/speed, ascent/descent, Strava `NordicSki`, FIT `12` |
| **Snowshoeing** | Continuous endurance Mode B · active travel `>= 0.45 m/s`, sustained climb `SKINNING`, no false `LIFT`/`QUEUE` | Active distance, total ascent, VAM, Health Connect `EXERCISE_TYPE_SNOWSHOEING`, Strava `Snowshoe`, FIT `35` |

History includes a **discipline filter row**, **discipline badges** on every day card, and a **By Discipline** breakdown card whenever you record more than one winter sport.

---

## 2. Live Tracking & Glove-Friendly Controls
- **Live Piste & Lift HUD + Current-Run Metrics:** Offline-first real-time OSM spatial matching with anti-flicker hysteresis showing the active piste/lift name, EU/US/JP difficulty badge, live current-run vertical/distance/max speed, and **`DAY BEST`** indicator — mirrored to the persistent lock-screen notification and Wear OS.
- **Interactive GPS & Signal Diagnostics Sheet:** Tap the top-right GPS status pill (before or during recording) to inspect live GNSS horizontal/vertical accuracy, satellites used/visible, mean C/N0 signal strength (`dB-Hz`), dual-band **`L1 + L5`** carrier lock, per-constellation chips (`GPS`, `Galileo`, `GLONASS`, `BeiDou`, `QZSS`), 1-tap copyable coordinates, elevation source (`Barometer + GPS` / `Native MSL GPS` / `GPS EGM96`), barometer `hPa`, network, BLE HR, Wear OS, and active group status.
- **Glove & Pocket Safety:** Primary buttons `>= 64 dp`, Long-Press Stop, **Pocket Touch Lock**, optional double-press Volume Keys Pause/Resume, **Cold-Weather Endurance Mode**, **4×2 Home Screen Widget**, and **Quick Settings Tile**.
- **Live Car-Drive Auto-Stop / Auto-Trim Protection:** Real-time detector (`> 55 km/h` sustained on `< 4%` flat gradient for `>= 90 s`) triggers a high-priority notification & banner to **Stop & Trim Car Drive** or **Keep Recording** (20-minute snooze).
- **Dynamic Voice Summaries (TTS):** Spoken post-run summary in your active app language & units using `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK`.

---

## 3. Deep Post-Day Analytics & Media
- **Day Efficiency & Top Pistes/Lifts:** Breakdown of `Skiing` / `Lift` / `Queue` / `Break` percentages, repeated runs per OSM piste, and automatic **`QUEUE → LIFT`** total & average wait-time attribution.
- **Turn Technique Analytics (IMU):** In-memory rotation-vector + linear-acceleration processing (active only while `SKIING`) measuring carved turn count, L/R symmetry `%`, average turn duration, and peak lateral G-force.
- **Ghost Overlay Run Comparison:** Elevation-normalized (5 m grid) speed & split-time comparison between any two runs + sector-colored speed-advantage map.
- **Animated 2D/3D Replay Flyover & 9:16 MP4 Export:** Full-day or single-run 2D/3D MapLibre flyover (`1×`–`16×`) with live telemetry HUD and pure Android SDK (`MediaCodec` + `MediaMuxer`, zero FFmpeg) 9:16 vertical MP4 video export.
- **BLE Heart-Rate Strap (`0x180D`) & 5 HR Zones (Z1–Z5):** Native BLE scanner with auto-reconnect (plus automatic Wear OS wrist HR fallback), optional HR curve overlay in run profiles, and skiing vs. lift recovery HR comparison.
- **Non-Destructive Trim & Merge Split Days:** Interactive `RangeSlider` trimming with live map preview, plus atomic Room merging of 2+ split sessions into one day.
- **Season Passport & Personal Bests:** Winter season selector (`YYYY/YYYY` + All Seasons), clean-distance monthly chart, interactive Resort Passport Map with completion badges, winter calendar, and all-time Personal Bests.
- **EXIF Day Photos & Ski Cards:** Pin gallery photos onto your ski map (by EXIF GPS `<= 2.5 km` or timestamp `<= 15 min`) and generate shareable 9:16 Story / 4:5 Post Ski Cards.
- **Android Health Connect Sync:** Idempotent sync of workouts, distance, calories, elevation, and heart rate with optional post-session **Auto-sync**.

---

## 4. Zero-Config E2EE Live Ski Groups ("Where are you?")
- 1-tap **Group** button in the Track header with a live green active-room indicator badge.
- Temporary 24-hour rooms with **1-tap `+24 h` extension** (repeatable up to 7 days with E2EE peer sync so multi-day ski trips never need to recreate the room or re-invite everyone), 6-character codes, scannable QR codes, and clickable `pistelab://group/{code}` + HTTPS invite links — **no account or server setup required**.
- Every GPS beacon is **end-to-end encrypted (`AES-256-GCM`)** over a zero-config HTTPS relay (`ntfy.sh`, with optional custom `GROUP_SYNC_URL` override).
- Includes shared **Meet-up Pin** with live distance & compass arrow, 1-tap glove-friendly **Quick Statuses** (*Waiting at bottom*, *On lift*, *Coffee break*, *Wait for me*, *Heading to meet-up*), and an opt-in **Daily Group Leaderboard**.
