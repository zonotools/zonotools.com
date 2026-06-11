---
toolId: mouse-drift
title: Mouse Drift Test
description: Measure idle cursor drift and jitter while your hand is off the mouse.
seoTitle: Mouse Drift Test (Sensor Jitter Check) | ZonoTools
seoDescription: >-
  Run timed drift checks and measure total cursor drift, max event delta, and sample count to detect possible sensor
  instability.
keywords:
  - mouse drift test
  - mouse jitter test
  - sensor stability test
howToUse:
  - Choose a sampling duration and press Start.
  - Do **not** touch the mouse during the countdown and capture window.
  - Let the tool record pointer jitter on your current surface and lighting.
  - When finished, read total drift, max event delta, sample count, and the verdict.
  - Repeat on another pad or USB port if you are comparing setups.
faq:
  - question: Can surface type affect drift?
    answer: Yes. Some sensors behave differently on glossy, transparent, or very dark surfaces.
  - question: Does any movement always mean a bad mouse?
    answer: Not necessarily. Very small drift can be normal noise depending on environment and sensor.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/mouse-drift
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Mouse Drift Test

[**Open Mouse Drift Test on ZonoTools →**](https://zonotools.com/tools/mouse-drift)

Sample pointer jitter with your hand off the mouse for several seconds.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/mouse-drift](https://zonotools.com/tools/mouse-drift) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `mouse-drift` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Choose a sampling duration and press Start.
2. Do **not** touch the mouse during the countdown and capture window.
3. Let the tool record pointer jitter on your current surface and lighting.
4. When finished, read total drift, max event delta, sample count, and the verdict.
5. Repeat on another pad or USB port if you are comparing setups.

[**Try it now →**](https://zonotools.com/tools/mouse-drift)

---

## Guide

## Introduction

**Mouse Drift Test** measures pointer movement while the mouse is **idle** — no hand contact — to surface electrical noise, vibration, or incompatible pads.

## Purpose

- Compare different **mouse pads** or **lift-off height** settings.
- Investigate suspected sensor instability at rest.

## Key Features

- Idle **cursor path integration** while your hand stays off the mouse.
- Reports total drift, **max step**, samples, and a plain-language verdict.
- Highlights sensor vs environment issues without installing drivers.

## Common Use Cases

- Shiny, glass, or textured pads that might confuse certain sensors.
- Comparing wired vs wireless behavior when idle on the same pad.

## Best Practices

- Remove desk vibration (phones, speakers) during capture windows.
- Test twice: once at LOD height you actually play with.

## Comparison metrics

| Metric | Meaning |
|--------|---------|
| **Total drift (px)** | Integrated idle movement — compare using the **same duration** and mouse position on the pad. |
| **Max event delta** | Largest single-step jump — can indicate vibration spikes. |
| **Environment** | Always note pad, lighting, and desk vibration; changing the pad can completely change results. |

Very small drift can be normal — rank **relative** results more than an absolute threshold alone.
