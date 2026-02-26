# 📕 Release & Store Standard (Enforced)

## Goals

- Repeatable releases
- Clear audit trail of what shipped
- Minimizing user risk

## Versioning

- Apps MUST use semantic versioning: `MAJOR.MINOR.PATCH`.
- Build numbers MUST be monotonically increasing per store requirements.

## Release readiness checklist

- CI is green on the release commit.
- Changelog/release notes are prepared.
- Crash-free / key metrics are reviewed (where available).
- Feature flags are in correct state.

## Store submission

- Store metadata MUST match the shipped functionality.
- Screenshots and descriptions MUST be updated when UI changes significantly.
- Any required compliance steps (privacy, permissions) MUST be completed.

## Hotfix policy

- Hotfixes MUST be minimal and targeted.
- Hotfixes MUST include a regression test where feasible.

## Rollback

- For high-risk releases, define a rollback path (flag rollback, server rollback, or prior build).
