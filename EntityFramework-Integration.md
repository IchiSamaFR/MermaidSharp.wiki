# EntityFramework Integration

MermaidSharp provides the **MermaidSharp.EntityFrameworkCore** package to generate entity relationship diagrams automatically from a `DbContext`.

It supports both:
- **Entity Framework 6** (.NET Framework 4.8)
- **Entity Framework Core** (.NET 8+)

## Installation

```bash
dotnet add package MermaidSharp.EntityFrameworkCore
```

## Basic Usage

Call the `ToMermaidEntityDiagram()` extension method on any `DbContext` instance:

```csharp
using MermaidSharp.EntityFrameworkCore;

var diagram = myDbContext.ToMermaidEntityDiagram();
string result = diagram.CalculateDiagram();
```

## Customization with `EntityRelationshipDiagramOptions`

Pass an `EntityRelationshipDiagramOptions` instance to control what is included in the diagram:

```csharp
var options = new EntityRelationshipDiagramOptions
{
    // Include entity columns (default: true)
    IncludeColumns = true,
    // Show PK/FK/UK annotations (default: true)
    IncludeColumnKeyTypes = true,
    // Show column comments (default: true)
    IncludeColumnComments = true,
    // Show relationships between entities (default: true)
    IncludeLinks = true,
    // Show foreign key name on links (default: true)
    IncludeLinkLabels = true,
    // Append delete behavior to link labels (default: true)
    IncludeLinkDeleteBehaviors = true,
    // Only show PK and FK columns
    FilterColumnByKeyTypes = RelationConstraintType.PrimaryKey | RelationConstraintType.ForeignKey,
    // Show database column types instead of CLR types (EF Core only, default: false)
    UseDatabaseColumnTypes = true
};
var diagram = myDbContext.ToMermaidEntityDiagram(options);
string result = diagram.CalculateDiagram();
```

## Database Column Types (EF Core)

By default, columns show their CLR type name (`String`, `Int32`, `Decimal`...). Set `UseDatabaseColumnTypes = true` to show the real column types of the database provider that built the model instead:

```csharp
var options = new EntityRelationshipDiagramOptions
{
    UseDatabaseColumnTypes = true
};
var diagram = myDbContext.ToMermaidEntityDiagram(options);
```

This option is generic: it works with **any relational EF Core provider** (SQL Server, MySQL, PostgreSQL, Oracle, SQLite...) without any provider-specific MermaidSharp package.

| Provider | `int` | `string` (max 50) | `decimal` (10,2) | `bool` | `DateTime` |
|---|---|---|---|---|---|
| SQL Server | `int` | `nvarchar(50)` | `decimal(10,2)` | `bit` | `datetime2` |
| MySQL | `int` | `varchar(50)` | `decimal(10,2)` | `tinyint(1)` | `datetime(6)` |
| PostgreSQL | `integer` | `character_varying(50)` | `numeric(10,2)` | `boolean` | `timestamp_with_time_zone` |
| Oracle | `NUMBER(10)` | `NVARCHAR2(50)` | `DECIMAL(10,2)` | `BOOLEAN` | `TIMESTAMP(7)` |
| SQLite | `INTEGER` | `TEXT` | `TEXT` | `INTEGER` | `TEXT` |

Rules applied to the column type:

- **Size and precision are kept**: `HasMaxLength` / `HasPrecision` facets give `varchar(50)`, `decimal(10,2)`, etc.
- **`HasColumnType` wins** over the provider mapping.
- **Mermaid-compatible output**: character set and collation clauses are removed, spaces are replaced by underscores (`character varying` → `character_varying`), and characters Mermaid does not accept are stripped.
- **MySQL `enum` / `set`**: the quoted value list is removed (`enum('a','b')` → `enum`).
- **Non-relational models** (e.g. the in-memory provider) keep their CLR type name.

> **Note:** Types with a scale such as `decimal(10,2)` contain a comma, which requires **Mermaid 11.17 or later** to be rendered.

> **Note:** This option is only available on .NET 8.0 and later (EF Core). With Entity Framework 6, columns always show their CLR type.

## What is Generated Automatically

| Feature | Description |
|---|---|
| **Entities** | One node per non-owned entity type, ordered alphabetically |
| **Columns** | Properties with their CLR type name (or database column type with `UseDatabaseColumnTypes`), PK/FK/UK annotation, and optional comment |
| **Owned entities** | Owned entity properties are inlined into the parent entity (EF Core only) |
| **Relationships** | Foreign key links with cardinality automatically inferred from `IsRequired` and `IsUnique` |
| **Delete behaviors** | Cascade, Restrict, etc. appended to the link label (see below) |

## Delete Behaviors

With `IncludeLinkDeleteBehaviors = true`, the delete behavior of each foreign key is appended to the link label.

- **EF Core**: the configured `DeleteBehavior` is written as is (`Cascade`, `Restrict`, `SetNull`, `NoAction`, `ClientSetNull`...).
- **Entity Framework 6**: EF6 only knows two actions, so the link shows `Cascade` when cascade delete is enabled on the relationship, and `NoAction` otherwise.

## Export as an Image

Combine with [MermaidSharp.Rendering](./Rendering) to export the diagram as a PNG or SVG image without a browser:

```csharp
using MermaidSharp.Rendering;

myDbContext.ToMermaidEntityDiagram(options).SavePng("database.png");
```
