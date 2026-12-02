# Platform Support & Setup

## Targets

The `backdrop` module is a Kotlin Multiplatform library with these targets:

| Target | Source set | Notes |
|---|---|---|
| Android | `androidMain` | `minSdk = 21`, `compileSdk = 37` |
| Desktop (JVM) | `desktopMain` → `skikoMain` | |
| iOS (arm64 + simulator) | `iosMain` → `skikoMain` | |
| JS (browser) | `jsMain` → `skikoMain` | |
| Wasm (browser) | `wasmJsMain` → `skikoMain` | |

`skikoMain` is an intermediate source set that `desktopMain`, `iosMain`, `jsMain` and
`wasmJsMain` all depend on. Platform-specific code lives in `androidMain` and `skikoMain`.

## Capability matrix

| Capability | Android | Skiko (desktop / iOS / JS / Wasm) |
|---|---|---|
| `RenderEffect` (blur, color filter) | API ≥ 31 | supported |
| `RuntimeShader` (lens, shader highlights) | API ≥ 33 | supported |
| `Paint.blur` mask filter | API ≥ 31 | supported |
| `HighlightStyle.Default` / `Ambient` | API ≥ 33 | supported |
| `HighlightStyle.Plain` | API ≥ 31 | supported |
| `InnerShadow` (needs render effect) | API ≥ 31 | supported |
| `Shadow` (external) | all | all |

On Android below 31, `isRenderEffectSupported()` is `false` and **every** backdrop effect is
skipped — you still get the plain backdrop copy, just without distortion.

## Dependency setup

```kotlin
// build.gradle.kts of the consuming module
kotlin {
    sourceSets {
        val commonMain by getting {
            dependencies {
                implementation("io.github.kyant0:backdrop:2.0.1")
                implementation("io.github.kyant0:shapes:1.2.1")
            }
        }
    }
}
```

Version catalog form:

```toml
[versions]
backdrop = "2.0.1"
kyantShapes = "1.2.1"

[libraries]
backdrop = { group = "io.github.kyant0", name = "backdrop", version.ref = "backdrop" }
kyant-shapes = { group = "io.github.kyant0", name = "shapes", version.ref = "kyantShapes" }
```

## Compose Multiplatform version

This repository builds against:

| Component | Version |
|---|---|
| Kotlin | 2.4.10 |
| Compose Multiplatform | 1.12.0 |
| AGP | 9.3.2 |
| `com.android.kotlin.multiplatform.library` | 9.3.2 |

`compileSdk` / `buildToolsVersion` are `37` / `37.0.0`.

The library uses `androidx.compose.ui.graphics.layer.GraphicsLayer` and the modern
Modifier-Node API (`LayoutModifierNode`, `DrawModifierNode`, `GlobalPositionAwareModifierNode`,
`ObserverModifierNode`), so it needs a reasonably recent Compose.

## Android specifics

The Android app module in this repository:

- `minSdk = 23`, `targetSdk = 37` for the catalog app (the library itself is `minSdk = 21`).
- `WindowCompat.setDecorFitsSystemWindows(window, false)` — edge-to-edge is required for the
  glass to extend under the system bars.
- `android:enableOnBackInvokedCallback = "true"`.

Runtime shader support is checked with `Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU`
(33); render effect support with `>= Build.VERSION_CODES.S` (31).

## Skiko specifics

On Skiko, `isRenderEffectSupported()` and `isRuntimeShaderSupported()` are both `true`
unconditionally.

- `RuntimeShader` wraps `org.jetbrains.skia.RuntimeShaderBuilder`.
- `setColorUniform` converts the Compose color to sRGB and premultiplies by alpha, because
  Skia's `uniform` takes separate channels.
- `setIntUniform` with an `IntArray` throws `UnsupportedOperationException` on Skiko — only
  the scalar overloads work.
- `Paint.blur` uses `MaskFilter.makeBlur(FilterBlurMode.NORMAL, radius)`.
- `RenderEffect.chain` maps to Skia's `ImageFilter.makeCompose`.

## Building the catalog app

```bash
./gradlew :app:run                 # desktop application
./gradlew :app:compileKotlinDesktop
./gradlew :androidApp:assembleRelease
./gradlew :androidApp:installRelease
```

The desktop entry point is `com.kyant.backdrop.catalog.MainKt`; the Android entry point is
`com.kyant.backdrop.catalog.MainActivity`. iOS goes through `Main_iosKt.MainViewController()`
from the `shared` framework.

## Publishing

The library is published to Maven Central with the
`com.vanniktech.maven.publish` plugin, coordinates `io.github.kyant0:backdrop`, version
`2.0.1`.
