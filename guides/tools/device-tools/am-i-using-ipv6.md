---
toolId: am-i-using-ipv6
title: Am I Using IPv6
description: See whether your connection uses IPv6 or is IPv4-only — HTTP and WebRTC checks.
seoTitle: Am I Using IPv6? - IPv6 Connection Check Free
seoDescription: >-
  Check if your connection uses IPv6. Clear Yes or No headline plus detected IPv6 addresses from HTTP and WebRTC when
  available.
keywords:
  - am i using ipv6
  - do i have ipv6
  - ipv6 enabled check
  - is ipv6 working
  - ipv6 connection test
  - dual stack check
howToUse:
  - Open the page — Yes or No appears at the top after HTTP and WebRTC checks.
  - If Yes, read the IPv6 addresses listed in the subheadline and Details.
  - Click Refresh after changing networks or enabling IPv6 on your router.
faq:
  - question: Am I using IPv6?
    answer: >-
      Yes if this page detects at least one IPv6 address on your HTTP connection or via WebRTC ICE candidates, or if
      your HTTP session reports IPv6 as the IP version. No means only IPv4 was observed on this path.
  - question: Why do I have IPv6 at home but this says No?
    answer: >-
      Some networks, VPNs, or browsers disable IPv6 or hide it in WebRTC. Try disabling VPN, confirm router IPv6
      settings, and refresh.
  - question: Is IPv6 required in 2026?
    answer: >-
      Most sites still work on IPv4. IPv6 matters for dual-stack networks, some games, P2P, and future-proofing when
      carriers expand deployment.
  - question: How is this different from What Is My IPv6?
    answer: >-
      What Is My IPv6 lists every address found with more detail. This page gives a simple Yes/No answer for quick
      connectivity checks.
  - question: Can a VPN hide IPv6?
    answer: >-
      Yes. IPv4-only VPN tunnels may leave IPv6 exposed outside the VPN. If you use a VPN, also run [WebRTC leak
      test](/tools/webrtc-leak) when IPv6 appears unexpectedly.
  - question: Is anything uploaded?
    answer: HTTP IP detection may use the site’s my-ip API. WebRTC scanning runs locally in the browser.
lastReviewed: '2026-06-03'
status: published
liveUrl: https://zonotools.com/tools/am-i-using-ipv6
hubUrl: https://zonotools.com/hub/device-tools
categoryId: device-tools
categoryLabel: Device Tools
docsSource: zonotools.com
exportedAt: '2026-06-11'
---

# Am I Using IPv6

[**Open Am I Using IPv6 on ZonoTools →**](https://zonotools.com/tools/am-i-using-ipv6)

See whether your connection uses IPv6 or is IPv4-only — HTTP and WebRTC checks.

| | |
| --- | --- |
| **Live tool** | [https://zonotools.com/tools/am-i-using-ipv6](https://zonotools.com/tools/am-i-using-ipv6) |
| **Category** | [Device Tools](https://zonotools.com/hub/device-tools) · [All Device Tools guides](./../categories/device-tools.md) |
| **Tool ID** | `am-i-using-ipv6` |
| **Runs in browser** | No install · No account required for core tools |

---

## Quick start

1. Open the page — Yes or No appears at the top after HTTP and WebRTC checks.
2. If Yes, read the IPv6 addresses listed in the subheadline and Details.
3. Click Refresh after changing networks or enabling IPv6 on your router.

[**Try it now →**](https://zonotools.com/tools/am-i-using-ipv6)

---

## Guide

## Introduction

**Am I Using IPv6** answers a simple question with a clear **Yes** or **No** headline, then lists any IPv6 addresses detected on your current connection. Dual-stack internet is common on modern fiber and mobile networks, but many setups still run IPv4 only — this page tells you which world your browser is in right now.

IPv6 matters when a game server prefers AAAA records, when your VPN claims “IPv6 leak protection,” or when a hosting panel asks for dual-stack. You should not need to run `ping6` from a terminal for a first answer — open this page instead.

## IPv4-only vs dual-stack

| Result | Meaning |
| --- | --- |
| **Yes — IPv6 detected** | At least one IPv6 address or IPv6 HTTP path observed |
| **No — IPv4-only** | No IPv6 on HTTP or WebRTC for this session |
| **Addresses listed** | Concrete IPv6 candidates (may be multiple interfaces) |

IPv6 addresses look like `2001:db8::1` — longer hexadecimal groups separated by colons.

## What we check

1. **HTTP path** — whether your connection to this site (and the my-ip lookup) sees an IPv6 client address.
2. **WebRTC ICE** — whether IPv6 candidates appear in a local STUN gather (same technique as leak tests).

Either path saying IPv6 yields **Yes**.

## Common use cases

- **Router setup** — confirm ISP delegated IPv6 after enabling it in admin UI.
- **VPN audit** — see if IPv6 still works outside the tunnel.
- **Developer testing** — verify dual-stack before deploying IPv6-only features.
- **Deeper address list** — follow up with [what is my IPv6](https://zonotools.comhttps://zonotools.com/tools/what-is-my-ipv6).

## Best practices

- Test on the **network you care about** — office Wi‑Fi vs phone data differ.
- **Refresh** after toggling VPN or rebooting the router.
- Do not confuse **Yes** with “all traffic is IPv6” — some apps may still prefer IPv4.
- For public IPv4 address, see [what is my IP](https://zonotools.comhttps://zonotools.com/tools/what-is-my-ip); for leaks, [WebRTC leak test](https://zonotools.comhttps://zonotools.com/tools/webrtc-leak).
