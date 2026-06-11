---
toolId: email-header-analyzer
title: Email Header Analyzer
description: >-
  Parse raw email headers in the browser on click — summary, Authentication-Results, Received chain, and full header
  table.
seoTitle: Email Header Analyzer - Free Online MIME Header Parser
seoDescription: >-
  Free email header analyzer: paste show-original headers, click Analyze. Received chain, SPF/DKIM/DMARC auth lines,
  summary, JSON — 100% local, no upload.
keywords:
  - email header analyzer
  - parse email headers
  - authentication-results parser
  - email header viewer
  - view email source headers
  - received header chain
  - gmail show original
  - outlook view message source
howToUse:
  - >-
    Open the message in your mail app and copy raw headers — see How to get raw headers below for Gmail, Outlook, Apple
    Mail, and Thunderbird.
  - >-
    Paste the full block into the tool (Delivered-To, Received, Authentication-Results, From, To, Subject, and the
    rest).
  - Click Analyze — parsing runs only when you press the button, not while typing.
  - Review Summary, Authentication, Received hops, and the full table; copy JSON if needed.
faq:
  - question: How do I get headers from Gmail?
    answer: >-
      Open the message → ⋮ (More) → Show original. Copy the entire page content (Delivered-To, Received, Received-SPF,
      Authentication-Results, DKIM-Signature, From, To, Subject, etc.) and paste it here.
  - question: How do I get headers from Outlook on the web?
    answer: >-
      Open the message → ⋮ → View message details or View source. Copy the full header block and paste it into the
      analyzer.
  - question: Is my email uploaded?
    answer: No. Parsing runs entirely in your browser when you click Analyze. Headers are not sent to our servers.
  - question: Should I paste the body too?
    answer: Headers are read until the first blank line; MIME body after that is ignored for the header table.
  - question: Can this prove SPF/DKIM passed?
    answer: >-
      It displays Authentication-Results, Received-SPF, and DKIM-Signature from what you pasted — the receiving MTA
      already made that judgment.
  - question: Why does nothing show until I click Analyze?
    answer: Large pasted blocks are processed on demand so the page stays responsive and you control when parsing runs.
  - question: How do I find the DKIM selector?
    answer: After Analyze, read the DKIM-Signature line for s= and d=, then verify DNS with DKIM Checker.
lastReviewed: '2026-06-04'
status: published
liveUrl: https://zonotools.com/tools/email-header-analyzer
hubUrl: https://zonotools.com/hub/developer-tools
categoryId: developer-tools
categoryLabel: Developer
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Email Header Analyzer

[**Open Email Header Analyzer on ZonoTools →**](https://zonotools.com/tools/email-header-analyzer)

Parse raw email headers and inspect authentication results.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/email-header-analyzer](https://zonotools.com/tools/email-header-analyzer) |
| **Category** | [Developer](https://zonotools.com/hub/developer-tools) · [All Developer guides](./../categories/developer-tools.md) |
| **Tool ID** | `email-header-analyzer` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the message in your mail app and copy raw headers — see How to get raw headers below for Gmail, Outlook, Apple Mail, and Thunderbird.
2. Paste the full block into the tool (Delivered-To, Received, Authentication-Results, From, To, Subject, and the rest).
3. Click Analyze — parsing runs only when you press the button, not while typing.
4. Review Summary, Authentication, Received hops, and the full table; copy JSON if needed.

[**Try it now →**](https://zonotools.com/tools/email-header-analyzer)

---

## Guide

## Introduction

An **email header analyzer** turns opaque **raw headers** into a readable story: who sent the message, which servers relayed it, and whether SPF, DKIM, or DMARC checks passed or failed at the receiver. That is essential for spam false positives, phishing triage, and deliverability debugging.

Everything runs **locally in your browser** when you click **Analyze** — nothing is uploaded.

## How to get raw headers

Copy the **full header block** from your mail client, then paste it into this tool and click **Analyze**. You can include lines below the headers — the parser stops at the first blank line — but copying everything from “Show original” or “View source” is fine.

### Gmail (web)

1. Open the email.
2. Click the **three dots (⋮)** on the right side of the message toolbar.
3. Choose **Show original**.
4. Gmail opens a page with the complete raw message. You will typically see lines such as:

```
Delivered-To: ...
Received: ...
Received-SPF: pass
Authentication-Results: ...
DKIM-Signature: ...
From: ...
To: ...
Subject: ...
```

5. Select and **copy the entire content** from that page, then paste it into the tool.

**Tip:** On mobile Gmail, open the message in a browser (or use “Show original” from the web app) — the desktop web UI is easiest for selecting all header text.

### Outlook on the web (Outlook.com / Microsoft 365)

1. Open the email.
2. Click the **three dots (⋯)** menu for the message.
3. Select **View message details** or **View source** (wording may vary by tenant and layout).
4. Copy the **full header section** shown in the panel or source view.
5. Paste into the analyzer and click **Analyze**.

If you only see metadata fields, look for a **View source** or **Message source** option — you need the raw `Received:` and `Authentication-Results:` lines, not just the friendly From/To summary.

### Apple Mail (macOS)

1. Open the email in Mail.
2. From the menu bar: **View → Message → All Headers** to inspect headers in the message pane, or **View → Message → Raw Source** for the full MIME source.
3. Copy the header block (from the first header line through the blank line before the body, or the whole raw source).
4. Paste into the tool.

**Shortcut workflow:** Raw Source gives you the same kind of paste-friendly block as Gmail’s Show original.

### Mozilla Thunderbird

1. Open the email.
2. Open the **More** menu (or right-click the message).
3. Choose **View Source** (or **View → Message Source**).
4. Copy the **source** — the top section is headers; you may copy the entire window.
5. Paste into the analyzer.

Thunderbird’s source view includes headers followed by the MIME body; the tool ignores body content after the first blank line.

### What to paste

Include as much of the top of the message as your client provides. The most useful lines for deliverability debugging are:

- **Authentication-Results** — SPF, DKIM, DMARC verdicts from the receiver
- **Received-SPF** — SPF result in older or parallel format
- **DKIM-Signature** — signing domain (`d=`) and selector (`s=`)
- **Received** — each hop in the delivery path
- **From**, **To**, **Subject**, **Date**, **Message-ID**, **Return-Path**

Then click **Analyze** in this tool — nothing is parsed until you press the button.

## What does this tool parse?

The analyzer:

- **Unfolds** continuation lines (headers split across multiple lines per RFC 5322)
- Stops at the first **blank line** (body below is ignored)
- Builds a **summary**: From, To, Subject, Date, Message-ID, Return-Path
- Highlights **Authentication-Results**, **Received-SPF**, and **DKIM-Signature**
- Lists every **Received** hop in order (newest first in the table — chain shows path)
- Renders a **sortable-style table** of all header names and values
- Exports **JSON** (name/value pairs) for tickets

Important headers are visually emphasized in the table.

## Key Features

- Large paste area; empty on first load.
- **Analyze on click** — no parsing while typing long headers.
- **Sample** loads a realistic multi-hop example for learning the UI.
- Authentication block for quick pass/fail reading.
- Received chain for routing and delay analysis.
- **Copy JSON** for Jira, Slack, or SOC documentation.

## Common Use Cases

- Explaining why a message landed in spam (read `spf=`, `dkim=`, `dmarc=` in Authentication-Results).
- Tracing forwarding loops or unexpected relays in **Received**.
- Extracting **Message-ID** and **Return-Path** for provider support tickets.
- Finding DKIM **s=** selector and **d=** domain before using [DKIM Checker](https://zonotools.comhttps://zonotools.com/tools/dkim-checker).
- Teaching header structure without installing desktop mail clients.

## Best Practices

- Paste only headers you are authorized to handle (customer mail, abuse reports, your own tests).
- Compare Authentication-Results on the **final receiving** hop — intermediates may differ.
- Use **s=** from DKIM-Signature with [DKIM Checker](https://zonotools.comhttps://zonotools.com/tools/dkim-checker); verify SPF/DMARC DNS with [SPF Checker](https://zonotools.comhttps://zonotools.com/tools/spf-checker) and [DMARC Checker](https://zonotools.comhttps://zonotools.com/tools/dmarc-checker).
- Headers show what one receiver saw; they do not replace live DNS checks ([MX Lookup](https://zonotools.comhttps://zonotools.com/tools/mx-lookup)) or [Email Validator](https://zonotools.comhttps://zonotools.com/tools/email-validator) for list hygiene.
- Redact PII before sharing JSON exports externally.
