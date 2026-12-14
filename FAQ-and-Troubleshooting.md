# FAQ & Troubleshooting

## 1. Why did GPS stop recording in the background on my phone?
Aggressive OEM battery savers (especially **Xiaomi/HyperOS/MIUI**, **Samsung One UI**, **Huawei/Honor**, **OnePlus/OPPO/Realme**, and **vivo/iQOO**) can throttle foreground GPS services when the screen stays off in a jacket pocket.
- Open **Settings → Battery Protection → Check Battery Optimization** to see live exemption status and follow the brand-specific checklist (e.g., set Battery to *Unrestricted* and enable *Autostart* on Xiaomi/HyperOS).
- Use **Cold-Weather Endurance Mode** (Settings → Sensors & Battery) on freezing full-day trips to extend battery life cleanly without losing GPS tracks.

---

## 2. How do I check my live GPS signal quality before starting?
Tap the **GPS status pill** in the top-right corner of the **Track** screen (works both before and during recording). The **GPS & Signal** sheet shows horizontal/vertical accuracy, satellites used/visible, mean signal strength (`dB-Hz`), dual-band `L1 + L5` lock, per-constellation satellite counts, live barometer pressure (`hPa`), elevation source, and quick actions to refresh or enable GPS.

---

## 3. Which smartwatches are supported?
- **Supported:** Any **Wear OS 3.0+** watch (Google Pixel Watch 1/2/3, Samsung Galaxy Watch 4/5/6/7/Ultra, TicWatch Pro 5, OnePlus Watch 2/3, Xiaomi Watch 2 / 2 Pro). Install `PisteLab-wear-vX.Y.Z-release.apk` from the same release as your phone APK.
- **Not supported:** Proprietary RTOS / HyperOS watches (e.g., Xiaomi Watch S3/S4/S5, Huawei Watch GT, Amazfit Zepp OS) do not run Wear OS and cannot install `.apk` apps.
- **Standalone vs. Companion:** On Wear OS 3+, you can either mirror your phone session (Companion mode) OR record a complete phone-free ski day directly on your watch (**Record on Watch**) and sync automatically to the phone later.

---

## 4. Why does Live Status show "Live operator feed unavailable" for some resorts?
- **113 SK + CZ + AT + DE + CH + IT resorts** work **out of the box** with zero setup via built-in live feeds (**15/15 Slovak** resorts — 100% live via TMR + `SlovakHtmlResortStatusParser` + Vrátna 3-sector `holidayinfo.sk`, **11 Czech** resorts via SkiResort Data Hub v2 + TMR + `CzechHtmlResortStatusParser`, **24 Austrian** resorts via Intermaps Live + TMR AT, **18 German** resorts via Intermaps Live + `GermanHtmlResortStatusParser`, **20 Swiss** resorts via Intermaps Live + `SwissNativeResortStatusParser`, and **25 Italian** resorts via Intermaps Live + Open Data Hub South Tyrol CC0 + `ItalianNativeResortStatusParser`).
- Outside those 113 covered resorts (or for the single preset-only resort Kouty nad Desnou whose upstream page does not expose per-facility status), there is no single free global API for all commercial ski operators. PisteLab never fabricates fake open/closed states — instead it falls back transparently to cached OSM operational tags + an Open-Meteo summit wind-hold risk advisory.

---

## 5. How does Automatic Cloud Backup work with Google Drive without logging in?
PisteLab uses Android's built-in **Storage Access Framework (SAF)** instead of embedding proprietary Google Cloud OAuth SDKs. Under **Settings → Automatic Cloud Backup**, tap **Google Drive / Cloud File**, choose a location inside your Google Drive once, and PisteLab automatically updates `PisteLab_AutoBackup.zip` in the background via `WorkManager` after every recorded, imported, or edited ski day.

---

## 6. Does PisteLab collect analytics, ads, or require an account?
**No.** PisteLab is 100% free, ad-free, tracker-free, and account-free. All recorded tracks stay on your device unless you explicitly export them, configure your own cloud backup destination, sync to Health Connect/Strava, or join a temporary 24-hour end-to-end encrypted (`AES-256-GCM`) ski group.

---

## 7. Found a bug or want to request a feature?
Open an issue on [GitHub Issues](https://github.com/SomPanSveta/PisteLab/issues) with your PisteLab version, Android/Wear OS version, device model, and steps to reproduce.
