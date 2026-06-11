---
toolId: edpi-calc
title: eDPI Calculator
description: Calculate effective DPI and cm/360 from DPI, sensitivity, and yaw.
seoTitle: eDPI Calculator (with cm/360) | ZonoTools
seoDescription: Compute eDPI instantly from mouse DPI and in-game sensitivity, plus estimated cm/360 using configurable yaw.
keywords:
  - edpi calculator
  - cm 360 calculator
  - mouse sensitivity math
howToUse:
  - Enter your mouse DPI.
  - Enter your in-game sensitivity.
  - >-
    Adjust **yaw (radians per count)** if your title uses a different m_yaw than the default Source-style 0.022 — check
    game docs or config.
  - Read **eDPI** and **cm/360°** from the outputs.
  - When comparing with friends, align yaw first; cm/360 is only comparable when yaw matches.
faq:
  - question: What is eDPI?
    answer: eDPI is effective DPI, calculated as DPI multiplied by in-game sensitivity.
  - question: What is cm/360?
    answer: cm/360 estimates how many centimeters of mouse movement are needed for a full 360-degree turn.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/edpi-calc
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# eDPI Calculator

[**Open eDPI Calculator on ZonoTools →**](https://zonotools.com/tools/edpi-calc)

Compute effective DPI and cm/360 from DPI, in-game sens, and yaw.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/edpi-calc](https://zonotools.com/tools/edpi-calc) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `edpi-calc` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Enter your mouse DPI.
2. Enter your in-game sensitivity.
3. Adjust **yaw (radians per count)** if your title uses a different m_yaw than the default Source-style 0.022 — check game docs or config.
4. Read **eDPI** and **cm/360°** from the outputs.
5. When comparing with friends, align yaw first; cm/360 is only comparable when yaw matches.

[**Try it now →**](https://zonotools.com/tools/edpi-calc)

---

## Guide

## Introduction

**eDPI Calculator** computes **eDPI = DPI × in-game sensitivity** and estimates **cm per 360° turn** using a configurable yaw value — common for competitive FPS sensitivity setup.

## Purpose

- Translate “feel” between DPI and sens while keeping the same effective sensitivity.
- Share comparable numbers using **eDPI** or **cm/360** when yaw is agreed.

## Key Features

- Instant **eDPI** from DPI × in-game sensitivity.
- **cm/360°** estimate with configurable **yaw** (Source-style default for FPS players).
- Pure math — no uploads.

## Common Use Cases

- Converting sensitivity when copying a friend’s settings.
- Turning DPI changes into “how many cm for a 360°” for desk sizing.

## Best Practices

- Set **yaw** to match your game engine or cm/360 will be wrong across titles.
- Treat cm/360 as a practical estimate — in-game FOV and acceleration layers still change feel.

## Comparison metrics

| Metric | When to compare |
|--------|------------------|
| **eDPI** | Rough cross-player comparison when everyone uses the same yaw model (or accepts approximation). |
| **cm/360°** | Best practical analog for desk space — same cm/360 usually feels closest for turning, within the model’s limits. |

**Note:** cm/360 depends on **yaw**. Comparing two games with different yaw without adjusting the field invalidates the comparison.
