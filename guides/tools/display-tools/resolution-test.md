---
toolId: resolution-test
title: Screen Resolution Test
description: >-
  Live browser snapshot enumerating viewport, availRect, DPI scaling, HDR-adjacent color depth cues, locales, coarse
  network hints.
seoTitle: Screen Resolution Diagnostics Online | ZonoTools
seoDescription: >-
  Client-side instrumentation for inner vs outer widths, HiDPI multipliers, locale bundle, Navigator.connection
  effectiveType—all without uploads.
keywords:
  - screen resolution test browser
howToUse:
  - Resize the window mid-session to observe event-driven recounting (when supported).
faq:
  - question: Why mismatch vs Windows settings?
    answer: >-
      Per-monitor scaling tiers, DPI virtualization, kiosk shells, browser zoom, OS overrides can each alter reported
      CSS pixel domains.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/resolution-test
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Screen Resolution Test

[**Open Screen Resolution Test on ZonoTools →**](https://zonotools.com/tools/resolution-test)

Browser-reported viewport, screen geometry, pixel ratio, and color depth diagnostics.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/resolution-test](https://zonotools.com/tools/resolution-test) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `resolution-test` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Resize the window mid-session to observe event-driven recounting (when supported).

[**Try it now →**](https://zonotools.com/tools/resolution-test)

---

## Guide

## Overview

The table logs API surfaces helpful when remote-debugging docking station bandwidth issues tied to unintended resolution downshifts.
