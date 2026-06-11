---
toolId: spf-checker
title: SPF Checker
description: >-
  Look up and analyze SPF TXT records at the domain apex — syntax, mechanisms, DNS lookup count, and all policy on
  click.
seoTitle: SPF Checker - Free Online SPF Record Validator
seoDescription: >-
  Free SPF checker: click Check SPF to fetch TXT, validate v=spf1, count DNS lookups, flag +all and duplicate records.
  Sender policy analysis for any domain.
keywords:
  - spf checker
  - spf record lookup
  - validate spf record
  - spf validator
  - check spf dns
  - spf record test
howToUse:
  - Enter the sending domain (apex / organizational domain where mail is sent from).
  - Click Check SPF. TXT records are fetched only when you run the check.
  - >-
    Read the published record, mechanism list, estimated DNS lookup count, and warnings (e.g. missing -all, over 10
    lookups).
faq:
  - question: Where is SPF published?
    answer: >-
      SPF is a TXT record at the root of the domain (apex), starting with v=spf1. It is not published on _dmarc or
      _domainkey hosts.
  - question: Does this send test email?
    answer: No. It only reads and analyzes the public DNS TXT record after you click Check SPF.
  - question: What is the 10 DNS lookup limit?
    answer: >-
      Receivers may fail SPF if resolving your record requires more than 10 DNS lookups (include, a, mx, ptr, exists,
      redirect each contribute).
  - question: Why are there multiple SPF records a problem?
    answer: The SPF spec allows only one record per domain. Multiple v=spf1 TXT strings cause PermError at receivers.
  - question: Does SPF alone stop spoofing?
    answer: SPF validates envelope sender alignment. Pair with DKIM and DMARC for stronger protection and reporting.
lastReviewed: '2026-06-04'
status: published
liveUrl: https://zonotools.com/tools/spf-checker
hubUrl: https://zonotools.com/hub/developer-tools
categoryId: developer-tools
categoryLabel: Developer
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# SPF Checker

[**Open SPF Checker on ZonoTools →**](https://zonotools.com/tools/spf-checker)

Check SPF TXT records and policy syntax for a domain.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/spf-checker](https://zonotools.com/tools/spf-checker) |
| **Category** | [Developer](https://zonotools.com/hub/developer-tools) · [All Developer guides](./../categories/developer-tools.md) |
| **Tool ID** | `spf-checker` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Enter the sending domain (apex / organizational domain where mail is sent from).
2. Click Check SPF. TXT records are fetched only when you run the check.
3. Read the published record, mechanism list, estimated DNS lookup count, and warnings (e.g. missing -all, over 10 lookups).

[**Try it now →**](https://zonotools.com/tools/spf-checker)

---

## Guide

## Introduction

An **SPF checker** reads your domain’s **Sender Policy Framework** TXT record — the list of hosts and mechanisms allowed to send mail claiming your domain. Misconfigured SPF is a top cause of `spf=fail` in Authentication-Results and sudden deliverability drops after adding a new ESP.

This tool fetches and analyzes SPF **when you click Check SPF**, so DNS is not queried on every keystroke.

## What is SPF and what does this tool check?

**SPF** is a DNS TXT record (starts with `v=spf1`) that mail receivers use during SMTP. The checker:

- Fetches TXT at the **apex domain** you enter
- Selects the `v=spf1` record and shows the full string
- Lists **mechanisms** (`include:`, `ip4:`, `mx`, `a`, `all`, etc.)
- Estimates **DNS lookup count** (warns above 8, errors above 10)
- Flags missing or weak **`all`** (`+all` is overly permissive; `-all` or `~all` is typical)
- Warns if **multiple SPF records** appear in TXT

It does **not** send email or simulate receiver alignment — only DNS publication and syntax hygiene.

## Key Features

- Apex domain input (accepts `user@domain.com` and extracts the host).
- **Button-triggered** TXT lookup.
- Mechanism breakdown and lookup budget estimate.
- Copy-friendly raw SPF TXT display.
- Empty input on load; use **Sample** for well-known domains.

## Common Use Cases

- Auditing SPF before onboarding SendGrid, Amazon SES, Mailgun, or Google/Microsoft relay.
- Debugging `spf=fail` after adding `include:` for a new vendor.
- Documenting the current record before a DNS change ticket.
- Complementing [DMARC Checker](https://zonotools.comhttps://zonotools.com/tools/dmarc-checker) and [DKIM Checker](https://zonotools.comhttps://zonotools.com/tools/dkim-checker) in an authentication review.

## Best Practices

- Publish **one** SPF TXT per domain; merge includes instead of stacking records.
- End with `-all` (reject others) or `~all` (softfail) for production senders — avoid `+all`.
- Keep DNS lookups under 10; flatten `include:` chains where possible.
- SPF validates the **envelope/from SMTP path**; align with DKIM on the **From:** domain and enforce policy via [DMARC](https://zonotools.comhttps://zonotools.com/tools/dmarc-checker).
- After changes, allow DNS TTL/propagation time before re-testing.
