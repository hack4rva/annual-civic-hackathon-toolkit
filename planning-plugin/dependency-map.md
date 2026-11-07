# Dependency Map

How the planning skills connect.

A skill can be run if and only if its **required prerequisite
artifacts** exist and are at status `draft` or higher. (`draft` is
usable; `approved` is preferred for legally or publicly sensitive
downstream work; the consuming skill flags soft dependencies.)

If a required artifact is missing, the skill stops, lists what is
missing, and (per the search behavior in each skill) checks alternate
locations and offers to normalize anything that looks like a match.

---

## Critical path (lowest dependency cost)

```
01 → 02 → 04 → 05 → 06 → 07 → 13 → 14 → 15 → 16 → 17 → 18
       \
        → 03 → 08 → 09 → 10 → 11 → 12
```

The two branches converge at Skill 12 (Event Operations Plan), which
consumes from both the priority/track branch and the
people/partnerships branch. Skill 13 (Technology Setup) consumes from
12; Skill 14 (Judging) consumes from everything that produces tracks,
problem statements, awards-relevant material, and rosters.

You cannot skip Skill 01 (Civic Alignment) without anchoring the
event in a real public strategy. The plugin will let you try; later
skills will block because they cannot resolve "what is this event
even for" from a missing `civic-priority-map.md`.

---

## Dependency table

For each skill, the table lists required upstream artifacts (must
exist) and the artifacts the skill produces. Optional inputs are
noted in the skill file itself.

### 00 — Plugin Orientation

| Requires | Produces |
| -------- | -------- |
| (none) | `00-plugin-orientation/planning-state.md`, `status.md` |

Diagnostic only. Reads the whole repo and reports.

### 01 — Civic Alignment

| Requires | Produces |
| -------- | -------- |
| (none) | `01-civic-alignment/civic-priority-map.md`, `city-sponsor-brief.md`, `success-definition.md` |

External inputs: a public strategic plan owned by the local
government (mayor's action plan, comprehensive plan, capital
improvement plan, equivalent). The plugin does not generate this; it
references it.

### 02 — Event Charter

| Requires | Produces |
| -------- | -------- |
| `01/civic-priority-map.md`, `01/success-definition.md` | `02/event-charter.md`, `02/operating-principles.md`, `02/scope-boundaries.md` |

### 03 — Stakeholder Map

| Requires | Produces |
| -------- | -------- |
| `01/city-sponsor-brief.md`, `02/event-charter.md` | `03/stakeholder-map.md`, `03/partner-register.csv`, `03/decision-maker-map.md` |

### 04 — Governance Model

| Requires | Produces |
| -------- | -------- |
| `02/event-charter.md`, `02/operating-principles.md`, `03/stakeholder-map.md`, `03/partner-register.csv` | `04/governance-model.md`, `04/track-committee-roster.md`, `04/decision-rights-matrix.md` |

### 05 — Track Strategy

| Requires | Produces |
| -------- | -------- |
| `01/civic-priority-map.md`, `02/scope-boundaries.md`, `03/stakeholder-map.md`, `04/governance-model.md` | `05/final-track-strategy.md`, `05/track-list.md`, `05/track-rationale.md` |

### 06 — Problem Statement Development

| Requires | Produces |
| -------- | -------- |
| `01/civic-priority-map.md`, `03/stakeholder-map.md`, `04/track-committee-roster.md`, `05/final-track-strategy.md`, `05/track-list.md` | `06/final-problem-statements.md`, `06/track-context-briefs.md`, `06/dataset-inventory.md`, `06/open-questions-for-city-sponsors.md` |

### 07 — Data Readiness

| Requires | Produces |
| -------- | -------- |
| `05/track-list.md`, `06/final-problem-statements.md`, `06/dataset-inventory.md`, `04/track-committee-roster.md` | `07/data-readiness-matrix.md`, `07/data-access-plan.md`, `07/data-blockers-register.md` |

### 08 — Partnership and Sponsor Plan

| Requires | Produces |
| -------- | -------- |
| `01/city-sponsor-brief.md`, `02/event-charter.md`, `02/scope-boundaries.md`, `03/partner-register.csv`, `03/decision-maker-map.md`, `04/decision-rights-matrix.md`, `05/final-track-strategy.md` | `08/sponsor-tier-structure.md`, `08/sponsor-pipeline.csv`, `08/partnership-asks.md`, `08/fiscal-sponsor-agreement.md` |

### 09 — Community Outreach Plan

| Requires | Produces |
| -------- | -------- |
| `02/event-charter.md`, `02/scope-boundaries.md`, `03/stakeholder-map.md`, `03/partner-register.csv`, `05/final-track-strategy.md`, `05/track-rationale.md`, `06/final-problem-statements.md`, `06/track-context-briefs.md`, `08/sponsor-tier-structure.md`, `08/partnership-asks.md` | `09/outreach-plan.md`, `09/audience-segments.md`, `09/outreach-calendar.md`, `09/outreach-messages/` |

### 10 — Participant Experience Plan

| Requires | Produces |
| -------- | -------- |
| `02/event-charter.md`, `02/operating-principles.md`, `02/scope-boundaries.md`, `06/final-problem-statements.md`, `06/track-context-briefs.md`, `09/audience-segments.md` | `10/participant-journey.md`, `10/registration-flow.md`, `10/code-of-conduct.md`, `10/accessibility-plan.md` |

### 11 — Mentor and Volunteer Ops

| Requires | Produces |
| -------- | -------- |
| `03/partner-register.csv`, `05/track-list.md`, `09/audience-segments.md`, `10/participant-journey.md`, `10/registration-flow.md`, `10/code-of-conduct.md`, `10/accessibility-plan.md` | `11/mentor-roster.csv`, `11/volunteer-roster.csv`, `11/mentor-onboarding.md`, `11/volunteer-runbook.md`, `11/shift-schedule.md` |

### 12 — Event Operations Plan

| Requires | Produces |
| -------- | -------- |
| `02/event-charter.md`, `02/operating-principles.md`, `08/sponsor-tier-structure.md`, `08/sponsor-pipeline.csv`, `08/partnership-asks.md`, `08/fiscal-sponsor-agreement.md`, `09/outreach-plan.md`, `09/outreach-calendar.md`, `10/participant-journey.md`, `10/registration-flow.md`, `10/code-of-conduct.md`, `10/accessibility-plan.md`, `11/*` | `12/run-of-show.md`, `12/venue-plan.md`, `12/safety-plan.md`, `12/comms-tree.md`, `12/incident-response.md` |

### 13 — Technology Setup

| Requires | Produces |
| -------- | -------- |
| `02/scope-boundaries.md`, `05/track-list.md`, `06/final-problem-statements.md`, `06/track-context-briefs.md`, `06/dataset-inventory.md`, `07/data-readiness-matrix.md`, `07/data-access-plan.md`, `10/registration-flow.md`, `10/participant-journey.md`, `11/mentor-onboarding.md`, `12/run-of-show.md`, `12/venue-plan.md`, `12/comms-tree.md` | `13/tech-stack.md`, `13/slack-config.yaml`, `13/github-org-plan.md`, `13/ai-tooling-plan.md`, `13/tech-runbook.md` |

### 14 — Judging System

| Requires | Produces |
| -------- | -------- |
| `01/civic-priority-map.md`, `01/success-definition.md`, `02/event-charter.md`, `02/operating-principles.md`, `03/decision-maker-map.md`, `04/governance-model.md`, `04/track-committee-roster.md`, `04/decision-rights-matrix.md`, `05/final-track-strategy.md`, `05/track-list.md`, `05/track-rationale.md`, `06/final-problem-statements.md`, `06/track-context-briefs.md`, `07/data-readiness-matrix.md`, `08/sponsor-tier-structure.md`, `08/fiscal-sponsor-agreement.md`, `10/code-of-conduct.md`, `10/participant-journey.md`, `11/mentor-roster.csv`, `12/run-of-show.md`, `12/comms-tree.md`, `13/*` | `14/rubric.md`, `14/awards.md`, `14/judge-roster.md`, `14/judging-runbook.md`, `14/submission-spec.md` |

### 15 — AI-Assisted Evaluation

| Requires | Produces |
| -------- | -------- |
| `06/final-problem-statements.md`, `06/track-context-briefs.md`, `06/dataset-inventory.md`, `07/data-readiness-matrix.md`, `07/data-blockers-register.md`, `13/tech-stack.md`, `13/ai-tooling-plan.md`, `14/rubric.md`, `14/submission-spec.md` | `15/ai-eval-plan.md`, `15/evaluator-personas.md`, `15/implementation-reality-rubric.md`, `15/eval-runbook.md`, `15/results-package-spec.md` |

### 16 — Post-Event Pipeline

| Requires | Produces |
| -------- | -------- |
| `01/civic-priority-map.md`, `01/city-sponsor-brief.md`, `02/scope-boundaries.md`, `03/stakeholder-map.md`, `03/partner-register.csv`, `03/decision-maker-map.md`, `04/governance-model.md`, `04/track-committee-roster.md`, `04/decision-rights-matrix.md`, `05/final-track-strategy.md`, `05/track-list.md`, `06/final-problem-statements.md`, `06/open-questions-for-city-sponsors.md`, `07/data-readiness-matrix.md`, `07/data-access-plan.md`, `07/data-blockers-register.md`, `08/sponsor-pipeline.csv`, `14/rubric.md`, `14/awards.md`, `15/ai-eval-plan.md`, `15/evaluator-personas.md`, `15/implementation-reality-rubric.md`, `15/eval-runbook.md`, `15/results-package-spec.md` | `16/day-30-plan.md`, `16/city-champion-path.md`, `16/civic-working-session-plan.md`, `16/handoff-shortlist.md` |

### 17 — Open-Source Handoff

| Requires | Produces |
| -------- | -------- |
| `03/partner-register.csv`, `04/decision-rights-matrix.md`, `10/code-of-conduct.md`, `13/tech-stack.md`, `13/github-org-plan.md`, `14/awards.md`, `14/submission-spec.md`, `15/results-package-spec.md`, `16/handoff-shortlist.md`, `16/city-champion-path.md` | `17/oss-handoff-plan.md`, `17/license-policy.md`, `17/public-marketplace-listing.md`, `17/contributor-guide.md` |

### 18 — Retrospective and Next-Year Plan

| Requires | Produces |
| -------- | -------- |
| `01/success-definition.md`, `02/operating-principles.md`, `05/track-rationale.md`, `07/data-blockers-register.md`, `08/sponsor-pipeline.csv`, `09/outreach-plan.md`, `09/outreach-calendar.md`, `12/run-of-show.md`, `12/venue-plan.md`, `14/rubric.md`, `14/awards.md`, `14/judge-roster.md`, `14/judging-runbook.md`, `15/implementation-reality-rubric.md`, `16/day-30-plan.md`, `16/city-champion-path.md`, `16/civic-working-session-plan.md`, `17/oss-handoff-plan.md`, `17/license-policy.md`, `17/public-marketplace-listing.md` | `18/retrospective-report.md`, `18/lessons-log.md`, `18/next-year-charter-deltas.md`, `18/decision-records/` |

---

## Skills unlocked by each artifact

Inverse view — for each artifact, which skills become runnable when
it reaches `draft` or higher.

| Artifact | Skills unlocked |
| -------- | --------------- |
| `01/civic-priority-map.md` | 02, 05, 06, 14, 16 |
| `01/city-sponsor-brief.md` | 03, 08, 16 |
| `01/success-definition.md` | 02, 14, 18 |
| `02/event-charter.md` | 03, 04, 08, 09, 10, 12, 14, 17 |
| `02/operating-principles.md` | 04, 10, 12, 14, 18 |
| `02/scope-boundaries.md` | 05, 08, 09, 10, 13, 16 |
| `03/stakeholder-map.md` | 04, 05, 06, 08, 09, 16 |
| `03/partner-register.csv` | 04, 06, 08, 09, 11, 16, 17 |
| `03/decision-maker-map.md` | 04, 08, 14, 16 |
| `04/governance-model.md` | 05, 06, 14, 16 |
| `04/track-committee-roster.md` | 05, 06, 07, 14, 16 |
| `04/decision-rights-matrix.md` | 14, 16, 17 |
| `05/final-track-strategy.md` | 06, 07, 08, 09, 13, 14, 16 |
| `05/track-list.md` | 06, 07, 11, 13, 14, 16 |
| `05/track-rationale.md` | 09, 14, 18 |
| `06/final-problem-statements.md` | 07, 09, 10, 13, 14, 15, 16 |
| `06/track-context-briefs.md` | 09, 10, 13, 14, 15 |
| `06/dataset-inventory.md` | 07, 13, 15 |
| `07/data-readiness-matrix.md` | 13, 14, 15, 16 |
| `07/data-access-plan.md` | 13, 16 |
| `07/data-blockers-register.md` | 15, 16, 18 |
| `08/sponsor-tier-structure.md` | 09, 12, 14 |
| `08/sponsor-pipeline.csv` | 09, 12, 16, 18 |
| `08/partnership-asks.md` | 09, 12 |
| `08/fiscal-sponsor-agreement.md` | 12, 14 |
| `09/outreach-plan.md` | 10, 11, 12, 18 |
| `09/audience-segments.md` | 10, 11 |
| `09/outreach-calendar.md` | 12, 18 |
| `10/participant-journey.md` | 11, 12, 13, 14 |
| `10/registration-flow.md` | 11, 12, 13 |
| `10/code-of-conduct.md` | 11, 12, 14, 17 |
| `10/accessibility-plan.md` | 11, 12 |
| `11/mentor-roster.csv` | 12, 13, 14 |
| `11/volunteer-roster.csv` | 12 |
| `12/run-of-show.md` | 13, 14, 18 |
| `12/venue-plan.md` | 13, 18 |
| `12/comms-tree.md` | 13, 14 |
| `13/tech-stack.md` | 14, 15, 17 |
| `13/ai-tooling-plan.md` | 14, 15 |
| `13/slack-config.yaml` | 14 |
| `13/github-org-plan.md` | 14, 17 |
| `14/rubric.md` | 15, 16, 18 |
| `14/awards.md` | 16, 17, 18 |
| `14/submission-spec.md` | 15, 17 |
| `15/implementation-reality-rubric.md` | 16, 18 |
| `15/results-package-spec.md` | 16, 17 |
| `16/handoff-shortlist.md` | 17, 18 |
| `16/city-champion-path.md` | 17, 18 |
| `17/license-policy.md` | 18 |

---

## Cross-cycle dependencies

Skill 18 produces artifacts whose downstream consumer is **next
year's Skill 01**. The next-year charter deltas, lessons log, and
retrospective report explicitly feed the next year's civic alignment
work. The plugin treats year N+1 as a fresh run; it does not assume
any artifact from year N is automatically valid for year N+1, but it
strongly recommends loading them as `source_materials` for the
year N+1 artifacts.
