# Troubleshooting

## The effect does nothing at all

**Cause A — the backdrop source was never recorded.**
A `LayerBackdrop` only holds content if something was drawn into it. Either
`Modifier.layerBackdrop(backdrop)` was never applied to the content behind, or
`exportedBackdrop` was not set on the producing `drawBackdrop`.

Fix: make sure exactly one producer records the layer, and the consumer references the same
instance.

```kotlin
val backdrop = rememberLayerBackdrop()   // one instance, shared
Image(painter, null, Modifier.layerBackdrop(backdrop).fillMaxSize())
// ... later
.drawBackdrop(backdrop = backdrop, ...)
```

**Cause B — unsupported platform.**
Below Android 12 `isRenderEffectSupported()` is `false` and every effect is skipped. Below
Android 13, `lens` and shader-based highlights are skipped. Check with the platform guards.

**Cause C — the effects block produced nothing.**
`blur` and `lens` are no-ops when their radius/amount is `<= 0f`. A common mistake is passing
a dp value directly (`blur(4f)`) where pixels are expected — that is a 4-pixel blur, nearly
invisible. Use `blur(4f.dp.toPx())`.

## Transparent pixels inside the glass

**Cause** — the recorded layer only covers part of the area the glass draws. Anything the
recorded content does not cover is transparent in the copy.

**Fix** — paint a solid background into the backdrop before the content:

```kotlin
val backdrop = rememberLayerBackdrop {
    drawRect(Color.White)   // fill first
    drawContent()
}
```

## Crash: `Fatal signal 11 (SIGSEGV)` in the RenderThread

**Cause** — a `layerBackdrop` draw loop. A composable records into a layer, and while recording
it draws that same layer back. The renderer recurses until it faults.

```kotlin
// BROKEN — infinite loop
Column(Modifier.layerBackdrop(sheetBackdrop).drawBackdrop()) {
    Box(Modifier.drawBackdrop(backdrop = sheetBackdrop))
}
```

**Fix** — use `exportedBackdrop` on the outer `drawBackdrop`. It records the drawn result
*without* re-drawing the content, breaking the cycle.

```kotlin
Column(Modifier.drawBackdrop(backdrop = backdrop, exportedBackdrop = sheetBackdrop)) {
    Box(Modifier.drawBackdrop(backdrop = sheetBackdrop))
}
```

## Crash: `UnsupportedOperationException` — "Only RoundedRectangularShape or CornerBasedShape is supported in lens effects."

**Cause** — `lens` was given a shape it cannot derive corner radii from. `CircleShape` and
`RectangleShape` are not supported.

**Fix** — use `RoundedCornerShape(...)` (a `CornerBasedShape`) or the shapes library's
`Capsule` / `RoundedRectangle` / `UnevenRoundedRectangle` / `Rectangle`.

## The backdrop detaches or misaligns when the glass is scaled

**Cause** — the scale was applied with a separate `Modifier.graphicsLayer`, which scales the
backdrop copy along with the content. The backdrop must stay locked to the world.

**Fix** — move the transform into the `layerBlock` parameter of `drawBackdrop`. The library
then applies the inverse transform to the backdrop automatically.

```kotlin
.drawBackdrop(
    backdrop = backdrop,
    shape = { ... },
    effects = { ... },
    layerBlock = {
        val scale = lerp(1f, maxScale, progress)
        scaleX = scale
        scaleY = scale
    }
)
```

## The backdrop is offset from the content it sits on

**Cause** — an outer transformation on an ancestor. The library falls back to a window-position
difference when it cannot compute the local offset, which can be off by the ancestor's
transform.

**Fix** — avoid scaling/rotating ancestors of the glass, or move that transform into
`layerBlock`.

## The glass looks flat, not glassy

**Cause** — missing the color-grade step, or no surface tint.

**Fix** — add `vibrancy()` (or `colorControls(saturation = 1.5f)`) *before* `blur`, and add an
`onDrawSurface` tint for readability:

```kotlin
effects = {
    vibrancy()
    blur(4f.dp.toPx())
    lens(16f.dp.toPx(), 32f.dp.toPx())
},
onDrawSurface = { drawRect(Color.White.copy(alpha = 0.5f)) }
```

## The refraction breaks at the corners

**Cause** — `refractionHeight` exceeds the shape's smallest corner radius. The SDF band then
overlaps itself near the corners.

**Fix** — reduce `refractionHeight`, or increase the corner radius.

## The blur is cut off at the shape's edge

**Cause** — not enough `padding` around the shape for the blur kernel to sample. `lens` reduces
`padding` by `refractionHeight`, so running `lens` before `blur` can starve the blur.

**Fix** — keep the canonical order (color filter → blur → lens) and, if needed, lower
`refractionHeight` or raise the corner radius.

## The chromatic aberration looks like a rendering bug

**Cause** — the prismatic fringe is strong. It is intended for small controls.

**Fix** — reduce or remove `chromaticAberration = true` on large surfaces; keep it on slider
thumbs, toggle knobs and small icon buttons.

## The glass does not animate when I change a value

**Cause** — the value was read outside the effects block, or the effects block is not observed.

The library observes reads inside the `effects { }` block and re-applies when they change. Read
the animated value **inside** the block, inside `highlight = { ... }`, `shadow = { ... }`,
`innerShadow = { ... }` or `layerBlock = { ... }`.

```kotlin
effects = {
    val progress = animation.value      // ← read here, not outside
    blur(8f.dp.toPx() * (1f - progress))
}
```

## Text over the glass is unreadable

**Cause** — the backdrop is too busy behind the text.

**Fix** — in order of preference:
1. Add `onDrawSurface` with a translucent fill.
2. Increase the blur radius.
3. Use `colorControls(brightness = ..., contrast = ...)` to push the backdrop away from the
   text's luminance.
4. Use the adaptive-luminance recipe (`references/recipes.md`).

## Nothing renders on desktop

**Cause** — Skiko requires a GPU-backed surface; some headless/CI environments have none.

**Fix** — test on Android or a machine with a working GL/Vulkan context. The library itself is
platform-agnostic.

## Compile error: `Unresolved reference 'createBlurEffect'` (or other Android-only RenderEffect APIs)

**Cause** — you used a platform `RenderEffect` factory in `commonMain`.
`android.graphics.RenderEffect.createBlurEffect(...)` exists only on Android.

**Fix** — use the Compose multiplatform subclasses:

```kotlin
import androidx.compose.ui.graphics.BlurEffect
import androidx.compose.ui.graphics.TileMode

effect(BlurEffect(null, 4f, 4f, TileMode.Clamp))
```

## The ripple is invisible or the wrong color on glass

**Cause** — the platform's default ripple is drawn under the glass copy.

**Fix** — supply a themed `IndicationNodeFactory` (see `assets/glass-ui/Ripple.kt`) via
`LocalIndication`, and pass `interactionSource = null, indication = null` to `clickable` when
the component draws its own feedback (as `LiquidButton` does).
