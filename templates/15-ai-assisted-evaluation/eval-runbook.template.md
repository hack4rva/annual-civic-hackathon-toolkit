---
artifact_name: eval-runbook.md
artifact_path: artifacts/15-ai-assisted-evaluation/eval-runbook.md
created_by_skill: 15-ai-assisted-evaluation
status: not-started
review_owner: null
date_created: <YYYY-MM-DD>
date_last_updated: <YYYY-MM-DD>
human_review_required: false
source_materials: []
open_questions: []
version: 1.0.0
---

# AI Eval Runbook

<!-- Operational steps to run the AI evaluation pipeline post-event. -->

## Inputs

- Submissions dataset (path)
- Rubric files (paths)
- Persona definitions (`evaluator-personas.md`)

## Steps

1. Normalize submissions → flat per-team record
2. Run each persona over each record (batched)
3. Aggregator agent consolidates per-submission output
4. Compute implementation-reality scores + tier
5. Emit `ai_evaluations.csv` + per-submission JSON

## Quality gates

- [ ] Sample N=<small N> hand-reviewed before bulk run
- [ ] Spot-check: human review of high-impact / low-tier disagreements
- [ ] Bias audit: compare distributions across demographics if available

## Failure modes

- <mode> — <recovery>

## Open questions

- <TODO>
