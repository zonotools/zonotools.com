---
toolId: am-i-behind-cgnat
title: Am I Behind CGNAT
description: Check for carrier-grade NAT (100.64.0.0/10) signs in WebRTC and public IP data.
seoTitle: Am I Behind CGNAT? - Carrier-Grade NAT Check Free
seoDescription: >-
  Check if you are behind CGNAT carrier-grade NAT. Detects 100.64.0.0/10 addresses via WebRTC and explains
  port-forwarding limits.
keywords:
  - am i behind cgnat
  - cgnat checker
  - carrier grade nat
  - double nat test
  - 100.64 nat
  - port forwarding not working
howToUse:
  - Open the page — Likely yes, Likely no, or Uncertain appears after IP and WebRTC scans.
  - Read public IP, local WebRTC IPs, and the signal bullets in Details.
  - Click Refresh on the network you want to test (home broadband vs mobile hotspot).
faq:
  - question: Am I behind CGNAT?
    answer: >-
      You may be behind carrier-grade NAT if WebRTC reports a local address in 100.64.0.0/10 (RFC 6598 shared space) or
      your visible public IP sits in that range. Many home users see 192.168.x.x on LAN and a normal public IPv4 on the
      internet without CGNAT on the customer side.
  - question: What is CGNAT?
    answer: >-
      Carrier-Grade NAT lets an ISP share one public IPv4 among many customers by adding another NAT layer. Inbound
      connections from the internet to your home server often fail even with router port forwarding.
  - question: Why can’t I host a server at home?
    answer: >-
      CGNAT blocks unsolicited inbound traffic to your real public port mapping. You may need IPv6, a VPN tunnel, a
      relay service, or a business ISP plan with a dedicated public IP.
  - question: What is 100.64.0.0/10?
    answer: >-
      A reserved IPv4 range for shared address space between ISP equipment and customer routers — not routable on the
      public internet. Seeing it in WebRTC is a CGNAT clue.
  - question: How is this different from 192.168.x.x?
    answer: >-
      192.168.x.x is private LAN inside your home. 100.64.x.x often appears on the WAN side of your router when the ISP
      uses CGNAT before the true public IP.
  - question: Does this test need WebRTC?
    answer: >-
      WebRTC host candidates help expose LAN-side and CGNAT-range addresses browsers can see. If WebRTC is blocked,
      results may be Uncertain.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/am-i-behind-cgnat
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Am I Behind CGNAT

[**Open Am I Behind CGNAT on ZonoTools →**](https://zonotools.com/tools/am-i-behind-cgnat)

Check for carrier-grade NAT (100.64.x.x) signs in WebRTC and public IP data.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/am-i-behind-cgnat](https://zonotools.com/tools/am-i-behind-cgnat) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `am-i-behind-cgnat` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page — Likely yes, Likely no, or Uncertain appears after IP and WebRTC scans.
2. Read public IP, local WebRTC IPs, and the signal bullets in Details.
3. Click Refresh on the network you want to test (home broadband vs mobile hotspot).

[**Try it now →**](https://zonotools.com/tools/am-i-behind-cgnat)

---

## Guide

## Introduction

**Am I Behind CGNAT** helps explain why port forwarding, self-hosting, P2P games, or remote access from the internet may fail even when your router is configured correctly. It looks for **carrier-grade NAT** clues — especially addresses in **100.64.0.0/10** — from WebRTC and your reported public IP.

IPv4 addresses are scarce. ISPs increasingly put residential customers behind an extra NAT layer instead of giving each home a routable public IPv4. Your router still gets “an IP,” but it is not globally unique — inbound connections from the internet never reach you the way you expect.

## CGNAT in one diagram (conceptual)

```
Internet → ISP CGNAT (100.64.x.x shared) → your router (192.168.x.x) → your PC
```

Port forward on the router cannot help if the ISP does not map a public port to your CGNAT address.

## What this tool looks for

| Signal | Meaning |
| --- | --- |
| **WebRTC local 100.64.x.x** | Strong CGNAT indicator on WAN path |
| **Public IP in 100.64.0.0/10** | Unusual but definitive if shown as “public” |
| **Only 192.168.x.x local** | Normal home LAN; does not rule out ISP CGNAT upstream |
| **Uncertain** | WebRTC blocked or no local candidates |

## Common use cases

- **Home lab / NAS** — explain why friends cannot reach your service from outside.
- **Gaming NAT type Strict** — correlate with double NAT; may need IPv6 or VPN.
- **Remote desktop to home** — choose relay or Tailscale instead of raw port forward.
- **Compare networks** — test mobile hotspot vs fiber — CGNAT differs by carrier.

## Best practices

- Ask your ISP for a **public IPv4** or **IPv6** business tier if you need inbound hosting.
- Use **IPv6** or **overlay VPNs** (Tailscale, ZeroTier) when CGNAT blocks legacy IPv4 inbound.
- Pair with [what is my public IP](https://zonotools.comhttps://zonotools.com/tools/what-is-my-public-ip) and [what is my local IP](https://zonotools.comhttps://zonotools.com/tools/what-is-my-local-ip).
- For VPN exit visibility, see [am I using VPN](https://zonotools.comhttps://zonotools.com/tools/am-i-using-vpn).
