# Privacy Policy — DeskFit Run App

**Last updated:** June 1, 2026  
**App:** DeskFit Run App  
**Package:** com.deskfit.run  
**Contact:** app_support.keenly472@passmail.com

---

## 1. Overview

DeskFit Run App ("the App") is a Bluetooth treadmill controller and workout tracker for Android. This policy explains what data the App accesses and how it is handled.

**In short: all data stays on your device. Nothing is collected, transmitted, or shared with any third party.**

---

## 2. Data Collected and Stored

All data created by the App is stored exclusively in the app's private internal storage on your device. No account, registration, or internet connection is required or used.

| Data                        | Purpose                             | Storage    | Shared? |
|-----------------------------|-------------------------------------|------------|---------|
| Body weight (kg)            | Calorie estimation                  | Local only | No      |
| Workout sessions            | History calendar display            | Local only | No      |
| — Duration, distance, kcal  | Session statistics                  | Local only | No      |
| — Challenge type/outcome    | Challenge tracking                  | Local only | No      |
| Saved Bluetooth device MAC  | Auto-reconnect to your treadmill    | Local only | No      |
| Chosen theme preference     | UI personalisation                  | Local only | No      |

Workout data is stored in a JSON file (`workout_log.json`) in the app's private files directory. It is not accessible to other apps without root access.

---

## 3. Bluetooth Permissions

The App uses Bluetooth Low Energy (BLE) to communicate with your treadmill. This requires the following permissions depending on your Android version:

- **Android 12+:** `BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`  
  The `neverForLocation` flag is set on `BLUETOOTH_SCAN`, meaning Bluetooth is never used to infer your location.
- **Android 6–11:** `BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION`  
  On these versions, Android requires location permission as a prerequisite for BLE scanning. The App does **not** access GPS, use your location, or store any location information. This permission is used solely to discover nearby BLE devices as required by the Android OS.

The App never stores or transmits Bluetooth data beyond what is necessary to operate the treadmill during a session.

---

## 4. No Internet Access

The App does not request or use the `INTERNET` permission. No data of any kind is ever transmitted over a network.

---

## 5. No Third-Party Services

The App does not integrate any third-party SDKs, analytics libraries, advertising networks, or crash-reporting services. There is no telemetry of any kind.

---

## 6. Data Deletion

You can delete all locally stored workout data at any time:

1. Open the App → **Settings** → **DATA** → tap **RESET**
2. Confirm the dialog.

All workout history is permanently erased from the device.

You may also uninstall the App to remove all data.

---

## 7. Children's Privacy

The App does not knowingly collect information from children under 13. It contains no advertising, no account system, and no network communication.

---

## 8. Device Compatibility Disclaimer

DeskFit Run App is designed exclusively for **V-RUN under-desk treadmill models V-RUN1-7009 and V-RUN1-7900**. It is not affiliated with, endorsed by, or officially supported by the manufacturer of V-RUN treadmills.

---

## 9. Health Disclaimer

DeskFit Run App is a fitness tool, not a medical device. Calorie, distance, and speed values are estimates and may not be accurate. The App is not intended to diagnose, treat, cure, or prevent any health condition. Consult a qualified healthcare professional before starting any exercise programme.

---

## 10. Changes to This Policy

If this policy changes, the updated version will be published at the same URL with a revised "Last updated" date. Continued use of the App after changes constitutes acceptance of the updated policy.

---

## 11. Contact

If you have any questions about this privacy policy, please contact:

app_support.keenly472@passmail.com
