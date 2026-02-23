# 📕 React Native — Architecture (Enforced)

## Baseline

- Follow [Architecture Standard](../../standards/01-architecture-standard.md).

This platform standard enforces **Clean Architecture** + a **feature-based folder structure**.

## Requirements

- Features MUST be isolated (no cross-feature deep imports).
- Navigation MUST be treated as presentation glue (no business logic).
- No business logic inside UI (screens/components).
- No API call inside component.
- Data access MUST go through a service/repository layer (no direct fetch/axios in screens).

## Required project structure

Projects MUST follow this structure:

```text
src/
	features/
		feature-name/
			components/
			screens/
			store/
			services/
			hooks/
			types/
	shared/
		components/
		hooks/
		utils/
		constants/
		theme/
```

Mapping to Clean Architecture:

- `screens/`, `components/`, `hooks/`: presentation
- `store/`: state orchestration (no UI logic)
- `services/`: data access + side effects (API, native bridge wrappers)
- `types/`: feature types (DTOs, domain models, UI models)

## Recommended module layout (example)

Within a feature, keep imports flowing in this direction:

`screens/components` -> `store/hooks` -> `services` (side effects)

UI MUST NOT import API clients or call native modules directly.

## Dependency injection

- App bootstrap MUST wire dependencies (API client, repositories, stores).
- Avoid importing singletons directly from arbitrary files.

## Checklist

- UI contains only rendering + event wiring.
- Services own side effects (API/native/storage).
- Features are independent and use only public/shared modules.
