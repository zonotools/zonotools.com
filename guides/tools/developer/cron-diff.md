---
toolId: cron-diff
title: Cron Diff
description: Compare two cron expressions field by field to see exactly what changed between them.
seoTitle: Cron Diff - Compare Two Cron Expressions Online
seoDescription: >-
  Compare two cron expressions for free. See a field-by-field diff with plain-English meaning for each side so schedule
  changes are easy to review.
keywords:
  - cron diff
  - compare cron expressions
  - cron expression comparison
  - diff cron schedule
  - cron change review
howToUse:
  - Paste the original cron expression in side A and the new one in side B.
  - Read the field-by-field table to see which of the five fields changed.
  - Compare the plain-English summary for each side to confirm the change does what you intended.
faq:
  - question: What does a cron diff show?
    answer: >-
      It compares two cron expressions field by field — minute, hour, day, month, weekday — and highlights which fields
      differ, with a plain-English meaning for each side.
  - question: When should I use a cron diff?
    answer: >-
      During code review or migration, when a pull request changes a schedule and you need to confirm the new timing
      matches intent before merging.
  - question: Is my data sent anywhere?
    answer: No. The comparison happens locally in your browser.
lastReviewed: '2026-05-30'
status: published
liveUrl: https://zonotools.com/tools/cron-diff
hubUrl: https://zonotools.com/hub/developer-tools
categoryId: developer-tools
categoryLabel: Developer
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Cron Diff

[**Open Cron Diff on ZonoTools →**](https://zonotools.com/tools/cron-diff)

Compare two cron expressions and spot differences.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/cron-diff](https://zonotools.com/tools/cron-diff) |
| **Category** | [Developer](https://zonotools.com/hub/developer-tools) · [All Developer guides](./../categories/developer-tools.md) |
| **Tool ID** | `cron-diff` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Paste the original cron expression in side A and the new one in side B.
2. Read the field-by-field table to see which of the five fields changed.
3. Compare the plain-English summary for each side to confirm the change does what you intended.

[**Try it now →**](https://zonotools.com/tools/cron-diff)

---

## Guide

## Introduction

A **cron diff** makes a schedule change reviewable. In a pull request, a one-character edit to a cron line is easy to miss and hard to reason about. Comparing the two expressions side by side — with a plain-English translation of each — turns "the cron changed" into "it now runs hourly instead of every 15 minutes."

## Example comparison

| Field | A (`*/15 * * * *`) | B (`0 * * * *`) | Changed |
|---|---|---|---|
| Minute | `*/15` | `0` | Yes |
| Hour | `*` | `*` | — |
| Day | `*` | `*` | — |
| Month | `*` | `*` | — |
| Weekday | `*` | `*` | — |

Plain English: A runs "every 15 minutes," B runs "at minute 0 of every hour." The diff makes the impact obvious — 4x fewer runs.

## Why field-by-field matters

A raw text diff just shows characters changed. A field-aware diff tells you *which dimension* of the schedule moved — frequency, time of day, or day of week — which is what actually matters when approving the change.

## Common Use Cases

- Reviewing a scheduling change in a pull request before merging.
- Confirming a migration kept the intended cadence across environments.
- Documenting before/after timing in a change ticket.

## Best Practices

- Normalize spacing before comparing so whitespace noise does not hide real changes.
- Confirm each side independently with [cron to human readable](https://zonotools.comhttps://zonotools.com/tools/cron-to-human).
- After approving, preview the new run times with the [cron next run calculator](https://zonotools.comhttps://zonotools.com/tools/cron-next-run-calculator).
