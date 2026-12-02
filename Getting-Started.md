# Getting Started

## Prerequisites

- .NET Framework 4.8 (required for libraries and tests)
- .NET 8.0 SDK (required for libraries and tests)
- .NET 10.0 SDK (required for libraries, tests and sample applications)

## Installation via NuGet

```bash
dotnet add package MermaidSharp
```

For Entity Framework Core integration:

```bash
dotnet add package MermaidSharp.EntityFrameworkCore
```

For AutoDiagram (reflection-based diagrams):

```bash
dotnet add package MermaidSharp.AutoDiagram
```

For PNG / SVG image export:

```bash
dotnet add package MermaidSharp.Rendering
```

## Build from Source

Clone the repository and restore/build the solution:

```bash
git clone https://github.com/IchiSamaFR/MermaidSharp.git
cd MermaidSharp
dotnet restore src/MermaidSharp.sln
dotnet build src/MermaidSharp.sln -c Release
```

## Running Tests

```bash
dotnet test src/MermaidSharp.sln -c Release
```

## Solution Structure

```
MermaidSharp/
├── src/
│   ├── MermaidSharp/                          # Core library
│   ├── MermaidSharp.AutoDiagram/              # AutoDiagram extension
│   ├── MermaidSharp.EntityFrameworkCore/      # EF6 / EF Core integration
│   ├── MermaidSharp.Rendering/                # PNG / SVG export
│   ├── Tests/
│   │   ├── MermaidSharp.Tests/
│   │   ├── MermaidSharp.AutoDiagram.Tests/
│   │   ├── MermaidSharp.EntityFrameworkCore.Tests/   # EF6 (.NET Framework 4.8) and EF Core tests
│   │   └── MermaidSharp.Rendering.Tests/
│   ├── Samples/
│   │   ├── MermaidSharp.Samples/              # Shared diagram catalog
│   │   ├── MermaidSharp.MVCWeb/               # Sample MVC app
│   │   └── MermaidSharp.BlazorApp/            # Sample Blazor WebAssembly app
│   ├── Directory.Build.props
│   ├── Directory.Packages.props               # Central NuGet package versions
│   └── MermaidSharp.sln
├── CHANGELOG.md
└── README.md
```

Libraries target .NET Framework 4.8, .NET 8.0 and .NET 10.0; samples target .NET 10.0.

## Next Steps

- [Features](./Features) — Discover all supported diagram types.
- [Basic Usage](./Basic-Usage) — See examples for each diagram type.
- [EntityFramework Integration](./EntityFramework-Integration) — Generate ERDs automatically from your `DbContext`.
- [Rendering](./Rendering) — Export diagrams to PNG / SVG images.
