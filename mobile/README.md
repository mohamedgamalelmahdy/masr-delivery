# Android wrapper

The game is a single page plus two asset folders. Capacitor bundles them into
the APK, so the installed app runs with no network at all.

## What the workflow does

`.github/workflows/android.yml` runs on every push to `main` that touches the
game, and by hand from the Actions tab (`workflow_dispatch`).

1. checks out the repo, installs Node 20 and Java 17 (the Ubuntu runner already
   has the Android SDK)
2. copies `index.html`, `three.module.js`, `assets/` and `jsm/` into
   `mobile/www/`
3. installs the Capacitor packages and runs `cap sync android`
4. builds the debug APK with Gradle
5. uploads it as a workflow artifact **and**, when the run is for a tag like
   `v1.0.0`, attaches it to a GitHub release

## Running it by hand

Actions -> "Build Android APK" -> Run workflow. The APK appears at the bottom of
the run page under Artifacts, named `cairo-street-racing-debug-apk`.

## Signing for Play

The debug APK is for testing on a phone. Play needs an AAB signed with an
upload key:

1. create a keystore: `keytool -genkey -v -keystore upload.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload`
2. add `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`
   and `ANDROID_KEY_PASSWORD` as repository secrets
3. switch the workflow step to `bundleRelease` (the commented block shows where)

## Icons and splash

`android/app/src/main/res/mipmap-*/` holds the launcher icons. Replace them with
`store/graphics/icon-512.png` resized to 48/72/96/144/192 px, and add a splash
using the same artwork on the dark background.
