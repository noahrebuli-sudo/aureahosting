# aureahosting

## Overview

This repository contains the public-facing website and owner-facing documents for AUREA, a short-term rental hosting service operating in Adelaide, South Australia. It is the main front-end codebase for the aureahosting territory.

## Project Structure

- `index.html` - Home page
- `about.html` - About page
- `areas.html` - Service areas overview page
- `contact.html` - Contact page
- `faq.html` - Frequently asked questions page
- `fees.html` - Fees and pricing page
- `card.html` - Digital business card page
- `404.html` - Custom 404 error page
- `app.js` - Shared front-end JavaScript
- `data.js` - Site data used by JavaScript
- `ed-home.js` - Additional JavaScript for the home page
- `lucide.js` - Bundled Lucide icon library
- `areas/` - Individual area landing pages (e.g. CBD, Glenelg, Brighton)
- `assets/` - Static assets including web fonts
- `images/` - Site images and editorial photography
- `guides/` - HTML templates for owner guides
- `next/` - Staged revisions of pages under active development
- `Aurea-Owner-Agreement.html` - Owner agreement document template
- `Aurea-Owner-Appointment-Form.html` - Owner appointment form template
- `_redirects` - Netlify redirect rules
- `_headers` - Netlify response header rules
- `llms.txt` - Structured site context for LLM crawlers
- `BRAND.md` - Brand guidelines and design notes
- `AUDIT.md`, `AUDIT-2026-04-22.md`, `CMS-AUDIT.md`, `SECURITY-AUDIT.md` - Internal audit records

## Setup

No build tooling is defined in this repository.

The site is a collection of static HTML, CSS, and JavaScript files and can be previewed by opening any `.html` file directly in a browser or by serving the directory with any static file server.

## Build / Run

No build step is required. Deploy by pushing to the connected hosting provider (configured via `_redirects` and `_headers` for Netlify).

## Status

This project is under active development.
