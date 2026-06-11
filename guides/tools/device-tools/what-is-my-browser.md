---
toolId: what-is-my-browser
title: What Is My Browser
description: Instantly see which browser and version you are using, plus the engine, operating system, and full user agent string.
seoTitle: What Is My Browser? - Check Browser Name & Version Free
seoDescription: >-
  Find out what browser you are using in one click. See your browser name, version, layout engine, OS, and full user
  agent — detected locally, nothing uploaded.
keywords:
  - what is my browser
  - what browser am i using
  - my browser version
  - what browser version do i have
  - check my browser
  - browser checker
howToUse:
  - Open this page in the browser you want to identify — the result appears automatically at the top.
  - >-
    Read the large headline for your browser name and version, then check the Details card for engine, OS, and device
    type.
  - Use the Copy button to grab your full user agent string for a bug report or support ticket.
faq:
  - question: What browser am I using right now?
    answer: >-
      The headline at the top of this page shows your browser name and version, detected from your current session — for
      example "Chrome 124" or "Safari 17.4". It updates whenever you reload the page.
  - question: How do I find my browser version?
    answer: >-
      Your full version is shown under the Version row in the Details card. The major number (the part before the first
      dot) is what most compatibility requirements like "Chrome 120+" refer to.
  - question: Is my browser up to date?
    answer: >-
      Compare the version shown here with the latest release for your browser. If your major version is several releases
      behind, open your browser's About page to update — outdated browsers miss security fixes.
  - question: What is a user agent string?
    answer: >-
      The user agent is the text your browser sends with every request to identify itself. It encodes the browser,
      engine, and OS. You can copy yours here to paste into logs or a User Agent Parser.
  - question: Why does my browser version look wrong?
    answer: >-
      Modern browsers freeze or reduce the user agent for privacy, so the reported version may be rounded or capped. The
      detection here reflects what the browser exposes, not necessarily the exact build.
  - question: Is any data sent to a server?
    answer: >-
      No. Detection runs entirely in your browser using standard Web APIs. Your browser details are never uploaded,
      logged, or stored.
lastReviewed: '2026-05-30'
status: published
liveUrl: https://zonotools.com/tools/what-is-my-browser
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# What Is My Browser

[**Open What Is My Browser on ZonoTools →**](https://zonotools.com/tools/what-is-my-browser)

Instantly detect your browser name, version, engine, OS, and full user agent — read locally in your browser.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/what-is-my-browser](https://zonotools.com/tools/what-is-my-browser) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `what-is-my-browser` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open this page in the browser you want to identify — the result appears automatically at the top.
2. Read the large headline for your browser name and version, then check the Details card for engine, OS, and device type.
3. Use the Copy button to grab your full user agent string for a bug report or support ticket.

[**Try it now →**](https://zonotools.com/tools/what-is-my-browser)

---

## Guide

## Introduction

**What Is My Browser** answers a simple question instantly: *which browser am I using, and what version is it?* Open the page and the large headline shows your browser name and version right away — no settings menus, no digging through an About dialog.

Knowing your exact browser matters more than it seems. Support teams ask for it, web apps gate features behind minimum versions, and many "this site looks broken" problems trace back to an outdated or unusual browser. This tool reads that information directly from your current session and presents it in plain language.

## What this tool detects

The result is grouped so you can scan it quickly:

| Field | What it tells you |
| --- | --- |
| **Browser** | The browser family — Chrome, Safari, Firefox, Edge, Opera, etc. |
| **Version** | The full version string, with the major number used for compatibility checks. |
| **Engine** | The layout/rendering engine (Blink, WebKit, Gecko) and its version. |
| **Operating system** | The OS the browser is running on (Windows, macOS, iOS, Android, Linux). |
| **Device type** | Whether you are on desktop, mobile, tablet, or another profile. |
| **User agent** | The raw string your browser sends to every website. |

## How browser detection works

Your browser advertises itself through the **user agent string** and, on modern Chromium browsers, through **User-Agent Client Hints**. This tool parses that information the same way analytics and feature-detection scripts do, then formats it into readable rows.

Because the data comes from your live session, it reflects exactly what websites see when you visit them — including any privacy reductions your browser applies.

## Common use cases

- **Filing a bug report** — paste your browser, version, and user agent so developers can reproduce the issue.
- **Checking a minimum requirement** — confirm you meet a "needs Chrome 120+" or "Safari 16+" gate before troubleshooting.
- **Verifying an update** — make sure a browser update actually took effect.
- **Helping someone remotely** — ask a non-technical user to open this page and read one line instead of navigating menus.

## Best practices

- Run the check **in the browser that has the problem** — incognito windows and different profiles can report differently if extensions or settings differ.
- Treat the **major version** as the number that matters for compatibility; the trailing build digits rarely affect support requirements.
- If you need to analyze a user agent from someone else's logs instead of your own, use the [user agent parser](https://zonotools.comhttps://zonotools.com/tools/user-agent-parser).
- For a complete picture of your environment — screen size, timezone, hardware — open the [device info](https://zonotools.comhttps://zonotools.com/tools/device-info) tool, or check [what is my timezone](https://zonotools.comhttps://zonotools.com/tools/what-is-my-timezone) for time-related settings.
