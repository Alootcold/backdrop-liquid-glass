# Components

The library ships **no high-level components** — the catalog app in this repository contains
example components you are meant to copy and adapt. All of them live in
`assets/glass-ui/` in this skill.

## Component catalog

| Component | File | Core idea |
|---|---|---|
| `LiquidButton` | `components/LiquidButton.kt` | Press-scaling glass capsule with optional tint and surface color |
| `LiquidToggle` | `components/LiquidToggle.kt` | Switch whose knob refracts its own track through a scaled backdrop |
| `LiquidSlider` | `components/LiquidSlider.kt` | Slider whose thumb refracts both the page and the track |
| `LiquidBottomTabs` | `components/LiquidBottomTabs.kt` | Draggable tab bar with a moving, press-reactive glass indicator |
| `LiquidBottomTab` | `components/LiquidBottomTab.kt` | A single tab item, scaled by the parent's press progress |

## Supporting utilities

| File | Purpose |
|---|---|
| `utils/DampedDragAnimation.kt` | Spring-damped value with velocity tracking, press progress and scale |
| `utils/InteractiveHighlight.kt` | Radial highlight that follows the touch point (AGSL shader) |
| `utils/DragGestureInspector.kt` | `inspectDragGestures` — drag detection that exposes raw drag deltas |
| `utils/Coroutines.common.kt` / `.android.kt` / `.skiko.kt` | `awaitFrame()` expect/actual |
| `sdf/SdfShader.*.kt` | Refraction driven by an arbitrary SDF texture |
| `Ripple.kt` | Themed ripple `IndicationNodeFactory` (light/dark aware) |

## Installing them into a project

The assets are already repackaged under a neutral `glass.ui.*` namespace, so no import fixing is
needed — just copy the folders.

1. Copy the files you need from `assets/glass-ui/` into your project:
   - `components/` and `Ripple.kt` → `commonMain`
   - `utils/` → `commonMain`, with the `.android.kt` / `.skiko.kt` files going to `androidMain`
     and `skikoMain` respectively
   - `sdf/` → `commonMain` with the same split
2. Rename the `glass.ui` package to your own if you prefer.
3. Add the dependencies:

```kotlin
dependencies {
    implementation("io.github.kyant0:backdrop:2.0.1")
    implementation("io.github.kyant0:shapes:1.2.1")
}
```

4. Replace `com.kyant.shapes.Capsule` usages if you would rather use stock Compose shapes —
   `Capsule()` → `RoundedCornerShape(50)` works for `lens`, but loses the G2-continuous
   corners.

## `DampedDragAnimation`

The backbone of every interactive component. It exposes:

| Member | Meaning |
|---|---|
| `value` | Current animated value |
| `targetValue` | Where the animation is heading |
| `progress` | `value` normalized to `0f..1f` across `valueRange` |
| `pressProgress` | `0f` released → `1f` pressed, spring-animated |
| `scaleX` / `scaleY` | Spring-animated scale, `initialScale` → `pressedScale` |
| `velocity` | Normalized drag velocity, used for squash/stretch |
| `modifier` | Attach to the draggable composable |

Drive `pressProgress` into the effects block to make the glass react:

```kotlin
effects = {
    val progress = dampedDragAnimation.pressProgress
    blur(8f.dp.toPx() * (1f - progress))                       // less blur when pressed
    lens(10f.dp.toPx() * progress, 14f.dp.toPx() * progress,     // more refraction
         chromaticAberration = true)
}
```

And into `layerBlock` for scale, using velocity for squash:

```kotlin
layerBlock = {
    scaleX = dampedDragAnimation.scaleX
    scaleY = dampedDragAnimation.scaleY
    val velocity = dampedDragAnimation.velocity / 10f
    scaleX /= 1f - (velocity * 0.75f).fastCoerceIn(-0.2f, 0.2f)
    scaleY *= 1f - (velocity * 0.25f).fastCoerceIn(-0.2f, 0.2f)
}
```

## `InteractiveHighlight`

Tracks the finger and draws a radial glow that follows it.

```kotlin
val interactiveHighlight = remember(animationScope) {
    InteractiveHighlight(animationScope)
}

Row(
    Modifier
        .drawBackdrop(/* ... */)
        .then(interactiveHighlight.modifier)      // draws the glow
        .then(interactiveHighlight.gestureModifier) // tracks the touch
)
```

`position` can be overridden to point the glow at something other than the finger — the
bottom-tabs component uses it to aim at the moving indicator.

## `LiquidBottomTabs` — how it works

Three stacked layers:

1. The **glass container** — a capsule with vibrancy, blur and lens.
2. The **tinted content layer** — the actual tab icons, drawn into a `LayerBackdrop` with
   `alpha = 0f` so it is invisible but recorded. A `ColorFilter.tint(accentColor)` gives the
   selected-tab look.
3. The **moving indicator** — a capsule that samples `rememberCombinedBackdrop(backdrop,
   tabsBackdrop)`, so it refracts both the page and the tab content it slides over.

The indicator's position is driven by `dampedDragAnimation.value` (a fractional tab index),
and its lens/highlight strength is driven by `pressProgress`.

## `LiquidButton`

```kotlin
LiquidButton(
    onClick = { /* ... */ },
    backdrop = backdrop,
    modifier = Modifier,
    isInteractive = true,
    tint = Color.Unspecified,
    surfaceColor = Color.Unspecified
) {
    BasicText("Label", style = TextStyle(Color.White, 15f.sp))
}
```

- `tint` — drawn with `BlendMode.Hue` then a 0.75-alpha pass, so the glass takes on the tint's
  hue while keeping the backdrop's luminance.
- `surfaceColor` — a flat translucent fill over the glass, for readability.
- `isInteractive = false` — disables the press scale and the custom highlight, and keeps the
  platform's default ripple.

The press effect in `LiquidButton`:

```kotlin
layerBlock = if (isInteractive) {
    {
        val progress = interactiveHighlight.pressProgress
        val scale = lerp(1f, 1f + 4f.dp.toPx() / size.height, progress)
        translationX = maxOffset * tanh(initialDerivative * offset.x / maxOffset)
        translationY = maxOffset * tanh(initialDerivative * offset.y / maxOffset)
        // plus velocity-driven anisotropic stretch
    }
} else null
```

The `tanh` term keeps the translation bounded, so a fast drag cannot fling the button off
screen.

## `SdfShader` — arbitrary shapes

`SdfShader` refracts along the edges of an arbitrary shape defined by an SDF texture (R channel
= signed distance, GB channel = normal, A = coverage). The texture must be authored with a
matching SDF/normal encoding.

- Android: `BitmapShader` via `setInputBuffer("sdfTex", ...)`.
- Skiko: `asSkikoBitmap().makeShader()` via `child("sdfTex", ...)`.

Use it when a rounded-rect lens is not enough — e.g. the clock face in the lock-screen demo.
