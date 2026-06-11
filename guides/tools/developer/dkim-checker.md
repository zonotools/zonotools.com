---
toolId: dkim-checker
title: DKIM Checker
description: Look up DKIM TXT at selector._domainkey.domain — verify v=DKIM1, public key, and key type when you click Check DKIM.
seoTitle: DKIM Checker - Free Online DKIM Record Lookup
seoDescription: >-
  Free DKIM checker: enter domain + selector, click Check DKIM, read selector._domainkey TXT, v=DKIM1, public key p=,
  and hash tags. DNS lookup on demand.
keywords:
  - dkim checker
  - dkim lookup
  - dkim record validator
  - dkim selector lookup
  - check dkim dns record
  - dkim public key lookup
howToUse:
  - Enter the signing domain (the d= domain in DKIM-Signature, usually aligned with From:).
  - Enter the selector (s= tag from a message header or your DNS panel, e.g. google, default, s1).
  - Click Check DKIM to query selector._domainkey.yourdomain for TXT — lookup runs only on button click.
faq:
  - question: How do I find the DKIM selector?
    answer: >-
      In DNS, look for TXT records under *_domainkey* subdomains. In mail, open raw headers and read s= in
      DKIM-Signature, or use Email Header Analyzer.
  - question: What DNS name does DKIM use?
    answer: TXT at {selector}._domainkey.{domain}, for example google._domainkey.example.com.
  - question: Why is my selector not found?
    answer: Wrong selector, unpublished DNS, propagation delay, or key rotation to a new selector name.
  - question: Does this verify signatures on live mail?
    answer: >-
      No. It confirms the DNS public key record exists and looks well-formed. Signature verification happens at the
      receiving MTA.
  - question: What if p= is empty?
    answer: >-
      An empty public key often means the domain revoked signing for that selector while keeping the record for a
      transition period.
lastReviewed: '2026-06-04'
status: published
liveUrl: https://zonotools.com/tools/dkim-checker
hubUrl: https://zonotools.com/hub/developer-tools
categoryId: developer-tools
categoryLabel: Developer
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# DKIM Checker

[**Open DKIM Checker on ZonoTools →**](https://zonotools.com/tools/dkim-checker)

Look up DKIM public keys by selector and domain.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/dkim-checker](https://zonotools.com/tools/dkim-checker) |
| **Category** | [Developer](https://zonotools.com/hub/developer-tools) · [All Developer guides](./../categories/developer-tools.md) |
| **Tool ID** | `dkim-checker` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Enter the signing domain (the d= domain in DKIM-Signature, usually aligned with From:).
2. Enter the selector (s= tag from a message header or your DNS panel, e.g. google, default, s1).
3. Click Check DKIM to query selector._domainkey.yourdomain for TXT — lookup runs only on button click.

[**Try it now →**](https://zonotools.com/tools/dkim-checker)

---

## Guide

## Introduction

**DKIM (DomainKeys Identified Mail)** lets receivers verify that message content was signed with a private key whose public half is published in DNS. A **DKIM checker** confirms that the right **selector** and **public key** exist before you chase `dkim=fail` in mail logs.

Lookups run at `{selector}._domainkey.{domain}` only when you click **Check DKIM**.

## What is a DKIM DNS record?

DKIM publishes a TXT record containing:

- `v=DKIM1` — version
- `p=` — base64 public key (required for active signing)
- Optional `k=` (key type, often rsa), `h=` (hash algorithms), `t=` (flags), etc.

The **selector** is a DNS label chosen by the signer (ESP or IT). Multiple selectors can coexist during key rotation (`s1`, `s2`, `google`, `default`).

This tool does **not** cryptographically verify a message — it validates **DNS publication** and basic record shape.

## Key Features

- Separate **domain** and **selector** fields (empty by default).
- Shows the exact lookup host (`selector._domainkey.domain`).
- **Button-triggered** TXT fetch.
- Reports key type, hash tags, and estimated public key size.
- Warnings for missing `p=`, short keys, or uncommon key types.
- Raw record copy for change tickets.

## Common Use Cases

- Verifying Google Workspace or Microsoft 365 DKIM CNAME/TXT after enablement.
- Finding the active selector after ESP migration.
- Confirming a new key is live before removing an old selector.
- Cross-checking `s=` from [Email Header Analyzer](https://zonotools.comhttps://zonotools.com/tools/email-header-analyzer) against DNS.

## Best Practices

- Rotate keys with a **new selector**; keep the old record until queues drain.
- Align the signing domain (`d=`) with your From: domain and DMARC alignment settings.
- Document selectors in runbooks — they are easy to mistype.
- DKIM + SPF + [DMARC](https://zonotools.comhttps://zonotools.com/tools/dmarc-checker) together cover authentication and policy; MX ([MX Lookup](https://zonotools.comhttps://zonotools.com/tools/mx-lookup)) is separate inbound routing.
