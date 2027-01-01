# aureahosting

This is the Aurea Hosting website repository.

## Repository layout

`next/` is the active site root, deployed via Cloudflare Pages. The site has been
served directly from `next/` since the 17 Nov 2026 cutover (see
[next/assets/email/README.md](next/assets/email/README.md) for details).

Content at the repo root outside `next/` is pre-cutover legacy material pending a
full audit.

## Permanent external assets

`next/assets/email/` contains hotlinked, permanently-pathed email assets. These
files must never be renamed, moved, or routed through a bundler. See
[next/assets/email/README.md](next/assets/email/README.md) for the full rules.

## Known documentation gaps

- Dual root/next/ directory structure needs a full active-vs-legacy inventory.
- Root-level email asset documentation equivalent to next/assets/email/README.md does not exist; see the linked file instead.
