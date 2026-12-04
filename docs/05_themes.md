# Themes

For anyone choosing how a document looks. Pass a theme name with `--theme NAME`. Themes are Jinja2 HTML files with embedded CSS. The `-wide` and `site-*` themes extend another theme (`default.html`, `_site_base.html` and so on), so to customise one of those, copy the theme it extends as well.

| Theme | Description |
|---|---|
| `default` | Clean GitHub-style layout, 860 px centred column |
| `default-wide` | Same as `default`, full viewport width |
| `professional` | Corporate blue palette, dark title banner, card layout, 900 px centred |
| `professional-wide` | Same as `professional`, full viewport width |
| `dark` | Dark background, blue accent, light text. Good for technical docs, 860 px centred |
| `dark-wide` | Same as `dark`, full viewport width |
| `academic` | Serif (Georgia) type, justified text, print-optimised, 720 px centred |
| `academic-wide` | Same as `academic`, full viewport width |
| `vanilla` | Minimal HTML with no styling. Useful for testing or custom CSS |
| `paged-professional` | Corporate style with Paged.js pagination for print-ready PDFs |
| `site` | Website layout: side nav with one page per H1, minimalist styling (HTML only) |
| `site-professional` | Same as `site` with a navy sidebar and card layout (HTML only) |
| `site-professional-wide` | Same as `site-professional`, with the content card stretched to almost full width (HTML only) |
| `site-dark` | Same as `site` on a dark background (HTML only) |
| `site-terminal` | Same as `site` as a green-phosphor terminal, for fun (HTML only) |

All themes support:

- An optional document title.
- An optional table of contents. The `site-*` themes use their side nav instead.
- Syntax highlighting for code blocks with [highlight.js](https://highlightjs.org), loaded from a CDN only when code blocks are present.
- [Mermaid.js](https://mermaid.js.org) diagrams, loaded from a CDN only when diagrams are present.
- [D2](https://d2lang.com) diagrams, rendered to inline SVG at build time. This needs the `d2` command-line tool, and only when diagrams are present.
- Graph blocks.

## Site themes

The `site-*` themes turn the output into a small website while keeping it a single HTML file. No web server is needed, and it works offline or as an email attachment. This documentation is built with the `site` theme.

```bash
mddoco ./docs --theme site --title "Team Handbook" --output ./out
```

- Every H1 starts a new page, and each page is listed in the side nav. Anything before the first H1 becomes an introduction page.
- The current page's H2 headings are listed under it in the nav.
- Only one page shows at a time, with previous and next links at the bottom. Each page has its own address (`handbook.html#/onboarding`, or `#/onboarding/first-week` for a heading), so the back button, bookmarks and shared links work.
- On narrow screens the nav moves behind a menu button.
- They are screen-only: `--format pdf` is refused. Printing from the browser still prints every page in sequence.

## Screen-only custom themes

A custom theme can refuse PDF output by declaring this at the top level of its template:

```jinja
{% set pdf_supported = false %}
```

`--format pdf` with that theme then exits with an error instead of producing a PDF.
