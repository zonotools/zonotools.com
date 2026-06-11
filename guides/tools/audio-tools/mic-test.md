---
toolId: mic-test
title: Mic Tester
description: Check microphone input with a browser level meter—no recording, no upload.
seoTitle: Mic Tester — Live Level Meter in Your Browser
seoDescription: >-
  Free microphone tester: grant mic access and watch live RMS level with a horizontal meter and peak hold for Zoom,
  Discord, Teams, or stream setup.
keywords:
  - mic test
  - microphone test online
  - microphone levels
howToUse:
  - Click Start mic and approve the microphone permission for this origin.
  - Speak normally and watch Current level move; Peak holds the highest recent percentage.
  - Click Stop to release microphone tracks before joining another conferencing app.
  - Safari/iOS may require HTTPS (or localhost) for getUserMedia to succeed.
faq:
  - question: Is audio saved or streamed to your servers?
    answer: No. The analyzer runs entirely in-browser; streams never leave your device.
  - question: Why does Peak never reset?
    answer: Peak is a session high-water mark tied to Start/stop resets when you restart the microphone.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/mic-test
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Mic Tester

[**Open Mic Tester on ZonoTools →**](https://zonotools.com/tools/mic-test)

Live microphone level meter and peak readout via Web Audio—no recording or upload.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/mic-test](https://zonotools.com/tools/mic-test) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `mic-test` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Click Start mic and approve the microphone permission for this origin.
2. Speak normally and watch Current level move; Peak holds the highest recent percentage.
3. Click Stop to release microphone tracks before joining another conferencing app.
4. Safari/iOS may require HTTPS (or localhost) for getUserMedia to succeed.

[**Try it now →**](https://zonotools.com/tools/mic-test)

---

## Guide

## Overview

Mic Tester derives level from RMS of the sampled waveform and amplifies moderately for readability—use it before calls to sanity-check polarity, phantom power, Bluetooth latency, or whether the OS routed to the headset mic instead of a USB podcast interface.
