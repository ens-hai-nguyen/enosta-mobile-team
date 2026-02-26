# 📕 Git & Branching Standard (Enforced)

## Branch model

We use a trunk-based model.

- `main` is always releasable.
- Work happens in short-lived branches:
  - `feat/<ticket>-<short>`
  - `fix/<ticket>-<short>`
  - `chore/<short>`
- Branches SHOULD live less than a few days.

If a release branch is needed for stabilization:

- `release/<version>` is created from `main`.
- Only release-critical fixes are cherry-picked into the release branch.

## Commits

- Commits MUST be small and coherent.
- Commit messages SHOULD follow Conventional Commits:
  - `feat: ...`, `fix: ...`, `chore: ...`, `refactor: ...`, `test: ...`, `docs: ...`

## Merging

- All changes to `main` MUST go through a PR.
- `main` MUST be protected (no direct pushes).
- PRs MUST pass CI (lint/test/build) before merge.

## Tags and versioning

- Tags MUST be created from the exact commit shipped.
- Tags MUST be immutable (never move an existing tag to a new commit).

### Required tag formats

We support two tag styles:

1. **Production releases**
   - MUST be tagged as: `mobile-vX.Y.Z` (or per-app equivalent).
   - Examples:
     - `mobile-v1.1.2`
     - `appname-v1.1.2`

2. **Pre-release / UAT builds (recommended when we ship multiple flavors)**
   - SHOULD use one of these tag formats:
     - **Flat (preferred for simplicity):** `<env>-<platform>-<version>-<build>`

   - Where:
     - `<env>`: `uat`, `staging`, `rc`, etc.
     - `<platform>`: `all` | `ios` | `android`
     - `<version>`: SemVer `X.Y.Z`
     - `<build>`: monotonically increasing build number for that platform

   - Examples:
     - `uat-all-1.1.2-5`
     - `uat-ios-1.1.2-5`
