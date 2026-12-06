# aureahosting

## Purpose

This repository contains the website and hosting assets for AUREA (Aurea Hosting), a short-term property management service based in Adelaide, Australia. All work here is development work for AUREA. The site is a static site built with vanilla HTML, CSS, and JavaScript - no framework or static site generator is used.

## Structure

Top-level files and directories present in the repository:

| Path | Description |
|---|---|
| `index.html` | Homepage |
| `about.html` | About page |
| `areas.html` | Service areas overview page with map |
| `contact.html` | Owner application/contact form |
| `faq.html` | Accordion FAQ page |
| `fees.html` | Fees and pricing page |
| `card.html` | Digital business card page |
| `404.html` | Custom 404 error page |
| `Aurea-Owner-Agreement.html` | Legal owner agreement (noindex) |
| `Aurea-Owner-Appointment-Form.html` | Printable owner appointment form (noindex) |
| `app.js` | Main site interactions, calculator, and animations |
| `data.js` | Site data file |
| `ed-home.js` | Editor/homepage JavaScript |
| `lucide.js` | Local copy of the Lucide icons library |
| `_redirects` | URL redirect rules (Cloudflare/CDN format) |
| `_headers` | HTTP response header rules |
| `llms.txt` | Instructions for LLM crawlers |
| `aurea-noah.vcf` | Contact vCard for the founder |
| `f961de789f114dc2b5023ab71e09cc0d.txt` | Domain or service verification file |
| `areas/` | Sub-pages for individual service areas (Brighton, CBD, Glenelg, Norwood, Prospect, Stirling) |
| `assets/` | Fonts (woff2 and otf files) |
| `guides/` | Guide page templates |
| `images/` | Site images including editorial photos, favicons, logos, and area photos |
| `next/` | Staging directory containing an in-progress revision of the site |
| `AUDIT.md` | Internal site audit (21 April 2026) |
| `AUDIT-2026-04-22.md` | Internal site audit (22 April 2026) |
| `BRAND.md` | Brand system reference (colours, typography) extracted from source |
| `CMS-AUDIT.md` | Audit of the CMS key wiring vs HTML fallback text |
| `SECURITY-AUDIT.md` | Security audit of the site |
| `README.md` | This file |
| `.gitignore` | Git ignore rules (excludes `.claude/`) |

## Maintenance

Changes to the live site are made by editing the HTML, CSS, and JavaScript files directly. The site has no build step - edited files are the served files.

Deployment configuration is not present in the repository (no `netlify.toml`, `vercel.json`, `wrangler.toml`, or `.github/workflows/` directory exists). The deployment mechanism is undocumented in this repository; it is not possible to confirm from repo contents alone how files are published to the live domain.

Redirect and header rules are defined in `_redirects` and `_headers` respectively. The format matches Cloudflare Pages/Netlify conventions, though the exact hosting provider is not confirmed by any config file in the repo.

There is no CI/CD pipeline configured in this repository.

## Known gaps / TODO

The relationship between the root-level files (the current live/served copies) and the `next/` staging directory - including what `next/` represents, how complete it is, and how changes from `next/` are promoted to the root - is not yet documented. This dual structure and its maintenance/promotion process remain to be described in a future update to this README.
