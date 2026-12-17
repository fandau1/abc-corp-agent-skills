# Hooks and State Patterns

## Rules of hooks

- Call hooks only at the top level of a component or custom hook.
- Never call hooks inside conditions, loops, or nested functions.
- Custom hooks start with `use`.

## Effect hygiene

An effect synchronizes with something **outside React** (subscriptions, timers, DOM APIs). It is
not for deriving state and **not for fetching server data** — use TanStack Query.

```tsx
// Avoid: mirroring props into state
useEffect(() => setFullName(first + ' ' + last), [first, last]);

// Better: derive during render
const fullName = `${first} ${last}`;
```

```tsx
// Effect with cleanup (subscription)
useEffect(() => {
  const id = setInterval(tick, 1000);
  return () => clearInterval(id);
}, [tick]);
```

Checklist for every effect:
- Does this need to be an effect, or is it derived state / an event handler / a TanStack Query?
- Is the dependency array complete and minimal?
- Is there cleanup?
- Is stale async work cancelled?

## Custom hooks

```tsx
export function useDebounced<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```

## State decision tree

1. **Server data** → TanStack Query (`useQuery` / `useMutation`).
2. **URL state** (filters, tab, pagination, search) → TanStack Router search params.
3. **Form state** → form library (e.g. React Hook Form) with a schema.
4. **Derived value** → compute during render; do not store it.
5. **Local state** → `useState` (simple) or `useReducer` (complex transitions).
6. **Shared across a subtree, rarely changes** → React Context.
7. **App-wide client state** → minimal global store — never server data.

## Reducer for complex transitions

```tsx
type State = { status: 'idle' | 'loading' | 'error' | 'done'; error?: string };
type Action = { type: 'load' } | { type: 'success' } | { type: 'fail'; error: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'load': return { status: 'loading' };
    case 'success': return { status: 'done' };
    case 'fail': return { status: 'error', error: action.error };
  }
}
```

## Context hygiene

- Split contexts by concern (auth, theme, feature flags) to limit re-renders.
- Memoize the provider value with `useMemo`; memoize shared callbacks with `useCallback`.
- Never use context as a general store for server data.

## Immutability

- Never mutate state or nested objects/arrays in place.
- Use spreads, `map`, `filter`, or your store library's immutable helpers.
