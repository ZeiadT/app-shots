---
name: capturing-project-screenshots
description: Use when adding a new project to the portfolio or extracting real app screens and core features into showcase screenshot PNGs from a GitHub repo, release APK, Android, KMP, Flutter, React Native, or web project, or PR capture.
---

# Capturing Project Screenshots

## The Iron Law

Every portfolio screenshot MUST be a genuine compiled render of the real app (or an authentic real-device capture from the repo/PRs). Violating the letter of this rule is violating the spirit.

**No exceptions:**
- Never synthesize HTML, CSS, SVG, Canvas, or AI-generated mockups to stand in for app UI.
- Never reuse marketing/concept art from `doc/images/` or README banners as app screenshots.
- Never invent screenshots for a platform that cannot compile locally (e.g., native Swift/UIKit iOS on Windows) when zero authentic device captures exist in git history, releases, CI artifacts, or PRs — **STOP** and ask the user whether to leave media empty (`[]`) or supply real device captures.

## Core Feature Selection (4-Screen Recruiter Matrix)

Inspect the repo (`README`, navigation/routes, `@Preview` composables, widget screens, GitHub Releases, PRs) and pick **4 distinct, high-signal screens** proving engineering depth:

| Slot | Purpose | Good Examples |
|---|---|---|
| `1` | **Hero / Core Value** | Home feed, dashboard, primary timeline |
| `2` | **Signature Complexity** | Charts (`fl_chart`), AI plan preview, smart search, calendar streaks, KYC flow |
| `3` | **Key Transaction / Detail** | Meal/course details, cart, checkout summary, quiz, settings |
| `4` | **Theme / Polish Contrast** | Dark mode counterpart, onboarding flow, secondary user role |

## Capture Source Priority Ladder

Try sources in order; stop at the first authentic path that produces 4 clean screens:

1. **Pre-built Release APK / live web deployment** — Download via `gh release download --pattern "*.apk"` (or capture a live web app in the browser).
2. **Isolated temp source build outside the repo** (`D:\Temp\portfolio-capture\<id>`) —
   - **Android / KMP**: Add a temporary exported `ShowcaseActivity` rendering real unmodified screens or `@Preview` composables with fake local state (no backend keys needed). For KMP with a Desktop JVM target, you can also render screens offscreen via Compose Desktop `ImageComposeScene`.
   - **Flutter**: Build once with `-t lib/showcase_main.dart` using a `PageView` of real unmodified screens/widgets and safe-area swipes (never rebuild 4 separate APKs).
   - **React Native / Expo**: Add a temp `ShowcaseRoot.tsx` wrapping 4 unmodified screens with `LogBox.ignoreAllLogs()` and build a single debug APK (standalone JS bundle or Metro + `adb reverse`), or capture Expo web if web is genuinely supported.
   - **Web (React, Next.js, Vue, Svelte, Vite, Astro)**: Run the local dev/preview server in the temp clone and capture real rendered views via Playwright (waiting for fonts, images, and hydration).
3. **Authentic real-device PR / issue captures** — Only genuine phone/simulator screenshots (never concept renders). Check for teammate PII (emails, phones, tokens); re-encode mislabeled JPEGs to true PNG.

Platform-specific runbooks:
- **Android & Flutter (Windows PowerShell, Emulator, ADB, PNG checks):** [references/android-flutter-capture.md](./references/android-flutter-capture.md)
- **KMP / Compose Multiplatform (Android target, Desktop `ImageComposeScene`, Koin/Resources):** [references/kmp-capture.md](./references/kmp-capture.md)
- **React Native & Expo (Standalone bundle, Metro, LogBox, Reanimated):** [references/react-native-capture.md](./references/react-native-capture.md)
- **Web (Playwright, viewports, hydration, fonts, dark mode, API mocking):** [references/web-capture.md](./references/web-capture.md)

## Rationalization Table

| Excuse | Reality |
|---|---|
| "Recruiter call in 5 min — use `doc/images/` marketing art" | Marketing art is not compiled app UI. Defer media (`[]`) or capture a real build instead. |
| "Paid backend API key is missing" | Render real screens/previews via `ShowcaseActivity` / `showcase_main.dart` with deterministic local state. |
| "iOS won't build on Windows — mock it" | Check git history/PRs/CI artifacts first; if empty, STOP and ask the user for real device captures or `[]`. |
| "Skip `read_file` — PNG file size looks good" | Splash screens, ANR dialogs, and blank frames are valid PNGs > 19 KB. Inspect every PNG visually. |
| "Rebuild once per Flutter screen" | Wastes 4× RAM/time on 16 GB hosts. Build one `PageView` APK and swipe inside the safe zone. |
| "Use `adb exec-out screencap -p > file.png`" | PowerShell 5.1 `>` corrupts binary PNG bytes with UTF-16. Always write `/sdcard/cap.png` and `adb pull`. |

## Red Flags — STOP

- Designing HTML/SVG/AI mockups or touching `doc/images/` concept art
- Cloning target repos or storing APKs inside `d:\Projects\Portfolio`
- Using `jdk-25` blindly instead of checking the host's `openjdk-21.0.2`
- Launching a cold debug Compose APK without `cmd package compile -m speed-profile -f <pkg>`
- Calling `am start` for a second screen without `am force-stop <pkg>` first
- Skipping `read_file` visual inspection on any saved screenshot

## Mandatory Verification & Portfolio Wiring Checklist

- [ ] Visually inspect **every** saved PNG with `read_file` — reject splash screens, ANR dialogs, blank cards, `RenderFlex` stripes, raw localization keys, black WebView/Mapbox boxes, or real PII (emails, phones, API keys).
- [ ] Run binary PNG check on `portfolio/public/assets/projects/<id>-1..4.png`: file exists, `> 20 KB`, valid 8-byte PNG signature (`89 50 4E 47 0D 0A 1A 0A`), portrait dimensions confirmed.
- [ ] Teardown: run `.\gradlew.bat --stop`, kill emulator (`adb -s emulator-5554 emu kill`), verify `git status` inside `d:\Projects\Portfolio` contains zero temp clones/APKs.
- [ ] Update plan doc in `docs/plans/` **before** editing portfolio code or tests (`AGENTS.md`).
- [ ] **TDD Red → Green**:
  - Red: update `portfolio/src/data/__tests__/projects.test.ts` (count, IDs, accent map; PNG signature check already enforced), plus downstream count tests (`ProjectsSection.test.ts`, `CarouselGLEngine.test.ts`, `main-navigation.test.ts` if project count or order changed). Confirm expected failures via `npx.cmd vitest run`.
  - Green: update `portfolio/src/data/projects.ts` (keeping `ProjectDetailsPage.ts` uncropped portrait grid `grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 items-start` and `w-full h-auto block`).
- [ ] Verify: `npm.cmd test`, `npx.cmd tsc --noEmit`, `npm.cmd run build`, and live browser QA across Light & Dark modes (`complete && naturalWidth > 0`, zero console/404 errors).
