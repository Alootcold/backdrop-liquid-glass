---
name: backdrop-liquid-glass
description: Build liquid glass UI in Compose Multiplatform with Backdrop — blur, lens refraction, vibrancy, highlights, glass components. Use when the user asks for liquid glass, frosted glass, glassmorphism, or backdrop blur in Compose/KMP code.
license: Apache-2.0
compatibility: Requires the Backdrop library (io.github.kyant0:backdrop) and Compose Multiplatform (verified against 1.12.0). Effects require Android 12+ (blur) or 13+ (lens); always available on Skiko targets.
metadata:
  author: Kyant0
  version: "2.0.1"
  source: https://github.com/Kyant0/AndroidLiquidGlass
---

# Backdrop Liquid Glass (Compose Multiplatform)

Backdrop is a Compose Multiplatform library that copies the content **behind** a composable
onto it, then applies real-time `RenderEffect`s (blur, refraction, color grading) so the result
reads as Apple-style liquid glass.

Maven coordinate: `io.github.kyant0:backdrop:2.0.1`. The `com.kyant.shapes` library
(`io.github.kyant0:shapes:1.2.1`) provides the G2-continuous rounded shapes it works with.

## The mental model

Three separate concerns. Keep them apart and the library becomes easy.

| Concern | Who owns it | API |
|---|---|---|
| **What is behind** (the source pixels) | `Backdrop` | `rememberLayerBackdrop`, `rememberCanvasBackdrop`, `rememberCombinedBackdrop`, `emptyBackdrop` |
| **How it is distorted** | `BackdropEffectScope` block | `blur`, `lens`, `colorFilter`, `colorControls`, `vibrancy`, `opacity`, `effect`, `runtimeShaderEffect` |
| **How it is finished** (edges, depth) | data classes | `Highlight`, `HighlightStyle`, `Shadow`, `InnerShadow` |

A `Backdrop` is a *source*. `Modifier.drawBackdrop` *consumes* a source, applies effects to the
copy, and draws the result clipped to a shape.

## Non-negotiable rules

These are the failure modes that produce silently-wrong output. Check them before writing code.

1. **Effect order is `color filter ⇒ blur ⇒ lens`.** Effects compose into a single chain;
   applying them out of order changes the result (blur after lens blurs the refracted edge,
   which destroys the glass look). The library's `chain` builds `outer(inner(source))`, so the
   *last* effect written is the outermost and runs first on the source pixels.

2. **A `Backdrop` source must be recorded before it can be drawn.** A `LayerBackdrop` is only
   populated by `Modifier.layerBackdrop(backdrop)` on the content behind, or by the
   `exportedBackdrop` parameter of `drawBackdrop`. A `LayerBackdrop` that was never recorded
   draws nothing → no glass.

3. **`lens` requires a corner-based shape.** Its shader needs per-corner radii. It accepts
   `RoundedRectangularShape` (`com.kyant.shapes`) and `CornerBasedShape` (Compose's
   `RoundedCornerShape`). Any other shape (e.g. `RectangleShape`, `CircleShape`) throws
   `UnsupportedOperationException` at draw time.

4. **Never nest `layerBackdrop` inside a `drawBackdrop` that draws the same layer.** That is a
   feedback loop and crashes with `SIGSEGV` in the RenderThread. To put glass on glass, pass
   `exportedBackdrop` to the outer `drawBackdrop` and use that exported layer as the inner
   source — it skips re-drawing the content.

5. **Transformations belong in `layerBlock`, not `graphicsLayer`.** `layerBlock` transforms the
   glass *content* while the backdrop stays fixed and gets an inverse transform. Putting
   `scale`/`rotation` in a separate `graphicsLayer` scales the backdrop too and it visibly
   detaches from what is behind.

6. **Effects are no-ops below the platform floor.** `RenderEffect` needs Android 12 (API 31),
   `RuntimeShader` (lens, most highlights) needs Android 13 (API 33). Guard with
   `isRenderEffectSupported()` / `isRuntimeShaderSupported()` when targeting older devices.
   On Skiko (desktop/iOS/JS/Wasm) both are always supported.

7. **Units.** `blur` radius and `lens` amounts are **pixels**, not dp. Convert with
   `12f.dp.toPx()` inside the effects block. `Highlight.width`/`blurRadius`, `Shadow.radius`,
   `InnerShadow.radius` are **dp**.

8. **Stay multiplatform.** Use Compose's `RenderEffect` subclasses
   (`androidx.compose.ui.graphics.BlurEffect`), not `android.graphics.RenderEffect` factories
   — the latter do not resolve in `commonMain`.

## Minimal correct example

```kotlin
Box(Modifier.fillMaxSize()) {
    // 1. Record the background as a backdrop source.
    val backdrop = rememberLayerBackdrop {
        drawRect(Color.White)   // fill first so nothing is transparent
        drawContent()
    }

    Image(
        painter = painterResource(Res.drawable.wallpaper),
        contentDescription = null,
        modifier = Modifier.layerBackdrop(backdrop).fillMaxSize()
    )

    // 2. Draw glass over it.
    Box(
        Modifier
            .align(Alignment.BottomCenter)
            .drawBackdrop(
                backdrop = backdrop,
                shape = { RoundedCornerShape(28f.dp) },
                effects = {
                    vibrancy()                          // 1. color filter
                    blur(4f.dp.toPx())                  // 2. blur
                    lens(16f.dp.toPx(), 32f.dp.toPx())  // 3. lens
                },
                onDrawSurface = { drawRect(Color.White.copy(alpha = 0.5f)) }
            )
            .height(64f.dp)
            .fillMaxWidth()
    )
}
```

Imports: `com.kyant.backdrop.backdrops.layerBackdrop`,
`com.kyant.backdrop.backdrops.rememberLayerBackdrop`, `com.kyant.backdrop.drawBackdrop`,
`com.kyant.backdrop.effects.blur`, `com.kyant.backdrop.effects.lens`,
`com.kyant.backdrop.effects.vibrancy`.

## Choosing a backdrop source

| Need | Use |
|---|---|
| Sample a real UI subtree (image, screen content) | `rememberLayerBackdrop()` + `Modifier.layerBackdrop(backdrop)` |
| Sample something drawn by hand | `rememberCanvasBackdrop { drawRect(...) }` |
| Sample several sources at once | `rememberCombinedBackdrop(a, b)` / `(a, b, c)` / `(vararg)` |
| Nothing behind | `emptyBackdrop()` |
| Glass on glass | `exportedBackdrop` of the outer `drawBackdrop` |

`rememberCombinedBackdrop` is how a thumb can refract both the page background *and* the
slider track it sits on.

## Tuning glass — what each knob does

- **Blur radius** — frosts the copy. Bigger = more frosted. Typical 2–16dp.
- **`lens(refractionHeight, refractionAmount)`** — the refraction at the shape's edge.
  `refractionHeight` is the depth of the refracting band (keep it ≤ the shape's smallest corner
  radius, or corners break). `refractionAmount` is how far pixels are displaced.
  Typical `16f.dp.toPx(), 32f.dp.toPx()`.
- **`lens(depthEffect = true)`** — bends toward the shape's center, adding a 3D bulge.
- **`lens(chromaticAberration = true)`** — splits R/B at the edge for a prismatic fringe.
  Strong at small sizes, so use it on small controls (sliders, toggles), not big panels.
- **`vibrancy()`** — saturation ×1.5. This is what sells "glass" over "translucent panel".
- **`onDrawSurface`** — a translucent tint drawn *on top of* the glass, under your content.
  This is the readability lever: without it, text over busy backgrounds disappears.

## Interaction: press feedback

Glass should react to touch. The pattern used throughout this library's catalog:

- Track press progress (0→1) and drive **effect strength** with it — blur decreases, lens
  increases. `blur(8f.dp.toPx() * (1f - progress))` and
  `lens(10f.dp.toPx() * progress, 14f.dp.toPx() * progress)`.
- Drive **highlight alpha** with it: `highlight = { Highlight.Default.copy(alpha = progress) }`.
- Drive **scale** from `layerBlock`, not `graphicsLayer` (rule 5).

Ready-made implementations of all of this are in `assets/glass-ui/`:

| File | What it gives you |
|---|---|
| `components/LiquidButton.kt` | Press-scaling glass button with tint/surface color |
| `components/LiquidToggle.kt` | Drag-aware switch whose knob refracts its own track |
| `components/LiquidSlider.kt` | Slider whose thumb refracts both background and track |
| `components/LiquidBottomTabs.kt` + `LiquidBottomTab.kt` | Draggable tab bar with a moving glass indicator |
| `utils/DampedDragAnimation.kt` | Spring-damped drag with velocity, press progress and scale |
| `utils/InteractiveHighlight.kt` | Radial touch-following highlight (AGSL shader) |
| `utils/DragGestureInspector.kt` | Drag gesture helper that reports raw drag amounts |
| `sdf/SdfShader.*.kt` | Arbitrary SDF-shape refraction from a texture (advanced) |
| `Ripple.kt` | Themed ripple `IndicationNodeFactory` for dark/light contrast |

Copy them into your project and adapt. They are plain Compose Multiplatform `commonMain` code
with no dependency on this repo.

## References

Read the file that matches the task instead of guessing:

- `references/api-reference.md` — every public symbol with exact signatures and defaults.
- `references/effects.md` — each effect in depth, chaining semantics, platform floors.
- `references/components.md` — the catalog components and how to adapt them.
- `references/recipes.md` — copy-paste recipes: bottom bar, bottom sheet, slider, magnifier,
  progressive blur, adaptive luminance glass, scroll containers.
- `references/platform-support.md` — Android API levels, Skiko targets, dependency setup.
- `references/internals.md` — the rendering pipeline, coordinate math, inverse transform and
  the AGSL shader internals. Read this when you need to know *why* something looks wrong.
- `references/troubleshooting.md` — symptom → cause → fix.

## Verifying the work

Build and run the catalog app to see real glass:

```bash
./gradlew :app:run                          # desktop
./gradlew :androidApp:assembleRelease        # Android APK
```

On an Android 13+ device or desktop, verify: the shape is clipped, the edge is refracted and
lighter than the center, the background behind is visible and blurred, and pressing the
component changes the effect rather than just moving it.
