# How to Build Chinese_sd into an Android APK

This project is a modern **React + Vite** web application configured with **Capacitor 8** for Android native packaging (`com.chinesesd.app`).

---

## Step-by-Step Instructions to Build the .apk File

### Option A: Using Android Studio (Recommended)

1. **Prerequisites**:
   - Download and install [Android Studio](https://developer.android.com/studio).
   - Ensure Node.js (v18+) is installed on your computer.

2. **Sync Web Assets**:
   In your terminal inside this project folder, run:
   ```bash
   npm install
   npm run cap:sync
   ```
   *This command compiles the React web application into `dist/` and copies all static assets into `android/app/src/main/assets/public/`.*

3. **Open Project in Android Studio**:
   Run:
   ```bash
   npm run cap:open
   ```
   *(Or open Android Studio manually, select **Open**, and pick the `android` folder in this project).*

4. **Generate the Debug APK**:
   - Wait for Gradle sync to complete in Android Studio.
   - Go to top menu: **Build** -> **Build Bundle(s) / APK(s)** -> **Build APK(s)**.
   - Once complete, Android Studio will show a popup with a **locate** link to open your new `app-debug.apk` file!

---

## Option B: Command Line (Gradle)

If you have JDK 17+ and the Android SDK configured in your environment variables:

1. **Build and Sync**:
   ```bash
   npm run cap:sync
   ```

2. **Build APK via Gradle**:
   - On Linux / macOS:
     ```bash
     cd android
     chmod +x gradlew
     ./gradlew assembleDebug
     ```
   - On Windows:
     ```cmd
     cd android
     gradlew.bat assembleDebug
     ```

3. **Locate your APK**:
   Your installable APK will be generated at:
   `android/app/build/outputs/apk/debug/app-debug.apk`

---

## Installing on your Android Phone

1. Transfer `app-debug.apk` to your Android device (via USB, Telegram, Google Drive, or email).
2. Tap the `.apk` file on your phone.
3. Allow **Install from Unknown Sources** if prompted by Android.
4. Tap **Install** and launch your **Chinese_sd** app!
