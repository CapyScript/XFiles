# XFiles Android 17 reconstructed source

This is a reconstructed Android Studio project based on the HTML/JavaScript assets found inside the supplied `XFiles-3.2-Android-download.apk`. It sets `compileSdk 37` and `targetSdk 37` (Android 17 / API 37).

## Build
1. Open this folder in Android Studio with Android 17 (API 37) SDK installed.
2. Let Gradle sync. Use Android Gradle Plugin 8.9.0 or newer compatible with your installed Android Studio.
3. Build > Build APK(s).

## Important limitations
- This is a reconstruction, not the original Android source project. The original APK's native Java/Kotlin source and signing key were not supplied.
- The APK's `org.js` script reference was not present in the archive; a small placeholder overview script is included so the HTML does not fail on that missing file.
- The bridge stores files in the app-specific `Android/data/.../files/XFiles` directory. Export/import/picker functions are placeholders, and file sharing/opening may need Android-version-specific URI/FileProvider work before release.
- `minSdk 23` is a reconstruction choice, not confirmed from the original manifest.
- This project has not been compiled or tested on a physical Android 17 device in this environment. Do not distribute it as a verified release until it builds and is tested.
