---
toolId: mx-lookup
title: MX Lookup
description: Look up MX mail exchanger records for any domain — priority table, A-record fallback, and JSON export on button click.
seoTitle: MX Lookup - Free Online Mail Server DNS Checker
seoDescription: >-
  Free MX lookup tool: enter a domain, click Look up MX, see priorities and mail hosts. Sorted MX table, A fallback,
  JSON copy — no lookup until you run it.
keywords:
  - mx lookup
  - mx record lookup
  - mail server lookup
  - check mx records
  - mx record checker
  - find mail server for domain
howToUse:
  - Enter a domain (example.com) or an email — the domain part is extracted automatically.
  - Click Look up MX (or press Enter). Records are fetched only when you run the lookup, not while typing.
  - Review the priority table and copy JSON for tickets or runbooks. Use Sample for a demo domain if needed.
faq:
  - question: What is an MX record?
    answer: >-
      MX (Mail Exchanger) records tell sending mail servers which hostnames receive email for a domain, ordered by
      priority (lower number = preferred).
  - question: Why does lookup not start automatically?
    answer: Lookups run on button click to reduce accidental API use and respect rate limits while you edit the domain.
  - question: What if there is no MX but an A record exists?
    answer: >-
      Some legacy setups rely on an A record at the apex as an implicit mail host. The tool reports that as a fallback;
      most modern domains publish explicit MX records.
  - question: Is data sent to a server?
    answer: Yes. The domain name is sent to this site's DNS API to resolve public MX and A records.
  - question: How is this different from Email Validator?
    answer: >-
      Email Validator checks address syntax and optional MX for emails. MX Lookup is dedicated to mail exchanger DNS
      only.
lastReviewed: '2026-06-04'
status: published
liveUrl: https://zonotools.com/tools/mx-lookup
hubUrl: https://zonotools.com/hub/developer-tools
categoryId: developer-tools
categoryLabel: Developer
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# MX Lookup

[**Open MX Lookup on ZonoTools →**](https://zonotools.com/tools/mx-lookup)

Look up MX records for a domain to find mail servers.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/mx-lookup](https://zonotools.com/tools/mx-lookup) |
| **Category** | [Developer](https://zonotools.com/hub/developer-tools) · [All Developer guides](./../categories/developer-tools.md) |
| **Tool ID** | `mx-lookup` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Enter a domain (example.com) or an email — the domain part is extracted automatically.
2. Click Look up MX (or press Enter). Records are fetched only when you run the lookup, not while typing.
3. Review the priority table and copy JSON for tickets or runbooks. Use Sample for a demo domain if needed.

[**Try it now →**](https://zonotools.com/tools/mx-lookup)

---

## Guide

## Introduction

**MX lookup** answers a simple deliverability question: *which servers are allowed to receive mail for this domain?* After a DNS migration, ESP change, or “mail not arriving” ticket, verifying MX records is often faster than guessing from a registrar screenshot.

This tool queries public DNS when you click **Look up MX** — not on every keystroke — so you control when lookups run.

## What is an MX record lookup?

Mail systems use **MX (Mail Exchanger)** DNS records to find inbound hosts. Each record has:

- **Priority** — lower values are tried first (e.g. `10` before `20`).
- **Exchange** — hostname of the mail server (e.g. `aspmx.l.google.com`).

Sending servers perform DNS lookups, sort by priority, and connect to the targets. If no MX exists, some paths fall back to an **A record** at the apex (uncommon today but still reported here).

## Key Features

- Domain or email input with automatic domain extraction.
- **Button-triggered** MX + A lookup (no auto-query while typing).
- Sortable-style table: priority and mail exchanger hostname.
- Clear status when MX is missing but A exists, or when neither is found.
- **JSON export** with copy for documentation and support threads.
- **Sample** button for quick demos without pre-filled input on load.

## Common Use Cases

- Confirming Google Workspace, Microsoft 365, or SendGrid MX after DNS changes.
- Comparing primary vs backup MX priorities before a cutover.
- Support debugging: “does this domain accept mail at all?”
- Exporting JSON into incident notes alongside [SPF Checker](https://zonotools.comhttps://zonotools.com/tools/spf-checker) and [DMARC Checker](https://zonotools.comhttps://zonotools.com/tools/dmarc-checker) results.

## Best Practices

- Wait for DNS propagation (minutes to 48 hours) before declaring a failed migration.
- Lower priority number = preferred host; document both primary and backup MX in runbooks.
- MX proves **routing**, not that a specific address exists — pair with [Email Validator](https://zonotools.comhttps://zonotools.com/tools/email-validator) for address syntax.
- For sender authentication policy, check SPF and DMARC separately — MX alone does not validate SPF/DKIM.
