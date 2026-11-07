# Planning Plugin — Delivery Report

This report answers, in order, the seven questions the original prompt closes
with.

## 1. Files and directories created

Top-level layout under `annual-civic-hackathon-toolkit/`:

```
annual-civic-hackathon-toolkit/
├── planning-plugin/
│   ├── README.md
│   ├── DELIVERY_REPORT.md             ← this file
│   ├── dependency-map.md
│   ├── artifact-index.md
│   ├── artifact-schema/
│   │   ├── frontmatter.schema.md
│   │   └── status.schema.md
│   ├── normalization/
│   │   └── normalization-guide.md
│   ├── validation/
│   │   └── checks.md
│   ├── examples/
│   │   └── resume-scenarios.md
│   └── skills/
│       ├── 00-plugin-orientation.skill.md
│       ├── 01-civic-alignment.skill.md
│       ├── 02-event-charter.skill.md
│       ├── 03-stakeholder-map.skill.md
│       ├── 04-governance-model.skill.md
│       ├── 05-track-strategy.skill.md
│       ├── 06-problem-statement-development.skill.md
│       ├── 07-data-readiness.skill.md
│       ├── 08-partnership-and-sponsor-plan.skill.md
│       ├── 09-community-outreach-plan.skill.md
│       ├── 10-participant-experience-plan.skill.md
│       ├── 11-mentor-volunteer-ops.skill.md
│       ├── 12-event-operations-plan.skill.md
│       ├── 13-technology-setup.skill.md
│       ├── 14-judging-system.skill.md
│       ├── 15-ai-assisted-evaluation.skill.md
│       ├── 16-post-event-pipeline.skill.md
│       ├── 17-open-source-handoff.skill.md
│       └── 18-retrospective-and-next-year-plan.skill.md
│
├── templates/                       ← 78 template files, one subdir per skill
│   ├── 00-plugin-orientation/  …    (2 files)
│   ├── 01-civic-alignment/      …   (3 files)
│   ├── 02-event-charter/        …   (3 files)
│   ├── 03-stakeholder-map/      …   (4 files incl. CSV + meta YAML)
│   ├── 04-governance-model/     …   (3 files)
│   ├── 05-track-strategy/       …   (3 files)
│   ├── 06-problem-statement-development/ (6 files)
│   ├── 07-data-readiness/       …   (3 files)
│   ├── 08-partnership-and-sponsor-plan/ (5 files incl. CSV + meta)
│   ├── 09-community-outreach-plan/  …  (4 files)
│   ├── 10-participant-experience-plan/ (4 files)
│   ├── 11-mentor-volunteer-ops/ …   (7 files incl. CSV pairs)
│   ├── 12-event-operations-plan/    (5 files)
│   ├── 13-technology-setup/         (5 files incl. slack-config YAML)
│   ├── 14-judging-system/           (5 files)
│   ├── 15-ai-assisted-evaluation/   (5 files)
│   ├── 16-post-event-pipeline/      (4 files)
│   ├── 17-open-source-handoff/      (4 files)
│   └── 18-retrospective-and-next-year-plan/ (4 files)
│
├── examples/
│   └── richmond-2026/               ← worked examples for Skills 01, 02, 03, 05, 06, 14
│       ├── README.md
│       ├── civic-priority-map.example.md
│       ├── city-sponsor-brief.example.md
│       ├── success-definition.example.md
│       ├── operating-principles.example.md
│       ├── stakeholder-map.example.md
│       ├── final-track-strategy.example.md
│       ├── track-list.example.md
│       ├── final-problem-statements.example.md
│       ├── resident-service-navigation.example.md
│       ├── youth-employment-pathways.example.md
│       ├── rubric.example.md
│       └── awards.example.md
│
└── artifacts/                       ← intentionally empty; each city fills this in
```

Totals: 119 markdown / CSV / YAML files across 39 directories. Skills: 19.
Templates: 78. Worked examples: 12.

## 2. Numbered skills created

All 19 skills are present, each with the full frontmatter schema and the
operational sections (purpose, lifecycle stage, prerequisites, inputs,
outputs, search behavior, validation, normalization, step-by-step procedure,
user interaction rules, completion criteria, failure modes, templates used,
downstream skills, example invocation, changelog):

| # | Skill |
| - | ----- |
| 00 | Plugin Orientation |
| 01 | Civic Alignment |
| 02 | Event Charter |
| 03 | Stakeholder Map |
| 04 | Governance Model |
| 05 | Track Strategy |
| 06 | Problem Statement Development |
| 07 | Data Readiness |
| 08 | Partnership and Sponsor Plan |
| 09 | Community Outreach Plan |
| 10 | Participant Experience Plan |
| 11 | Mentor & Volunteer Ops |
| 12 | Event Operations Plan |
| 13 | Technology Setup |
| 14 | Judging System |
| 15 | AI-Assisted Evaluation |
| 16 | Post-Event Pipeline |
| 17 | Open Source Handoff |
| 18 | Retrospective & Next-Year Plan |

## 3. Artifact dependency model

The dependency model has three layers:

- **`dependency-map.md`** — the canonical graph. For each skill, names
  required and optional prerequisite artifacts, outputs, and downstream
  skills. Includes a critical-path summary and an inverse view (which
  artifacts unlock which skills).
- **`artifact-index.md`** — per-artifact view. Each canonical artifact lists
  its path, the producing skill, the consuming skills, whether it's required
  or optional, its format, and whether human review is required.
- **`artifacts/status.md`** — the rolling status snapshot that Skill 00
  produces and every later skill updates. Schema in
  `artifact-schema/status.schema.md`.

The critical path is:

```
01 → 02 → 04 → 05 → 06 → 07 → 13 → 14 → 15 → 16 → 17 → 18
        \
         → 03 → 08 → 09 → 10 → 11 → 12
```

(See `dependency-map.md` for the full graph, soft dependencies, and
year-N+1 cross-cycle deps.)

## 4. How the skills chain together

Each skill is a closed-loop operating procedure with the same shape:

1. **Search.** Look in the canonical artifact path first, then a defined set
   of fallback paths (toolkit `templates/`, `docs/`, repo-root markdown,
   `examples/`, the parent `2026-annual-hackathon/` repo for cross-cycle
   reference, and user-pointed paths).
2. **Validate.** Against `validation/checks.md` and the frontmatter schema.
   Statuses come from a single fixed vocabulary
   (`not-started`, `draft`, `needs-review`, `approved`, `blocked`,
   `superseded`).
3. **Normalize.** If a candidate exists but is in the wrong shape, follow
   `normalization/normalization-guide.md`. The original source is preserved
   as `source_materials` in the new artifact's frontmatter.
4. **Block on missing prerequisites.** The skill states exactly which
   artifact is missing, which paths were searched, and what next move is
   acceptable (run the upstream skill, point at an existing file, or upload).
   It does not invent missing inputs.
5. **Produce outputs.** Concrete files at predictable, canonical paths under
   `artifacts/NN-skill-id/`.
6. **Update status.** Updates `artifacts/status.md` to reflect what changed.
7. **Recommend next step.** Names exactly one downstream skill, with its
   prerequisites enumerated.

Skill 00 is the entry point for any session — fresh, partial, or resuming.
`examples/resume-scenarios.md` traces all three cases end-to-end.

## 5. Assumptions made

These were necessary to lock the plugin's shape; please correct any that
don't match your intent.

1. **Skill granularity.** 19 skills was chosen as the smallest number that
   keeps each skill coherent without merging unrelated concerns. The prompt
   permitted adding more; I did not.
2. **Templates vs. artifacts vs. examples is strictly enforced.** Templates
   live under `templates/`, are blank, city-neutral, and never carry an
   `approved` status. Artifacts live under `artifacts/` and are city-specific
   working products. Examples live under `examples/<event-slug>/` and carry
   `redacted: true` so they can never be mistaken for live artifacts.
3. **PII handling.** Contact-level information (emails, phone numbers) is
   restricted to two CSV artifacts (`03/partner-register.csv` and
   `08/sponsor-pipeline.csv`) and is never duplicated into narrative
   markdown. The sidecar `*.meta.template.yaml` files document this.
4. **Richmond is one worked example, not the canonical event.** The Richmond
   2026 bundle covers Skills 01, 02, 03, 05, 06, 14. I did not write
   examples for every skill — the spec required a "Richmond example
   folder", not a complete cycle reproduction.
5. **AI eval pattern.** Skill 15 is grounded in the multi-agent annotation
   (MAFA) pattern, with arXiv:2505.13668 cited and the originating institution
   noted as JP Morgan Chase. If the originating attribution should be other
   than JPMC, please correct in `templates/15-ai-assisted-evaluation/`.
6. **Per-message vs. aggregate artifacts.** Where a skill needs both a
   per-item template (e.g., one problem statement) and an aggregate template
   (e.g., the final problem-statement roster), both are provided.
7. **No skills overwrite `approved` artifacts.** Late changes go through
   `decision-record.md` (Skill 18). This was an unstated requirement of the
   status model; making it explicit here.

## 6. Missing templates or unclear repo areas

- **Empty `annual-civic-hackathon-toolkit/` at start of this session.** The
  prompt said templates were already cloned in. They were not — the
  directory existed but contained no templates. I created the full templates
  set from scratch. If the canonical toolkit templates exist in a separate
  place (a public hack4rva repo, for example), the templates I created
  should be reconciled against that source before the plugin is published.
- **`outreach-messages/` folder.** Skill 09 produces per-message files at
  `artifacts/09-community-outreach-plan/outreach-messages/<segment>-<channel>-<NN>.md`,
  but only one template (`outreach-message.template.md`) covers them. If the
  city wants channel-specific templates (email vs. social vs. press), they
  should be added as siblings.
- **`public-marketplace-listing` UI.** Skill 17 produces per-team listings,
  but the actual marketplace site is out of scope. The artifact format is
  the contract; the UI is the city's choice.
- **Year-N+1 archive convention.** The schema notes that a prior cycle's
  artifacts move to `artifacts/archive/<year-N>/`, but the migration tooling
  is not part of this delivery.
- **No mermaid/diagram source files for the plugin itself.** The replication
  toolkit has diagrams; the plugin does not. If a top-level "skill flow"
  diagram is desired, it should be added to `planning-plugin/`.

## 7. Human review required before public use

These items must be reviewed by a named human (typically with the role
indicated) before the plugin is used to plan a real event:

| Area | Reviewer (role) | What they're checking |
| ---- | ---------------- | ----------------------- |
| Skill 01 outputs (civic priority map, city sponsor brief, success definition) | civic liaison + organizing lead | Government plan citations, sponsor commitments, success criteria are defensible |
| Skill 02 (event charter + operating principles + scope boundaries) | organizing lead + sponsor | Charter language and out-of-scope claims |
| Skill 04 (governance model + decision rights matrix) | organizing lead + fiscal sponsor | RACI accuracy; bottleneck people identified |
| Skill 06 (problem statements) | each track's city ally | Public-facing wording; data assumptions; out-of-scope claims |
| Skill 07 (data readiness + access plan) | DIT or equivalent | Privacy posture, licensing, security |
| Skill 08 (sponsor tier structure, fiscal sponsor agreement) | fiscal sponsor + legal counsel | Money flow, W-9 handling, decline criteria |
| Skill 09 (every outreach message) | comms lead | Public-facing copy; tone; named partners |
| Skill 10 (code of conduct, accessibility plan) | organizing lead + legal counsel | Enforceability, ADA compliance, reporting paths |
| Skill 12 (safety plan, incident response) | organizing lead + venue safety officer | Medical, security, evacuation, severity ladder |
| Skill 13 (AI tooling plan) | DIT or equivalent | AR 2.13-style policy compliance; data-handling norms |
| Skill 14 (rubric, awards, judging runbook) | organizing lead + judging coordinator | Locked before kickoff; transparent to participants |
| Skill 15 (AI eval plan, persona definitions, implementation-reality rubric) | civic liaison | The AI evaluation doesn't override human judging; bias mitigation is real |
| Skill 16 (city champion path, civic working session plan, handoff shortlist) | city sponsor + civic working partners | Ownership claims and post-event commitments |
| Skill 17 (license policy, public marketplace listings, contributor guide) | legal counsel + each team for their listing | License choice, opt-out path, public statements |
| Skill 18 (retrospective, decision records) | organizing lead | Honest accounting; deltas tied to specific skills |

A `human_review_required: true` flag on an artifact's frontmatter means it
cannot be promoted past `needs-review` until a named reviewer signs off and
the artifact's `Reviewer` field in `artifacts/status.md` is populated.
