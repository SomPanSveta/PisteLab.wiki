# Architecture & Telemetry Engine

PisteLab follows **Clean Architecture + MVI** with strict module and layer separation:

- **`domain/` (Pure Kotlin):** ZERO `android.*` imports. All algorithms, parsers, and calculators operate strictly in **SI units** (`m`, `m/s`, `°C`, `degrees`, `hPa`) and raw OSM difficulty tags so the entire core runs fast as local JUnit 5 tests (**570 `:app` + `:wear` unit/integration tests** across both `github` and `play` flavors).
- **`data/`:** Room SQLite (`version = 1`), DataStore Preferences, Android Keystore (`AES-256-GCM`), Retrofit/OkHttp clients, WorkManager workers, Wear OS Data Layer bridge, and hardware sensor sources.
- **`ui/`:** Jetpack Compose + Material 3 with `UiText` (zero hardcoded strings), `UnitFormatter`, `PisteDifficultyMapper`, Snow Light & pure `#000000` OLED Dark themes.

---

## 1. Room Database Stability (`version = 1`)

`PisteLabDatabase` intentionally remains stably at **`version = 1`** (enforced by `RoomSchemaIntegrityTest`) with zero destructive migrations across all releases:
- `ski_sessions` (`SkiSessionEntity`) — stores `mode` as unconstrained `TEXT` (`ALPINE`, `SNOWBOARD`, `TELEMARK`, `SKITOUR`, `CROSS_COUNTRY`, `SNOWSHOE`), SI metrics, weather context, difficulty breakdowns, gear, Strava ID, and trim bounds.
- `track_points` (`TrackPointEntity`) — 1 Hz SI telemetry + `pressureHpa`, `lateralG`, `heartRateBpm`, `rawState`, `segmentId`.
- `session_segments` (`SessionSegmentEntity`) — segmented intervals (`SKIING`, `SKINNING`, `LIFT`, `QUEUE`, `IDLE`), OSM `osmFeatureId`/`featureName`/`pisteDifficulty`, and aggregated IMU turn metrics.
- `osm_area_cache` (`OsmAreaCacheEntity`) — 30-day cached Overpass GeoJSON datasets.

Auxiliary caches and preferences live cleanly outside Room (`DataStore`, `filesDir/session_photos/`, `filesDir/favorite_resorts.json`, `noBackupFilesDir/terrarium_dem_tiles/`, `cacheDir/slovakia_live_cache/`, `cacheDir/snow_forecast_cache/`, `cacheDir/live_status_cache/`).

---

## 2. Physics Engine v2 & 5-State Segmentation (`domain/engine/`)

### Elevation Fusion & Cliff Protection (`ElevationFilter`, `GeoidModel`, `TerrariumDemElevationSampler`)
1. **Quality Gate:** Rejects fixes with `horizontalAccuracyMeters > 25 m` (after initial fix) or impossible speed jumps (`> 50 m/s`).
2. **EGM96 Geoid Correction:** Converts WGS84 ellipsoidal GPS altitude to MSL whenever Android does not supply native MSL altitude.
3. **Vertical Cliff Rejection & 3D Speed Guard:** Rejects sudden valley multipath drops (`max(60 m, dt * 9 m/s)` live; `max(40 m, dt * 12 m/s)` post-processing) and caps vertical speed (`|vz| <= horiz * tan(55°) + 2 m/s`).
4. **Barometer + Ground-Contact DEM Anchoring:** Short-term vertical deltas come from smooth `TYPE_PRESSURE` barometer; drift is anchored against **AWS Terrarium DEM** exclusively during ground-contact states (`SKIING`, `QUEUE`, `IDLE` — never mid-air on `LIFT`).

### 5-State Segmentation (`SegmentationEngine`)
Evaluates a 10-second sliding window with explicit hysteresis and IMU Zero-Velocity Update (ZUPT):
- **`SKIING`:** Downhill descent (`vSpeed < -0.40 m/s` & `hSpeed > 1.8 m/s`) or fast traverse (`hSpeed > 4.5 m/s`), plus continuous flat/rolling active travel for `CROSS_COUNTRY` (`>= 0.90 m/s`) and `SNOWSHOE` (`>= 0.45 m/s`).
- **`SKINNING`:** Human-powered ascent (`vSpeed >= +0.07 m/s`, `hSpeed 0.30..2.35 m/s`) in `SKITOUR` / `CROSS_COUNTRY` / `SNOWSHOE`, computing live **VAM (`m/h`)**.
- **`LIFT`:** Mechanical uphill (`vSpeed > +0.35 m/s`, `hSpeed 1.2..13.5 m/s`) in lift-served modes, bridging up to 10-minute gondola/tunnel GPS dropouts and merging mid-lift stops (`< 120 s`).
- **`QUEUE`:** `IDLE` immediately preceding `LIFT` within `<= 100 m` of the lift base (`20 s – 40 min`), automatically attributed to that specific lift.
- **`IDLE`:** Rest breaks, lodge stops, and micro-pauses (`< 45 s` mid-run pauses are excluded from net ski duration & average speed).
- **Forgotten Car-Drive Detection (`LiveCarDriveDetector` + post-processing):** Flags sustained flat travel (`> 55 km/h` live / `> 65 km/h` post-processing on `< 4°` gradient) and backtracks exact drive start for 1-tap Auto-Trim.

### Speed & Vertical Integrity (`MetricsCalculator`)
- **Max Speed:** 3-second smoothed / spike-guarded peak strictly within `SKIING` segments (eliminating sub-second GPS spikes).
- **Vertical Drop & Ascent:** Mode A per-run net drop for lift-served downhill; Mode B Peak-to-Trough directional hysteresis for undulating touring, Nordic, and snowshoe terrain.

---

## 3. Repository Docs
For deeper technical specs, see the in-repo documents:
- [`docs/PRD.md`](https://github.com/SomPanSveta/PisteLab/blob/main/docs/PRD.md)
- [`docs/ARCHITECTURE.md`](https://github.com/SomPanSveta/PisteLab/blob/main/docs/ARCHITECTURE.md)
- [`docs/SEGMENTATION_ENGINE.md`](https://github.com/SomPanSveta/PisteLab/blob/main/docs/SEGMENTATION_ENGINE.md)
- [`docs/I18N_SPEC.md`](https://github.com/SomPanSveta/PisteLab/blob/main/docs/I18N_SPEC.md)
