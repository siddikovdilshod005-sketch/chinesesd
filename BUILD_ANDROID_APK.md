# Building Chinese_sd into an Android APK

This document provides simple, step-by-step instructions to turn your **Chinese_sd** project into a real, installable `.apk` file for your Android phone.

---

## Overview

- **App Name**: Chinese_sd
- **Android Package ID**: `com.chinesesd.app`
- **Framework**: React + Vite + Capacitor 8
- **Current Project Status**: Fully configured and synced for Android!

---

## Method 1: Using Android Studio (Easiest for Beginners)

### Step 1: Export / Download the Project
1. In Google AI Studio, click on **Settings / Export** or the **Download Project ZIP** button in the top menu.
2. Unzip the downloaded folder on your computer (e.g., inside your `Documents` or `Desktop` folder).

### Step 2: Install Required Free Tools
1. **Node.js**: Download and install [Node.js (LTS version)](https://nodejs.org/) if you don't already have it.
2. **Android Studio**: Download and install [Android Studio](https://developer.android.com/studio). During installation, accept the default settings to include the Android SDK and Java (JDK).

### Step 3: Sync Web Assets
1. Open a terminal (Command Prompt or PowerShell on Windows, Terminal on Mac) inside your unzipped `Chinese_sd` project folder.
2. Run the following commands:
   ```bash
   npm install
   npm run cap:sync
   ```
   *(This builds your React web app into `dist/` and copies all files into the Android project).*

### Step 4: Open in Android Studio & Generate APK
1. Run this command in your terminal:
   ```bash
   npm run cap:open
   ```
   *(Or open Android Studio manually, click **Open**, and select the `android` folder inside your project).*
2. Wait a minute for Android Studio to index and run Gradle Sync automatically.
3. In the top toolbar of Android Studio, click:
   **Build** ➔ **Build Bundle(s) / APK(s)** ➔ **Build APK(s)**.
4. When finished, a popup will appear at the bottom right with a link saying **locate**.
5. Click **locate** to open the folder containing your new **`app-debug.apk`** file!

---

## Method 2: Command Line (For Advanced Users)

If you already have Node.js, JDK 17, and Android SDK configured in your system environment path:

1. Open a terminal in the project root and run:
   ```bash
   npm install
   npm run cap:sync
   ```
2. Navigate to the `android` directory and run Gradle:
   - **Windows**:
     ```cmd
     cd android
     gradlew.bat assembleDebug
     ```
   - **Mac / Linux**:
     ```bash
     cd android
     chmod +x gradlew
     ./gradlew assembleDebug
     ```
3. Your final APK will be generated at:
   `android/app/build/outputs/apk/debug/app-debug.apk`
4. Rename `app-debug.apk` to `Chinese_sd.apk` if you prefer!

---

## Installing the APK on Your Android Phone

1. Send the generated `.apk` file (e.g., `Chinese_sd.apk`) to your phone via USB cable, Telegram, WhatsApp, Google Drive, or email.
2. On your phone, open your File Manager and tap the `.apk` file.
3. If Android shows a prompt warning about "Unknown Apps", tap **Settings** and enable **Allow from this source**.
4. Tap **Install**, then tap **Open** to launch **Chinese_sd**!
