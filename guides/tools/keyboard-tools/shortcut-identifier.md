---
toolId: shortcut-identifier
title: Keyboard Shortcut Identifier
description: Press any shortcut to see what it does on Windows, macOS, and Linux.
seoTitle: Keyboard Shortcut Identifier (Free & Local) | ZonoTools
seoDescription: >-
  Look up common keyboard shortcuts — press a combo and see descriptions for your OS plus other platforms when
  available.
keywords:
  - keyboard shortcut identifier
  - what does ctrl c do
  - shortcut lookup
howToUse:
  - Click inside the large bordered **stage** so it has keyboard focus (you should see the focus ring).
  - Confirm **Your OS** — Windows, macOS, or Linux (auto-detected on load, or tap another pill to override).
  - Press a shortcut (e.g. **Ctrl+C**, **Cmd+V** on macOS). The captured keys appear as labeled chips.
  - Read **What it does** on the selected OS; expand **On other systems** when cross-platform entries exist.
  - If you see **Shortcut not in database**, the combo is not in the built-in catalog (it may still work in apps).
  - Click **Reset** to clear chips and the last lookup, then focus the stage again for another combo.
faq:
  - question: Why did nothing match?
    answer: Only combos in the local shortcut database resolve; many IDE or game binds are app-specific.
  - question: Does this block my real shortcut?
    answer: The handler calls preventDefault in-page — be careful using destructive shortcuts while focused here.
  - question: Is data sent online?
    answer: No. Matching uses a local lookup table bundled with the app.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/shortcut-identifier
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Keyboard Shortcut Identifier

[**Open Keyboard Shortcut Identifier on ZonoTools →**](https://zonotools.com/tools/shortcut-identifier)

Press a combo to see what it does on Windows, macOS, and Linux.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/shortcut-identifier](https://zonotools.com/tools/shortcut-identifier) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `shortcut-identifier` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Click inside the large bordered **stage** so it has keyboard focus (you should see the focus ring).
2. Confirm **Your OS** — Windows, macOS, or Linux (auto-detected on load, or tap another pill to override).
3. Press a shortcut (e.g. **Ctrl+C**, **Cmd+V** on macOS). The captured keys appear as labeled chips.
4. Read **What it does** on the selected OS; expand **On other systems** when cross-platform entries exist.
5. If you see **Shortcut not in database**, the combo is not in the built-in catalog (it may still work in apps).
6. Click **Reset** to clear chips and the last lookup, then focus the stage again for another combo.

[**Try it now →**](https://zonotools.com/tools/shortcut-identifier)

---

## Guide

## Introduction

**Keyboard Shortcut Identifier** listens for key combinations, normalizes modifier labels for **Windows**, **macOS**, and **Linux**, and shows a **human-readable description** when the combo exists in the built-in database.

## Purpose

- Learn what common shortcuts do across operating systems.
- Disambiguate Ctrl vs Cmd vs Super naming in docs.

## Key Features

- **OS selector pills** plus auto-detect for modifier labeling (Ctrl / Cmd / Super).
- On match: title + description; optional **other OS** equivalents in one panel.
- **Reset** clears the last captured combo.

## Common Use Cases

- Writing internal wiki tables (“what is Ctrl+Shift+T on Mac?”).
- Onboarding users who switch between Windows and macOS laptops.

## Best Practices

- Avoid destructive combos (force quit, delete) while focused — `preventDefault` keeps them inside the page but habits die hard.
- If “unknown”, the combo may still exist in **your IDE** — this database covers common OS-level shortcuts only.

## Comparison metrics

This tool does **not** output numeric benchmarks. **Match vs no-match** and **cross-OS rows** are qualitative — use consistency of labels when documenting shortcuts for teams.
