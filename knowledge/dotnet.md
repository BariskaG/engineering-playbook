# Modern .NET Index

> **Purpose**: Map of the modern .NET ecosystem and C# development.
> **Last Updated**: 2023-10-27
> **Maintained By**: Owner

## Purpose
To maintain mastery over the evolving .NET ecosystem and facilitate the modernization of legacy enterprise systems.

## Key Concepts
- **Runtime & SDK**: .NET 8+, Cross-platform development, Performance improvements.
- **Web Development**: ASP.NET Core, Minimal APIs, Blazor (Server/Wasm).
- **Data Access**: EF Core, Dapper, Performance tuning (NoTracking, Interceptors).
- **Concurrency**: Async/Await, Task Parallel Library (TPL), Channels.
- **Security**: JWT, OAuth2, OpenID Connect, Data Protection API.

## Related Technologies
- **Frameworks**: MAUI (Cross-platform), Orleans (Virtual Actors).
- **Tooling**: dotnet CLI, NuGet, BenchmarkDotNet, Roslyn Analyzers.
- **Modernization**: Upgrade Assistant, gRPC (as WCF replacement).

## Learning Order
1.  Master C# 12+ language features (Records, Primary Constructors).
2.  Deep dive into ASP.NET Core 8+ Minimal APIs and Middleware.
3.  Optimize EF Core 8+ for enterprise scale.
4.  Implement advanced testing patterns (NetArchTest, WebApplicationFactory).

## Recommended Official Documentation
- [.NET Documentation](https://learn.microsoft.com/en-us/dotnet/)
- [ASP.NET Core Docs](https://learn.microsoft.com/en-us/aspnet/core/)
- [Entity Framework Core Docs](https://learn.microsoft.com/en-us/ef/core/)

## Notes
- Transitioning away from WCF: Use gRPC for high-performance internal communication and REST/OpenAPI for external integrations.
- Always use Nullable Reference Types and strict Roslyn analysis.
