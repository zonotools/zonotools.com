---
toolId: what-permissions-have-i-granted
title: What Permissions Have I Granted
description: Check camera, microphone, geolocation, and other Permissions API states for this site.
seoTitle: What Permissions Have I Granted? - Site Permissions Check Free
seoDescription: >-
  See which browser permissions you granted for this site — camera, mic, location, notifications, and more. Queried
  locally via the Permissions API.
keywords:
  - what permissions have i granted
  - site permissions
  - browser permissions checker
  - camera permission status
  - microphone permission granted
  - check website permissions
howToUse:
  - Open the page on the site you want to audit — permission states load automatically.
  - Read the headline for how many permissions are granted, and the table for each name.
  - Change permissions in your browser's site settings, then click Refresh.
faq:
  - question: What permissions have I granted to this site?
    answer: >-
      The table lists Permissions API states for this origin: granted, denied, prompt (not decided yet), or unsupported
      in your browser. The headline summarizes how many are granted.
  - question: Why does a permission show unsupported?
    answer: >-
      Safari, Firefox, and Chromium differ on which permission names can be queried. Unsupported does not always mean
      the feature is unavailable — only that this API cannot read it.
  - question: Is this the same as browser Settings → Site settings?
    answer: >-
      It should align for permissions the API exposes. Your browser settings panel is authoritative for revoking access;
      this page is a quick in-tab audit.
  - question: Why is geolocation still prompt after I allowed it?
    answer: >-
      Reload after changing settings. Some browsers cache permission state until the tab is refreshed or the site
      requests the feature again.
  - question: Do you upload my permission list?
    answer: No. Queries run locally against navigator.permissions in your browser.
  - question: Can I reset all permissions?
    answer: Use your browser's lock icon or Site settings for this origin and clear permissions. Then refresh this page.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/what-permissions-have-i-granted
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# What Permissions Have I Granted

[**Open What Permissions Have I Granted on ZonoTools →**](https://zonotools.com/tools/what-permissions-have-i-granted)

Check camera, microphone, geolocation, and other Permissions API states for this site.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/what-permissions-have-i-granted](https://zonotools.com/tools/what-permissions-have-i-granted) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `what-permissions-have-i-granted` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page on the site you want to audit — permission states load automatically.
2. Read the headline for how many permissions are granted, and the table for each name.
3. Change permissions in your browser's site settings, then click Refresh.

[**Try it now →**](https://zonotools.com/tools/what-permissions-have-i-granted)

---

## Guide

## Introduction

**What Permissions Have I Granted** lists what your browser reports for this website — camera, microphone, geolocation, notifications, clipboard, and more — using the Permissions API, with granted, denied, and prompt counts at the top.

Sites you trusted months ago may still hold camera or location access. Auditing permissions should not require digging through five levels of browser settings — this page surfaces the API-visible state in one table.

## Permission states

| State | Meaning |
| --- | --- |
| **granted** | You allowed this capability for this origin |
| **denied** | You blocked it |
| **prompt** | The site must ask again before use |
| **unsupported** | This browser cannot query that permission name |

## Common use cases

- **After testing a webcam or mic tool** — confirm you did or did not leave access enabled.
- **Privacy spring-cleaning** — review old localhost or staging origins during development.
- **Support** — screenshot the table when a site says permission denied unexpectedly.
- **Compare browsers** — see how strict mobile Safari is vs desktop Chrome for the same URL.

## Best practices

- Revoke unused **camera and microphone** access from sensitive origins first.
- Remember **notifications** and **geolocation** are separate rows — denying one does not deny the other.
- Use browser DevTools → Application to inspect cookies and localStorage if needed.
- For webcam testing after granting camera, use [webcam test](https://zonotools.comhttps://zonotools.com/tools/webcam-test) in this project.
