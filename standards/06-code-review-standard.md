# 📕 Code Review Standard (Enforced)

## Goals

- Maintain quality and consistency
- Share context and improve maintainability
- Catch bugs and edge cases early

## Required review process

- Every PR MUST have at least 1 approval (2 for high-risk changes: auth, payments, releases).
- The author MUST provide:
  - Summary (what/why)
  - Testing steps
  - Screenshots/screen recordings for UI changes
  - Rollback plan for risky changes

## Reviewer checklist

- Correctness: edge cases, nullability, error states
- Architecture: boundaries respected, no leakage of DTOs into UI
- State management: single source of truth, no hidden side effects
- Performance: no obvious re-render loops/heavy work on main thread
- Security: no secrets/PII in logs, safe storage used
- Tests: meaningful coverage for domain logic

## PR size

- PRs SHOULD be small (reviewable in < 30 minutes).
- Large refactors MUST be split or justified.

## Outcomes

- Comments should be specific and actionable.
- “Nit” comments SHOULD not block unless they impact consistency or safety.
