# Sample Projects

MermaidSharp includes two sample applications demonstrating real-world usage of the library.

## MermaidSharp.MVCWeb

An ASP.NET Core MVC web application (.NET 9) demonstrating how to integrate MermaidSharp in a server-side web application.

**Location**: `src/MermaidSharp.MVCWeb`

### Running the MVC Sample

```bash
cd src/MermaidSharp.MVCWeb
dotnet run
```

---

## MermaidSharp.BlazorApp

A Blazor WebAssembly application (.NET 9) demonstrating how to use MermaidSharp in a client-side Blazor app and render diagrams with `mermaid.js`.

**Location**: `src/MermaidSharp.BlazorApp`

### Running the Blazor Sample

```bash
cd src/MermaidSharp.BlazorApp
dotnet run
```

### Blazor WebAssembly Integration Pattern

In a Blazor WebAssembly app, generate the diagram string with MermaidSharp and render it using `mermaid.js` via JavaScript interop:

```razor
@inject IJSRuntime JS

<pre class="mermaid">@diagramCode</pre>

@code {
    private string diagramCode = string.Empty;

    protected override async Task OnAfterRenderAsync(bool firstRender)
    {
        if (firstRender)
        {
            await JS.InvokeVoidAsync("mermaid.initialize", new { startOnLoad = true });
            await JS.InvokeVoidAsync("mermaid.run");
        }
    }
}
```

Include the `mermaid.js` CDN script in your `wwwroot/index.html`:

```html
<script type="module">
    import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.esm.min.mjs';
    mermaid.initialize({ startOnLoad: false });
    window.mermaid = mermaid;
</script>
```
