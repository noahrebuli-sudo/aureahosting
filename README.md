# aureahosting

This repository contains the production website for AUREA Hosting, a short-stay property management service operating across Adelaide, South Australia. It is the source of truth for the publicly deployed site at aureahosting.com.au.

## Structure

| Path | Description |
|---|---|
| _(repo root)_ | The current deployed build: `index.html` and all other live HTML pages, `app.js`, `data.js`, `ed-home.js`, Netlify config (`_headers`, `_redirects`), and supporting files served in production. |
| `next/` | The next version of the site, developed in parallel alongside the current build. Contains its own full set of HTML pages, assets, and configuration. |
| `areas/` | Area-specific landing pages for the current build (CBD, Glenelg, Norwood, etc.). |
| `assets/` | Web fonts used by the current build. |
| `images/` | Photography and graphics used by the current build. |
| `guides/` | Guide page templates. |
| `AUDIT.md`, `AUDIT-2026-04-22.md`, `CMS-AUDIT.md`, `SECURITY-AUDIT.md` | Audit and security documentation (documented separately). |
| `BRAND.md` | Brand guidelines. |
| `llms.txt` | LLM-readable site summary for AI crawlers. |

## Maintenance

Edits to the live site are made directly to the HTML, JS, and asset files at the repo root. The root-level files are what Netlify deploys to production, so changes there take effect once pushed to the main branch.

Work on the upcoming version lives in `next/`. When a change needs to land in the next build only, edit the corresponding file inside `next/`. When a change needs to go live immediately, edit the root-level file. If the same change is needed in both, update each separately.
