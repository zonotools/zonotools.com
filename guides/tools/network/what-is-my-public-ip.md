---
toolId: what-is-my-public-ip
title: What Is My Public IP
description: Detect your public IP via HTTP and WebRTC — compare both methods and spot VPN leaks.
seoTitle: What Is My Public IP? - HTTP & WebRTC Check (Free)
seoDescription: >-
  Find your public IP instantly. Compare HTTP and WebRTC detection side by side to spot VPN or proxy leaks — copy your
  address in one click.
keywords:
  - what is my public ip
  - my public ip
  - public ip address
  - show public ip
  - find my public ip
  - public ip checker
howToUse:
  - Open the page — your public IP is detected via HTTP automatically.
  - Compare the WebRTC (STUN) row below to see if both methods report the same address.
  - Click Copy to save the HTTP public IP for firewall rules or support tickets.
faq:
  - question: What is my public IP?
    answer: >-
      Your public IP is the routable address the internet sees when you connect — assigned by your ISP or VPN provider.
      It appears at the top of this page via a normal HTTP request, the same way any website would detect your
      connection.
  - question: What is the difference between public and local IP?
    answer: >-
      A public IP is visible on the internet (for example 203.0.113.42). A local IP (for example 192.168.1.5) exists
      only on your home or office LAN. This page shows your public address, not your router-internal one.
  - question: Why compare HTTP and WebRTC?
    answer: >-
      HTTP detection shows what most websites see. WebRTC uses STUN to discover addresses through a separate browser
      path. If they disagree while you are on a VPN, WebRTC may be leaking your real ISP IP.
  - question: Does a VPN hide my public IP?
    answer: >-
      A working VPN replaces your public IP with the VPN server's exit address in HTTP traffic. However, WebRTC can
      sometimes bypass the tunnel and expose a different IP — the comparison on this page helps you spot that.
  - question: How is this different from What Is My IP?
    answer: >-
      What Is My IP shows your address plus location, ISP, and timezone. This page focuses on public IP detection and
      adds a WebRTC comparison row for leak checking.
  - question: Can my public IP change?
    answer: >-
      Yes. Most home broadband connections use dynamic IPs that rotate periodically. Refresh this page after
      reconnecting your router or toggling a VPN to see the current value.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/what-is-my-public-ip
hubUrl: https://zonotools.com/hub/network-tools
categoryId: network-tools
categoryLabel: Network Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# What Is My Public IP

[**Open What Is My Public IP on ZonoTools →**](https://zonotools.com/tools/what-is-my-public-ip)

Detect your public IP via HTTP and WebRTC — compare both methods and spot VPN leaks.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/what-is-my-public-ip](https://zonotools.com/tools/what-is-my-public-ip) |
| **Category** | [Network Tools](https://zonotools.com/hub/network-tools) · [All Network Tools guides](./../categories/network-tools.md) |
| **Tool ID** | `what-is-my-public-ip` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page — your public IP is detected via HTTP automatically.
2. Compare the WebRTC (STUN) row below to see if both methods report the same address.
3. Click Copy to save the HTTP public IP for firewall rules or support tickets.

[**Try it now →**](https://zonotools.com/tools/what-is-my-public-ip)

---

## Guide

## Introduction

**What Is My Public IP** detects the address the internet sees when you browse, using two independent methods: a standard HTTP request and a WebRTC STUN probe. Both results appear on one page so you can confirm they match — or spot a mismatch that may indicate a VPN or proxy leak.

Public IP is what remote servers log, what firewalls whitelist, and what geolocation databases map to a city and ISP. Knowing yours — and verifying that every browser path reports the same value — should not require multiple tools. This page combines both checks instantly.

## What is a public IP?

A **public IP address** is a globally routable identifier assigned to your connection by an ISP, mobile carrier, hosting provider, or VPN exit node. Every device on your home network typically shares one public IPv4 address through your router's NAT table.

| Detection method | What it measures |
| --- | --- |
| **HTTP request** | The IP this page's server sees — same as most websites |
| **WebRTC (STUN)** | Addresses gathered via ICE candidates in the browser |

When both methods agree, your browser paths are consistent. When they differ — especially on a VPN — WebRTC may be exposing an address your VPN does not cover.

## Common use cases

- **VPN leak check** — confirm HTTP and WebRTC show the same public IP while connected.
- **Firewall setup** — copy your public IP for whitelisting on a server, database, or SaaS admin panel.
- **Support and troubleshooting** — paste your public IP when an ISP or app asks for it.
- **Before and after VPN** — refresh with VPN off, then on, to verify the address actually changed.

## Best practices

- Run the check **in the browser you use daily** — extensions and profiles can affect WebRTC behavior.
- If HTTP and WebRTC **mismatch on a VPN**, enable WebRTC leak protection in your VPN app or browser, then run the full [WebRTC leak test](https://zonotools.comhttps://zonotools.com/tools/webrtc-leak).
- Remember public IP geolocation is **approximate** — the city shown may be your ISP's hub, not your exact street.
- For location and ISP details alongside your address, see [what is my IP](https://zonotools.comhttps://zonotools.com/tools/what-is-my-ip); for LAN addresses, open [what is my local IP](https://zonotools.comhttps://zonotools.com/tools/what-is-my-local-ip).
