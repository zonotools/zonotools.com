---
toolId: bandwidth-calculator
title: Bandwidth Calculator
description: >-
  Convert file size and connection speed to transfer time — or solve for file size or required Mbps/Gbps. Binary MB vs
  decimal Mbps handled automatically.
seoTitle: Bandwidth Calculator - File Size vs Speed (Mbps / Gbps) Free
seoDescription: >-
  Free bandwidth calculator: file size + Mbps/Gbps to transfer time, or reverse. Binary KB/MB/GB/TB and Kbps/Mbps/Gbps.
  Fixes the MB vs Mbps mistake. No install.
keywords:
  - bandwidth calculator
  - data transfer calculator
  - mbps to mb/s
  - file size to time
  - upload time calculator
  - network speed calculator
  - download time estimate
howToUse:
  - 'Choose **Solve for**: transfer time, file size, or required speed.'
  - Enter the two known values (e.g. **100 MB** file + **100 Mbps** link when solving time).
  - 'Pick units: binary **KB/MB/GB/TB** for files; decimal **Kbps/Mbps/Gbps** for link speed.'
  - Use speed **presets** (25–10000 Mbps) for common fiber and LAN links.
  - Read the large result — add ~15% for HTTPS overhead on real downloads.
  - Click **Copy results** for estimates in tickets or planning docs.
faq:
  - question: Why does 100 MB take 8 seconds on 100 Mbps?
    answer: >-
      MB is megabytes; Mbps is megabits per second. 100 MB = 800 megabits. 800 ÷ 100 Mbps = 8 seconds at 100%
      efficiency. This is the most common 'slow Internet' misunderstanding.
  - question: Why is my real download slower than the calculator?
    answer: >-
      The tool assumes 100% line use. TCP/IP, TLS, and congestion often cost 5–15% on good links; VPN or Wi‑Fi can add
      much more. Multiply ideal time by ~1.15 for rough HTTPS planning.
  - question: KB vs KiB — which does this use?
    answer: >-
      Binary sizes: 1 KB = 1024 bytes (Windows file properties). Link speeds use decimal Mbps (1 Mbps = 1,000,000
      bits/s) like ISPs quote.
  - question: Can I find how fast a link must be for a deadline?
    answer: Yes. Choose **Required speed**, enter file size and target time in seconds — the tool solves minimum Mbps/Gbps.
  - question: Does this measure my actual Internet speed?
    answer: >-
      No. It is math only. Use a speed test site to measure live throughput; use this calculator to plan transfers from
      size + rated speed.
  - question: Does data leave my browser?
    answer: No. All math runs locally.
lastReviewed: '2026-05-26'
status: published
liveUrl: https://zonotools.com/tools/bandwidth-calculator
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Bandwidth Calculator

[**Open Bandwidth Calculator on ZonoTools →**](https://zonotools.com/tools/bandwidth-calculator)

Convert file size and link speed (Mbps/Gbps) to transfer time — or solve for size or required speed. Binary sizes, decimal bit rates.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/bandwidth-calculator](https://zonotools.com/tools/bandwidth-calculator) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `bandwidth-calculator` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Choose **Solve for**: transfer time, file size, or required speed.
2. Enter the two known values (e.g. **100 MB** file + **100 Mbps** link when solving time).
3. Pick units: binary **KB/MB/GB/TB** for files; decimal **Kbps/Mbps/Gbps** for link speed.
4. Use speed **presets** (25–10000 Mbps) for common fiber and LAN links.
5. Read the large result — add ~15% for HTTPS overhead on real downloads.
6. Click **Copy results** for estimates in tickets or planning docs.

[**Try it now →**](https://zonotools.com/tools/bandwidth-calculator)

---

## Guide

## Introduction

**Bandwidth Calculator** rearranges one equation three ways:

```
time = (file size in bytes × 8) / speed in bits per second
```

Enter any **two** of file size, link speed, and transfer time — get the third. It automatically handles **megabytes vs megabits** and unit toggles for everyday planning (game downloads, backups, uploads).

---

## How the calculator works

### Units

| Type | Units | Convention |
| --- | --- | --- |
| File size | KB, MB, GB, TB | **Binary** (1024-based), like Windows |
| Link speed | Kbps, Mbps, Gbps | **Decimal** (1000-based), like ISP ratings |

### Solve modes

| Mode | You enter | Result |
| --- | --- | --- |
| **Transfer time** | File size + speed | Seconds / minutes |
| **File size** | Time + speed | Max data in chosen size unit |
| **Required speed** | File size + time | Minimum link rate |

### Speed presets

One-click: 25, 100, 300 Mbps fiber, 1 Gbps, 2.5 GbE, 10 GbE — fills the speed field when solving time or size.

### Throughput helper

When solving **time**, the tool also shows approximate **MiB/s** at the line rate (`speed_bps ÷ 8 ÷ 1024²`) for intuition (e.g. 100 Mbps ≈ 11.9 MiB/s).

---

## Understanding results

### Ideal vs real world

| Scenario | Planning factor |
| --- | --- |
| LAN gigabit, large sequential file | Often 95%+ of ideal |
| HTTPS download from Internet | Often ×1.10–1.15 ideal time |
| VPN / high latency | ×1.3–1.5 or more |
| Congested Wi‑Fi / cellular | ×2+ possible |

### Quick reference (100% efficiency)

| Link | ~MiB/s | 4 GiB file |
| --- | --- | --- |
| 25 Mbps | ~3 | ~22 min |
| 100 Mbps | ~12 | ~5.5 min |
| 300 Mbps | ~37 | ~1.8 min |
| 1 Gbps | ~119 | ~33 s |

---

## What this measures

| Measured | How |
| --- | --- |
| Theoretical transfer time | Size × 8 / bps |
| Required bitrate for a deadline | Size × 8 / seconds |
| Max transferable size in a window | bps × seconds / 8 |

---

## What this does NOT measure

| Not measured | Why |
| --- | --- |
| Live speed test | No network probe |
| Packet loss / latency | Not in formula |
| Disk read/write speed | Bottleneck may be storage |
| Parallel streams / CDN | Single-stream ideal |
| Compression | Uses raw file size you enter |

---

## Safety

Calculator only — no network traffic generated.

---

## Common use cases

### Game or ISO download estimate

100 GB at 300 Mbps → ideal ~44 min; plan ~50 min with overhead.

### Upload deadline

Need to push 50 GB in 2 hours? Solve **required speed** → minimum Mbps.

### Explain MB vs Mbps to someone

100 MB on 100 Mbps = 8 s — calculator shows the math instantly.

---

## Related tools

- **[RAM Latency Calculator](https://zonotools.comhttps://zonotools.com/tools/ram-latency-calculator)** — DRAM CAS timings, not network throughput.
- **[Byte Calculator](https://zonotools.comhttps://zonotools.com/tools/byte-calculator)** — convert storage units without time math.
- **[Memory Test](https://zonotools.comhttps://zonotools.com/tools/memory-test)** — browser tab heap, unrelated to link speed.
- **[WebRTC Leak Test](https://zonotools.comhttps://zonotools.com/tools/webrtc-leak)** — IP exposure through WebRTC, not bandwidth planning.
