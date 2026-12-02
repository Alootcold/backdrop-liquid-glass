# Recipes

Copy-paste starting points. All assume `com.kyant.backdrop` imports.

## Glass bottom bar

```kotlin
Box(Modifier.fillMaxSize()) {
    val backdrop = rememberLayerBackdrop {
        drawRect(Color.White)
        drawContent()
    }

    MainNavHost(modifier = Modifier.layerBackdrop(backdrop))

    Row(
        Modifier
            .safeContentPadding()
            .drawBackdrop(
                backdrop = backdrop,
                shape = { RoundedCornerShape(28f.dp) },
                effects = {
                    vibrancy()
                    blur(4f.dp.toPx())
                    lens(16f.dp.toPx(), 32f.dp.toPx())
                },
                onDrawSurface = { drawRect(Color.White.copy(alpha = 0.5f)) }
            )
            .height(64f.dp)
            .fillMaxWidth()
            .align(Alignment.BottomCenter)
    ) { /* tabs */ }
}
```

## Interactive glass bottom bar (press to scale)

The scale belongs in `layerBlock` so the backdrop stays fixed while the content scales.

```kotlin
val animationScope = rememberCoroutineScope()
val progressAnimation = remember { Animatable(0f) }

Box(
    Modifier
        .drawBackdrop(
            backdrop = backdrop,
            shape = { RoundedCornerShape(28f.dp) },
            effects = {
                vibrancy()
                blur(4f.dp.toPx())
                lens(16f.dp.toPx(), 32f.dp.toPx())
            },
            layerBlock = {
                val progress = progressAnimation.value
                val maxScale = (size.width + 16f.dp.toPx()) / size.width
                val scale = lerp(1f, maxScale, progress)
                scaleX = scale
                scaleY = scale
            },
            onDrawSurface = { drawRect(Color.White.copy(alpha = 0.5f)) }
        )
        .clickable(interactionSource = null, indication = null) {}
        .pointerInput(animationScope) {
            val spec = spring(0.5f, 300f, 0.001f)
            awaitEachGesture {
                awaitFirstDown()
                animationScope.launch { progressAnimation.animateTo(1f, spec) }
                waitForUpOrCancellation()
                animationScope.launch { progressAnimation.animateTo(0f, spec) }
            }
        }
)
```

## Tinted glass icon button

Use `BlendMode.Hue` so the tint adopts the hue of the backdrop underneath.

```kotlin
Box(
    Modifier
        .drawBackdrop(
            backdrop = backdrop,
            shape = { RoundedCornerShape(24f.dp) },
            effects = {
                vibrancy()
                blur(4f.dp.toPx())
                lens(16f.dp.toPx(), 32f.dp.toPx())
            },
            onDrawSurface = {
                val tint = Color(0xFF0088FF)
                drawRect(tint, blendMode = BlendMode.Hue)
                drawRect(tint.copy(alpha = 0.75f))
            }
        )
        .aspectRatio(1f)
)
```

## Glass bottom sheet (glass on glass)

The inner button must sample the sheet's own glass. Use `exportedBackdrop` — putting
`layerBackdrop` on the sheet instead creates a draw loop and crashes with SIGSEGV.

```kotlin
@Composable
fun BoxScope.GlassBottomSheet(backdrop: Backdrop) {
    val bottomSheetBackdrop = rememberLayerBackdrop()

    Column(
        Modifier
            .safeContentPadding()
            .drawBackdrop(
                backdrop = backdrop,
                shape = { RoundedCornerShape(44f.dp) },
                effects = {
                    vibrancy()
                    blur(4f.dp.toPx())
                    lens(24f.dp.toPx(), 48f.dp.toPx(), true)
                },
                exportedBackdrop = bottomSheetBackdrop,   // ← key
                onDrawSurface = { drawRect(Color.White.copy(alpha = 0.5f)) }
            )
            .fillMaxWidth()
            .align(Alignment.BottomCenter)
    ) {
        Spacer(Modifier.height(256f.dp))

        Box(
            Modifier
                .padding(16f.dp)
                .drawBackdrop(
                    backdrop = bottomSheetBackdrop,          // ← samples the sheet
                    shape = { RoundedCornerShape(28f.dp) },
                    shadow = null,
                    effects = {
                        vibrancy()
                        blur(4f.dp.toPx())
                        lens(16f.dp.toPx(), 32f.dp.toPx())
                    },
                    onDrawSurface = { drawRect(Color.White.copy(alpha = 0.5f)) }
                )
                .height(56f.dp)
                .fillMaxWidth()
        )
    }
}
```

## Glass slider

The thumb refracts both the page background and the track. Combine the two sources.

```kotlin
BoxWithConstraints(
    modifier.padding(horizontal = 24f.dp).fillMaxWidth(),
    contentAlignment = Alignment.CenterStart
) {
    val trackBackdrop = rememberLayerBackdrop()

    Box(
        Modifier
            .layerBackdrop(trackBackdrop)
            .background(Color(0xFF0088FF), CircleShape)
            .height(6f.dp)
            .fillMaxWidth()
    )

    Box(
        Modifier
            .offset(x = maxWidth / 2f - 28f.dp)
            .drawBackdrop(
                backdrop = rememberCombinedBackdrop(backdrop, trackBackdrop),
                shape = { RoundedCornerShape(12f.dp) },
                effects = {
                    lens(
                        refractionHeight = 12f.dp.toPx(),
                        refractionAmount = 16f.dp.toPx(),
                        chromaticAberration = true
                    )
                }
            )
            .size(56f.dp, 32f.dp)
    )
}
```

Swap `rememberCombinedBackdrop(backdrop, trackBackdrop)` for `trackBackdrop` alone to refract
only the track, or for `backdrop` alone to refract only the page.

## Glass toggle

The knob samples the track through a scaled `rememberBackdrop`, so the refracted track shrinks
as the knob is pressed.

```kotlin
val trackBackdrop = rememberLayerBackdrop()

Box(
    Modifier.layerBackdrop(trackBackdrop).clip(Capsule()).drawBehind {
        drawRect(lerp(trackColor, accentColor, fraction))
    }.size(64f.dp, 28f.dp)
)

Box(
    Modifier
        .graphicsLayer { translationX = /* knob position */ }
        .drawBackdrop(
            backdrop = rememberCombinedBackdrop(
                backdrop,
                rememberBackdrop(trackBackdrop) { drawBackdrop ->
                    val progress = pressProgress
                    val scaleX = lerp(2f / 3f, 0.75f, progress)
                    val scaleY = lerp(0f, 0.75f, progress)
                    scale(scaleX, scaleY) { drawBackdrop() }
                }
            ),
            shape = { Capsule() },
            effects = {
                val progress = pressProgress
                blur(8f.dp.toPx() * (1f - progress))
                lens(5f.dp.toPx() * progress, 10f.dp.toPx() * progress, chromaticAberration = true)
            },
            highlight = {
                Highlight.Ambient.copy(
                    width = Highlight.Ambient.width / 1.5f,
                    blurRadius = Highlight.Ambient.blurRadius / 1.5f,
                    alpha = pressProgress
                )
            },
            shadow = { Shadow(radius = 4f.dp, color = Color.Black.copy(alpha = 0.05f)) },
            innerShadow = { InnerShadow(radius = 4f.dp * pressProgress, alpha = pressProgress) },
            layerBlock = {
                scaleX = scaleX
                scaleY = scaleY
            },
            onDrawSurface = { drawRect(Color.White.copy(alpha = 1f - pressProgress)) }
        )
        .size(40f.dp, 24f.dp)
)
```

## Glass dialog

```kotlin
Column(
    Modifier
        .padding(40f.dp)
        .drawBackdrop(
            backdrop = backdrop,
            shape = { RoundedCornerShape(48f.dp) },
            effects = {
                colorControls(brightness = if (isLightTheme) 0.2f else 0f, saturation = 1.5f)
                blur(if (isLightTheme) 16f.dp.toPx() else 8f.dp.toPx())
                lens(24f.dp.toPx(), 48f.dp.toPx(), depthEffect = true)
            },
            highlight = { Highlight.Plain },
            onDrawSurface = { drawRect(containerColor) }
        )
        .fillMaxWidth()
)
```

## Magnifier

`onDrawBackdrop` lets you transform the backdrop copy itself. Scale it up around the cursor.

```kotlin
Box(
    Modifier
        .graphicsLayer { translationX = offset.x; translationY = offset.y - 80f.dp.toPx() }
        .drawBackdrop(
            backdrop = rememberCombinedBackdrop(backdrop, contentBackdrop, cursorBackdrop),
            shape = { Capsule() },
            effects = {
                lens(
                    8f.dp.toPx(),
                    24f.dp.toPx(),
                    depthEffect = true,
                    chromaticAberration = true
                )
            },
            innerShadow = { InnerShadow(radius = 16f.dp) },
            onDrawBackdrop = { drawBackdrop ->
                withTransform(
                    {
                        scale(1.5f, 1.5f)
                        translate(top = with(this@drawBackdrop) { -80f.dp.toPx() })
                    },
                    drawBackdrop
                )
            }
        )
        .size(128f.dp, 96f.dp)
)
```

## Progressive blur

An alpha-masked blur that fades out toward the bottom. Use `drawPlainBackdrop` — no edge
decoration wanted.

```kotlin
Box(
    Modifier.drawPlainBackdrop(
        backdrop = backdrop,
        shape = { RectangleShape },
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
    ).height(128f.dp).fillMaxWidth()
)
```

## Adaptive luminance glass

Read the average luminance of the backdrop layer and adapt brightness/contrast to it, so the
glass stays legible over both bright and dark content.

```kotlin
val layer = rememberGraphicsLayer()
val luminanceAnimation = remember { Animatable(1f) }

LaunchedEffect(layer) {
    val buffer = IntArray(25)
    while (isActive) {
        val thumbnail = layer.toImageBitmap().scale(5, 5)
        thumbnail.readPixels(buffer)
        val averageLuminance = buffer.sumOf { argb ->
            val r = (argb shr 16 and 0xFF) / 255f
            val g = (argb shr 8 and 0xFF) / 255f
            val b = (argb and 0xFF) / 255f
            0.2126 * r + 0.7152 * g + 0.0722 * b
        } / buffer.size
        luminanceAnimation.animateTo(averageLuminance.toFloat(), tween(1000))
    }
}

// in effects:
colorControls(
    brightness = if (l > 0f) lerp(0.1f, 0.5f, l) else lerp(0.1f, -0.2f, -l),
    contrast = if (l > 0f) lerp(1f, 0f, l) else 1f,
    saturation = 1.5f
)
blur(if (l > 0f) lerp(8f.dp.toPx(), 16f.dp.toPx(), l) else lerp(8f.dp.toPx(), 2f.dp.toPx(), -l))
lens(24f.dp.toPx(), size.minDimension / 2f, depthEffect = true)
```

`ImageBitmap.scale` is platform-specific; see `assets/glass-ui/` for the Android and Skiko
implementations.

## Glass over a scrolling list

`drawBackdrop` works inside `LazyColumn` items — each item samples the same backdrop source.

```kotlin
LazyColumn(Modifier.fillMaxSize()) {
    items(100) {
        Box(
            Modifier
                .drawBackdrop(
                    backdrop = backdrop,
                    shape = { RoundedRectangle(32f.dp) },
                    effects = {
                        vibrancy()
                        lens(16f.dp.toPx(), 32f.dp.toPx())
                    }
                )
                .height(160f.dp)
                .fillMaxWidth()
        )
    }
}
```

Record the backdrop on a container *outside* the list, otherwise scrolling moves the source.

## Gravity-reactive highlight

Make the edge light follow the device tilt, so the glass feels physically lit.

```kotlin
val uiSensor = rememberUISensor()

drawBackdrop(
    backdrop = backdrop,
    shape = { RoundedRectangle(24f.dp) },
    effects = { /* ... */ },
    highlight = {
        Highlight(
            style = HighlightStyle.Default(
                angle = uiSensor.gravityAngle,
                falloff = 2f
            )
        )
    }
)
```

`rememberUISensor` is Android-only (accelerometer); implement it per platform with the
`UISensor` interface.
