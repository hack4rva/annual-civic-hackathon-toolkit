# Artifact Index

Canonical list of every artifact the planning plugin recognizes.

Each row declares:

- **Artifact path** — where the filled-in artifact lives in the repo
- **Producing skill** — the skill that creates it (or normalizes it from existing material)
- **Consuming skills** — skills that read it as a prerequisite
- **Required?** — whether the artifact is required by at least one downstream skill, or optional
- **Format** — file format
- **Human review** — whether human sign-off is required before any downstream skill can treat it as `approved`

Artifacts are listed by the producing skill's number.

A skill that emits multiple artifacts emits them all into the same
folder under `artifacts/NN-skill-slug/`.

---

## Skill 00 — Plugin Orientation

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/00-plugin-orientation/planning-state.md` | 00 | all | optional | md | no |
| `artifacts/status.md` | 00 | all | optional | md | no |

`planning-state.md` is the diagnostic snapshot Skill 00 emits.
`status.md` is the running rollup of which artifacts exist and in what
status. Both are advisory; downstream skills do not require them but
do use them for the resume flow.

---

## Skill 01 — Civic Alignment

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/01-civic-alignment/civic-priority-map.md` | 01 | 02, 05, 06, 14, 16 | required | md | yes |
| `artifacts/01-civic-alignment/city-sponsor-brief.md` | 01 | 03, 08, 16 | required | md | yes |
| `artifacts/01-civic-alignment/success-definition.md` | 01 | 02, 14, 18 | required | md | yes |

---

## Skill 02 — Event Charter

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/02-event-charter/event-charter.md` | 02 | 03, 04, 08, 09, 10, 12, 14, 17 | required | md | yes |
| `artifacts/02-event-charter/operating-principles.md` | 02 | 04, 10, 12, 14, 18 | required | md | no |
| `artifacts/02-event-charter/scope-boundaries.md` | 02 | 05, 08, 09, 10, 13, 16 | required | md | yes |

---

## Skill 03 — Stakeholder Map

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/03-stakeholder-map/stakeholder-map.md` | 03 | 04, 05, 06, 08, 09, 16 | required | md | yes |
| `artifacts/03-stakeholder-map/partner-register.csv` | 03 | 04, 06, 08, 09, 11, 16, 17 | required | csv | yes |
| `artifacts/03-stakeholder-map/decision-maker-map.md` | 03 | 04, 08, 14, 16 | required | md | yes |

---

## Skill 04 — Governance Model

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/04-governance-model/governance-model.md` | 04 | 05, 06, 14, 16 | required | md | yes |
| `artifacts/04-governance-model/track-committee-roster.md` | 04 | 05, 06, 07, 14, 16 | required | md | yes |
| `artifacts/04-governance-model/decision-rights-matrix.md` | 04 | 14, 16, 17 | required | md | yes |

---

## Skill 05 — Track Strategy

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/05-track-strategy/final-track-strategy.md` | 05 | 06, 07, 08, 09, 13, 14, 16 | required | md | yes |
| `artifacts/05-track-strategy/track-list.md` | 05 | 06, 07, 11, 13, 14, 16 | required | md | yes |
| `artifacts/05-track-strategy/track-rationale.md` | 05 | 09, 14, 18 | required | md | no |

---

## Skill 06 — Problem Statement Development

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/06-problem-statement-development/final-problem-statements.md` | 06 | 07, 09, 10, 13, 14, 15, 16 | required | md | yes |
| `artifacts/06-problem-statement-development/track-context-briefs.md` | 06 | 09, 10, 13, 14, 15 | required | md | no |
| `artifacts/06-problem-statement-development/dataset-inventory.md` | 06 | 07, 13, 15 | required | md | yes |
| `artifacts/06-problem-statement-development/open-questions-for-city-sponsors.md` | 06 | 07, 16 | optional | md | yes |

---

## Skill 07 — Data Readiness

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/07-data-readiness/data-readiness-matrix.md` | 07 | 13, 14, 15, 16 | required | md | yes |
| `artifacts/07-data-readiness/data-access-plan.md` | 07 | 13, 16 | required | md | yes |
| `artifacts/07-data-readiness/data-blockers-register.md` | 07 | 15, 16, 18 | required | md | yes |

---

## Skill 08 — Partnership and Sponsor Plan

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/08-partnership-and-sponsor-plan/sponsor-tier-structure.md` | 08 | 09, 12, 14 | required | md | yes |
| `artifacts/08-partnership-and-sponsor-plan/sponsor-pipeline.csv` | 08 | 09, 12, 16, 18 | required | csv | yes |
| `artifacts/08-partnership-and-sponsor-plan/partnership-asks.md` | 08 | 09, 12 | required | md | yes |
| `artifacts/08-partnership-and-sponsor-plan/fiscal-sponsor-agreement.md` | 08 | 12, 14 | required | md | yes (legal) |

---

## Skill 09 — Community Outreach Plan

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/09-community-outreach-plan/outreach-plan.md` | 09 | 10, 11, 12, 18 | required | md | yes |
| `artifacts/09-community-outreach-plan/audience-segments.md` | 09 | 10, 11 | required | md | no |
| `artifacts/09-community-outreach-plan/outreach-calendar.md` | 09 | 12, 18 | required | md | no |
| `artifacts/09-community-outreach-plan/outreach-messages/` | 09 | 12 | optional | md (folder) | yes |

---

## Skill 10 — Participant Experience Plan

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/10-participant-experience-plan/participant-journey.md` | 10 | 11, 12, 13, 14 | required | md | no |
| `artifacts/10-participant-experience-plan/registration-flow.md` | 10 | 11, 12, 13 | required | md | yes |
| `artifacts/10-participant-experience-plan/code-of-conduct.md` | 10 | 11, 12, 14, 17 | required | md | yes (legal) |
| `artifacts/10-participant-experience-plan/accessibility-plan.md` | 10 | 11, 12 | required | md | yes |

---

## Skill 11 — Mentor and Volunteer Ops

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/11-mentor-volunteer-ops/mentor-roster.csv` | 11 | 12, 13, 14 | required | csv | yes |
| `artifacts/11-mentor-volunteer-ops/volunteer-roster.csv` | 11 | 12 | required | csv | yes |
| `artifacts/11-mentor-volunteer-ops/mentor-onboarding.md` | 11 | 12, 13 | required | md | no |
| `artifacts/11-mentor-volunteer-ops/volunteer-runbook.md` | 11 | 12 | required | md | no |
| `artifacts/11-mentor-volunteer-ops/shift-schedule.md` | 11 | 12 | required | md | no |

---

## Skill 12 — Event Operations Plan

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/12-event-operations-plan/run-of-show.md` | 12 | 13, 14, 18 | required | md | yes |
| `artifacts/12-event-operations-plan/venue-plan.md` | 12 | 13, 18 | required | md | yes |
| `artifacts/12-event-operations-plan/safety-plan.md` | 12 | — | required | md | yes (legal) |
| `artifacts/12-event-operations-plan/comms-tree.md` | 12 | 13, 14 | required | md | no |
| `artifacts/12-event-operations-plan/incident-response.md` | 12 | — | required | md | yes (legal) |

---

## Skill 13 — Technology Setup

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/13-technology-setup/tech-stack.md` | 13 | 14, 15, 17 | required | md | yes |
| `artifacts/13-technology-setup/slack-config.yaml` | 13 | 14 | required | yaml | yes |
| `artifacts/13-technology-setup/github-org-plan.md` | 13 | 14, 17 | required | md | yes |
| `artifacts/13-technology-setup/ai-tooling-plan.md` | 13 | 14, 15 | required | md | yes |
| `artifacts/13-technology-setup/tech-runbook.md` | 13 | 14 | required | md | no |

---

## Skill 14 — Judging System

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/14-judging-system/rubric.md` | 14 | 15, 16, 18 | required | md | yes |
| `artifacts/14-judging-system/awards.md` | 14 | 16, 17, 18 | required | md | yes |
| `artifacts/14-judging-system/judge-roster.md` | 14 | 18 | required | md | yes |
| `artifacts/14-judging-system/judging-runbook.md` | 14 | 18 | required | md | yes |
| `artifacts/14-judging-system/submission-spec.md` | 14 | 15, 17 | required | md | yes |

---

## Skill 15 — AI-Assisted Evaluation

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/15-ai-assisted-evaluation/ai-eval-plan.md` | 15 | 16 | required | md | yes |
| `artifacts/15-ai-assisted-evaluation/evaluator-personas.md` | 15 | 16 | required | md | yes |
| `artifacts/15-ai-assisted-evaluation/implementation-reality-rubric.md` | 15 | 16, 18 | required | md | yes |
| `artifacts/15-ai-assisted-evaluation/eval-runbook.md` | 15 | 16 | required | md | no |
| `artifacts/15-ai-assisted-evaluation/results-package-spec.md` | 15 | 16, 17 | required | md | yes |

---

## Skill 16 — Post-Event Pipeline

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/16-post-event-pipeline/day-30-plan.md` | 16 | 17, 18 | required | md | yes |
| `artifacts/16-post-event-pipeline/city-champion-path.md` | 16 | 17, 18 | required | md | yes |
| `artifacts/16-post-event-pipeline/civic-working-session-plan.md` | 16 | 18 | required | md | yes |
| `artifacts/16-post-event-pipeline/handoff-shortlist.md` | 16 | 17, 18 | required | md | yes |

---

## Skill 17 — Open-Source Handoff

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/17-open-source-handoff/oss-handoff-plan.md` | 17 | 18 | required | md | yes |
| `artifacts/17-open-source-handoff/license-policy.md` | 17 | 18 | required | md | yes (legal) |
| `artifacts/17-open-source-handoff/public-marketplace-listing.md` | 17 | 18 | required | md | yes |
| `artifacts/17-open-source-handoff/contributor-guide.md` | 17 | — | required | md | no |

---

## Skill 18 — Retrospective and Next-Year Plan

| Artifact path | Producing skill | Consumed by | Required? | Format | Human review |
| ------------- | --------------- | ----------- | --------- | ------ | ------------ |
| `artifacts/18-retrospective-and-next-year-plan/retrospective-report.md` | 18 | next year's 01 | required | md | yes |
| `artifacts/18-retrospective-and-next-year-plan/lessons-log.md` | 18 | next year's 01 | required | md | no |
| `artifacts/18-retrospective-and-next-year-plan/next-year-charter-deltas.md` | 18 | next year's 02 | required | md | yes |
| `artifacts/18-retrospective-and-next-year-plan/decision-records/` | 18 | future years | optional | md (folder) | no |

---

## Conventions

- Every artifact path begins with `artifacts/NN-skill-slug/`.
- Every artifact has a corresponding template at
  `templates/NN-skill-slug/<artifact-name>.template.md` (without the
  `.md` suffix becoming `.template.md`).
- Every artifact carries the YAML frontmatter declared in
  `artifact-schema/frontmatter.schema.md`.
- "Human review (legal)" means a licensed attorney or municipal legal
  staff should review before the artifact is treated as final or made
  public. The plugin does not produce binding legal text on its own.
