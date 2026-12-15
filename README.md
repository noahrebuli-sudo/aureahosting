# Aurea Hosting

Marketing and production website for Aurea Hosting, a short-term rental management business in Adelaide.

## Tech stack

| Layer | Technology |
|-------|-----------|
| Pages | Vanilla HTML5 (no framework, no SSG) |
| Styles | Single CSS file (`styles.css`) with CSS custom properties |
| Interactivity | Vanilla ES6+ JavaScript (`app.js`, `cms.js`) |
| Icons | Lucide via unpkg CDN |
| Fonts | Fontshare CDN - Satoshi (body) + Switzer (headings) |
| Map | MapLibre GL 4.1.2 + OpenFreeMap tiles |
| Form backend | Formspree |
| Analytics | Cloudflare Web Analytics |
| Hosting | Cloudflare |

There is no npm build pipeline and no package.json. All third-party libraries are loaded from CDNs.

## Site structure

```
/
├── index.html                        Homepage
├── contact.html                      Application form
├── faq.html                          Accordion FAQ
├── services.html                     Five service disciplines
├── technology.html                   Guesty and channel distribution pitch
├── why-us.html                       Competitor comparison table
├── areas.html                        MapLibre map and yield table
├── privacy.html                      Privacy policy
├── admin.html                        CMS admin UI (noindex)
├── Aurea-Owner-Agreement.html        Legal contract (noindex via robots.txt)
├── Aurea-Owner-Appointment-Form.html Printable form (noindex via robots.txt)
├── styles.css                        Full design system
├── app.js                            Interactions, calculator, animations
├── cms.js                            Content defaults and CMS render logic
├── robots.txt
├── sitemap.xml
└── images/
```

## Content management

Site copy is centralised in `cms.js` via `data-content` attribute bindings on HTML elements. Content edits are made through `admin.html`, which provides a form-based interface over the CMS data. Changes made in `admin.html` are held in memory only and are lost on page refresh. To persist any edit, the updated `cms.js` must be downloaded from the admin panel and replaced in the repository.

## Assets

Images are stored in the `images/` directory. Third-party libraries (Lucide, MapLibre GL, Fontshare) are loaded from CDNs and are not vendored locally. There is no `package.json`, no npm dependency tree, and no build or minification pipeline for the site.

## Deployment and maintenance

No deployment configuration file exists in the repository. There is no `netlify.toml`, `vercel.json`, `wrangler.toml`, or `.github/workflows/` directory. Deployment is manual via the hosting provider dashboard. No CI/CD pipeline is configured.

`sitemap.xml` lastmod dates and `robots.txt` disallow rules must be updated by hand whenever pages are added, removed, or significantly changed.
