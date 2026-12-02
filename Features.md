# Features

## Flowcharts

- **Directions**: LR (Left-Right), TD/TB (Top-Down/Top-Bottom), BT (Bottom-Top), RL (Right-Left)
- **Node Shapes**: Rectangle, Rounded, Stadium, Cylinder, Circle, Rhombus, Hexagon, Parallelogram, Trapezoid, TrapezoidAlt, Subroutine
- **Link Types**: Normal (--), Dotted (-.), Thick (==), Invisible (~~~)
- **Arrow Types**: Normal (>), Circle (o), Cross (x), Open (>)
- **Advanced Features**: CSS Classes, Click Actions, Bidirectional Links, Link Styling
- **Subgraphs**: Nested grouping with custom directions

## Entity Relationship Diagrams

- **Entities**: Define entities with columns including data types, keys (PK, FK, PK/FK), and comments
- **Relationships**: Support for relationship cardinality (Zero or One, One or More, Zero or More, Only One)
- **Column Types**: Support for all common data types and key constraints, including sized types such as `varchar(50)` or `decimal(10,2)`

## Class Diagrams

- **Classes**: Define classes with properties and methods
- **Visibility**: Public (+), Private (-), Protected (#), Internal (~)
- **Relationships**: Inheritance, Composition, Aggregation, Association, Dependency, Realization
- **Namespaces**: Organize classes within namespaces
- **Methods**: Support for parameters and return types

## Git Graphs

- **Branches**: Create and manage multiple branches
- **Commits**: Add commits with optional identifiers and tags
- **Merges**: Merge branches with optional tag annotations
- **Checkouts**: Switch between branches
- **Configuration**: Customize main branch name and diagram appearance

## Pie Charts

- **Title**: Optional title displayed above the chart
- **ShowData**: Optionally display actual data values next to the legend labels
- **Slices**: Define slices with a label, a positive numeric value, and an optional CSS color
- **Configuration**: Customize label text position (0.0–1.0) and visual theme

## Quadrant Charts

- **Axis Labels**: Set custom labels for X and Y axes (left, right, top, bottom)
- **Quadrant Labels**: Name each quadrant individually
- **Data Points**: Place points with custom labels, coordinates, colors, and sizes
- **Configuration**: Customize chart appearance and quadrant meaning

## XY Charts

- **Title and Axis Labels**: Optional title and labels for X and Y axes
- **Series Types**: Line, Bar, Scatter
- **Data Points**: Define data points for each series with X and Y values
- **Configuration**: Customize axis scaling, grid lines, and visual theme
- **Multiple Series**: Support for multiple series of different types in the same chart

## Image Export (MermaidSharp.Rendering)

- **Formats**: PNG and SVG, to a file, a stream, or in memory
- **Native rendering**: No browser, Node.js or network access (MSAGL + SkiaSharp)
- **Supported diagrams**: Entity relationship diagrams and class diagrams
- **Customization**: Scale, padding, font and colors through `RenderOptions` / `RenderTheme`

See [Rendering](./Rendering) for details.
