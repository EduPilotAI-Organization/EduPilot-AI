# EduPilot AI — Scope Change Record

**Date:** 18 December 2026
**Decision by:** Mohamed Khaled Hassan, Project Owner
**Status:** Approved scope change. This record is the explicit reclassification
required by BRD v1.2 section 5.4 and business rule BR-21. The BRD document
itself is not edited by this record; a future BRD v1.3 should fold this
decision in.

## Decision

The following modules, which BRD v1.2 placed out of the initial release or
did not mention, are **in scope** for EduPilot AI, as planned in the team's
Development Versions plan (v0.1–v1.0):

1. **Coding assessment with secure sandbox (v0.7)** — coding questions in the
   question bank, code submission and isolated execution, automated test
   cases (sample/hidden), time/CPU/memory limits, restricted filesystem and
   network access. This supersedes the out-of-scope statements in BRD v1.2
   sections 5.4 and 6.5 ("Programming and coding assessments are future
   enhancements") for this module only.
2. **AI-assisted team formation (v0.8)** — project opportunities, student
   team profiles with skills/interests, teams of at most six, optional named
   positions, applications with leader accept/decline, and consent-gated GPA
   sharing for team matching. BRD v1.2 does not mention team formation or
   GPA collection; this record brings both into scope.
3. **Indoor navigation (v0.9)** — buildings, floors, indoor maps, locations,
   and a navigation graph with Dijkstra/A* shortest-path routing and route
   instructions. This supersedes the out-of-scope statements in BRD v1.2
   sections 5.4 and 6.8 (indoor turn-by-turn navigation/wayfinding) for this
   module only.

All other BRD v1.2 scope statements, priorities, business rules and open
decisions remain in force unchanged.

## GPA authorisation gate (v0.8)

GPA is sensitive academic data. Before team formation goes live, BOTH of the
following must hold:

- **Student consent:** explicit, per-student consent to store and share GPA
  for team matching (`student_team_profiles.share_gpa_consent` with
  `gpa_consent_at`). Withdrawing consent erases the stored GPA immediately.
  GPA is never the sole acceptance criterion; skills and interests are
  considered alongside it.
- **University authorisation:** the university authorises the use of GPA for
  team matching, per BRD v1.2 section 10.4. Student consent alone is not
  sufficient. This authorisation is a release gate for v0.8: the feature
  does not go live for a university until it is granted.

Individual grades are not stored in the current design; showing them later
requires an authorised academic source under the same consent and
authorisation.

## Effect on the design

The conceptual ERD in this folder models all three modules in full, alongside
the BRD v1.2 core. Implementation remains phased by development version:
each version's tables are created by migration when that version starts.
The README coverage matrix cites this record for v0.7, v0.8 and v0.9.
