# aureahosting

## Purpose

This repository holds hosting and site assets for AUREA, a short-stay property management service. It contains the HTML pages, scripts, images, fonts, and configuration files that make up the public-facing website.

## Repository layout

- `main/` - deployment asset tree (TODO: confirm - no subdirectory named `main/` is present; root-level files may serve this role)
- `next/` - deployment asset tree containing a parallel set of site pages and configuration
- `areas/` - per-area HTML pages
- `assets/` - fonts and other static assets
- `images/` - image files used across the site
- `guides/` - guide page templates

## Maintenance

- To edit site content, locate the relevant HTML file in the root or in `areas/`, `next/`, or `guides/` and update it directly.
- Changes to deployment directories should not be made without first confirming which tree is active. See Known gaps below.
- Secrets and `.env` files must never be committed to this repository.

## Known gaps

- Dual deployment states (main/ and next/) have divergent file timestamps; it is undocumented which is active or how they sync.
