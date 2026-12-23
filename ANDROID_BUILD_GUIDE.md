# Android packaging guide

The included `index.html` is the working offline prototype. It can be wrapped as an Android app using Android Studio:
1. Create a new Empty Views Activity project.
2. Put `index.html` in `app/src/main/assets/`.
3. Add a WebView to the activity layout.
4. Enable JavaScript and DOM storage on the WebView.
5. Load `file:///android_asset/index.html`.
6. Build a debug APK for personal installation.

Recommended WebView settings:
- `javaScriptEnabled = true`
- `domStorageEnabled = true`
- Disable file access to external files where practical.
- Do not add Internet permission unless you later add online features.

This package does not contain a signed APK. A signed APK requires Android build tools and a signing key.
