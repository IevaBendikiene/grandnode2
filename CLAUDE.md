# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

GrandNode2 is an open-source e-commerce platform built on ASP.NET Core 10.0 and MongoDB. It supports multi-store, multi-vendor, multi-tenant, multi-language, and multi-currency scenarios.

## Prerequisites

- .NET SDK 10.0.100 (see `global.json`)
- MongoDB 4.0+
- Node.js (for Vue frontend in `src/Web/Grand.Web/vueapp/`)
- .NET Aspire workload: `dotnet workload install aspire`

## Commands

### Build

```bash
# Full solution build (required before running)
dotnet build GrandNode.sln

# Build the main web app for release
dotnet build src/Web/Grand.Web --configuration Release

# Build a specific plugin (plugins must be built separately)
dotnet build src/Plugins/Payments.StripeCheckout
```

### Run

```bash
# Start the main storefront (requires MongoDB running on localhost:27017)
dotnet run --project src/Web/Grand.Web

# Using .NET Aspire orchestration (starts MongoDB + app together)
dotnet run --project src/Aspire/Aspire.AppHost
```

### Tests

```bash
# Run all tests
dotnet test GrandNode.sln

# Run a single test project
dotnet test src/Tests/Grand.Business.Catalog.Tests/Grand.Business.Catalog.Tests.csproj

# Run a specific test by name
dotnet test src/Tests/Grand.Business.Catalog.Tests/Grand.Business.Catalog.Tests.csproj --filter "FullyQualifiedName~MyTestName"
```

Test projects mirror Business layer modules and live in `src/Tests/`.

### Frontend (Vue 2)

```bash
cd src/Web/Grand.Web/vueapp
npm install
npm run serve    # dev server
npm run build    # production build
npm run lint
```

## Architecture

The codebase is organized into five layers, each in `src/`:

### Core (`src/Core/`)
Foundation with no business logic. Key projects:
- **Grand.Domain** — MongoDB entity models (e.g., `Customer`, `Product`, `Order`)
- **Grand.Data** — MongoDB repository abstractions and data access
- **Grand.Infrastructure** — DI bootstrap (`IStartupApplication`), caching (`ICacheBase`), event publishing (`EntityInserted<T>` / `EntityUpdated<T>` / `EntityDeleted<T>`), plugin loading, AutoMapper configuration, migrations
- **Grand.SharedKernel** — Value types, result types, shared utilities

### Business (`src/Business/`)
Domain logic split into focused modules. Each module follows the pattern:
- **Grand.Business.Core** — Interfaces only (e.g., `ICatalogService`, `ICustomerManagerService`)
- **Grand.Business.\*** — Implementations (Authentication, Catalog, Checkout, Cms, Common, Customers, Marketing, Messages, Storage)

Business services never reference Web projects. They depend only on Core and Domain.

### Web (`src/Web/`)
- **Grand.Web** — Main customer-facing storefront (Razor + Vue 2 SPA components)
- **Grand.Web.Admin** — Admin panel (Razor MVC)
- **Grand.Web.Vendor** — Vendor portal
- **Grand.Web.Store** — Newer store frontend (Razor component library)
- **Grand.Web.Common** — Shared web utilities: filters, middleware, authentication startup, base controllers
- **Grand.Web.AdminShared** — Shared admin resources

### Modules (`src/Modules/`)
Self-contained vertical slices that extend the platform:
- **Grand.Module.Api** — REST API (JWT auth, `TokenController`, versioned endpoints)
- **Grand.Module.Installer** — Installation wizard
- **Grand.Module.Migration** — Database schema migrations
- **Grand.Module.ScheduledTasks** — Background job infrastructure

### Plugins (`src/Plugins/`)
16 optional plugins for payments (Stripe, BrainTree, CashOnDelivery), shipping (ByWeight, FixedRate, ShippingPoint), tax, authentication (Facebook, Google), widgets, and themes. Each implements `IPlugin` and is discovered via `PluginInfoAttribute`.

## Key Patterns

**Dependency injection startup**: Classes implementing `IStartupApplication` are auto-discovered and registered at app startup. Use this to register services in new modules.

**Event-driven cache invalidation**: Services publish `EntityInserted<T>`, `EntityUpdated<T>`, `EntityDeleted<T>` via `IMediator`. Cache keys are defined in `src/Core/Grand.Infrastructure/Caching/Constants/`.

**Request context**: `IWorkContext` provides the current customer and language; `IStoreContext` provides the current store. Both are request-scoped and injected where store/customer context is needed.

**Plugin architecture**: Plugins live in `src/Plugins/`, implement `IPlugin`, and declare `[PluginInfo]`. They are built as separate projects and copied to the output's `Plugins/` folder at build time.

**AutoMapper**: All model-to-entity and entity-to-model mappings are defined in classes implementing `IAutoMapperProfile`, discovered automatically.

**Authentication**: Three schemes coexist — cookie sessions (storefront), JWT Bearer for Backend API (`BackendAPIConfig`), and JWT Bearer for Frontend API (`FrontendAPIConfig`). External OAuth and 2FA are plugin-based via `IExternalAuthenticationProvider` and `ITwoFactorAuthenticationService`.

**Caching**: `ICacheBase` (memory) or Redis (`RedisMessageCacheManager`) for distributed setups. Cache invalidation propagates via `IMessageBus`.

## CI/CD

The main pipeline (`.github/workflows/grandnode.yml`) triggers on push to `develop`, builds the full solution, runs all 17 test projects, and deploys to Azure Web App `grandnode-dev`. Tests require MongoDB — the pipeline spins up a MongoDB Docker container before running them.
