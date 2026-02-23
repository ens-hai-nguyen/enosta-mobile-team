# 📕 React Native — State Management (Enforced)

- Follow [State Management Standard](../../standards/03-state-management-standard.md).

## Defaults

- **Zustand** is the default for global app state.
- Local component state is allowed for purely visual state.

## Rules (non-negotiable)

- Async logic MUST live inside the store only.
- API calls MUST be implemented in the service layer.
- Components MUST NOT call APIs directly.
- Stores MUST NOT contain UI logic (no navigation, no toasts, no translations).

## Data fetching

- Data fetching MUST be centralized (service + store). Avoid calling network in components.

✅ **Do** (component -> store action -> service):

```ts
// services/userService.ts
export type User = { id: string; name: string };

export const fetchMe = async (): Promise<User> => {
  // Call API client here (not in components)
  // return api.get<UserDto>(...).then(mapToDomain)
  throw new Error("Not implemented");
};

// store/useUserStore.ts
import { create } from "zustand";
import { fetchMe, type User } from "../services/userService";

type UserState = {
  me: User | null;
  isLoading: boolean;
  loadMe: () => Promise<void>;
};

export const useUserStore = create<UserState>((set) => ({
  me: null,
  isLoading: false,
  loadMe: async () => {
    set({ isLoading: true });
    try {
      const me = await fetchMe();
      set({ me, isLoading: false });
    } catch (error) {
      set({ isLoading: false });
      throw error;
    }
  },
}));
```

❌ **Don’t** (API call inside a component):

```ts
// screen.tsx
// fetch(...) inside component render/effect
```

## Data fetching

- Data fetching MUST be centralized (repository + effects). Avoid calling network in components.
