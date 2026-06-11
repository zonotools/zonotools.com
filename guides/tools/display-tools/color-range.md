---
toolId: color-range
title: Color Range Test
description: >-
  Near-black ladders, near-white ladders, continuous ramps—expose limited (16–235) vs full-range (0–255) mishandling
  over HDMI DP.
seoTitle: Detect Limited vs Full RGB Range | ZonoTools
seoDescription: >-
  Client-side ladders merge when GPU panel handshake defaults to HDMI limited—match NVIDIA AMD console RGB range toggles
  systematically.
keywords:
  - limited rgb test
howToUse:
  - After GPU driver toggles rerun each mode— deltas should widen once both ends agree on FULL.
faq:
  - question: Does streaming affect this page?
    answer: Cloud streaming can inject transcoding tonal compression independent of HDMI handshake—isolate variables.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/color-range
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Color Range Test

[**Open Color Range Test on ZonoTools →**](https://zonotools.com/tools/color-range)

Near-black / near-white ladders and ramps to sniff limited HDMI (16–235) vs full RGB.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/color-range](https://zonotools.com/tools/color-range) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `color-range` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. After GPU driver toggles rerun each mode— deltas should widen once both ends agree on FULL.

[**Try it now →**](https://zonotools.com/tools/color-range)

---

## Guide

## Overview

Implements condensed reproduction of authoritative color-range article patterns so desktop technicians triage consoles + laptops uniformly.
