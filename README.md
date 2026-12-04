# aureahosting

Development repository for AUREA Hosting (aureahosting.com.au).

## Repository layout

```
next/          live site files (Cloudflare Pages build output directory)
  assets/
    email/     permanently hotlinked external-reference assets
*.html         legacy root-level files (pre-cutover copies, not live)
*.css          legacy root-level files (pre-cutover copies, not live)
*.js           legacy root-level files (pre-cutover copies, not live)
assets/        legacy root-level assets (pre-cutover copies, not live)
```

## Live site: `next/`

Cloudflare Pages serves the live site from `next/` as the build output directory,
following the 17 Nov 2026 cutover.

**All edits intended for the live site must be made under `next/`, not at the repo
root.** The root-level HTML, CSS, JS, and asset files predate the cutover and are
legacy pre-cutover copies. They are retained to avoid breaking any tooling that
references them, but they are not served to visitors.

## Email assets: `next/assets/email/`

`next/assets/email/` contains files that are permanently hotlinked from external
sources such as email signatures. The rules governing that directory - including the
prohibition on renaming, moving, or deleting any file - are documented in
[next/assets/email/README.md](next/assets/email/README.md).

If the Cloudflare Pages build output directory ever changes again, the
`next/assets/email/` folder must move with it. The 17 Nov 2026 cutover left it
behind at the repo root and every signature image broke until it was moved.

## Known issues / deferred cleanup

The following issues were identified during a repository triage but are deferred
pending a decision on the canonical site tree:

1. **Root/next duplication.** Root-level HTML, CSS, JS, and asset files duplicate
   content that also exists under `next/`. Resolving this requires deciding which
   tree is canonical and removing the other. It is deferred because deleting the
   root files could break the live Cloudflare Pages serve path if the build output
   directory setting is changed.

2. **Root-vs-next file drift.** Because the two trees coexist, they can diverge over
   time as edits land in one but not the other. This risk is a consequence of the
   duplication above and is deferred alongside it.

3. **Audit files lacking a maintenance schedule or last-verified dates.**
   `AUDIT.md`, `AUDIT-2026-04-22.md`, `CMS-AUDIT.md`, and `SECURITY-AUDIT.md` do
   not record when they were last verified or when the next review is due. A
   maintenance schedule should be added to each file.
