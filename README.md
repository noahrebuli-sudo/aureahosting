# aureahosting

## Purpose

This is the development repository for AUREA, a short-stay property hosting service. It contains the public-facing website, owner-facing documents, and supporting assets that make up the AUREA web presence.

## Repository structure

- `areas/` - Per-suburb landing pages (Brighton, CBD, Glenelg, Norwood, Prospect, Stirling)
- `assets/` - Web fonts used across the site
- `guides/` - HTML page templates
- `images/` - Site images including editorial photography and brand assets
- `next/` - Parallel directory tree containing an in-progress version of the site
- `index.html` - Site homepage
- `about.html`, `contact.html`, `faq.html`, `fees.html`, `areas.html` - Core site pages
- `card.html` - Contact card page
- `404.html` - Custom 404 error page
- `app.js` - Main site JavaScript
- `data.js` - Site data
- `lucide.js` - Icon library
- `_redirects`, `_headers` - Netlify routing and header configuration
- `llms.txt` - Machine-readable site description
- `Aurea-Owner-Agreement.html`, `Aurea-Owner-Appointment-Form.html` - Owner onboarding documents
- `BRAND.md` - Brand guidelines
- `AUDIT.md`, `AUDIT-2026-04-22.md`, `CMS-AUDIT.md`, `SECURITY-AUDIT.md` - Audit records

The relationship between the root-level site files and the `next/` directory tree is not yet documented.

## Maintenance

Maintenance for this territory covers documentation accuracy, test coverage, removal of dead code, and consistent error handling. No new features are added under the current maintenance grade.
