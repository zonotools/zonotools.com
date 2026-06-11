---
toolId: am-i-incognito
title: Am I Incognito
description: 'Heuristic private/incognito detection: Chromium file-system probe plus IndexedDB hints for Safari.'
seoTitle: Am I Incognito? - Private Browsing Check Free
seoDescription: >-
  Check if you are likely in incognito or private browsing. Chromium temporary file-system probe and IndexedDB hints —
  browsers hide a reliable flag from websites.
keywords:
  - am i incognito
  - private browsing detector
  - incognito mode check
  - am i in private mode
  - detect incognito
  - private window test
howToUse:
  - Open the page in the window you want to test — normal or private/incognito.
  - Read Likely yes, Likely no, or Cannot tell and the signal list.
  - Compare by opening the same page in a normal window and Refreshing both.
faq:
  - question: Am I in incognito mode?
    answer: >-
      Websites cannot read a standard trustworthy incognito flag. On Chrome and Chromium browsers we probe whether
      temporary file storage is allowed (blocked in Incognito). Safari Private may show IndexedDB failures. Treat the
      headline as a hint, not proof.
  - question: Why can’t websites know for sure?
    answer: >-
      Browsers intentionally limit fingerprinting of private mode to protect users. Any reliable detection would become
      a tracking vector, so vendors keep changing behavior.
  - question: Why does normal mode say likely incognito?
    answer: >-
      Older versions used storage quota alone, which often misread normal Chrome. If you still see a wrong result,
      compare against a known normal window on the same browser and report your browser version.
  - question: Does private mode hide my IP?
    answer: >-
      No. Your public IP, ISP, and most network checks are the same. Use [what is my IP](/tools/what-is-my-ip) — VPN is
      separate from incognito.
  - question: Are cookies saved in incognito?
    answer: >-
      Session cookies may exist until you close the private window; they are cleared afterward. First-party cookies may
      still work briefly — see [am I blocking cookies](/tools/am-i-blocking-cookies).
  - question: Is data from this test stored?
    answer: No. Heuristics run locally; a temporary IndexedDB probe database is deleted if creation succeeds.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/am-i-incognito
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Am I Incognito

[**Open Am I Incognito on ZonoTools →**](https://zonotools.com/tools/am-i-incognito)

Heuristic private/incognito detection: Chromium file-system probe and IndexedDB hints.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/am-i-incognito](https://zonotools.com/tools/am-i-incognito) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `am-i-incognito` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page in the window you want to test — normal or private/incognito.
2. Read Likely yes, Likely no, or Cannot tell and the signal list.
3. Compare by opening the same page in a normal window and Refreshing both.

[**Try it now →**](https://zonotools.com/tools/am-i-incognito)

---

## Guide

## Introduction

**Am I Incognito** collects **weak signals** that sometimes correlate with private or incognito browsing — a Chromium temporary file-system probe (Chrome Incognito blocks it) and IndexedDB behavior (Safari Private) — and reports **Likely yes**, **Likely no**, or **Cannot tell**. No website can honestly guarantee incognito detection; browsers deliberately avoid exposing a reliable flag.

People open private windows for sensible reasons, and sites sometimes want to adjust paywalls or analytics when they guess private mode. This page is educational: it shows why detection is fuzzy and how browsers differ, not a surveillance tool.

## Why detection is intentionally hard

| Browser | Rough behavior |
| --- | --- |
| **Chrome Incognito** | Temporary file system (`webkitRequestFileSystem`) denied |
| **Safari Private** | Historically restricted IndexedDB in some versions |
| **Firefox Private** | Fewer reliable signals — may show “Cannot tell” |
| **Normal Chromium** | File system probe succeeds; headline usually “Likely no” |

Vendors patch leaks when sites abuse them — expect results to change between versions.

## What the signals mean

- **Temporary file system blocked** — strong Incognito signal in Chrome and Chromium.
- **Temporary file system allowed** — typical of a normal Chromium profile.
- **IndexedDB blocked** — may indicate Safari private mode or strict privacy settings.
- **Storage quota** — shown for context only; not used alone to decide Incognito.

## Common use cases

- **QA** — verify how your web app behaves in private windows vs normal.
- **Privacy literacy** — learn that incognito ≠ anonymous on the network.
- **Compare windows** — open tool in normal and private side by side.
- **After browser update** — see if heuristics shifted.

## Best practices

- Never rely on this for **security decisions** — use proper auth and HTTPS instead.
- Assume **ISP, employer, and sites** still see your IP; incognito mainly limits local history and some persistence.
- For VPN/tunnel questions, use [am I using VPN](https://zonotools.comhttps://zonotools.com/tools/am-i-using-vpn).
- For fingerprint and tracking surface, see [what is my fingerprint](https://zonotools.comhttps://zonotools.com/tools/what-is-my-fingerprint) and [device info](https://zonotools.comhttps://zonotools.com/tools/device-info).
