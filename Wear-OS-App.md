# Wear OS App (`:wear`) — Companion & Standalone GPS

PisteLab ships a dedicated Wear OS 3.0+ (`minSdk = 30`) watch app (`PisteLab-wear-vX.Y.Z-release.apk`) built in pure `#000000` OLED Wear Compose. Both phone and watch APKs share `applicationId = "app.pistelab.android"` and are signed with the **exact same release keystore** for seamless Google Play Services Wearable Data Layer communication.

*(See [Installation & Updates](Installation-and-Updates#3-wear-os-watch-installation) for watch install instructions.)*

---

## 1. Standalone Watch GPS Recording (Leave Your Phone Behind!)

Since `v0.14.0`, the watch app declares `com.google.android.wearable.standalone = "true"` and can record an entire ski day **completely without a phone**:

- **Sensors & Foreground Reliability:**
  - `WearStandaloneTrackingService` (`foregroundServiceType="location"`) keeps 1 Hz GPS active (`FusedLocationProviderClient` with automatic `LocationManager.GPS_PROVIDER` fallback) even when the watch screen dims or enters ambient mode.
  - Automatically records watch **barometric pressure** (`Sensor.TYPE_PRESSURE`, if present) and **optical wrist heart rate** (`BODY_SENSORS`, if enabled).
  - Supports all **6 winter disciplines** (`Alpine`, `Snowboard`, `Telemark`, `Ski Tour`, `Cross-Country`, `Snowshoe`) via the idle discipline cycle chip.
- **Live OLED Watch HUD:**
  - Giant tabular speed, GPS lock quality indicator (`SEARCHING` / `GOOD` / `POOR`), 2×2 KPI grid (`Vertical`, `Runs`, `Max Speed`, `♥ HR`), active elapsed duration, Pause/Resume, and tap-to-confirm Stop & Save.
- **Crash-Safe Storage & Automatic Phone Sync:**
  - Writes every 1 Hz fix incrementally to `filesDir/standalone_sessions/<sessionId>.ndjson` so even if the watch battery dies mid-day, your track up to that second is preserved and recovered on reboot.
  - On stop, compresses the session into a GZIP `Asset` (`WearStandaloneSessionCodec`) and queues it on Wearable `DataClient` (`/pistelab/standalone_session/<sessionId>`).
  - When your watch reconnects to your phone (even hours later at the hotel or car), `WearPhoneListenerService` + `WearStandaloneSessionIngester` automatically ingest the track through PisteLab's full **Physics Engine v2** (`GeoidModel` + AWS Terrarium DEM + `TrimProcessor` + `SegmentationEngine` + `MetricsCalculator`), save atomically to Room, enqueue OSM/weather enrichment, trigger Health Connect & Automatic Cloud Backup, notify you, and send `/pistelab/standalone_ack` so the watch cleans up its pending queue.
  - You can also trigger a manual sync from the watch (**Pending Sync / Sync Now**) or from the phone (**Settings → Wear OS Watch → Check watch sync**).

---

## 2. Companion Mode (Phone Recording + Watch HUD & Wrist HR)

When recording on your phone:
- **Live Telemetry Mirror:** Displays live speed, active piste/lift name from phone OSM HUD, activity state badge, vertical drop, runs, max speed, and heart rate synced over `/pistelab/live_state`.
- **Glove-Friendly Remote Controls:** Start, Pause, Resume, and tap-to-confirm Stop your phone session directly from your wrist (`/pistelab/cmd`).
- **Automatic Wrist Heart-Rate Fallback:** Streams optical watch HR (`/pistelab/hr`, `30–240 BPM`) into your phone trackpoints, 5 HR zones, and Health Connect whenever no BLE chest strap is connected.
- **Chopok North ↔ South Link Guard & Last-Lift Haptic Alerts (`v0.21.0`):** When skiing in Jasná, if you are on the opposite side of Chopok from where you started and the return crossing link (`A1`/`A2`) goes on wind hold/closes, Chopok ridge wind exceeds threshold, or the last return lift (`15:30`) is within 45 minutes, your Wear OS watch delivers an immediate alert with tactile haptic vibration right on your wrist.
- **Glanceable ProtoLayout Tile (`PisteLabWearTileService`):** Swipe to the PisteLab Tile for instant live stats and 1-tap launch.

> **Non-GMS Phone Safety:** All Wearable Data Layer calls on the phone (`WearDataLayerBridge`) are defensively guarded via `GoogleApiAvailability` so de-Googled / LineageOS / microG phones never crash.
