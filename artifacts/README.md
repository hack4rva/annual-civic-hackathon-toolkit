# Artifacts

This directory is where your city's planning artifacts live as you run the
plugin. It starts empty.

## Conventions

- One subdirectory per skill: `artifacts/01-civic-alignment/`,
  `artifacts/02-event-charter/`, etc.
- File names are canonical and match the entries in
  `../planning-plugin/artifact-index.md`.
- One file, `artifacts/status.md`, is the rolling status snapshot — created
  by Skill 00 and updated by every subsequent skill. Schema:
  `../planning-plugin/artifact-schema/status.schema.md`.

## What this directory is not

- Not for templates. Templates live in `../templates/`.
- Not for example artifacts. Examples live in `../examples/`.
- Not for operational data dumps (CSV exports from event tooling, video
  files, etc.). Use a separate data directory for those.

## How to start

Run Skill 00 (`../planning-plugin/skills/00-plugin-orientation.skill.md`).
It will create `artifacts/00-plugin-orientation/planning-state.md` and
`artifacts/status.md` and tell you what to do next.
