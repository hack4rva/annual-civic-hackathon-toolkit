# Examples

Worked example bundles. Each bundle is a real (redacted) cycle of planning,
shown for reference. They are not templates and not artifacts.

## Bundles

| Bundle | What it shows |
| ------ | -------------- |
| [richmond-2026/](richmond-2026/) | Year-1 of the Richmond Civic Hackathon (RVA Hacks 2026). Filled-in examples for Skills 01, 02, 03, 05, 06, 14. |

## Conventions

- One subdirectory per cycle, named `<city-slug>-<year>`.
- Every file inside carries `redacted: true` in its frontmatter so the
  validators never mistake an example for a canonical artifact under
  `artifacts/`.
- Files end in `.example.md` to make the role unambiguous.
- Status is always `approved` — examples are post-event reconstructions,
  not works in progress.
- PII (emails, phone, unannounced commitments) is stripped or aliased.

## How to use examples

Read the matching example before filling in a template. The example shows
the density, tone, and concreteness the validators look for. Then localize —
do not copy.

## How to contribute a new bundle

1. Run your cycle.
2. Redact contact-level PII and any non-public commitments.
3. Set every file's frontmatter to `redacted: true` and `status: approved`.
4. Add a `README.md` to your bundle naming the included skills.
5. Open a PR referencing which deltas this cycle suggests for the plugin
   (see `../planning-plugin/skills/18-retrospective-and-next-year-plan.skill.md`).
