# SignBridge – Sign Language Translator (mobile app)

Features: voice/text → sign cards, live captions, camera sign recognition (teach-your-own-signs, on device),
sign pad → speech, emergency screen, chat log, dictionary, themes/text size/languages. Works offline, no data leaves the phone.

## Option A – Install as an app (PWA, 5 minutes, Android + iPhone)
1. Host the `www` folder over **HTTPS** (Netlify Drop, Vercel, GitHub Pages, Firebase Hosting). HTTPS is required for camera and mic.
2. Open the URL in **Chrome (Android)** or **Safari (iPhone)**.
3. Android: tap **Install app** (or menu → Install app). iPhone: Share → **Add to Home Screen**.
Note: voice input needs Chrome on Android; iPhone Safari PWAs have limited speech recognition, so type there or use Option B.

## Option B – Real Android app (APK / Play Store)
Requirements: Node.js 18+, JDK 17, Android Studio (Android SDK 34+), a phone with USB debugging or an emulator.
```
npm install
npx cap add android
npx cap sync
npx cap open android      # opens Android Studio → press Run ▶
```
Add these lines inside `<manifest>` in `android/app/src/main/AndroidManifest.xml`:
```
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS"/>
<uses-permission android:name="android.permission.VIBRATE"/>
<uses-permission android:name="android.permission.INTERNET"/>
<uses-feature android:name="android.hardware.camera" android:required="false"/>
```
The app uses the native speech plugin (`@capacitor-community/speech-recognition`) because Android WebView has no built-in speech recognition.
Release build: Android Studio → Build → Generate Signed Bundle/APK → AAB → upload to Google Play Console (one-time $25 developer fee).
If `npm install` reports a version conflict, set all `@capacitor/*` and the plugin to the same major version.

## Option C – iPhone app
Requires a Mac with Xcode and an Apple Developer account ($99/yr): `npm i @capacitor/ios`, `npx cap add ios`, `npx cap sync`, `npx cap open ios`.
In `Info.plist` add `NSCameraUsageDescription`, `NSMicrophoneUsageDescription`, `NSSpeechRecognitionUsageDescription` with short explanations.

## Requirements summary
- Phone: Android 8+ or iOS 15+, front camera, microphone, speaker
- Permissions: camera, microphone, vibration (optional)
- Internet: only for first install/hosting; app works offline afterwards
- Dev tools: Node 18+, JDK 17, Android Studio (Xcode for iOS)

## Using sign recognition
Camera tab → Start → type a word → hold the sign while pressing Capture (repeat 2–3 times from slightly different positions).
Teach "_" with no hands in view. Plain background and steady light give the best results.

## Next upgrades
MediaPipe Hands landmarks for general recognition, Ghanaian Sign Language video clips per word, signing avatar, Twi voice via a cloud speech API.
