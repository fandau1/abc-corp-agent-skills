# Standard Project Structure

One structure for every ABC Corp React app.

```
src/
├── app/                 # bootstrap and wiring
│   ├── App.tsx
│   ├── providers.tsx    # ThemeProvider, QueryClientProvider, RouterProvider, i18n
│   ├── router.tsx       # router creation + route tree
│   ├── queryClient.ts   # QueryClient with default options
│   └── theme.ts         # MUI theme entry
├── routes/              # TanStack Router route files
│   ├── __root.tsx
│   ├── index.tsx
│   └── orders/
│       ├── index.tsx
│       └── $orderId.tsx
├── features/            # feature-first business modules
│   └── orders/
│       ├── api/
│       │   ├── orders.api.ts       # Axios calls to /orders
│       │   └── orders.queries.ts   # TanStack Query hooks + query keys
│       ├── components/             # feature-only components
│       ├── hooks/                  # feature-only hooks
│       ├── schemas.ts              # validation schemas
│       └── types.ts
├── components/          # shared, reusable, MUI-based presentational components
├── hooks/               # shared hooks
├── lib/                 # infra: axios.ts, env.ts, i18n.ts, utils
├── theme/               # MUI theme, design tokens
├── translations/        # locale resources, per-language folders
│   └── en/
├── types/               # shared domain types
└── test/                # setup.ts, msw/handlers.ts, render.tsx
```

## Import boundaries

- Direction: `routes` → `features` → `components` / `hooks` / `lib`.
- **Features must not import from other features.** If two features need something shared,
  promote it to `components/`, `hooks/`, or `lib/`.
- `lib/` is framework-agnostic infrastructure and must not import components or features.
- Avoid barrel `index.ts` files unless they are proven not to create cycles or hurt tree-shaking.

## Naming

| Thing | Convention |
| --- | --- |
| Component file | `PascalCase.tsx` (matches the component) |
| Hook file | `useXxx.ts` |
| Other modules | `camelCase.ts` |
| Test file | `Name.test.tsx` next to the code under test |
| Translation keys | `feature.section.key` (e.g. `orders.title`) |
| Query keys | exported factory per feature (e.g. `orderKeys.detail(id)`) |

## Feature module example

```
features/orders/
├── api/
│   ├── orders.api.ts       # ordersApi.getOrder(id) -> axiosInstance.get(`/orders/${id}`)
│   └── orders.queries.ts   # orderKeys + useOrder/useCreateOrder
├── components/
│   ├── OrderCard.tsx
│   └── OrderCard.test.tsx
├── schemas.ts              # Zod schema for the order
└── types.ts                # Order domain types
```

## Testing folder

```
test/
├── setup.ts               # Jest env, MSW server start/stop/reset
├── msw/
│   └── handlers.ts        # shared default handlers
└── render.tsx             # renderWithProviders (theme + query client + router)
```
