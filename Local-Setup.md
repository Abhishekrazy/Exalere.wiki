# ⚙️ Local Setup & Configuration Guide

Follow this guide to clone, configure, and run Exalere on your development machine.

---

## 📋 Prerequisites

* **Flutter SDK:** 3.13.2 or later (`channel stable`)
* **Dart SDK:** 3.1.0 or later (bundled with Flutter)
* **Platforms:**
  * **Windows Desktop:** Visual Studio 2022 with "Desktop development with C++"
  * **Android Mobile / TV:** Android Studio with Android SDK 33+, JDK 17

---

## 🔑 Configuring Local Secrets (`secrets.json`)

To prevent API credentials from being committed to Git, Exalere reads credentials at compile time via `--dart-define-from-file`.

1. Copy `secrets.example.json` to `secrets.json`:
   ```bash
   cp secrets.example.json secrets.json
   ```
2. Open `secrets.json` and insert your TMDB API v3 key and read access token:
   ```json
   {
     "TMDB_API_KEY": "your_tmdb_api_key_here",
     "TMDB_READ_TOKEN": "your_tmdb_read_access_token_here"
   }
   ```
   > 💡 *Note: `secrets.json` is ignored by `.gitignore` to prevent leaks.*

---

## 🏃 Running the Application

### 1. Windows Desktop (64-bit)
```bash
flutter run -d windows --dart-define-from-file=secrets.json
```

### 2. Android Mobile Device / Emulator
```bash
flutter run -d android --dart-define-from-file=secrets.json
```

### 3. Android TV Emulator / Physical Fire TV
Enable ADB debugging on your TV/Firestick, connect via Wi-Fi (`adb connect <ip-address>:5555`), then run:
```bash
flutter run -d <device-id> --dart-define-from-file=secrets.json
```

---

## 🧪 Running Tests & Static Analysis

```bash
# Verify code formatting
dart format --output=none --set-exit-if-changed .

# Run static analysis
flutter analyze

# Run unit and widget test suite
flutter test
```
