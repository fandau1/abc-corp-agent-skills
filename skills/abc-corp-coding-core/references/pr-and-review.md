# Pull Requests and Code Review

## Author checklist

- **Size:** aim for ≤ 400 changed lines excluding generated files. Split larger work into a
  stack of focused PRs.
- **Description:** state *what* changed, *why*, and how it was verified. Link the ticket/issue.
- **Self-review** the diff before requesting review; remove debug code and stray files.
- **Tests:** include tests for new behavior and bug fixes; point reviewers to the relevant
  command output.
- **Risk:** call out migrations, feature flags, breaking changes, and rollback steps.
- **Screenshots/Loom** for visible UI changes.
- **No secrets or sensitive data** in the diff, commit messages, or description.

## Reviewing checklist

1. **Correctness** — does it do what it claims, including edge cases and failure paths?
2. **Scope** — is the change focused, or is unrelated refactoring mixed in?
3. **Tests** — do tests cover the new behavior and would they catch a regression?
4. **Security & privacy** — input validation, authz, secrets, PII handling, dependency risk.
5. **Error handling** — failures surfaced and handled; no swallowed errors.
6. **Readability** — matches local conventions; names and structure clear.
7. **Docs** — README/changelog/ADR updated when relevant.
8. **Operability** — logging, metrics, rollout, and rollback considered.

## Review etiquette

- Review the change, not the person. Be specific, explain the *why*, and mark non-blocking
  suggestions as such (e.g. `nit:`).
- Distinguish **blocking** concerns from optional improvements.
- Approve when the change improves overall code health, even if it is not exactly how you would
  have written it.
- If you cannot review within the team's SLA, hand off to another reviewer rather than leaving
  it stalled.

## Approval rules

- At least **one approval** from a code owner is required before merge.
- Changes touching security-sensitive areas (auth, crypto, payment, data access) require a
  second approval from the owning team.
- All required CI checks must be green. Do not merge with failing or skipped checks.
