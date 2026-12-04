# Installation

For anyone installing mddoco for the first time. You need Python 3.10 or newer.

```bash
pip install mddoco
```

For development, install from a clone of the repository:

```bash
pip install -e .
```

## Optional tools

HTML output needs nothing else. The tools below are required only for the features that use them.

| Tool | Needed for | How to get it |
|---|---|---|
| Chromium (via Playwright) | PDF output, and diagrams in Word output | mddoco downloads it on first use (about 150 MB, one time) |
| `d2` command-line tool | Documents containing D2 diagrams | See the Diagrams page |
| `pandoc` command-line tool | Word output (`--format docx`) | See the Word output page |

The `playwright` Python package is installed with mddoco, but the Chromium browser it drives is not. To download it ahead of time, or if the automatic download fails, run it yourself:

```bash
playwright install chromium
```

`d2` and `pandoc` are separate programs, not Python packages, so `pip` does not install them.
