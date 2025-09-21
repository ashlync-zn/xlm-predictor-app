XLM Predictor - Starter Android Project


What I created:
- Minimal Android Studio project skeleton with the Kotlin source files
- Uses Retrofit to fetch Binance tick and klines
- Contains simple SMA/RSI indicators and a heuristic predictor

IMPORTANT: I cannot build an APK in this environment (no Android SDK/Gradle here).
You can build an APK locally using Android Studio or from command-line Gradle.

How to build an APK locally:
1. Open Android Studio and choose 'Open an existing project' -> select this folder.
2. Let Android Studio download Gradle and dependencies.
3. Run Build > Build Bundle(s) / APK(s) > Build APK(s).
4. The debug APK will be in app/build/outputs/apk/debug/app-debug.apk

Or from command-line (if you have Android SDK & Gradle):
./gradlew :app:assembleDebug

If you want, I can also generate a GitHub Actions workflow file that will build an APK automatically when you push to a repo.
