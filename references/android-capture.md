# Android Headless Capture Runbook

Exact commands and known failure fixes for capturing genuine compiled Android app screenshots on an emulator (with Windows PowerShell 5.1 notes where relevant).

## 1. Environment & Isolated Workspace

Always clone outside your target/portfolio repo and pin a JDK version compatible with the project's Gradle/AGP version (commonly JDK 17 or 21; avoid newer JDKs like JDK 25 on older AGP setups):

```powershell
# Windows PowerShell (use export on macOS/Linux)
$env:JAVA_HOME = "<path-to-jdk-21>"
$env:ANDROID_HOME = "<android-sdk-path>"
$env:ANDROID_SDK_ROOT = "<android-sdk-path>"

New-Item -ItemType Directory -Force -Path "<temp-capture-dir>" | Out-Null
git clone --depth 1 <repo-url> "<temp-capture-dir>\<id>"
```

- Write `local.properties` with **forward slashes** (escaped backslashes break javac paths on Windows):
  ```properties
  sdk.dir=<android-sdk-path-with-forward-slashes>
  ```
- Add placeholder keys in `local.properties` or a dummy `google-services.json` inside the temp clone only if the build requires Firebase/API config.
- Sanitize any PII in showcase mock data (use placeholder phones like `+1 555 010 0000`, fake emails, and synthetic tokens).

## 2. Memory Hygiene (16 GB Hosts)

- Run **one** Gradle build at a time (never run multiple Gradle builds concurrently alongside an emulator).
- Stop each project's Gradle daemon immediately after its build finishes:
  ```powershell
  .\gradlew.bat --stop   # macOS/Linux: ./gradlew --stop
  ```
- Pass `--no-daemon` for subsequent Gradle builds so daemons do not stay resident.

## 3. Emulator & ADB Rules

Start a headless AVD (replace `<avd-name>` with a local AVD from `emulator -list-avds`):

```powershell
$env:ANDROID_HOME = "<android-sdk-path>"
$env:ANDROID_SDK_ROOT = "<android-sdk-path>"
& "$env:ANDROID_HOME\emulator\emulator.exe" -avd <avd-name> -no-audio -no-boot-anim -no-snapshot-load -gpu auto -no-window
```

**Critical rules:**
- Start every separate PowerShell `adb` invocation with daemon reconnect (avoids transient `device offline`):
  ```powershell
  $adb = "$env:ANDROID_HOME\platform-tools\adb.exe"   # macOS/Linux: adb
  & $adb start-server | Out-Null
  & $adb -s emulator-5554 wait-for-device
  ```
- **Never** run `adb exec-out screencap -p > file.png` in Windows PowerShell 5.1 (`>` encodes UTF-16 and corrupts PNG bytes). Always capture on-device and `adb pull`:
  ```powershell
  & $adb -s emulator-5554 shell screencap -p /sdcard/cap.png
  & $adb -s emulator-5554 pull /sdcard/cap.png "<dest>.png"
  ```
- **Never** enable Android System UI Demo Mode (`sysui_demo`) if it overlaps status bar icons on your API level.
- **Headless GL caveats**: Mapbox views and embedded YouTube WebViews often render solid black/white under headless software GL. Scroll past them or capture alternative core screens.

## 4. Android Capture Pattern (`ShowcaseActivity`)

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
  & $adb -s emulator-5554 pull /sdcard/cap.png "<temp-capture-dir>\<id>-caps\$s.png"
}
```

## 5. Re-Encode Mislabeled JPEGs & Verify PNGs

Some GitHub PR screenshots carry JPEG bytes (`FF D8 FF E0`) with a `.png` extension. Re-encode cleanly to true PNG:

```powershell
Add-Type -AssemblyName System.Drawing
$p = "<output-dir>\<name>.png"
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
Get-ChildItem "<output-dir>\<id>-*.png" | ForEach-Object {
  $hdr = ([System.IO.File]::ReadAllBytes($_.FullName)[0..7] | ForEach-Object { $_.ToString('X2') }) -join ' '
  $img = [System.Drawing.Image]::FromFile($_.FullName)
  $ok = ($_.Length -gt 20480) -and ($hdr -eq $sig)
  [PSCustomObject]@{ Name=$_.Name; Bytes=$_.Length; Dims="$($img.Width)x$($img.Height)"; Valid=$ok }
  $img.Dispose()
} | Format-Table -AutoSize
```

## 6. Teardown

```powershell
& $adb -s emulator-5554 emu kill
git -C "<portfolio-repo>" status -s
```
