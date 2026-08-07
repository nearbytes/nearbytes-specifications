# Internal dependency pinning (normative)

**Status:** normative for every `nearbytes/nearbytes-*` package.
**Version:** 1.0
**Applies to:** all internal (`nearbytes-*`) dependencies. Third-party npm ranges are out of scope.

---

## 1. Purpose

Two separate outages traced to the same cause: a package reachable through the
dependency graph by **both** a pinned `#commit=` descriptor and a bare
`github:nearbytes/<repo>` descriptor. Yarn treats those as different
descriptors, resolves each independently, and installs a copy per resolution.

The consequences are not "an extra directory". Duplicate copies mean duplicate
module state and diverging APIs:

- Two copies of `nearbytes-sync` meant a trace sink installed on one copy while
  the wire path ran on the other, so the debug modal was silently empty
  (`sync-tracing-v1.md` §1 exists because of this).
- A stale floating `nearbytes-crypto` lacking `signDigest`, resolved alongside a
  pinned copy that had it, made `nearbytes-log` throw on every signed event, so
  `profilePublish` failed outright.

Both were invisible to typechecking and to end-to-end runs.

---

## 2. Rules

| Rule | Requirement |
|------|-------------|
| DEP-01 | A library package MUST pin every internal dependency as `https://github.com/nearbytes/<repo>.git#commit=<40-hex>`. Bare `github:nearbytes/<repo>` is prohibited in library packages. |
| DEP-02 | The application shell (`nearbytes-app`) MAY leave internal dependencies unpinned, because it re-resolves them on every `yarn dev` via `scripts/refresh.mjs`. It is the only package permitted to do so. |
| DEP-03 | Within one dependency closure, a package MUST NOT be reachable by both a pinned and an unpinned descriptor. Mixing the two is what produces duplicate copies. |
| DEP-04 | Pins MUST be advanced with `scripts/update.mjs` in topological order (`crypto → log → sync → skeleton → files`, then `chat`, `engine`, `cli`), so each pinned SHA references a commit that already pins fresh transitives. |
| DEP-05 | A pin MUST NOT be removed to resolve a duplicate-copy problem. Removing it makes the descriptors agree by omission, hides the drift from `update.mjs`, and re-creates the hazard the moment any consumer pins again. Align the pins instead. |
| DEP-06 | After changing pins, an implementation MUST verify a single copy of each internal package resolves: `find node_modules -maxdepth 4 -type d -name '<repo>' | wc -l` MUST print `1`. Typechecking does not detect duplicates. |
| DEP-07 | `yarn install` MUST NOT be relied on to refresh a floating descriptor. Yarn keeps an existing lockfile resolution indefinitely; only `yarn up` / `yarn refresh` re-resolve. A descriptor locked years ago stays locked while looking current in `package.json`. |

---

## 3. Why `update.mjs` cannot see unpinned deps

`scripts/update.mjs` bumps descriptors that already carry a SHA, preserving each
dependency's existing form. A bare `github:nearbytes/<repo>` therefore has
nothing to bump: the script reports nothing, the dependency is never advanced,
and the lockfile keeps whatever it resolved to on first install.

This is the mechanism by which an internal dependency silently ages. Pinning is
what places a dependency **under** the managed release flow; leaving it bare
places it outside, where nothing maintains it.

---

## 4. Checklist for a release touching several repos

1. Pin/bump with `update.mjs` in the topological order of DEP-04.
2. In each repo, `yarn install` and confirm DEP-06 (one copy per package).
3. Typecheck and `yarn test` (see `testing-v1.md`) **against the pinned
   artifacts**, not against local symlinks — a symlinked tree proves nothing
   about what a consumer will resolve.
4. Push in the same topological order, so each pushed pin references a commit
   that already exists upstream.
5. Re-resolve the app (`yarn refresh`) and confirm DEP-06 there too.
