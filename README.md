# Clingy (Android test build)

A habit tracker where your habits keep a needy little plant alive.

## How the APK gets built
Every time something changes in this repository, GitHub builds the app automatically (see `.github/workflows/build.yml`).
When it finishes (about 5 minutes), the APK appears under **Releases** on the right side of the repository page, named `Clingy.apk`.

## What's inside
- `app/src/main/assets/index.html`: the whole app (plants, animation, dialogue)
- `app/src/main/java/.../MainActivity.java`: the Android shell that shows it and handles sharing
- `app/src/main/res/`: icon, colours, name

This is a test build (debug-signed). The Play Store version will need a signed release build, which comes later.
