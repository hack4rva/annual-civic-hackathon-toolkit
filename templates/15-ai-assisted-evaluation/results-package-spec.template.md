---
artifact_name: results-package-spec.md
artifact_path: artifacts/15-ai-assisted-evaluation/results-package-spec.md
created_by_skill: 15-ai-assisted-evaluation
status: not-started
review_owner: null
date_created: <YYYY-MM-DD>
date_last_updated: <YYYY-MM-DD>
human_review_required: true
source_materials: []
open_questions: []
version: 1.0.0
---

# Results Package Specification

<!-- The shape of the package handed off to Skill 16 (post-event pipeline) and Skill 17 (open-source handoff). -->

## Per-submission record (JSON)

```json
{
  "submission_id": "<id>",
  "team": "<name>",
  "track": "<slug>",
  "problem_statement": "<title>",
  "rubric_scores": {
    "impact": 0, "feasibility": 0, "user_value": 0,
    "execution": 0, "innovation": 0, "equity": 0
  },
  "implementation_reality": {
    "ownership": 0, "data": 0, "stack_fit": 0,
    "integration": 0, "maintenance": 0,
    "total": 0, "tier": "S|A|B|C|D"
  },
  "rationale_per_persona": { "<persona>": "<text>" },
  "aggregated_rationale": "<text>",
  "flags": ["<flag>"]
}
```

## Aggregate CSV columns

- See `data/ai_evaluations.csv` shape; canonical columns listed here.

## Public vs internal artifacts

- **Public:** <bullets>
- **Internal:** <bullets — e.g., individual persona rationales>

## Open questions

- <TODO>
