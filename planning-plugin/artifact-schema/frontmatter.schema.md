# Artifact Frontmatter Schema

Every artifact the plugin produces or normalizes carries a YAML
frontmatter block at the top of the file. Templates ship with the
schema pre-filled; skills update the fields as they create or
normalize the artifact.

This document is the canonical schema. Validation in `validation/`
checks against it.

---

## Required fields

```yaml
---
artifact_name: <string>           # e.g. "civic-priority-map.md"
artifact_path: <string>           # full repo-relative path
created_by_skill: <string>        # e.g. "01-civic-alignment"
status: <enum>                    # see "status values" below
date_created: <YYYY-MM-DD>
date_last_updated: <YYYY-MM-DD>
human_review_required: <bool>     # true | false
---
```

### Status values

| Value          | Meaning |
| -------------- | ------- |
| `not-started`  | Placeholder file created by a skill or template copy. Body is empty or contains only the schema. |
| `draft`        | Body has substantive content but is the agent's or organizer's first pass. Usable by downstream skills, but those skills will mark the dependency as soft. |
| `needs-review` | Body is complete enough for a named human reviewer. The artifact must not be treated as final. |
| `approved`     | A named human owner has signed off. Downstream skills treat this as ground truth. |
| `blocked`      | The artifact cannot move forward without an external input that does not yet exist (e.g. a city department response, a sponsor decision, a legal opinion). The `blockers` field explains. |
| `superseded`   | The artifact has been replaced. The `superseded_by` field points to the new path. |

A skill must not mark its own output as `approved`. Only a human
review owner sets `approved`. If a skill is unsure, the default is
`draft`. If the artifact is on the human-review list (see
`artifact-index.md`), the default is `needs-review`.

---

## Conditionally required fields

```yaml
review_owner: <string|null>       # required when status == needs-review or approved
                                   # e.g. "Michael Kolbe (Mayor's Office)"
                                   # null when status is draft / not-started

approved_by: <string|null>        # required when status == approved
                                   # e.g. "Michael Kolbe, 2026-02-15"

blockers:                          # required when status == blocked
  - <string>                       # one line per blocker

superseded_by: <string|null>      # required when status == superseded
                                   # full repo-relative path to the replacement
```

---

## Optional but recommended fields

```yaml
normalized_from: <string|null>    # path or URL of the source material this artifact
                                   # was normalized from, if any. null otherwise.

source_materials:                  # list of source documents the artifact draws from
  - <string>                       # e.g. "City of Richmond Mayor's Action Plan, May 2025"
  - <string>

open_questions:                    # list of unresolved questions this artifact has not answered
  - <string>

cross_refs:                        # list of related artifacts the reader should know about
  - <string>                       # e.g. "artifacts/02-event-charter/event-charter.md"

related_examples:                  # list of example artifacts in examples/<city-year>/ that may be useful
  - <string>                       # e.g. "examples/richmond-2026/01-civic-alignment/civic-priority-map.md"

version: <semver>                  # default 1.0.0; bump on substantive content change
```

---

## CSV artifacts

CSV artifacts (e.g. `partner-register.csv`) cannot carry inline YAML
frontmatter because CSV does not support comments cleanly. For CSV
artifacts, the frontmatter is stored in a sidecar file at the same
path with the suffix `.meta.yaml`:

```
artifacts/03-stakeholder-map/partner-register.csv
artifacts/03-stakeholder-map/partner-register.csv.meta.yaml
```

The sidecar contains the same fields above, plus a `columns:`
declaration listing the CSV's column names and their meaning. The
sidecar is required.

---

## YAML config artifacts

YAML artifacts (e.g. `slack-config.yaml`) carry the frontmatter as a
top-level `_meta:` key inside the YAML file itself:

```yaml
_meta:
  artifact_name: slack-config.yaml
  artifact_path: artifacts/13-technology-setup/slack-config.yaml
  created_by_skill: 13-technology-setup
  status: draft
  date_created: 2026-06-01
  date_last_updated: 2026-06-01
  human_review_required: true

# remainder of the YAML is the actual config
workspace:
  name: ...
```

---

## Folders as artifacts

Some artifacts are folders (e.g. `09-community-outreach-plan/outreach-messages/`,
`18-retrospective-and-next-year-plan/decision-records/`). For folder
artifacts, the frontmatter lives in a `README.md` file inside the
folder. Each file inside the folder carries its own frontmatter as
well.

---

## Minimal example

```yaml
---
artifact_name: civic-priority-map.md
artifact_path: artifacts/01-civic-alignment/civic-priority-map.md
created_by_skill: 01-civic-alignment
status: needs-review
review_owner: Michael Kolbe (Mayor's Office of Strategic Initiatives)
date_created: 2026-05-17
date_last_updated: 2026-05-17
human_review_required: true
normalized_from: 2026-annual-hackathon/PILLARS.md
source_materials:
  - "City of Richmond Mayor's Action Plan, May 2025"
  - "Mayor Avula campaign platform, November 2024"
open_questions:
  - "Confirm which pillars carry forward to year 2 vs. which are 2026-only."
  - "Confirm whether 'Resident Stories' pillar persists or merges into Storytelling."
version: 1.0.0
---

# Civic Priority Map

(body of artifact follows here)
```

---

## Schema rules a skill must follow

1. Every artifact a skill produces must satisfy the required fields.
2. `created_by_skill` must match the skill emitting the artifact.
3. `date_created` is set on first creation and never changed.
   `date_last_updated` is bumped on every substantive edit.
4. If a skill normalizes an existing source into a new artifact, the
   `normalized_from` field must point to the original path or URL.
5. If a skill replaces an existing artifact, the old artifact's
   status becomes `superseded` and `superseded_by` points to the new
   path. The new artifact's body may begin "Supersedes
   `<old-path>`." for human readers.
6. A skill must never edit `approved_by` or set `status: approved`
   on its own initiative. Only a human review owner does that.
