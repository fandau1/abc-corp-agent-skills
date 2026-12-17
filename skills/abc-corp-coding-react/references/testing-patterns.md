# Testing Patterns (React — Jest)

Stack: **Jest** + **React Testing Library** + **MSW**. Network is mocked at the boundary; Axios
requests flow through MSW handlers.

## Policy

- **Coverage minimum 60%**, enforced in CI via Jest `coverageThreshold`. It is a floor, not a
  goal. Never add trivial tests just to raise it.
- **Meaningful tests only:** one behavior per test, named after the behavior; cover happy path
  plus edge, error, loading, and empty states; assert observable behavior.
- Test through the rendered UI, not implementation details; query by role, label, or accessible
  name.
- Do not snapshot large trees; do not test trivial accessors, constants, or framework behavior.
- **Do not test translations** — no assertions on translation resources, key coverage, or exact
  translated copy.

## Test setup

Provide one `renderWithProviders` helper in `src/test/render.tsx` that wraps the component in the
MUI theme, a fresh `QueryClient` (with retries disabled), and the router context.

```tsx
// src/test/render.tsx
export function renderWithProviders(ui: ReactElement, { route = '/' } = {}) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });
  // wrap with ThemeProvider + QueryClientProvider + router, then RTL render
}
```

MSW server is started in `src/test/setup.ts`; reset handlers between tests.

## Component interaction

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

it('submits the form with the entered email', async () => {
  const onSubmit = jest.fn();
  render(<CheckoutForm onSubmit={onSubmit} />);

  await userEvent.type(screen.getByLabelText(/email/i), 'a@b.com');
  await userEvent.click(screen.getByRole('button', { name: /place order/i }));

  expect(onSubmit).toHaveBeenCalledWith({ email: 'a@b.com' });
});
```

## Async data with TanStack Query + MSW

```tsx
it('shows an error when the request fails', async () => {
  server.use(http.get('/orders/1', () => HttpResponse.error()));
  renderWithProviders(<OrderDetailPage id="1" />);
  expect(await screen.findByRole('alert')).toBeInTheDocument();
});
```

## Avoid brittle copy

Prefer roles and accessible names over exact translated text. If a control only has translated
text, query it by role and, where needed, a stable `data-testid` — do not assert the copy itself,
and never add tests that verify translation keys or locale files.

## Hook tests

```tsx
import { renderHook, waitFor } from '@testing-library/react';

it('returns the order from the API', async () => {
  const { result } = renderHook(() => useOrder('1'), { wrapper: QueryProvider });
  await waitFor(() => expect(result.current.isSuccess).toBe(true));
  expect(result.current.data?.id).toBe('1');
});
```

## Coverage configuration

```js
// jest.config.js (excerpt)
coverageThreshold: {
  global: { statements: 60, branches: 60, functions: 60, lines: 60 },
},
```

## Do / Don't

- Do test behavior through the UI; Don't assert on internal state or class names.
- Do mock the network with MSW; Don't mock hooks you are trying to verify.
- Do cover edge/error states; Don't chase coverage with trivial assertions.
- Do keep tests deterministic; Don't use sleeps or depend on test order.
