# Fork notes

This is Yarden's fork of `mattpocock/skills`. It follows upstream and carries branches for pull requests to
it. Upstream files are never edited on `main`, so merging upstream never conflicts.

| Path | Why |
|---|---|
| `FORK-NOTES.md` | This file, the only path on `main` that upstream doesn't have. |

The software factory's wrappers used to live here, in a `factory/` plugin; they moved to the factory itself in
December 2026. The factory loads upstream skills from a pinned upstream commit, exported from a clone of this
fork, so this repo needs no tags or pushes for the factory to update.
