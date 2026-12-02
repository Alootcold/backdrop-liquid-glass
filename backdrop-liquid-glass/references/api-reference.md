# API Reference — Backdrop 2.0.1

All public symbols in `com.kyant.backdrop`. Package prefixes are abbreviated below.

## Core

```kotlin
package com.kyant.backdrop

interface Backdrop {
    val isCoordinatesDependent: Boolean
    fun DrawScope.drawBackdrop(
        density: Density,
        coordinates: LayoutCoordinates?,
        layerBlock: (GraphicsLayerScope.() -> Unit)? = null
    )
}
```

`Backdrop` is the *source* of glass content. Implementations:

| Implementation | `isCoordinatesDependent` | Notes |
|---|---|---|
| `LayerBackdrop` | `true` | Records a real UI subtree; needs coordinates to place it |
| `CanvasBackdrop` | `false` | Draws arbitrary content into an empty source |
| `CombinedBackdrop` | `true` if any child is | Merges several sources |
| `EmptyBackdrop` | `false` | Draws nothing |

### Platform checks

```kotlin
package com.kyant.backdrop

expect fun isRenderEffectSupported(): Boolean
expect fun isRuntimeShaderSupported(): Boolean
```

| Platform | `isRenderEffectSupported` | `isRuntimeShaderSupported` |
|---|---|---|
| Android | API ≥ 31 (Android 12) | API ≥ 33 (Android 13) |
| Skiko (desktop, iOS, JS, Wasm) | always `true` | always `true` |

## Modifiers

```kotlin
package com.kyant.backdrop

fun Modifier.drawBackdrop(
    backdrop: Backdrop,
    shape: () -> Shape,
    effects: BackdropEffectScope.() -> Unit,
    highlight: (() -> Highlight?)? = { Highlight.Default },
    shadow: (() -> Shadow?)? = { Shadow.Default },
    innerShadow: (() -> InnerShadow?)? = null,
    layerBlock: (GraphicsLayerScope.() -> Unit)? = null,
    exportedBackdrop: LayerBackdrop? = null,
    onDrawBehind: (DrawScope.() -> Unit)? = null,
    onDrawBackdrop: DrawScope.(drawBackdrop: DrawScope.() -> Unit) -> Unit = { it() },
    onDrawSurface: (DrawScope.() -> Unit)? = null,
    onDrawFront: (DrawScope.() -> Unit)? = null
): Modifier
```

`shape` is a **lambda** `() -> Shape`, so it is re-evaluated each draw — return a new shape to
animate the corner radius.

`drawPlainBackdrop` has the same parameters **without** `highlight`, `shadow` and
`innerShadow`. Use it when you want the distorted backdrop but no edge decoration.

### Draw order inside `drawBackdrop`

```
onDrawBehind      →  backdrop copy (with effects)  →  onDrawSurface
                   →  your content                 →  onDrawFront
```

- `onDrawBehind` — behind the glass copy.
- `onDrawSurface` — on top of the glass copy, **under** your content. This is where a
  readability tint goes.
- `onDrawFront` — above your content.
- `onDrawBackdrop` — wraps the backdrop draw call itself. Receives a `drawBackdrop` lambda you
  must invoke; use it to transform the backdrop (e.g. the magnifier recipe scales the source).

### `exportedBackdrop`

A `LayerBackdrop?`. When set, everything this modifier draws (behind, backdrop, surface,
front) is additionally recorded into that layer, **excluding the content**. This is the
supported way to build glass on glass — see rule 4 in SKILL.md.

### `layerBlock`

A `GraphicsLayerScope.() -> Unit` applied to the layer that holds the drawn result. Scale,
rotation and translation set here transform the glass content; the backdrop is inverse-
transformed so it stays locked to the world behind.

## Backdrop sources

```kotlin
package com.kyant.backdrop.backdrops

@Composable
fun rememberLayerBackdrop(
    graphicsLayer: GraphicsLayer = rememberGraphicsLayer(),
    onDraw: ContentDrawScope.() -> Unit = { drawContent() }
): LayerBackdrop

@Composable
fun rememberCanvasBackdrop(onDraw: DrawScope.() -> Unit): Backdrop

@Composable
fun rememberCombinedBackdrop(backdrop1: Backdrop, backdrop2: Backdrop): Backdrop
@Composable
fun rememberCombinedBackdrop(backdrop1: Backdrop, backdrop2: Backdrop, backdrop3: Backdrop): Backdrop
@Composable
fun rememberCombinedBackdrop(vararg backdrops: Backdrop): Backdrop

@Composable
fun rememberBackdrop(
    backdrop: Backdrop,
    onDraw: DrawScope.(drawBackdrop: DrawScope.() -> Unit) -> Unit
): Backdrop

@Stable
fun emptyBackdrop(): Backdrop

fun Modifier.layerBackdrop(backdrop: LayerBackdrop): Modifier
```

`rememberLayerBackdrop`'s `onDraw` is where you paint a solid background *before*
`drawContent()`, so regions not covered by the recorded content are not transparent.

`rememberBackdrop` wraps a source and lets you transform it at draw time — the callback
receives a `drawBackdrop` lambda that draws the wrapped source.

## Effects

All are `BackdropEffectScope` extensions in `com.kyant.backdrop.effects`. The scope exposes
`size: Size`, `layoutDirection`, `shape: Shape`, `padding: Float`, `renderEffect: RenderEffect?`,
and implements `Density` (so `dp.toPx()` works inside the block).

```kotlin
// com.kyant.backdrop.effects
fun BackdropEffectScope.blur(radius: Float, edgeTreatment: TileMode = TileMode.Clamp)
fun BackdropEffectScope.lens(
    refractionHeight: Float,
    refractionAmount: Float,
    depthEffect: Boolean = false,
    chromaticAberration: Boolean = false
)
fun BackdropEffectScope.colorFilter(colorFilter: ColorFilter)
fun BackdropEffectScope.opacity(alpha: Float)
fun BackdropEffectScope.colorControls(
    brightness: Float = 0f,
    contrast: Float = 1f,
    saturation: Float = 1f
)
fun BackdropEffectScope.vibrancy()
fun BackdropEffectScope.effect(effect: RenderEffect)
fun BackdropEffectScope.runtimeShaderEffect(
    key: String,
    shaderString: String,
    uniformShaderName: String,
    block: RuntimeShader.() -> Unit
)
```

Notes:

- `blur` radius is in **pixels**.
- `lens` amounts are in **pixels**. Both must be `> 0` or the effect is skipped.
- `vibrancy()` is exactly `colorControls(saturation = 1.5f)`.
- `colorControls` brightness is `-1f..1f`; contrast and saturation are multipliers (`1f` = neutral).
- `runtimeShaderEffect` caches the compiled shader under `key`. Reuse the same key for the
  same source string.
- `effect` / `runtimeShaderEffect` are for custom shaders; they need `isRuntimeShaderSupported()`.

### `lens` shape requirement

`lens` reads per-corner radii from the shape. Supported:

- `com.kyant.shapes.RoundedRectangularShape` — `Capsule`, `RoundedRectangle`,
  `UnevenRoundedRectangle`, `Rectangle`
- `androidx.compose.foundation.shape.CornerBasedShape` — `RoundedCornerShape`

Anything else throws `UnsupportedOperationException` with the message
*"Only RoundedRectangularShape or CornerBasedShape is supported in lens effects."*
Note `CircleShape` and `RectangleShape` are **not** supported.

## Highlights and shadows

```kotlin
package com.kyant.backdrop.highlight

@Immutable
data class Highlight(
    val width: Dp = 0.5f.dp,
    val blurRadius: Dp = width / 2f,
    val alpha: Float = 1f,
    val style: HighlightStyle = HighlightStyle.Default
) {
    companion object {
        val Default: Highlight    // HighlightStyle.Default
        val Ambient: Highlight    // HighlightStyle.Ambient
        val Plain: Highlight      // HighlightStyle.Plain
    }
}

@Immutable
interface HighlightStyle {
    val color: Color
    val blendMode: BlendMode
    fun DrawScope.createShader(shape: Shape, runtimeShaderCache: RuntimeShaderCache): RuntimeShader?

    @Immutable
    data class Plain(
        override val color: Color = Color.White.copy(alpha = 0.38f),
        override val blendMode: BlendMode = BlendMode.Plus
    ) : HighlightStyle

    @Immutable
    data class Default(
        override val color: Color = Color.White.copy(alpha = 0.5f),
        override val blendMode: BlendMode = BlendMode.Plus,
        val angle: Float = 45f,
        val falloff: Float = 1f
    ) : HighlightStyle

    @Immutable
    data class Ambient(
        val intensity: Float = 0.38f
    ) : HighlightStyle
}
```

- `Default` — a directional edge light (AGSL shader). `angle` in degrees, `falloff` shapes it.
- `Ambient` — a soft ambient sheen; `intensity` sets its strength.
- `Plain` — a plain blurred stroke, no shader, works on all platforms.

```kotlin
package com.kyant.backdrop.shadow

@Immutable
data class Shadow(
    val radius: Dp = 24f.dp,
    val offset: DpOffset = DpOffset(0f.dp, radius / 6f),
    val color: Color = Color.Black.copy(alpha = 0.1f),
    val alpha: Float = 1f,
    val blendMode: BlendMode = DrawScope.DefaultBlendMode
) {
    companion object { val Default: Shadow }
}

@Immutable
data class InnerShadow(
    val radius: Dp = 24f.dp,
    val offset: DpOffset = DpOffset(0f.dp, radius),
    val color: Color = Color.Black.copy(alpha = 0.15f),
    val alpha: Float = 1f,
    val blendMode: BlendMode = DrawScope.DefaultBlendMode
) {
    companion object { val Default: InnerShadow }
}
```

All lengths are in **dp**.

## Runtime shader

```kotlin
package com.kyant.backdrop

expect fun RuntimeShader(@Language("AGSL") shaderString: String): RuntimeShader
expect fun RuntimeShader.asComposeShader(): Shader

interface RuntimeShader {
    fun setFloatUniform(name: String, value: Float)
    fun setFloatUniform(name: String, value1: Float, value2: Float)
    fun setFloatUniform(name: String, value1: Float, value2: Float, value3: Float)
    fun setFloatUniform(name: String, value1: Float, value2: Float, value3: Float, value4: Float)
    fun setFloatUniform(name: String, values: FloatArray)
    fun setIntUniform(name: String, value: Int)
    // ... Int overloads ...
    fun setColorUniform(name: String, color: Color)
}

sealed interface RuntimeShaderCache {
    fun obtainRuntimeShader(key: String, @Language("AGSL") string: String): RuntimeShader
}
```

Platform extras (Android / Skiko respectively):
`RuntimeShader.asAndroidRuntimeShader(): android.graphics.RuntimeShader` and
`RuntimeShader.asSkikoRuntimeShader(): RuntimeShaderBuilder`.
Skiko's `setIntUniform` with an `IntArray` throws `UnsupportedOperationException`.

## Shapes library — `com.kyant.shapes`

```kotlin
class Capsule(override val style: RoundedCornerStyle = RoundedCornerStyle.Continuous) : RoundedRectangularShape
class RoundedRectangle(val cornerRadius: Dp, override val style: RoundedCornerStyle = RoundedCornerStyle.Continuous) : RoundedRectangularShape
class UnevenRoundedRectangle(val cornerRadii: RectangleCornerRadii, override val style: RoundedCornerStyle = RoundedCornerStyle.Continuous) : RoundedRectangularShape
data object Rectangle : RoundedRectangularShape

enum class RoundedCornerStyle { Circular, Continuous }

sealed interface RoundedRectangularShape : Shape {
    val style: RoundedCornerStyle?
    fun corners(size: Size, layoutDirection: LayoutDirection, density: Density): Corners
    fun copy(style: RoundedCornerStyle): RoundedRectangularShape
    data class Corners(topLeft: Float, topRight: Float, bottomRight: Float, bottomLeft: Float)
}
```

`Continuous` produces G2-continuous (smoother than G3) corners — this is the visual signature
of the library's shapes versus stock Compose shapes.
