# Mata Jeli Android starter

This starter wraps the currently hosted Mata Jeli GitHub Pages game in a Capacitor Android app and builds a **debug APK** with GitHub Actions.

## Important
- The app loads the game from the live GitHub Pages URL configured in `capacitor.config.ts`. Internet connection is required and updates to the hosted game can change what the app shows.
- This is a debug APK for testing, not a Play Store release build.
- AdMob is not included. Add it only after the app is tested and with adult/guardian help for account and monetization requirements.

## Files
- `package.json`: Capacitor dependencies
- `capacitor.config.ts`: app name, Android ID, hosted game URL
- `.github/workflows/build-android.yml`: cloud build workflow
- `www/index.html`: local fallback page
