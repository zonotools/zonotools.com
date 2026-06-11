---
toolId: am-i-online
title: Am I Online
description: Check if your browser and connection are online with navigator.onLine and a reachability probe.
seoTitle: Am I Online? - Internet Connection Check Free
seoDescription: >-
  Check if you are online instantly. navigator.onLine plus an external reachability probe — detect offline, captive
  portal, or DNS issues.
keywords:
  - am i online
  - am i connected to the internet
  - internet connection check
  - online status checker
  - navigator online
  - check internet connection
howToUse:
  - Open the page — Yes, No, or Uncertain appears at the top after both checks finish.
  - Read navigator.onLine and the external probe result in the Details card.
  - Click Refresh after reconnecting Wi‑Fi, Ethernet, or toggling airplane mode.
faq:
  - question: Am I online right now?
    answer: >-
      You are reported as online when navigator.onLine is true and a small HTTPS reachability request to a public
      endpoint succeeds. If either fails, the headline shows No or Uncertain with an explanation below.
  - question: Why does Wi‑Fi show connected but this says uncertain?
    answer: >-
      That often means a captive portal (hotel or café login page), DNS failure, or a firewall blocking outbound HTTPS.
      navigator.onLine only knows the OS link is up — not that the internet fully works.
  - question: What is navigator.onLine?
    answer: >-
      A boolean property on the Navigator object that reflects whether the browser believes the network interface is
      connected. It updates when you go offline in the OS or lose link — but it can stay true behind a login wall.
  - question: What is the external probe?
    answer: >-
      A lightweight fetch to a well-known public HTTPS API. If it completes successfully, your browser can reach the
      wider internet, not just your router.
  - question: Does this prove my speed is good?
    answer: >-
      No. It only checks basic reachability, not bandwidth, latency, or packet loss. Use a dedicated speed test for
      performance.
  - question: Is my browsing tracked by this check?
    answer: >-
      The reachability probe contacts a third-party IP service like other sites do. We do not store your result; the
      check runs to answer online/offline for this page.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/am-i-online
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Am I Online

[**Open Am I Online on ZonoTools →**](https://zonotools.com/tools/am-i-online)

Check if your browser and connection are online with navigator.onLine and a reachability probe.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/am-i-online](https://zonotools.com/tools/am-i-online) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `am-i-online` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page — Yes, No, or Uncertain appears at the top after both checks finish.
2. Read navigator.onLine and the external probe result in the Details card.
3. Click Refresh after reconnecting Wi‑Fi, Ethernet, or toggling airplane mode.

[**Try it now →**](https://zonotools.com/tools/am-i-online)

---

## Guide

## Introduction

**Am I Online** tells you in plain language whether your browser considers itself connected — and whether a real request to the public internet actually succeeds. Those are two different questions, and this page answers both with a headline you can read in one glance.

“Online” sounds simple until Wi‑Fi shows full bars but pages never load, or until a hotel network traps you on a login screen. Developers and support teams also need a quick check without opening system settings. This tool combines `navigator.onLine` with an outbound HTTPS probe so you see both the OS view and practical reachability.

## What this tool checks

| Check | What it means |
| --- | --- |
| **navigator.onLine** | Browser/OS thinks a network link exists |
| **External HTTPS probe** | A real request left your browser and got a response |
| **Headline: Yes** | Both passed — you likely have working internet |
| **Headline: No** | Browser reports offline — check link or airplane mode |
| **Headline: Uncertain** | Link up but probe failed — captive portal, DNS, or firewall |

## When results disagree

- **Yes + slow browsing** — you are online but bandwidth may be poor; not measured here.
- **Uncertain + Wi‑Fi icon on** — open a browser tab to your router or complete captive portal login.
- **No + cable plugged in** — driver, VPN kill switch, or OS airplane mode may be blocking.

## Common use cases

- **“Pages won’t load” triage** — see if the problem is offline vs DNS vs a single site.
- **After sleep or dock/undock** — confirm the browser picked up the network again.
- **Remote support** — ask someone to open this page and read one word: Yes or No.
- **Before VPN tests** — confirm baseline connectivity, then use [am I using VPN](https://zonotools.comhttps://zonotools.com/tools/am-i-using-vpn).

## Best practices

- Click **Refresh** after any network change instead of relying on an old tab left open for hours.
- If Uncertain persists, try another network or disable VPN temporarily to isolate the cause.
- For public IP and ISP after you are online, see [what is my IP](https://zonotools.comhttps://zonotools.com/tools/what-is-my-ip).
- For full device and network snapshot, open [device info](https://zonotools.comhttps://zonotools.com/tools/device-info).
