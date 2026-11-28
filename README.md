# Payel AI v8

A voice AI companion app. Talks by voice, has colors and themes, many AI models, notes, and phone actions (call, SMS, WhatsApp, email, maps, YouTube, search, timer).

## Easiest way: build the APK from your phone (no computer)

1. Create a free account at github.com and make a new repository (private is fine).
2. Upload everything from this zip into the repository. Keep the folder structure,
   especially the hidden folder `.github/workflows/build-apk.yml`.
   (On a phone, use the browser's "Desktop site" mode and "Add file > Upload files".)
3. Open the repository's **Actions** tab, choose **Build Payel APK**, press **Run workflow**.
4. Wait about 5 to 8 minutes. Open the finished run and download the **payel-ai-apk** artifact.
5. Unzip it, install `app-debug.apk` on your phone (allow "Install unknown apps").
6. Open the app, tap the gear icon, choose a provider, paste your own API key, pick a model, Save.

## Just want to try it first?

Open `www/index.html` in Chrome on your phone. Everything except native mic
recognition works. Inside the APK, mic input uses Android's own speech recognition.

## Build on a computer with Android Studio

    npm install
    npx cap add android
    npx cap sync android
    npx cap open android

Add these to `android/app/src/main/AndroidManifest.xml` inside `<manifest>` if missing:

    <uses-permission android:name="android.permission.RECORD_AUDIO" />

Then press Run in Android Studio.

## Notes

- Termux can run a local web server for `www/`, but building an APK inside Termux is
  unreliable (Android SDK is not officially supported there). GitHub Actions is the easy path.
- API keys are stored only on your phone and sent only to the provider you choose.
- The app cannot change phone settings or control other apps; Android does not allow that
  for normal apps. It can open the dialer, SMS, WhatsApp, maps and so on.
- The Security mode is for ethical hacking and protecting your own devices only.
- Debug APK is fine for personal use. For Play Store you would need a signed release build.
