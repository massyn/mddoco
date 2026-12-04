# Jinja2 templates

For anyone who wants document content to come from data. Files ending in `.md.j2` are Jinja2 templates that produce Markdown. They sort alongside regular `.md` files, so the numeric prefixes (`01_`, `02_`) decide the order, and they go through the same pipeline afterwards.

## Context variables from JSON and CSV

Put `*.json` or `*.csv` files in the top level of the input directory. Each file's name, without the extension, becomes a variable in the template. `report.json` is available as `report`, and `people.csv` as `people`.

```text
docs/
  01_intro.md
  02_summary.md.j2    <- Jinja2 template
  report.json         <- available as {{ report }}
  people.csv          <- available as {{ people }}
```

If both `data.json` and `data.csv` exist, mddoco exits with an error.

JSON files are loaded as they are, so the variable holds whatever structure the JSON contains.

CSV files are loaded as a list of row dictionaries, one per row, with every value as a string:

````markdown
{% for person in people %}
- {{ person.name }} ({{ person.role }})
{% endfor %}
````

A cell that contains `;` is split into a list:

```text
name,skills
Alice,python;flask;sql
Bob,java
```

Here `people[0].skills` is the list `["python", "flask", "sql"]`, and `people[1].skills` is the plain string `java`. Quote a field in the CSV to stop the split: `"python;flask"` stays a single string.

## Excluding files

Files whose names start with `_` are not rendered. Use this for macro files that you import but do not want as a page:

```text
docs/
  _macros.j2          <- skipped, safe to use with {% import %}
  01_intro.md
  02_report.md.j2
```

## Using macros

Use `{% import %}` or `{% from ... import %}` to make macros from another file callable. Do not use `{% include %}`: it only inserts rendered output, so macros defined in the included file are not visible, and calling one raises an `undefined` error.

```jinja
{# correct: the macro is callable after this #}
{% import "_macros.j2" as macros %}
{{ macros.val(item) }}

{# also correct #}
{% from "_macros.j2" import val %}
{{ val(item) }}

{# wrong: val is undefined #}
{% include "_macros.j2" %}
{{ val(item) }}
```
