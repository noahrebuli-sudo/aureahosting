# aureahosting

## Purpose

This is the development territory for the AUREA hosting site. It contains the site source, build tooling, and associated tests. All work here targets the site served at aureahosting.com.au.

## Structure

| Path | Description |
|------|-------------|
| `next/` | Site root that scripts build against. Both `scripts/check.py` and `scripts/serve.py` resolve ROOT to `../next`. |
| Root-level site files | Additional site files are present alongside `next/`. Their relationship to `next/` is an open question - which tree is canonical has not been declared. |
| `scripts/` | Python-stdlib-only tooling (no third-party dependencies). |

## Scripts

- **check.py** - Build check for `next/`, exit 0 when no failures, warnings never fail. Usage: `python3 scripts/check.py [path ...]`
- **serve.py** - Local dev server for `next/` on port 8080 by default, maps extensionless URLs to .html files. Usage: `python3 scripts/serve.py [port]`

## Maintenance scope

This territory is currently graded `draft_only`. Only hygiene-only changes are permitted: docs, tests, comments, dead code, and error handling. No new features may be introduced under this grading.
