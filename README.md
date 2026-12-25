# Aurea Hosting

A static marketing site for Aurea Hosting, an Adelaide short-stay property management company. The live site is at [aureahosting.com.au](https://aureahosting.com.au).

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Pages | Vanilla HTML5 (no framework, no SSG) |
| Styles | Single CSS file (`styles.css`) with CSS custom properties |
| Interactivity | Vanilla ES6+ JavaScript (`app.js` for interactions, `cms.js` for CMS content defaults and rendering) |
| Icons | Lucide via unpkg CDN |
| Fonts | Fontshare CDN - Satoshi (body) + Switzer (headings) |
| Map | MapLibre GL 4.1.2 + OpenFreeMap tiles |
| Form backend | Formspree |
| Hosting | Cloudflare |

There is no build pipeline, no `package.json`, and no deployment config in the repository.

---

## Structure

**Public pages**

- `index.html` - Homepage
- `contact.html` - Application form
- `faq.html` - Accordion FAQ
- `services.html` - Service disciplines
- `technology.html` - Technology pitch
- `why-us.html` - Competitor comparison
- `areas.html` - MapLibre map and yield table
- `privacy.html` - Privacy policy

**Other HTML**

- `admin.html` - CMS admin UI (unauthenticated, noindex)
- `Aurea-Owner-Agreement.html` - Legal contract (noindex)
- `Aurea-Owner-Appointment-Form.html` - Printable form (noindex)

**Assets and config**

- `styles.css` - Full design system
- `app.js` - Interactions, calculator, animations
- `cms.js` - Content defaults and CMS render logic
- `robots.txt`
- `sitemap.xml`
- `images/`

---

## Documentation

- [AUDIT.md](AUDIT.md) - Full site audit: design, accessibility, SEO, security, prioritised actions
- [BRAND.md](BRAND.md) - Brand system reference: colours, typography, spacing, tone of voice
- [CMS-AUDIT.md](CMS-AUDIT.md) - Audit of cms.js keys vs HTML fallback text

---

## Working on the site

There is no build step. Files are edited directly.

Content copy is centralised via `data-content` attributes on HTML elements, rendered at runtime by `cms.js`. To change copy, update the corresponding key in the `cms.js` defaults object. Gaps between CMS keys and HTML fallback text are documented in [CMS-AUDIT.md](CMS-AUDIT.md).
