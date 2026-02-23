# 📕 State Management Standard (Enforced)

## Goals

- Predictable data flow
- Clear ownership of state
- Testable business logic
- Avoiding duplicated/conflicting sources of truth

## Non-negotiables

1. **Single source of truth per state**
   - For any domain concept (e.g., user session, cart), there MUST be one canonical owner.

2. **Unidirectional flow**
   - UI events -> intent/action -> state update -> UI render.

3. **Side effects are explicit**
   - Network calls, persistence, analytics MUST live in effects/use-cases/repositories, not UI widgets/screens.

4. **State is serializable when feasible**
   - Prefer plain data structures for app state.
   - Avoid storing raw SDK objects in state.

## Default choices (can be changed via ADR)

- **React Native**: Zustand for app state; local component state for purely visual UI.
- **Flutter**: Riverpod for app state; local widget state for purely visual UI.

If a project chooses a different approach, it MUST be recorded via ADR with migration plan.

## Where state lives

- **UI/local**: ephemeral, view-only (e.g., text input focus, animation progress).
- **Feature state**: screen/flow scoped (e.g., form fields, wizard steps).
- **App state**: cross-feature (e.g., auth/session, remote config, user profile summary).

## Checklist

- No duplicate sources of truth.
- “Loading / error / empty / success” states are modeled explicitly.
- State transitions are deterministic.
- Domain logic can be tested without UI.
