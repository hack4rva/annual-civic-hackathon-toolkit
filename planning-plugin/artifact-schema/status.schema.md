# Status Artifact Schema

The single rolling artifact at `artifacts/status.md` is the source of truth for
"what state is the planning repo in right now". Skill 00 creates it; every
skill that touches an artifact updates the relevant row.

## File location

`artifacts/status.md`

## Required structure

The file has three required sections (in this order):

1. **Per-artifact status** — one table row per canonical artifact in
   `artifact-index.md`, regardless of whether the file currently exists.
2. **Status legend** — copy of the six-value vocabulary.
3. **Cross-cycle notes** — for year N+1 runs, the list of year N artifacts
   referenced as `source_materials`.

Optional sections (preserved when present):

- **Recent activity** — append-only log of status transitions.
- **Open blockers** — pulled up from `open_questions:` across artifacts.

## Per-artifact row schema

| Field | Required | Description |
| ----- | :------: | ----------- |
| `Artifact` | yes | Canonical artifact path (matches `artifact-index.md`). |
| `Status` | yes | One of the six status values. |
| `Reviewer` | only when status ∈ {needs-review, approved} | Named human reviewer. |
| `Last update` | yes | YYYY-MM-DD of the row's last status change. |
| `Blockers` | yes | Integer count of unresolved `open_questions:` for the artifact, or 0. |

## Status values

| Value | Meaning |
| ----- | ------- |
| `not-started` | No file at canonical path. |
| `draft` | File exists; first pass content. |
| `needs-review` | Ready for named human review. |
| `approved` | Human owner has signed off. |
| `blocked` | Cannot move forward without external input. |
| `superseded` | Replaced by newer artifact. |

## Validation rules

A `status.md` is valid when:

1. Every canonical artifact in `artifact-index.md` appears exactly once.
2. Every row's `Status` is one of the six values above.
3. Rows where `Status` is `needs-review` or `approved` have a non-empty
   `Reviewer`.
4. Every `Last update` is parseable as YYYY-MM-DD.
5. Every `Blockers` value is a non-negative integer.
6. Optional sections, if present, appear in the documented order.

Skill 00 enforces rules 1-5 on every run and offers to add missing rows.

## How skills update this file

- Each skill, on producing or updating an output artifact, updates the matching
  row's `Status` and `Last update`.
- When a skill marks an artifact `needs-review`, it must also set the
  `Reviewer` field (typically the named role in the skill's frontmatter,
  e.g. `Mayor's office liaison`).
- A skill never silently downgrades a status from `approved` to `draft`. If a
  later skill discovers an `approved` artifact is wrong, it creates a
  `decision-record.md` (Skill 18) and marks the artifact `superseded`,
  pointing to the replacement.

## Year N+1 behavior

In a year N+1 run:

- Last cycle's `status.md` is moved to `artifacts/archive/<year-N>/status.md`.
- A fresh `status.md` is generated.
- Cross-cycle notes section lists prior-year artifacts referenced as
  `source_materials` by new artifacts.
