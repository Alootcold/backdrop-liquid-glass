# Internals — How the Rendering Works

Useful when you need to reason about *why* something behaves the way it does, or when writing
custom effects.

## The pipeline

`Modifier.drawBackdrop` installs a `DrawBackdropNode`, a `LayoutModifierNode` that also
implements `DrawModifierNode`, `GlobalPositionAwareModifierNode` and `ObserverModifierNode`.

### Measure

```kotlin
override fun MeasureScope.measure(measurable: Measurable, constraints: Constraints): MeasureResult {
    val placeable = measurable.measure(constraints)
    return layout(placeable.width, placeable.height) {
        placeable.placeWithLayer(IntOffset.Zero, layerBlock = layoutLayerBlock)
    }
}
```

`layoutLayerBlock` sets `clip = true`, `shape = shapeProvider.shape`, and
`compositingStrategy = CompositingStrategy.Offscreen`. This is what clips the glass to the
shape and isolates it into its own compositing layer so the `RenderEffect` applies to the
glass copy and nothing else.

### Draw

```kotlin
override fun ContentDrawScope.draw() {
    if (effectScope.update(this)) updateEffects()

    onDrawBehind?.invoke(this)
    drawBackdropLayer()
    onDrawSurface?.invoke(this)
    drawContent()
    onDrawFront?.invoke(this)

    exportedBackdrop?.graphicsLayer?.let { layer ->
        recordLayer(layer) {
            onDrawBehind?.invoke(this)
            drawBackdropLayer()
            onDrawSurface?.invoke(this)
            onDrawFront?.invoke(this)
        }
    }
}
```

Note the exported layer records everything **except** `drawContent()` — the content is not
re-rendered into the export. That is exactly what prevents the glass-on-glass feedback loop.

### The backdrop layer

`drawBackdropLayer` records the backdrop into its own `GraphicsLayer`, sized
`size + padding * 2` and offset by `-padding`, then draws that layer. The extra padding is
what gives blur and refraction room to sample outside the shape's bounds.

```kotlin
private val drawBackdropLayer: DrawScope.() -> Unit = {
    val layer = graphicsLayer
    if (layer != null) {
        recordLayer(layer, IntSize(size.width + padding * 2, size.height + padding * 2)) {
            val canvas = drawContext.canvas
            if (padding != 0f) canvas.translate(padding, padding)
            onDrawBackdrop {
                with(backdrop) {
                    drawBackdrop(density = effectScope, coordinates = layoutCoordinates, layerBlock = layerBlock)
                }
            }
            if (padding != 0f) canvas.translate(-padding, -padding)
        }
        layer.topLeft = if (padding != 0f) IntOffset(-padding.toInt(), -padding.toInt()) else IntOffset.Zero
        drawLayer(layer)
    }
}
```

## Coordinate handling

`LayerBackdrop.isCoordinatesDependent` is `true`. The node therefore tracks its global
position:

```kotlin
override fun onGloballyPositioned(coordinates: LayoutCoordinates) {
    if (coordinates.isAttached) {
        if (backdrop.isCoordinatesDependent) {
            layoutCoordinates = coordinates
        } else {
            layoutCoordinates = null
        }
        exportedBackdrop?.layerCoordinates = coordinates
    }
}
```

When drawing, `LayerBackdrop` computes the offset between its own recorded layer and the
consumer:

```kotlin
override fun DrawScope.drawBackdrop(density, coordinates, layerBlock) {
    val coordinates = coordinates ?: return
    val layerCoordinates = layerCoordinates ?: return
    withTransform({
        if (layerBlock != null) {
            with(obtainInverseLayerScope()) { inverseTransform(density, layerBlock) }
        }
        val offset = try {
            layerCoordinates.localPositionOf(coordinates)
        } catch (_: Exception) {
            // outer transformations lead to wrong position calculation
            coordinates.positionInWindow() - layerCoordinates.positionInWindow()
        }
        translate(-offset.x, -offset.y)
    }) {
        drawLayer(graphicsLayer)
    }
}
```

The `catch` fallback is the known weak spot: an outer (ancestor) transform makes the local
offset computation fail, and the window-position fallback can be slightly wrong. Keep glass
free of transformed ancestors.

## The inverse transform

`InverseLayerScope` is a `GraphicsLayerScope` that computes the inverse of the transform
applied by `layerBlock`, so the backdrop is drawn un-transformed while the content is
transformed.

It inverts `rotationZ`, `scaleX` and `scaleY`. For rotation it builds the 2×2 inverse matrix
explicitly:

```kotlin
private fun DrawTransform.inverseTransformAtTopLeft(rotationZ: Float = 0f, scaleX: Float = 1f, scaleY: Float = 1f) {
    if (rotationZ == 0f) {
        if (scaleX != 0f && scaleY != 0f) scale(1f / scaleX, 1f / scaleY, Offset.Zero)
        return
    }
    val rz = rotationZ * (PI / 180.0)
    val rsz = sin(rz).toFloat()
    val rcz = cos(rz).toFloat()
    val a00 = rcz * scaleX; val a01 = rsz * scaleY
    val a10 = -rsz * scaleX; val a11 = rcz * scaleY
    val det = a00 * a11 - a01 * a10
    if (det == 0f) return
    val invDet = 1f / det
    matrix[0, 0] = a11 * invDet; matrix[0, 1] = -a01 * invDet
    matrix[1, 0] = -a10 * invDet; matrix[1, 1] = a00 * invDet
    transform(matrix)
}
```

Only `rotationZ`/`scaleX`/`scaleY` are inverted. `rotationX`/`rotationY` (3D tilt) are **not**
handled — avoid 3D rotations on glass.

## Effect observation

The node observes reads inside the effects block and only rebuilds the effect when they
change:

```kotlin
override fun onObservedReadsChanged() { invalidateDrawCache() }

private fun observeEffects() { observeReads { updateEffects() } }

private fun updateEffects() {
    if (!isRenderEffectSupported()) return
    effectScope.apply(effects)
    graphicsLayer?.renderEffect = effectScope.renderEffect
    padding = effectScope.padding
}
```

`BackdropEffectScopeImpl.apply` resets `padding = 0f` and `renderEffect = null` before
running the user's block, so every frame starts clean.

`update` compares density, font scale, size and layout direction and returns whether they
changed; the scope is only re-applied when needed or when observed reads change.

## Shape provider

`ShapeProvider` caches the `Outline` per shape/size/layout-direction/density combination, so
`createOutline` is not called on every frame. `innerShape` returns the raw shape (used by
`lens` to read corner radii); `shape` returns a caching wrapper.

## The lens shader

Two variants exist: `RoundedRectRefractionShaderString` and
`RoundedRectRefractionWithDispersionShaderString` (the chromatic variant).

Core structure:

```glsl
uniform shader content;
uniform float2 size;
uniform float2 offset;
uniform float4 cornerRadii;
uniform float refractionHeight;
uniform float refractionAmount;
uniform float depthEffect;
uniform float chromaticAberration;

float radiusAt(float2 coord, float4 radii);          // TL, TR, BR, BL lookup
float sdRoundedRect(float2 coord, float2 halfSize, float radius);
float2 gradSdRoundedRect(float2 coord, float2 halfSize, float radius);
float circleMap(float x) { return 1.0 - sqrt(1.0 - x * x); }

half4 main(float2 coord) {
    float2 halfSize = size * 0.5;
    float2 centeredCoord = (coord + offset) - halfSize;
    float radius = radiusAt(coord, cornerRadii);

    float sd = sdRoundedRect(centeredCoord, halfSize, radius);
    if (-sd >= refractionHeight) return content.eval(coord);   // outside the band: untouched
    sd = min(sd, 0.0);

    float d = circleMap(1.0 - -sd / refractionHeight) * refractionAmount;
    float gradRadius = min(radius * 1.5, min(halfSize.x, halfSize.y));
    float2 grad = normalize(gradSdRoundedRect(centeredCoord, halfSize, gradRadius)
                            + depthEffect * normalize(centeredCoord));

    float2 refractedCoord = coord + d * grad;
    return content.eval(refractedCoord);
}
```

`circleMap` gives a circular falloff across the band, so the refraction eases in rather than
stepping. `depthEffect` adds the direction toward the center to the edge normal.

The dispersion variant samples seven color taps along the displacement vector and weights
their contributions (R/3.5, G/3.5, B/3.0, alpha/7.0).

Note `radiusAt` indexes corners by sign of the coordinate, so `cornerRadii` is in
TL, TR, BR, BL order and is computed in the Kotlin side by `Lens.cornerRadii`.

## Highlight shaders

`DefaultHighlightShaderString` produces a directional edge light:

```glsl
float2 grad = gradSdRoundedRect(centeredCoord, halfSize, gradRadius);
float2 normal = float2(cos(angle), sin(angle));
float d = dot(grad, normal);
float intensity = pow(abs(d), falloff);
return color * intensity;
```

`AmbientHighlightShaderString` is the same but returns a step function
(`step(0.0, d)`) so only the lit side is brightened.

## Platform implementations

| Concern | Android | Skiko |
|---|---|---|
| `isRenderEffectSupported` | `SDK_INT >= S` (31) | `true` |
| `isRuntimeShaderSupported` | `SDK_INT >= TIRAMISU` (33) | `true` |
| `RuntimeShader` | `android.graphics.RuntimeShader` | `org.jetbrains.skia.RuntimeShaderBuilder` |
| Chain | `RenderEffect.createChainEffect(outer, inner)` | `ImageFilter.makeCompose` |
| Color filter | `RenderEffect.createColorFilterEffect` | `ImageFilter.makeColorFilter` |
| Paint blur | `BlurMaskFilter` | `MaskFilter.makeBlur` |

`createChainEffect(outer, inner)` is documented as `result = outer(inner(source))` — the
library's `chain` helper is written so that the newly chained effect becomes the outer one,
which is what produces the `color filter ⇒ blur ⇒ lens` ordering.
