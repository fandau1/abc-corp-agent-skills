# Secure Coding Checklist (OWASP-aligned)

Use this checklist when writing or reviewing code that touches input, auth, data, or
external systems.

## Secrets and credentials

- [ ] No secrets, tokens, keys, or credentials in code, config, tests, fixtures, or history.
- [ ] Secrets loaded from environment variables or the secrets manager.
- [ ] Secrets never written to logs, error messages, or telemetry.
- [ ] Rotate any secret that may have been exposed immediately and purge it from history.

## Input and output

- [ ] All external input is validated, typed, and bounded (size, format, range).
- [ ] Output is encoded for its context (HTML, SQL, shell, URL).
- [ ] No string-concatenated queries; use parameterized queries / prepared statements.
- [ ] File uploads are constrained by type, size, and safe storage location.

## Authentication and authorization

- [ ] Authentication enforced on the server for every protected request.
- [ ] Authorization checked per resource, not just per route (no IDOR).
- [ ] Sessions/tokens use secure, HttpOnly, SameSite cookies or equivalent; tokens expire.
- [ ] Least privilege for service accounts, roles, and CI tokens.

## Common OWASP Top 10 risks

- [ ] **Broken access control** — deny by default; verify ownership on every access.
- [ ] **Cryptographic failures** — use vetted libraries and current algorithms; never roll your
      own crypto; encrypt sensitive data in transit and at rest.
- [ ] **Injection** — parameterize and validate; never trust input.
- [ ] **Insecure design** — threat-model new flows; rate-limit and abuse-protect.
- [ ] **Security misconfiguration** — no debug mode, default creds, or permissive CORS in prod.
- [ ] **Vulnerable components** — no known critical CVEs; keep dependencies patched.
- [ ] **Auth failures** — strong password/session handling, MFA where required, lockouts.
- [ ] **Integrity failures** — verify updates, artifacts, and deserialized data.
- [ ] **Logging/monitoring failures** — log security events without logging sensitive data.
- [ ] **SSRF** — allow-list outbound destinations; validate user-supplied URLs.

## Dependencies

- [ ] New dependencies are necessary, maintained, and license-compatible.
- [ ] No known critical vulnerabilities introduced.
- [ ] Lockfile changes are scoped to the intended dependency.

## Data and privacy

- [ ] Personal data minimized, classified, and not placed in logs or test fixtures.
- [ ] Test and example data is synthetic or anonymized.
- [ ] Retention and deletion requirements are respected.
