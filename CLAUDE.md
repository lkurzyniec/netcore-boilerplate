# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A .NET 10 Web API boilerplate. It mixes different approaches on purpose: services next to repositories, MVC controllers next to a minimal-API module, EF Core next to Dapper. When you add code, match the style of the area you are in. Do not unify the approaches.

## Commands

The solution file is `HappyCode.NetCoreBoilerplate.slnx`. `global.json` makes `dotnet test` use **Microsoft.Testing.Platform (MTP)**, so filters use MTP/xUnit v3 syntax (`--filter-*`), not VSTest `--filter`.

```bash
dotnet build ./HappyCode.NetCoreBoilerplate.slnx
dotnet run --project src/HappyCode.NetCoreBoilerplate.Api    # http://localhost:5000, docs at /api-doc, health at /healthz/ready

# Tests (same as CI)
dotnet test --project ./test/HappyCode.NetCoreBoilerplate.ArchitecturalTests
dotnet test --filter-namespace "*UnitTests*"
dotnet test --filter-namespace "*IntegrationTests*"

# A single class or test
dotnet test --project ./test/HappyCode.NetCoreBoilerplate.Core.UnitTests --filter-class "*CarServiceTests"
dotnet test --project ./test/HappyCode.NetCoreBoilerplate.Core.UnitTests --filter-method "*CarServiceTests.MethodName"

docker compose up        # MySQL 8 + MSSQL 2022 + API; needs LF line endings
```

DB migrations (DbUp, MSSQL): run `dotnet run` in `src/HappyCode.NetCoreBoilerplate.Db` while docker compose is up.

## Build configuration

- Central Package Management: package versions live only in `Directory.Packages.props`. A `PackageReference` in a csproj has no `Version` attribute.
- `Directory.Build.props` sets the target framework, LangVersion, ImplicitUsings and NuGet audit (`all`) for every project. It also applies `HappyCode.NetCoreBoilerplate.ruleset` (CA2016 is an error). `Microsoft.VisualStudio.Threading.Analyzers` is added to every project as a global package reference.
- Follow `.editorconfig`: 4-space indent in `.cs` files, `_camelCase` private fields, `System` usings first.

## Architecture

- **Api** (`src/...Api`) is the host. It references Core and BooksModule. `Program.cs` builds the app and calls the `virtual` methods of `Startup.ConfigureServices` and `Startup.Configure`. Integration tests subclass `Startup` (`TestStartup`) to replace the databases with EF InMemory and to plug in fakes, so registrations you add to `Startup` may also need handling in `TestStartup`.
- **Core** (`src/...Core`) holds the domain for Employees and Cars. `EmployeesContext` targets MySQL with a repository (`EmployeeRepository`). `CarsContext` targets MSSQL with a service (`CarService`). Everything is registered through `CoreRegistrations.AddCoreComponents`. Core must not reference ASP.NET Core; the architectural tests enforce this.
- **BooksModule** (`src/...BooksModule`) is a self-contained modular-monolith module made of vertical slices under `Features/<Feature>/` (`Endpoint.cs` plus `Query.cs`/`Command.cs`). It uses minimal APIs, `TypedResults` and Dapper over SQLite. Its schema is created by `DbInitializer`. The Api wires it with `AddBooksModule`, `MapBooksModule` and `InitBooksModule` from `BooksModuleConfigurations.cs`. It does not reference Core.
- **Db** (`src/...Db`) is a DbUp console migrator. It runs `.sql` scripts and `.cs` scripts (`Scripts/Sql`, `Scripts/Code`) against MSSQL.

Cross-cutting concerns:
- **Feature flags** (Microsoft.FeatureManagement): flag names are in `Core/FeatureFlags.cs`. Controllers are gated with `[FeatureGate]`. `DockerCompose` is `false` in `appsettings.json`, which turns off the Employees and Cars endpoints and the DB health checks when the app runs standalone or in plain docker. OpenAPI transformers mark disabled endpoints as deprecated and then remove them.
- **Auth** uses a custom API key, not ASP.NET authentication. The request header is `Authorization: ApiKey <key>`. It is checked by `ApiKeyAuthorizationFilter` (MVC) and by `BooksModule/Infrastructure/AuthFilter` (endpoint filter).
- **OpenAPI**: `Microsoft.AspNetCore.OpenApi` with Scalar at `/api-doc`. Swashbuckle is not used.
- **Logging**: Serilog, configured in `Infrastructure/Configurations/SerilogConfigurator.cs`.

## Tests

- Stack: xUnit v3, AwesomeAssertions, Moq + Moq.AutoMock, AutoFixture, MockQueryable, and Verify/Verify.Http for snapshots. Committed `*.verified.*` files are expected outputs.
- `Api.IntegrationTests` use TestHost (`TestServerClientFixture` + `TestStartup`) with EF InMemory, seeded by `Infrastructure/DataSeeders`. (The README still calls these "DataFeeders".)
- `BooksModule.IntegrationTests` use TestHost with a temporary SQLite file.
- `ArchitecturalTests` (NetArchTest) enforce these conventions: controllers inherit `ApiControllerBase` and end with `Controller`; repositories end with `Repository` and do not depend on services; Core does not use ASP.NET Core.
- Pass `TestContext.Current.CancellationToken` to async calls in tests.
