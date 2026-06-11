---
toolId: latency-checker
title: Keyboard Latency Checker
description: Estimate keyboard input event delay with current, average, best, and worst samples in milliseconds.
seoTitle: Keyboard Latency Test - Input Delay & MS Checker (Free)
seoDescription: >-
  Free keyboard latency checker: start the test, press keys, and see per-key delay samples in ms with average, best,
  worst, and a live log. Browser-local, no install.
keywords:
  - keyboard latency test
  - input lag test
  - keyboard ms test
  - key press delay
  - browser keyboard latency
howToUse:
  - Click **Start test** to begin sampling (inactive presses are ignored).
  - Press keys normally on your keyboard while the session is active.
  - Watch **Current** update for the latest press, and **Average**, **Best**, **Worst** over the whole session.
  - Skim the **log** for the last several key codes with their millisecond values.
  - Click **Stop** when finished, or **Clear** to wipe samples and the log.
faq:
  - question: What does this latency number mean?
    answer: >-
      Each sample is roughly performance.now() minus the key event timeStamp — an estimate of how long the browser took
      to deliver that keydown to your page. It is not full end-to-end hardware+display latency.
  - question: Why do results vary between presses?
    answer: >-
      Browser scheduling, system load, background tabs, and USB polling all affect individual samples. Take several
      presses and look at the average.
  - question: Is anything uploaded?
    answer: No. Samples stay in memory in your tab only.
  - question: Can I test mouse latency too?
    answer: This tool listens for keyboard keydown events only. Mouse-specific tests need pointer event tooling.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/latency-checker
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Keyboard Latency Checker

[**Open Keyboard Latency Checker on ZonoTools →**](https://zonotools.com/tools/latency-checker)

Estimate key press event delay with live MS samples.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/latency-checker](https://zonotools.com/tools/latency-checker) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `latency-checker` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Click **Start test** to begin sampling (inactive presses are ignored).
2. Press keys normally on your keyboard while the session is active.
3. Watch **Current** update for the latest press, and **Average**, **Best**, **Worst** over the whole session.
4. Skim the **log** for the last several key codes with their millisecond values.
5. Click **Stop** when finished, or **Clear** to wipe samples and the log.

[**Try it now →**](https://zonotools.com/tools/latency-checker)

---

## Guide

## Introduction

The **Keyboard Latency Checker** records a delay estimate on each key press while the test is **active**: roughly how long after the key event timestamp your JavaScript handler sees the keydown. Use it to **compare browsers, power profiles, or wired vs wireless** on the same machine — not as an absolute hardware spec.

## Purpose

- Spot unusually noisy or slow event delivery in the browser layer.
- Build intuition that a few milliseconds spread is normal.

## Key Features

- **Start / Stop / Clear** session controls with latest sample plus aggregate stats.
- Rolling **log** of recent key codes and delay estimates in milliseconds.
- Transparent disclaimer: measures **browser scheduling delay**, not display chain latency.

## Common Use Cases

- Comparing Chromium vs Safari vs Firefox on the same machine.
- Seeing whether “game mode” or plugged-in power changes event jitter.

## Best Practices

- Collect **20+ presses** before trusting averages; single spikes happen.
- Avoid running while heavy downloads or thermal throttling is active.

## Comparison metrics

| Metric | Meaning |
|--------|---------|
| **Current** | Latest sample — most volatile. |
| **Average** | Mean of all samples in the session — best single number for A/B. |
| **Best / Worst** | Min / max observed delay — shows spread. |
| **Log** | Recent key codes with ms values — helps spot outliers by key. |

Treat values as **relative browser timing**, not monitor input lag or esports-grade latency.
