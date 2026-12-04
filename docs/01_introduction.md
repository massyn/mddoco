# Introduction

mddoco is a command-line tool that turns a folder of Markdown files into one HTML, PDF or Word document. It is for anyone who writes reports, handbooks or reference material in Markdown and wants a single file to hand over.

```bash
pip install mddoco
mddoco ./docs --title "My Project" --toc --output ./out
```

That command finds every `.md` and `.md.j2` file under `./docs`, sorts them by path, and writes one HTML file to `./out`.

## What it does

- Combines many small Markdown files into one document, in the order of their file names.
- Renders Jinja2 templates (`.md.j2`) with data from JSON and CSV files.
- Draws native charts from a JSON block, with no JavaScript in the output.
- Draws Mermaid and D2 diagrams from fenced code blocks.
- Offers themes for reports, dark mode, print and small websites, and writes HTML, PDF or Word.

## Where to go next

The pages in the side menu cover installation, the command-line options, templates, themes, diagrams and Word output. The Examples page lists six runnable input folders in the repository.
