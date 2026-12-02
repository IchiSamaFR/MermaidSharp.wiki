# Rendering (PNG / SVG export)

`MermaidSharp.Rendering` is a .NET extension for MermaidSharp that exports diagrams to **PNG** and **SVG** images natively — no browser, Node.js or network access required.

The rendering is done entirely in .NET:

- [Microsoft Automatic Graph Layout (MSAGL)](https://github.com/microsoft/automatic-graph-layout) computes the node positions and link routes;
- [SkiaSharp](https://github.com/mono/SkiaSharp) draws the image.

> **Targets:** .NET Framework 4.8, .NET 8.0 and .NET 10.0

---

## Table of Contents

- [Installation](#installation)
- [Supported Diagrams](#supported-diagrams)
- [Basic Usage](#basic-usage)
- [Options](#options)
  - [`RenderOptions`](#renderoptions)
  - [`RenderTheme`](#rendertheme)
- [Platform Notes](#platform-notes)
- [Limitations](#limitations)

---

## Installation

```bash
dotnet add package MermaidSharp.Rendering
```

---

## Supported Diagrams

| Diagram | PNG / SVG export |
|---|---|
| `EntityRelationshipDiagram` | Yes |
| `ClassDiagram` | Yes |
| Other diagram types | Not yet |

---

## Basic Usage

All methods are extension methods on `EntityRelationshipDiagram` and `ClassDiagram`, in the `MermaidSharp.Rendering` namespace.

```csharp
using MermaidSharp.Rendering;

// Save to a file (an existing file is replaced)
diagram.SavePng("diagram.png");
diagram.SaveSvg("diagram.svg");

// Get the image in memory
byte[] png = diagram.ToPng();
string svg = diagram.ToSvg();

// Write to a stream (e.g. an HTTP response)
diagram.WritePng(stream);
diagram.WriteSvg(stream);
```

| Method | Returns | Description |
|---|---|---|
| `ToPng(options)` | `byte[]` | Renders the diagram as a PNG image. |
| `WritePng(stream, options)` | `void` | Writes the PNG image to a writable stream. |
| `SavePng(path, options)` | `void` | Saves the PNG image to a file. |
| `ToSvg(options)` | `string` | Renders the diagram as an SVG document. |
| `WriteSvg(stream, options)` | `void` | Writes the SVG document to a writable stream. |
| `SaveSvg(path, options)` | `void` | Saves the SVG document to a file. |

The `options` parameter is optional; default settings are used when it is `null`.

### Combined with EntityFramework

```csharp
using MermaidSharp.EntityFrameworkCore;
using MermaidSharp.Rendering;

myDbContext.ToMermaidEntityDiagram().SavePng("database.png");
```

### Combined with AutoDiagram

```csharp
using MermaidSharp.AutoDiagram.Diagrams;
using MermaidSharp.Rendering;

typeof(MyClass).Assembly.ToMermaidClassDiagram().SaveSvg("classes.svg");
```

---

## Options

### `RenderOptions`

```csharp
using MermaidSharp.Rendering;
using MermaidSharp.Rendering.Options;

var options = new RenderOptions
{
    Scale = 1,                 // Pixel density of the PNG image (2 by default)
    Padding = 30,              // Margin around the diagram, in logical pixels
    FontFamily = "Segoe UI",   // A default system font is used when the font is not installed
    FontSize = 13,
    Theme = new RenderTheme
    {
        NodeFillColor = "#E3F2FD",
        NodeBorderColor = "#1E88E5"
    }
};

diagram.SavePng("diagram.png", options);
```

| Property | Type | Default | Description |
|---|---|---|---|
| `Scale` | `float` | `2` | Pixel density factor applied to PNG images. A value of 2 doubles the width and height. |
| `Padding` | `float` | `20` | Margin, in logical pixels, around the diagram. |
| `FontFamily` | `string` | `"Trebuchet MS"` | Font family used for the text (Mermaid default). A system default font is used when it is not installed. |
| `FontSize` | `float` | `14` | Font size, in logical pixels. |
| `Theme` | `RenderTheme` | Mermaid default theme | Colors used to draw the diagram. |

### `RenderTheme`

Colors are hexadecimal strings such as `#RRGGBB`. The default values reproduce the Mermaid default theme.

| Property | Default | Description |
|---|---|---|
| `BackgroundColor` | `#FFFFFF` | Image background. |
| `NodeFillColor` | `#ECECFF` | Fill of node boxes and entity headers. |
| `NodeBorderColor` | `#9370DB` | Border of node boxes. |
| `RowOddFillColor` | `#FFFFFF` | Fill of odd attribute rows (ER diagrams). |
| `RowEvenFillColor` | `#F2F2F2` | Fill of even attribute rows (ER diagrams). |
| `LineColor` | `#333333` | Links and markers. |
| `TextColor` | `#333333` | Text. |
| `LabelBackgroundColor` | `#E8E8E8` | Background behind link labels. |
| `GroupFillColor` | `#FFFFDE` | Fill of groups such as class diagram namespaces. |
| `GroupBorderColor` | `#AAAA33` | Border of groups such as class diagram namespaces. |

---

## Platform Notes

- **Windows and macOS**: SkiaSharp ships its native libraries, nothing else to install.
- **Linux and Docker**: the package references `SkiaSharp.NativeAssets.Linux.NoDependencies`. Install at least one font (for example the `fonts-dejavu-core` package), otherwise the text cannot be drawn.

```dockerfile
RUN apt-get update && apt-get install -y fonts-dejavu-core
```

---

## Limitations

- The image follows the colors of the Mermaid default theme, but it is drawn by MermaidSharp: it is **close to, but not a pixel-perfect copy of**, the mermaid.js output.
- The Mermaid configuration of the diagram (theme, layout options) is **not** applied to the image; use `RenderOptions` instead.
- Only entity relationship diagrams and class diagrams are supported for now.

---

## See Also

- [EntityFramework Integration](./EntityFramework-Integration)
- [AutoDiagram Integration](./AutoDiagram-Integration)
- [Features](./Features)
