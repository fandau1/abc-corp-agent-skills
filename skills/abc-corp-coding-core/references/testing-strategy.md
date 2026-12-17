# Testing Strategy

## Policy

- **Bug fixes:** ship a regression test that fails before the fix and passes after it.
- **New behavior:** ship at least one focused test covering the behavior and its edge cases.
- **No coverage targets.** Coverage is a signal, not a goal. Never write tests that restate
  the implementation or assert on trivial accessors, constants, or framework behavior.
- **Use the existing stack.** Do not introduce a new test runner or mocking library unless the
  task requires it.
- A change is complete only when the smallest relevant test command passes.

## The test pyramid

| Layer | Purpose | Share |
| --- | --- | --- |
| Unit | Pure functions, small modules, edge cases | Most |
| Integration | Real collaborators together (DB, HTTP handlers, components + data layer) | Some |
| End-to-end | Critical user journeys through the real stack | Few |

Prefer integration tests over heavily-mocked unit tests when a behavior depends on real
collaboration.

## Writing good tests

- One behavior per test; name it after the behavior, not the method (`returns 404 when order
  is missing`, not `test1`).
- Arrange–Act–Assert, with a single logical assertion focus per test.
- Test behavior and contracts, not internal implementation details.
- Prefer real objects or in-memory fakes over mocks; mock at external boundaries (network,
  clock, filesystem) only.
- Cover the happy path plus the important edge and error cases.

## Determinism and speed

- No `sleep`/fixed delays — wait on observable conditions.
- No dependency on test ordering or shared mutable state; each test sets up its own data.
- Inject or freeze the clock and RNG where behavior depends on them.
- Keep the unit suite fast enough to run on every commit; slow suites run in CI on the full
  pipeline.

## Flaky tests

- A flaky test is a defect. Quarantine it, link a ticket, and fix the root cause; do not retry
  your way to green.
- Never delete a failing test to make the pipeline pass without addressing the cause.
