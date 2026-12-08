# aureahosting

## Purpose

This repository contains the production website for AUREA, a short-term rental property management company. It holds the site source files, images, and supporting scripts.

## Directory Structure

| Path | Description |
|------|-------------|
| `areas/` | HTML pages for individual service area locations (Brighton, CBD, Glenelg, Norwood, Prospect, Stirling) |
| `assets/` | Web fonts used by the site (Satoshi and Switzer families, in woff2 and otf formats) |
| `guides/` | HTML template for owner guide pages |
| `images/` | Site imagery including editorial photos, logos, favicons, and Open Graph covers |
| `next/` | Second build output of the site, containing its own full set of HTML pages and routing files |
| `scripts/` | Utility and maintenance scripts (Python and JavaScript) |

Top-level files of note:

| File | Description |
|------|-------------|
| `index.html` | Homepage for the root site build |
| `about.html` | About page |
| `areas.html` | Areas overview page |
| `contact.html` | Contact page |
| `faq.html` | FAQ page |
| `fees.html` | Fees page |
| `card.html` | Business card / contact card page |
| `404.html` | Custom 404 error page |
| `Aurea-Owner-Agreement.html` | Owner agreement document |
| `Aurea-Owner-Appointment-Form.html` | Owner appointment form document |
| `app.js` | Shared site JavaScript |
| `data.js` | Site data JavaScript |
| `ed-home.js` | Homepage-specific JavaScript |
| `lucide.js` | Bundled Lucide icon library |
| `_redirects` | URL redirect rules (Netlify format) |
| `_headers` | HTTP response header rules (Netlify format) |
| `llms.txt` | Crawl hints for language model indexers |
| `AUDIT.md` | Site audit notes |
| `BRAND.md` | Brand reference notes |

## Key Files

- `index.html` - Primary entry point for the root site build; serves as the homepage.
- `next/index.html` - Entry point for the `next/` build of the site.

## Build Process

No build tooling (package.json, Makefile, or build script) is defined in this repository. The site consists of static, pre-built HTML, CSS, JavaScript, and image files. No build step is required to serve the content.
