# MONCO

Your Money. Your Control. Track · Budget · Save · Control.

Android app for MONCO. Every push to `main` builds an APK on GitHub:
Actions tab → latest "Build MONCO APK" run → Artifacts → download, unzip, install.

The app itself is `app/src/main/assets/index.html`.

`app/test.keystore` is a test signing key so each new test APK installs over the
previous one. Do not use it for the Play Store; the store release will be signed
with a private key stored in GitHub secrets.
