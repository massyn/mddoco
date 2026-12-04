# Charts and diagrams

For anyone adding charts or diagrams to a document. There are three kinds, each written as a fenced code block.

| Kind | Fence | Drawn | Needs |
|---|---|---|---|
| Chart | `graph` | At build time, to static SVG | Nothing extra |
| Mermaid diagram | `mermaid` | In the browser, with Mermaid.js from a CDN | A network connection when viewed |
| D2 diagram | `d2` | At build time, to inline SVG | The `d2` command-line tool |

Use a `graph` for numbers, `d2` or `mermaid` for structure and flow, and a table when exact values matter. Choose `d2` when layout quality or PDF output matters and the `d2` tool is available, and `mermaid` when no extra tool should be needed.

## Graph charts

Use a `graph` fenced block with a JSON payload. The only required field is `data`. This chart is drawn by that block:

```graph
{
  "title": "Sales vs Target",
  "show_legend": true,
  "data": {
    "x": ["Jan", "Feb", "Mar", "Apr", "May"],
    "Sales": [85, 92, 78, 96, 110],
    "Target": [90, 90, 90, 90, 90]
  },
  "series": [
    { "label": "Sales", "type": "bar", "colour": "#3498db" },
    { "label": "Target", "type": "line", "colour": "#e74c3c", "marker": false }
  ]
}
```

The smallest chart needs only `data`. Series are inferred from the data keys (everything except `x`), and each defaults to a line chart coloured from a built-in palette:

````markdown
```graph
{
  "data": {
    "x": ["Jan", "Feb", "Mar"],
    "Sales": [100, 150, 120]
  }
}
```
````

### Chart fields

| Field | Required | Default | Description |
|---|---|---|---|
| `data.x` | yes | | Category labels |
| `data.<name>` | yes | | Values for each series, one key per series |
| `title` | no | none | Chart title |
| `orientation` | no | `vertical` | `vertical` or `horizontal` |
| `show_legend` | no | `true` | Show the legend |
| `width_px` | no | `640` | Width in pixels |
| `height_px` | no | `480` | Height in pixels |
| `min`, `max` | no | | Axis bounds |
| `series` | no | automatic | Override the series definitions |

### Series fields

All are optional when the series is generated automatically.

| Field | Default | Description |
|---|---|---|
| `label` | the data key | Must match a key in `data` |
| `type` | `line` | `bar`, `line` (solid) or `line2` (dotted) |
| `colour` | from the palette | A colour string, or a list of colours, one per bar |
| `marker` | `false` | Show point markers (line types only) |

Every series must have the same length as `x`. A graph block with bad JSON, or a series label that matches no `data` key, stops the build.

## Mermaid diagrams

Use a standard fenced code block:

````markdown
```mermaid
graph TD
    A[Start] --> B[End]
```
````

mddoco finds mermaid blocks automatically and loads the Mermaid.js CDN only when it needs to. In Word output, Mermaid diagrams are drawn to PNG images, which needs network access to load Mermaid.js.

## D2 diagrams

[D2](https://d2lang.com) diagrams use the same fenced-block syntax:

````markdown
```d2
direction: right
client -> server: request
server -> db: query
```
````

Unlike Mermaid, D2 diagrams are rendered while mddoco builds the document, by the `d2` command-line tool, and embedded as inline SVG. The output has no extra scripts, works offline, and prints to PDF without waiting for anything to load. In Word output the SVG is converted to a PNG image.

- The `d2` tool must be installed and on your `PATH`. It is needed only when a document contains a `d2` block. Otherwise mddoco never looks for it.
- A diagram that fails to compile stops the build with D2's error message, the same as an invalid `graph` block.
- A diagram that takes longer than 30 seconds to compile stops the build with a timeout error.

### Installing the D2 tool

`d2` is a standalone program from the [D2 project](https://d2lang.com), not a Python package. Install it with one of the following, then check it is on your `PATH`:

```bash
d2 --version
```

| Platform | Command |
|---|---|
| macOS (Homebrew) | `brew install d2` |
| Linux and macOS (install script) | `curl -fsSL https://d2lang.com/install.sh \| sh -s --` |
| Windows (Scoop) | `scoop install main/d2` |
| Windows (Chocolatey) | `choco install d2` |
| Windows (installer) | Download the `.msi` from the [releases page](https://github.com/d2lang/d2/releases). It adds `d2` to your `PATH` |
| Any platform with Go | `go install github.com/d2lang/d2@latest` |

- **Install script:** run it with `--dry-run` first (`curl -fsSL https://d2lang.com/install.sh | sh -s -- --dry-run`) to see what it will do. It uses a package manager when it finds one, and otherwise installs under `/usr/local`, or `~/.local` if `/usr/local` needs `sudo`. If it tells you to adjust `PATH`, do that.
- **Standalone download:** archives for each platform are on the [releases page](https://github.com/d2lang/d2/releases). Extract one and run `make install`, or `make install PREFIX=$HOME/.local` to install without `sudo`.
- **Other options and details:** see the [D2 install guide](https://d2lang.com/tour/install).
- **CI:** install `d2` in the workflow before building documents that contain D2 diagrams, for example by downloading a pinned release archive, as this repository's own workflow does.

If `d2` is missing, mddoco stops with an error that points to the install guide, and only when it finds a `d2` block.
