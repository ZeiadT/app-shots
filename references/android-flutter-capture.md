# Android & Flutter Headless Capture Runbook (Windows PowerShell 5.1)

Exact commands and known failure fixes for capturing genuine compiled app screenshots on a 16 GB Windows host.

## 1. Environment & Isolated Workspace

Always clone outside the portfolio repo and pin JDK 21 (avoid `jdk-25` on older AGP/Gradle):

```powershell
$env:JAVA_HOME = "C:\Users\Zeiad\.jdks\openjdk-21.0.2"
$env:ANDROID_HOME = "D:\AndroidSdk"
$env:ANDROID_SDK_ROOT = "D:\AndroidSdk"

New-Item -ItemType Directory -Force -Path "D:\Temp\portfolio-capture" | Out-Null
git clone --depth 1 <repo-url> "D:\Temp\portfolio-capture\<id>"
```

- Write `local.properties` with **forward slashes** (escaped backslashes break javac paths):
  ```properties
  sdk.dir=D:/AndroidSdk
  ```
- Add placeholder keys in `local.properties` or a dummy `google-services.json` inside the temp clone only if the build requires Firebase/API config.
- Sanitize any PII in showcase mock data (use placeholder phone like `+20 100 000 0000`, fake emails).

## 2. 16 GB RAM Hygiene

- Run **one** Gradle build at a time (never two concurrently alongside the emulator).
- Stop each project's Gradle daemon immediately after its build finishes:
  ```powershell
  .\gradlew.bat --stop
  ```
- Pass `--no-daemon` for subsequent Gradle builds so daemons do not stay resident.

## 3. Emulator & ADB Rules

Start headless Pixel 7 API 35 AVD (`portfolio_pixel`):

```powershell
$env:ANDROID_HOME = "D:\AndroidSdk"
$env:ANDROID_SDK_ROOT = "D:\AndroidSdk"
& "D:\AndroidSdk\emulator\emulator.exe" -avd portfolio_pixel -no-audio -no-boot-anim -no-snapshot-load -gpu auto -no-window
```

**Critical rules:**
- Start every separate PowerShell `adb` invocation with daemon reconnect (avoids transient `device offline`):
  ```powershell
  $adb = "D:\AndroidSdk\platform-tools\adb.exe"
  & $adb start-server | Out-Null
  & $adb -s emulator-5554 wait-for-device
  ```
- **Never** run `adb exec-out screencap -p > file.png` in PowerShell 5.1 (`>` encodes UTF-16 and corrupts PNG bytes). Always capture on-device and `adb pull`:
  ```powershell
  & $adb -s emulator-5554 shell screencap -p /sdcard/cap.png
  & $adb -s emulator-5554 pull /sdcard/cap.png "<dest>.png"
  ```
- **Never** enable Android System UI Demo Mode (`sysui_demo`) — it overlaps status bar icons.
- **Headless GL caveats**: Mapbox views and embedded YouTube WebViews render solid black/white under headless software GL. Scroll past them or capture alternative core screens.

## 4. Android / KMP Capture Pattern (`ShowcaseActivity`)

When no Release APK exists (or backend keys are missing), add a temp-clone `ShowcaseActivity` (`android:exported="true"`) rendering real unmodified `@Preview` composables (make `private` preview functions `public` in the temp clone only) or screens with static local state, switched via `--es screen <key>`.

**Always AOT-compile before launching** to eliminate cold-start ANR dialogs (`App isn't responding`) on debug Compose APKs:

```powershell
& $adb -s emulator-5554 install -r "<apk-path>"
& $adb -s emulator-5554 shell cmd package compile -m speed-profile -f <applicationId>

foreach ($s in @("screen1", "screen2", "screen3", "screen4")) {
  # force-stop ensures onCreate reads the new Intent extra every time
  & $adb -s emulator-5554 shell am force-stop <applicationId>
  Start-Sleep -Milliseconds 300
  & $adb -s emulator-5554 shell am start -W -n "<applicationId>/.ShowcaseActivity" --es screen $s
  # Wait 4-6s if Coil/Glide loads network images; 3s for local state
  Start-Sleep -Seconds 4
  & $adb -s emulator-5554 shell screencap -p /sdcard/cap.png
  & $adb -s emulator-5554 pull /sdcard/cap.png "D:\Temp\portfolio-capture\<id>-caps\$s.png"
}
```

## 5. Flutter Headless-Emulator Checklist (`lib/showcase_main.dart`)

Build **one** debug APK wrapping 4–5 unmodified screens/widgets in a `PageView` and swipe between them (never rebuild one APK per screen).

| Symptom | Root Cause | Fix (temp clone only) |
|---|---|---|
| Solid blank background (no error box) | Impeller Vulkan fails on headless emulator | Set `<meta-data android:name="io.flutter.embedding.android.EnableImpeller" android:value="false"/>` in `android/app/src/main/AndroidManifest.xml` |
| Missing `snake_case` translation keys | `EasyLocalization` not initialized | Add `await EasyLocalization.ensureInitialized()`, wrap `ShowcaseApp` with `EasyLocalization(...)` pointing at `assets/translations`, pass `locale`, `supportedLocales`, `localizationsDelegates` to `MaterialApp` |
| Blank body with zero logcat error | `Expanded` (e.g., `fl_chart` container) inside `SingleChildScrollView -> Column` | Wrap chart container in `SizedBox(height: 220.h, child: ...)`; keep data points inside chart axis bounds |
| Silent Dart layout failures | Errors swallowed | Add `FlutterError.onError = (d) { debugPrint('SHOWCASE_ERR: ${d.exceptionAsString()}'); };` before `runApp` |
| `Duplicate GlobalKey` (`_ThemedState`) | Nested `package:themed` `Themed(...)` widget | Never nest a second `Themed` widget inside the root `Themed` |
| `jlink.exe` failure on JDK 21 | AGP `< 8.2.1` bug with JDK 21 | Bump `com.android.application` to `"8.2.1"` in temp `android/settings.gradle` |
| `flutter_local_notifications` AAR error | Missing core library desugaring | Enable `coreLibraryDesugaringEnabled true` + `coreLibraryDesugaring 'com.android.tools:desugar_jdk_libs:2.0.4'` in temp `android/app/build.gradle` |
| Wrong APK path | Flutter outputs elsewhere | Install `build\app\outputs\flutter-apk\app-debug.apk` (not `app\build\outputs\apk\debug\`) |
| Swipe does not advance `PageView` | Edge swipe hit Android back-gesture zone | Swipe inside safe area: `adb shell input swipe 880 500 200 500 200` |
| Cold boot captures splash screen | Dart VM + translations take 25–45s | Poll `screencap` byte size in 5s intervals until size differs from splash and solid-background sizes |

Build command:

```powershell
cd "D:\Temp\portfolio-capture\<id>"
& "D:\flutter\bin\flutter.bat" build apk --debug -t lib/showcase_main.dart 2>&1
cd "D:\Temp\portfolio-capture\<id>\android"
.\gradlew.bat --stop
```

## 6. Re-Encode Mislabeled JPEGs & Verify PNGs

Some GitHub PR screenshots carry JPEG bytes (`FF D8 FF E0`) with a `.png` extension. Re-encode cleanly to true PNG:

```powershell
Add-Type -AssemblyName System.Drawing
$p = "d:\Projects\Portfolio\portfolio\public\assets\projects\<name>.png"
$tmp = "$p.tmp"
$src = [System.Drawing.Image]::FromFile($p)
$bmp = New-Object System.Drawing.Bitmap($src)
$src.Dispose()
$bmp.Save($tmp, [System.Drawing.Imaging.ImageFormat]::Png)
$bmp.Dispose()
Move-Item -Path $tmp -Destination $p -Force
```

Verify every saved PNG (`> 20 KB`, valid 8-byte PNG signature `89 50 4E 47 0D 0A 1A 0A`, dimensions):

```powershell
Add-Type -AssemblyName System.Drawing
$sig = "89 50 4E 47 0D 0A 1A 0A"
Get-ChildItem "d:\Projects\Portfolio\portfolio\public\assets\projects\<id>-*.png" | ForEach-Object {
  $hdr = ([System.IO.File]::ReadAllBytes($_.FullName)[0..7] | ForEach-Object { $_.ToString('X2') }) -join ' '
  $img = [System.Drawing.Image]::FromFile($_.FullName)
  $ok = ($_.Length -gt 20480) -and ($hdr -eq $sig)
  [PSCustomObject]@{ Name=$_.Name; Bytes=$_.Length; Dims="$($img.Width)x$($img.Height)"; Valid=$ok }
  $img.Dispose()
} | Format-Table -AutoSize
```

## 7. Teardown

```powershell
& "D:\AndroidSdk\platform-tools\adb.exe" -s emulator-5554 emu kill
git -C "d:\Projects\Portfolio" status -s
```
