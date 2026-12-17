---
name: abc-corp-coding-react
description: ABC Corp's enterprise React standards for Vite + React + TypeScript apps using the corporate stack (Biome, TanStack Query, TanStack Router, Axios, MUI, always-on i18n) and Jest with React Testing Library at a 60% coverage floor. Covers the standard project structure, component and hooks patterns, state, data fetching, routing, styling, forms, accessibility (WCAG 2.1 AA), performance, error handling, security, and testing. Use when building, reviewing, or refactoring React code in an ABC Corp project.
license: Proprietary
metadata:
  author: ABC Corp Frontend Guild
  version: "2.0.0"
  owner: frontend-guild@abc-corp.example
---

# ABC Corp Coding — React

Enterprise standards for React front-end work at ABC Corp. This skill is opinionated: the
corporate stack below is the default and is not swapped per project without an approved
exception. It complements `abc-corp-coding-core` (git, security, review) with React specifics.

## When to use this skill

- Building or modifying components, hooks, routes, queries, forms, or translations.
- Reviewing a React pull request.
- Setting up or structuring a Vite + React + TypeScript project.
- Choosing state, data-fetching, routing, styling, or testing approaches.

## Deep-dive references

- [references/project-structure.md](./references/project-structure.md) — canonical folders, import boundaries, naming.
- [references/hooks-and-state-patterns.md](./references/hooks-and-state-patterns.md) — hook recipes, effect hygiene, state decision tree.
- [references/testing-patterns.md](./references/testing-patterns.md) — Jest + RTL + MSW examples, coverage, meaningful-test rules.
- [references/accessibility-checklist.md](./references/accessibility-checklist.md) — WCAG 2.1 AA checklist.
- [references/performance-checklist.md](./references/performance-checklist.md) — Core Web Vitals and rendering performance.

---

## 1. Corporate stack (fixed)

| Concern | Standard |
| --- | --- |
| Build / dev server | **Vite** |
| Language | **TypeScript** (`strict`) |
| Format + lint | **Biome** (single tool; no ESLint/Prettier) |
| Routing | **TanStack Router** |
| Server state | **TanStack Query** |
| HTTP client | **Axios** |
| UI components | **MUI (Material UI)** |
| Translation (i18n) | Project i18n layer — **always on**, even for a single language |
| Unit / integration tests | **Jest** + React Testing Library + MSW |
| Coverage | **Minimum 60%** |

Do not introduce alternatives (React Router, Redux for server data, ESLint/Prettier, another
CSS-in-JS system) without an approved exception recorded in an ADR.

## 2. Standard project structure

One structure for every ABC Corp React app (details in
[references/project-structure.md](./references/project-structure.md)):

```
src/
├── app/                 # bootstrap: providers, router, theme, query client
│   ├── App.tsx
│   ├── providers.tsx
│   ├── router.tsx
│   ├── queryClient.ts
│   └── theme.ts
├── routes/              # TanStack Router route definitions
│   ├── __root.tsx
│   ├── index.tsx
│   └── orders/
│       ├── index.tsx
│       └── $orderId.tsx
├── features/            # feature-first business modules
│   └── orders/
│       ├── api/
│       │   ├── orders.api.ts      # Axios calls
│       │   └── orders.queries.ts  # TanStack Query hooks
│       ├── components/
│       ├── hooks/
│       ├── schemas.ts             # validation (e.g. Zod)
│       └── types.ts
├── components/          # shared, reusable, MUI-based presentational components
├── hooks/               # shared hooks
├── lib/                 # infra: axios instance, i18n, env, utils
│   ├── axios.ts
│   ├── env.ts
│   └── i18n.ts
├── theme/               # MUI theme and design tokens
├── translations/        # locale resources
│   └── en/
├── types/               # shared domain types
└── test/                # Jest setup, MSW handlers, render helper
```

Rules:
- **Feature-first.** Business code lives in `features/<feature>/`; features do not import each
  other directly — shared code moves to `components/`, `hooks/`, or `lib/`.
- One exported component per file; file name matches the component (`OrderCard.tsx`).
- Components `PascalCase.tsx`, hooks `useXxx.ts`, other modules `camelCase.ts`.
- Co-locate tests next to the code under test (`OrderCard.test.tsx`).
- No barrel `index.ts` files that create circular imports or hide module paths.

## 3. TypeScript and Biome

- TypeScript `strict`; no implicit/`any`; type public props and function signatures.
- **Biome is the only formatter and linter.** Run `npx biome check --write` before committing.
  Do not add ESLint or Prettier.
- Suppress a rule only with a `biome-ignore` comment that states the reason; prefer fixing the
  config with review over inline suppressions.
- Keep types near their use; avoid dumping everything in a global `types.ts`.

## 4. Components and composition

- **Function components + hooks only.** No class components.
- Keep components focused; extract a child component or custom hook when a component does more
  than one thing or the file stops fitting on one screen.
- **Compose over configure.** Prefer `children` and composition to piles of boolean props.
- Avoid prop drilling beyond two levels — compose or use context.
- Presentational components stay pure; data lives in TanStack Query hooks or route loaders.
- Always use a stable `key` (id, never array index for dynamic lists).
- Build UI from **MUI** components; do not rebuild primitives that MUI already provides.

## 5. Hooks and effects

- **Rules of hooks:** top level only — never in conditions, loops, or nested functions.
- Extract reusable logic into `useXxx` hooks; keep pure helpers as plain functions.
- **Derive during render** instead of mirroring props/state in an effect.
- An effect is only for synchronizing with something outside React (subscriptions, timers,
  DOM APIs). Server data fetching is **never** done in `useEffect` — use TanStack Query.
- Every effect has a complete dependency array and cleanup; cancel/ignore stale async work.
- Memoize (`useMemo`/`useCallback`/`React.memo`) only for measured problems.

See [references/hooks-and-state-patterns.md](./references/hooks-and-state-patterns.md).

## 6. State management

| Kind of state | Use |
| --- | --- |
| Local UI state | `useState` / `useReducer` |
| Filter / tab / pagination / search | **TanStack Router** URL search params |
| Server / remote data | **TanStack Query** |
| Form state | Form library (e.g. React Hook Form) with a schema |
| Shared across a subtree, rarely changes | React Context |
| Genuinely app-wide client state | A minimal global store — never server data |

- Never store server data in a global store; TanStack Query is the server cache.
- Never duplicate derived data in state; compute it during render.
- Update state immutably.

## 7. Data fetching — TanStack Query + Axios

- A **single Axios instance** in `lib/axios.ts` sets `baseURL` from env, timeout, and interceptors
  for auth and error normalization. Never create ad-hoc Axios instances.
- Per-feature API functions live in `features/<f>/api/<f>.api.ts`; they call the shared instance.
- Wrap them in TanStack Query hooks in `features/<f>/api/<f>.queries.ts` using `useQuery` /
  `useMutation` with **centralized, stable query keys**.

```ts
// features/orders/api/orders.queries.ts
export const orderKeys = {
  all: ['orders'] as const,
  detail: (id: string) => ['orders', id] as const,
};

export function useOrder(id: string) {
  return useQuery({
    queryKey: orderKeys.detail(id),
    queryFn: () => ordersApi.getOrder(id),
  });
}
```

- Configure sensible `staleTime`/retries on the `QueryClient` in `app/queryClient.ts`.
- After a mutation, invalidate the affected query keys (`queryClient.invalidateQueries`).
- Always model **loading, error, and empty** states — not just success.
- Use optimistic updates only for low-risk, reversible actions.
- Never fetch in `useEffect`; use `useQuery`, route loaders, or prefetching.

## 8. Routing — TanStack Router

- Define routes in `src/routes/` (file-based or code-based — pick one and stay consistent).
- Validate and type **search params** with the router's schema support; keep filters/pagination
  in the URL so they are shareable and back-button safe.
- Use typed params; route components stay thin (read params, fetch via query, render UI).
- Prefetch data in route loaders with `queryClient.ensureQueryData(...)`.
- Enforce auth guards centrally (`beforeLoad` on the root/group), not in every component.
- TanStack Router code-splits routes by default — use it rather than manual lazy wrappers.

```ts
// routes/orders/$orderId.tsx
export const Route = createFileRoute('/orders/$orderId')({
  loader: ({ params, context }) =>
    context.queryClient.ensureQueryData({
      queryKey: orderKeys.detail(params.orderId),
      queryFn: () => ordersApi.getOrder(params.orderId),
    }),
  component: OrderDetailPage,
});
```

## 9. Styling — MUI

- Style with **MUI components, the theme, and `sx`/`styled()`**. Do not add a second styling
  system (no Tailwind, CSS-in-JS libraries, or global CSS frameworks alongside MUI).
- Define design tokens in `src/theme/`: palette, spacing, typography, breakpoints, shape.
  Use `theme.palette.*`, `theme.spacing(...)`, etc. — no magic colours or pixel values.
- Use `sx` for small one-off adjustments; `styled()` for reusable styled components.
- Avoid inline `style` except for genuinely dynamic computed values.
- Support light/dark via the theme, not hard-coded colours.
- Keep MUI accessibility props (labels, `aria-*`, focus ring); do not disable ripple/focus
  outlines without an accessible replacement.

## 10. Forms

- Build forms with MUI inputs plus a form library and schema validation (e.g. React Hook Form +
  Zod). Validate on the client for UX and on the server for trust.
- Every field has a label; errors are linked via `aria-describedby`/`aria-invalid` and announced.
- Show inline field errors and a summary on failed submit; never rely on colour alone.
- Prevent double-submit while a mutation is in flight; surface server-side validation errors.

## 11. Translation (i18n) — always on

- **All user-facing text goes through the translation layer** (e.g. `react-i18next`). Hard-coded
  copy in components is not allowed — even when the product ships one language today.
- Namespace keys by feature: `orders.title`, `orders.empty`, `common.save`.
- Keep the default locale complete; other locales may fall back.
- Use interpolation and pluralization helpers; never concatenate translated fragments.
- Locale resources live under `src/translations/<locale>/`.
- **Do not write tests for translations.** Do not assert on translation resource files, key
  coverage, or exact translated copy in unit tests.

```tsx
const { t } = useTranslation('orders');
return <Typography variant="h5">{t('title')}</Typography>;
```

## 12. Accessibility (WCAG 2.1 AA)

- Target **WCAG 2.1 AA** minimum. MUI provides a good base — still verify semantics and labels.
- Semantic HTML first; ARIA only when semantics cannot express the role/state.
- Keyboard reachable, logical order, visible focus; trap/restore focus in dialogs and menus.
- Images have `alt` (or `alt=""` when decorative); inputs have labels.
- Sufficient contrast; never convey meaning by colour alone.
- Announce dynamic changes with live regions; respect `prefers-reduced-motion`.

See [references/accessibility-checklist.md](./references/accessibility-checklist.md).

## 13. Performance

- Optimize for **Core Web Vitals** (LCP, INP, CLS).
- Lean on TanStack Query caching and TanStack Router route-level code splitting.
- Import MUI components by path so unused code is tree-shaken; avoid barrel indexes that defeat
  tree-shaking.
- Virtualize long lists; paginate/lazy-load large data sets.
- Memoize only when measured; watch bundle size and set a budget.

See [references/performance-checklist.md](./references/performance-checklist.md).

## 14. Error handling

- Use route-level **error boundaries** (TanStack Router error components) with a reset path.
- Handle TanStack Query `isError`/`error` explicitly; normalize Axios errors in the interceptor.
- Distinguish recoverable (retry) from fatal errors.
- Report errors to telemetry **without** PII or secrets; never show stack traces to users.

## 15. Front-end security

- Only `VITE_`-prefixed env vars reach the browser — **never** put secrets, keys, or tokens in
  them. Treat all client code and config as public.
- Do not render untrusted HTML; sanitize if unavoidable (never raw `dangerouslySetInnerHTML`).
- Store/handle auth tokens per the project's policy (prefer HttpOnly cookies); guard against open
  redirects.
- Validate and encode all user-generated content; keep dependencies patched.

## 16. Testing — Jest + React Testing Library + MSW

- Standard unit/integration test stack is **Jest** + **React Testing Library**; mock the network
  at the boundary with **MSW** (Axios requests go through it) — never mock component internals.
- Configure Jest in the repo; run the smallest relevant path (e.g. `npx jest <path>`).
- **Coverage minimum 60%**, enforced in CI via Jest `coverageThreshold`. It is a **floor, not a
  goal** — never chase it with trivial tests.

**Meaningful tests only:**
- One behavior per test; name it after the behavior, not the method.
- Cover the happy path plus edge, error, loading, and empty states.
- Assert on observable behavior through the UI (roles, labels, accessible names); avoid brittle
  assertions on exact copy or implementation details.
- No snapshot sprawl; no tests that merely restate the implementation; no tests for trivial
  accessors/constants or framework behavior.
- **Do not test translations** (see §11).

```tsx
it('shows an error when the order request fails', async () => {
  server.use(http.get('/orders/1', () => HttpResponse.error()));
  renderWithProviders(<OrderDetailPage id="1" />);
  expect(await screen.findByRole('alert')).toBeInTheDocument();
});
```

See [references/testing-patterns.md](./references/testing-patterns.md).

## 17. Review checklist

1. Uses the corporate stack only (Vite, TS, Biome, TanStack Query/Router, Axios, MUI, Jest).
2. Follows the standard project structure and import boundaries.
3. Components are focused; composition over boolean props; stable keys.
4. Hooks obey the rules; no fetch-in-effect; effects have deps + cleanup; memoization measured.
5. Server state via TanStack Query with stable keys and invalidation; loading/error/empty handled.
6. Routing via TanStack Router; URL state is typed/validated; auth guards centralized.
7. Styling via MUI theme/tokens; no second styling system.
8. All user-facing text goes through i18n; no hard-coded copy.
9. Keyboard/labels/focus/contrast OK; MUI accessibility props preserved.
10. Meaningful Jest + RTL tests cover the change; coverage ≥ 60%; no translation tests.
11. Error boundaries and telemetry in place; no PII/secrets in bundle or logs.
