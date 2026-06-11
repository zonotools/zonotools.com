---
toolId: what-cpu-architecture-am-i-using
title: What CPU Architecture Am I Using
description: Detect CPU architecture (x86_64, arm64, and more) and bitness from Client Hints and user agent.
seoTitle: What CPU Architecture Am I Using? - x64 & ARM Check Free
seoDescription: >-
  Find your CPU architecture instantly — x86_64, arm64, bitness, and logical cores. From User-Agent Client Hints and
  user agent, detected locally.
keywords:
  - what cpu architecture am i using
  - my cpu architecture
  - x86 or arm64
  - processor architecture checker
  - am i on arm or x86
  - cpu bitness
howToUse:
  - Open the page — your CPU architecture appears at the top when your browser exposes it.
  - Read architecture, bitness, and logical core count in the Details card.
  - Click Copy to save the architecture label for a download or support ticket.
faq:
  - question: What CPU architecture am I using?
    answer: >-
      The headline shows values like x86_64 (64-bit) or arm64 (64-bit) when User-Agent Client Hints or user agent
      inference can determine them. This is the instruction set family, not the retail CPU name (for example Intel Core
      i7).
  - question: What is the difference between x86_64 and arm64?
    answer: >-
      x86_64 is the 64-bit Intel/AMD PC architecture. arm64 (AArch64) is the 64-bit ARM architecture used on Apple
      Silicon Macs, most phones, and many newer Windows ARM laptops. Software builds are often separate for each.
  - question: Why does it say inferred from user agent?
    answer: >-
      Firefox and some privacy modes do not expose high-entropy Client Hints. The page falls back to parsing tokens like
      Win64, x64, or arm64 from the user agent string — less precise but still useful.
  - question: Is this my exact CPU model?
    answer: >-
      No. This page reports architecture and bitness, not whether you have an M2, Ryzen 7, or Snapdragon chip. Check
      your system About screen or specs for the marketing model.
  - question: What are logical CPU cores?
    answer: >-
      navigator.hardwareConcurrency reports how many threads the browser will use for parallel work. It is a hint, not a
      full spec sheet — physical cores and hyper-threading can differ by OS reporting.
  - question: Is any data sent to a server?
    answer: No. Values are read from browser APIs locally.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/what-cpu-architecture-am-i-using
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# What CPU Architecture Am I Using

[**Open What CPU Architecture Am I Using on ZonoTools →**](https://zonotools.com/tools/what-cpu-architecture-am-i-using)

Detect CPU architecture (x86_64, arm64, and more) and bitness from Client Hints and user agent.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/what-cpu-architecture-am-i-using](https://zonotools.com/tools/what-cpu-architecture-am-i-using) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `what-cpu-architecture-am-i-using` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page — your CPU architecture appears at the top when your browser exposes it.
2. Read architecture, bitness, and logical core count in the Details card.
3. Click Copy to save the architecture label for a download or support ticket.

[**Try it now →**](https://zonotools.com/tools/what-cpu-architecture-am-i-using)

---

## Guide

## Introduction

**What CPU Architecture Am I Using** shows the instruction-set family your browser reports — **x86_64**, **arm64**, **32-bit** vs **64-bit**, and how many logical CPU cores are visible — so you pick the right native build or understand emulator and Rosetta scenarios.

Download pages often offer \"x64\", \"ARM64\", or \"Apple Silicon\" builds. This page answers which bucket your **browser session** falls into, using the same Client Hints and user agent signals developers rely on.

## Common architecture labels

| Label | Typical hardware |
| --- | --- |
| **x86_64** | Intel/AMD PCs and laptops (64-bit) |
| **arm64** | Apple Silicon Macs, iPhones, most Android phones, Windows ARM |
| **x86** | Older 32-bit Windows systems |
| **unknown** | Hints blocked or ambiguous user agent |

## Common use cases

- **Choosing an installer** — ARM64 vs x64 vs Universal on Mac or Windows.
- **WebAssembly and native modules** — confirm architecture before loading a binary tied to CPU family.
- **Remote desktop / VM** — see what the guest browser reports inside the session.
- **Education** — explain why an old x86 app does not run natively on arm64 without emulation.

## Best practices

- Prefer **Client Hints** rows when present — they are more accurate than inference on Chromium browsers.
- Do not confuse **architecture** with **OS** — an arm64 Mac still reports macOS; see [what operating system am I using](https://zonotools.comhttps://zonotools.com/tools/what-operating-system-am-i-using).
- For full hardware context, open [device info](https://zonotools.comhttps://zonotools.com/tools/device-info).
- Apple Silicon Macs running x86 apps via Rosetta may still report arm64 to the browser — the app binary can differ from the OS architecture.
