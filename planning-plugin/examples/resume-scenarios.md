# Resume Scenarios

The plugin is designed so a user can drop in at any point. These three
scenarios show exactly what Skill 00 does (and what the next skill it routes
to does) in each case.

The behavior described here is normative: the plugin's resume logic is
expected to match these traces.

---

## Scenario A — Fresh repo

**State:** Empty repo. No `artifacts/`. No prior planning material.

**Trace:**

1. User invokes Skill 00.
2. Skill 00 scans the repo. Finds:
   - No `artifacts/` directory.
   - No normalization candidates.
3. Skill 00 creates:
   - `artifacts/00-plugin-orientation/planning-state.md` (status: `draft`).
   - `artifacts/status.md` (status: `draft`), with all canonical artifacts
     listed and every row set to `not-started`.
4. Recommendation: **Run Skill 01 next.**
5. The `planning-state.md` "Next step" section reads:
   > Run Skill 01 — no civic alignment in place. Pre-reqs:
   > - [ ] `artifacts/01-civic-alignment/civic-priority-map.md`
   > - [ ] `artifacts/01-civic-alignment/city-sponsor-brief.md`
   > - [ ] `artifacts/01-civic-alignment/success-definition.md`

**What does NOT happen:** Skill 00 does not invent a sponsor, a plan, or
priorities. It produces a status snapshot and points at the first real step.

---

## Scenario B — Partial prior work

**State:** Repo has:

- A `civic-priority-map.md` file in `artifacts/01-civic-alignment/`, status
  `approved`, reviewed by the named city liaison.
- A loose file named `team-roster.md` at repo root with an unstructured list
  of organizer names.
- No other artifacts.

**Trace:**

1. User invokes Skill 00.
2. Skill 00 scans. Finds:
   - One canonical artifact: `civic-priority-map.md` (status: `approved`).
   - One normalization candidate: `/team-roster.md`. Confidence: high. Likely
     target: Skill 04 (`governance-model.md`).
3. Skill 00 updates `planning-state.md` and `status.md`:
   - Skill 01 status: `partial` — 1 of 3 outputs present.
   - Skill 04 status: `not-started` — but a normalization candidate exists.
4. Skill 00 surfaces three options and asks the user:
   - **Option 1:** Run Skill 01 to fill in the two remaining outputs
     (`city-sponsor-brief.md`, `success-definition.md`). This is the critical
     path.
   - **Option 2:** Run Skill 03 (depends only on Skill 01's
     `city-sponsor-brief.md`, which is missing — flagged as blocked).
   - **Option 3:** Run a normalization pass over `/team-roster.md` first, so
     when Skill 04 runs later it has structured input ready. This does NOT
     promote the file to a canonical artifact yet.
5. User picks. Skill 00 records the choice (with reasoning) into the next-step
   block of `planning-state.md` and (if a normalization happened) into
   `artifacts/00-plugin-orientation/normalization-log.md`.

**What does NOT happen:** Skill 00 does not overwrite the `approved`
`civic-priority-map.md`. It does not normalize `team-roster.md` without
asking. It does not silently promote any candidate to a canonical artifact.

---

## Scenario C — Mid-event recovery

**State:** Event is in progress (or just finished). Repo has:

- A scattered set of artifacts: some `approved`, some `draft`.
- An unmerged Slack workflow config in `infra/slack-config.yaml` at the repo
  root.
- A `judging.sqlite` file in `data/` with submitted scores.
- The user's question is: *"What state are we in, and where do I pick up to
  run the post-event pipeline?"*

**Trace:**

1. User invokes Skill 00.
2. Skill 00 scans. Finds:
   - Skills 01-14: outputs present, mix of `approved` and `draft`.
   - Skill 13 normalization candidate: `infra/slack-config.yaml`
     → canonical at `artifacts/13-technology-setup/slack-config.yaml`.
   - Skill 14 evidence: `data/judging.sqlite` and `data/scores.csv` exist —
     submissions are real.
   - Skills 15-18: all `not-started`.
3. Skill 00 marks Skills 13-14 as `needs-review` if any output is still
   `draft`, and surfaces them as the highest-priority cleanup before moving
   forward.
4. Skill 00 recommends:
   - **Immediate:** Cleanup pass on Skill 13 (normalize the Slack config) and
     Skill 14 (verify submission spec matches what was actually used).
   - **Then:** Run Skill 15 (AI-assisted evaluation) to produce the structured
     post-event dataset before Skill 16's day-30 meeting.
5. `planning-state.md` "Next step" reads:
   > Run normalization for Skill 13 (slack-config.yaml). Then run Skill 15.
   > Skill 16 has a hard deadline tied to the day-30 City Hall innovation
   > meeting; see `artifacts/16-post-event-pipeline/day-30-plan.md` (currently
   > not-started).

**What does NOT happen:** Skill 00 does not auto-run Skill 15 (it requires
human review of the rubric weights and persona definitions). It does not
modify any `approved` artifact. It does not move `judging.sqlite` — that's an
operational data file, not a planning artifact.

---

## Invariants across all scenarios

- Skill 00 never modifies artifacts outside `artifacts/00-plugin-orientation/`
  and `artifacts/status.md`.
- Skill 00 never normalizes without asking.
- Skill 00 never overwrites `approved` artifacts.
- The "Next step" recommendation always names exactly one skill, with its
  prerequisites enumerated.
- If multiple paths are reasonable, Skill 00 surfaces them as options and
  defers to the user.
