---
toolId: what-is-my-device-pixel-ratio
title: What Is My Device Pixel Ratio
description: See your device pixel ratio (DPR) live with CSS vs physical resolution — Retina and HiDPI check.
seoTitle: What Is My Device Pixel Ratio? - DPR Checker Free
seoDescription: >-
  Find your device pixel ratio instantly. See DPR, CSS vs physical resolution, and HiDPI classification — read locally,
  updates when you zoom.
keywords:
  - what is my device pixel ratio
  - my device pixel ratio
  - device pixel ratio checker
  - what is my dpr
  - retina pixel ratio
  - screen dpr
howToUse:
  - Open the page — your device pixel ratio appears large at the top.
  - Use Ctrl/Cmd + or − to zoom and watch DPR change on some systems.
  - Click Copy to save the DPR value for CSS or image export settings.
faq:
  - question: What is my device pixel ratio?
    answer: >-
      Device pixel ratio (DPR) is window.devicePixelRatio — how many physical screen pixels map to one CSS pixel. A DPR
      of 2 means one CSS pixel is drawn with 2×2 physical pixels (typical Retina/HiDPI).
  - question: What is a normal device pixel ratio?
    answer: >-
      1 is standard desktop density. 2 is common on Retina Macs and many phones. 3 appears on some flagship phones.
      Fractional values (for example 1.25) often come from OS display scaling or browser zoom.
  - question: Why does DPR change when I zoom?
    answer: >-
      Browser zoom can affect reported DPR on some platforms because the relationship between CSS pixels and device
      pixels shifts. Refresh after resetting zoom to 100% for a baseline reading.
  - question: How do I calculate physical resolution?
    answer: >-
      Multiply CSS screen width and height by DPR. This page shows both CSS resolution and physical resolution in the
      details panel automatically.
  - question: What is the difference between DPR and screen resolution?
    answer: >-
      Screen resolution is width × height in CSS pixels. DPR is the multiplier to physical pixels. You need both to
      choose correct image asset sizes (@2x, @3x).
  - question: Is any data sent to a server?
    answer: No. DPR and screen values are read locally from window APIs. Nothing is uploaded.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/what-is-my-device-pixel-ratio
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# What Is My Device Pixel Ratio

[**Open What Is My Device Pixel Ratio on ZonoTools →**](https://zonotools.com/tools/what-is-my-device-pixel-ratio)

See your device pixel ratio (DPR) live with CSS vs physical resolution — Retina and HiDPI check.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/what-is-my-device-pixel-ratio](https://zonotools.com/tools/what-is-my-device-pixel-ratio) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `what-is-my-device-pixel-ratio` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page — your device pixel ratio appears large at the top.
2. Use Ctrl/Cmd + or − to zoom and watch DPR change on some systems.
3. Click Copy to save the DPR value for CSS or image export settings.

[**Try it now →**](https://zonotools.com/tools/what-is-my-device-pixel-ratio)

---

## Guide

## Introduction

**What Is My Device Pixel Ratio** shows your current `devicePixelRatio` front and center — the number that tells you whether you are on standard (1×), Retina (2×), or higher-density (3×) rendering, with CSS and physical resolution spelled out below.

DPR explains why a \"1920×1080\" screen looks sharp or soft, why `@2x` images matter, and why canvas and WebGL buffers need different sizes than CSS pixels. This page reads the live value from your browser with no install.

## Understanding device pixel ratio

**Device pixel ratio (DPR)** = physical pixels per CSS pixel.

| DPR | Label | Typical devices |
| --- | --- | --- |
| **1** | Standard | Many external monitors, older laptops |
| **2** | Retina / HiDPI | MacBook Retina, many phones |
| **3** | High-density | Some flagship phones |
| **1.25–1.5** | OS scaling | Windows display scale, fractional zoom |

Physical width ≈ `screen.width × DPR` (shown in the details panel).

## Common use cases

- **Choosing image assets** — export @2x/@3x icons when DPR is 2 or 3.
- **Canvas and WebGL** — set backing store dimensions using DPR for sharp rendering.
- **CSS `image-set()` and `resolution`** — verify which density rules apply.
- **QA across machines** — document DPR when a layout looks different on Retina vs non-Retina.

## Best practices

- Reset browser zoom to **100%** before recording a baseline DPR for documentation.
- Pair DPR with [what is my screen resolution](https://zonotools.comhttps://zonotools.com/tools/what-is-my-screen-resolution) for full display metrics.
- Use [what is my viewport size](https://zonotools.comhttps://zonotools.com/tools/what-is-my-viewport-size) for layout width — DPR does not replace viewport for breakpoints.
- For the all-in-one snapshot, open [device info](https://zonotools.comhttps://zonotools.com/tools/device-info).
