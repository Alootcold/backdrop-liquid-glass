# Backdrop Effects — In Depth

## How effects compose

Each effect call mutates `BackdropEffectScope.renderEffect`. The scope starts each frame with
`renderEffect = null` and `padding = 0f`, then the user's `effects { }` block runs.

Internally the library chains with `RenderEffect.chain`, which on Android maps to
`RenderEffect.createChainEffect(outer, inner)` — documented as `result = outer(inner(source))`.

The `chain` helper in this library is defined so that **the effect you write last becomes the
outer one**, i.e. it is applied *first* to the source pixels, and the effect you wrote first
ends up innermost, applied *last*.

That is exactly why the canonical order is:

```
color filter  ⇒  blur  ⇒  lens
```

Written in the block as:

```kotlin
effects = {
    vibrancy()                          // color filter — innermost
    blur(4f.dp.toPx())                  // blur
    lens(16f.dp.toPx(), 32f.dp.toPx())  // lens — outermost, applied to the source first
}
```

Practical consequence: the **lens refracts the raw source**, then the result is blurred, then
the color grade is applied. If you reverse the order, blur runs on already-refracted pixels and
the refracted edge smears — the glass stops reading as glass.

### `padding`

`padding` is the extra margin (in pixels) the library reserves around the shape so that
blur and refraction have content to sample beyond the shape's own bounds.

- `blur` sets `padding` to at least its radius when the edge treatment is not `Clamp` or a
  render effect already exists.
- `lens` *reduces* `padding` by `refractionHeight` (floor 0), because the lens samples
  inward from the edge.

You rarely set `padding` manually. If a shape's blur looks cut off at the edge, that is
`padding` being insufficient — usually because `lens` ran first and consumed it.

## Color filters

### `colorFilter(colorFilter: ColorFilter)`

Applies any Compose `ColorFilter`. Use `ColorMatrixColorFilter` for custom matrices.

### `opacity(alpha: Float)`

Alpha in `0f..1f`, implemented as a color matrix.

### `colorControls(brightness, contrast, saturation)`

- `brightness` — additive offset, roughly `-1f..1f`.
- `contrast` — multiplier; `1f` is neutral. `0f` flattens to mid grey.
- `saturation` — multiplier; `1f` is neutral, `1.5f` is the `vibrancy()` value.

The implementation builds a saturation/contrast matrix and adds a brightness offset term
`((0.5 - c * 0.5 + brightness) * 255)`.

### `vibrancy()`

`colorControls(saturation = 1.5f)`. Cheap and high-impact: it is what separates "glass" from
"translucent grey panel". Use it on nearly every glass surface.

## Blur

```kotlin
fun BackdropEffectScope.blur(radius: Float, edgeTreatment: TileMode = TileMode.Clamp)
```

- `radius` — **pixels**. `blur(4f.dp.toPx())` inside the effects block (the scope is a
  `Density`, so `toPx()` is available).
- `edgeTreatment` — `TileMode.Clamp` (default), `Repeat`, `Mirror`, `Decal`.
  Non-`Clamp` makes the library reserve extra padding around the shape.

Typical values: 2dp for small controls, 4–8dp for bars and sheets, 16dp+ for heavy frost.

## Lens (refraction)

```kotlin
fun BackdropEffectScope.lens(
    refractionHeight: Float,
    refractionAmount: Float,
    depthEffect: Boolean = false,
    chromaticAberration: Boolean = false
)
```

All amounts in **pixels**. Skipped entirely if either amount is `<= 0f`, or if
`isRuntimeShaderSupported()` is false (Android < 13).

### `refractionHeight`

The depth of the refracting band measured inward from the shape's edge. The shader computes a
signed distance field for the rounded rect and refracts only where `-sd < refractionHeight`.

Keep it at or below the shape's **smallest corner radius**. Exceeding it makes corners
discontinuously break (visible hard seams at the corners).

### `refractionAmount`

How far the sampled pixel is displaced along the edge normal. It is negated internally, so
larger values bend more. Must stay within `size.minDimension` to avoid sampling off-surface.

### `depthEffect`

Adds the shape's center direction to the gradient, so the refraction bends inward like a real
lens rather than just pushing pixels sideways. This is what gives a "3D bubble" look.

### `chromaticAberration`

Splits the sample into red/orange/yellow/green/cyan/blue/purple taps along the displacement
vector, each weighted. Produces a prismatic fringe at the edge.

Keep the effect subtle — the shader divides channel contributions by 3.5–7 to compensate, but
the fringe is still strong on small shapes. Best on small controls (slider thumb, toggle knob),
where it reads as a jewel. On a large bottom bar it looks like a rendering bug.

### Shape requirement

`lens` needs per-corner radii, so the shape must be:

- `com.kyant.shapes.RoundedRectangularShape` (`Capsule`, `RoundedRectangle`, `UnevenRoundedRectangle`, `Rectangle`), or
- `androidx.compose.foundation.shape.CornerBasedShape` (`RoundedCornerShape`).

`CircleShape` and `RectangleShape` are **not** supported and throw at draw time.

## Custom render effects

```kotlin
fun BackdropEffectScope.effect(effect: RenderEffect)
```

Chain an arbitrary Compose `RenderEffect` (e.g. `BlurEffect`, `ColorFilterEffect`,
`OffsetEffect`).

Use the **Compose** `RenderEffect` subclasses — `androidx.compose.ui.graphics.BlurEffect` and
friends — not the platform ones. `android.graphics.RenderEffect.createBlurEffect(...)` is an
Android-only API and does not resolve in `commonMain`. The Compose equivalents are
multiplatform:

```kotlin
// ✅ multiplatform
effect(BlurEffect(null, 4f, 4f, TileMode.Clamp))
effect(ColorFilterEffect(null, ColorFilter.tint(Color.White)))

// ❌ Android-only — fails to compile in commonMain
effect(android.graphics.RenderEffect.createBlurEffect(4f, 4f, null))
```

```kotlin
fun BackdropEffectScope.runtimeShaderEffect(
    key: String,
    shaderString: String,
    uniformShaderName: String,
    block: RuntimeShader.() -> Unit
)
```

Compile an AGSL shader and chain it. `uniformShaderName` names the uniform that receives the
incoming content; the library's own shaders use `"content"`.

```kotlin
effects = {
    blur(4f.dp.toPx())
    runtimeShaderEffect(
        key = "AlphaMask",
        shaderString = """
            uniform shader content;
            uniform float2 size;
            layout(color) uniform half4 tint;
            uniform float tintIntensity;

            half4 main(float2 coord) {
                float blurAlpha = smoothstep(size.y, size.y * 0.5, coord.y);
                float tintAlpha = smoothstep(size.y, size.y * 0.5, coord.y);
                return mix(content.eval(coord) * blurAlpha, tint * tintAlpha, tintIntensity);
            }
        """,
        uniformShaderName = "content"
    ) {
        setFloatUniform("size", size.width, size.height)
        setColorUniform("tint", tintColor)
        setFloatUniform("tintIntensity", 0.8f)
    }
}
```

Shader caching: the library keys compiled shaders by `key`, so reuse the same key for the same
source string. The cache lives on the effect scope and is cleared when the node detaches.

### AGSL shader internals worth knowing

The library's refraction shader uses an SDF-based approach:

```glsl
float radiusAt(float2 coord, float4 radii);      // per-corner radius lookup
float sdRoundedRect(float2 coord, float2 halfSize, float radius);
float2 gradSdRoundedRect(float2 coord, float2 halfSize, float radius);
```

`sdRoundedRect` returns a signed distance (negative inside). The refraction band is
`-sd < refractionHeight`. The gradient of the SDF gives the edge normal used to displace the
sample coordinate. `depthEffect` adds `normalize(centeredCoord)` to that normal, pushing
samples toward the center.

Uniforms used by the built-in lens shader:

| Uniform | Meaning |
|---|---|
| `size` | size of the shape in pixels |
| `offset` | `-padding` on both axes |
| `cornerRadii` | float4 of per-corner radii in TL, TR, BR, BL order |
| `refractionHeight` | band depth |
| `refractionAmount` | displacement (negated internally) |
| `depthEffect` | 1.0/0.0 |
| `chromaticAberration` | 1.0/0.0 |

## Platform floors

| Effect | Android requirement | Skiko |
|---|---|---|
| `blur` | API 31 | always |
| `colorFilter`, `opacity`, `colorControls`, `vibrancy` | API 31 | always |
| `lens` | API 33 | always |
| `effect`, `runtimeShaderEffect` | API 31 (runtime shader needs 33) | always |
| `HighlightStyle.Default` / `Ambient` | API 33 | always |
| `HighlightStyle.Plain` | API 31 | always |

Guard with `isRenderEffectSupported()` and `isRuntimeShaderSupported()` if you support
Android 12 or older.
