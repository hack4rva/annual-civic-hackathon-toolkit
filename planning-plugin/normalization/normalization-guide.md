# Normalization Guide

How to convert existing planning material — Google Docs, spreadsheets,
PDFs, decks, meeting notes, prior-event repos — into normalized
artifacts that the plugin's skills can consume.

This is the only normalization guide the plugin uses. Every skill's
"normalization behavior" section refers back to this document.

---

## When to normalize vs. when to start fresh

| Situation | Action |
| --------- | ------ |
| The user has a clearly relevant document and the schema is similar | **Normalize.** Map the source onto the template, preserve the source reference, mark `draft` or `needs-review`. |
| The user has notes but the structure is loose | **Normalize partially.** Pull what's there into the template, leave the rest as `open_questions`. |
| The user has a document from a prior event and wants to reuse it | **Treat as a source material, not a default.** Copy values into the new artifact only after the user confirms each one still applies. |
| The user has nothing | **Start fresh from the template.** |
| The user has a document that conflicts with an existing artifact | **Do not overwrite silently.** Mark the existing artifact `superseded` only if the user explicitly confirms, and link `superseded_by`. |

The rule of thumb: normalization is a translation, not a decision.
The agent translates the user's existing form into the plugin's
canonical form. It does not decide what the artifact says.

---

## The five-step normalization procedure

A skill that normalizes an existing source follows this procedure:

### 1. Locate the source

The user provides a path, pastes content, or uploads a file. If none
of those, the skill searches the conventional locations declared in
its "Artifact search behavior" section. Common locations:

- `artifacts/<skill>/...` (the canonical path; check first)
- `templates/<skill>/...` (sometimes filled-in by mistake; check, but
  do not normalize a template into an artifact — copy first, then
  fill)
- `examples/<city-year>/<skill>/...` (worked example; never
  normalized as a default into another city's artifacts)
- `docs/`, `planning/`, `notes/`, `meetings/`, root markdown files
- The parent repository's existing planning material
  (e.g. `2026-annual-hackathon/` in this monorepo)
- User-supplied uploads pasted into chat

If multiple candidate sources are found, the skill **lists them all**
and asks the user which to normalize.

### 2. Identify the schema

Look up the target artifact's schema:

- The frontmatter schema in `artifact-schema/frontmatter.schema.md`
- The body section headings in the relevant template at
  `templates/<skill>/<artifact>.template.md`

Both of these define the canonical shape.

### 3. Map source content onto schema

Walk the source document section by section. For each section:

- If the source has matching content, copy it into the artifact's
  corresponding section. Preserve the user's wording when possible;
  do not paraphrase unless asked.
- If the source has content that does not fit any section, drop it
  into a `## Additional source content` section at the end of the
  artifact (a holding area) and note an `open_question` asking the
  user where it belongs.
- If a required section in the template is empty in the source,
  leave the section header in the artifact with a `<!-- TODO: ... -->`
  comment and add an `open_question`.

For tabular content (CSV artifacts), map columns 1:1. If the source
has columns the target schema lacks, drop them into a trailing
`notes` column and flag in `open_questions`.

### 4. Fill the frontmatter

```yaml
status: draft        # or needs-review if the source was already a finalized doc
normalized_from: <path-or-URL-of-source>
source_materials:
  - <human-readable description of the source>
date_created: <today>
date_last_updated: <today>
open_questions:
  - <every gap the normalization left>
human_review_required: <per artifact-index>
```

If the artifact is on the human-review list in `artifact-index.md`,
set `status: needs-review` (not `draft`) so the artifact does not
slip into downstream skills without sign-off.

### 5. Write the artifact and report

Write the artifact to its canonical path:
`artifacts/NN-skill/<artifact-name>.md`.

Report to the user:

```
Normalized: <source-path> → artifacts/NN-skill/<artifact-name>.md
Status: draft|needs-review
Open questions logged: <count>
Sections needing input: <list>
Cross-refs to verify: <list>
```

Do not proceed to subsequent steps in the skill until the user has at
least acknowledged the open questions. The user may answer them
inline, defer them, or close them — but the skill does not consume
its own normalized artifact downstream without that acknowledgement.

---

## What to preserve from the source

A normalized artifact must preserve enough of the original that a
human reviewer can trace any line back to where it came from.

Minimum preserved metadata:

- **Path or URL** of the original source (`normalized_from`).
- **Human-readable description** of the source (e.g. "Excerpt from
  the 2026 RVA Hacks pillar-pipeline SKILL.md, lines 200-260").
- **Date** the source was captured.
- **Author** of the source if known.

Quotations from the source should be marked as block quotes in the
artifact body when they survive into the normalized version verbatim.
This makes it easy for a reviewer to see "this paragraph is verbatim
from <source>" vs. "this paragraph is a normalization."

---

## What not to normalize

The agent must refuse to normalize and instead surface as `needs-review`:

- **Sponsor commitments.** A draft email saying "X promised $5,000"
  is not a sponsor commitment until X confirms in writing.
- **City endorsements.** A meeting note saying "the Mayor's office
  supports this" is not an endorsement until written confirmation
  exists.
- **Legal language.** Code of conduct, license policy, fiscal sponsor
  agreement, data sharing agreement, IP language. The agent
  normalizes the structure but flags the body for legal review.
- **Winner announcements.** A judging spreadsheet is not a winner
  list until the judges sign off.
- **Personal data.** PII (names, emails, phone numbers) is preserved
  only when the source clearly intended it to be (a contact list).
  PII in incidental notes is redacted and flagged.

For each refusal, the skill writes an `open_question` and leaves the
section as a placeholder. It does not invent a sanitized version.

---

## Conflicts and supersession

If the user has multiple sources that disagree, do not pick one.
List both in `source_materials`, write the conflict into
`open_questions`, and ask the user to resolve.

If the user wants to replace an already-`approved` artifact:

1. Confirm the user actually wants to supersede it.
2. Mark the old artifact `status: superseded` and set
   `superseded_by: <new-path>`.
3. Write the new artifact at a versioned name if the old path is
   needed for continuity, e.g.
   `civic-priority-map.md` → `civic-priority-map.v2.md`. (Default:
   keep the same filename; the old one moves to
   `artifacts/_archive/01-civic-alignment/civic-priority-map.YYYY-MM-DD.md`.)
4. Note the supersession in the skill's run log.

---

## Format-specific notes

### Google Docs / Word docs

Export as markdown or paste content. If headings are inconsistent, the
agent should map the user's headings onto the template's headings and
flag mismatches as `open_questions`.

### Spreadsheets

Use the visible header row as the column source. Map columns onto the
target schema. Rows that don't fit (extra columns, merged cells) go
into a `notes` column or are flagged.

### PDFs

Extract text. Tables in PDFs are often broken; preserve as a code
block with a note that the table needs manual cleanup.

### Decks (PPTX, Keynote)

Extract per-slide bullet points. Map each slide onto a template
section if possible. Decks are often partial; expect many
`open_questions`.

### Meeting notes

Treat as a source of statements that may or may not have been
decisions. Do not assume a bullet point in meeting notes is an
approved decision. Mark the artifact `draft` or `needs-review`, not
`approved`.

### Prior-event repositories

A previous year's planning repo is a goldmine but is not authoritative
for this year. Reuse as `source_materials`; do not copy values into
new artifacts without confirming each one still applies.

---

## A worked example

Suppose the user has a Google Doc titled "RVA Hacks 2026 Pillars" and
runs Skill 05 (Track Strategy).

The skill searches for `artifacts/05-track-strategy/track-list.md`
and does not find it. It searches `templates/`, `examples/`,
`docs/`, and the parent repository. In the parent repo it finds
`2026-annual-hackathon/PILLARS.md`.

The skill reports:

```
No artifact found at artifacts/05-track-strategy/track-list.md.

Candidate source: 2026-annual-hackathon/PILLARS.md.

This is the parent repository's pillar document. Should I normalize
it into artifacts/05-track-strategy/track-list.md?
```

The user confirms. The skill:

1. Reads `2026-annual-hackathon/PILLARS.md`.
2. Maps the seven pillar definitions onto the track-list template.
3. Writes `artifacts/05-track-strategy/track-list.md` with:

```yaml
---
artifact_name: track-list.md
artifact_path: artifacts/05-track-strategy/track-list.md
created_by_skill: 05-track-strategy
status: needs-review
review_owner: <to be assigned>
date_created: 2026-05-17
date_last_updated: 2026-05-17
human_review_required: true
normalized_from: 2026-annual-hackathon/PILLARS.md
source_materials:
  - "City of Richmond Mayor's Action Plan, May 2025"
  - "2026-annual-hackathon/PILLARS.md (verbatim source)"
open_questions:
  - "Confirm the seven pillars carry forward without renaming."
  - "Confirm each pillar's two problem statements still apply."
  - "Assign a review owner."
version: 1.0.0
---

# Track List

(seven pillars from PILLARS.md, normalized into the template structure)
```

4. Reports to the user, listing the open questions, and stops short
   of calling the artifact final.

The user is now in a position to run Skill 06 with `track-list.md` as
an upstream input — and Skill 06 will see `status: needs-review` and
flag the dependency accordingly.
