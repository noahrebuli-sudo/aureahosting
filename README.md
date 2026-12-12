# aureahosting

## Overview

This is the development repository for the AUREA Hosting website, a short-term property
management and hosting service. The repository contains the full site source including HTML
pages, JavaScript, images, fonts, and deployment configuration. The `next/` directory holds
the current version of the site that is served locally and deployed; root-level HTML files
represent an earlier iteration of the site.

## Repository layout

- `next/` - current site root; served by the local development server
- `areas/` - HTML pages for individual geographic area listings
- `assets/` - static assets, primarily web fonts (woff2 and otf formats)
- `images/` - image assets used across the site (photos, logos, icons)
- `scripts/` - utility scripts including a local development server
- `index.html` - root-level home page (earlier iteration)
- `about.html`, `contact.html`, `faq.html`, `fees.html`, `areas.html` - root-level site pages (earlier iteration)
- `app.js` - main site JavaScript
- `data.js` - site data used by JavaScript
- `ed-home.js` - additional JavaScript module
- `lucide.js` - bundled icon library
- `BRAND.md` - brand system reference extracted from site styles
- `AUDIT.md`, `CMS-AUDIT.md`, `SECURITY-AUDIT.md` - site audit documents
- `_redirects`, `_headers` - Netlify hosting configuration
- `llms.txt` - instructions for LLM crawlers
- `404.html` - top-level not-found page
- `Aurea-Owner-Agreement.html`, `Aurea-Owner-Appointment-Form.html` - owner legal documents

## Getting started

To run the site locally, serve the `next/` directory using the included Python server:

```
python3 scripts/serve.py
```

This starts a local server at `http://localhost:8080` by default. An optional port argument
is accepted:

```
python3 scripts/serve.py 3000
```

The server requires Python 3 and uses the standard library only, with no additional
dependencies to install.

## Contributing

Keep changes small and focused on a single concern per commit. Do not commit secrets,
credentials, or any `.env` files. Match the formatting and naming conventions of existing
files in the directory you are editing. When adding or editing HTML pages, follow the
structure of nearby pages in the same directory.
