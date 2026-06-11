# Contributing

## For readers (developers landing on GitHub)

- Start at [README.md](./README.md) → [guides/POPULAR-TOOLS.md](./guides/POPULAR-TOOLS.md)
- Each tool guide begins with **Open on ZonoTools →** — that is the live app link
- Category tables use **Open →** for the website and **Read** for the markdown guide

## Updating guides (maintainers)

1. Edit SEO markdown in the main app repo: `mega_tools_nextjs/content/tools/` or `content/hub/`.
2. Run `npm run docs:export` from the app repo.
3. Commit changes in **both** repos if needed.

Do not hand-edit generated files under `guides/tools/`, `guides/categories/`, `catalog/*.json`, or `README.md` — they are overwritten on export.

## Adding a new tool

Add the tool in the main app (registry + UI + `content/tools/.../tool-id.md`), then re-run export.
