# aureahosting

This repository hosts the AUREA Hosting website (aureahosting.com.au).

## Repository structure

- **`next/`** - live site root. Cloudflare Pages serves `next/` verbatim as the deployed site, and has done so since the 17 Nov 2026 cutover.
- **Root-level files outside `next/`** - predate the 17 Nov 2026 cutover and are not part of the deployed site.
- **`next/assets/email/`** - contains permanent hotlinked assets (email signature images and similar) with its own rules. Consult [`next/assets/email/README.md`](next/assets/email/README.md) before touching anything under that path.
- **`next/legacy/`** - preserves pre-cutover code and is retained for reference.
