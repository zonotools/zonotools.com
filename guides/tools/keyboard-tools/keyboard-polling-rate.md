---
toolId: keyboard-polling-rate
title: Keyboard Polling Rate Test
description: Estimate keyboard Hz from browser auto-repeat timing while holding a key.
seoTitle: Keyboard Polling Rate Test (Free & Local) | ZonoTools
seoDescription: Hold a key to sample OS repeat intervals and estimate Hz — comparative browser test, not firmware polling.
keywords:
  - keyboard polling rate test
  - keyboard hz test
  - polling rate estimator
howToUse:
  - Click the dashed focus area so the page receives keyboard input.
  - '**Press and hold any key** for several seconds — the tool collects intervals between **repeat** keydown events.'
  - Keep holding until **samples** grows and **avg interval / est. rate / min interval** stabilize.
  - Try another keyboard on the **same PC** and OS settings for a side-by-side comparison.
  - Click **Reset** to clear samples before another model or after reconnecting USB.
faq:
  - question: Why is Hz only ~30 on my gaming keyboard?
    answer: >-
      Browsers receive OS keyboard auto-repeat, which is often capped around 30 events per second on Windows. This reads
      repeat timing, not raw USB polling.
  - question: Can I get true 1000 Hz keyboard polling here?
    answer: No. This tool estimates from repeat intervals; use vendor software or HID traces for hardware-level polling.
  - question: Is data uploaded?
    answer: No. Samples stay in your browser tab.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/keyboard-polling-rate
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Keyboard Polling Rate Test

[**Open Keyboard Polling Rate Test on ZonoTools →**](https://zonotools.com/tools/keyboard-polling-rate)

Estimate Hz from OS auto-repeat timing while holding a key.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/keyboard-polling-rate](https://zonotools.com/tools/keyboard-polling-rate) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `keyboard-polling-rate` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Click the dashed focus area so the page receives keyboard input.
2. **Press and hold any key** for several seconds — the tool collects intervals between **repeat** keydown events.
3. Keep holding until **samples** grows and **avg interval / est. rate / min interval** stabilize.
4. Try another keyboard on the **same PC** and OS settings for a side-by-side comparison.
5. Click **Reset** to clear samples before another model or after reconnecting USB.

[**Try it now →**](https://zonotools.com/tools/keyboard-polling-rate)

---

## Guide

## Introduction

**Keyboard Polling Rate Test** measures **milliseconds between OS repeat events** while you hold a key, then shows **estimated Hz**. It reflects **auto-repeat scheduling**, not certified firmware USB polling — best for **same-system** comparisons.

## Purpose

- See whether two boards behave differently under the same OS repeat settings.
- Understand why browser tests never show true kHz-class keyboard polling.

## Key Features

- Samples **milliseconds between OS auto-repeat keydowns** while you hold a key.
- Surfaces **average interval**, **estimated Hz**, **minimum interval**, and sample count.
- Clear warning that this reflects **browser + OS repeat**, not USB firmware polling.

## Common Use Cases

- Showing beginners why JS never shows kHz keyboard polling directly.
- Comparing two boards on the **same OS repeat profile** for fairness.

## Best Practices

- Hold **one key steadily** for several seconds until sample count stabilizes.
- Press **Reset** between keyboards or after changing repeat delay in system settings.

## Comparison metrics

| Metric | Meaning |
|--------|---------|
| **Samples** | More repeat gaps → more stable average. |
| **Avg interval (ms)** | Mean time between repeats — `1000 / avg ≈ est. rate`. |
| **Est. rate (Hz)** | Derived repeat frequency visible to JavaScript. |
| **Min interval (ms)** | Shortest gap in the window — can show burstier repeat delivery. |

Compare keyboards on the **same computer** only; changing OS repeat delay/rate first invalidates cross-session numbers.
