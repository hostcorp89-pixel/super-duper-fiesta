# IG26 WebView App

This is an Android application that displays the website https://my.ig26.ru in a WebView.

## Features

- Full-screen WebView for the website
- JavaScript enabled
- Back navigation support
- Internet permissions configured

## How to Build

1. Make sure you have Android Studio installed
2. Open Android Studio and select "Open an existing project"
3. Navigate to this folder and select it as the project
4. Wait for Gradle to sync
5. Go to Build > Build Bundle(s) / APK(s) > Build APK
6. The APK will be generated in `app/build/outputs/apk/`

## Alternative Command Line Build

If you have the Android SDK tools installed, you can build from the command line:

```bash
./gradlew assembleDebug
```

The APK will be located at `app/build/outputs/apk/debug/app-debug.apk`