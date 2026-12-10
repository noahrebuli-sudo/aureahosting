# aureahosting

This repository is the production website for AUREA, a short-stay property management service operating in Adelaide, South Australia. It contains the HTML, JavaScript, images, and platform configuration that make up the public-facing site served to property owners and prospective guests.

## Structure

| Path | Description |
|------|-------------|
| `areas/` | Individual HTML pages for each service area (Brighton, CBD, Glenelg, Norwood, Prospect, Stirling) |
| `assets/` | Web fonts used across the site (Satoshi and Switzer families) |
| `guides/` | HTML templates for owner guide pages |
| `images/` | Site images including editorial photography, logos, and icons |
| `next/` | In-development build of the site, mirroring the root structure with additions under review |
| `index.html` | Homepage |
| `about.html`, `areas.html`, `contact.html`, `faq.html`, `fees.html` | Core page set |
| `Aurea-Owner-Agreement.html`, `Aurea-Owner-Appointment-Form.html` | Owner onboarding documents |
| `card.html` | Digital business card page |
| `app.js` | Main front-end JavaScript loaded by most pages |
| `data.js` | Shared site data constants consumed by `app.js` |
| `ed-home.js` | Editorial homepage scripts, loaded by `index.html` only |
| `lucide.js` | Bundled Lucide icon library (v0.460.0, third-party) |
| `_redirects` | Netlify redirect rules |
| `_headers` | Netlify response header rules |
| `llms.txt` | Machine-readable site summary for LLM crawlers |
| `BRAND.md` | Brand guidelines |
| `AUDIT.md`, `AUDIT-2026-04-22.md`, `CMS-AUDIT.md`, `SECURITY-AUDIT.md` | Audit and security documentation (documented separately) |

## Scripts

| File | Description |
|------|-------------|
| `app.js` | Renders interactive components (intel event strip, sticky header, testimonial carousel, tabs) across most pages |
| `data.js` | Declares the `AUREA_DATA` constant containing event uplift data and testimonials consumed by `app.js` |
| `ed-home.js` | Drives the animated market-field visualisation and scroll effects on the editorial homepage (`index.html`) |
| `lucide.js` | Third-party icon library bundle; provides SVG icons used in the site markup |

## Maintenance

The root directory is the live build: edits to HTML, CSS, images, or scripts here are what ships to production. The `next/` subdirectory holds an in-progress version of the site with additional pages and revisions not yet promoted to the live build; work intended for the current live site should land at the root, while experimental or staged changes belong in `next/`.

When updating page content, edit the relevant HTML file at the root (for example, `fees.html` for pricing copy, or the matching file under `areas/` for a service-area page). JavaScript behaviour shared across pages lives in `app.js`; page-specific data values such as event names and testimonials are in `data.js` and can be updated there without touching markup. Platform routing rules (`_redirects`, `_headers`) follow standard Netlify syntax and apply to both the root and `next/` builds independently via their own copies of those files.
