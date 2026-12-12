# PulseChat Android Project

This project wraps the PulseChat Group Chat app in a native Android WebView so you can build an installable `.apk`.

## Option A: Build APK in the Cloud (No Android Studio needed)
1. Create a new GitHub repository and upload all files from this folder (including the `.github` folder).
2. Open the **Actions** tab in your GitHub repository.
3. Click **Build Debug APK** -> **Run workflow**.
4. Once finished, download **PulseChat-debug-apk** from the workflow run's **Artifacts** section and install `app-debug.apk` on your Android phone.

## Option B: Build APK Locally with Android Studio
1. Open this folder in **Android Studio**.
2. Let Gradle sync.
3. Click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)**.
4. Locate the generated `.apk` in `app/build/outputs/apk/debug/app-debug.apk`.
