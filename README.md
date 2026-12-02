# Backdrop Liquid Glass — Agent Skill

<p align="center">
  <b>Build iOS-style liquid glass UI in Compose Multiplatform — the hard-won API rules, compiled and verified.</b>
</p>

<p align="center">
  <a href="#english">English</a> · <a href="#中文">中文</a>
</p>

---

<a id="english"></a>

## English

### What this is

An [Agent Skill](https://agentskills.io) that teaches an AI agent how to use the
[Backdrop](https://github.com/Kyant0/AndroidLiquidGlass) library to build **liquid glass** UI
in Compose Multiplatform.

Backdrop copies the content *behind* a composable onto it, then applies real-time
`RenderEffect`s — blur, lens refraction, color grading — so the result reads as Apple's
liquid glass.

The library itself is excellent, but its API has sharp edges. An agent that doesn't know them
will produce code that compiles but looks wrong, or crashes at runtime. This skill encodes
those edges as explicit rules:

| Pitfall | What happens if you get it wrong |
|---|---|
| Effects applied out of order | Glass renders flat and lifeless — no visible error |
| `lens` on a shape without corner radii | `UnsupportedOperationException` crash at draw time |
| `layerBackdrop` nested inside its own `drawBackdrop` | `SIGSEGV` in the RenderThread |
| `graphicsLayer` instead of `layerBlock` for scaling | Backdrop detaches from what is behind it |
| Effects on Android < 12 / 13 | Silently no-ops — no error, just no glass |
| dp passed where pixels are expected | Blur is ~3× too weak, looks broken |
| `android.graphics.RenderEffect` in `commonMain` | Compile error on non-Android targets |

Every API signature in this skill was **verified by compiling it against the real library**
(`:app:compileKotlinDesktop` → `BUILD SUCCESSFUL`). That verification caught one error in an
earlier draft — an Android-only `RenderEffect` factory — which is now documented as a rule.

### Install

Download [`backdrop-liquid-glass.zip`](./backdrop-liquid-glass.zip) and extract it into your
skills directory:

```bash
# Claude Code — user level
unzip backdrop-liquid-glass.zip -d ~/.claude/skills/

# Claude Code — project level
unzip backdrop-liquid-glass.zip -d .claude/skills/

# Trae
unzip backdrop-liquid-glass.zip -d ~/.trae-cn/skills/

# Any Agent Skills-compatible client
unzip backdrop-liquid-glass.zip -d <your-skills-dir>/
```

The archive's top level is the `backdrop-liquid-glass/` directory, which is what the loader
expects — `SKILL.md` must be at `<skill-name>/SKILL.md`, not at the archive root.

Alternatively, clone this repository and point your client at the `backdrop-liquid-glass/`
directory directly.

### What's inside

```
backdrop-liquid-glass/
├── SKILL.md                          # Entry point: mental model, 8 rules, quick start
├── references/
│   ├── api-reference.md              # Every public symbol, exact signatures & defaults
│   ├── effects.md                    # Each effect in depth, chaining semantics, platform floors
│   ├── components.md                 # The catalog components and how to adapt them
│   ├── recipes.md                    # 10 copy-paste recipes
│   ├── platform-support.md           # Android API levels, Skiko targets, dependency setup
│   ├── internals.md                  # Render pipeline, coordinate math, AGSL shader internals
│   └── troubleshooting.md             # Symptom → cause → fix
└── assets/
    └── glass-ui/                     # 18 drop-in Kotlin files (1,476 lines), package glass.ui.*
```

### Quick example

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

### Requirements

```kotlin
dependencies {
    implementation("io.github.kyant0:backdrop:2.0.1")
    implementation("io.github.kyant0:shapes:1.2.1")
}
```

| Capability | Android | Skiko (desktop / iOS / JS / Wasm) |
|---|---|---|
| Blur, color filters | API ≥ 31 | supported |
| Lens refraction, shader highlights | API ≥ 33 | supported |

### Provenance

Built from the [Backdrop Catalog](https://github.com/Kyant0/AndroidLiquidGlass) demo app
(v2.0.1) and the [official documentation](https://kyant.gitbook.io/backdrop), cross-checked
against AOSP `RenderEffect` source to confirm effect-chaining semantics.

The component sources in `assets/glass-ui/` are derived from the upstream Apache-2.0 project;
`Ripple.kt` is derived from the Android Open Source Project (Apache-2.0) and retains its
license header.

---

<a id="中文"></a>

## 中文

### 这是什么

一个 [Agent Skill](https://agentskills.io)，用于教会 AI 智能体如何用
[Backdrop](https://github.com/Kyant0/AndroidLiquidGlass) 库在 Compose Multiplatform 中构建
**液态玻璃** 界面。

Backdrop 会把组件**背后**的内容复制一份到它自己身上，再施加实时 `RenderEffect`——模糊、
透镜折射、调色——最终呈现出 Apple 液态玻璃的观感。

这个库本身质量很高，但它的 API 有不少"尖角"。不了解这些尖角的智能体，写出来的代码往往
能编译通过却效果不对，或者干脆运行时崩溃。本 skill 把这些尖角固化为明确规则：

| 坑 | 写错的后果 |
|---|---|
| 效果顺序写错 | 玻璃渲染出来扁平死板——没有任何报错提示 |
| `lens` 用在没有圆角的形状上 | 绘制时抛 `UnsupportedOperationException` 崩溃 |
| `layerBackdrop` 嵌套进自己的 `drawBackdrop` | RenderThread 里 `SIGSEGV` 崩溃 |
| 缩放用了 `graphicsLayer` 而非 `layerBlock` | 背景从被遮挡物上"脱开" |
| 在 Android < 12 / 13 上用效果 | 静默失效——没报错，就是没玻璃 |
| 该用像素的地方传了 dp | 模糊强度差约 3 倍，看着像坏了 |
| 在 `commonMain` 里用 `android.graphics.RenderEffect` | 非 Android 平台编译失败 |

本 skill 中的每个 API 签名都**经过真实编译验证**（`:app:compileKotlinDesktop` →
`BUILD SUCCESSFUL`）。验证过程还揪出了早期草稿里的一处错误——误用了 Android 专有的
`RenderEffect` 工厂方法——现已作为一条规则写进文档。

### 安装

下载 [`backdrop-liquid-glass.zip`](./backdrop-liquid-glass.zip)，解压到你的 skills 目录：

```bash
# Claude Code — 用户级
unzip backdrop-liquid-glass.zip -d ~/.claude/skills/

# Claude Code — 项目级
unzip backdrop-liquid-glass.zip -d .claude/skills/

# Trae
unzip backdrop-liquid-glass.zip -d ~/.trae-cn/skills/

# 任意兼容 Agent Skills 规范的客户端
unzip backdrop-liquid-glass.zip -d <your-skills-dir>/
```

压缩包顶层是 `backdrop-liquid-glass/` 目录，这是加载器要求的结构——`SKILL.md` 必须在
`<skill-name>/SKILL.md`，不能直接放在压缩包根目录。

也可以直接 clone 本仓库，让客户端指向 `backdrop-liquid-glass/` 目录。

### 目录结构

```
backdrop-liquid-glass/
├── SKILL.md                          # 入口：心智模型、8 条硬性规则、快速上手
├── references/
│   ├── api-reference.md              # 全部公开符号的精确签名与默认值
│   ├── effects.md                    # 每个效果的深度说明、链式语义、平台门槛
│   ├── components.md                 # 各组件的原理与适配方式
│   ├── recipes.md                    # 10 个可直接粘贴的配方
│   ├── platform-support.md           # Android API 等级、Skiko 目标、依赖配置
│   ├── internals.md                  # 渲染管线、坐标数学、AGSL shader 内部原理
│   └── troubleshooting.md            # 症状 → 原因 → 修复
└── assets/
    └── glass-ui/                     # 18 个可直接使用的 Kotlin 文件（1,476 行），包名 glass.ui.*
```

### 快速示例

```kotlin
Box(Modifier.fillMaxSize()) {
    // 1. 把背景记录为一个 backdrop 源。
    val backdrop = rememberLayerBackdrop {
        drawRect(Color.White)   // 先填充，避免出现透明像素
        drawContent()
    }

    Image(
        painter = painterResource(Res.drawable.wallpaper),
        contentDescription = null,
        modifier = Modifier.layerBackdrop(backdrop).fillMaxSize()
    )

    // 2. 在其上绘制玻璃。
    Box(
        Modifier
            .align(Alignment.BottomCenter)
            .drawBackdrop(
                backdrop = backdrop,
                shape = { RoundedCornerShape(28f.dp) },
                effects = {
                    vibrancy()                          // 1. 颜色滤镜
                    blur(4f.dp.toPx())                  // 2. 模糊
                    lens(16f.dp.toPx(), 32f.dp.toPx())  // 3. 透镜
                },
                onDrawSurface = { drawRect(Color.White.copy(alpha = 0.5f)) }
            )
            .height(64f.dp)
            .fillMaxWidth()
    )
}
```

### 依赖

```kotlin
dependencies {
    implementation("io.github.kyant0:backdrop:2.0.1")
    implementation("io.github.kyant0:shapes:1.2.1")
}
```

| 能力 | Android | Skiko（桌面 / iOS / JS / Wasm） |
|---|---|---|
| 模糊、颜色滤镜 | API ≥ 31 | 支持 |
| 透镜折射、着色器高光 | API ≥ 33 | 支持 |

### 来源说明

基于 [Backdrop Catalog](https://github.com/Kyant0/AndroidLiquidGlass) 示例应用（v2.0.1）与
[官方文档](https://kyant.gitbook.io/backdrop) 构建，并对照 AOSP `RenderEffect` 源码交叉验证了
效果链的嵌套语义。

`assets/glass-ui/` 中的组件源码派生自上游 Apache-2.0 项目；`Ripple.kt` 派生自 Android 开源
项目（Apache-2.0），并保留了原始版权头。

---

## License

Apache-2.0 — see [`LICENSE`](./LICENSE) and the upstream
[AndroidLiquidGlass](https://github.com/Kyant0/AndroidLiquidGlass) repository.
