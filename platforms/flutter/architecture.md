# 📕 Flutter — Architecture (Enforced)

- Follow [Architecture Standard](../../standards/01-architecture-standard.md).

## Requirements

- Widgets MUST stay focused on rendering.
- Business logic MUST live outside widgets (controllers/notifiers/use-cases).
- Data layer MUST map DTOs to domain models.

## Suggested structure (example)

- `lib/features/<feature>/presentation/`
- `lib/features/<feature>/domain/`
- `lib/features/<feature>/data/`
