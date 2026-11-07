# Validation Checks

Per-artifact validation checklists. A skill that creates or
normalizes an artifact runs the relevant checklist before marking the
artifact complete. If any check fails, the artifact stays `draft` (or
drops to `needs-review`) and the failing checks are reported.

Validation in v1 is **manual** — these are checklists, not scripts.
A future v2 may add automated validation; the checklist format here
is designed to translate cleanly into automated checks.

---

## Schema validation (every artifact)

Every artifact must satisfy these checks regardless of which skill
produced it. If any of these fail, the artifact is invalid.

- [ ] YAML frontmatter block is present at the top of the file
- [ ] Required fields present: `artifact_name`, `artifact_path`,
      `created_by_skill`, `status`, `date_created`,
      `date_last_updated`, `human_review_required`
- [ ] `artifact_path` matches the file's actual repo path
- [ ] `status` is one of: `not-started`, `draft`, `needs-review`,
      `approved`, `blocked`, `superseded`
- [ ] If `status` is `needs-review` or `approved`, `review_owner` is
      set to a real human name (not "TBD" or null)
- [ ] If `status` is `approved`, `approved_by` is set
- [ ] If `status` is `blocked`, `blockers:` is populated
- [ ] If `status` is `superseded`, `superseded_by` is set to an
      existing file
- [ ] `date_last_updated` is on or after `date_created`
- [ ] If `normalized_from` is set, the source path or URL is
      identifiable
- [ ] No PII appears in the body unless the artifact is explicitly a
      contact register

---

## Skill 01 — Civic Alignment

### `civic-priority-map.md`

- [ ] Names a single public strategic plan the event anchors to
      (e.g. mayor's action plan, comprehensive plan, CIP)
- [ ] Lists the city's named priorities or pillars verbatim from
      that plan
- [ ] For each priority, names a public-sector owner (department or
      office)
- [ ] Identifies which subset of priorities the hackathon will work
      against (full set or a subset, with rationale)
- [ ] References the plan's URL or document title and version

### `city-sponsor-brief.md`

- [ ] Names a single executive sponsor inside city government
- [ ] States the sponsor's title and office
- [ ] States what the sponsor has committed to publicly (yes/no
      verifiable statement)
- [ ] References the meeting or correspondence in which the
      commitment was made

### `success-definition.md`

- [ ] Lists at most three success goals
- [ ] Each goal is measurable (count, percentage, named outcome) or
      has a stated measurement plan
- [ ] Names who decides whether a goal was achieved
- [ ] Names the time horizon (event, 30-day, year-end)

---

## Skill 02 — Event Charter

### `event-charter.md`

- [ ] States the event's mission in one sentence
- [ ] References `civic-priority-map.md`
- [ ] References `success-definition.md`
- [ ] States the dates and venue (or "TBD" with a target date)
- [ ] States the expected scale (participants, teams, tracks)

### `operating-principles.md`

- [ ] Lists three to seven principles
- [ ] Each principle is action-oriented, not aspirational
- [ ] Each principle includes an example of a tie it would break

### `scope-boundaries.md`

- [ ] Lists what the event will do
- [ ] Lists what the event will explicitly not do
- [ ] References the operating principles that justify each
      boundary

---

## Skill 03 — Stakeholder Map

### `stakeholder-map.md`

- [ ] Groups stakeholders into categories (city, civic, sponsor,
      participant, partner, vendor)
- [ ] For each stakeholder, states their interest in the event
- [ ] For each stakeholder, states the level of engagement expected
      (inform / consult / collaborate / decide)

### `partner-register.csv`

- [ ] Columns include: name, organization, role, contact, category,
      pillar (if pillar-specific), commitment status
- [ ] Sidecar `partner-register.csv.meta.yaml` is present
- [ ] No row has all blank fields
- [ ] No row claims a commitment without `commitment status` ==
      `confirmed` plus a date

### `decision-maker-map.md`

- [ ] For each major decision domain, names the decider
- [ ] Decision domains include at minimum: city alignment, sponsor
      commitments, judging rules, prize structure, public
      communications, legal sign-off, technology choices

---

## Skill 04 — Governance Model

### `governance-model.md`

- [ ] Describes the organizing body's structure
- [ ] Names the operational leads for each major function
- [ ] States meeting cadence and decision-making process

### `track-committee-roster.md`

- [ ] One committee per track in `track-list.md`
- [ ] Each committee has at least one city ally and one civic
      partner
- [ ] Each committee has a named lead

### `decision-rights-matrix.md`

- [ ] Lists decision domains
- [ ] For each domain, identifies who recommends, who decides, who
      is informed
- [ ] No domain has more than one decider

---

## Skill 05 — Track Strategy

### `final-track-strategy.md`

- [ ] Defines the track structure (count, naming convention)
- [ ] References civic priorities each track maps to
- [ ] States the rationale for track count (why this many)

### `track-list.md`

- [ ] One section per track
- [ ] Each section has: track name, one-sentence description, public
      priority it maps to, owning committee from
      `track-committee-roster.md`

### `track-rationale.md`

- [ ] Documents tracks considered and not chosen, with reasons
- [ ] Documents the consultation process that produced the final
      list

---

## Skill 06 — Problem Statement Development

### `final-problem-statements.md`

- [ ] Two problem statements per track (one practical, one
      blue-sky), or other count justified in
      `track-rationale.md`
- [ ] Each problem statement has: title, user, problem, why it
      matters, what would good look like, owning track
- [ ] Each statement references at least one data source from
      `dataset-inventory.md`
- [ ] No statement names a specific solution

### `track-context-briefs.md`

- [ ] One brief per track
- [ ] Each brief explains the civic context and prior work
- [ ] Each brief lists the data sources and city allies for that
      track

### `dataset-inventory.md`

- [ ] One row per dataset
- [ ] Columns include: name, owner, public/restricted, format, URL
      or location, access path, refresh cadence, known limitations

### `open-questions-for-city-sponsors.md`

- [ ] Each open question names which city office or person can
      answer it
- [ ] Each question references which problem statement or track it
      relates to

---

## Skill 07 — Data Readiness

### `data-readiness-matrix.md`

- [ ] Rows: one per dataset from `dataset-inventory.md`
- [ ] Columns include: exists?, accessible?, format usable?, refresh
      cadence acceptable?, known blockers
- [ ] Every "no" cell is paired with a row in
      `data-blockers-register.md`

### `data-access-plan.md`

- [ ] For each dataset, names the access path (API, file dump, FOIA,
      partner relay)
- [ ] States the time-to-access estimate
- [ ] Names the person or office providing access

### `data-blockers-register.md`

- [ ] One blocker per row
- [ ] Each blocker has: description, which datasets it affects,
      proposed workaround, owner, status

---

## Skill 08 — Partnership and Sponsor Plan

### `sponsor-tier-structure.md`

- [ ] Defines tiers (number and naming)
- [ ] For each tier: cost, benefits, capacity (how many at this
      tier)

### `sponsor-pipeline.csv`

- [ ] Columns: name, contact, tier sought, status (prospect,
      contacted, in-talks, confirmed, declined), next step, owner
- [ ] Sidecar `.meta.yaml` present

### `partnership-asks.md`

- [ ] Lists in-kind asks (venue, food, AV, mentors, prizes)
- [ ] For each ask: who, what, status, owner

### `fiscal-sponsor-agreement.md`

- [ ] Names the fiscal sponsor
- [ ] References the signed agreement (path or external URL)
- [ ] States the percentage taken by the fiscal sponsor
- [ ] **Legal review required.** Status cannot be `approved` without
      `approved_by` naming legal counsel or municipal staff.

---

## Skill 09 — Community Outreach Plan

### `outreach-plan.md`

- [ ] Names the target audience segments
- [ ] Names the channels for each segment
- [ ] States the timeline

### `audience-segments.md`

- [ ] Each segment has: name, size estimate, characteristics, what
      they care about, where they are reachable

### `outreach-calendar.md`

- [ ] One row per outbound activity
- [ ] Columns: date, channel, audience, owner, status

---

## Skill 10 — Participant Experience Plan

### `participant-journey.md`

- [ ] Maps the participant's experience from registration through
      post-event follow-up
- [ ] Names the moments of friction and the mitigation

### `registration-flow.md`

- [ ] Describes how participants register
- [ ] Describes how team leads register on behalf of teams
- [ ] States the pricing or paywall structure with rationale
- [ ] Describes refund and accommodation policy

### `code-of-conduct.md`

- [ ] Defines prohibited conduct
- [ ] Defines reporting mechanism
- [ ] Defines enforcement process
- [ ] **Legal review required.**

### `accessibility-plan.md`

- [ ] Addresses physical access (mobility, sensory)
- [ ] Addresses dietary access
- [ ] Addresses language access if relevant to the city's
      population
- [ ] Names an accessibility contact

---

## Skill 11 — Mentor and Volunteer Ops

### `mentor-roster.csv`

- [ ] Columns: name, organization, expertise, track preference,
      shift availability, contact, status
- [ ] Sidecar `.meta.yaml` present

### `volunteer-roster.csv`

- [ ] Columns: name, role, shift, contact, status
- [ ] Sidecar `.meta.yaml` present

### `mentor-onboarding.md`

- [ ] Describes mentor expectations
- [ ] Describes the code of conduct expectation
- [ ] Describes how mentors get matched to teams

### `volunteer-runbook.md`

- [ ] One section per volunteer role
- [ ] Each section: tasks, escalation path, hand-off procedure

### `shift-schedule.md`

- [ ] One row per shift
- [ ] Columns: time, role, owner, backup, notes

---

## Skill 12 — Event Operations Plan

### `run-of-show.md`

- [ ] One row per agenda item across all three days
- [ ] Columns: time, item, owner, location, notes
- [ ] Includes setup and teardown windows

### `venue-plan.md`

- [ ] Floor plan or room list
- [ ] Capacity per room
- [ ] AV and connectivity per room

### `safety-plan.md`

- [ ] Emergency contacts
- [ ] Evacuation procedure
- [ ] Medical incident procedure
- [ ] **Legal review required.**

### `comms-tree.md`

- [ ] Hierarchy of who escalates to whom during the event
- [ ] Includes after-hours contacts

### `incident-response.md`

- [ ] Defines what counts as an incident
- [ ] Defines reporter, responder, decider for each incident
      category
- [ ] **Legal review required.**

---

## Skill 13 — Technology Setup

### `tech-stack.md`

- [ ] One row per chosen tool
- [ ] Columns: tool, purpose, cost, complexity, why chosen,
      alternatives evaluated

### `slack-config.yaml`

- [ ] References a real Slack provisioning tool (path or external)
- [ ] `_meta:` block present with required fields

### `github-org-plan.md`

- [ ] Names the GitHub organization
- [ ] States the repo structure
- [ ] States the access and permissions model

### `ai-tooling-plan.md`

- [ ] Names the primary and fallback AI tools
- [ ] States the budget cap
- [ ] States the data-handling policy for AI tools

### `tech-runbook.md`

- [ ] Setup steps for each tool
- [ ] On-call rotation if applicable
- [ ] Known issues from prior events

---

## Skill 14 — Judging System

### `rubric.md`

- [ ] Lists the scoring categories
- [ ] States the scale (1–5 or other)
- [ ] States the weighting per award

### `awards.md`

- [ ] Lists each award
- [ ] For each: name, criteria, weights, prize value (cash or
      otherwise)

### `judge-roster.md`

- [ ] One row per judge
- [ ] Each row: name, affiliation, track expertise, attendance
      status

### `judging-runbook.md`

- [ ] Live judging cadence (minutes per team, format)
- [ ] Scoring tool used
- [ ] Tiebreak procedure
- [ ] Result-disclosure procedure

### `submission-spec.md`

- [ ] States the submission format (video length, link count, demo
      requirements)
- [ ] States the deadline
- [ ] States how submissions reach judges

---

## Skill 15 — AI-Assisted Evaluation

### `ai-eval-plan.md`

- [ ] States what AI evaluation adds beyond live judging
- [ ] Names the model(s) used and version
- [ ] States data-handling rules for submissions sent to AI tools

### `evaluator-personas.md`

- [ ] One persona per role being modeled
- [ ] Each persona: name, lens, what they would flag, sample prompt

### `implementation-reality-rubric.md`

- [ ] Defines survivability dimensions
- [ ] States scoring scale per dimension
- [ ] States how scores roll up to a tier

### `eval-runbook.md`

- [ ] Steps to run the AI evaluation
- [ ] Steps to validate AI outputs against a held-out human review

### `results-package-spec.md`

- [ ] States what gets packaged for the City and for participants
- [ ] States the public vs. private split

---

## Skill 16 — Post-Event Pipeline

### `day-30-plan.md`

- [ ] States the day-30 announcement date
- [ ] States what the announcement contains
- [ ] Names the city stakeholders the announcement is sent to

### `city-champion-path.md`

- [ ] Describes how the City reviews ideas
- [ ] States the criteria for "championed"
- [ ] States what happens after championing

### `civic-working-session-plan.md`

- [ ] States the session format (per-idea walkthrough length,
      participants)
- [ ] States who is and is not in the room
- [ ] States the expected outputs

### `handoff-shortlist.md`

- [ ] Lists the ideas being handed off
- [ ] For each: title, team, problem statement, status, owner
- [ ] No idea on the list has `status: blocked`

---

## Skill 17 — Open-Source Handoff

### `oss-handoff-plan.md`

- [ ] States the repo structure
- [ ] States the licensing decision
- [ ] States the maintenance expectations post-event

### `license-policy.md`

- [ ] Names the chosen license
- [ ] States exceptions (assets, datasets)
- [ ] **Legal review required.**

### `public-marketplace-listing.md`

- [ ] Defines the structure of public per-idea listings
- [ ] States what is and is not public

### `contributor-guide.md`

- [ ] Defines how outside contributors engage
- [ ] References the code of conduct

---

## Skill 18 — Retrospective and Next-Year Plan

### `retrospective-report.md`

- [ ] Compares actual outcomes to `success-definition.md`
- [ ] Lists what worked, what didn't, what to change
- [ ] Names contributors to the retrospective

### `lessons-log.md`

- [ ] One row per lesson
- [ ] Each lesson: category, observation, recommendation, owner

### `next-year-charter-deltas.md`

- [ ] Lists proposed changes to the charter for next year
- [ ] References the lessons supporting each change

### `decision-records/`

- [ ] At least one decision record for each load-bearing decision
      flagged in the retrospective
- [ ] Each record uses ADR format: context, decision, consequences

---

## Cross-artifact consistency checks

These run after individual artifact validation. They catch
inconsistencies between artifacts that individually look fine.

- [ ] Every track in `track-list.md` has a committee in
      `track-committee-roster.md`
- [ ] Every track has at least one problem statement in
      `final-problem-statements.md`
- [ ] Every problem statement references at least one dataset that
      appears in `dataset-inventory.md`
- [ ] Every dataset in `dataset-inventory.md` has a row in
      `data-readiness-matrix.md`
- [ ] Every "no" cell in `data-readiness-matrix.md` is paired with a
      blocker in `data-blockers-register.md`
- [ ] Every award in `awards.md` is referenced in `rubric.md` with
      a weighting profile
- [ ] Every judge in `judge-roster.md` has expertise mapped to at
      least one track
- [ ] Every shift in `shift-schedule.md` has a named owner from
      `mentor-roster.csv` or `volunteer-roster.csv`
- [ ] `participant-journey.md`'s registration step matches
      `registration-flow.md`
- [ ] `code-of-conduct.md` is referenced from
      `participant-journey.md`, `mentor-onboarding.md`, and
      `contributor-guide.md`
- [ ] The fiscal sponsor in `fiscal-sponsor-agreement.md` is in
      `partner-register.csv`
- [ ] `handoff-shortlist.md` only references ideas whose
      submissions are in `submission-spec.md`'s expected format
- [ ] No artifact references a path that does not exist

A failing cross-artifact check does not necessarily mean an artifact
is wrong; it may mean two artifacts disagree. The skill reports the
conflict and asks the user to resolve.
