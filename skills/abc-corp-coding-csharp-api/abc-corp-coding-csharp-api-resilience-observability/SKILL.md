---
name: abc-corp-coding-csharp-api-resilience-observability
description: ABC Corp's standards for external HTTP clients, resilience, and observability in .NET 8 APIs — IHttpClientFactory, timeouts/retries/circuit breaker, idempotency, Serilog structured logs, OpenTelemetry traces/metrics, correlation, and health checks. Use when calling external services or adding logging, tracing, metrics, or health endpoints to an ABC Corp C# API.
license: Proprietary
metadata:
  author: ABC Corp Backend Guild
  version: "1.0.0"
  owner: backend-guild@abc-corp.example
---

# ABC Corp Coding — C# API Resilience and Observability

## Part A — External HTTP clients and resilience

### HttpClient rules

- Always register clients with `IHttpClientFactory` / typed clients; **never** `new HttpClient()`.
- One typed client per external service with a base address, auth handler, and the standard
  resilience handler.
- Always accept and pass a `CancellationToken`; set an overall timeout.
- Never call external services while holding a DB transaction open.

```csharp
builder.Services.AddHttpClient<IInventoryClient, InventoryClient>(client =>
{
    client.BaseAddress = new Uri(config["Inventory:BaseUrl"]!);
    client.Timeout = TimeSpan.FromSeconds(10);
})
.AddHttpMessageHandler<CorrelationHandler>()
.AddStandardResilienceHandler();   // timeout, retry, circuit breaker, rate limiter
```

### Resilience policy

`AddStandardResilienceHandler()` gives you: timeout, retry with exponential backoff + jitter,
circuit breaker, and total request timeout.

- Retry only **idempotent** operations (GET, PUT, DELETE) or requests guarded by an idempotency
  key. **Never** blindly retry non-idempotent POSTs.
- Tune retry counts low (2–3); let the circuit breaker protect the dependency.
- Do not retry on 4xx client errors; retry on transient 5xx/network failures.
- Map exhausted retries/circuit-open to a typed `Error` → ProblemDetails (e.g. 503), not an
  unhandled exception.

### Idempotency

- For create/charge operations a client may retry, support an **`Idempotency-Key`** header.
- Store the key with the response (scoped to caller and endpoint); return the stored response on
  repeat.
- Validate the key; reject reuse with a different payload.

### Correlation and failure handling

- Propagate the trace/correlation id to upstream services (`traceparent`/correlation header).
- Distinguish transient (retryable) from permanent failures.
- Fail gracefully with ProblemDetails; never leak upstream internals.
- For non-critical enrichments, consider degrading rather than failing the whole request.
- Define the client port interface in `Application/Common`; implement it in
  `Infrastructure/External`; tests substitute the port with NSubstitute.

## Part B — Observability

### Structured logging (Serilog)

- JSON output in production, readable console in development.
- Log with message templates and named properties — never string concatenation.
- Log at appropriate levels; no `Debug`/`Trace` in production.
- Include the correlation/trace id in the log scope.
- **Never** log secrets, tokens, connection strings, or PII.

```csharp
builder.Host.UseSerilog((ctx, sp, cfg) => cfg
    .ReadFrom.Configuration(ctx.Configuration)
    .Enrich.FromLogContext()
    .WriteTo.Console(new CompactJsonFormatter()));
```

### OpenTelemetry

- Add tracing + metrics; instrument ASP.NET Core, `HttpClient`, and EF Core; export via OTLP to
  the corporate collector; set the service name.

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("abc-corp-orders"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddOtlpExporter())
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddOtlpExporter());
```

### Correlation

- Use the ambient `Activity` trace id (W3C `traceparent`) as the correlation id.
- Put the trace id into every ProblemDetails response and into logs.
- Propagate `traceparent` to upstream services.

### Health checks

- `/health/live` — process is alive (no dependency checks).
- `/health/ready` — dependencies (DB, critical services) are ready.
- Expose detailed output only internally; wire the readiness check to the container probe.

```csharp
builder.Services.AddHealthChecks()
    .AddNpgSql(config.GetConnectionString("Orders")!, tags: new[] { "ready" });

app.MapHealthChecks("/health/live", new() { Predicate = _ => false });
app.MapHealthChecks("/health/ready", new() { Predicate = r => r.Tags.Contains("ready") });
```

## Checklist

- [ ] Clients via `IHttpClientFactory`; base address + `AddStandardResilienceHandler()`.
- [ ] Timeouts set; `CancellationToken` passed; no external calls inside DB transactions.
- [ ] Retries only for idempotent/guarded operations; 4xx not retried.
- [ ] Serilog structured logs; JSON in production; no PII/secrets.
- [ ] OpenTelemetry tracing + metrics via OTLP; service name set.
- [ ] Correlation/trace id in logs, ProblemDetails, and upstream calls.
- [ ] `/health/live` and `/health/ready` wired to probes.
- [ ] No sensitive data in any telemetry.
