# Installation & Updates

PisteLab is built from a single codebase in two `distribution` flavors — **`github`** (direct signed APK on GitHub Releases with built-in 1-tap SHA-256 updater) and **`play`** (100% Google Play compliant, targeting Android 16 / API 36 with Google Play Billing 8.0.0 voluntary Tip Jar) — with zero ads, paywalls, or tracking SDKs. Both the **Android phone APK** and **Wear OS watch APK** are built automatically from source on every release tag and signed with the **exact same release keystore** so Wear OS Data Layer sync works out of the box.

---

## 1. Android Phone Installation (2 Steps)

- **Requirements:** Android 8.0+ (API 26+), GPS receiver (barometer & BLE optional).

1. **Download the phone APK:** Open [GitHub Releases](https://github.com/SomPanSveta/PisteLab/releases/latest) (or [sompansveta.github.io/PisteLab](https://sompansveta.github.io/PisteLab/)) and download **`PisteLab-vX.Y.Z-release.apk`** *(do not pick the `-wear-` APK for your phone)*.
2. **Install the APK:** Tap the downloaded file. If prompted on Android 8+, tap **Settings → Allow from this source** for your browser/file manager, then confirm **Install**.

---

## 2. Automatic Updates

### Built-In 1-Tap In-App Updater
- PisteLab silently checks GitHub Releases (throttled every 6 hours) and displays an update banner when a newer phone release is available.
- Tapping **Download** fetches the phone APK (strictly excluding Wear OS APKs), shows live MB/% progress, verifies **ZIP/APK header integrity & SHA-256 checksum**, and launches the Android package installer in one tap (with guided Android 8+ *Install unknown apps* auto-resume).
- You can also trigger a manual check anytime under **Settings → App Updates**.

### Obtainium (Recommended for Automatic Background Tracking)
1. Install [Obtainium](https://obtainium.imranr.dev/).
2. Import [`obtainium-pistelab.json`](https://sompansveta.github.io/PisteLab/obtainium-pistelab.json) or add `https://github.com/SomPanSveta/PisteLab` with APK filter regex `^PisteLab-v.*-release\.apk$` (so Obtainium only installs the phone APK).

### IzzyOnDroid / F-Droid Readiness
- PisteLab sets `dependenciesInfo { includeInApk = false; includeInBundle = false }`, ships Fastlane metadata (`en-US`, `sk-SK`), and contains zero ads, analytics, or proprietary cloud SDKs. See [`docs/IZZYONDROID_SUBMISSION.md`](https://github.com/SomPanSveta/PisteLab/blob/main/docs/IZZYONDROID_SUBMISSION.md).

---

## 3. Wear OS Watch Installation

- **Requirements:** Wear OS 3.0+ (API 30+), e.g., Google Pixel Watch 1/2/3, Samsung Galaxy Watch 4/5/6/7/Ultra, TicWatch Pro 5, OnePlus Watch 2/3, Xiaomi Watch 2 / 2 Pro.
- *(Note: Non-Wear-OS watches running RTOS/HyperOS such as Xiaomi Watch S3/S4/S5 cannot install Android Wear OS `.apk` apps.)*

1. Download **`PisteLab-wear-vX.Y.Z-release.apk`** from [GitHub Releases](https://github.com/SomPanSveta/PisteLab/releases/latest) *(must be from the same release as your phone APK so both share the identical signing key)*.
2. Enable **Developer options** on the watch (*Settings → About watch → tap Build number 7 times*), then enable **ADB debugging** and **Wireless debugging**.
3. Install the watch APK either:
   - **From your phone** using a Wear OS sideloader such as **Wear Installer 2** or **Bugjaeger**, OR
   - **From a computer via ADB:**
     ```bash
     adb pair <watch-ip>:<pair-port>
     adb connect <watch-ip>:<debug-port>
     adb install -r PisteLab-wear-v0.30.0-release.apk
     ```
4. Open **PisteLab** on your watch and tap **Sync** — or start **Record on Watch** directly without carrying your phone. See [Wear OS App](Wear-OS-App) for full details.
