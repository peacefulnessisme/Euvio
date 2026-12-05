<div align="center">

<img src="store/euvio-play-store-icon-512.png" alt="Euvio" width="160" />

# Euvio

Screen recorder for Android with a Material 3 interface, stealth recording, and **Show taps** (white touch circles) through Shizuku.

`v1.0.0` · package `com.euvio.app` · Android 8.0+ (API 26+)

</div>

## Features
- Screen recording with MediaProjection, plus a stealth mode over wireless ADB
- Show taps via Shizuku, optionally only while recording
- Material 3 UI with Material You dynamic colors
- Built-in video trimmer, gallery, floating controls and Quick Settings tile
- Languages: English, Español, Русский, Українська, हिन्दी, العربية

## Requirements
- Android 8.0 or newer
- [Shizuku](https://shizuku.rikka.app/) running, only for the Show taps feature

## Building a signed release
1. Create a keystore (once):
   `keytool -genkey -v -keystore euvio-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias euvio`
2. Copy `key.properties.example` to `key.properties` and fill it in.
3. Build:
   - `./gradlew assembleRelease` for the APK
   - `./gradlew bundleRelease` for the AAB

Never commit `key.properties` or the `.jks` file.

## Credits and license
Euvio is based on [ScreenX](https://github.com/gtxPrime/screen-x) by gtxprime, released under the MIT License.
The original copyright notice must stay with this code. See `LICENSE` and `NOTICE.md`.
