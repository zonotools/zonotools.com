---
toolId: audio-fingerprint
title: Audio Fingerprint
description: OfflineAudioContext oscillator probe — audio processing differences used in fingerprinting.
seoTitle: Audio Fingerprint Test - AudioContext Hash Free
seoDescription: >-
  Probe audio fingerprinting via OfflineAudioContext oscillator and dynamics compressor — hash processing differences
  locally.
keywords:
  - audio fingerprint
  - audio fingerprint test
  - audiocontext fingerprint
  - audio fingerprinting browser
  - offlineaudiocontext fingerprint
  - audio hash fingerprint
howToUse:
  - Open the page — audio probe runs automatically (may take a second).
  - Read the sample sum and fingerprint ID in the headline.
  - Refresh after browser updates or privacy mode changes.
faq:
  - question: What is audio fingerprinting?
    answer: >-
      Scripts render audio offline through OscillatorNode and DynamicsCompressor, then read sample output.
      Floating-point and DSP differences across OS and hardware produce distinct sums/hashes.
  - question: Why unavailable or blocked?
    answer: >-
      Some browsers disable OfflineAudioContext in private mode or return normalized output anti-fingerprinting. Safari
      and hardened profiles may differ from Chrome.
  - question: Do I need to allow microphone?
    answer: No. This uses OfflineAudioContext — no mic permission. It is not recording your room.
  - question: Will my ID match other audio fingerprint sites?
    answer: >-
      Probe parameters (frequency, compressor settings, sample range) affect the sum. This tool uses a fixed educational
      recipe; commercial trackers may differ.
  - question: Same technique as trackers?
    answer: Same family — oscillator + compressor + sample read — described in academic and industry fingerprint literature.
  - question: Is audio played aloud?
    answer: No. Rendering is offline into a buffer; you should not hear anything.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/audio-fingerprint
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Audio Fingerprint

[**Open Audio Fingerprint on ZonoTools →**](https://zonotools.com/tools/audio-fingerprint)

OfflineAudioContext oscillator probe — audio processing differences used in fingerprinting.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/audio-fingerprint](https://zonotools.com/tools/audio-fingerprint) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `audio-fingerprint` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page — audio probe runs automatically (may take a second).
2. Read the sample sum and fingerprint ID in the headline.
3. Refresh after browser updates or privacy mode changes.

[**Try it now →**](https://zonotools.com/tools/audio-fingerprint)

---

## Guide

## Introduction

**Audio Fingerprint** implements a classic **OfflineAudioContext** probe: triangle oscillator at 10 kHz through a dynamics compressor, render offline, sum absolute sample values in a fixed index range, then hash the result. Trackers use similar tricks because audio DSP paths vary subtly by OS, hardware, and browser build.

When browsers **mitigate** audio fingerprinting, you may see **blocked** or a fixed sum — both outcomes are informative for privacy reviews.

## Probe recipe

| Step | Setting |
| --- | --- |
| **Context** | 1 channel, 44100 samples, 44100 Hz |
| **Oscillator** | Triangle wave, 10000 Hz |
| **Compressor** | threshold −50, knee 40, ratio 12 |
| **Readout** | Sum of abs(samples[4500..4999]) |

The headline ID hashes the sum string with SHA-256 (first 16 hex chars shown).

## Common use cases

- **Privacy extension audit** — see if audio output is randomized.
- **Cross-browser lab** — compare Chrome vs Firefox vs Safari sums on one machine.
- **Complete fingerprint stack** — add [canvas](https://zonotools.comhttps://zonotools.com/tools/canvas-fingerprint) and [WebGL](https://zonotools.comhttps://zonotools.com/tools/webgl-fingerprint) layers.
- **Research notes** — document audio layer separately from UA hash ([browser fingerprint](https://zonotools.comhttps://zonotools.com/tools/browser-fingerprint)).

## Best practices

- Run with **sound muted or unmuted** — offline render should not depend on speakers, but browser bugs vary.
- Retry once if the first load timed out on a slow device.
- Do not confuse with [mic test](https://zonotools.comhttps://zonotools.com/tools/mic-test) — microphone tools use live input, not offline synthesis.
- Full combined ID: [what is my fingerprint](https://zonotools.comhttps://zonotools.com/tools/what-is-my-fingerprint).
