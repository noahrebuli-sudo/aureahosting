# aureahosting
dev for AUREA

## Repository layout

`next/` is the canonical site root deployed by Cloudflare Pages since the
17 Nov 2026 cutover (source: [next/assets/email/README.md](next/assets/email/README.md)).

The root-level directories `areas/`, `assets/`, and `images/` predate the
cutover. They are NOT deployed and are pending reconciliation and removal in a
future change - do not delete them in this change.

### next/assets/email/

`next/assets/email/` contains permanent hotlinked assets (email signature
images and similar) governed by its own README:
[next/assets/email/README.md](next/assets/email/README.md).

**Files in that directory must never be renamed, moved, or run through a
bundler or image pipeline.** Hotlinks in already-sent emails cannot be updated
retroactively; renaming or moving any file will permanently break those images.

## Documentation

- [AUDIT.md](AUDIT.md) - site audit notes
- [CMS-AUDIT.md](CMS-AUDIT.md) - CMS audit notes
- [SECURITY-AUDIT.md](SECURITY-AUDIT.md) - security audit notes
- [BRAND.md](BRAND.md) - brand guidelines and assets

## Known issues

The following triage findings are deferred to future changes:

1. **Duplicated root-level directories pending reconciliation.** The
   root-level `areas/`, `assets/`, and `images/` directories mirror content
   under `next/` and predate the 17 Nov 2026 cutover. A reconciliation pass
   is required to confirm which files are safe to remove before deletion can
   proceed.

2. **next/legacy/ contains app.js and styles.css copies with no documented
   role.** `next/legacy/app.js` and `next/legacy/styles.css` appear to be
   leftover copies with no clear purpose in the current build. They are
   flagged for review and possible removal.
