---
toolId: polling-rate-test
title: Mouse Polling Rate Test
description: Estimate mouse polling frequency (Hz) from movement event timing.
seoTitle: Mouse Polling Rate Test (Hz Estimator) | ZonoTools
seoDescription: >-
  Estimate mouse polling rate in your browser by moving in the test zone. Track live Hz, average Hz, peak Hz, and sample
  count.
keywords:
  - mouse polling rate test
  - mouse hz test
  - 1000hz mouse test
howToUse:
  - Click Start.
  - >-
    Move the mouse continuously in circles or smooth strokes inside the test zone until enough samples are collected
    (watch the UI).
  - Observe live, average, and peak Hz while you move.
  - Click Reset to clear samples and run another test (e.g. after changing USB port or mouse).
faq:
  - question: Why is browser Hz lower than manufacturer software?
    answer: Browser event processing and OS scheduling can under-report hardware-level polling by a margin.
  - question: Can this distinguish 125Hz vs 1000Hz mice?
    answer: Yes, it is good for tier comparison even if exact values vary slightly.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/polling-rate-test
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Mouse Polling Rate Test

[**Open Mouse Polling Rate Test on ZonoTools →**](https://zonotools.com/tools/polling-rate-test)

Estimate Hz from mousemove timing in the browser (start/stop/restart).

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/polling-rate-test](https://zonotools.com/tools/polling-rate-test) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `polling-rate-test` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Click Start.
2. Move the mouse continuously in circles or smooth strokes inside the test zone until enough samples are collected (watch the UI).
3. Observe live, average, and peak Hz while you move.
4. Click Reset to clear samples and run another test (e.g. after changing USB port or mouse).

[**Try it now →**](https://zonotools.com/tools/polling-rate-test)

---

## Guide

## Introduction

**Mouse Polling Rate Test** estimates how often movement events arrive in the browser by timing pointer updates while you move. It will not match OEM software exactly but is useful for **tier checks** (e.g. 125 vs 500 vs 1000 Hz class).

## Purpose

- Quick A/B between mice or USB ports on the same PC.
- Sanity-check that a “1000 Hz” mode behaves differently from baseline in-browser.

## Key Features

- Live, average, and **peak Hz** style estimates from movement event timing.
- Designed for coarse **tier** checks (e.g. 125 vs 1000 Hz class mice).
- **Reset** clears samples for a fresh run after changing ports or mice.

## Common Use Cases

- Quick check that a “1 kHz” mode behaves differently from default on the same PC.
- Comparing hub vs motherboard USB behavior.

## Best Practices

- Move smoothly in circles during sampling; erratic stop-go motion adds variance.
- Expect **lower Hz in-browser than OEM software** — compare apples-to-apples only in this tool.

## Comparison metrics

| Metric | Meaning |
|--------|---------|
| **Live / average Hz** | Representative polling under continuous motion — compare with the **same movement style**. |
| **Peak Hz** | Short spikes can exceed the average during fast flicks. |
| **Vs manufacturer spec** | Browser + OS scheduling often lands **below** the marketing number — focus on bucket differences, not a few Hz. |

**Tip:** Use this for **tier** comparison; arguing single-digit Hz differences in the browser is usually noise.
