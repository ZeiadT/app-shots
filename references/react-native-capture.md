# React Native & Expo Capture Runbook

Exact commands and fixes for capturing genuine compiled screenshots from React Native (Bare CLI and Expo) projects.

## 1. Choose the Fastest Authentic Capture Path

1. **Pre-built Release APK / Expo web deployment** — Download the APK from GitHub Releases or capture the live web build if the app supports `react-native-web`.
2. **Expo Web (only if the app genuinely supports web)** — Run `npx expo start --web` in the temp clone and capture at mobile viewport (`390x844`, `deviceScaleFactor: 2`) using [web-capture.md](./web-capture.md). Skip if native-only modules crash on web.
3. **Android Emulator Debug Build (Bare RN or Expo)** — Most reliable for native modules, Reanimated, Gesture Handler, and native navigation.
4. **iOS Simulator Build (macOS + Xcode only)** — See [ios-capture.md](./ios-capture.md) only if the current machine can build and run iOS projects.

## 2. Isolated Workspace & Showcase Harness

Clone into `<temp-capture-dir>/<id>` and install dependencies:

```powershell
git clone --depth 1 <repo-url> "<temp-capture-dir>\<id>"
cd "<temp-capture-dir>\<id>"
npm ci
```

Create a temporary `ShowcaseRoot.tsx` (in the temp clone only) that wraps 4 unmodified screens in the app's real providers (`SafeAreaProvider`, `GestureHandlerRootView`, theme/store providers) and switches screens via a simple dev state or deep-link/prop, with `LogBox.ignoreAllLogs()` to suppress yellow dev warnings:

```tsx
import React, { useState } from 'react';
import { LogBox, View, Pressable } from 'react-native';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { NavigationContainer } from '@react-navigation/native';

LogBox.ignoreAllLogs();

export default function ShowcaseRoot() {
  const [index, setIndex] = useState(0);
  const screens = [
    <HomeScreen key="1" />,
    <AnalyticsScreen key="2" />,
    <DetailScreen key="3" />,
    <SettingsScreen key="4" />,
  ];

  return (
    <SafeAreaProvider>
      <NavigationContainer>
        <View style={{ flex: 1 }}>
          {screens[index]}
          {/* Invisible 1px corner tap target to advance screens via adb input tap */}
          <Pressable
            onPress={() => setIndex((i) => (i + 1) % screens.length)}
            style={{ position: 'absolute', top: 0, right: 0, width: 24, height: 24, opacity: 0.01 }}
          />
        </View>
      </NavigationContainer>
    </SafeAreaProvider>
  );
}
```

Swap `index.js` (or `App.tsx` / `expo-router` entry) in the temp clone to render `ShowcaseRoot`.

## 3. Building & Running on Android Emulator

### Option A: Self-Contained Debug APK (No Metro Needed During Capture)

Bundle JS into Android assets once so the APK runs standalone without keeping Metro alive:

```powershell
# For Expo managed projects, generate the android/ folder first:
# npx expo prebuild --platform android --no-install

New-Item -ItemType Directory -Force -Path "android\app\src\main\assets" | Out-Null
npx react-native bundle --platform android --dev false --entry-file index.js --bundle-output android/app/src/main/assets/index.android.bundle --assets-dest android/app/src/main/res

cd android
.\gradlew.bat assembleDebug --no-daemon   # macOS/Linux: ./gradlew
.\gradlew.bat --stop
```

### Option B: Metro + `adb reverse`

If running with Metro in dev mode:

```powershell
$adb = "$env:ANDROID_HOME\platform-tools\adb.exe"   # macOS/Linux: adb
& $adb -s emulator-5554 reverse tcp:8081 tcp:8081
npx react-native start --port 8081
```

## 4. Capturing Screens via ADB

Reuse the emulator rules from [android-capture.md](./android-capture.md) (always capture to `/sdcard/cap.png` and `adb pull`, never redirect `exec-out` in PowerShell 5.1):

```powershell
$adb = "$env:ANDROID_HOME\platform-tools\adb.exe"   # macOS/Linux: adb
& $adb -s emulator-5554 install -r "android\app\build\outputs\apk\debug\app-debug.apk"
& $adb -s emulator-5554 shell am start -W -n "<applicationId>/.MainActivity"
Start-Sleep -Seconds 5

for ($i = 1; $i -le 4; $i++) {
  & $adb -s emulator-5554 shell screencap -p /sdcard/cap.png
  & $adb -s emulator-5554 pull /sdcard/cap.png "<temp-capture-dir>\<id>-caps\screen-$i.png"
  # Tap top-right hidden trigger (adjust X to device width - 10, e.g. 1070 on 1080p)
  & $adb -s emulator-5554 shell input tap 1070 10
  Start-Sleep -Seconds 2
}
```

## 5. Common React Native Failure Fixes

| Symptom | Root Cause | Fix (temp clone only) |
|---|---|---|
| RedBox `Unable to load script` | Metro not running or port not reversed | Run `adb reverse tcp:8081 tcp:8081` or bundle `index.android.bundle` into `android/app/src/main/assets/` |
| YellowBox / LogBox banner at bottom of screenshot | Dev mode warnings enabled | Call `LogBox.ignoreAllLogs()` at top of `ShowcaseRoot.tsx` |
| `expo-router` redirects to login screen | Auth guard in `_layout.tsx` | Mock the auth context/hook in the temp clone to return a signed-in demo user (no real PII) |
| Blank white screen with Reanimated / Gesture Handler | Missing `GestureHandlerRootView` or Babel plugin | Keep `import 'react-native-gesture-handler'` at top of `index.js` and wrap root in `<GestureHandlerRootView style={{ flex: 1 }}>` |
| `java.lang.OutOfMemoryError` in Gradle | Hermes + CMake + Gradle on memory-constrained hosts | Add `org.gradle.jvmargs=-Xmx4g` and `reactNativeArchitectures=x86_64` (or `arm64-v8a` on Apple Silicon emulators) in temp `android/gradle.properties` |
| Vector icons (`react-native-vector-icons`) render as `[?]` | Font files not linked in standalone bundle | Ensure `apply from: "../../node_modules/react-native-vector-icons/fonts.gradle"` is present in `android/app/build.gradle` |
