---
toolId: mouse-lod
title: Mouse LOD Test
description: Measure cursor displacement when lifting and re-entering to assess lift-off distance behavior.
seoTitle: Mouse LOD Test (Lift-Off Distance) | ZonoTools
seoDescription: >-
  Test effective mouse lift-off distance by tracking cursor drift between lift and re-entry points across multiple
  samples.
keywords:
  - mouse lod test
  - lift off distance test
  - mouse cursor drift lift test
howToUse:
  - Move normally inside the tracking canvas to establish a comfortable baseline.
  - Lift the mouse off the pad, then set it down gently without intentional rotation.
  - Repeat **at least five** lift-and-place cycles as recommended for a stable average.
  - Read average cursor displacement between lift and touchdown and the LOD-style verdict.
  - Optionally repeat after changing pad material, feet, or LOD settings in the mouse software.
faq:
  - question: What is considered good LOD for FPS?
    answer: Lower displacement is generally better for low-sensitivity FPS play, especially during frequent repositioning.
  - question: Do mouse pad surfaces affect this test?
    answer: Yes. Surface texture and color can change effective tracking behavior and measured drift.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/mouse-lod
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Mouse LOD Test

[**Open Mouse LOD Test on ZonoTools →**](https://zonotools.com/tools/mouse-lod)

Lift and re-enter the tracking area five times to average cursor drift.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/mouse-lod](https://zonotools.com/tools/mouse-lod) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `mouse-lod` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Move normally inside the tracking canvas to establish a comfortable baseline.
2. Lift the mouse off the pad, then set it down gently without intentional rotation.
3. Repeat **at least five** lift-and-place cycles as recommended for a stable average.
4. Read average cursor displacement between lift and touchdown and the LOD-style verdict.
5. Optionally repeat after changing pad material, feet, or LOD settings in the mouse software.

[**Try it now →**](https://zonotools.com/tools/mouse-lod)

---

## Guide

## Introduction

**Mouse LOD Test** estimates practical **lift-off** behavior: how much the cursor shifts between taking the mouse off the pad and putting it back — important for low-sens players who reposition often.

## Purpose

- Compare mice, feet thickness, or pad surfaces.
- See if landing error after a lift is large enough to hurt aim.

## Key Features

- Multiple **lift-and-place** samples averaged for practical displacement.
- Works as a browser-side sanity check for competitive FPS players who lift often.
- Surface-aware — change pad and re-measure.

## Common Use Cases

- Low-sensitivity aim styles with frequent resets off the mouse.
- After changing skates thickness or mouse feet material.

## Best Practices

- Lift vertically and place gently — slamming down skews one sample.
- Take **at least five** cycles as the UI suggests before trusting the average.

## Comparison metrics

| Metric | Meaning |
|--------|---------|
| **Average displacement (px)** | Lower is usually better for controlled re-placements; compare **same lift style**. |
| **Sample count** | More lifts average out one sloppy touchdown. |
| **Pad / feet A/B** | Same mouse, different pad: a big gap usually means surface or glide interaction, not just LOD firmware. |
