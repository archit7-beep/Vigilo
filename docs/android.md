# Android Build Guide

The field courier mobile app is wrapped with Capacitor as an Android Gradle project under `apps/web/android/`.

## Directory Layout

```text
apps/web/android/
├── build.gradle
├── settings.gradle
├── variables.gradle
├── gradlew
├── gradlew.bat
└── app/
    ├── build.gradle
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/vigilio/partner/MainActivity.java
        ├── res/
        └── assets/public/
```

## Syncing Web Changes

Build the web bundle and sync assets into the Android project:

```bash
cd apps/web
npm run build
npm run android:sync
```

## Opening in Android Studio

```bash
cd apps/web
npm run android:open
```

Or open `apps/web/android` directly in Android Studio and run on an emulator or device.

## Building a Debug APK

From `apps/web/android`:

```powershell
# Windows
.\gradlew.bat assembleDebug
```

```bash
# macOS / Linux
./gradlew assembleDebug
```

Output: `apps/web/android/app/build/outputs/apk/debug/app-debug.apk`
