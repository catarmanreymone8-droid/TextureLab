# TextureLab

TextureLab is a free, mobile-friendly learning app for **Minecraft Bedrock resource packs only**.

## What is included

- Beginner, Intermediate, and Advanced lessons
- Level quizzes that unlock the next level
- Local progress saved on the device
- Optional button sounds
- Light blue responsive interface
- Lessons work offline inside the Android app

No texture editor, pack exporter, profile system, or paid features are included.

## Download the Android app

Open **[Releases](https://github.com/catarmanreymone8-droid/TextureLab/releases/latest)** and download `app-debug.apk).

Every push to `main` triggers a GitHub Actions build. When it succeeds, the workflow publishes the APK as a GitHub Release.

## Build locally

Requires Node.js 20+, Java 17, and Android SDK/build tools.

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK output: `android/app/build/outputs/apk/debug/app-debug.apk`.

## Notes

- Learning progress is stored locally on the device. There is no account or cloud leaderboard.
- GitHub Actions currently produces a debug-signed APK for testing and direct sharing. Android may show an install/security prompt. This is not Play Store signing or Play Protect certification.
- Builds are not claimed to be bug-free; review the Actions result and test the APK on target devices before wider distribution.
