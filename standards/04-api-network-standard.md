# 📕 API & Network Standard (Enforced)

## Goals

- Consistent networking behavior
- Predictable error handling
- Observability (logs/metrics) without leaking secrets

## Client configuration

- Timeouts MUST be set explicitly (connect + read).
- Base URL MUST be environment-driven (see Environment & Build Standard).
- Retries MUST be conservative and only for safe/idempotent operations.

## Request/response handling

- All responses MUST map into domain models (DTOs are not domain models).
- Parsing MUST fail loudly into typed errors.
- Network layer MUST normalize errors into a shared error model:
  - Offline/timeout
  - Unauthorized/forbidden
  - Validation/business error (from backend)
  - Unknown/unexpected

## Authentication

- Tokens MUST be stored securely using platform-appropriate secure storage.
- Token refresh MUST be centralized (no per-feature refresh logic).
- Logout MUST clear persisted auth state.

## Caching and persistence

- Cache behavior MUST be explicit per endpoint/feature.
- Stale data MUST be labeled in UI where relevant.

## Observability

- Logging MUST redact secrets and PII.
- For critical flows, add structured events (success/failure with reason codes).

## Checklist

- Base URL is not hard-coded.
- Errors are mapped to a shared type.
- DTO-domain mapping exists.
- Auth refresh is centralized.
