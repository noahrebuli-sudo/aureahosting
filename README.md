# aureahosting

## Overview

This is the development repository for the Aurea Hosting website, a property hosting and
management service based in Adelaide, South Australia. The site is built as a collection of
static HTML pages with supporting JavaScript and CSS. Page titles and meta descriptions in
the HTML files describe Airbnb and short-term rental management for property owners in
the Adelaide region.

## Repository layout

- `index.html` - site homepage
- `about.html` - about page
- `contact.html` - contact page
- `faq.html` - frequently asked questions page
- `fees.html` - fees information page
- `areas.html` - areas overview page
- `card.html` - card page
- `404.html` - custom not-found page
- `app.js` - main site JavaScript
- `data.js` - site data module
- `lucide.js` - bundled icon library
- `ed-home.js` - supporting JavaScript file
- `areas/` - per-area HTML pages (Brighton, CBD, Glenelg, Norwood, Prospect, Stirling)
- `assets/` - web fonts (woff2 and otf formats)
- `images/` - image assets used by the site
- `guides/` - guide page templates
- `next/` - see directory contents
- `scripts/` - see directory contents
- `_redirects` - Netlify redirect rules
- `_headers` - Netlify response header rules
- `BRAND.md` - brand system reference extracted from the site CSS
- `llms.txt` - see file contents
- `.gitignore` - git ignore rules

## Getting started

A local development server is included. Run the following command from the repository root:

```
python3 scripts/serve.py
```

This starts a local HTTP server. Python 3 from the standard library is the only requirement.

## Contributing

Keep changes small and focused on a single concern per commit. Do not commit secrets,
`.env` files, or any credentials to the repository. Match the formatting and naming
conventions of existing files when adding new pages or assets. Test any HTML changes
locally before pushing.
