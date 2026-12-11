# aureahosting

## Purpose

This repository holds the website and hosting-operations assets for AUREA, a short-term rental management company based in Adelaide, South Australia. It is the primary territory for development and maintenance work on the public-facing site and related owner documents.

## Structure

| Path | Contents |
|---|---|
| `areas/` | Per-suburb HTML pages covering each service area |
| `assets/` | Web fonts (Satoshi and Switzer families, woff2 and otf) |
| `guides/` | Page templates for guide content |
| `images/` | Site images including logos, hero photos, and editorial photography |
| `next/` | Revised versions of the site pages |
| `index.html` | Site homepage |
| `about.html`, `areas.html`, `contact.html`, `faq.html`, `fees.html` | Core public pages |
| `card.html` | Digital contact card page |
| `app.js` | Main site JavaScript |
| `data.js` | Site data used by page scripts |
| `lucide.js` | Bundled icon library |
| `_redirects`, `_headers` | Netlify hosting configuration |
| `llms.txt` | Crawl guidance for LLM web agents |
| `BRAND.md` | Brand guidelines and design notes |
| `AUDIT.md`, `AUDIT-2026-04-22.md`, `CMS-AUDIT.md`, `SECURITY-AUDIT.md` | Audit records and findings |
| `Aurea-Owner-Agreement.html`, `Aurea-Owner-Appointment-Form.html` | Owner legal documents |

## Maintenance scope

Changes accepted in this territory are limited to hygiene work: documentation updates, test additions, comment improvements, dead code removal, and error handling fixes. No new features are accepted while the territory carries its current draft grade. Pull requests that introduce new behaviour, new dependencies, or new pages will be deferred to a future graded spec.
