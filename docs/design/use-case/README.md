# EduPilot AI — Use case diagrams v0.7

Working draft, 26 December 2026, pending supervisor approval. Sources: BRD v1.9 and SRS v0.7 (working drafts), product owner decisions to 26 December 2026.

The `.drawio` file is the editable source; the PNG files are rendered from it.

No sequence, state, architecture or data-flow diagrams exist in the project files, so none were changed. The SRS holds three figures of its own (system context, attendance hierarchy, quiz pipeline); the last two were redrawn.

## Changes since the v0.5 package

### 1. System Overview
- “Package view of the 35 active use cases. Detailed associations are on pages 2–6; UC-03 appears in two contexts.” → “Package view of the 36 active use cases. Detailed associations are on pages 2–6; UC-03 appears in two contexts.”
- Source footer updated.
- “UC-07–UC-11, UC-28, UC-34, UC-35 Assessment & Gradebook Approved questions • grading review • gradebook records” → “UC-07–UC-11, UC-28, UC-34, UC-37 Assessment & Gradebook Approved questions • grading review • attempts • gradebook”
- “UC-20, UC-23, UC-29–UC-32, UC-36 Administration & Governance Policies • import • reports • audit • delegation • end membership” → “UC-20, UC-23, UC-29–UC-32, UC-36, UC-38 Administration & Governance Policies • import • reports • audit • delegation • end membership”
- Reworded (c21): Tenant isolation: each university is an isolated tenant — no user, administrator or «system» service may reach another university's data; tenant is derived from the authenticated membership, never from a client value. A person holds one role per university (PO-01). Future additions are outside this boundary (PO-04) — see page 7.

### 2. Identity and Global Tutor
- Source footer updated.
- “Student / Instructor / TA Scoped roles in a university (Q14)” → “Student / Instructor / TA One role per university (PO-01)”

### 3. Course Learning
- Source footer updated.
- “UC-18 Receive academic notifications In-app and email” → “UC-18 Receive academic and security notifications and set preferences In-app and email • security and grade-release notices stay on”
- “UC-06 Upload and publish course materials Upload may be delegated; publish is instructor-only” → “UC-06 Upload and publish course materials Assistant upload only if delegated; publishing is instructor-only Administrator removal only if the university authorizes it”
- “UC-17 View academic analytics Progress, results, attendance, weak topics, engagement” → “UC-17 View academic analytics Results, topic performance, weak topics, attendance Instructor view: aggregated indicators only”
- “Privacy rule: From Tutor conversations, analytics use aggregated indicators only; transcripts are not shown. Chats stay locked after membership ends (PO-13).” → “Privacy rule: From Tutor conversations, analytics use aggregated indicators only; transcripts are not shown. Chats stay locked after membership ends (PO-13). When an enrollment ends, that course’s Tutor history is hidden (P-035).”

### 4. Assessment and Gradebook
- Source footer updated.
- “UC-08 Review and approve quiz questions Approve & publish: instructor only” → “UC-08 Create, review and approve quiz questions By hand or from AI drafts • approve & publish: instructor only”
- “UC-09 Complete an assessment (randomized quiz) Autosave and recovery • deadline auto-submit” → “UC-09 Complete an assessment (randomized quiz) Autosave and recovery • deadline auto-submit Attempt limit spans all quiz versions”
- “UC-28 Maintain and view gradebook records and grading schemes 50/50 final/coursework is a configurable default (PO-17)” → “UC-28 Maintain and view gradebook records and grading schemes Instructor-owned scheme: fixed 50% Final / 50% Coursework Overrides survive recalculation”
- Reworded (c12): Rules: counting Highest by default; Latest, Average or First may be chosen (PO-26); faulty question — instructor picks one treatment (PO-06). Auto-release only for a fully objective quiz (PO-07); AI suggestions are approved individually (PO-19). A suspended attempt counts provisionally until the instructor decides it (OM-38). Grades: Draft → Finalized → Released; no scheme approval, and the default scheme is Active from the start (PO-22).
- Added element: UC-37 Void a quiz attempt, decide a suspended attempt or grant an extra attempt Course instructor only • reason recorded
- Removed element: UC-35 Approve a course grading scheme Approval before release (Q10) • approver proposed
- Removed connector label: submits
- Removed connector label: approves (proposed)

### 5. Attendance and Timetable
- Source footer updated.
- “«system» Attendance Infrastructure Wi-Fi positioning / NFC tags” → “«system» Attendance Infrastructure Wi-Fi positioning / NFC tags (disabled)”
- “UC-12 Validate lecture attendance (Wi-Fi primary, NFC where enabled) Wi-Fi primary once validated; NFC only where enabled CONDITIONAL — VALIDATION REQUIRED” → “UC-12 Validate lecture attendance (Wi-Fi primary; NFC only if enabled) NFC disabled in the MVP • never the sole proof CONDITIONAL — VALIDATION REQUIRED”
- “UC-19 Manage courses, enrollments and role grants Section = offering • department boundary Credit hours • term enrollment limit (PO-20)” → “UC-19 Manage courses, enrollments, roles, shared courses, study years and transfers Section = offering • department boundary Credit hours • term enrollment limit (PO-20)”
- Reworded (c12): Rules: automatic validation never overwrites a manual instructor decision. Cancelled lecture excluded from the percentage, records kept until an approved retention rule applies (Q7); late enrollment counts from term start (PO-14); not graded/required = no penalty (PO-08). The TA has no attendance role — recording and finalizing are instructor-only. The validation window is the last part of the lecture and closes at its end; the instructor may open it earlier with a reason (OM-40). Study year is recorded, never inferred (OM-44). Enrollment is checked against the term limit (PO-20); only an audited exception approved by the Academic Administrator overrides it.

### 6. Administration and Governance
- Source footer updated.
- Reworded (uc23): UC-23 Configure institutional policies (attendance window, retention, download permissions, default scheme, material removal) Approved retention rule executes (FR-22-01); no rule = no deletion (PO-18) Term enrollment limit policy (PO-20)
- Reworded (c14): Never delegable to a TA: approve questions or assessments, publish material or assessments, approve AI grading suggestions, finalize / release / correct / override grades, edit a grading scheme, void or decide quiz attempts, grant extra attempts, and record or finalize attendance. No online assignment submission in the MVP (PO-11). Company support: no default academic-data access; exceptional access is authorized, limited and audited.
- “UC-36 Manage legal holds and review retention runs Held records are never removed (Q35) • authority proposed” → “UC-36 Manage legal holds and review retention runs Academic Administrator places and releases holds”
- Removed connector label: proposed
- Added element: UC-38 Appoint or revoke an administrator role Appointing authority only • never one’s own role • audited
- Added connector label: appoints University System Admin
- Added connector label: appoints Academic Admin

### 7. Future Additions
- Source footer updated.

## Not drawn as separate flows

- No new actor was added. Role changes, department transfer, study years, shared courses and limit reevaluation belong to UC-19.
- Attendance reopening belongs to UC-13.
- UC-21 (offline attendance) and UC-35 (grading-scheme approval) are retired and their numbers are not reused.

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
