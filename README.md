# mddoco

A CLI tool that converts a folder of Markdown files to a single HTML, PDF or Word document.

[![Publish to PyPI](https://github.com/massyn/mddoco/actions/workflows/ci.yml/badge.svg)](https://github.com/massyn/mddoco/actions/workflows/ci.yml)
![PyPI Version](https://img.shields.io/pypi/v/mddoco) ![PyPI Downloads](https://img.shields.io/pypi/dd/mddoco)

Documentation: https://massyn.github.io/mddoco/

## Installation

mddoco needs Python 3.10 or newer.

```bash
pip install mddoco
```

## Usage

```bash
mddoco ./docs --title "My Project" --toc --output ./out
```

This finds every `.md` and `.md.j2` file under `./docs`, sorts them by path, and writes one HTML file to `./out`. Use `--format pdf` or `--format docx` for the other formats, and `--theme` to change the look.

## Development

```bash
pip install -e ".[dev]"
pytest
ruff check src tests
black --check src tests
```
