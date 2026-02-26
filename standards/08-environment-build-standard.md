# 📕 Environment & Build Standard (Enforced)

## Goals

- Reproducible builds
- Safe secret handling
- Clear separation of environments

## Environments

At minimum:

- `dev`
- `staging`
- `uat`
- `prod`

Each environment MUST define:

- API base URL
- Feature flags / remote config endpoints (if any)
- Analytics/crash endpoints (if any)

## Secrets

- Secrets MUST be injected via CI secret store or local secure mechanisms.
- Secrets MUST NOT be stored in git, not even in "example" files.

## Build reproducibility

- Lockfiles MUST be committed (package manager dependent).
- Toolchain versions SHOULD be pinned (Node, Java, Xcode, Flutter).

## CI expectations

CI MUST run on every PR:

- Format + lint
- Unit tests
- Build (at least one target / flavor)

## Checklist

- Base URLs come from environment config.
- No secrets in repo.
- CI validates formatting and build.
