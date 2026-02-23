# 📕 Coding Principles (Enforced)

## Scope

Applies to all production code in mobile apps and shared libraries.

## Core rules

1. **Readability first**
   - Code MUST optimize for the next reader.
   - Prefer simple, explicit control flow.

2. **Explicit error handling**
   - All fallible operations (network, storage, parsing) MUST return typed/structured failures.
   - Do not swallow errors silently.

3. **No “magic” globals**
   - Global mutable state MUST be avoided.
   - Dependency injection / explicit wiring is required at app boundaries.

4. **Testable units**
   - Domain logic MUST be unit-testable.
   - UI logic SHOULD be separated from rendering (presenter/view-model pattern).

5. **Security + privacy baseline**
   - Secrets MUST NOT be committed.
   - Personal data MUST NOT be logged.

## Naming

- Names MUST communicate intent (avoid abbreviations unless ubiquitous).
- Boolean names SHOULD read like predicates (e.g., `isEnabled`, `hasToken`).

## Formatting and linting

- Each platform MUST adopt an auto-formatter and linter and run them in CI.
- Formatting MUST be automated (avoid manual style debates in PRs).

## Pull request hygiene

- PRs MUST be scoped; avoid “refactor + feature + formatting” mixes.
- PR descriptions MUST include: what, why, how to test, risks.
