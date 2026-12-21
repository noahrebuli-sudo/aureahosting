# aureahosting

This repository is the hosting and site workspace for AUREA, a short-stay property management company based in Adelaide, South Australia. It contains the live public website, all staged work-in-progress pages, and supporting brand and audit documentation. The codebase is a static HTML/CSS/JS site deployed via Netlify, using flat HTML files for each page rather than a build framework.

## Repository structure

| Path | Description |
|------|-------------|
| `index.html` | Homepage for the live site |
| `about.html`, `contact.html`, `faq.html`, `fees.html`, `areas.html`, `card.html` | Main public pages |
| `Aurea-Owner-Agreement.html`, `Aurea-Owner-Appointment-Form.html` | Owner-facing legal and onboarding documents |
| `app.js` | Main site JavaScript |
| `data.js` | Site-wide data referenced by scripts |
| `areas/` | Individual suburb/area landing pages (Brighton, Stirling, Norwood, Prospect, Glenelg, CBD) |
| `guides/` | Template files for guest and owner guides |
| `images/` | All site images, editorial photography, and icons |
| `assets/fonts/` | Web font files (Satoshi and Switzer families) |
| `next/` | Staging directory - in-progress revisions of pages before they go live |
| `_redirects` | Netlify redirect rules |
| `_headers` | Netlify response header rules |
| `llms.txt` | Guidance for AI crawlers about this site |
| `AUDIT.md` | General site audit notes |
| `AUDIT-2026-04-22.md` | Dated audit snapshot from April 2026 |
| `CMS-AUDIT.md` | Content management audit |
| `SECURITY-AUDIT.md` | Security review notes |
| `BRAND.md` | Brand guidelines and design reference |
| `aurea-noah.vcf` | Founder contact card |

## Working in this repo

**Where in-progress work lives.** The `next/` directory is the staging area. New or revised pages are developed there first. Each file in `next/` mirrors a path in the root - for example, `next/index.html` is the in-progress replacement for `index.html`. Work stays in `next/` until it is reviewed and ready to promote.

**Where audit and brand documentation lives.** The root-level Markdown files (`AUDIT.md`, `AUDIT-2026-04-22.md`, `CMS-AUDIT.md`, `SECURITY-AUDIT.md`, `BRAND.md`) hold ongoing reference material for the site's content, structure, branding decisions, and security posture. These are living documents and should be updated whenever significant changes are made.

**How changes are promoted from staging to live.** Once a page in `next/` is approved, its file is copied to (or replaces) the corresponding file in the repository root. The site is served directly from the root by Netlify, so a file at the root is immediately live on the next deploy. No build step is required - changes to HTML, JS, or CSS files in the root take effect as soon as they are deployed.

**Routing and headers.** The `_redirects` and `_headers` files control Netlify routing rules and HTTP response headers. Edit these files if you need to add redirects, change caching policy, or adjust security headers site-wide.
