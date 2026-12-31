# Flutter Headless Capture Runbook

Exact commands and known failure fixes for capturing genuine compiled Flutter app screenshots on an Android emulator (with Windows PowerShell 5.1 notes where relevant).

> For iOS builds of a Flutter app, see [ios-capture.md](./ios-capture.md) — only if the current machine is macOS with Xcode and an iOS Simulator installed.

## 1. Environment & Isolated Workspace

Always clone outside your target/portfolio repo and ensure `flutter`, a compatible JDK (commonly JDK 17 or 21), and the Android SDK are configured:

```powershell
# Windows PowerShell (use export on macOS/Linux)
$env:JAVA_HOME = "<path-to-jdk-21>"
$env:ANDROID_HOME = "<android-sdk-path>"
$env:ANDROID_SDK_ROOT = "<android-sdk-path>"

New-Item -ItemType Directory -Force -Path "<temp-capture-dir>" | Out-Null
git clone --depth 1 <repo-url> "<temp-capture-dir>\<id>"
```

- Write `android/local.properties` with **forward slashes** on Windows:
  ```properties
  sdk.dir=<android-sdk-path-with-forward-slashes>
  ```
- Sanitize any PII in showcase mock data (use placeholder phones like `+1 555 010 0000`, fake emails, and synthetic tokens).

## 2. Single-APK `PageView` Strategy (`lib/showcase_main.dart`)

Build **one** debug APK wrapping 4–5 unmodified screens/widgets in a `PageView` and swipe between them (never rebuild one APK per screen — that wastes 4× RAM and time on memory-constrained hosts).

Build command:

```powershell
cd "<temp-capture-dir>\<id>"
flutter build apk --debug -t lib/showcase_main.dart 2>&1
cd "<temp-capture-dir>\<id>\android"
.\gradlew.bat --stop   # macOS/Linux: ./gradlew --stop
```

Install the output APK from `build/app/outputs/flutter-apk/app-debug.apk` (not `app/build/outputs/apk/debug/`) and capture with ADB:

```powershell
$adb = "$env:ANDROID_HOME\platform-tools\adb.exe"   # macOS/Linux: adb
& $adb start-server | Out-Null
& $adb -s emulator-5554 wait-for-device
& $adb -s emulator-5554 install -r "<temp-capture-dir>\<id>\build\app\outputs\flutter-apk\app-debug.apk"
& $adb -s emulator-5554 shell am start -W -n "<applicationId>/.MainActivity"

# Dart VM + translations can take 25-45s on cold boot; wait/poll until past splash screen
Start-Sleep -Seconds 30

for ($i = 1; $i -le 4; $i++) {
  & $adb -s emulator-5554 shell screencap -p /sdcard/cap.png
  & $adb -s emulator-5554 pull /sdcard/cap.png "<temp-capture-dir>\<id>-caps\screen-$i.png"
  if ($i -lt 4) {
    # Swipe inside safe area to avoid Android back-gesture edge zones
    & $adb -s emulator-5554 shell input swipe 880 500 200 500 200
    Start-Sleep -Seconds 2
  }
}
```

> **Windows PowerShell 5.1 caveat:** Never run `adb exec-out screencap -p > file.png` (`>` encodes UTF-16 and corrupts PNG bytes). Always write to `/sdcard/cap.png` and `adb pull`.

## 3. Flutter Headless-Emulator Troubleshooting Checklist

| Symptom | Root Cause | Fix (temp clone only) |
|---|---|---|
| Solid blank background (no error box) | Impeller Vulkan fails on headless emulator | Set `<meta-data android:name="io.flutter.embedding.android.EnableImpeller" android:value="false"/>` in `android/app/src/main/AndroidManifest.xml` |
| Missing `snake_case` translation keys | `EasyLocalization` not initialized | Add `await EasyLocalization.ensureInitialized()`, wrap `ShowcaseApp` with `EasyLocalization(...)` pointing at `assets/translations`, pass `locale`, `supportedLocales`, `localizationsDelegates` to `MaterialApp` |
| Blank body with zero logcat error | `Expanded` (e.g., `fl_chart` container) inside `SingleChildScrollView -> Column` | Wrap chart container in `SizedBox(height: 220.h, child: ...)`; keep data points inside chart axis bounds |
| Silent Dart layout failures | Errors swallowed | Add `FlutterError.onError = (d) { debugPrint('SHOWCASE_ERR: ${d.exceptionAsString()}'); };` before `runApp` |
| `Duplicate GlobalKey` (`_ThemedState`) | Nested `package:themed` `Themed(...)` widget | Never nest a second `Themed` widget inside the root `Themed` |
| `jlink.exe` failure on JDK 21 | AGP `< 8.2.1` bug with JDK 21 | Bump `com.android.application` to `"8.2.1"` in temp `android/settings.gradle` |
| `flutter_local_notifications` AAR error | Missing core library desugaring | Enable `coreLibraryDesugaringEnabled true` + `coreLibraryDesugaring 'com.android.tools:desugar_jdk_libs:2.0.4'` in temp `android/app/build.gradle` |
| Wrong APK path | Flutter outputs elsewhere | Install `build/app/outputs/flutter-apk/app-debug.apk` (not `app/build/outputs/apk/debug/`) |
| Swipe does not advance `PageView` | Edge swipe hit Android back-gesture zone | Swipe inside safe area: `adb shell input swipe 880 500 200 500 200` |
| Cold boot captures splash screen | Dart VM + translations take 25–45s | Poll `screencap` byte size in 5s intervals until size differs from splash and solid-background sizes |

## 4. Verify PNGs & Teardown

- Visually inspect every saved screenshot before copying it to `<output-dir>`. Reject splash screens, `RenderFlex` overflow stripes, blank charts, raw translation keys, or real PII.
- Confirm every file is `> 20 KB` with the valid 8-byte PNG signature (`89 50 4E 47 0D 0A 1A 0A`). See [android-capture.md](./android-capture.md#5-re-encode-mislabeled-jpegs--verify-pngs) for the verification snippet.
- Stop the Gradle daemon and shut down the emulator:
  ```powershell
  & $adb -s emulator-5554 emu kill
  git -C "<portfolio-repo>" status -s
  ```
