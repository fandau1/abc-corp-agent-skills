---
name: abc-corp-coding-csharp-api-data-access
description: ABC Corp's standards for EF Core 8 + PostgreSQL data access in .NET 8 APIs — DbContext, IEntityTypeConfiguration, migrations, read projections, AsNoTracking, concurrency tokens, transactions, and data-type conventions. Use when writing or reviewing EF Core entities/configurations, queries, migrations, or persistence logic in an ABC Corp C# API.
license: Proprietary
metadata:
  author: ABC Corp Backend Guild
  version: "1.0.0"
  owner: backend-guild@abc-corp.example
---

# ABC Corp Coding — C# API Data Access (EF Core + PostgreSQL)

## 1. DbContext and configurations

- One `DbContext` per service in `Infrastructure/Persistence` (`OrdersDbContext`).
- Configure entities with `IEntityTypeConfiguration<T>` in `Persistence/Configurations` — **never**
  mapping attributes on domain entities.
- Apply configurations in `OnModelCreating` via `ApplyConfigurationsFromAssembly`.
- Register with `AddDbContext<OrdersDbContext>(o => o.UseNpgsql(...))`.

```csharp
public sealed class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> b)
    {
        b.ToTable("orders");
        b.HasKey(x => x.Id);
        b.Property(x => x.CustomerName).HasMaxLength(200).IsRequired();
        b.Property(x => x.Total).HasPrecision(18, 2);
        b.Property(x => x.Status).HasConversion<string>().HasMaxLength(32);
        b.Property(x => x.Version).IsRowVersion();          // optimistic concurrency
        b.HasIndex(x => new { x.CustomerId, x.CreatedAtUtc });
    }
}
```

## 2. Migrations

- All schema changes via `dotnet ef migrations add <Name>` in `Infrastructure`, reviewed in PR.
- Migrations are **backward compatible**: expand (add), migrate, then contract (remove) across
  separate releases. Never drop/rename a column the running code still uses.
- Apply migrations as a **separate controlled deployment step** — not on every pod start without
  coordination.
- Review generated migrations for data-loss operations and indexes.

## 3. Reads

- Use `AsNoTracking()` for read-only queries.
- **Project directly to DTOs** with `.Select(...)`; do not load full entities to map them.
- Avoid `Include` unless you genuinely need the related graph; beware cartesian explosion.
- Beware **N+1**: prefer a single projection or split query; verify query counts in tests when in
  doubt.
- Paginate every collection query; apply a hard max page size and allow-listed sorting/filtering.

```csharp
var page = await db.Orders
    .AsNoTracking()
    .Where(o => o.CustomerId == customerId)
    .OrderByDescending(o => o.CreatedAtUtc)
    .Skip((request.Page - 1) * request.PageSize)
    .Take(request.PageSize)
    .Select(o => new OrderSummary(o.Id, o.CustomerName, o.Total, o.Status))
    .ToListAsync(ct);
```

## 4. Writes

- Load the aggregate (tracked), enforce domain invariants, call `SaveChangesAsync(ct)` once per
  request.
- Use explicit transactions only when one use case needs multiple saves.
- Keep transactions short; do not call external services while holding a transaction open.
- For bulk updates, consider `ExecuteUpdateAsync` / `ExecuteDeleteAsync`.

## 5. Concurrency

- Configure a concurrency token (`IsRowVersion()`).
- Catch `DbUpdateConcurrencyException` and map it to `409 Conflict` ProblemDetails.
- Never silently overwrite concurrent changes.

## 6. Data types and constraints

- Money: `decimal` with explicit precision/scale (e.g. `numeric(18,2)`).
- Timestamps: `DateTimeOffset` in UTC (use `TimeProvider.GetUtcNow()`).
- Enums stored as strings for readability/stability (`HasConversion<string>()`).
- Always set `IsRequired()` / `HasMaxLength()` to match DTO validation.
- Add indexes for new query patterns; review index bloat.

## 7. Raw SQL

- Avoid raw SQL. If unavoidable, use **parameterized** queries or `FromSqlInterpolated`.
- **Never** concatenate user input into SQL.
- Keep raw SQL in Infrastructure, never in Application/Domain.

## 8. Transactions and outbox

- For reliable side effects, persist an outbox row in the same transaction as the state change; a
  background worker publishes it. Never publish to a broker before the DB commit.

## Checklist

- [ ] Configurations in `IEntityTypeConfiguration<T>`, not attributes on entities.
- [ ] Migration reviewed; backward compatible; applied as a separate deploy step.
- [ ] Reads use `AsNoTracking()` + projection; no N+1.
- [ ] Writes call `SaveChangesAsync(ct)` once; short transactions.
- [ ] Concurrency token configured; `DbUpdateConcurrencyException` → 409.
- [ ] Precision, lengths, required, and indexes set.
- [ ] No string-built SQL; parameterized only.
