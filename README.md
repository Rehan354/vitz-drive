# VITZ DRIVE — Custom Android Car Launcher (Toyota Vitz 2017 Metallic Gray)

Package ID: `com.vitzdrive.launcher`  
Version: `1.0.0`  
Target Platform: Android 9 (API 28) – Android 15 (API 35), Landscape Head Units

## 1. Image Assets Included

The following generated assets are bundled directly into `app/src/main/res/drawable-nodpi/`:

- `vitz_2017_front_34.jpg` — Default 3/4 front view (Toyota Vitz 2017 XP130 hatchback, Metallic Gray, RHD)
- `vitz_2017_front_34_lights.jpg` — Night / Headlights illuminated 3/4 front view
- `vitz_2017_front.jpg` — Symmetrical dead-on front view (Toyota Vitz 2017 XP130, RHD)
- `vitz_2017_side_profile.jpg` — Side-profile alternate view
- `album_placeholder.jpg` — Fallback album cover when active MediaSession exposes no bitmap

Includes **10 distinct built-in cockpit themes** in `CockpitThemes.kt`: Cyber Blue, Executive Gold, Red Racing, Metallic Silver, Emerald Night, Purple Neon, Classic Toyota, Minimal OLED, Carbon Sport, and Midnight Luxury.

Tip for smallest APK size on low-RAM head units: open each image in Android Studio, right-click → **Convert to WebP...** (Quality 85–88).

## 2. How to Build the Debug APK

1. Extract this archive to a local folder (e.g., `VitzDrive/`).
2. Open the folder in **Android Studio Ladybug (2024.2.1+)** or newer.
3. Let Gradle sync automatically (downloads Kotlin 2.0.21, Compose BOM 2024.12.01, DataStore 1.1.1, Coil 2.7.0).
4. Build the debug APK:
   - Via menu: **Build → Build Bundle(s) / APK(s) → Build APK(s)**
   - Or via terminal: `./gradlew assembleDebug`
5. Output APK location:
   `app/build/outputs/apk/debug/app-debug.apk`

## 3. Install on Your Android Head Unit

### Option A — USB Flash Drive
1. Copy `app-debug.apk` to a FAT32 USB drive.
2. Plug it into your head unit's USB port.
3. Open **File Manager** on the head unit, tap `app-debug.apk`, and allow **Install unknown apps** if prompted.

### Option B — Wireless / Wired ADB
```bash
adb connect <HEAD_UNIT_IP>:5555
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 4. Set as Default Home Launcher & Enable Live Media

1. Press the physical **Home** button on your head unit, select **VITZ DRIVE**, and choose **Always**.
   - Alternatively open **VITZ DRIVE Settings → Set Default Launcher**.
2. Tap **Enable Media Access** inside Settings to allow Android's `MediaSessionManager` to read active track metadata and control Spotify, YouTube Music, and local players.
3. Tap **Allow GPS Speed** if you want optional GPS-based speed readout (explicitly labeled as GPS speed, not the vehicle's official speedometer).

## 5. Honest Feature Compatibility Matrix

### Fully Working on Standard Android 9–15 Head Units
- `ACTION_MAIN` / `CATEGORY_HOME` / `CATEGORY_DEFAULT` home launcher replacement
- Installed application drawer via `PackageManager`
- One-tap launch for Google Maps, Waze, Spotify, YouTube, Bluetooth Settings, Phone Dialer, File Manager
- Live media metadata, album art, and play/pause/next/prev/seek via `MediaSession`
- Custom car photo replacement via Android Photo Picker
- DataStore offline persistence for every setting
- Responsive landscape layout for 1024×600, 1280×720, 1920×720, 1920×1080, 1280×480
- Optional GPS speed via `LocationManager`
- Optional Open-Meteo weather (no API key; clean offline fallback)

### Hardware-Dependent (Requires CAN-Bus Bridge or OBD-II Adapter)
- Front/rear door open sensors, trunk, hood
- Battery voltage, fuel level percentage, parking brake, official vehicle speedometer, headlight bus status

By default, VITZ DRIVE displays **"Data unavailable"** for all vehicle bus values until a compatible `VehicleDataBridge` implementation (such as an ELM327 Bluetooth OBD-II reader or OEM CAN-bus service) is connected. No live vehicle data is ever fabricated.
