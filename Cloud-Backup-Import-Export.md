# Cloud Backup, Import & Export

Your ski history belongs to you — stored locally in SQLite (Room) with zero mandatory cloud accounts, plus hands-free automatic cloud sync and open-format import/export.

---

## 1. Automatic Cloud Backup (`WorkManager` + SAF / WebDAV)

Configure under **Settings → Automatic Cloud Backup** — works immediately with **zero proprietary Google Cloud OAuth SDKs or account lock-in**:

1. **Google Drive / Cloud File (SAF Persistent File):**
   - Pick/create `PisteLab_AutoBackup.zip` directly inside your **Google Drive** (or OneDrive, Dropbox, Nextcloud, local storage) once via Android's Storage Access Framework (`CreateDocument` with persistable URI permissions).
   - PisteLab automatically updates that `.zip` archive in place in the background.
2. **Synced Folder (SAF Directory Tree with Rotation):**
   - Pick any folder exposed by Nextcloud, Syncthing, or local/SD storage (`OpenDocumentTree`).
   - Writes timestamped snapshots (`PisteLab_AutoBackup_yyyy-MM-dd_HHmm.zip`), automatically keeping the **latest 3 backups** and pruning older ones.
3. **HTTPS WebDAV (Nextcloud / ownCloud / Synology NAS):**
   - Streams `.zip` archives directly over HTTPS `PUT`/`GET` using your server URL & credentials (password encrypted at rest with **Android Keystore AES-256-GCM**).

### Sync Triggers & Safety
- **Automatic triggers:** Debounced (30 s) after every saved ski day, GPX/FIT import, Wear OS watch sync, trim, merge, delete, discipline edit, or gear change — plus a **24-hour periodic check** when dirty.
- **Constraints:** Optional **Wi-Fi only** toggle and battery-not-low protection.
- **Empty-history clobber guard:** Never overwrites an existing cloud backup with an empty database.
- **1-Tap Lossless Merge Restore:** Restores sessions, segments, track points, gear, and preferences without duplicating existing sessions.
- *(Android's built-in OS Auto Backup also remains enabled while excluding large offline map databases and device-local Keystore secrets.)*

---

## 2. Manual `.zip` Season Backup & Restore
Under **Settings → Season Backup**, you can export a portable full-season `.zip` archive (`manifest.json` + per-day `sessions/<id>.json`) and restore it on another device with non-destructive merge and zip-slip / zip-bomb protection.

---

## 3. GPX 1.1 & Binary `.fit` Batch Import / Export
- **Batch Import (History → Import):** Select multiple `.gpx` or Garmin/Wahoo binary `.fit` (FIT 1.0/2.0) files at once with 60-second duplicate detection.
- **Lossless GPX 1.1 Export:** Includes `<ele>`, `<time>`, PisteLab extensions (`<pistelab:mode>`, `<pistelab:segmentType>`, `<pistelab:speed>`, `<pistelab:accuracy>`, `<pistelab:pressure>`), and Garmin `TrackPointExtension v2` (`<gpxtpx:hr>`, `<gpxtpx:speed>`). Export either the **Full Day** or **Clean Ski Runs Only**.
- **FIT Sport/Sub-Sport Mapping:** Reads and writes official FIT sport codes (`13` Alpine, `14` Snowboard, `12` Cross-Country, `35` Snowshoe, `sub_sport 37` Backcountry).

---

## 4. Strava & CSV Export
- **Free Assisted Strava Web Upload:** Available in 1 tap from both **Session Detail** and **History (`⋮` → Upload to Strava)** — exports lossless GPX and opens `https://www.strava.com/upload/select`.
- **Optional Strava OAuth 2.0 Direct Upload:** Maps all 6 disciplines to Strava `sport_type` (`AlpineSki`, `Snowboard`, `BackcountrySki`, `NordicSki`, `Snowshoe`), with an optional *"Always English description"* toggle in Settings.
- **RFC 4180 CSV Export:** Export full season summaries directly from **Season Passport**.
