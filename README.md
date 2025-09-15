My Perdiem - Android WebView wrapper (Java)

What is included:
- Minimal Android app that opens https://myperdiem.netlify.app/ in a WebView.
- GitHub Actions workflow (.github/workflows/android.yml) that builds an APK (debug) on push to main.
- Package name: com.myperdiem.app
- App name: My Perdiem

How to use:
1. Clone or unzip this project.
2. Open in Android Studio -> it will sync Gradle and may generate wrappers.
3. To build locally, use Build > Generate Signed Bundle / APK or run ./gradlew assembleDebug (Android Studio will provide Gradle).
4. Push to GitHub main branch. GitHub Actions will run and produce app-debug.apk in Actions artifact.

Notes:
- The generated APK is a debug build. For Play Store or production installs, generate a signed release APK.
- If you want to change the loaded URL, edit MainActivity.java and modify myWebView.loadUrl(...).
