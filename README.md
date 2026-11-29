# Thanking Myself from 30s

A personal daily tracker Android app.

## Build an APK with GitHub Actions
1. Upload the **contents** of this project folder to the root of a GitHub repository.
2. Keep `.github/workflows/build-apk.yml` in place.
3. Open the repository's **Actions** tab.
4. Select **Build Android APK** and choose **Run workflow**, or let the workflow start after a push.
5. Open the completed workflow run and download the artifact named `Thanking-Myself-from-30s-APK`.
6. Extract the artifact ZIP. It contains `app-debug.apk`.

This is a debug APK for personal testing, not a Play Store release.

## Privacy
Daily entries are stored locally on this device in the app's WebView storage. The app does not send entries to a server. Local app storage is not encrypted; do not enter passwords, bank details, or other highly sensitive information. Uninstalling the app or clearing its app data may erase saved entries.

## Current reminder behavior
The reminder field saves a reminder note in the daily log; it does not schedule Android notifications.
