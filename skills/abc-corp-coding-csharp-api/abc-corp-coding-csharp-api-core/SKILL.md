---
name: abc-corp-coding-csharp-api-core
description: ABC Corp's core standards for .NET 8 C# HTTP APIs — the corporate stack, Clean Architecture solution structure, dependency rule, build/style conventions, and the review checklist. Use whenever building, reviewing, or refactoring any C#/.NET API in an ABC Corp repository. Pair it with the more specific abc-corp-coding-csharp-api-* skills (endpoints, data-access, security, testing, resilience-observability, configuration-devops) for the topic at hand.
license: Proprietary
metadata:
  author: ABC Corp Backend Guild
  version: "1.0.0"
  owner: backend-guild@abc-corp.example
---

# ABC Corp Coding — C# API Core

Core, opinionated standards for building ABC Corp HTTP APIs in C# / .NET. This is the entry
skill: it fixes the stack and the solution structure and points to the focused skills for
specific topics. Do not swap pieces per project without an approved exception recorded in an ADR.

## Related skills (load the one matching your task)

| Task | Skill |
| --- | --- |
| Endpoints, versioning, OpenAPI, validation, errors | `abc-corp-coding-csharp-api-endpoints` |
| EF Core, PostgreSQL, migrations, queries, concurrency | `abc-corp-coding-csharp-api-data-access` |
| Authentication, authorization, BOLA, rate limiting, CORS | `abc-corp-coding-csharp-api-security` |
| xUnit, WebApplicationFactory, Testcontainers, coverage | `abc-corp-coding-csharp-api-testing` |
| HTTP clients, resilience, Serilog, OpenTelemetry, health | `abc-corp-coding-csharp-api-resilience-observability` |
| Options config, secrets, Dockerfile, CI/CD | `abc-corp-coding-csharp-api-configuration-devops` |

It also complements `abc-corp-coding-core` (git, review, security baseline) with .NET specifics.

## 1. Corporate stack (fixed)

| Concern | Standard |
| --- | --- |
| Runtime | **.NET 8 (LTS)**, C# 12 |
| Web framework | **ASP.NET Core Minimal APIs** |
| Architecture | **Clean Architecture** (4 projects) + **vertical slices** in Application |
| API versioning | **Asp.Versioning** — URL segment `/api/v1/...` |
| Validation | **FluentValidation** via an endpoint filter |
| Data access | **EF Core 8** + **PostgreSQL** (Npgsql) + migrations |
| Mapping | **Manual mapping** (or Mapperly source generator); no AutoMapper |
| Errors | **ProblemDetails (RFC 7807)** + `Result<T>` in application code |
| Auth | **OIDC + JWT Bearer**, policy- and resource-based authorization |
| External HTTP | **`IHttpClientFactory`** + `Microsoft.Extensions.Http.Resilience` (Polly v8) |
| Logging | **Serilog** structured logs |
| Tracing/metrics | **OpenTelemetry** (ASP.NET Core, HttpClient, EF Core instrumentation) |
| Config | **Options pattern** + environment variables + corporate secret store |
| Time | **`TimeProvider`** injected; UTC `DateTimeOffset` only |
| Testing | **xUnit** + **WebApplicationFactory** + **Testcontainers** + **NSubstitute** |
| Coverage | **Minimum 70%** on Application/Domain |

Do not introduce alternatives (Newtonsoft.Json, AutoMapper, FluentAssertions, Moq, Dapper for
OLTP, MediatR as a hard dependency) without an approved exception.

## 2. Standard solution structure

```
Orders/
├── Orders.sln
├── Directory.Build.props            # net8.0, nullable, warnings-as-errors, implicit usings
├── Directory.Packages.props         # central package management
├── .editorconfig                    # style + analyzer rules
├── src/
│   ├── AbcCorp.Orders.Api/          # composition root: endpoints, middleware, DI, OpenAPI
│   ├── AbcCorp.Orders.Application/  # use cases (vertical slices), DTOs, validators, ports
│   ├── AbcCorp.Orders.Domain/       # entities, value objects, enums, domain rules
│   └── AbcCorp.Orders.Infrastructure/ # EF Core, migrations, external clients, auth
└── tests/
    ├── AbcCorp.Orders.UnitTests/
    └── AbcCorp.Orders.IntegrationTests/
```

**Dependency rule (enforced, not optional):**

- `Domain` → no project or framework dependencies.
- `Application` → depends on `Domain` only; defines **ports** (interfaces) for the outside world.
- `Infrastructure` → depends on `Application` (implements ports).
- `Api` → depends on `Application` + `Infrastructure` (composition root).
- Never reference `Infrastructure` from `Application` or `Domain`.

Inside `Application`, organize by **feature/use case** (vertical slice), not by technical layer:

```
Application/Features/Orders/
├── CreateOrder/
│   ├── CreateOrderHandler.cs
│   ├── CreateOrderRequest.cs
│   ├── CreateOrderValidator.cs
│   └── CreateOrderResponse.cs
└── GetOrder/
    └── ...
Application/Common/            # shared abstractions: Result, PagedResult, ports
```

## 3. Build, language, and style

- `Directory.Build.props` sets `TargetFramework=net8.0`, `<Nullable>enable</Nullable>`,
  `<ImplicitUsings>enable</ImplicitUsings>`, `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`,
  and `<AnalysisLevel>latest</AnalysisLevel>`.
- Central package management via `Directory.Packages.props`; pin versions; no floating versions.
- `.editorconfig` + Roslyn analyzers are authoritative. Run `dotnet format` before committing; CI
  runs `dotnet format --verify-no-changes`.
- File-scoped namespaces, one type per file, `PascalCase` types, `camelCase` locals, `_camelCase`
  private fields, async methods end with `Async`.
- Nullable reference types enabled. Avoid the null-forgiving `!`; fix the nullability instead.
- `async`/`await` all the way down. Never call `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()`
  in request paths.
- Pass `CancellationToken` through every async method and external call in the request path.
- Avoid `dynamic`, `object`-typed bags, and `#pragma warning disable` without a reason.

## 4. Handlers and domain

- One handler per use case in the feature folder, registered in DI, stateless, orchestrating
  domain logic and ports only (no hard dependency on MediatR).
- Handlers return a `Result<T>` for expected outcomes (not found, validation, conflict,
  forbidden) — see the endpoints skill.
- Depend on **ports** (interfaces) for persistence, clock, email, etc. — never on EF Core or HTTP
  types directly.
- Domain entities enforce invariants in constructors/factory methods; prefer behavior-rich
  entities and strongly typed IDs/value objects (`OrderId`, `Money`, `EmailAddress`).
- Raise domain events for side effects; Application handles them.

## 5. Performance and data conventions

- Always async; never block request threads.
- Paginate all collection endpoints; never return unbounded lists.
- Validate page sizes and sort/filter fields against an allow-list.
- Use `TimeProvider` for "now"; store and return UTC (`DateTimeOffset`).
- Money uses `decimal`; ids use `Guid` or strongly typed wrappers.

## 6. Review checklist

1. Uses the corporate stack only; no unapproved libraries (no AutoMapper/FluentAssertions/Moq).
2. Solution follows the standard layout; dependency rule respected.
3. Endpoints thin; handlers return `Result<T>`; no business logic in the API project.
4. Validation via FluentValidation filter; errors use ProblemDetails with trace id.
5. EF Core: configurations (not attributes), migrations reviewed, no N+1, no string-built SQL.
6. Auth: authenticated + authorized per resource (BOLA-safe); rate limiting on public/expensive
   endpoints; CORS allow-list.
7. External calls: factory clients, timeouts, retries only for idempotent calls, cancellation
   tokens passed.
8. Logging structured, no PII/secrets; OpenTelemetry + health checks wired.
9. Options validated at startup; no secrets in repo.
10. Meaningful xUnit + integration tests cover the change; coverage ≥ 70%; CI checks green.
11. Build has zero warnings; `dotnet format` clean; no vulnerable packages.
