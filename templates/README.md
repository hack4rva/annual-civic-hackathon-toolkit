# Templates

City-neutral, blank planning artifact templates. One subdirectory per skill,
mirroring `../planning-plugin/skills/`.

## Conventions

- File names end in `.template.md`, `.template.yaml`, or `.template.csv`.
- Every markdown template begins with the standard frontmatter block
  (see `../planning-plugin/artifact-schema/frontmatter.schema.md`).
- Templates are intentionally TODO-heavy. They tell you what shape an
  artifact should have, not what to put in it.
- CSV templates ship with a sibling `*.meta.template.yaml` file that defines
  schema, required columns, and PII-handling rules.

## What templates are not

- Not artifacts. Templates never get an `approved` status.
- Not examples. For "what does a filled-in artifact look like?" see
  `../examples/`.

## How they're used

A skill references templates by relative path (e.g.
`templates/01-civic-alignment/civic-priority-map.template.md`). The skill
explains how to localize the template into a real artifact at
`artifacts/01-civic-alignment/civic-priority-map.md`.

Templates are read-only during a planning cycle. If a template needs
improvement, that's a delta to the plugin itself — not to a single city's
work.
