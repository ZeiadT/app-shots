# app-shots

An agent skill for extracting genuine, compiled app screenshots and core feature screens into showcase PNGs from a GitHub repository, release APK, Android, Flutter, iOS (when buildable on the host), KMP, React Native, or web project, or PR capture.

## Overview

This skill enforces strict authenticity rules for portfolio media:
- Every screenshot must be a genuine compiled render of the real app or an authentic real-device capture.
- No synthesized HTML, CSS, SVG, Canvas, or AI-generated mockups.
- Guides selection of 4 high-signal screens (Hero / Core Value, Signature Complexity, Key Transaction / Detail, Theme / Polish Contrast).
- Follows a capture source priority ladder: pre-built release APK/live web deployment → isolated temp source build → authentic real-device PR/issue captures.
- Includes a mandatory verification checklist covering visual inspection, binary PNG checks, teardown, and portfolio wiring.

## Repository Structure

```text
app-shots/
├── SKILL.md                          # Core skill instructions and workflow
└── references/
    ├── android-capture.md            # Android (Emulator, ADB, ShowcaseActivity, PNG verification)
    ├── flutter-capture.md            # Flutter (single PageView build, headless fixes, safe-area swipe)
    ├── ios-capture.md                # iOS (macOS + Xcode + Simulator — only if the host can build iOS)
    ├── kmp-capture.md                # Kotlin Multiplatform / Compose Multiplatform (Android & Desktop JVM)
    ├── react-native-capture.md       # React Native & Expo (standalone bundle, Metro, LogBox)
    └── web-capture.md                # Web apps (Playwright, viewports, hydration, dark mode)
```

## License

This project is licensed under the [MIT License](./LICENSE).
