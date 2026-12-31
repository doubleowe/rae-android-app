# RAE Mobile Android wrapper

This project packages the RAE Mobile Companion HTML interface in a native Android WebView shell.

## Build in GitHub Actions (no local computer build required)

1. Create a GitHub repository from your phone.
2. Upload the contents of this folder to the repository (keep the `.github/workflows/build-apk.yml` path).
3. Open the repository's **Actions** tab and run **Build Android APK** (or push to `main`).
4. Open the completed workflow run, download the `RAE-Mobile-debug-apk` artifact, extract it, and install `app-debug.apk` on your Android phone.

The debug APK is unsigned for Play Store release but can be installed manually after allowing installs from that source.

## Important functionality note

The included app is a mobile interface. Real analysis still requires a separately hosted adapter that implements `POST /analyze` and runs the original Reverse API Engineer tool. Configure its HTTPS base URL in the app's Connection Settings. This project does not deploy that backend.
