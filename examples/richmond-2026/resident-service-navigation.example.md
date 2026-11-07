---
artifact_name: resident-service-navigation.md
artifact_path: artifacts/06-problem-statement-development/a-thriving-city-hall/01-resident-service-navigation.md
created_by_skill: 06-problem-statement-development
status: approved
review_owner: Michael Kolbe
date_created: 2025-12-12
date_last_updated: 2026-03-15
human_review_required: true
redacted: true
source_materials: []
open_questions: []
version: 1.0.0
problem_type: practical
track: a-thriving-city-hall
city_ally: DIT-aligned 311 / AvePoint liaison (redacted)
civic_partner: redacted
---

# Resident Service Navigation

## Problem

Richmond residents often don't know which City service or department handles their request. Calls and requests get routed to the wrong place, slowing response and eroding trust.

## Why this matters

The default surface for resident requests today is the 311 / AvePoint stack, plus a tangle of department-specific sites. Residents whose first guess is wrong end up bouncing between channels, and staff spend time re-routing instead of resolving.

## Who owns this inside government

- **City ally (named):** DIT-aligned liaison (redacted), with named 311 / AvePoint contact.
- **Public commitment:** confirmed at off-site committee meeting; documented in track-committee-roster.md.

## Data needed

- 311 / AvePoint service catalog (department, category, intake form).
- Historic call / ticket routing data (anonymized).
- Public-facing service taxonomy on richmondgov.com.

## What "good" looks like

- A prototype that takes a plain-language resident description and returns the most-likely service + department + intake link, with confidence.
- A read on which categories are most often mis-routed, so the City can fix the underlying taxonomy.

## Constraints

- **Legal / policy:** Administrative Regulation 2.13 (AR 2.13) governs AI use; DIT oversight required for any AI feature touching City systems.
- **Privacy:** No PII in submitted ticket data; teams work from a sanitized export.
- **Tech / platform:** AvePoint on Dynamics 365 has no public API for routing — teams cannot integrate live with 311. Prototypes are offline / standalone.

## Out of scope

- Building a replacement for 311 / AvePoint.
- Anything that requires write access to City systems.
- Real-time integration; the platform doesn't support it.

## Open questions for city sponsors

(closed pre-event — see open-questions-for-city-sponsors.md)
