# Performance Checklist (React)

Optimize for **Core Web Vitals**: LCP, INP, and CLS. Measure first; optimize only what is slow.

## Rendering

- [ ] Components are focused so state changes re-render the smallest possible subtree.
- [ ] `React.memo` / `useMemo` / `useCallback` used only where measurement shows a problem.
- [ ] Context values are stable and split by concern to avoid broad re-renders.
- [ ] Lists use stable keys (id, not index) and are virtualized when long.
- [ ] Expensive computations are memoized or moved out of render.

## Data fetching and loading

- [ ] Server data is cached/deduplicated by the data layer (no fetch storms).
- [ ] Route-level and heavy widget code is split with `React.lazy` + `Suspense` or framework
      dynamic import.
- [ ] Waterfalls are avoided: fetch in parallel where possible; prefetch on navigation/hover.
- [ ] Loading, error, and empty states render quickly (skeletons reserve layout space).

## Assets and layout stability

- [ ] Images have explicit width/height or aspect ratio to prevent layout shift (CLS).
- [ ] Images use modern formats and lazy loading below the fold; hero/LCP images are prioritized.
- [ ] Web fonts use `font-display: swap` and are preloaded where needed.
- [ ] No layout-shifting banners/ads; reserve space for async content.

## Bundle and interactions

- [ ] Bundle size is measured; large dependencies are justified and tree-shakeable.
- [ ] A bundle budget is respected in CI.
- [ ] Long tasks are broken up; heavy work is deferred with `startTransition`/scheduling or
      moved to a worker.
- [ ] Inputs stay responsive (INP) — debounce expensive handlers.

## Measurement

- Use Chrome DevTools Performance and Lighthouse, plus real-user metrics where available.
- Record a baseline and the measured improvement for any performance change.
- Do not add complexity for a performance issue that has not been measured.
