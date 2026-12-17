---
name: abc-corp-coding-csharp-api-security
description: ABC Corp's security standards for .NET 8 APIs — OIDC/JWT authentication, policy and resource-based authorization (BOLA-safe), rate limiting, CORS, HTTPS/headers, secrets, and the OWASP API Top 10 checklist. Use when implementing or reviewing authentication, authorization, or any security-sensitive behavior in an ABC Corp C# API.
license: Proprietary
metadata:
  author: ABC Corp Backend Guild
  version: "1.0.0"
  owner: backend-guild@abc-corp.example
---

# ABC Corp Coding — C# API Security

## 1. Authentication

- OIDC via the corporate identity provider; JWT Bearer validation.

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = config["Auth:Authority"];
        options.Audience = config["Auth:Audience"];
        options.TokenValidationParameters.ValidateLifetime = true;
    });
```

- Validate issuer, audience, lifetime, and signing keys.
- Never accept tokens from unverified sources; never disable signature validation.

## 2. Authorization

- **Deny by default.** Endpoints require authorization unless explicitly public.
- Use named policies for coarse checks (`RequireAuthorization("OrdersWrite")`).
- Do **resource-based authorization** per request: verify the caller may access *this* resource
  (prevents Broken Object Level Authorization — OWASP API #1).
- Never trust client-supplied ids/roles to decide access.
- Return `404` instead of `403` when revealing existence would leak another tenant's data.

## 3. OWASP API Top 10 checklist

- [ ] **Broken object level authorization** — per-resource ownership checks; no IDOR/BOLA.
- [ ] **Broken authentication** — strong token validation; no weak fallbacks.
- [ ] **Broken object property level authorization** — never bind/return fields the caller should
      not set/see (use DTOs; no over-posting; no mass assignment).
- [ ] **Unrestricted resource consumption** — pagination with hard max, rate limiting, timeouts,
      body-size limits.
- [ ] **Broken function level authorization** — role/policy checks on every privileged endpoint.
- [ ] **Unrestricted access to sensitive business flows** — rate-limit/abuse-protect critical
      flows (checkout, signup, password reset).
- [ ] **SSRF** — allow-list outbound destinations; validate user-supplied URLs.
- [ ] **Security misconfiguration** — no debug in prod, explicit CORS, security headers, HTTPS/HSTS.
- [ ] **Improper inventory management** — versioned APIs; no lingering unauthenticated endpoints.
- [ ] **Unsafe consumption of APIs** — validate/limit data from upstream services.

## 4. Rate limiting

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.AddFixedWindowLimiter("orders-write", opt =>
    {
        opt.PermitLimit = 30;
        opt.Window = TimeSpan.FromMinutes(1);
    });
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
});
app.UseRateLimiter();
```

Apply to public and expensive endpoints.

## 5. CORS

- Explicit allow-list of origins; never `AllowAnyOrigin` with credentials.
- Allow only the methods and headers actually needed.

## 6. Headers and transport

- HTTPS only; HSTS enabled; `X-Content-Type-Options: nosniff`, sensible CSP for any HTML surface.
- Body size limits on endpoints accepting payloads.

## 7. Secrets and data

- Secrets from the secret store/environment only; never in `appsettings*.json` or the image.
- Never log/return tokens, secrets, or PII.
- Encrypt sensitive data at rest; minimize what you store.
- Use least-privilege DB users and cloud identities; scope CI tokens tightly.

## 8. Dependencies

- CI runs `dotnet list package --vulnerable --include-transitive`.
- No known critical vulnerable packages in shipped code.

## Checklist

- [ ] Auth required by default; JWT validation complete.
- [ ] Per-resource authorization (BOLA-safe); `404` when appropriate.
- [ ] Rate limiting on public/expensive endpoints.
- [ ] CORS allow-list; no wildcard with credentials.
- [ ] No secrets/PII in repo, logs, or responses.
- [ ] No vulnerable packages.
