---
toolId: business-card-scanner
title: Business Card Scanner
description: Scan business card photos and extract names, titles, emails, and phone numbers with local browser OCR.
seoTitle: Business Card Scanner - Free OCR Online (Local & Private)
seoDescription: >-
  Scan business cards online for free: upload a card photo, extract contact text in your browser. Copy emails and phone
  numbers — no server upload, no app install.
keywords:
  - business card scanner
  - business card ocr
  - scan business card
  - business card to text
  - digitize business cards
  - card scanner online
  - extract contact from card
howToUse:
  - Place the card on a plain, non-reflective background (white or dark gray works well).
  - Hold the phone parallel to the card — avoid perspective skew that bends letter shapes.
  - Capture both front and back if details are split; upload the side with the contact block you need first.
  - Upload JPG, PNG, or WebP (max 15 MB) and check the preview for sharp name and email lines.
  - Click **Scan card** and wait for OCR to complete.
  - Copy name, title, company, email, phone, and URL lines into your CRM, contacts app, or LinkedIn.
faq:
  - question: What is Business Card Scanner?
    answer: >-
      It is an OCR page optimized for small, dense contact blocks on standard business cards. You photograph or upload a
      card and get plain text you can paste into your address book or CRM.
  - question: Does it create vCard or Outlook contacts automatically?
    answer: >-
      Not in this version. Output is editable text. You paste into Apple Contacts, Google, HubSpot, Salesforce, or a
      spreadsheet import.
  - question: Is the card image sent to your servers?
    answer: No. Recognition runs locally with Tesseract.js after you select the file.
  - question: How do I improve email and phone accuracy?
    answer: >-
      Use even lighting, fill the frame with the card, keep the lens focused on the email line, and avoid glossy
      lamination glare. Re-shoot if `@` or `+` symbols look blurry in preview.
  - question: Can it read two-sided cards?
    answer: >-
      Upload one side at a time. Run OCR on the front for name and title, then the back for address or secondary numbers
      if needed.
  - question: Will it read QR codes on cards?
    answer: >-
      This page reads printed text via OCR, not QR payloads. Use a QR reader tool if the card only encodes a vCard in a
      code.
  - question: What about non-English cards?
    answer: >-
      English (`eng`) mode handles Latin letters common on international cards. Mixed scripts may need manual
      correction.
lastReviewed: '2026-05-26'
status: published
liveUrl: https://zonotools.com/tools/business-card-scanner
hubUrl: https://zonotools.com/hub/image-tools
categoryId: image-tools
categoryLabel: Image Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Business Card Scanner

[**Open Business Card Scanner on ZonoTools →**](https://zonotools.com/tools/business-card-scanner)

Capture names, titles, and contact details from cards.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/business-card-scanner](https://zonotools.com/tools/business-card-scanner) |
| **Category** | [Image Tools](https://zonotools.com/hub/image-tools) · [All Image Tools guides](./../categories/image-tools.md) |
| **Tool ID** | `business-card-scanner` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Place the card on a plain, non-reflective background (white or dark gray works well).
2. Hold the phone parallel to the card — avoid perspective skew that bends letter shapes.
3. Capture both front and back if details are split; upload the side with the contact block you need first.
4. Upload JPG, PNG, or WebP (max 15 MB) and check the preview for sharp name and email lines.
5. Click **Scan card** and wait for OCR to complete.
6. Copy name, title, company, email, phone, and URL lines into your CRM, contacts app, or LinkedIn.

[**Try it now →**](https://zonotools.com/tools/business-card-scanner)

---

## Guide

## Introduction

**Business Card Scanner** saves time after conferences, meetups, and sales calls. Instead of typing `name@company.com` from a glossy card, you upload a photo and copy the recognized lines into your system of record.

The tool respects networking privacy: cards often include mobile numbers and personal emails — local OCR avoids shipping those images to a cloud OCR vendor by default.

## What you typically extract

| Field | OCR tips |
| --- | --- |
| Full name | Largest type; usually most accurate |
| Job title | Smaller font — verify spelling |
| Company | Watch for `l` vs `I` confusion |
| Email | Critical — confirm `@` and domain TLD |
| Phone | Check country codes and extensions |
| Website | May omit `https://` — add when saving |
| Address | Multi-line; paste as one block then split |

## Photography checklist

1. **Parallel** — camera plane parallel to card reduces keystone distortion.
2. **Fill frame** — card should occupy most of the image height.
3. **No flash blast** — matte cards and angled light reduce hotspots on lamination.
4. **Both sides** — scan separately if phone numbers are on the reverse.
5. **Stacked cards** — photograph one card only; edges of other cards confuse OCR.

## Workflow ideas

- **CRM paste** — copy block into HubSpot or Salesforce quick-create forms.
- **Spreadsheet row** — one paste per column after split in Sheets/Excel.
- **Follow-up email** — quote title and company accurately in your intro line.
- **Team handoff** — share text in Slack instead of a blurry photo.

## Segmentation note

Business cards pack multiple lines into a small area. This variant uses OCR page segmentation suited to a **single dense block** of text, which often outperforms generic full-screen screenshot modes for card-sized crops.

## Limitations

- Fancy fonts, embossed lettering, and metal cards may fail.
- Handwritten mobile numbers on cards need [Handwriting OCR](https://zonotools.comhttps://zonotools.com/tools/handwriting-ocr).
- No automatic duplicate detection against your existing contacts.

## Privacy

Treat card photos like PII. Process on your own device, delete photos when no longer needed, and comply with your company’s data retention policy for leads.

## Related tools

- [Image to Text](https://zonotools.comhttps://zonotools.com/tools/image-to-text) — larger documents or screen captures.
- [Handwriting OCR](https://zonotools.comhttps://zonotools.com/tools/handwriting-ocr) — notes written on the back of cards.
- [OCR Tools hub](https://zonotools.comhttps://zonotools.com/tools/ocr-tool) — all OCR entry points.
