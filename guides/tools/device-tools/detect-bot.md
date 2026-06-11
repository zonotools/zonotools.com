---
toolId: detect-bot
title: Can You Detect Bot
description: Check if automation flags make your tab look like a bot to websites.
seoTitle: Can Websites Detect Bots? - Automation & Headless Check Free
seoDescription: >-
  Test navigator.webdriver, HeadlessChrome, and automation signals websites use to spot bots and scripted browsers —
  runs locally in your tab.
keywords:
  - can you detect bot
  - bot detection test
  - headless chrome detect
  - navigator webdriver test
  - automation detection browser
  - puppeteer detection
howToUse:
  - Open the page in a normal browser first — expect No or weak Partially signals.
  - Run the same URL in Puppeteer, Playwright, or Selenium to compare Yes signals.
  - Click Refresh after changing launch flags or stealth plugins.
faq:
  - question: Can websites detect Puppeteer or Playwright?
    answer: >-
      Often yes. `navigator.webdriver === true`, HeadlessChrome in the user agent, and other automation artifacts are
      common. Stealth plugins reduce but do not guarantee invisibility against modern anti-bot stacks.
  - question: Why does my normal Chrome say Partially?
    answer: >-
      A single weak signal — such as empty plugins on some setups — is not proof of automation. Read the bullet list;
      strong flags like webdriver matter more than one soft hint.
  - question: Is webdriver always true for bots?
    answer: >-
      For many default automation launches, yes. Patched drivers and some stealth modes try to hide it; dedicated
      anti-bot products use dozens of signals beyond this page.
  - question: Different from Can You Detect AI Crawler?
    answer: >-
      Yes. [Can you detect AI crawler](/tools/detect-ai-crawler) matches training-bot user agents like GPTBot. This page
      targets interactive automation (Selenium, headless browsers).
  - question: Can I use this to bypass bot detection?
    answer: >-
      This page is educational — it shows visible signals, not evasion techniques. Respect site terms and robots
      policies.
  - question: Is anything uploaded?
    answer: Checks run locally from JavaScript APIs available to any webpage.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/detect-bot
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Can You Detect Bot

[**Open Can You Detect Bot on ZonoTools →**](https://zonotools.com/tools/detect-bot)

Check if automation flags (webdriver, headless UA) make your tab look like a bot to websites.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/detect-bot](https://zonotools.com/tools/detect-bot) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `detect-bot` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page in a normal browser first — expect No or weak Partially signals.
2. Run the same URL in Puppeteer, Playwright, or Selenium to compare Yes signals.
3. Click Refresh after changing launch flags or stealth plugins.

[**Try it now →**](https://zonotools.com/tools/detect-bot)

---

## Guide

## Introduction

**Can You Detect Bot** checks **automation fingerprints** that JavaScript on a page can read — the same class of signals anti-bot products start with, including **`navigator.webdriver`** and **HeadlessChrome** user agents. Human browsers usually score **No** or **Partially**; default scripted browsers often score **Yes**.

Developers testing scrapers need to know what leaks. Site owners need to know why CAPTCHAs fire. This tool lists the browser-visible layer only — not server-side TLS or behavioral biometrics.

## Signals this page checks

| Signal | Typical meaning |
| --- | --- |
| **navigator.webdriver** | W3C automation flag — true in many drivers |
| **HeadlessChrome in UA** | Headless Chromium session |
| **Bot/automation UA keywords** | puppeteer, playwright, selenium tokens if present |
| **Empty plugins (desktop)** | Sometimes correlated with headless defaults |
| **Empty languages** | Unusual for real users; weak hint alone |

Strong combinations push **Yes**. One weak hint alone yields **Partially**, not a conviction.

## Yes vs Partially vs No

- **Yes** — strong automation markers present.
- **Partially** — soft hints only; could be a hardened normal browser or incomplete stealth.
- **No** — no meaningful automation flags in this tab’s JavaScript surface.

Commercial bot management adds canvas timing, mouse entropy, IP reputation, and challenge flows — far beyond this demo.

## Common use cases

- **CI smoke tests** — confirm staging allows your test browser or documents why it blocks.
- **Scraper debugging** — see which flags remain after launch options change.
- **Security training** — show why “headless” is not invisible.
- **Compare with AI crawlers** — bots that identify as GPTBot are covered under [can you detect AI crawler](https://zonotools.comhttps://zonotools.com/tools/detect-ai-crawler).

## Best practices

- Run once in **manual Chrome**, once in **automation**, and diff the signal list.
- Do not equate **No** here with guaranteed human traffic — sophisticated bots mimic real profiles.
- Pair with [what is my user agent](https://zonotools.comhttps://zonotools.com/tools/what-is-my-user-agent) to inspect the full UA string.
- For site-owner VPN/proxy detection, see [can you detect VPN](https://zonotools.comhttps://zonotools.com/tools/detect-vpn) — unrelated to Selenium flags but often combined in risk engines.
