# Usage

For anyone running mddoco from the command line.

```text
mddoco [OPTIONS] INPUT_PATH
```

`INPUT_PATH` is either a directory or a single `.md` or `.md.j2` file. For a directory, every `*.md` and `*.md.j2` file is found recursively and the files are sorted together by path. Use zero-padded number prefixes (`01_`, `02_`, `10_`) so the order is what you expect. A file whose name starts with `_` is skipped.

## Options

| Option | Short | Default | Description |
|---|---|---|---|
| `--output PATH` | `-o` | `.` | Output directory, or an explicit file path if it has an extension (`-o out/report.html`) |
| `--format [html\|pdf\|docx]` | `-f` | `html` | Output format. PDF needs Playwright. Word needs Pandoc, plus Playwright when diagrams are present. The `site-*` themes are HTML only |
| `--title TEXT` | `-t` | none | Document title shown at the top of the page |
| `--theme NAME` | | `default` | Theme for HTML and PDF output. Word output rejects any theme but `default` |
| `--toc / --no-toc` | | off | Generate a table of contents. Ignored, with a warning, for Word output |
| `--toc-depth N` | | `3` | Deepest heading level included in the table of contents (1 to 6) |

## Examples

Convert every Markdown file in a directory:

```bash
mddoco ./docs
```

Convert a single file:

```bash
mddoco README.md
```

Add a title and a table of contents, and choose the output directory:

```bash
mddoco ./docs --title "My Project" --toc --output ./out
```

Write a PDF or a Word document:

```bash
mddoco ./docs --format pdf
mddoco ./docs --format docx
```

## Output

All matched files are combined into one document in the output directory, as HTML (the default), PDF or Word. The file name comes from the input folder or file name, with a `.html`, `.pdf` or `.docx` extension. If `--output` ends in an extension, it is used as the exact output file path instead.
