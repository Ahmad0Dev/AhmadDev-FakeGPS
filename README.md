# 🛰️ AhmadDev™ GPS Spoofer

**أداة تزييف GPS شاملة لأجهزة iOS** — تُحقن في أي تطبيق

Universal iOS GPS spoofing dylib — inject into any app.

By **AhmadDev** | [@t8nee](https://t.me/t8nee)

---

## ✨ المميزات / Features

| 🇸🇦 العربية | 🇺🇸 English |
|---|---|
| 🗺️ خريطة تفاعلية — ضغط مطول لتحديد الموقع | 🗺️ Interactive map — long-press to set location |
| 🔍 بحث عن المواقع عبر Apple Geocoder | 🔍 Location search via Apple geocoder |
| ⭐ حفظ واستعراض وحذف المفضلات | ⭐ Save, browse, and delete favorites |
| 📍 تزييف كامل: موقع + بوصلة + سرعة + دقة + WiFi | 📍 Full spoof: location + heading + speed + accuracy + WiFi |
| 🎯 زر عائم للتحكم السريع من أي شاشة | 🎯 Floating button for quick control from any screen |
| 🎨 واجهة أنيقة بتصميم CamSpoofer | 🎨 Clean dark theme (CamSpoofer-style) |
| 🔒 لا يحتاج جيلبريك — يعمل مع TrollStore | 🔒 No jailbreak required — works with TrollStore |
| ⚡ بدون CydiaSubstrate — method_setImplementation + fishhook | ⚡ Substrate-free — uses method_setImplementation + fishhook |

---

## 📱 التوافق / Compatibility

- iOS 14.0+
- TrollStore أو أي طريقة حقن IPA
- جميع التطبيقات

---

## 🚀 التثبيت / Installation

### الطريقة 1: TrollStore (موصى بها)
1. افتح TrollStore
2. ثبّت الـ dylib في التطبيق المطلوب
3. شغّل التطبيق واضغط زر GPS العائم

### Method 1: TrollStore (Recommended)
1. Open TrollStore
2. Install the dylib into your target app
3. Launch the app and tap the floating GPS button

### الطريقة 2: حقن IPA
1. استخرج الـ IPA
2. أضف `FakeGPS.dylib` للـ IPA
3. أضفه في `DYLD_INSERT_LIBRARIES` للتطبيق
4. أعِد التوقيع والتثبيت

### Method 2: IPA Injection
1. Extract the IPA
2. Add `FakeGPS.dylib` to the IPA
3. Add to the app's `DYLD_INSERT_LIBRARIES`
4. Re-sign and install

---

## 📋 طريقة الاستخدام / Usage

1. افتح أي تطبيق — يظهر زر GPS عائم
2. اضغط الزر — تفتح لوحة التحكم
3. حدد الموقع:
   - ضغط مطول على الخريطة، أو
   - ابحث عن مكان، أو
   - اختر من المفضلات
4. اضغط **"▶ AhmadDev — تشغيل"** لبدء التزييف
5. اضغط **"⏹ AhmadDev — إيقاف"** للإيقاف

1. Open any app — a floating GPS button appears
2. Tap the button — control panel opens
3. Set location:
   - Long-press the map, OR
   - Search for a place, OR
   - Select from favorites
4. Tap **"▶ AhmadDev — تشغيل"** to start spoofing
5. Tap **"⏹ AhmadDev — إيقاف"** to stop

---

## ⚙️ الخطافات / Hooks

| الهدف / Target | الطريقة / Method | الوظيفة / Purpose |
|---|---|---|
| CLLocationManager | startUpdatingLocation | إرسال إحداثيات مزيفة / Fake GPS coordinates |
| CLLocationManager | stopUpdatingLocation | معالجة الإيقاف / Handle stop |
| CLLocationManager | requestLocation | طلب موقع واحد مزيف / Fake single request |
| CLLocationManager | startUpdatingHeading | بوصلة مزيفة / Fake compass heading |
| CLLocationManager | location (property) | إرجاع CLLocation مزيف / Return fake CLLocation |
| CLLocationManager | heading (property) | إرجاع CLHeading مزيف / Return fake CLHeading |
| CNCopyCurrentNetworkInfo | (fishhook) | WiFi BSSID مزيف / Fake WiFi BSSID |

---

## 📝 الإصدار / Version

**v6** — الإصدار الحالي / Current release

---

<p align="center">
  <b>AhmadDev™ GPS Spoofer © 2026</b><br>
  صنع بـ ❤️ بواسطة <a href="https://t.me/t8nee">@t8nee</a><br>
  Made with ❤️ by <a href="https://t.me/t8nee">@t8nee</a>
</p>
