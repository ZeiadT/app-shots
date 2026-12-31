# KMP (Kotlin Multiplatform / Compose Multiplatform) Capture Runbook

Exact patterns and troubleshooting for capturing genuine compiled screenshots from Kotlin Multiplatform (KMP) and Compose Multiplatform (CMP) projects.

## 1. Choose the Fastest Authentic Target

KMP projects often ship multiple targets. Pick the cleanest one that compiles on your host:

1. **Android target (`androidApp` or `composeApp/src/androidMain`)** — Best for mobile-first UI (status bar, Material3, native navigation). Reuse the Android emulator + `ShowcaseActivity` workflow in [android-capture.md](./android-capture.md).
2. **Desktop JVM target (`desktopMain` / `jvmMain`)** — Fastest on Windows/macOS/Linux when you want zero emulator overhead. Render unmodified `@Composable` screens offscreen with Compose Desktop's `ImageComposeScene` directly to PNG, or run `./gradlew :composeApp:run`.
3. **Web target (`wasmJsMain` / `jsMain`)** — Run `./gradlew :composeApp:wasmJsBrowserDevelopmentRun` and capture via Playwright (see [web-capture.md](./web-capture.md)).
4. **iOS target (`iosMain` / `iosApp`)** — Only on a macOS host with Xcode and an iOS Simulator available; see [ios-capture.md](./ios-capture.md).

## 2. Android Target (`composeApp` / `androidApp`)

- Pin `JAVA_HOME` to a compatible JDK (commonly JDK 17 or 21) and keep the clone in `<temp-capture-dir>/<id>`.
- Add a temp-clone `ShowcaseActivity` in `androidMain` (`android:exported="true"`) that calls the shared `commonMain` composables directly with deterministic fake state:

```kotlin
class ShowcaseActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val screen = intent.getStringExtra("screen") ?: "home"
        setContent {
            AppTheme(darkTheme = screen == "dark") {
                when (screen) {
                    "home" -> HomeScreen(state = FakeShowcaseData.home)
                    "analytics" -> AnalyticsScreen(state = FakeShowcaseData.analytics)
                    "detail" -> DetailScreen(state = FakeShowcaseData.detail)
                    "dark" -> HomeScreen(state = FakeShowcaseData.home)
                }
            }
        }
    }
}
```

- Build with `--no-daemon`, stop Gradle immediately after, AOT-compile with `cmd package compile -m speed-profile -f <pkg>`, and capture each screen with `am force-stop` between launches:

```powershell
cd "<temp-capture-dir>\<id>"
.\gradlew.bat :composeApp:assembleDebug --no-daemon   # macOS/Linux: ./gradlew
.\gradlew.bat --stop
```

## 3. Desktop JVM Offscreen Capture (`ImageComposeScene`)

When the project includes a `jvm` / `desktop` target, you can render real compiled Compose Multiplatform screens to exact-resolution PNGs without starting an emulator:

```kotlin
// In temp clone: composeApp/src/desktopMain/kotlin/ShowcaseCapture.kt
import androidx.compose.ui.ImageComposeScene
import androidx.compose.ui.unit.Density
import java.io.File

fun main() {
    val outDir = File("<temp-capture-dir>/kmp-caps").apply { mkdirs() }
    val screens = mapOf(
        "1" to @Composable { HomeScreen(FakeShowcaseData.home) },
        "2" to @Composable { AnalyticsScreen(FakeShowcaseData.analytics) },
        "3" to @Composable { DetailScreen(FakeShowcaseData.detail) },
        "4" to @Composable { AppTheme(darkTheme = true) { HomeScreen(FakeShowcaseData.home) } }
    )

    screens.forEach { (key, content) ->
        val scene = ImageComposeScene(
            width = 1080,
            height = 2400,
            density = Density(2.75f),
            content = content
        )
        // Advance frames so animations/layout settle
        scene.render(nanoTime = 0L)
        val image = scene.render(nanoTime = 1_000_000_000L)
        val pngBytes = image.encodeToData()?.bytes ?: error("PNG encode failed for $key")
        File(outDir, "screen-$key.png").writeBytes(pngBytes)
        scene.close()
    }
}
```

## 4. Common KMP Failure Fixes

| Symptom | Root Cause | Fix (temp clone only) |
|---|---|---|
| `MissingResourceException` for `Res.drawable` / `Res.string` | Compose Resources task did not run or resources accessed before init | Run `:composeApp:generateComposeResClass` / build via Gradle (`assembleDebug` or `desktopRun`) rather than standalone `kotlinc` |
| Koin `NoBeanDefFoundException` on launch | `startKoin` bypassed by `ShowcaseActivity` | Call `startKoin { modules(fakeShowcaseModule) }` once in `ShowcaseActivity` (guard with `GlobalContext.getOrNull() == null`) |
| `expect`/`actual` SQLDelight or Ktor crash | Native driver or live backend missing | Bind in-memory fake repositories in the temp showcase DI module instead of hitting live network/DB |
| iOS-only `iosMain` project on a non-macOS host | Xcode / Swift toolchain unavailable | Check GitHub Releases, PRs, and CI artifacts for real device captures; if none exist, **STOP** and ask the user |
| Out-of-memory during Kotlin/Gradle build | Multiple daemons or parallel tasks on memory-constrained hosts | Pass `--no-daemon -Dorg.gradle.jvmargs="-Xmx4g"` and stop Gradle after the build |
