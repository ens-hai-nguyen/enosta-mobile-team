# 📘 React Native — Performance (Recommended)

## Profiling

- Measure before optimizing.
- Use Flipper/React DevTools and native profiling tools where applicable.

## Common pitfalls

- Avoid creating new objects/functions in hot render paths.
- Use `React.memo` for stable pure components when it reduces re-render.
- Use `useCallback` for handlers passed to memoized children.
- Use `useMemo` for expensive derived values (avoid overuse).
- Prefer virtualization for long lists.
- Use `FlatList` correctly: stable `keyExtractor`, `renderItem`, and avoid inline `renderItem`.
- Avoid heavy JSON parsing on the UI thread for large payloads.
