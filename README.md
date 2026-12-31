# NEON REIGN: AFTERLIGHT

The repository is prepared to build and publish from the next uploaded source archive:

- Upload `NEON_REIGN_FINAL_v2.zip` to the repository root.
- The **Deploy NEON REIGN Web** workflow publishes the browser game from `app/src/main/assets/www` to GitHub Pages.
- The **Build NEON REIGN APK** workflow builds the Android project from the same ZIP and uploads a debug APK artifact.
- The Android build bundles the Three.js and Lucide runtime files into the APK so the WebView can resolve the CDN-mapped paths from local assets.

GitHub Pages URL (after the next successful deployment):

https://MOHSENmoy.github.io/NEON-REIGN-APK/
