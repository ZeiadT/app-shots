# iOS Simulator Capture Runbook

> **IMPORTANT — Host Capability Requirement:** **Only use this runbook if the current machine is capable of building and running iOS projects** (macOS with Xcode, Command Line Tools, and an installed iOS Simulator runtime — plus CocoaPods or Swift Package Manager as required by the project).
>
> If you are on Windows, Linux, or a macOS machine without the required Xcode/simulator toolchain, **STOP**. Do **not** mock or synthesize iOS UI. Instead, check GitHub Releases, git history, CI artifacts, and PRs for authentic real-device/simulator screenshots, and if none exist, ask the user whether to leave media empty (`[]`) or supply real captures.

## 1. Preflight Check (Run First)

Verify the host can build and run iOS targets before cloning or editing anything:

```bash
uname -s                                    # Must print Darwin
xcodebuild -version                         # Must succeed with Xcode version
xcrun simctl list runtimes iOS --available  # Must list at least one available iOS runtime
xcrun simctl list devices available         # Pick a simulator name/UDID (e.g., iPhone 16)
```

If any command fails or no iOS runtime is available, **stop here** and fall back to authentic PR/release captures or ask the user.

## 2. Isolated Workspace & Showcase Harness

Clone outside your target/portfolio repo:

```bash
mkdir -p "<temp-capture-dir>"
git clone --depth 1 <repo-url> "<temp-capture-dir>/<id>"
cd "<temp-capture-dir>/<id>"
```

- **SwiftUI / UIKit**: Add a temporary launch-argument switch (e.g., `--showcase-screen hero|complexity|detail|dark`) in the temp clone's app entry point (`@main App` or `SceneDelegate`) that renders the real unmodified views/view controllers with deterministic fake local state (no backend keys or live user PII).
- **Flutter iOS**: Pass a temporary `-t lib/showcase_main.dart` with a `PageView` and run `flutter build ios --simulator --debug -t lib/showcase_main.dart`.
- **React Native / Expo iOS**: Use a temporary `ShowcaseRoot.tsx` (see [react-native-capture.md](./react-native-capture.md)) and build for the simulator with `npx react-native run-ios --simulator "<device>"` or `npx expo run:ios`.
- **KMP / Compose Multiplatform iOS**: Build the `iosSimulatorArm64` framework and launch the host Xcode project against your temporary showcase entry point.
- Sanitize any PII in mock data (use placeholder phones like `+1 555 010 0000`, fake emails, and synthetic tokens).

## 3. Build, Boot & Capture via `xcrun simctl`

Use an isolated `DerivedData` folder inside `<temp-capture-dir>` so cleanup is trivial:

```bash
DEVICE_NAME="<simulator-name>"              # e.g., iPhone 16
APP_SCHEME="<xcode-scheme>"
BUNDLE_ID="<bundle-identifier>"
OUT_DIR="<temp-capture-dir>/<id>-caps"
DERIVED_DATA="<temp-capture-dir>/<id>-derived"
mkdir -p "$OUT_DIR"

# 1. Boot the simulator
xcrun simctl boot "$DEVICE_NAME" 2>/dev/null || true
xcrun simctl bootstatus "$DEVICE_NAME" -b

# 2. Build for iOS Simulator (no Apple Developer signing required for simulator builds)
xcodebuild \
  -scheme "$APP_SCHEME" \
  -destination "platform=iOS Simulator,name=$DEVICE_NAME" \
  -derivedDataPath "$DERIVED_DATA" \
  -configuration Debug \
  CODE_SIGNING_ALLOWED=NO \
  build

# For CocoaPods projects, pass -workspace "<app>.xcworkspace" instead of relying on .xcodeproj

# 3. Install the built .app bundle
APP_PATH=$(find "$DERIVED_DATA/Build/Products/Debug-iphonesimulator" -maxdepth 1 -name "*.app" | head -n 1)
xcrun simctl install "$DEVICE_NAME" "$APP_PATH"

# 4. Capture 4 screens
for SCREEN in hero complexity detail dark; do
  if [ "$SCREEN" = "dark" ]; then
    xcrun simctl ui "$DEVICE_NAME" appearance dark
  else
    xcrun simctl ui "$DEVICE_NAME" appearance light
  fi

  xcrun simctl terminate "$DEVICE_NAME" "$BUNDLE_ID" 2>/dev/null || true
  xcrun simctl launch "$DEVICE_NAME" "$BUNDLE_ID" --showcase-screen "$SCREEN"
  sleep 4
  xcrun simctl io "$DEVICE_NAME" screenshot "$OUT_DIR/$SCREEN.png"
done
```

`xcrun simctl io <device> screenshot` writes a true PNG directly (no extra re-encoding needed).

## 4. Common iOS Capture Failure Fixes

| Symptom | Root Cause | Fix (temp clone only) |
|---|---|---|
| `No such module` for CocoaPods deps | Built `.xcodeproj` instead of `.xcworkspace`, or pods not installed | Run `pod install` (if `Podfile` exists) and pass `-workspace "<app>.xcworkspace"` to `xcodebuild` |
| Signing / provisioning profile error | Project forces device signing | Pass `CODE_SIGNING_ALLOWED=NO` and target `platform=iOS Simulator` |
| Wrong architecture on Apple Silicon | Legacy pod excludes `arm64` simulator | Build with Rosetta simulator destination or exclude/update `EXCLUDED_ARCHS` in the temp clone only |
| Launch screen or blank frame captured | App had not finished rendering | Increase wait delay (or poll file size/content) until past the launch screen |
| Auth/login wall blocks core screen | App checks Keychain/session on launch | Return a deterministic demo session in the temp clone's showcase harness (no real PII) |
| Missing `Info.plist` secrets crash | API key validation at startup | Supply placeholder non-functional strings in the temp clone only |

## 5. Verify PNGs & Teardown

- Visually inspect every saved PNG before copying it to `<output-dir>`. Reject launch screens, blank frames, truncated dynamic text, error alerts, or real PII.
- Confirm every file is `> 20 KB` with the valid 8-byte PNG signature (`89 50 4E 47 0D 0A 1A 0A`).
- Shut down the simulator and remove temporary build artifacts:

```bash
xcrun simctl shutdown "$DEVICE_NAME"
rm -rf "$DERIVED_DATA"
git -C "<portfolio-repo>" status -s
```
