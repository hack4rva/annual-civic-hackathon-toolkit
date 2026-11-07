# Annual Civic Hackathon Toolkit

The executable companion to the **Richmond Civic Hackathon Replication
Toolkit**. Another city can fork this repository, run the included
planning skills, and end up with the same set of filled-in planning
artifacts Richmond used to run RVA Hacks 2026 — adapted to its own
civic priorities, partners, and data.

The narrative version of the toolkit (the "why" and the operating
sequence) is published at **[rvahacks.org/toolkit](https://rvahacks.org/toolkit)**.
This repository is the "how" — the templates, the skills, and one
worked Richmond example.

---

## What's in here

| Directory | What it is | First read |
| --- | --- | --- |
| [`templates/`](templates/) | 79 city-neutral planning artifact templates, organized by skill (19 skill directories, `00`–`18`). Intentionally TODO-heavy. | [templates/README.md](templates/README.md) |
| [`examples/`](examples/) | Worked example bundles from real cycles. Currently one: `richmond-2026/` (12 example artifacts across Skills 01, 02, 03, 05, 06, 14). | [examples/README.md](examples/README.md) |
| [`artifacts/`](artifacts/) | Where **your** city's filled-in planning artifacts land. Starts empty. | [artifacts/README.md](artifacts/README.md) |
| [`planning-plugin/`](planning-plugin/) | The 19 numbered, dependency-aware AI planning skills that turn templates into artifacts. The brain of the repo. | [planning-plugin/README.md](planning-plugin/README.md) |

---

## Where to start

Pick the path that matches what you're trying to do.

**"I'm planning a civic hackathon in my city and want to use this end
to end."**
Read [`planning-plugin/README.md`](planning-plugin/README.md), then run
Skill 00 (Plugin Orientation) from
[`planning-plugin/skills/00-plugin-orientation.skill.md`](planning-plugin/skills/00-plugin-orientation.skill.md).
It scans your repo, locates anything that looks like existing planning
work, and tells you which skill to run next.

**"I want to see what a filled-in artifact looks like before I start."**
Read [`examples/richmond-2026/`](examples/richmond-2026/). It shows
the density, tone, and concreteness a finished artifact should reach.
Localize — do not copy.

**"I already have planning notes; I just need a blank template for one
skill."**
Go straight to [`templates/`](templates/) and pick the skill
subdirectory you want. Each template carries the required frontmatter
schema and section headings.

**"I want to understand the model before doing anything else."**
The narrative version is at
[rvahacks.org/toolkit](https://rvahacks.org/toolkit). It covers the
operating architecture, the four organizing tenets, and what worked
and didn't in Richmond's first year.

---

## Repo at a glance

```
annual-civic-hackathon-toolkit/
├── README.md                    ← you are here
├── planning-plugin/             ← 19 skills, dependency map, schemas
│   └── skills/                  ← 00 … 18
├── templates/                   ← 79 blank templates, one folder per skill
├── examples/
│   └── richmond-2026/           ← 12 worked artifacts (Skills 01, 02, 03, 05, 06, 14)
└── artifacts/                   ← your city's filled-in work lives here
```

---

## Origin

This toolkit codifies the operating sequence Richmond used to run RVA
Hacks 2026, generalized so other cities can adapt it. It does **not**
assume Richmond-specific civic priorities, partners, or platforms
apply elsewhere — the Richmond example is reference material, never a
default.

The model was developed by the RVA Hacks 2026 organizing team in
collaboration with the City of Richmond Mayor's Office.

---

## Status

| | |
| --- | --- |
| Version | v0.1 — initial publish, May 2026 |
| Stability | Pre-1.0. Expect breaking changes to skill interfaces, artifact schemas, and directory layout. |
| License | **TODO** — none yet (see below). |

A `LICENSE` file is intentionally absent at first publish. Before 1.0
we will commit one — likely MIT or Apache 2.0 for the
planning-plugin skill text, and CC BY-SA 4.0 for the example-artifact
text. Until that choice is made, treat the contents as "shared with
permission, no warranty." Don't republish under a different name and
don't strip attribution.

---

## Contributing

The intended feedback loop is: another city runs its cycle, then opens
a PR with the deltas it suggests to the plugin. The
retrospective-and-next-year skill
([Skill 18](planning-plugin/skills/18-retrospective-and-next-year-plan.skill.md))
formalizes that loop.

For now:

1. Open an issue describing what's wrong, missing, or so city-specific
   that it prevents reuse.
2. If you have a worked example bundle from your own cycle, see
   [`examples/README.md`](examples/README.md) for redaction rules,
   frontmatter requirements, and PR conventions.
3. PRs against `planning-plugin/skills/*.skill.md` should bump the
   skill's version in its YAML frontmatter and add a changelog entry.
