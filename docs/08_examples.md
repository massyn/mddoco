# Examples

For anyone who learns best from a working input folder. The [examples directory](https://github.com/massyn/mddoco/tree/main/examples) on GitHub holds six runnable folders, each covering a different feature. Render them one at a time, not as one combined run, because the Jinja examples expect their own data files at the top level.

| Folder | Demonstrates |
|---|---|
| [`examples/01_basic`](https://github.com/massyn/mddoco/tree/main/examples/01_basic) | Plain Markdown, file ordering, files excluded by an underscore prefix |
| [`examples/02_rich_content`](https://github.com/massyn/mddoco/tree/main/examples/02_rich_content) | Mermaid diagrams, syntax highlighting, `graph` charts |
| [`examples/03_themed_report`](https://github.com/massyn/mddoco/tree/main/examples/03_themed_report) | Themes and a table of contents |
| [`examples/04_jinja_data`](https://github.com/massyn/mddoco/tree/main/examples/04_jinja_data) | Jinja2 templates with JSON and CSV data files |
| [`examples/05_security_findings`](https://github.com/massyn/mddoco/tree/main/examples/05_security_findings) | CSV data grouped in a Jinja2 template and fed into a `graph` chart |
| [`examples/06_d2_diagrams`](https://github.com/massyn/mddoco/tree/main/examples/06_d2_diagrams) | D2 diagrams (needs the `d2` tool) |

Render one with:

```bash
mddoco examples/03_themed_report --theme professional --title "Q3 Platform Review" --toc --output ./out
```

The [examples README](https://github.com/massyn/mddoco/blob/main/examples/README.md) lists the full set of commands.
