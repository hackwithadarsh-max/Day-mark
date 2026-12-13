# DAYMARK Android app

This wraps the DAYMARK website in a Capacitor Android application. The web app is bundled locally and works offline. User data is stored in the app's local WebView storage.

## Easiest build from an Android phone (cloud build)

1. Extract this ZIP.
2. Create a new GitHub repository (for example `daymark-android`).
3. Upload the extracted files and folders to the repository root. Keep `.github/workflows/build-apk.yml` in place.
4. Open the repository's **Actions** tab. If prompted, enable GitHub Actions.
5. Select **Build DAYMARK APK** and tap **Run workflow**. You can also push to `main` to trigger a build.
6. When the workflow finishes successfully, open its run, scroll to **Artifacts**, and download `DAYMARK-debug-apk`.
7. Extract the downloaded artifact ZIP and install `app-debug.apk` on your Android phone. Allow installation from that source when Android asks.

## Build locally on a computer

Requires Node.js 22, Java 21, Android Studio/Android SDK.

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK output: `android/app/build/outputs/apk/debug/app-debug.apk`.

## Important

- The included APK workflow builds a **debug APK** for personal testing. For public distribution, create a signed release build with your own private signing key; never share that key.
- App data is local to the app installation. Clearing app data or uninstalling may erase goals and history. This starter does not sync data to the cloud.
- The website uses browser local storage, which Capacitor preserves inside the app's WebView. This is not a Kotlin-native rewrite.
