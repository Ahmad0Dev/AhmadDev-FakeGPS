# 🛰️ AhmadDev™ GPS Spoofer

Universal iOS GPS spoofing dylib — inject into any app.

By **AhmadDev** | [@t8nee](https://t.me/t8nee)

---

## ✨ Features

- 🗺️ **Interactive Map** — Long-press to set fake location
- 🔍 **Location Search** — Find any place via Apple geocoder
- ⭐ **Favorites** — Save, browse, and delete favorite locations
- 📍 **Full Spoofing** — Location, heading, speed, accuracy, WiFi BSSID
- 🎯 **Floating Button** — Quick toggle from any screen
- 🎨 **CamSpoofer-style UI** — Clean dark theme panel
- 🔒 **No Jailbreak Required** — Works with TrollStore
- ⚡ **Substrate-free** — Uses `method_setImplementation` + fishhook

## 📱 Compatibility

- iOS 14.0+
- TrollStore or any IPA injection method
- All apps (inject via `DYLD_INSERT_LIBRARIES` or TrollStore helper)

## 🚀 Installation

### Method 1: TrollStore (Recommended)
1. Open TrollStore
2. Install the dylib to your target app
3. Done — launch the app and tap the floating GPS button

### Method 2: IPA Injection
1. Extract the IPA
2. Add `FakeGPS.dylib` to the IPA
3. Add to the app's `DYLD_INSERT_LIBRARIES`
4. Re-sign and install

## 📋 Usage

1. **Open any app** — a floating GPS button appears
2. **Tap the button** — control panel opens
3. **Set location:**
   - Long-press the map, OR
   - Search for a place, OR
   - Select from favorites
4. **Tap "▶ AhmadDev — تشغيل"** to start spoofing
5. **Tap "⏹ AhmadDev — إيقاف"** to stop

## ⚙️ Hooks

| Target | Method | Purpose |
|--------|--------|---------|
| CLLocationManager | startUpdatingLocation | Fake GPS coordinates |
| CLLocationManager | stopUpdatingLocation | Handle stop |
| CLLocationManager | requestLocation | Fake single request |
| CLLocationManager | startUpdatingHeading | Fake compass heading |
| CLLocationManager | location (property) | Return fake CLLocation |
| CLLocationManager | heading (property) | Return fake CLHeading |
| CNCopyCurrentNetworkInfo | (fishhook) | Fake WiFi BSSID |

## 📝 Version

**v6** — Current release

---

<p align="center">
  <b>AhmadDev™ GPS Spoofer © 2026</b><br>
  Made with ❤️ by <a href="https://t.me/t8nee">@t8nee</a>
</p>
