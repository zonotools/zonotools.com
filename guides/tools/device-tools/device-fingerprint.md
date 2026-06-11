---
toolId: device-fingerprint
title: Device Fingerprint
description: Screen, viewport, touch, and hardware hints hashed into a device fingerprint ID.
seoTitle: Device Fingerprint Test - Screen & Hardware Hash Free
seoDescription: >-
  Hash screen size, DPR, viewport, touch points, CPU cores, and device memory into a device fingerprint ID — computed
  locally.
keywords:
  - device fingerprint
  - device fingerprint test
  - hardware fingerprint browser
  - screen fingerprint
  - device fingerprint hash
  - browser hardware fingerprint
howToUse:
  - Open the page on the device you want to test — ID appears automatically.
  - Resize the window or rotate mobile, then Refresh to see viewport changes.
  - Copy the ID for privacy audits or QA notes.
faq:
  - question: What is a device fingerprint?
    answer: >-
      Device fingerprinting combines display geometry (screen, viewport, DPR), touch capability, and hardware hints (CPU
      cores, device memory) to distinguish devices even when cookies are cleared.
  - question: Does this include canvas or WebGL?
    answer: >-
      No — this page hashes **hardware/display signals only**. Use [canvas fingerprint](/tools/canvas-fingerprint) and
      [WebGL fingerprint](/tools/webgl-fingerprint) for rendering layers.
  - question: Why did my ID change after resize?
    answer: >-
      Viewport dimensions are part of the hash. Fullscreen and window size affect the fingerprint — trackers often read
      innerWidth/innerHeight too.
  - question: Is device memory accurate?
    answer: >-
      navigator.deviceMemory is rounded and may be undefined in Firefox/Safari. When unknown, the table shows unknown —
      still a signal.
  - question: Same as What Device Am I Using?
    answer: >-
      [What device am I using](/tools/what-device-am-i-using) labels vendor/model from UA. This tool hashes **screen and
      hardware hints** for fingerprint education.
  - question: Uploaded to your servers?
    answer: No. All values are read from standard Web APIs in your browser locally.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/device-fingerprint
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Device Fingerprint

[**Open Device Fingerprint on ZonoTools →**](https://zonotools.com/tools/device-fingerprint)

Screen, viewport, touch, and hardware hints hashed into a device fingerprint ID.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/device-fingerprint](https://zonotools.com/tools/device-fingerprint) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `device-fingerprint` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page on the device you want to test — ID appears automatically.
2. Resize the window or rotate mobile, then Refresh to see viewport changes.
3. Copy the ID for privacy audits or QA notes.

[**Try it now →**](https://zonotools.com/tools/device-fingerprint)

---

## Guide

## Introduction

**Device Fingerprint** hashes **display and hardware-hint signals** — screen resolution, available area, orientation, viewport size, device pixel ratio, touch points, coarse pointer media query, hardware concurrency, and device memory when exposed. Trackers merge this layer with canvas, WebGL, and browser UA data to re-identify visitors.

Rotating a phone or resizing a desktop window can change viewport fields and therefore the ID — mirroring real-world tracker behavior.

## Signals in this hash

| Signal | Source |
| --- | --- |
| **Screen & avail area** | `window.screen` |
| **Orientation** | Screen orientation type |
| **Viewport** | `innerWidth` × `innerHeight` |
| **DPR** | `devicePixelRatio` |
| **Touch** | `maxTouchPoints`, `(pointer: coarse)` |
| **Hardware hints** | `hardwareConcurrency`, `deviceMemory` |
| **Device class** | UA device type token |

## Common use cases

- **Mobile vs desktop compare** — same account, two form factors, two IDs.
- **Zoom / scaling audit** — OS display scaling changes DPR and sometimes viewport reporting.
- **Privacy mode** — see which hardware hints remain in private browsing.
- **Stacked review** — combine with [browser fingerprint](https://zonotools.comhttps://zonotools.com/tools/browser-fingerprint) for full picture.

## Best practices

- Refresh after **rotation** on phones/tablets if testing responsive fingerprint stability.
- Pair with [what is my screen resolution](https://zonotools.comhttps://zonotools.com/tools/what-is-my-screen-resolution) for live resolution detail without hashing.
- For coarse combined hash including canvas/WebGL, use [what is my fingerprint](https://zonotools.comhttps://zonotools.com/tools/what-is-my-fingerprint).
- Device fingerprint alone is rarely unique — risk rises when sites **combine** layers.
