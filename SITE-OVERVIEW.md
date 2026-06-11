# ZonoTools — site overview for developers

[ZonoTools](https://zonotools.com/) is a collection of **422+ free in-browser utilities** — formatters, converters, generators, network checks, image tools, and more. Most tools run **locally in the browser** (no server upload) where privacy matters.

## Try it in 10 seconds

1. Open **[https://zonotools.com/all](https://zonotools.com/all)** — full searchable catalog.
2. Pick a tool, e.g. [JSON Formatter](https://zonotools.com/tools/json-formatter) or [Android Icon Generator](https://zonotools.com/tools/android-icon-generator).
3. Use it immediately — **no login** required for core tools.

## URL patterns

| Pattern | Example | Notes |
| --- | --- | --- |
| Tool (default) | `https://zonotools.com/tools/{toolId}` | Most tools |
| Category hub | `https://zonotools.com/hub/{categoryId}` | e.g. `/hub/developer-tools` |
| All tools | `https://zonotools.com/all` | Full list |
| Blog | `https://zonotools.com/blog/{category}/{slug}` | Articles |
| Excel practice | `https://zonotools.com/excel-practice/{lessonId}` | Interactive lessons |

Some tools use **canonical root URLs** (SEO landings), e.g. `/wheel-of-names`, `/bingo-card-generator`. See `catalog/tools.json` for the exact `url` per tool.

## 13 categories

- **[Developer](https://zonotools.com/hub/developer-tools)** (56 tools) — JSON/YAML/XML formatters, encoders, JWT, email DNS checks, cron builders.
- **[Text Tools](https://zonotools.com/hub/text-tools)** (17 tools) — Case conversion, diff, word count, lorem ipsum, text cleanup.
- **[HTML / CSS / JS](https://zonotools.com/hub/html-css-js)** (7 tools) — HTML/CSS/JS formatters, minifiers, and snippet helpers.
- **[Encoding & Hashing](https://zonotools.com/hub/encoding-hashing-tools)** (10 tools) — Base64, bcrypt, HMAC, MD5/SHA hashes — client-side where possible.
- **[Color & Design](https://zonotools.com/hub/color-design-tools)** (79 tools) — Color converters (HEX/RGB/HSL), palettes, contrast checks.
- **[Image Tools](https://zonotools.com/hub/image-tools)** (90 tools) — Resize, compress, convert formats, favicon & mobile icon generators.
- **[SEO & Web](https://zonotools.com/hub/seo-web-tools)** (3 tools) — Meta tags, OG images, robots.txt, sitemap helpers.
- **[Generator](https://zonotools.com/hub/generator-tools)** (7 tools) — UUIDs, passwords, QR codes, slugs, random data.
- **[Network Tools](https://zonotools.com/hub/network-tools)** (21 tools) — IP lookup, DNS, SSL, webhooks, HTTP headers.
- **[Math & Calc](https://zonotools.com/hub/math-calculators)** (5 tools) — Unit converters, percentage, age, math utilities.
- **[Time & Date](https://zonotools.com/hub/time-date)** (4 tools) — Timestamps, time zones, date diff, cron expressions.
- **[Device Tools](https://zonotools.com/hub/device-tools)** (119 tools) — Browser/device detection, keyboard & mouse tests, display checks.
- **[Create & Play](https://zonotools.com/hub/create-play)** (19 tools) — Sound generators, games, bingo, wheels, creative tools.

## Privacy model (why devs care)

- **Client-side processing** on many tools (JSON formatters, encoders, image/icon generators) — data stays in the browser.
- **No account** needed for standard tool usage.
- This docs repo contains **public guides only** — no API keys, env files, or admin internals. See [SECURITY.md](./SECURITY.md).

## Using this repo programmatically

```bash
# List all tools with live URLs
curl -s https://raw.githubusercontent.com/YOUR_ORG/zonotools_doc/main/catalog/tools.json | jq '.tools[] | {id, label, url}'
```

Fields in `catalog/tools.json`:

| Field | Meaning |
| --- | --- |
| `id` | Stable `toolId` (kebab-case) |
| `label` | Display name |
| `url` | Canonical live URL on zonotools.com |
| `hubUrl` | Category hub URL |
| `guidePath` | Path to markdown guide in this repo |
| `description` | Short summary |

## Links

| Resource | URL |
| --- | --- |
| Website | https://zonotools.com/ |
| About | https://zonotools.com/about |
| FAQ | https://zonotools.com/faq |
| Privacy | https://zonotools.com/privacy-policy |
| Live sitemap | https://zonotools.com/sitemap.xml |
| Live llms.txt | https://zonotools.com/llms.txt |
