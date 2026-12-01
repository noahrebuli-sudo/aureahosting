# Aurea Hosting

## Overview

This repository contains the marketing and brochure website for Aurea Hosting, a short-stay property management service based in Adelaide, South Australia. The site is publicly accessible at [aureahosting.com.au](https://aureahosting.com.au) and serves as the primary channel for owner enquiries and service information.

## Tech Stack

| Layer | Technology |
|-------|------------|
| Pages | Static vanilla HTML5 (no framework, no static site generator) |
| Styles | Single CSS file (`styles.css`) with CSS custom properties |
| Interactivity | Vanilla ES6+ JavaScript (`app.js`, `cms.js`) |
| Icons | Lucide via CDN |
| Map | MapLibre GL via CDN |
| Fonts | Fontshare CDN - Satoshi (body) and Switzer (headings) |
| Form backend | Formspree |
| Hosting | Cloudflare |

## Repository Structure

```
/
├── index.html                        Homepage
├── contact.html                      Application form
├── faq.html                          Accordion FAQ
├── services.html                     Service disciplines
├── technology.html                   Technology and channel listing
├── why-us.html                       Competitor comparison
├── areas.html                        Map and coverage areas
├── privacy.html                      Privacy policy
├── admin.html                        CMS admin interface (noindex)
├── Aurea-Owner-Agreement.html        Legal contract (noindex)
├── Aurea-Owner-Appointment-Form.html Printable appointment form (noindex)
├── styles.css                        Full design system
├── app.js                            Interactions, calculator, animations
├── cms.js                            Content defaults and CMS render logic
├── robots.txt
├── sitemap.xml
└── images/
```

## Development and Deployment

There is no build pipeline and no `package.json`. Pages are plain HTML files and are edited directly. There is no CI/CD configuration. Deployment is manual via the hosting provider.

## Documentation

Additional documentation files are present in the repository root. These will be indexed and described in a future update.
