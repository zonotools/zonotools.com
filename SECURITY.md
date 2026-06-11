# Security Policy — ZonoTools Documentation Repo

This repository is **public documentation** for [ZonoTools](https://zonotools.com/). It must never contain secrets or internal infrastructure details.

## Never commit

- API keys (Resend, Sanity, IndexNow, etc.)
- Admin usernames, passwords, or session tokens
- `.env`, `.env.local`, or credential files
- Private URLs, staging-only endpoints, or internal admin paths
- Customer data or PII

## Safe content

- Public tool names, descriptions, and how-to guides
- Links to `https://zonotools.com` tool and hub pages
- SEO-friendly FAQs and best practices (already public on the website)

## Export safety

The `docs:export` script in the main app repo runs automated secret-pattern checks before writing files here. If export fails, fix the source content in `content/tools/` before retrying.

## Report issues

If you find sensitive data in this repo, remove it immediately and rotate any exposed credentials.
