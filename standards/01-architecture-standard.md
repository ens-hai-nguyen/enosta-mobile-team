# 📕 Architecture Standard (Enforced)

## Scope

Applies to all mobile apps and supporting libraries (React Native, Flutter, native iOS/Android).

## Terms

- **MUST**: required.
- **SHOULD**: strongly preferred.
- **MAY**: optional.
- **ADR**: Architecture Decision Record.

## Principles

1. **Layering + dependency direction**
   - Code MUST be organized so dependencies point inward (toward domain/core).
   - UI MUST NOT directly depend on network/DB implementations.

2. **Boundaries are explicit**
   - Public APIs of modules/packages MUST be explicit (barrel exports / public folders).
   - Cross-module imports MUST go through public APIs (no deep imports).

3. **Side effects are isolated**
   - Network, storage, analytics, notifications MUST live behind interfaces/adapters.
   - Business rules MUST be testable without device/emulator.

4. **Consistency beats cleverness**
   - Prefer standard patterns across features (same folder layout, naming, flow).

## Required project structure (conceptual)

Each feature SHOULD follow this conceptual split:

- **Presentation**: screens/widgets/components, view models, navigation glue.
- **Domain**: entities, use-cases/interactors, validation, business rules.
- **Data**: repositories, API clients, DTO mapping, persistence.

The exact folders differ per platform, but the dependency direction MUST hold.

## Decisions and exceptions

- Any architecture exception (e.g., bypassing repository layer) MUST be documented with an ADR.
- ADRs MUST include: context, decision, alternatives, consequences, rollout plan.

Template: [ADR template](../knowledge-base/adr-template.md)

## Architecture checklist

- Feature boundaries are clear.
- UI depends on domain abstractions (not on concrete data sources).
- DTO ↔ domain mapping is explicit.
- Cross-cutting concerns (analytics/logging) are centralized.
- No circular dependencies between modules.
