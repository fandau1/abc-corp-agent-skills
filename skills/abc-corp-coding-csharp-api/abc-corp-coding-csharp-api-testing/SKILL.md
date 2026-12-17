---
name: abc-corp-coding-csharp-api-testing
description: ABC Corp's testing standards for .NET 8 APIs — xUnit, WebApplicationFactory, Testcontainers PostgreSQL, NSubstitute, a 70% coverage floor, and meaningful-test rules. Use when writing or reviewing unit or integration tests for an ABC Corp C# API.
license: Proprietary
metadata:
  author: ABC Corp Backend Guild
  version: "1.0.0"
  owner: backend-guild@abc-corp.example
---

# ABC Corp Coding — C# API Testing (xUnit)

Stack: **xUnit** + **WebApplicationFactory<Program>** + **Testcontainers (PostgreSQL)** +
**NSubstitute**. No FluentAssertions or Moq (licensing) — use built-in assertions and
NSubstitute.

## Policy

- **Coverage minimum 70%** on Application/Domain (line + branch), enforced in CI via `coverlet`.
  It is a floor, not a goal.
- **Meaningful tests only**: one behavior per test; cover happy path plus validation, error, and
  edge states; assert observable behavior and HTTP contracts, not internals.
- Every bug fix ships a regression test; every new behavior ships a focused test.
- Do not test framework/library code or generated migrations line-by-line.
- Tests are deterministic: reset the database per test, no ordering dependency, no sleeps.

## Test types

- **Unit tests** — domain logic and handlers in isolation (ports substituted with NSubstitute).
- **Integration tests** — endpoints, EF Core queries, migrations, and serialization through
  `WebApplicationFactory<Program>` with a real PostgreSQL via Testcontainers.

Prefer integration tests for anything that touches the database; avoid mocking EF Core.

## Integration test fixture

```csharp
public sealed class ApiFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    private readonly PostgreSqlContainer _db = new PostgreSqlBuilder().Build();

    public async Task InitializeAsync() => await _db.StartAsync();

    protected override void ConfigureWebHost(IWebHostBuilder builder) =>
        builder.UseSetting("ConnectionStrings:Orders", _db.GetConnectionString());

    public new async Task DisposeAsync()
    {
        await base.DisposeAsync();
        await _db.DisposeAsync();
    }
}
```

Run EF migrations against the container on startup; reset data between tests (Respawn or a
transaction rollback).

## Endpoint test

```csharp
[Fact]
public async Task CreateOrder_returns_201_with_location()
{
    await using var factory = new ApiFactory();
    await factory.InitializeAsync();
    using var client = factory.CreateAuthenticatedClient("OrdersWrite");

    var response = await client.PostAsJsonAsync("/api/v1/orders",
        new CreateOrderRequest(CustomerId: Guid.NewGuid(), Items: [new("SKU-1", 2)]));

    Assert.Equal(HttpStatusCode.Created, response.StatusCode);
    Assert.NotNull(response.Headers.Location);
}
```

## Contract assertions

Test the contract, not just the status:

- `400` returns `ValidationProblemDetails` with field keys.
- `404`/`403` return ProblemDetails with no leaked internals.
- `409` on concurrency/duplicate.
- Auth failures: missing token → `401`, missing policy → `403`.
- Response body serialization uses the agreed JSON shape (camelCase, ProblemDetails fields).

## Handler unit test

```csharp
[Fact]
public async Task CreateOrder_rejects_empty_cart()
{
    var repo = Substitute.For<IOrderRepository>();
    var handler = new CreateOrderHandler(repo, TimeProvider.System);

    var result = await handler.HandleAsync(
        new CreateOrderRequest(Guid.NewGuid(), []), CancellationToken.None);

    Assert.False(result.IsSuccess);
    Assert.Equal(ErrorKind.Validation, result.Error!.Kind);
}
```

## Coverage

```xml
<!-- in the test csproj -->
<PackageReference Include="coverlet.collector" />
```

CI: `dotnet test --collect:"XPlat Code Coverage"` with a threshold check on Application/Domain
(threshold 70). Do not chase coverage with trivial assertions.

## Checklist

- [ ] Integration tests cover the new/changed endpoints end-to-end against PostgreSQL.
- [ ] Validation, error, and edge states are tested.
- [ ] Concurrency conflict path tested where relevant.
- [ ] Auth failures tested for protected endpoints.
- [ ] No mocks of EF Core; ports substituted with NSubstitute when isolating.
- [ ] Coverage ≥ 70% on Application/Domain; CI green.
