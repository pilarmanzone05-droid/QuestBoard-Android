# Quest Board for Android

This is an Android WebView wrapper for the supplied Quest Board PWA, adapted for Android 6.0+ (including Android 8.0).

## What changed

- The original Quest Board interface and task/habit/journal features are retained.
- All runtime assets are bundled in `app/src/main/assets/`; the app does not need a website or external asset downloads.
- The app uses AndroidX `WebViewAssetLoader` to serve the bundled files from a stable local HTTPS origin. This keeps IndexedDB available and persistent.
- The original IndexedDB database is retained unchanged: database `quest`, object store `s`, with `tasks`, `habits`, and related records stored there.
- PWA manifest, service worker, notification permissions, periodic background sync, calendar reminder export, and install-prompt code have been removed.
- A simple daily check-in prompt appears the first time the app is opened each day (unless all 10 habits have already been checked off). It opens the existing Habits screen.
- JSON backup uses Android's Save As document picker. JSON restore uses Android's file picker and remains a merge, as in the supplied app.
- Restore uses `FileReader` for compatibility with older Android System WebView versions.
- Minimum Android version is API 23 (Android 6.0); Android 8.0 is API 26.

## Build the APK

The build environment used to prepare this source package did not contain the Android SDK or Gradle, so a compiled APK could not be produced here. The Android project is ready to build in Android Studio.

1. Install Android Studio on a computer.
2. Open the `QuestBoard-Android` folder (the folder containing `settings.gradle`).
3. Allow Gradle sync to complete. Use JDK 17 if Android Studio asks.
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will create the debug APK at:

   `app/build/outputs/apk/debug/app-debug.apk`

6. Copy `app-debug.apk` to the Android phone and open it to install. If Android asks, allow installation from that file manager/source.

For a release APK, use **Build → Generate Signed Bundle / APK → APK** and follow Android Studio's signing wizard.

## Device notes

- The app requires Android System WebView (or a Chrome-provided WebView implementation) to be installed and reasonably up to date.
- The app has no network dependency at runtime.
- Data is stored locally on the device in WebView IndexedDB. Clearing the app's storage or uninstalling the app can erase that data. Export a JSON backup before reinstalling or changing devices.
- The daily prompt is an in-app prompt on launch, not an alarm or notification. It will not interrupt the user while the app is closed.
- Voice dictation depends on the Android WebView/browser speech-recognition support; the device keyboard's microphone remains an alternative.
- JSON backups are saved to a location chosen by the user. Restore merges task IDs and habit/journal entries with the current data.

## Project details

- Application ID: `com.example.questboard`
- Version: `1.0`
- Minimum SDK: `23`
- Target SDK: `28`
- Compile SDK: `35`
