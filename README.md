# 100 Hours

Local-only Android app (Android 8+) to log up to 100 focused learning hours per skill. No logins, no network. Data stays on the device.

- Spec and screens: `docs/` (prototype.html, screens/)
- App code: `www/index.html` (HTML/JS, wrapped as an Android app with Capacitor)

## Get the APK
1. Push this repo to GitHub (branch `main`).
2. Open the repo's **Actions** tab, then the **Build APK** run (use "Run workflow" to start it manually).
3. When it finishes, download the `100-hours-apk` artifact, unzip it, and install `app-debug.apk` on your phone (allow installs from your browser or file manager).

The APK is a debug build signed with a debug key, which is fine for personal use. Uninstalling the app deletes its data.
