# Stack Face — LOKMAT APPLLP 9 Max

A native Android clock and optional live wallpaper for the **LOKMAT APPLLP 9 Max**, with a 2.88-inch, 640 × 480 (4:3) landscape display and Android 15. The display size is automatically detected, rather than forcing a portrait drawing surface.

## How to use it

- Open **Stack Face** from the Android app launcher. The clock opens fullscreen and requests landscape orientation. The system may temporarily show navigation bars when you swipe from an edge.
- Tap the clock to switch between the large side-by-side layout and the original stacked hours/minutes. The choice is saved.
- Hold the clock to open the system live wallpaper picker, **if the watch's launcher supports Android live wallpapers**. Choose Set wallpaper if offered. This is not a Wear OS watch face or a replacement for LOKMAT's proprietary clock/lock-screen selector.
- The installed app uses the watch's system 12/24-hour format and real battery percentage. The HTML preview has a separate format toggle and may not have access to battery data.
- The display can still sleep normally. The app and wallpaper update while visible.

## Option A — Build with GitHub in a browser

1. Extract the supplied project ZIP on a computer. Do **not** upload the ZIP itself. Open the extracted directory that contains `app/`, `settings.gradle`, `build.gradle`, and `.github/`. Enable showing hidden files.
2. Sign in to https://github.com/new and create a repository named `stack-face`. A private repository is fine. You may initialize it with a README to make the upload button available.
3. In the repository's **Code** tab, choose **Add file → Upload files**. Drag the project files and directories (not the enclosing directory) into the upload area, so that the paths below are at the repository root. Commit the upload; if using a branch, merge it into the default branch.
4. Verify that `.github/workflows/build.yml` exists. Some file managers or browser uploads omit hidden directories. If it is absent, choose **Add file → Create new file**, enter `.github/workflows/build.yml` as the filename, copy the workflow content from the end of this README, and commit.
5. Select **Actions → Build APK**. The upload normally starts a build automatically; otherwise select **Run workflow** and choose the default branch (usually `main`).
6. Wait until the workflow shows success. Open that specific run, scroll to **Artifacts**, and download `stack-face-apk`. GitHub requires you to be signed in and have read access. Extract the artifact ZIP to obtain `app-debug.apk`.

Expected repository layout:

```text
.github/workflows/build.yml
app/build.gradle
app/src/main/AndroidManifest.xml
app/src/main/java/com/demo/stackface/Face.java
app/src/main/java/com/demo/stackface/FaceWallpaper.java
app/src/main/java/com/demo/stackface/MainActivity.java
app/src/main/res/xml/wallpaper.xml
build.gradle
settings.gradle
README.md
```

If using Git on a computer instead, create an empty GitHub repository (without an initial README), open a terminal inside the extracted project, and run (replace YOUR_USERNAME):

```sh
git init -b main
git add .
git commit -m "Stack Face landscape update"
git remote add origin https://github.com/YOUR_USERNAME/stack-face.git
git push -u origin main
```

Authenticate to GitHub when prompted using your Git credential manager, GitHub CLI, or SSH. If the repository already exists, clone it first and copy the extracted files into the clone, then add, commit and push instead.

## Install the APK

**Directly on the watch:** Download the artifact using the watch's web browser (signed into your GitHub account), unzip it with a file manager, open `app-debug.apk`, and follow the installation prompt. Alternatively, download and unzip it on your phone or computer, transfer just the APK to the watch by USB file transfer, Bluetooth, or a trusted file-sharing mechanism supported by your watch, then open it on the watch.

On Android 15 you may need to allow your browser or file manager to install unknown apps in Settings (the precise menu name depends on the watch firmware). Enable it only for the source you're using, install your own APK, then turn it off again. No rooting or firmware modification is required.

**USB / ADB alternative:** If your watch exposes USB debugging, install [Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) on a computer. On the watch, open Settings → About device and tap Build number seven times to enable Developer options, then enable USB debugging. Connect via a USB data cable and accept the debugging authorization on the watch. Open a terminal in the directory containing the unzipped APK:

```sh
adb devices
adb install -r app-debug.apk
```

If the watch is not listed, check that the cable supports data and that the watch firmware supports USB debugging. ADB is optional; the standard APK installer is preferable if it works. You can turn off USB debugging after installation.

**Updates:** GitHub's fresh runners may produce debug APKs signed with a different debug key. If an update is rejected for signature mismatch, uninstall the previous Stack Face version (which resets its preferences), then install the new APK. For long-term installs that update in place, use a private persistent signing key and configure a release build; never commit a private keystore or its password.

## Build and testing notes

- Native package: `com.demo.stackface` (unchanged from 1.0); app version 1.1.
- Android min SDK 26; compile and target SDK 35; Android Gradle plugin 8.7.3, Gradle 8.10.2, JDK 17.
- GitHub Actions provisions Android SDK 35 and attempts to build a debug APK. The project was inspected locally and the preview's two layouts were rendered across 480 time/mode/layout combinations at 640×480. A local Android SDK/Gradle build and a physical watch test were not available.
- Manufacturer launcher and lock-screen live wallpaper capabilities are not verified. The ordinary full-screen app is the primary supported route.

Official references:
- [LOKMAT specification](https://www.lokmat.cn/products/lokmat-appllp-9-max-android-15-system-4g-wifi-watch-phone-dual-camera-type-c-charging-port-innovation-bluetooth-calls-function)
- [GitHub Actions workflow quickstart](https://docs.github.com/en/actions/get-started/quickstart)
- [Download workflow artifacts](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/download-workflow-artifacts)
- [Android ADB instructions](https://developer.android.com/tools/adb)

## Workflow contents (only needed if the hidden file was not uploaded)

```yaml
name: Build APK

on:
  push:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 25
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: android-actions/setup-android@v3
      - name: Install Android SDK
        run: sdkmanager "platforms;android-35" "build-tools;35.0.0"
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.10.2'
      - name: Build debug APK
        run: gradle --no-daemon :app:assembleDebug
      - uses: actions/upload-artifact@v4
        with:
          name: stack-face-apk
          path: app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error

```
