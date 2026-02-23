# 📘 React Native — Native Bridge (Recommended)

## When to bridge

- Use native modules only when needed (missing capability/performance constraints).

## Requirements

- UI MUST NOT call `NativeModules` (or TurboModules) directly.
- Create a wrapper service under `src/features/<feature>/services/` or `src/shared/utils/`.
- Define a clear JS API surface.
- Add platform parity notes (iOS/Android differences).
- Handle errors explicitly (reject with typed error codes).
