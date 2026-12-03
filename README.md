# Matkolik Mobile

A native Android mathematics calculator developed as a university final project in June 2021 at Bandırma Onyedi Eylül University.

**Originally created:** June 16, 2021  
**Platform:** Android  
**Project type:** University final project

This repository preserves the original application and its development history as an early milestone in my software development portfolio.

## Features

The Turkish-language application provides 14 calculation screens accessible through a navigation drawer:

- Circle and rectangle area and perimeter
- Triangle area
- Cube and sphere volume
- Combinations, hypotenuse, prime number checking and factorials
- Square prism, rectangular prism, square pyramid, cylinder and triangular prism area/volume calculations

## Technology stack

- Java 8
- Android SDK (min API 23, target API 30)
- XML layouts, AndroidX, Material Components and View Binding
- Android Navigation Component
- Gradle 6.7.1 and Android Gradle Plugin 4.2.1

## Run locally

1. Clone or download this repository.
2. Open `Mobil uygulama code/Matkolik` in Android Studio.
3. Use a compatible JDK (Java 11 recommended) and install Android SDK 30 and Build Tools 30.0.3.
4. Sync Gradle and run the app on an emulator or Android device.

To build a debug APK from the Android project directory:

```bash
bash gradlew assembleDebug
```

The resulting APK, if the build succeeds, is located at `app/build/outputs/apk/debug/app-debug.apk`.

## Project status

This is a historical educational project, not a production-ready calculator. Its original Turkish interface and calculation implementation are intentionally preserved. Some calculations and input handling may require fixes. Compatibility with current Android toolchains and devices has not been verified.

## Screenshots and downloads

Screenshots captured from the running Android 11 emulator.

<img src="screenshots/home.png" width="260" alt="Home screen"> <img src="screenshots/menu.png" width="260" alt="Navigation drawer">

Download the debug APK from the GitHub Releases section.

## History

The original 2021 Git commit history is preserved. Portfolio documentation was added in December 2026.
