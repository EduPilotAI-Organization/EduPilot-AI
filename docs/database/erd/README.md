# EduPilot AI — Phase 5 Architecture + Phase 6 ERD (v0.7 baseline)

Based on BRD v1.9, SRS v0.7, ERD Design Specification v0.2 (84 entities), decision log PO-01..PO-44 and 31 Dec 2026 ratifications: fixed 50/50 grade split, NFC disabled in MVP, security-suspended attempt counts provisionally until instructor review (OM-38), no program-level enrollment limits (OM-42), stored study year (OM-44), administrator appointment chain (OM-45).

## Architecture (EduPilot_AI_Architecture.drawio, 3 pages)
1. C4 context/containers 2. Key flows 3. Deployment.
- Next.js/TypeScript web (Arabic/English RTL/LTR), FastAPI modular monolith (not microservices), background worker, PostgreSQL+pgvector, object storage, replaceable AI provider abstraction, email/search/video external services.
- Modules: Identity & Membership, Academic Structure, Materials & Ingestion, Course Tutor RAG, Global Tutor, Quiz & Grading, Gradebook, Attendance & Timetable, Learning Loop, Notifications, Import/Reports, Audit & Retention.
- Every request checks authentication, tenant (university), department/shared-course boundary (PO-03/PO-44), one role per university (PO-01), TA delegation (PO-10). No self-approval (PO-21).
- Global Tutor never reads university materials/results; Course Tutor answers only from published ready materials with file+page citations, labelled general knowledge or refusal. Ingestion: direct text extraction first, vision/OCR only for image/handwritten pages, chunk per page/slide, BGE-M3 embeddings, hybrid vector+PostgreSQL Full-Text Search (ts_rank) search, reranker.
- AI failure: retry/fallback if configured, else clear unavailable message + logged error, never fabricated. Minimum data to provider, no training on materials.
- Baseline: 1 university/department, ~500 students, ~50 concurrent attempts. Docker demo link + laptop fallback. Daily backup keep 7.
- Future coding assessment, team formation, indoor navigation: extension points only, no services/tables in MVP. Coding sandbox removed from MVP.

## ERD (EduPilot_AI_ERD.drawio, 8 pages, 84 entities)
Pages: 1 Identity/Global, 2 Tenancy/Academic, 3 Enrollment/Limits/Delegation, 4 Materials/RAG, 5 Questions/Quizzes, 6 Gradebook, 7 Attendance/Timetable, 8 Operations/Audit/Retention.
- Surrogate PK `id` everywhere; business uniques per erd_table_list.csv.
- Tenant isolation: university-owned rows carry `university_id`; composite FKs include it, so no cross-university reference is representable. RLS-ready.
- History/audit append-only: AccountStateChange, RoleAssignment, MembershipDepartmentHistory, StudyYearRecord, GradeChange, AttendanceChange, AuditEvent.
- Enrollment limit policy per university+department+term (credit-hours / course-count / both / none), exceptions audited, violation flags on policy change. No program entity.
- Grade scheme: fixed Final 50 + Coursework 50, instructor configures components inside categories; released grades keep scheme version.
- Attempt states include Suspended (provisional count, instructor review), Voided, Submitted/Auto-submitted; limits span quiz versions, new attempts use latest version.
- Attendance: manual baseline, window last 15 minutes by default, NFC entities present but disabled, cancelled lectures excluded, latest finalized version only with reopen audit event.
- Retention rules versioned, no preconfigured periods, legal hold overrides deletion, minimum audit record kept.
- Full PK/FK/unique/rule summary: erd_table_list.csv (84 rows).

## Open choices (physical stage)
Key type (UUID vs bigint), RLS enforcement vs composite-FK-only, audit target representation, settings storage shape, embedding dimension/model pinning, queue technology. Supervisor approval of baseline still pending; schema not frozen.

## ChatGPT review fixes (v2, 31 Dec 2026)
- Department hierarchy: `parent_department_id` self-reference (faculty parent, department child); CHECK Course links kind='department' only.
- Composite constraints (same-course/offering, beyond tenant): Material↔MaterialFolder same offering; MaterialTopic topic course = material offering course; QuizQuestionSnapshot question course = quiz offering course; AttendanceRecord enrollment offering = lecture offering. Implement as composite FKs including the shared key, or trigger-checked where a join is needed.
- NotificationPreference: nullable university_id unique enforced by two partial unique indexes or UNIQUE NULLS NOT DISTINCT.
- Architecture consistency: Browser → Next.js only; Next.js server → internal FastAPI (API not browser-exposed). Worker → PostgreSQL + Object Storage + Cloud AI Provider in both Container and Deployment diagrams.
- Wi-Fi attendance: conditional, feasibility unproven, university infrastructure integration TBD; manual last-15-minutes baseline, NFC disabled.

## Security & deployment (graduation-appropriate)
- Encryption at rest: managed volume/disk encryption on demo host; database and object-storage volumes encrypted; backups encrypted. Key management: host/provider-managed keys for MVP, no custom KMS.
- Secrets: environment variables / Docker secrets, never in Git; AI/email keys server-side only.
- TLS: HTTPS terminated at web/reverse proxy (demo link); internal container traffic on private Docker network.
- Migrations: versioned Alembic migrations, applied on deploy, tested on a copy before defence; daily backup keep 7 with restore test.
- Queue failure: jobs retry with backoff, dead-letter/failed state visible to admins, ingestion idempotent by content hash; failed AI job never blocks manual flows.
- Monitoring/observability: structured logs, health endpoints, error tracking, basic metrics (requests, job failures, AI latency/cost); alert on repeated failures. No enterprise SIEM for MVP.

## Design-closure fixes (31 Dec 2026)
- Version alignment: BRD v1.9 / SRS v0.7 PDFs now live in `docs/requirements/BRD/` and `docs/requirements/SRS/`; root README unified to the MVP scope (coding assessment, team formation, indoor navigation = future only).
- ERD consistency constraints closed in erd_table_list.csv: QuizAttempt version↔quiz, AssessmentItem scheme-item↔offering/scheme, GradebookEntry enrollment↔assessment↔scheme version, CourseConversation enrollment↔offering with server-side access re-check. Implement as composite FKs including the shared key, trigger-checked only where a join is unavoidable.
- Architecture connections verified in Container and Deployment diagrams: Browser → Next.js only; Next.js server → internal FastAPI; API → AI Provider; Worker → AI Provider, PostgreSQL and Object Storage. Wi-Fi attendance remains conditional/unproven; manual baseline, NFC disabled.
- Activity coverage: 117/162 requirements have detailed Activity behaviour; the other 45 were checked against SRS v0.7 + RTM v1.9/v0.7 on 31 Dec 2026 — all 45 present in the RTM and governed by SRS text + Use Case associations. No new diagrams; add one only if a workflow proves ambiguous in implementation.
- Still open (not design-closed formally): supervisor approval of BRD v1.9/SRS v0.7, MVP capacity fit, and physical choices above before schema freeze.
