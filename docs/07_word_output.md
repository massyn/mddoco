# Word output

For anyone who needs a `.docx` file. `--format docx` writes a Word document:

```bash
mddoco docs/ --format docx --title "Security Findings" -o out/
```

mddoco renders any Jinja2 templates, draws each `graph`, `d2` and `mermaid` block to a PNG image, and passes the result to [Pandoc](https://pandoc.org). Every table then gets grid borders, cell padding and a bold, shaded header row. The borders are written onto each table, because Google Docs keeps them reliably that way.

- **Requirements:** `pandoc` on your `PATH`. Playwright with Chromium is needed only when the document has `graph`, `d2` or `mermaid` blocks, to draw them as images, and is installed the same way as for PDF output. `d2` is needed only when a document has a `d2` block.
- **Mermaid needs network access.** It is drawn in Chromium with the pinned Mermaid.js loaded from a CDN. `graph` and `d2` diagrams are drawn offline.
- **No table of contents.** Insert one in Word, or in Google Docs with Insert > Table of contents. `--toc` is ignored with a warning.
- **No themes.** The themes are browser HTML and CSS, so `--theme` with anything other than `default` is an error. The document uses Word's default styles.
- **Code blocks** keep their syntax colours.

## Google Docs

There is no Google Docs file format. To get a Google Doc, upload the `.docx` to Google Drive, then right-click it and choose Open with > Google Docs. You can also open it and choose File > Save as Google Docs.

## Installing Pandoc

| Platform | Command |
|---|---|
| macOS (Homebrew) | `brew install pandoc` |
| Debian and Ubuntu | `sudo apt-get install pandoc` |
| Windows (Chocolatey) | `choco install pandoc` |
| Any platform | Download an installer from [pandoc.org/installing.html](https://pandoc.org/installing.html) |

Check it with `pandoc --version`. If `pandoc` is missing, mddoco stops with an error that points to the install page.
