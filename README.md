# Pulse

A one-tap rhythm game: tap on the beat as each ring meets the core. Build perfect combos, fill the Fever meter, dodge red rings, complete missions and unlock skins.

## Download

**[Download pulse.apk](https://github.com/rentschlerm/pulse/releases/latest/download/pulse.apk)**

Every push to `main` rebuilds the APK with GitHub Actions and replaces the file at that link, so the link always gives the newest build. New builds install over old ones without losing your scores.

## Project layout

- `app/src/main/assets/index.html` is the whole game (HTML/JS canvas). Edit this to change gameplay.
- `app/src/main/java/.../MainActivity.java` is a full-screen WebView that hosts it, with native share and vibration.
- `app/pulse.keystore` signs the APK so updates install cleanly. It is fine for sideloading; make a private key before publishing to the Play Store.
