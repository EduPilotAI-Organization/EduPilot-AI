# EduPilot AI — Activity diagrams v0.7

Working draft, 26 December 2026, pending supervisor approval. Sources: BRD v1.9 and SRS v0.7 (working drafts), product owner decisions to 26 December 2026.

The `.drawio` file is the editable source; the PNG files are rendered from it.

No sequence, state, architecture or data-flow diagrams exist in the project files, so none were changed. The SRS holds three figures of its own (system context, attendance hierarchy, quiz pipeline); the last two were redrawn.

## Changes since the v0.5 package

### 01 Overview
- “Quiz publication & attempt (p.5) Grading (p.6) · gradebook (p.7)” → “Quiz publication, attempt & review (p.5) Grading (p.6) · gradebook (p.7)”
- “TA delegation, retention, audit, export & term enrollment limits (p.11)” → “Delegation, administrator appointment, retention, backup, audit, export & term limits (p.11)”
- “A person may hold several scoped roles in a university (Q14); a section is a separate offering (PO-02).” → “A person holds one role per university (PO-01); a section is a separate offering (PO-02).”
- “Students only in their department’s offerings (PO-03); staff may be assigned across departments. The strictest term cap applies (PO-20, Q2).” → “Students only in their department’s offerings (PO-03); a shared course admits both departments (PO-44); staff may cross departments. The strictest term cap applies (PO-20, Q2).”
- Source footer updated.

### 02 Identity
- Reworded (sub): No university self-registration. One unified account; one current role per university (PO-01); new enrollments need the student’s current department (PO-03, Q4) and the strictest term cap (PO-20, Q2).
- “Provision membership: role grants, department, external ID (PO-15)” → “Provision membership: role, department, external ID (PO-15)”
- “Stop: membership already exists (grant another role instead, FR-04-08)” → “Stop: membership already exists (change the role instead; one role per university, PO-01)”
- “Which role grant applies here?” → “Which role does the membership hold?”
- “Current department = course department? (PO-03, Q4)” → “Current department = course department, or course shared with it? (PO-03, PO-44)”
- “Administrator grant only: no offering enrollment or assignment” → “Administrator role: no offering enrollment or assignment”
- “Grant scoped offering access; audit assignment” → “Assign to the offering; audit assignment”
- “Account states (Appendix B): Pending Activation → Active → Suspended / Deactivated. Membership: Invited → Active → Ended. Role grant: current → ended.” → “Account states (Appendix B): Pending Activation → Active → Suspended / Deactivated. Membership: Invited → Active → Ended. Role assignment: current → ended.”
- Source footer updated.
- “Grant or end a scoped role: role, optional department or offering (UC-19, FR-04-07, FR-04-08)” → “Assign or change the person’s one role; show the access that will end and ask to confirm (UC-19, FR-04-06)”
- “Refused: a duplicate grant, a grant to oneself, or student and staff in the same offering (proposed).” → “Refused: a change to one’s own role, a second current role, or an administrator role not given by its appointing authority (p.11).”
- Added element: Study year recorded for this academic year and within the limit? (PO-30, OM-44)
- Added element: Refused with reason; the Academic Administrator records the study year (FR-02-12)
- Added connector label: [yes]
- Added connector label: [no]
- Added element: Record or correct a student’s study year for the academic year, with a reason (UC-19, FR-02-12)
- Added element: Save with source, actor and time; keep the previous value; audit
- Added element: Mark a course as shared between two departments (UC-19, FR-03-10)
- Added element: Students of either department may enroll in the shared offering; audit

### 03 Membership End & Login
- “End role grants, enrollments, instructor/TA assignments and TA delegations” → “End the role assignment, enrollments, instructor/TA assignments and TA delegations”
- Source footer updated.
- Added element: End an enrollment (Completed, Withdrawn or Removed) while the membership continues
- Added element: Hide that course’s Tutor history and learning interactions from the student; keep the records; released grades stay visible (P-035)

### 04 Materials & Tutor
- “Upload material (instructor, or TA with delegated upload permission)” → “Upload material (instructor, or TA only while delegated; students never)”
- “Provider unavailable: error shown, question kept in history (UC-03)” → “Provider unavailable after retry / fallback: show error, keep question, log (UC-03)”
- “From Tutor conversations, analytics use aggregated indicators only; transcripts are not shown. Course chat locks when membership ends (PO-13).” → “From Tutor conversations, analytics use aggregated indicators only; transcripts are not shown. Course chat locks when membership ends (PO-13); it is hidden when an enrollment ends (P-035).”
- “Provider unavailable in either tutor: error shown, question kept (UC-03); no fabricated answer or citations.” → “Provider unavailable in either tutor: error shown, question kept (UC-03); no fabricated answer or citations. A request carries only the question, permitted excerpts and needed earlier turns (OM-47).”
- Source footer updated.
- Added element: Removal: the course instructor; an Academic Administrator only while the university authorizes it (off by default, OM-41).

### 05 Quiz & Attempt
- Reworded (settings): Publish settings: open/close times, time limit, attempt limit, shuffle questions/ options, selection rules (topic/difficulty), counting (Highest default, Latest, Average, First), release mode, visibility + correct-answer settings
- “Eligible? Enrolled, window open, attempts remaining” → “Eligible? Enrolled, window open, attempts left (all versions, plus any extra)”
- “Draw questions per selection rules; shuffle as published; set server deadline” → “Draw questions per selection rules; shuffle as published; set server deadline and version”
- “System stops attempt at once: Voided, never scored; answers kept; instructor may change whether it uses an attempt (Q9)” → “System stops the attempt at once: Suspended; counts provisionally, no score; answers and events kept (OM-38)”
- “No access until Platform Administrator lifts suspension” → “No access until Platform Administrator lifts suspension; the instructor decides the attempt (flow C)”
- “TA may prepare questions if delegated; never approve or publish (PO-10). Grading scheme (default 50/50) is configured on p.7 (PO-17).” → “TA may prepare questions if delegated; never approve or publish (PO-10). Grading scheme (fixed 50/50 categories) is configured on p.7 (OM-43).”
- Reworded (noteP5c): Revocation ≠ suspension: revocation lets the attempt finish by its deadline; suspension holds it as Suspended for the instructor. States: In Progress, Submitted, Auto Submitted, Suspended, Voided.
- Source footer updated.
- Added element: C. Open a Suspended attempt with its saved answers and event history (instructor only, UC-37)
- Added element: Classification of the incident?
- Added element: Technical fault: void and restore the allowance
- Added element: Misconduct: void and consume the allowance
- Added element: Inconclusive: record resolution and rationale; restore or consume
- Added element: Set Voided with the use of the allowance; recompute attempts and score; audit actor, time, reason
- Added element: Until a decision is recorded the attempt stays Suspended and counts against the limit. A security signal is not a finding of misconduct.
- Added connector label: [technical fault]
- Added connector label: [misconduct]
- Added connector label: [inconclusive]
- Added element: D. Void an attempt with a reason category and reason (instructor only, UC-37)
- Added element: Set Voided; a technical fault restores the allowance, misconduct consumes it; recompute; audit
- Added element: E. Grant an extra attempt to a student who has none left (instructor only)
- Added element: Record the grant; the attempt uses the latest published version; audit
- Added element: F. Write a question by hand with key, points, topic and difficulty (UC-08, FR-09-09)
- Added element: Save as Draft; it goes through the same review and approval as an AI draft
- Added element: Attempt limits count all published versions. After the first start a limit may be raised, never lowered (OM-39).

### 06 Grading
- “Default scheme: Final exam 50 + coursework 50 = 100, configurable (PO-17). No online assignment submission in MVP (PO-11).” → “Fixed split: Final 50 + Coursework 50; components are set inside each category (OM-43). No online assignment submission in MVP (PO-11).”
- “Regrade all affected attempts incl. later ones; keep grade state, history, old value” → “Regrade all affected attempts incl. later ones; keep state, history, old value; a hand-set score is not replaced”
- “System recalculates totals; keeps previous value + history; audits; notifies student” → “Recalculate; never replace an instructor override: show both for a decision; keep history, audit, notify (P-152)”
- Source footer updated.
- Added element: Only the course total is rounded half-up to two decimals; answer grading is unchanged (PO-23).
- Added element: An AI grading request carries only the answer, question, rubric and needed course context (OM-47).

### 07 Gradebook
- “Default scheme Final 50 + coursework 50 = 100, configurable (PO-17). Imported/entered marks land as Draft only. No release without an Active scheme version.” → “Fixed split: Final 50 + Coursework 50 (OM-43). Imported/entered marks land as Draft only. The default scheme is Active from the start (PO-22).”
- “Configure scheme version from university defaults (50/50, PO-17)” → “Set components and weights inside Final 50 and Coursework 50, starting from the university default”
- “Weights sum to 100?” → “Each category totals 50?”
- “Adjust item weights (coursework items + final)” → “Adjust component weights; the 50/50 split cannot change”
- “Compute from Released entries per Active scheme; 2 decimals; missing = Incomplete” → “Compute from Released entries; keep full precision, round the total half-up to 2 decimals; missing = Incomplete”
- “[not 100]” → “[no]”
- “[sums to 100]” → “[yes]”
- Source footer updated.
- Reworded (s_n): Scheme versions: Draft → Active → Superseded; no approval (PO-22). A change is a new version; released grades keep theirs (Q33). The course grade stays Incomplete while an item is missing (Q11).
- Added element: Override a gradebook entry or course total, with a reason (instructor only, FR-12-10)
- Added element: Store calculated and override values, actor, time and reason; keep history; audit
- Added element: A later recalculation gives another value?
- Added element: Show both; instructor keeps the override, accepts the new value or enters another
- Added connector label: [yes]
- Added connector label: [no]

### 08 Attendance
- “Window open: per-student check-ins run in flow B; instructor may also record manually in flow C; instructor may extend with a reason” → “Window = last part of lecture, closing at its end; instructor may open it earlier with a reason, or record in flow C”
- “Check in: Wi-Fi primary once validated; NFC only where enabled” → “Check in: Wi-Fi primary once validated; NFC disabled in MVP”
- Reworded (noteP7d): After finalization, attendance changes only by approved correction (flow D) or direct instructor correction with reason (flow F); both recalculate and notify. After reopening (flow G) only the latest finalization is current; changes stay audited (PO-28).
- Source footer updated.
- “Keep the earlier finalized state; session Reopened; audit” → “Session Reopened; only the latest finalization is current; audit”
- Added element: If NFC is enabled after validation: a tap is evidence only; the instructor confirms before Present (OM-48).

### 09 Learning Loop
- “Student dashboard (own data): results, attendance, weak topics, engagement” → “Student dashboard (own data): completed quizzes, results, topic performance, weak topics, practice, attendance”
- Reworded (trigger): Trigger events (FR-15-01 + related): timetable changes · room changes · lecture cancelled · quiz published · quiz deadlines · assessment availability · published materials · attendance updates · correction decided · grade released · faulty regrade · invitation / membership ended · password change · account recovery · suspension · reactivation
- Source footer updated.
- Added element: Open notification settings (UC-18)
- Added element: Mandatory notification type?
- Added element: Shown as always on; it cannot be switched off
- Added element: Save the choice for this type and channel
- Added element: Cannot be switched off: password change, account recovery, suspension, reactivation and grade release (P-155).
- Added connector label: [no]
- Added connector label: [yes]

### 10 Import
- “Academic Administrator: memberships, courses, enrollments, timetable” → “Academic Administrator: memberships, study years, courses, enrollments, timetable”
- Source footer updated.

### 11 Operations
- “Delegation, Retention, Audit, Export & Policies” → “Delegation, Appointment, Retention, Audit, Export & Policies”
- Reworded (sub): TA permissions: per offering, fixed maximum (Q27). Retention needs an approved rule and skips held records (Q35). Also: term limits (PO-20), legal holds, administrator appointment (OM-45), backup.
- Reworded (noteA): Never delegable to a TA: approving questions or assessments, publishing material or assessments, approving AI grading suggestions, finalizing / releasing / correcting grades, and recording or finalizing attendance, or entering marks, overriding grades, editing a grading scheme, voiding or deciding attempts, or granting extra attempts.
- “Rule approved by authorized approver?” → “Approved by the Academic Administrator, within platform limits?”
- Reworded (noteC): Audited events include: publication, grade finalize / release / correction, manual attendance, session finalize, import, export, retention, membership end, delegation, policy changes and approved enrollment-limit exceptions, role assignments, appointments, attempt decisions, grade overrides, holds and security events. Append-only.
- “Request report export: instructor (own offerings) or Academic Administrator (scope of the role grant)” → “Request report export: instructor (own offerings) or Academic Administrator (scope of the role)”
- Source footer updated.
- “Place a legal hold on records or a person, with reason (proposed: Academic Administrator, FR-22-04)” → “Place a legal hold on records or a person, with reason (Academic Administrator, FR-22-04; PO-27)”
- Added element: Appoint or revoke an administrator role, with a reason (UC-38)
- Added element: Appointing authority, and not the person concerned?
- Added element: Create or end the role assignment; apply at next request; audit
- Added element: Refused with reason; nothing changes
- Added element: Platform Administrator appoints University System Administrators, who appoint Academic Administrators (OM-45). Nobody changes their own role.
- Added connector label: [yes]
- Added connector label: [no]
- Added element: Daily backup of database and files; the last seven are kept (PO-33)
- Added element: Platform operator runs a restore test and records the result
- Removed element: Instructor submits a Draft scheme version: total 100, within university limits (FR-12-07)
- Removed element: Approve scheme? (proposed: Academic Admin)
- Removed element: Version Active; previous Superseded; audit
- Removed element: Return to Draft with a reason
- Removed connector label: [return]
- Removed connector label: [approve]

## Not drawn as separate flows

- Attempt recovery after a lost connection and replay rejection (FR-10-07) are action text on page 5, not branches.
- Retention eligibility, legal hold and platform limits are one decision and one hold flow on page 11; per-item failure and retry (FR-22-03) is not drawn.
- Tenant isolation, cross-university reference rejection and database integrity are rules, not activities.
- NFC appears only as disabled and conditional on page 8; no NFC validation is claimed to work.

## Requirement coverage

Of 162 active SRS requirements, 117 have their behaviour on an activity page (mapping reviewed by hand). The other 45 are linked only through a use case, so the diagrams name the area but do not show the rule or its steps:

- FR-01-05 Account settings, language choice and conversation continuity
- FR-02-02 Separation of account, membership, enrollment, role and records
- FR-02-04 Server-side enrollment authorization
- FR-03-01 Departments, faculties and courses
- FR-03-03 Course access and record activation
- FR-03-04 Academic periods
- FR-03-05 Multi-university structure
- FR-03-08 Course credit hours
- FR-04-01 Three administrator types
- FR-04-02 Administrator responsibility boundaries
- FR-04-05 Exceptional access by company personnel
- FR-04-09 Separation of duties
- FR-05-02 Organization, Trash and topic tags
- FR-05-03 Search of files, folders and content
- FR-05-10 No model training on course materials
- FR-05-11 Platform-level curated data
- FR-05-12 AI provider terms for materials and conversations
- FR-06-01 Course workspace
- FR-06-02 Upcoming work and schedule overview
- FR-07-01 Standalone service access
- FR-07-03 Interaction modes and conversation history
- FR-07-04 Basic personalization
- FR-07-07 Weak-topic suggestions only
- FR-07-12 Additional capabilities for members
- FR-07-14 Replaceable AI provider
- FR-07-15 AI privacy, separation and data-protection rules
- FR-07-16 AI provider selection
- FR-09-04 Approved question bank
- FR-09-05 Question versioning
- FR-09-06 Course topics
- FR-09-08 Points, answer keys and grading criteria
- FR-10-04 Quiz integrity safeguards
- FR-12-03 Retention and retrieval of academic records
- FR-13-08 Protection against misuse
- FR-13-09 No offline attendance
- FR-14-02 Timetable data
- FR-14-05 Classroom and validation-point administration
- FR-17-03 External resources in recommendations
- FR-18-03 Approved integrations as an import source
- FR-18-04 Synthetic and sample data
- FR-18-05 Readiness and failure handling for integrations
- FR-20-02 Centrally controlled settings
- FR-21-03 Monitoring and error reporting
- FR-23-02 Server-side authorization on every request
- FR-23-03 Protection of personal and institutional data

This is a traceability check, not a proof that every branch of every requirement is drawn.

## Coverage note (v2)
117 of 162 active requirements have detailed Activity behaviour; the remaining 45 are governed by SRS text + Use Case associations and are implemented/tested from the SRS wording. They are not missing requirements — add Activity pages only if a workflow proves ambiguous during implementation.

## 45-requirement check (31 Dec 2026)
The 45 requirements without detailed Activity flows were checked against SRS v0.7 and the RTM (v1.9/v0.7): all 45 are present in the RTM and governed by SRS text + Use Case associations (server-side authorization, structure/tenancy rules, Global Tutor privacy, question-bank versioning, quiz integrity, monitoring, data protection). None is an ambiguous multi-step workflow needing a new diagram now; add Activity pages only if implementation exposes ambiguity.
