DEXTER & ROSELL — ANDROID APK PROJECT

This package wraps your existing website in a simple Android WebView app.
The original website design and content are kept in app/src/main/assets/index.html.
Camera and voice-call features were removed from that HTML version.

HOW TO BUILD THE APK USING GITHUB (NO ANDROID STUDIO REQUIRED)

1. Extract this ZIP.
2. Create a new GitHub repository (for example: dexter-rosell-app).
3. Upload all files and folders from this extracted project to the repository root.
   Make sure the .github/workflows/build-apk.yml file is included.
4. Open the repository on GitHub, select the Actions tab, and open
   "Build Android APK".
5. If asked, enable GitHub Actions. Click "Run workflow".
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run. Under Artifacts, download
   "Dexter-Rosell-APK".
8. Extract the downloaded artifact ZIP. Inside is app-debug.apk.
9. Open app-debug.apk on your Android phone and install it. Android may ask
   you to allow installation from that source.

NOTES
- This is a debug APK for personal testing, not a Play Store release.
- The app needs internet for the website's online partner-sync features.
- Photo upload is supported through the Android file picker.
- No camera or microphone permissions are requested by this wrapper.
