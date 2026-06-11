---
toolId: pitch-detector
title: Pitch Detector
description: Live microphone pitch detection with note, Hz, cents, and a 10-second scrolling graph.
seoTitle: Pitch Detector — Online Tuner (Hz, Note, Cents)
seoDescription: >-
  Sing or play into your mic: real-time autocorrelation reports frequency, nearest note C0–C8, octave, cents sharp/flat,
  plus hold-peak and noise threshold.
keywords:
  - pitch detector online
  - what note am i singing
  - online tuner microphone
howToUse:
  - Press Start and allow microphone access.
  - Sing or play a sustained vowel or note 15–30 cm from the mic.
  - Watch Hz, note name, octave, and cents; use Hold peak to lock the loudest pitch from recent samples.
  - Raise the noise threshold if a noisy room triggers false readings.
faq:
  - question: Is audio uploaded?
    answer: No. Autocorrelation runs entirely in your browser tab on AnalyserNode buffers.
  - question: Why does the reading jump an octave?
    answer: >-
      Low voices sometimes have a stronger second harmonic—sing slightly louder or move closer so the fundamental
      dominates.
lastReviewed: '2026-05-20'
status: published
liveUrl: https://zonotools.com/tools/pitch-detector
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Pitch Detector

[**Open Pitch Detector on ZonoTools →**](https://zonotools.com/tools/pitch-detector)

Live mic autocorrelation tuner: Hz, note, octave, cents, 10 s pitch graph, and 2 s hold-peak for vocals or instruments.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/pitch-detector](https://zonotools.com/tools/pitch-detector) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `pitch-detector` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Press Start and allow microphone access.
2. Sing or play a sustained vowel or note 15–30 cm from the mic.
3. Watch Hz, note name, octave, and cents; use Hold peak to lock the loudest pitch from recent samples.
4. Raise the noise threshold if a noisy room triggers false readings.

[**Try it now →**](https://zonotools.com/tools/pitch-detector)

---

## Guide

## Overview

Pitch Detector feeds microphone audio through a Web Audio analyser and estimates fundamental frequency via autocorrelation each animation frame. Results map to equal-tempered pitch with cent deviation from the nearest semitone.
