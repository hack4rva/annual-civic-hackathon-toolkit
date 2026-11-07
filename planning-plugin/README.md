# Civic Hackathon Planning Plugin

A numbered, dependency-aware set of AI planning skills that take the
toolkit's raw templates and turn them into real planning artifacts for
an actual civic hackathon.

This plugin is **not** the toolkit. The toolkit lives in the parent
directory and provides:

- `templates/` — blank, city-neutral planning artifact templates
- `examples/` — one or more worked examples (e.g. Richmond 2026) that
  show what filled-in artifacts look like
- `artifacts/` — the directory a replicating city fills in as it runs
  the skills

This plugin (`planning-plugin/`) provides:

- `skills/` — 19 numbered planning skills (00–18)
- `dependency-map.md` — which skills depend on which other skills
- `artifact-index.md` — canonical list of every artifact, its location,
  and which skills produce/consume it
- `normalization/` — how to convert existing planning notes,
  spreadsheets, PDFs, and pasted docs into normalized artifacts
- `artifact-schema/` — the YAML frontmatter every artifact must carry
- `validation/` — per-artifact validation checklists

---

## Core idea

Each skill represents **one planning step** in the civic hackathon
lifecycle. Skills are numbered, sequential, and dependency-aware.

A user may be:

1. Starting from scratch
2. Partway through planning
3. Holding existing artifacts that are not yet in the expected format
4. Resuming after work was done elsewhere

Skills do not blindly continue if prerequisite artifacts are missing.
Every skill first inspects the repo, locates existing files, validates
them, normalizes them if necessary, and only then proceeds. If the
required inputs cannot be found, the skill stops and tells the user
exactly what is missing and where it looked.

---

## The 19 skills

| #  | Skill                                  | Lifecycle stage |
| -- | -------------------------------------- | --------------- |
| 00 | Plugin Orientation                     | meta            |
| 01 | Civic Alignment                        | pre-event       |
| 02 | Event Charter                          | pre-event       |
| 03 | Stakeholder Map                        | pre-event       |
| 04 | Governance Model                       | pre-event       |
| 05 | Track Strategy                         | pre-event       |
| 06 | Problem Statement Development          | pre-event       |
| 07 | Data Readiness                         | pre-event       |
| 08 | Partnership and Sponsor Plan           | pre-event       |
| 09 | Community Outreach Plan                | pre-event       |
| 10 | Participant Experience Plan            | pre-event       |
| 11 | Mentor and Volunteer Ops               | pre-event       |
| 12 | Event Operations Plan                  | pre-event       |
| 13 | Technology Setup                       | pre-event       |
| 14 | Judging System                         | event           |
| 15 | AI-Assisted Evaluation                 | post-event      |
| 16 | Post-Event Pipeline                    | post-event      |
| 17 | Open-Source Handoff                    | post-event      |
| 18 | Retrospective and Next-Year Plan       | post-event      |

See `artifact-index.md` for the artifacts each skill produces, and
`dependency-map.md` for which skills unlock which others.

---

## How skills work

Each skill file (`skills/NN-name.skill.md`) is an executable operating
procedure, not an essay. Every skill has:

1. **YAML frontmatter** declaring skill number, version, status,
   prerequisites, outputs, and downstream skills (machine-readable).
2. **Operational sections** covering when to use it, who should use
   it, what to search for, how to validate, how to normalize, the
   step-by-step procedure, user interaction rules, completion
   criteria, failure modes, and a changelog.

Each skill produces concrete artifacts in predictable locations:

```
artifacts/01-civic-alignment/civic-priority-map.md
artifacts/01-civic-alignment/city-sponsor-brief.md
artifacts/05-track-strategy/final-track-strategy.md
artifacts/06-problem-statement-development/final-problem-statements.md
```

Every artifact carries a YAML frontmatter block declaring its status,
source materials, open questions, and whether human review is
required. The schema lives in `artifact-schema/frontmatter.schema.md`.

---

## Why skills must usually run in order

Civic hackathon planning has real dependencies. You cannot write
problem statements before you know what tracks exist. You cannot pick
a judging rubric before you know what the event is for. You cannot
publish a partner list before you know who the partners are.

Skills enforce this by **declaring their prerequisites**. A later
skill that cannot find an upstream artifact stops and tells you
exactly what is missing. It does not hallucinate the missing input.

You can run skills out of order **if** the prerequisite artifacts
already exist somewhere — that is what the search and normalization
behavior is for. See "How to resume" below.

---

## Templates vs. artifacts vs. examples vs. approved decisions

The toolkit deliberately separates four things:

| Concept | Location | What it is |
| ------- | -------- | ---------- |
| **Template** | `templates/NN-skill/*.template.md` | Blank, city-neutral starting point. Carries the required frontmatter schema and section headings. |
| **Artifact** | `artifacts/NN-skill/*.md` | Your city's filled-in document. Starts as a copy of the template, normalized from existing material, or generated by a skill. |
| **Example** | `examples/<city-year>/...` | A worked example from one actual run (e.g. Richmond 2026). Useful as a reference; **never** treated as default content for another city. |
| **Approved decision** | An artifact with `status: approved` in its frontmatter | An artifact a human owner has signed off on. Downstream skills treat it as ground truth. |

A skill must never confuse these. In particular, a skill must never
copy an example into another city's `artifacts/` and call it a
template.

---

## Artifact statuses

Every artifact's frontmatter declares one of:

- `not-started` — placeholder created by a skill, never filled
- `draft` — content exists but is the agent's or organizer's first pass
- `needs-review` — content exists and is ready for a named human reviewer
- `approved` — a human owner has signed off; downstream skills may rely on it
- `blocked` — the artifact cannot move forward without an external input that does not yet exist
- `superseded` — replaced by a newer artifact (path noted in frontmatter)

Skills update statuses as they create or normalize artifacts.
Downstream skills check status before consuming. An `approved` upstream
artifact is treated as ground truth. A `draft` upstream artifact is
usable but the downstream skill flags the dependency as soft.

---

## How artifacts are created

A skill creates an artifact in one of three ways:

1. **Generate from template + user input.** The skill copies the
   relevant template into `artifacts/NN-skill/`, fills in the
   frontmatter, and walks the user through the body.
2. **Normalize from existing material.** The skill finds an existing
   document elsewhere in the repo (or one the user uploads), maps it
   onto the template's schema, writes the normalized version into
   `artifacts/NN-skill/`, and preserves the original source reference
   in the artifact's frontmatter.
3. **Compose from upstream artifacts.** Some artifacts (e.g. the
   judging rubric) are partly derived from earlier artifacts (e.g.
   tracks, problem statements). The skill reads the upstream
   artifacts, drafts the new one, and asks the user to review.

In all three cases, the artifact lives at its canonical path and
carries the full frontmatter schema.

---

## How validation works

Each artifact has a validation checklist in
`validation/checks.md`. The checklist names the required frontmatter
fields, the required body sections, and any cross-artifact
consistency checks (e.g. "every problem statement must reference a
track that exists in the track list").

Validation in v1 is **manual** — checklists, not scripts. A skill that
finishes a step runs through the checklist and reports any failures.
A future version may add automated validation scripts; the checklist
format is designed to make that migration straightforward.

---

## How normalization works

If a user already has planning work in some other form — a Google Doc,
a spreadsheet, a PDF, a deck, a pile of meeting notes, an old GitHub
repo from a prior event — a skill can normalize that work into the
expected artifact format rather than starting over.

Normalization rules live in `normalization/normalization-guide.md`.
The short version:

1. Map the existing material onto the relevant template's frontmatter
   and section headings.
2. Preserve the original source reference in the normalized
   artifact's frontmatter (`source_materials:` and `normalized_from:`
   fields).
3. Mark the normalized artifact as `draft` or `needs-review`, never
   `approved`. A normalized artifact is the agent's interpretation of
   the source; a human must confirm it.
4. Do not overwrite an existing artifact without explicit confirmation
   and a `superseded` link from the old artifact to the new one.

---

## What to do if a user already has planning work done

Run **Skill 00 (Plugin Orientation)** first. It scans the repo,
locates anything that looks like a planning artifact, classifies what
is present vs. missing vs. partially normalized, and outputs a
`planning-state.md` snapshot.

From the snapshot, the user (or the agent) picks the next skill to
run. The user does not have to start at Skill 01 if Skill 01 outputs
already exist. Skills 02–18 each begin by re-checking their own
prerequisites and will tell the user if the work is not actually
where it needs to be.

---

## What to do if files are missing

Each skill states its missing-input behavior explicitly. The pattern
is:

```
Required artifact missing: artifacts/05-track-strategy/final-track-strategy.md.

I searched:
  - artifacts/05-track-strategy/
  - templates/05-track-strategy/
  - examples/*/05-track-strategy/
  - 2026-annual-hackathon/  (parent repo, if mounted)
  - docs/
  - planning/
  - root markdown files

No normalized artifact was found.

If this work exists elsewhere, give me the path or upload the file
and I will normalize it. Otherwise, run Skill 05 first.
```

Skills do not invent missing inputs and do not paper over the gap by
producing speculative downstream content.

---

## How humans should review outputs

Every artifact frontmatter declares `human_review_required: yes | no`
and a `review_owner` field. A skill that produces or modifies an
artifact marked `human_review_required: yes` sets the status to
`needs-review` and stops short of treating its own output as final.

The artifacts that **always** require human review before any public
use:

- Anything that names a city official or commits them to anything
- Anything that names a sponsor or commits them to a dollar amount
- Anything legal (code of conduct, license policy, fiscal sponsor
  agreement, data sharing agreement, IP language)
- Anything privacy- or cybersecurity-related
- Anything about prize money or winner announcements
- Anything that implies a City endorsement, pilot, or commitment

A skill that emits any of the above does so as `needs-review` and
names a human review owner explicitly. The agent does not present
these as final.

---

## How to resume from a partially completed planning process

1. Run **Skill 00 (Plugin Orientation)** to get the current state.
2. Read `artifacts/status.md` (created by Skill 00) to see which
   skills have completed artifacts and which do not.
3. Pick the lowest-numbered skill whose outputs are missing or
   `not-started`.
4. Run that skill. It will re-check its own prerequisites; if the
   user did the work outside the toolkit, the skill will offer to
   normalize the existing work into the expected location.
5. Continue forward.

Skills are designed so that resuming from skill N does not require
re-running skills 1..N-1. Only the prerequisite artifacts those
skills produced need to exist.

---

## Conventions

- **Skill filenames:** `NN-name.skill.md` (two-digit prefix). The
  skill version lives in the file's YAML frontmatter, not the
  filename. Breaking changes bump the major version in frontmatter
  and add a changelog entry; the filename stays stable so cross-refs
  do not break.
- **Artifact filenames:** lowercase, hyphen-separated, descriptive
  noun phrases (`civic-priority-map.md`, not `cpm.md` or
  `CivicPriorityMap.md`).
- **CSV artifacts** are allowed where the data is genuinely tabular
  (rosters, registers). Markdown is the default.
- **YAML frontmatter** is required on every artifact and every skill.

---

## What this plugin does not do

- It does not run the event. It produces the planning artifacts the
  organizers use to run the event.
- It does not make legal or municipal decisions. It surfaces them as
  `needs-review` items and names review owners.
- It does not commit any city, sponsor, or partner. Every commitment
  artifact is `needs-review` until a human signs off.
- It does not assume Richmond-specific choices apply elsewhere. The
  Richmond examples in `examples/richmond-2026/` are reference
  material, not defaults.

---

## Source and prior art

This plugin codifies the operating sequence Richmond used to run the
2026 RVA Hacks civic hackathon, generalized so other cities can adapt
it. The narrative version of that sequence lives in the parent
repository's `REPLICATION_TOOLKIT.tex`. The plugin is the executable
counterpart to that toolkit.
