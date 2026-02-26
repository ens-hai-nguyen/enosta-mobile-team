# 📕 React Native — Coding Standard (Enforced)

This document applies to all production React Native code.

## TypeScript

- TypeScript MUST be used for production code.
- Props MUST be typed (no implicit `any`).
- Avoid `any`; use `unknown` + narrowing when needed.

## Components

- Use **functional components only**.
- Components SHOULD be small and focused.

## Render rules (non-negotiable)

- No inline styles.
- No inline functions inside render.
- Use the **early return** pattern for loading/error/empty states.
- No magic numbers: use named constants from `shared/constants` (or feature constants).

✅ **Do** (typed props, early return, no inline style/function):

```tsx
type Props = {
  title: string;
  onPress: () => void;
  isLoading: boolean;
};

const BUTTON_HEIGHT = 44;

export const PrimaryButton = ({ title, onPress, isLoading }: Props) => {
  const handlePress = onPress;

  if (isLoading) {
    return null;
  }

  return (
    <Button
      title={title}
      onPress={handlePress}
      testID="primary-button"
      // style comes from a StyleSheet or themed component
      // height uses a named constant, not a random literal
    />
  );
};
```

❌ **Don’t** (inline style/function, magic number, untyped props):

```tsx
export const BadButton = (props: any) => (
  <Pressable style={{ height: 44 }} onPress={() => props.onPress()} />
);
```

## Naming

- Use descriptive names; avoid abbreviations unless ubiquitous.
- Booleans SHOULD read like predicates (e.g., `isLoading`, `hasPermission`).

## Error handling

- Do not show raw backend messages directly to users.
- Map errors to user-safe messages in presentation layer.

## Performance basics

- Avoid heavy logic in render.
- Memoize derived values and callbacks when they prevent re-renders (see [Performance](performance.md)).

## Implementation notes

- For styles, use `StyleSheet.create(...)` (or the project’s theme primitives) instead of inline objects.
- For event handlers passed to children, define them outside JSX and use `useCallback` when it prevents re-renders.
