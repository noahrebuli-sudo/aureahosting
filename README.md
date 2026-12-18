# Aurea Hosting - Website

## Overview

Static HTML/CSS/JS marketing site for Aurea Hosting (aureahosting.com.au). No framework, no build step. All pages are plain HTML files served directly from the repository root.

## Tech stack

- Vanilla HTML pages (index.html, about.html, areas.html, contact.html, faq.html, fees.html, report.html, etc.)
- Single `styles.css` stylesheet with self-hosted `@font-face` declarations
- `app.js` for site-wide behaviour; `data.js` for site data
- `lucide.js` - vendored Lucide icon library (self-hosted)
- MapLibre GL loaded via unpkg CDN on the areas page (`areas.html`)
- Fontshare fonts (Satoshi and Switzer) self-hosted in `assets/fonts/`
- Formspree contact form integration (`contact.html`)
- MailerLite integration on `report.html`
- Google tag manager and Meta Pixel across marketing pages

## Repository layout

```
index.html              Homepage
about.html              About page
areas.html              Service areas overview (uses MapLibre)
contact.html            Contact form (Formspree)
faq.html                Frequently asked questions
fees.html               Pricing and fees
report.html             Yield report page (MailerLite)
404.html                Custom 404 page
app.js                  Main site JavaScript
data.js                 Site data
styles.css              Global stylesheet
lucide.js               Vendored Lucide icons
_headers                Cloudflare Pages security headers
_redirects              Cloudflare Pages redirect rules
areas/                  Suburb-specific landing pages
guides/                 Guide page templates
images/                 Image assets (photos, logos, favicons)
assets/                 Self-hosted fonts (woff2 and otf)
tools/                  Internal tooling pages
next/                   In-progress rework (status undocumented)
AUDIT.md                Audit document (see below)
AUDIT-2026-04-22.md     Audit document (see below)
CMS-AUDIT.md            Audit document (see below)
SECURITY-AUDIT.md       Security audit (see below)
BRAND.md                Brand guidelines
```

## Local development

There is no build tooling. The site can be served locally with any static file server. Example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000` in a browser. There are no environment variables or secrets required to run the site locally.

## Deployment

The site is hosted on Cloudflare Pages. The `_headers` file controls all security headers applied to responses; see `SECURITY-AUDIT.md` for a full review of the header configuration.

Branch pushes produce preview deployments automatically via Cloudflare Pages. Production deployments are managed through the Cloudflare dashboard.

## Audits and documentation

- **AUDIT.md** - General site audit. Predates the removal of the CMS (admin.html and cms.js were deleted in PR #25); may describe repository structure that no longer exists.
- **AUDIT-2026-04-22.md** - Follow-up audit from April 2026. Also predates the CMS removal; treat structural claims with caution.
- **CMS-AUDIT.md** - Detailed CMS audit. Describes admin.html and cms.js which were subsequently deleted in PR #25; describes a repo state that no longer exists.
- **SECURITY-AUDIT.md** (2026-07-29) - Security headers and deployment audit. This is the most current audit; it records the removal of the CMS and that Lucide is now self-hosted.
