# Glass UI Assets

Drop-in Compose Multiplatform implementations of the liquid-glass components from the Backdrop
catalog app, repackaged under `glass.ui.*` so they drop into any project.

## Layout

```
glass-ui/
├── Ripple.kt                      package glass.ui          — themed ripple indication
├── components/
│   ├── LiquidButton.kt            package glass.ui.components
│   ├── LiquidToggle.kt            package glass.ui.components
│   ├── LiquidSlider.kt            package glass.ui.components
│   ├── LiquidBottomTabs.kt        package glass.ui.components
│   └── LiquidBottomTab.kt         package glass.ui.components
├── utils/
│   ├── DampedDragAnimation.kt     package glass.ui.utils
│   ├── InteractiveHighlight.kt    package glass.ui.utils
│   ├── DragGestureInspector.kt    package glass.ui.utils
│   ├── Coroutines.common.kt       package glass.ui.utils   — expect awaitFrame()
│   ├── Coroutines.android.kt      package glass.ui.utils   — actual
│   ├── Coroutines.skiko.kt        package glass.ui.utils   — actual
│   ├── Bitmap.common.kt           package glass.ui.utils   — expect ImageBitmap.scale()
│   ├── Bitmap.android.kt          package glass.ui.utils   — actual
│   └── Bitmap.skiko.kt            package glass.ui.utils   — actual
└── sdf/
    ├── SdfShader.common.kt        package glass.ui.sdf
    ├── SdfShader.android.kt       package glass.ui.sdf
    └── SdfShader.skiko.kt         package glass.ui.sdf
```

## Install

1. Copy the folders you need into your module's source sets, keeping the package directories
   aligned (Kotlin does not require it, but it keeps things readable):
   - `components/` and `Ripple.kt` → `commonMain/kotlin/glass/ui/...`
   - `utils/` → `commonMain/kotlin/glass/ui/utils/` (the `.android.kt` / `.skiko.kt` files
     belong in `androidMain` and in the `skikoMain` intermediate source set respectively)
   - `sdf/` → `commonMain/kotlin/glass/ui/sdf/` (same source-set split)

2. Add the dependencies:

```kotlin
dependencies {
    implementation("io.github.kyant0:backdrop:2.0.1")
    implementation("io.github.kyant0:shapes:1.2.1")
}
```

3. `Ripple.kt` additionally needs the Material ripple artifact:
   `implementation("org.jetbrains.compose.material:material-ripple:<version>")`.

## Notes

- `LiquidBottomTabs` uses `com.kyant.shapes.Capsule` and `LiquidBottomTab` reads
  `LocalLiquidBottomTabScale` from the same package — keep them together.
- `LiquidButton`, `LiquidToggle` and `LiquidSlider` use `com.kyant.shapes.Capsule` for the
  knob/button shape. Swap it for `RoundedCornerShape(...)` if you prefer stock Compose shapes;
  `lens` accepts both.
- `DampedDragAnimation` uses `awaitFrame()` from `utils/Coroutines.*` — keep those files.
- `SdfShader` expects an SDF texture: R = signed distance, GB = normal, A = coverage.
- The `Ripple.kt` file is derived from the Android Open Source Project (Apache-2.0). Keep its
  license header if you redistribute it.
