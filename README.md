# Candle Night Android project

This project includes the uploaded `Candle Night.html` as the game and a separate simple APK download page.

## Build the Android game APK

You need a computer with Node.js (LTS), Android Studio, and an Android SDK.

1. Extract this folder.
2. Open a terminal in this folder.
3. Run `npm install`.
4. Run `npx cap add android`.
5. Run `npx cap sync android`.
6. Run `npx cap open android`.
7. In Android Studio, wait for Gradle sync, then use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
8. Android Studio will show the generated APK location.

The game currently loads Three.js from a CDN, so the first launch needs internet access. For a fully offline build, Three.js must be bundled locally.

## APK download manager page

Open `download-manager/index.html` in a browser or host the `download-manager` folder on a website.

The page expects the finished APK at:

`download-manager/downloads/Candle-Night.apk`

Create the `downloads` folder and put the built APK there before sharing the page. The page cannot manufacture or host an APK by itself; the APK must first be built with Android Studio. Android requires the user to approve APK installation.

## Important

This is the Android project source, not a precompiled or signed APK. The APK signing key and final build should be controlled by the app publisher.
