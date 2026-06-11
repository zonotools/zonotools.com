---
toolId: webcam-test
title: Webcam Tester
description: Start your camera in the browser, preview video, inspect resolution hints, and save PNG snapshots locally.
seoTitle: Webcam Tester — Live Preview & Camera Check (Browser, Free)
seoDescription: >-
  Free online webcam test: grant camera permission, preview live video with resolution and FPS hints from your browser,
  pick cameras and presets, capture PNG snapshots, and stop tracks anytime — no upload.
keywords:
  - webcam test
  - camera test online
  - webcam not working check
  - camera preview browser
howToUse:
  - Choose your camera from the dropdown (labels may appear only after permission is granted once).
  - >-
    Optionally pick a preferred resolution preset; the browser applies it as an ideal constraint, which may ignore
    impossible values.
  - >-
    Press Start webcam, verify the preview, and read Status, Resolution, Aspect ratio, Frame rate hints, and Device
    name.
  - >-
    Use Take snapshot for stills; removable thumbnails appear below. Download all saves every snapshot as PNG in quick
    succession.
  - Press Stop when finished to release camera tracks for other apps.
faq:
  - question: Is my webcam video sent to ZonoTools servers?
    answer: >-
      No. getUserMedia runs entirely in your tab. Snapshots use canvas.toDataURL in-browser; downloads are initiated
      locally.
  - question: Why does the browser block the camera?
    answer: >-
      You may need to tap Allow on the permission prompt, use HTTPS (or localhost), or close another application that
      locks the device (meetings, OBS, OS privacy toggles).
  - question: Why is the FPS field not exactly matching OBS or camera firmware?
    answer: >-
      Browsers expose frame-rate hints via MediaTrackSettings when available; some drivers omit precise values so the UI
      may round or fallback to sensible defaults.
  - question: Can I force 4K or 1080p?
    answer: >-
      The preset sends width/height constraints; if the lens, cable, hub, or driver cannot deliver it, Chrome or Safari
      silently negotiates lower settings.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/webcam-test
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Webcam Tester

[**Open Webcam Tester on ZonoTools →**](https://zonotools.com/tools/webcam-test)

Live camera preview with resolution, aspect, and FPS readouts; grab PNG snapshots locally.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/webcam-test](https://zonotools.com/tools/webcam-test) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `webcam-test` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Choose your camera from the dropdown (labels may appear only after permission is granted once).
2. Optionally pick a preferred resolution preset; the browser applies it as an ideal constraint, which may ignore impossible values.
3. Press Start webcam, verify the preview, and read Status, Resolution, Aspect ratio, Frame rate hints, and Device name.
4. Use Take snapshot for stills; removable thumbnails appear below. Download all saves every snapshot as PNG in quick succession.
5. Press Stop when finished to release camera tracks for other apps.

[**Try it now →**](https://zonotools.com/tools/webcam-test)

---

## Guide

## Introduction

**Webcam Tester** helps confirm that your operating system exposes a usable video device to Chromium, Safari, or Firefox: flip the preview on **Start webcam**, skim the status row for quick confirmation, optionally align multiple capture cards or internal vs USB cameras via the picker, grab reference stills prior to configuring Discord or Zoom inputs, then **Stop** to free the sensors.

Compared with heavyweight recording apps or OS-level troubleshooters that install drivers or background services, this tool stays constrained to `<video>` playback plus trivial canvas exports—ideal for kiosk machines, borrowed laptops after OS updates, and remote IT teams who merely need a binary “does the webcam enumerate?” verdict.

Unlike Webcam Mirror, this tester prioritizes readability of **settings metadata** alongside capture for comparison runs (before/after driver rollbacks).

## Workflow tips

Operate under the same lighting you expect for calls; dim rooms exaggerate grain and may mislead testers who interpret noise as autofocus instability. Prefer wired power on notebooks so USB buses do not throttle bandwidth mid-test.

## Outputs

Captured PNGs derive from canvas draws of whatever frame negotiated with the encoder—aspect follows the negotiated stream dimensions, typically 640×480 to 1080p across consumer setups.
