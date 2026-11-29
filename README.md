# aureahosting

Website repository for aureahosting.com.au, served via Cloudflare Pages.

## Repository layout

Since the 17 Nov 2026 cutover, Cloudflare Pages serves the site from the `next/`
directory. Files at the repository root predate the cutover and are not the
served copy.

## Permanent assets

See `next/assets/email/README.md` for full details. The core rule is: files
under `next/assets/email/` are hotlinked from sent email and must never be
renamed, moved, deleted, or routed through a bundler. If the build output
directory ever changes again, that folder must move with it.

## Known issues / maintenance

- Potential drift between root files (modified 2026-11-16) and `next/` files
  (modified 2026-11-17 to 2026-11-18) needs clarification.
- The sync status of the approximately 40 files in `next/` against production
  has not been audited.
