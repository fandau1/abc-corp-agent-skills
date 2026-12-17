---
name: abc-corp-coding-core
description: ABC Corp's enterprise, language-agnostic engineering baseline for all code changes. Covers git workflow, code review, testing strategy, secure coding and secrets, dependency and supply-chain management, observability, error handling, documentation, and the definition of done. Use whenever you write, review, or refactor code in any ABC Corp repository, or when asked about ABC Corp engineering standards for commits, testing, security, dependencies, deployment readiness, or code review.
license: Proprietary
metadata:
  author: ABC Corp Platform Engineering
  version: "1.0.1"
  owner: platform-engineering@abc-corp.example
---

# ABC Corp Coding Core

Enterprise baseline standards that apply to **every** ABC Corp code change, regardless of
language, framework, or repository. Framework-specific skills (for example
`abc-corp-coding-react`) extend these rules but never override the security, privacy, or
review rules defined here.

This skill is the single source of truth for the corporate bar. Team-specific rules live in
the repository's own instructions and may make these stricter — never looser.

## When to use this skill

- Writing, changing, reviewing, or refactoring code in any ABC Corp repository.
- Preparing commits, branches, or pull requests.
- Answering questions about ABC Corp engineering standards: git, review, testing, security,
  dependencies, logging, documentation, deployment readiness.
- Deciding whether a change is "done".

## Deep-dive references

Load these when the task needs more than the summary below:

- [references/pr-and-review.md](./references/pr-and-review.md) — PR sizing, review etiquette, approval rules.
- [references/testing-strategy.md](./references/testing-strategy.md) — test pyramid, coverage policy, flaky tests.
- [references/security-checklist.md](./references/security-checklist.md) — OWASP-aligned secure coding checklist.

---

## 1. Non-negotiables

These rules have no exceptions. Violations block merge and are escalated.

1. **No secrets in source control.** Never commit passwords, API keys, tokens, private keys,
   connection strings, or credentials — in code, config, tests, fixtures, or history.
2. **No unapproved data sharing.** Never send internal code, credentials, or customer data to
   any third-party service without written approval.
3. **Validate all external input** at every trust boundary.
4. **Least privilege** for accounts, tokens, service identities, and CI permissions.
5. **No known critical vulnerabilities** in shipped dependencies.
6. **Every change is reviewable** and covered by automated checks.

## 2. Git workflow

- **Branch naming:** `type/short-description`, e.g. `feat/order-export`, `fix/null-cart-total`.
- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`,
  `perf:`, `build:`, `ci:`). Imperative subject, ≤ 72 characters, explain the *why* in the body.
- Keep each commit focused on one logical change. Do not mix refactoring with behavior change.
- **Never rewrite shared history.** Never force-push `main`, `release/*`, or shared branches.
- **Trunk-based flow:** short-lived branches merged frequently; squash-merge to `main`.
- **Signed commits** and branch protection are required on protected branches.
- **Agents and automation:** never commit, push, or open a pull request unless the user
  explicitly asks. Leave changes in the working tree and report what changed so a human can
  review and commit.

## 3. Code quality

- Match the repository's existing patterns and tooling before inventing new ones.
- The configured formatter and linter are authoritative. Do not disable rules casually; a rule
  that genuinely does not fit is changed in config, with review — not with an inline ignore.
- Prefer clear, boring, readable code. Optimize for the next reader.
- Keep functions and modules small and single-purpose; name things descriptively.
- Avoid deep nesting; use early returns and guard clauses.
- No dead code, commented-out blocks, `TODO` without an owner/ticket, or debug logging in
  merges.
- Comment only what is not obvious from the code; explain *why*, not *what*.

## 4. Testing strategy

Default corporate bar (teams may make it stricter, never silently skip tests):

- **Every bug fix ships a regression test** that fails before the fix and passes after.
- **Every new behavior ships at least one focused test** covering the behavior and its edge
  cases.
- **No arbitrary coverage targets**, but respect any minimum set by the repository or a
  framework skill (e.g. the React skill enforces a 60% floor). Coverage is a floor, not a goal —
  do not write tests that merely restate the implementation, or test trivial accessors,
  constants, or framework behavior.
- Use the repository's **existing test runner and test files**. Do not add test tooling unless
  the task requires it.
- Prefer the **test pyramid**: many fast unit tests, focused integration tests, few end-to-end
  tests for critical user journeys.
- Tests must be deterministic. No sleeps, no reliance on ordering, no shared mutable state.
- A change is not done until the smallest relevant test command passes.

See [references/testing-strategy.md](./references/testing-strategy.md) for the full policy.

## 5. Security and secure coding

- **Secrets** come from environment variables or the corporate secrets manager only. Never log
  secrets, tokens, or personal data.
- Validate, sanitize, and bound all external input; encode output for its context.
- Use parameterized queries — never build queries by string concatenation.
- Enforce authentication and authorization on the server side for every request.
- Apply least privilege to cloud roles, tokens, and CI workflows; scope tokens tightly.
- Keep dependencies patched per the vulnerability-response SLA.
- Follow the OWASP Top 10 and the checklist in
  [references/security-checklist.md](./references/security-checklist.md).

## 6. Dependencies and supply chain

- Prefer the standard library and already-installed packages over adding new ones.
- Change the manifest first, then install. Never blind-copy lockfiles or vendored code.
- Verify a new dependency's **license** is compatible with ABC Corp policy before adding it.
- Keep lockfile changes scoped to the dependency actually being changed.
- Pin versions; let automated update tooling (e.g. Dependabot/Renovate) handle upgrades.
- Do not introduce a dependency with a known critical vulnerability or an unmaintained package.

## 7. Error handling and resilience

- Handle errors explicitly; never silently swallow them or catch and ignore.
- Fail fast on invalid state; return meaningful, actionable error messages.
- Use timeouts on all network and I/O calls; retry only idempotent operations with backoff and
  jitter; cap retries.
- Design for graceful degradation; do not let one failing dependency take down the whole flow.
- Never surface raw stack traces or internal details to end users.

## 8. Observability and logging

- Prefer **structured logs** (key/value) over unstructured strings.
- Include a correlation/trace ID where the platform supports it.
- Log at appropriate levels; keep production logs actionable and low-noise.
- **Never** log secrets, tokens, credentials, or personal data.
- Emit metrics for critical paths and failures where the platform supports them.

## 9. Documentation

- Update directly related documentation (README, docstrings, changelog) in the same change.
- Record significant architectural decisions as ADRs (why, alternatives, trade-offs).
- Document operational steps: configuration, migrations, rollback.
- Keep examples runnable and current.

## 10. Performance and scalability baseline

- Avoid unbounded loops, unbounded queries, and unbounded memory growth.
- Paginate or stream large data sets; never load an unbounded set into memory.
- Add indexes for new query patterns; avoid N+1 queries.
- Measure before optimizing; record the benchmark that justifies a change.

## 11. Data handling and privacy

- Classify data before storage or transfer; know whether it is public, internal, confidential,
  or personal data.
- Minimize collection and retention of personal data; do not place it in logs, analytics, or
  test fixtures.
- Use anonymized or synthetic data in tests and examples.

## 12. CI/CD and deployment readiness

- Automated checks (lint, type-check, tests, security scan) must pass before merge.
- Changes are deployable independently, behind feature flags where risk is high.
- Database migrations are backward-compatible and reversible; ship schema changes before code
  that depends on them.
- Configuration is environment-specific and externalized — never hard-coded per environment.

## 13. Definition of Done

A change is done when:

1. It is focused and matches surrounding conventions.
2. New behavior and bug fixes are covered by tests; the relevant test command passes.
3. No secrets, debug leftovers, or dead code remain.
4. Security and privacy rules above are satisfied.
5. Related documentation and changelog are updated.
6. New dependencies are justified, licensed, and scoped.
7. CI checks are green and the change is reviewed and approved.

## 14. Review checklist

Use [references/pr-and-review.md](./references/pr-and-review.md) for the full PR standard.
At minimum a reviewer confirms: correct and focused change, tests present and passing, no
secrets or sensitive data, sane error handling, docs updated, and no unjustified dependencies.
