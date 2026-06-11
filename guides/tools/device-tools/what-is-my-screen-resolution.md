---
toolId: what-is-my-screen-resolution
title: What Is My Screen Resolution
description: See your monitor screen resolution in pixels, plus available area, physical pixels, and orientation.
seoTitle: What Is My Screen Resolution? - Monitor Resolution Free
seoDescription: >-
  Find your screen resolution instantly. See width × height in pixels, available area, physical pixels with DPR, and
  orientation — updates live in your browser.
keywords:
  - what is my screen resolution
  - my screen resolution
  - monitor resolution
  - screen size in pixels
  - display resolution checker
  - what resolution is my screen
howToUse:
  - Open the page — your screen resolution appears at the top as width × height.
  - Resize the window or rotate a phone/tablet to watch values update live.
  - Click Copy to save the resolution for a bug report or game settings.
faq:
  - question: What is my screen resolution?
    answer: >-
      The headline shows screen.width × screen.height in CSS pixels — the resolution your operating system reports to
      the browser for the display. For example 1920 × 1080 on a Full HD monitor.
  - question: What is the difference between screen and viewport resolution?
    answer: >-
      Screen resolution is the full display size. Viewport size is only the browser's content area (usually smaller when
      toolbars and tabs are visible). Use what is my viewport size for the layout viewport.
  - question: What are physical pixels?
    answer: >-
      Physical pixels multiply CSS pixels by device pixel ratio (DPR). A 1920×1080 screen at 2× DPR has 3840×2160
      physical pixels — important for Retina and HiDPI displays.
  - question: Why is available area smaller than full resolution?
    answer: >-
      screen.availWidth and availHeight exclude taskbars, docks, and notches. The full resolution row uses the complete
      reported display size.
  - question: Does zoom change screen resolution?
    answer: >-
      Browser zoom affects viewport and sometimes DPR reporting, but screen.width/height usually stay the same. OS
      display scaling can affect DPR and perceived sharpness.
  - question: Is any data sent to a server?
    answer: No. Values are read from window.screen in your browser. Nothing is uploaded.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/what-is-my-screen-resolution
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# What Is My Screen Resolution

[**Open What Is My Screen Resolution on ZonoTools →**](https://zonotools.com/tools/what-is-my-screen-resolution)

See your monitor screen resolution in pixels, plus available area, physical pixels, and orientation.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/what-is-my-screen-resolution](https://zonotools.com/tools/what-is-my-screen-resolution) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `what-is-my-screen-resolution` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page — your screen resolution appears at the top as width × height.
2. Resize the window or rotate a phone/tablet to watch values update live.
3. Click Copy to save the resolution for a bug report or game settings.

[**Try it now →**](https://zonotools.com/tools/what-is-my-screen-resolution)

---

## Guide

## Introduction

**What Is My Screen Resolution** shows the pixel dimensions of your display — width × height — as soon as you open the page, with available area, physical pixel dimensions, device pixel ratio, and orientation in the details panel.

Screen resolution matters for games, video export presets, remote desktop setup, and responsive design QA. It is not the same as viewport size (the browser chrome eats space). This page focuses on the **monitor** dimensions your OS reports.

## Screen vs viewport vs physical

| Measure | API | Typical use |
| --- | --- | --- |
| **Screen resolution** | `screen.width` × `screen.height` | Full display size |
| **Available area** | `screen.availWidth` × `availHeight` | Usable space minus taskbar |
| **Viewport** | `window.innerWidth` × `innerHeight` | Layout area for CSS |
| **Physical pixels** | screen size × `devicePixelRatio` | Sharp assets on Retina |

## Common use cases

- **Game and app settings** — match in-game resolution to your monitor's reported size.
- **Screen sharing** — tell collaborators your display dimensions.
- **Buying a monitor** — verify the OS sees the expected resolution after setup.
- **Design handoff** — document test machine resolution for QA.

## Best practices

- Compare **screen resolution** here with **viewport size** on [what is my viewport size](https://zonotools.comhttps://zonotools.com/tools/what-is-my-viewport-size) when debugging responsive layouts.
- Pair with [what is my device pixel ratio](https://zonotools.comhttps://zonotools.com/tools/what-is-my-device-pixel-ratio) for Retina/HiDPI asset decisions.
- For a full device snapshot, open [device info](https://zonotools.comhttps://zonotools.com/tools/device-info).
