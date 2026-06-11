---
toolId: keyboard-double-click
title: Keyboard Chatter Detector
description: Detect keys that register twice from one press with adjustable threshold.
seoTitle: Keyboard Chatter Detector (Free & Local) | ZonoTools
seoDescription: >-
  Flag keys that fire twice within a chosen millisecond threshold — chatter testing for mechanical keyboards, locally in
  your browser.
keywords:
  - keyboard chatter
  - key double press
  - keyboard double click test
howToUse:
  - Select a **chatter threshold** — 30 ms (strict), 50 ms (standard), 80 ms (loose), or 150 ms (very loose).
  - Click **Start listening**.
  - >-
    Press keys **slowly, one deliberate press at a time** as instructed in the UI (repeat events from holding are
    ignored).
  - >-
    Review the table: for each key code see **total presses**, **chatter events**, and **minimum gap (ms)** between
    consecutive keydowns.
  - Click **Stop** when finished, or **Reset** to clear all rows and start a new session.
faq:
  - question: Why does holding a key not count?
    answer: The tool ignores OS key-repeat (event.repeat) so only intentional separate presses are analyzed.
  - question: Does chatter at 50 ms always mean a bad switch?
    answer: >-
      Not always — try strict threshold and many slow single presses. Compare before/after cleaning or replacing a
      switch.
  - question: Is data uploaded?
    answer: No. Counts are held in memory in your tab only.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/keyboard-double-click
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Keyboard Chatter Detector

[**Open Keyboard Chatter Detector on ZonoTools →**](https://zonotools.com/tools/keyboard-double-click)

Find keys that double-register within a configurable threshold.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/keyboard-double-click](https://zonotools.com/tools/keyboard-double-click) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `keyboard-double-click` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Select a **chatter threshold** — 30 ms (strict), 50 ms (standard), 80 ms (loose), or 150 ms (very loose).
2. Click **Start listening**.
3. Press keys **slowly, one deliberate press at a time** as instructed in the UI (repeat events from holding are ignored).
4. Review the table: for each key code see **total presses**, **chatter events**, and **minimum gap (ms)** between consecutive keydowns.
5. Click **Stop** when finished, or **Reset** to clear all rows and start a new session.

[**Try it now →**](https://zonotools.com/tools/keyboard-double-click)

---

## Guide

## Introduction

**Keyboard Chatter Detector** finds **double firings**: two keydown events closer than your **threshold** when you meant to press once. It reports per-key totals, chatter hits, and the smallest observed gap.

## Purpose

- Troubleshoot “phantom” repeats in games or chat.
- Compare keyboards or keycaps after maintenance.

## Key Features

- **Threshold presets** (30–150 ms) for how tight “double fire” must be to count.
- Per-key **totals**, **chatter count**, and **minimum gap** between presses.
- Ignores **key repeat** (`event.repeat`) so only deliberate taps are scored.

## Common Use Cases

- Investigating accidental double letters in chat or code editors.
- Before/after desoldering switches or blowing dust out of a board.

## Best Practices

- Tap intentionally **once per key per trial** — spamming breaks the mental model.
- Start at **50 ms standard**; tighten to 30 ms only once you trust the baseline.

## Comparison metrics

| Metric | Meaning |
|--------|---------|
| **Chatter events** | Count of gaps under the chosen threshold — compare at the **same threshold** across runs. |
| **Min gap (ms)** | Smallest observed interval — very low values strongly suggest bounce. |
| **Total presses** | Self-check: many presses per key increase confidence in the chatter rate. |
