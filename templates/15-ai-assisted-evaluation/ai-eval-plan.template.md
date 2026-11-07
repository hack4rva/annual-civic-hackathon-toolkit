---
artifact_name: ai-eval-plan.md
artifact_path: artifacts/15-ai-assisted-evaluation/ai-eval-plan.md
created_by_skill: 15-ai-assisted-evaluation
status: not-started
review_owner: null
date_created: <YYYY-MM-DD>
date_last_updated: <YYYY-MM-DD>
human_review_required: true
source_materials:
  - artifacts/14-judging-system/rubric.md
open_questions: []
version: 1.0.0
---

# AI-Assisted Evaluation Plan

<!-- AI evaluation runs alongside human judging, not in place of it. -->
<!-- Method follows the multi-agent annotation pattern (MAFA, JP Morgan Chase, arXiv:2505.13668). -->

## Goal

<TODO — one paragraph. Typical: "produce a structured second-pass evaluation for every submission, including ideas that did not win, to feed the post-event implementation pipeline.">

## What AI evaluation will and will not do

- **Will:** <bullets>
- **Will not:** <bullets — e.g., "assign winners", "override human judges">

## Method

- **Pattern:** Multi-agent (MAFA-style) — multiple persona-specialized agents annotate each submission, an aggregator agent produces a consolidated record.
- **Reference:** <arXiv:2505.13668>
- **Model(s) used:** <e.g., Claude Opus 4.7>
- **Agent personas:** <reference to evaluator-personas.md>

## Inputs

- Submission video transcript + project link + track + problem statement
- The published rubric (`artifacts/14-judging-system/rubric.md`)
- The implementation-reality rubric (`artifacts/15-ai-assisted-evaluation/implementation-reality-rubric.md`)

## Outputs

- Per-submission JSON record (schema in results-package-spec.md)
- Aggregate CSV (e.g., `ai_evaluations.csv`)
- Implementation-reality tier (S/A/B/C/D)

## Human checkpoints

- **Sanity-check sample size:** <N submissions reviewed by human before bulk run>
- **Reviewer:** <name>
- **Pass criteria:** <one paragraph>

## Open questions

- <TODO>
