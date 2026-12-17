---
name: abc-corp-coding-csharp-api-endpoints
description: ABC Corp's standards for ASP.NET Core Minimal API endpoints in .NET 8 — routing groups, versioning, OpenAPI, the validation filter, the Result pattern, and RFC 7807 ProblemDetails error handling. Use when adding or changing endpoints, request/response DTOs, validation, or API error responses in an ABC Corp C# API.
license: Proprietary
metadata:
  author: ABC Corp Backend Guild
  version: "1.0.0"
  owner: backend-guild@abc-corp.example
---

# ABC Corp Coding — C# API Endpoints

Standards for Minimal API endpoints, request validation, and error responses.

## 1. Endpoints

- Endpoints are thin: bind → call handler → map `Result<T>` to HTTP. **No business logic.**
- Group related endpoints with `MapGroup`, route prefix, OpenAPI tag, and shared filters/auth.
- Use typed results (`Results<...>`) and `TypedResults`.
- Bind dedicated request DTOs and return response DTOs — never EF entities.
- Version every API: `/api/v1/...` via `Asp.Versioning`.
- Document each endpoint in OpenAPI (summary, request/response, status codes).
- No EF/`DbContext` used directly in the endpoint.

```csharp
public static class OrderEndpoints
{
    public static IEndpointRouteBuilder MapOrderEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/v1/orders")
            .WithTags("Orders")
            .RequireAuthorization("OrdersRead")
            .AddEndpointFilter<ValidationFilter>();

        group.MapGet("/{id:guid}", GetOrder).WithName("GetOrder");
        group.MapGet("/", ListOrders).WithName("ListOrders");
        group.MapPost("/", CreateOrder)
            .RequireAuthorization("OrdersWrite")
            .WithName("CreateOrder");

        return app;
    }

    private static async Task<Results<Ok<GetOrderResponse>, ProblemHttpResult>> GetOrder(
        Guid id, GetOrderHandler handler, CancellationToken ct)
    {
        var result = await handler.HandleAsync(new GetOrderQuery(id), ct);
        return result.IsSuccess
            ? TypedResults.Ok(result.Value)
            : TypedResults.Problem(result.Error.ToProblemDetails());
    }
}
```

### Endpoint checklist

- [ ] Route versioned under `/api/v1`.
- [ ] `WithTags`, `WithName`, and OpenAPI metadata present.
- [ ] Auth required unless explicitly public + rate-limited.
- [ ] Request DTO validated by a FluentValidation validator.
- [ ] Handler called; no EF/`DbContext` in the endpoint.
- [ ] `Result<T>` mapped to the correct HTTP status (200/201/204/4xx).
- [ ] `CancellationToken` passed through.
- [ ] Pagination on all list endpoints (`?page=&pageSize=` with a hard max).
- [ ] `201 Created` includes a `Location` header.

### Versioning

```csharp
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;
    options.ApiVersionReader = new UrlSegmentApiVersionReader();
});
```

## 2. Validation — FluentValidation

- One `AbstractValidator<TRequest>` per request DTO, in the same feature folder.
- Register validators in DI; run them through the shared `ValidationFilter` endpoint filter.
- Validators check shape/ranges/lengths/format and business-neutral rules only.
- Return `ValidationProblemDetails` (`400`) with field-keyed errors.
- Server validation is authoritative; client validation is convenience only.
- Validate every request DTO that enters the API.

```csharp
public sealed class CreateOrderValidator : AbstractValidator<CreateOrderRequest>
{
    public CreateOrderValidator()
    {
        RuleFor(x => x.CustomerId).NotEmpty();
        RuleFor(x => x.Items).NotEmpty();
        RuleForEach(x => x.Items).ChildRules(item =>
        {
            item.RuleFor(i => i.Sku).NotEmpty().MaximumLength(64);
            item.RuleFor(i => i.Quantity).GreaterThan(0);
        });
    }
}
```

```csharp
public sealed class ValidationFilter : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        foreach (var arg in context.Arguments)
        {
            if (arg is null) continue;
            var validator = context.HttpContext.RequestServices
                .GetService(typeof(IValidator<>).MakeGenericType(arg.GetType()));
            if (validator is null) continue;

            var result = await ((IValidator)validator).ValidateAsync(
                new ValidationContext<object>(arg), context.HttpContext.RequestAborted);
            if (!result.IsValid)
                return TypedResults.ValidationProblem(result.ToDictionary());
        }
        return await next(context);
    }
}
```

## 3. Result pattern

Handlers return `Result<T>` for **expected** outcomes instead of throwing:

```csharp
public readonly record struct Result<T>(bool IsSuccess, T? Value, Error? Error)
{
    public static Result<T> Ok(T value) => new(true, value, null);
    public static Result<T> Fail(Error error) => new(false, default, error);
}

public enum ErrorKind { NotFound, Conflict, Forbidden, Validation, BusinessRule }
public sealed record Error(ErrorKind Kind, string Code, string Message);
```

Endpoint maps `ErrorKind` to HTTP status:

| ErrorKind | HTTP |
| --- | --- |
| NotFound | 404 |
| Forbidden | 403 |
| Conflict | 409 |
| Validation | 400 |
| BusinessRule | 422 |

## 4. Errors — ProblemDetails (RFC 7807/9457)

- Configure `AddProblemDetails()` and `UseExceptionHandler()`.
- All errors carry `type`, `title`, `status`, `detail`, `instance`, and a `traceId`.
- Map domain/application exceptions in one place; unknown exceptions map to `500` with a generic
  message — **never** leak stack traces, SQL, or internal details.
- Status mapping: 400 validation, 401 unauthenticated, 403 forbidden, 404 missing, 409 conflict,
  422 business rule, 500 unexpected.
- Return `404` instead of `403` when revealing existence would leak another tenant's data.

```csharp
builder.Services.AddProblemDetails();
app.UseExceptionHandler();
```

```json
{
  "type": "https://errors.abc-corp.example/orders/insufficient-stock",
  "title": "Insufficient stock",
  "status": 422,
  "detail": "Order cannot be placed because SKU-123 has only 2 items left.",
  "instance": "/api/v1/orders",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}
```

- Do not use exceptions for normal control flow. Never swallow exceptions.
- Error `code` values are stable strings clients can rely on; messages are human-readable.
- One helper maps `Error`/exception → ProblemDetails so responses are consistent across endpoints.
