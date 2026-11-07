---
artifact_name: status.md
artifact_path: artifacts/status.md
created_by_skill: 00-plugin-orientation
status: draft
date_created: <YYYY-MM-DD>
date_last_updated: <YYYY-MM-DD>
human_review_required: false
---

# Artifact Status

<!-- Rolling per-artifact status table. Skill 00 creates this; every skill that touches an artifact updates the relevant row. -->
<!-- Source of truth for "what state is this repo in right now". -->

## Per-artifact status

| Artifact | Status | Reviewer | Last update | Blockers |
| -------- | ------ | -------- | ----------- | -------- |
| <path> | <status> | <name or —> | <YYYY-MM-DD> | <count> |

<!-- Generate one row per canonical artifact from artifact-index.md, whether or not the file currently exists. Missing artifacts get status: not-started. -->

## Status legend

| Value | Meaning |
| ----- | ------- |
| not-started | No file at canonical path |
| draft | File exists; first pass content |
| needs-review | Ready for named human review |
| approved | Human owner has signed off |
| blocked | Cannot move forward without external input |
| superseded | Replaced by newer artifact |

## Cross-cycle notes

<!-- If this is a year N+1 run, note which year N artifacts are in scope as source_materials. -->
