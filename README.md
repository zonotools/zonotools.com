# ZonoTools Documentation

> **422+ free in-browser tools** for developers, designers, and technical teams.  
> **[Open ZonoTools →](https://zonotools.com/)** · **[Browse all tools →](https://zonotools.com/all)**

This repository is the **public guide layer** for [ZonoTools](https://zonotools.com/). Read here, click through to the live site — each guide links directly to the working tool.

---

## Start here (developers)

| I want to… | Link |
| --- | --- |
| **Use a tool now** | [Popular tools](./guides/POPULAR-TOOLS.md) or [ZonoTools /all](https://zonotools.com/all) |
| **Browse by category** | [Guides index](./guides/README.md) |
| **Understand the product** | [Site overview](./SITE-OVERVIEW.md) |
| **Integrate / script** | [catalog/tools.json](./catalog/tools.json) + [catalog README](./catalog/README.md) |

---

## Popular tools

| Tool | Category | Guide in this repo |
| --- | --- | --- |
| [JSON Formatter](https://zonotools.com/tools/json-formatter) | Developer | [Guide](./guides/tools/developer/json-formatter.md) |
| [JSON Validator](https://zonotools.com/tools/json-validator) | Developer | [Guide](./guides/tools/developer/json-validator.md) |
| [JWT Decoder](https://zonotools.com/tools/jwt-decoder) | Developer | [Guide](./guides/tools/developer/jwt-decoder.md) |
| [bcrypt Generator](https://zonotools.com/tools/bcrypt-generator) | Encoding & Hashing | [Guide](./guides/tools/crypto-cluster/bcrypt-generator.md) |
| [Markdown Preview](https://zonotools.com/tools/markdown-preview) | Text Tools | [Guide](./guides/tools/text/markdown-preview.md) |
| [Regex Tester](https://zonotools.com/tools/regex-tester) | Developer | [Guide](./guides/tools/developer/regex-tester.md) |
| [Android Icon Generator](https://zonotools.com/tools/android-icon-generator) | Image Tools | [Guide](./guides/tools/image/android-icon-generator.md) |
| [iOS Icon Generator](https://zonotools.com/tools/ios-icon-generator) | Image Tools | [Guide](./guides/tools/image/ios-icon-generator.md) |
| [Favicon Generator](https://zonotools.com/tools/favicon-generator) | Image Tools | [Guide](./guides/tools/image/favicon-generator.md) |
| [Image Converter](https://zonotools.com/tools/image-converter) | Image Tools | [Guide](./guides/tools/image/image-converter.md) |
| [Image Compressor](https://zonotools.com/tools/img-compressor) | Image Tools | [Guide](./guides/tools/image/img-compressor.md) |
| [DMARC Checker](https://zonotools.com/tools/dmarc-checker) | Developer | [Guide](./guides/tools/developer/dmarc-checker.md) |
| [Disposable Email Checker](https://zonotools.com/tools/disposable-email-checker) | Developer | [Guide](./guides/tools/developer/disposable-email-checker.md) |
| [Meta Tag Preview](https://zonotools.com/tools/meta-preview) | SEO & Web | [Guide](./guides/tools/seo/meta-preview.md) |
| [Robots.txt Generator](https://zonotools.com/tools/robots-txt-generator) | SEO & Web | [Guide](./guides/tools/seo/robots-txt-generator.md) |
| [What Is My IP](https://zonotools.com/tools/what-is-my-ip) | Network Tools | [Guide](./guides/tools/network/what-is-my-ip.md) |
| [Color Converter](https://zonotools.com/tools/color-converter) | Color & Design | [Guide](./guides/tools/color/color-converter.md) |
| [UUID Generator](https://zonotools.com/tools/uuid-generator) | Encoding & Hashing | [Guide](./guides/tools/crypto-cluster/uuid-generator.md) |

[See all popular picks →](./guides/POPULAR-TOOLS.md)

---

## Categories (13)

| Category | Tools | Live hub | Docs index |
| --- | ---: | --- | --- |
| Developer | 56 | [Open →](https://zonotools.com/hub/developer-tools) | [Browse](./guides/categories/developer-tools.md) |
| Text Tools | 17 | [Open →](https://zonotools.com/hub/text-tools) | [Browse](./guides/categories/text-tools.md) |
| HTML / CSS / JS | 7 | [Open →](https://zonotools.com/hub/html-css-js) | [Browse](./guides/categories/html-css-js.md) |
| Encoding & Hashing | 10 | [Open →](https://zonotools.com/hub/encoding-hashing-tools) | [Browse](./guides/categories/encoding-hashing-tools.md) |
| Color & Design | 79 | [Open →](https://zonotools.com/hub/color-design-tools) | [Browse](./guides/categories/color-design-tools.md) |
| Image Tools | 90 | [Open →](https://zonotools.com/hub/image-tools) | [Browse](./guides/categories/image-tools.md) |
| SEO & Web | 3 | [Open →](https://zonotools.com/hub/seo-web-tools) | [Browse](./guides/categories/seo-web-tools.md) |
| Generator | 7 | [Open →](https://zonotools.com/hub/generator-tools) | [Browse](./guides/categories/generator-tools.md) |
| Network Tools | 21 | [Open →](https://zonotools.com/hub/network-tools) | [Browse](./guides/categories/network-tools.md) |
| Math & Calc | 5 | [Open →](https://zonotools.com/hub/math-calculators) | [Browse](./guides/categories/math-calculators.md) |
| Time & Date | 4 | [Open →](https://zonotools.com/hub/time-date) | [Browse](./guides/categories/time-date.md) |
| Device Tools | 119 | [Open →](https://zonotools.com/hub/device-tools) | [Browse](./guides/categories/device-tools.md) |
| Create & Play | 19 | [Open →](https://zonotools.com/hub/create-play) | [Browse](./guides/categories/create-play.md) |

---

## What's in this repo

| Path | For humans | For bots |
| --- | --- | --- |
| `guides/tools/` | How-to, FAQ, best practices per tool | Long-form crawlable text |
| `guides/categories/` | Category tables with **Open →** links | Internal linking |
| `guides/POPULAR-TOOLS.md` | Curated entry points | — |
| `catalog/tools.json` | Copy-paste URLs | Structured discovery |
| `llms.txt` / `sitemap.txt` | — | Crawler hints |

**Not included:** app source, API keys, `.env`, admin routes. See [SECURITY.md](./SECURITY.md).

---

## Update these docs

From the main app repo (`mega_tools_nextjs`):

```bash
npm run docs:export
```

Export copies published content from `content/tools/` and blocks secrets automatically.

---

**[zonotools.com](https://zonotools.com/)** · [About](https://zonotools.com/about) · [FAQ](https://zonotools.com/faq) · [Privacy](https://zonotools.com/privacy-policy)
