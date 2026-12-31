---
name: capturing-project-screenshots
description: Use when adding a new project to a portfolio or extracting real app screens and core features into showcase screenshot PNGs from a GitHub repo, release APK, Android, Flutter, iOS (when buildable on the host), KMP, React Native, or web project, or PR capture.
---

# Capturing Project Screenshots

## The Iron Law

Every portfolio screenshot MUST be a genuine compiled render of the real app (or an authentic real-device capture from the repo/PRs). Violating the letter of this rule is violating the spirit.

**No exceptions:**
- Never synthesize HTML, CSS, SVG, Canvas, or AI-generated mockups to stand in for app UI.
- Never reuse marketing/concept art from `doc/images/` or README banners as app screenshots.
- Never invent screenshots for a platform that cannot compile locally (e.g., native Swift/UIKit/SwiftUI iOS on Windows or Linux) when zero authentic device captures exist in git history, releases, CI artifacts, or PRs — **STOP** and ask the user whether to leave media empty (`[]`) or supply real device captures.

## Core Feature Selection (4-Screen Recruiter Matrix)

Inspect the repo (`README`, navigation/routes, `@Preview` composables, SwiftUI `#Preview`s, widget screens, GitHub Releases, PRs) and pick **4 distinct, high-signal screens** proving engineering depth:

| Slot | Purpose | Good Examples |
|---|---|---|
| `1` | **Hero / Core Value** | Home feed, dashboard, primary timeline |
| `2` | **Signature Complexity** | Charts, AI plan preview, smart search, calendar streaks, KYC flow |
| `3` | **Key Transaction / Detail** | Meal/course details, cart, checkout summary, quiz, settings |
| `4` | **Theme / Polish Contrast** | Dark mode counterpart, onboarding flow, secondary user role |

## Capture Source Priority Ladder

Try sources in order; stop at the first authentic path that produces 4 clean screens:

1. **Pre-built Release APK / live web deployment** — Download via `gh release download --pattern "*.apk"` (or capture a live web app in the browser).
2. **Isolated temp source build outside the target repo** (`<temp-capture-dir>/<id>`) —
   - **Android**: Add a temporary exported `ShowcaseActivity` rendering real unmodified screens or `@Preview` composables with fake local state (no backend keys needed).
   - **Flutter**: Build once with `-t lib/showcase_main.dart` using a `PageView` of real unmodified screens/widgets and safe-area swipes (never rebuild 4 separate APKs).
   - **iOS (macOS + Xcode only)**: Only if the current machine can build and run iOS projects, add a temporary showcase switch/view and capture from the iOS Simulator via `xcrun simctl io booted screenshot`.
   - **KMP / Compose Multiplatform**: Reuse `ShowcaseActivity` on Android, or render screens offscreen via Compose Desktop `ImageComposeScene` when a Desktop JVM target exists.
   - **React Native / Expo**: Add a temp `ShowcaseRoot.tsx` wrapping 4 unmodified screens with `LogBox.ignoreAllLogs()` and build a single debug APK (standalone JS bundle or Metro + `adb reverse`), or capture Expo web if web is genuinely supported.
   - **Web (React, Next.js, Vue, Svelte, Vite, Astro)**: Run the local dev/preview server in the temp clone and capture real rendered views via Playwright (waiting for fonts, images, and hydration).
3. **Authentic real-device PR / issue captures** — Only genuine phone/simulator screenshots (never concept renders). Check for teammate PII (emails, phones, tokens); re-encode mislabeled JPEGs to true PNG.

Platform-specific runbooks:
- **Android (Emulator, ADB, `ShowcaseActivity`, PNG checks):** [references/android-capture.md](./references/android-capture.md)
- **Flutter (`lib/showcase_main.dart`, headless fixes, `PageView`):** [references/flutter-capture.md](./references/flutter-capture.md)
- **iOS (macOS + Xcode + Simulator — only if the host can build iOS):** [references/ios-capture.md](./references/ios-capture.md)
- **KMP / Compose Multiplatform (Android target, Desktop `ImageComposeScene`, Koin/Resources):** [references/kmp-capture.md](./references/kmp-capture.md)
- **React Native & Expo (Standalone bundle, Metro, LogBox, Reanimated):** [references/react-native-capture.md](./references/react-native-capture.md)
- **Web (Playwright, viewports, hydration, fonts, dark mode, API mocking):** [references/web-capture.md](./references/web-capture.md)

## Rationalization Table

| Excuse | Reality |
|---|---|
| "Recruiter call in 5 min — use `doc/images/` marketing art" | Marketing art is not compiled app UI. Defer media (`[]`) or capture a real build instead. |
| "Paid backend API key is missing" | Render real screens/previews via a temporary showcase entry point with deterministic local state. |
| "iOS won't build on this machine — mock it" | Check git history/PRs/CI artifacts first; if empty, STOP and ask the user for real device captures or `[]`. |
| "Skip visual inspection — PNG file size looks good" | Splash screens, ANR dialogs, and blank frames are valid PNGs > 19 KB. Inspect every PNG visually. |
| "Rebuild once per Flutter screen" | Wastes 4× RAM/time on memory-constrained hosts. Build one `PageView` APK and swipe inside the safe zone. |
| "Use `adb exec-out screencap -p > file.png`" | Windows PowerShell 5.1 `>` corrupts binary PNG bytes with UTF-16. Always write `/sdcard/cap.png` and `adb pull`. |

## Red Flags — STOP

- Designing HTML/SVG/AI mockups or touching `doc/images/` concept art
- Cloning target repos or storing APKs/build artifacts inside your portfolio repo
- Using a newer incompatible JDK (e.g., JDK 25) blindly instead of verifying the project's required JDK (commonly JDK 17 or 21)
- Launching a cold debug Compose APK without `cmd package compile -m speed-profile -f <pkg>`
- Calling `am start` for a second screen without `am force-stop <pkg>` first
- Running iOS build/simulator commands on a machine without macOS and Xcode
- Skipping visual inspection on any saved screenshot

## Mandatory Verification & Portfolio Wiring Checklist

- [ ] Visually inspect **every** saved PNG (via your image/file viewer) — reject splash screens, ANR dialogs, blank cards, `RenderFlex` overflow stripes, raw localization keys, black WebView/Mapbox boxes, or real PII (emails, phones, API keys).
- [ ] Run binary PNG check on `<output-dir>/<id>-1..4.png`: file exists, `> 20 KB`, valid 8-byte PNG signature (`89 50 4E 47 0D 0A 1A 0A`), expected orientation/dimensions confirmed.
- [ ] Teardown: stop Gradle daemons (`./gradlew --stop` / `.\gradlew.bat --stop`), shut down the emulator or simulator, stop any local dev server, and verify `git status` inside your portfolio repo contains zero temp clones or build artifacts.
- [ ] Record any plan/spec update required by your target repo's conventions before editing code or tests.
- [ ] **TDD Red → Green**:
  - Red: update your project data tests (count, IDs, metadata, PNG signature checks) and any downstream navigation/carousel count tests. Confirm expected failures.
  - Green: update your project data file and gallery markup (keep portrait screenshots uncropped with responsive aspect-preserving sizing).
- [ ] Verify: run the target repo's test suite, typecheck, and production build, then QA the rendered pages in both light and dark modes (all images loaded with `complete && naturalWidth > 0`, zero console or 404 errors).
