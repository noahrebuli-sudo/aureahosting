# aureahosting

This repository holds the Aurea Hosting website (aureahosting.com.au), served via Cloudflare Pages.

## Structure

- `next/` - the current build and serve root. Cloudflare Pages has served the site from this directory since the 17 Nov 2026 cutover.
- `next/assets/email/` - permanent, hotlinked external-reference assets. This folder is governed by its own README whose rules must be followed: [next/assets/email/README.md](next/assets/email/README.md).

## Maintenance notes

Two critical invariants apply to `next/assets/email/`:

1. **Paths are permanent.** Files under `next/assets/email/` must never be renamed, moved, hashed, or recompressed. They are hotlinked from email signatures and other places that cannot be updated retroactively; a rename breaks every image in messages already sent.
2. **The folder must follow the serve root.** If the Cloudflare Pages build output directory ever changes, `assets/email/` must move with it. The 17 Nov 2026 cutover left the folder behind at the repository root and every signature image broke until it was relocated.

## Known gaps

The relationship between the production root files and the `next/` tree is not yet documented and is tracked as a deferred hygiene item.
