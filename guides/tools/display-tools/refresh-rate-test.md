---
toolId: refresh-rate-test
title: Refresh Rate Probe
description: >-
  Sample sequential animation-frame timing to infer how steadily the compositor aligns with VSYNC—not a substitute for
  DSC lab gear but handy for regressions.
seoTitle: Browser Refresh Timing Probe vs Monitor Hz | ZonoTools
seoDescription: >-
  Approximate redraw cadence with a few hundred RAF samples; useful when comparing laptops, docks, HDR modes, or
  power-saving ladders.
keywords:
  - refresh rate test browser
  - estimate hz javascript
howToUse:
  - Click Measure ~180 frames once the GPU is warmed up.
  - Keep the tab focused; background throttling lowers timing fidelity.
  - Compare before/after toggling VSync, fullscreen, HDR, eco mode, or eGPU docks.
faq:
  - question: Why doesn’t Hz match OSD readout?
    answer: >-
      We measure RAF spacing in software; OS compositing, multiplexing docks, fractional scaling, thermal limits, or
      forced frame caps move the headline number.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/refresh-rate-test
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Refresh Rate Probe

[**Open Refresh Rate Probe on ZonoTools →**](https://zonotools.com/tools/refresh-rate-test)

Estimate animation frame cadence versus display refresh timing in-browser.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/refresh-rate-test](https://zonotools.com/tools/refresh-rate-test) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `refresh-rate-test` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Click Measure ~180 frames once the GPU is warmed up.
2. Keep the tab focused; background throttling lowers timing fidelity.
3. Compare before/after toggling VSync, fullscreen, HDR, eco mode, or eGPU docks.

[**Try it now →**](https://zonotools.com/tools/refresh-rate-test)

---

## Guide

## Introduction

**Refresh Rate Probe** leverages `requestAnimationFrame` deltas to summarize **median milliseconds per compositor flip** plus an implied Hz. Treat it like a directional hint when validating settings—not as formal metrology.

## Purpose

- Compare **Eco vs Performance** tiers on laptops.
- Check whether docks or KVMs insert unexpected cadence jitter.
