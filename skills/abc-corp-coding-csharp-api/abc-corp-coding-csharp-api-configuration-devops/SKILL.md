---
name: abc-corp-coding-csharp-api-configuration-devops
description: ABC Corp's standards for configuration, secrets, containers, and CI/CD for .NET 8 APIs — the Options pattern with startup validation, environment layering, secret stores, multi-stage non-root Dockerfiles, health checks, and pipeline steps including coverage and vulnerability scans. Use when setting up or changing configuration, secrets, the Dockerfile, or CI/CD for an ABC Corp C# API.
license: Proprietary
metadata:
  author: ABC Corp Backend Guild
  version: "1.0.0"
  owner: backend-guild@abc-corp.example
---

# ABC Corp Coding — C# API Configuration and DevOps

## Part A — Configuration and secrets

### Options pattern

- Bind configuration sections to strongly typed options classes; validate at startup; fail fast.

```csharp
public sealed class InventoryOptions
{
    [Required] public required string BaseUrl { get; init; }
    [Range(1, 60)] public int TimeoutSeconds { get; init; } = 10;
}

builder.Services
    .AddOptions<InventoryOptions>()
    .BindConfiguration("Inventory")
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

- Inject `IOptions<InventoryOptions>` (or `IOptionsSnapshot<T>`/`IOptionsMonitor<T>` for reload).
- Never read raw `Configuration["..."]` strings scattered through business code.

### Layers

Configuration resolves in order (later overrides earlier):

1. `appsettings.json` — non-secret defaults.
2. `appsettings.{Environment}.json` — environment-specific non-secret values.
3. Environment variables.
4. Corporate secret store / secret manager (deployed environments).

### Secrets

- **Never** commit secrets to source control — not in `appsettings*.json`, code, tests, or images.
- Local dev: `dotnet user-secrets set "Inventory:ApiKey" "..."`.
- Deployed: inject from the corporate secret manager as env vars or a mounted secret.
- Never log secrets or include them in ProblemDetails, telemetry, or health output.
- Rotate any secret that may have been exposed.

### Environments

- `Development`, `Staging`, `Production` (via `ASPNETCORE_ENVIRONMENT`).
- Never rely on debug mode or developer exception pages in production.
- Environment-specific behavior is explicit configuration, never hard-coded `if (env == "Prod")`
  business logic.

## Part B — Containers and CI/CD

### Multi-stage Dockerfile

```dockerfile
# syntax=docker/dockerfile:1
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY *.sln Directory.Build.props Directory.Packages.props ./
COPY src ./src
RUN dotnet restore ./Orders.sln
RUN dotnet publish src/AbcCorp.Orders.Api/AbcCorp.Orders.Api.csproj \
    -c Release -o /app --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
COPY --from=build /app ./
USER $APP_UID
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
HEALTHCHECK --interval=30s --timeout=3s \
    CMD wget -qO- http://localhost:8080/health/ready || exit 1
ENTRYPOINT ["dotnet", "AbcCorp.Orders.Api.dll"]
```

Rules:
- Multi-stage build; runtime image contains only published output.
- Run as a **non-root** user.
- Expose 8080 (non-privileged port); read the port from config.
- `HEALTHCHECK` hits `/health/ready`.
- No secrets or config baked into the image.

### Pipeline steps

1. `dotnet restore`
2. `dotnet format --verify-no-changes`
3. `dotnet build -warnaserror --no-restore`
4. `dotnet test --no-build --collect:"XPlat Code Coverage"` and enforce the 70% threshold on
   Application/Domain.
5. `dotnet list package --vulnerable --include-transitive` — fail on critical.
6. Build + scan the container image; generate an SBOM.
7. Push the image tagged with the immutable commit SHA.

### Deployment

- Configuration injected at runtime via env/secret store — never baked in.
- Run EF migrations as a **separate controlled step** before rolling out app pods.
- Use liveness (`/health/live`) and readiness (`/health/ready`) probes.
- Roll out zero-downtime (rolling update) with a documented rollback path.
- Promote the same immutable image through environments; do not rebuild per environment.

## Checklist

- [ ] Options classes bound and validated at startup.
- [ ] No `Configuration["..."]` reads in business code; no secrets in repo/images/logs.
- [ ] Multi-stage Dockerfile; non-root; health check; port 8080.
- [ ] CI: format, build with `-warnaserror`, tests with coverage threshold, vulnerability scan.
- [ ] SBOM + image scan; image tagged with immutable commit SHA.
- [ ] Migrations run as a separate controlled step.
