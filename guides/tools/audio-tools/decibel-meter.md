---
toolId: decibel-meter
title: Decibel Meter
description: Relative SPL-style readings from your microphone plus peak and rolling average.
seoTitle: Decibel Meter — Browser Relative Loudness Gauge
seoDescription: >-
  Use your microphone for a pseudo dB meter with live value, rolling 100-sample average, and animated bar—explicitly
  labeled as uncorrected SPL for casual comparisons.
keywords:
  - decibel meter online
  - noise level checker
howToUse:
  - Tap Start meter and approve microphone capture.
  - Watch Current dB animate; Average smooths jitter; Peak stores the loudest instantaneous frame.
  - Toggle Stop before switching rooms so sample buffers reset cleanly.
faq:
  - question: How should I interpret the numeric readout?
    answer: >-
      It maps microphone RMS logarithmically with an offset (~+90 dB) so zeros sit near silence—do not cite these
      numbers alongside calibrated hardware SPL meters.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/decibel-meter
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Decibel Meter

[**Open Decibel Meter on ZonoTools →**](https://zonotools.com/tools/decibel-meter)

Relative dB SPL style readout from the mic with rolling average—browser-only comparison aid.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/decibel-meter](https://zonotools.com/tools/decibel-meter) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `decibel-meter` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Tap Start meter and approve microphone capture.
2. Watch Current dB animate; Average smooths jitter; Peak stores the loudest instantaneous frame.
3. Toggle Stop before switching rooms so sample buffers reset cleanly.

[**Try it now →**](https://zonotools.com/tools/decibel-meter)

---

## Guide

## Overview

This replication follows the KeyboardTester decibel_meter_tool math: RMS per animation frame feeds `20 log10(rms)`, clamps into 0–120, then drives both numeric readouts and a thermal-style progress bar keyed to instantaneous energy.
