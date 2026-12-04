# DutyPulse — Install on Android (No Play Store Needed)

This package gives you **two easy ways** to run DutyPulse as a private Android app on your phone without publishing to the Google Play Store.

---

## Option 1: Installable Android App in 1 Minute (Recommended — PWA)
No Android Studio or coding required. Installs directly into your Android App Drawer with its own icon and full-screen view (no browser address bar).

1. Unzip this archive and locate the **`pwa/`** folder.
2. Go to **https://app.netlify.com/drop** (free, no Play Store) or upload the `pwa/` folder to a free **GitHub Pages** repo.
3. Open the generated `https://...` URL in **Chrome** on your Android phone.
4. Tap **Install app** (or tap the **⋮ menu → Add to Home screen → Install**).
5. Open **DutyPulse** from your home screen or app drawer, go to **Settings & Sync**, and paste your Google Apps Script Web App URL.

---

## Option 2: Sideload a Native `.apk` (Android Studio Project)
If you want a standalone `.apk` file to install directly on Android devices:

1. Open **Android Studio** and choose **Open** → select the **`android-studio-project/`** folder.
2. Wait for Gradle sync to finish.
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Copy `app/build/outputs/apk/debug/app-debug.apk` to your Android phone.
5. Tap the `.apk` file on your phone (enable **"Install unknown apps"** when prompted) to install DutyPulse privately.
