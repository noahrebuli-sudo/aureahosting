# aureahosting

## Purpose

This repository holds the website and hosting assets for AUREA. It contains
the HTML pages, JavaScript, images, fonts, and platform configuration files
that make up the public-facing site.

## Repository structure

- `index.html` - site homepage
- `about.html`, `areas.html`, `contact.html`, `faq.html`, `fees.html` - main site pages
- `card.html` - digital business card page
- `404.html` - custom not-found page
- `Aurea-Owner-Agreement.html`, `Aurea-Owner-Appointment-Form.html` - owner document pages
- `app.js`, `data.js`, `ed-home.js`, `lucide.js` - client-side JavaScript
- `areas/` - HTML pages for individual service areas
- `assets/` - web fonts (woff2 and otf formats)
- `images/` - site images and editorial photography
- `guides/` - page templates
- `next/` - parallel working copy of site files
- `_redirects`, `_headers` - Netlify routing and header configuration
- `BRAND.md` - brand guidelines
- `AUDIT.md`, `AUDIT-2026-04-22.md`, `CMS-AUDIT.md`, `SECURITY-AUDIT.md` - audit and security documents
- `llms.txt` - machine-readable site description

## Local development

There is no build tooling in this repository. The site is plain static HTML,
CSS, and JavaScript, so any static file server works.

To preview locally, run from the repository root:

```
python3 -m http.server 8080
```

Then open `http://localhost:8080` in a browser.

## Maintenance

- Content changes should be made directly to the relevant HTML or JavaScript
  source files.
- This repository contains several audit and security review documents; consult
  those files when assessing site compliance or content accuracy.
- Asset updates should be placed in the appropriate subdirectory under
  `assets/` or `images/`.
- No automated deploy steps are defined or documented here.
