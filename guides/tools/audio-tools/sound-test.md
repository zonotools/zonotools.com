---
toolId: sound-test
title: Sound Test
description: Pan-isolated sine playback with ping‑pong auto panning plus an eight-second logarithmic sweep from 100 Hz to 10 kHz.
seoTitle: Sound Test — Speaker & Headphone Channel Check
seoDescription: >-
  Play steady sine waves per channel configuration, automate left/right swapping, sweep through 100 Hz→10 kHz in eight
  seconds, and visualize active drivers—mirroring the classic KeyboardTester sound_test_tool layout.
keywords:
  - sound test speakers
  - left right audio test
howToUse:
  - >-
    Choose channel routing (including ping‑pong) before pressing Play unless you purposely want silent retargeting
    mid-session.
  - Adjust Frequency and Volume sliders; during sweeps Frequency follows automation automatically.
  - Sweep locks manual frequency edits until playback completes.
  - Changing the channel dropdown while audio runs restarts playback with new routing mirroring KeyboardTester UX.
faq:
  - question: Why does Ping‑pong still output both drivers sometimes?
    answer: >-
      True hard panning relies on StereoPanner in Web Audio plus proper hardware routing—some mono bluetooth modes
      collapse channels.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/sound-test
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Sound Test

[**Open Sound Test on ZonoTools →**](https://zonotools.com/tools/sound-test)

Left / right / both / ping‑pong channel check plus logarithmic sweep from 100 Hz to 10 kHz.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/sound-test](https://zonotools.com/tools/sound-test) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `sound-test` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Choose channel routing (including ping‑pong) before pressing Play unless you purposely want silent retargeting mid-session.
2. Adjust Frequency and Volume sliders; during sweeps Frequency follows automation automatically.
3. Sweep locks manual frequency edits until playback completes.
4. Changing the channel dropdown while audio runs restarts playback with new routing mirroring KeyboardTester UX.

[**Try it now →**](https://zonotools.com/tools/sound-test)

---

## Guide

## Overview

The implementation dual-runs sine oscillators into a stereo merger so level meters can mimic left/right excitation akin to Hardware loopback testing without requiring ASIO-exclusive drivers—ideal for diagnosing swapped TRS conductors or headsets missing one driver.
