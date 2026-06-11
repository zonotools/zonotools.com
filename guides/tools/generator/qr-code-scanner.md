---
toolId: qr-code-scanner
title: QR Code Scanner
description: Scan QR codes with your webcam or phone camera in the browser — live decode, no app install, no upload.
seoTitle: QR Code Scanner - Free Live Camera QR Scan Online
seoDescription: >-
  Free QR code scanner using your laptop webcam or phone camera. Decode URLs and text live in the browser — private, no
  upload, no app store.
keywords:
  - qr code scanner
  - qr scanner online
  - scan qr code camera
  - webcam qr scanner
  - qr code reader camera
  - live qr scanner
  - scan qr code online
howToUse:
  - Open this page on the device with the camera you want to use (laptop or phone).
  - Click **Start camera** and allow permission when the browser asks.
  - On phones, prefer the rear camera — switch using the Camera dropdown if labels appear after permission.
  - Center the QR code inside the viewfinder; hold steady until the payload fills the result panel.
  - Use **Open link** for URLs or **Copy** for Wi‑Fi strings, text, or contacts.
  - Tap **Scan again** to read another code without reloading the page.
faq:
  - question: What is QR Code Scanner?
    answer: >-
      It is a live camera QR decoder that runs in your browser. Point your webcam or phone camera at a QR symbol and the
      encoded URL or text appears on screen — no native app required.
  - question: Is video sent to your servers?
    answer: >-
      No. The camera stream stays in your browser. Frames are analyzed locally with jsQR; we do not upload video for
      decoding.
  - question: How is this different from QR Code Reader?
    answer: >-
      QR Code Reader decodes from an uploaded image file. QR Code Scanner uses a live camera feed — better for physical
      posters, packaging, and another device's screen.
  - question: Why does the browser ask for camera permission?
    answer: >-
      Browsers require explicit permission before any site can access the camera. Deny only if you do not want to scan;
      you can reset permission in site settings later.
  - question: The camera is black or fails to start — what now?
    answer: >-
      Close other apps using the camera, pick another device in the Camera list, reload the page, and confirm permission
      is Allowed. On iOS, Safari works best for getUserMedia.
  - question: Can I scan a QR shown on my computer screen?
    answer: >-
      Yes. Use your phone camera with this page, or your laptop webcam if the code is large and in focus. Reduce glare
      on glossy screens.
  - question: Does scanning work offline?
    answer: >-
      After the page and jsQR library load once, decoding can continue without network until you reload. Initial visit
      still needs internet to fetch the app.
lastReviewed: '2026-05-26'
status: published
liveUrl: https://zonotools.com/tools/qr-code-scanner
hubUrl: https://zonotools.com/hub/generator-tools
categoryId: generator-tools
categoryLabel: Generator
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# QR Code Scanner

[**Open QR Code Scanner on ZonoTools →**](https://zonotools.com/tools/qr-code-scanner)

Scan QR codes live with your webcam or phone camera — no upload.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/qr-code-scanner](https://zonotools.com/tools/qr-code-scanner) |
| **Category** | [Generator](https://zonotools.com/hub/generator-tools) · [All Generator guides](./../categories/generator-tools.md) |
| **Tool ID** | `qr-code-scanner` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open this page on the device with the camera you want to use (laptop or phone).
2. Click **Start camera** and allow permission when the browser asks.
3. On phones, prefer the rear camera — switch using the Camera dropdown if labels appear after permission.
4. Center the QR code inside the viewfinder; hold steady until the payload fills the result panel.
5. Use **Open link** for URLs or **Copy** for Wi‑Fi strings, text, or contacts.
6. Tap **Scan again** to read another code without reloading the page.

[**Try it now →**](https://zonotools.com/tools/qr-code-scanner)

---

## Guide

## Introduction

**QR Code Scanner** turns your **webcam or phone camera** into a QR reader inside the browser. Open a link at an event, join Wi‑Fi from a poster, or copy a promo code without installing a dedicated scanner app.

Video never leaves your device for server-side processing — frames are sampled on a hidden canvas and passed to the same **jsQR** engine used by our image-based [QR Code Reader](https://zonotools.comhttps://zonotools.com/tools/qr-reader).

## How live scanning works

1. You grant **camera permission** once per site (browser-controlled).
2. The tool opens a `getUserMedia` stream (rear camera preferred on mobile when available).
3. Every few animation frames, a downscaled snapshot is decoded for QR finder patterns.
4. When a code is found, scanning pauses and the **payload** appears for copy or open-in-new-tab.

## Key features

- **Start / Stop** camera control with cleanup of media tracks.
- **Camera picker** when multiple devices exist (front vs back, external webcam).
- **Viewfinder overlay** while actively scanning.
- **Scan again** without a full page reload.
- **Open link** shortcut for `http(s)` payloads.

## Tips for reliable scans

| Tip | Why it helps |
| --- | --- |
| Fill the frame | More module pixels for jsQR |
| Hold steady | Motion blur breaks detection |
| Good lighting | Sharp edges on black/white modules |
| Avoid glare | Reflections wash out the pattern |
| Increase screen brightness | When scanning another display |

## Mobile vs laptop

- **Phone:** `facingMode: environment` requests the rear camera first — ideal for real-world codes.
- **Laptop:** Built-in webcam works for printed codes and secondary monitors; switch cameras if you have USB webcams.

## Limitations

- Only the **first** QR in view is returned per scan session.
- Very small or damaged codes may need you to move closer.
- Browser support varies; use HTTPS (required for camera on most sites).
- No torch/flash control — use your device OS if light is low.

## Privacy

Treat the camera like any sensitive sensor: close the tab on shared PCs, use **Stop** when finished, and avoid scanning untrusted codes that may link to phishing pages.

## Related tools

- [QR Code Reader](https://zonotools.comhttps://zonotools.com/tools/qr-reader) — decode from screenshots and image files.
- [QR Code Generator](https://zonotools.comhttps://zonotools.com/tools/qr-generator) — create new QR codes.
- [Webcam Tester](https://zonotools.comhttps://zonotools.com/tools/webcam-test) — verify camera quality before events.
