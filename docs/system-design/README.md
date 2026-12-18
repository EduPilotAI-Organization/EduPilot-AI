# EduPilot AI — System Design

> **Status:** approved with Claude's audit fixes applied (18 Dec 2026),
> pending Mohamed's final review before GitHub push. Built on the approved ERD
> (73 entities, 191 relationships) and Development Versions v0.1–v1.0.
> Simple on purpose: one web app, one backend, one database, heavy work in
> the background. Anyone on the team should understand the whole system from
> page 1 of the diagram.

Diagrams: `EduPilot_AI_System_Design.drawio` (editable) with PNG exports —
1. System Architecture, 2. Key Flows, 3. Deployment & Environments.

## The system in one paragraph

Users open a **Next.js web app**. It talks over HTTPS to **one FastAPI
backend** organised into modules (identity, academic, materials, tutor, quiz,
coding, teams, navigation, operations). Everything is stored in **one
PostgreSQL database with pgvector** for embeddings. Uploaded files live in
**file storage**. Slow work — extracting text, OCR, chunking, embedding —
runs in a **background worker** so the user never waits on it. Student code
runs in an **isolated sandbox** reached only through the worker. The backend
and worker call **external services** (LLM, embeddings, web search, email)
when they need them.

Solid arrow = answer now. Dashed arrow = background job, result later.

## Components and owners

| Component | What it does | Owner |
|---|---|---|
| Web app (Next.js + TypeScript) | All pages: student, doctor/TA, admin, Global Tutor. Arabic/English with RTL. | Frontend (2) |
| Backend API (FastAPI) | All business rules, permissions, and module logic. One deployable app. | Backend (2), with data/AI pair on AI modules |
| PostgreSQL + pgvector | All data from the approved ERD, plus embedding vectors for search. | Data/AI pair (schema), backend (migrations) |
| File storage | Uploaded materials and indoor maps. Local disk in development, object storage later (open decision). | Backend |
| Background worker | Material processing: extract → OCR if scanned → chunk → embed → index; also code jobs, large imports, slow AI jobs. Reports status and errors. One ingestion job at a time on the demo server (extraction models need several GB of RAM; models baked into the image). | Data/AI pair |
| Code sandbox | Runs student code isolated: no database, no network, no Docker socket, restricted filesystem, time/CPU/memory limits. Only the worker talks to it. | Backend + data/AI pair |
| External AI services | LLM (Tutor, quiz generation, short-answer grading), embeddings (worker), web search (Global Tutor). Providers still open, with deadlines below. | Data/AI pair |
| Email service | Account activation and password-reset emails (v0.2, via `auth_tokens`) and email notifications (BRD 6.10). SMTP vs provider is an open decision to close before v0.2. | Backend |

## Why one backend (modular monolith), not microservices

Six people, one graduation deadline. Microservices would add deployment,
networking and debugging cost with no benefit at this scale. Instead: **one
FastAPI app with clear module boundaries** — each module owns its tables and
exposes functions/endpoints to the others. If a module ever needs to split
out later, the boundary is already there. The worker and sandbox are separate
processes only because they must be: one is slow, the other is dangerous.

## Sync vs async rules

- **Sync (answer now):** login, pages, enrolment, quiz attempts, team
  applications, navigation routes, Tutor answers. If the user is waiting and
  the work is fast, it is sync.
- **Async (background job):** material processing (extraction measured at
  ~108s for 9 pages — far too slow to block an upload), OCR, embedding,
  code execution, large data imports, and slow AI work: quiz generation
  (often 30–60s) and batch short-answer grading run as background jobs;
  Global Tutor Deep Research is a background job or a streamed response.
  The ERD has no status row for AI generation requests yet, so the chosen
  approach — job rows with status/progress, added at the logical-model
  stage — is recorded here as a design note, not silently assumed. The API creates a job row, returns immediately with a
  status, and the worker updates the status as it goes. The UI polls or
  refreshes to show progress.
- Every async job is a database row with status and error fields (already in
  the ERD: `processing_jobs`, `code_submissions`), so failures are visible
  and retryable, never silent.

## How data flows, module by module

- **Identity:** global account → university membership → role. Every request
  is checked: who are you, which university, what role, enrolled in this
  course? A Global Tutor account alone opens no university data.
- **Academic:** university → faculty → department → subject → course (one
  offering per term), enrolments, topics, timetable, attendance.
- **Materials:** upload → file storage + material version row → worker job →
  chunks with page numbers + embeddings in pgvector → status ready. Only
  published, ready, active-version materials are visible to AI.
- **AI Tutor:** question → search the course's chunks → best chunks to the
  LLM → answer with citations (document + page), or refusal/escalation when
  evidence is weak, or a clearly labelled general/external source. Tutor is
  disabled during an active quiz, in all scopes including Global.
- **Quizzes:** AI drafts questions from materials → doctor reviews/approves →
  quiz published (fixed list or random draw from approved bank) → attempt
  with autosave → MCQ/True-False auto-graded, short answers AI-suggested and
  doctor-confirmed.
- **Coding:** submission saved as a `code_submissions` job → worker sends it
  to the sandbox → sandbox runs sample/hidden tests and returns results to
  the worker → worker writes pass/fail per test (hidden test contents never
  shown) and the score into the attempt. The sandbox itself never touches
  the database.
- **Teams:** project opportunities → teams (max 6, positions optional) →
  applications → leader accepts/declines. GPA is visible only with explicit
  student consent and university authorisation; withdrawing consent erases it.
- **Navigation:** buildings/floors/maps/locations form a graph; the backend
  computes the shortest route (Dijkstra/A*) over published maps, including
  stairs/elevator edges between floors. Routes are computed, not stored.
- **Operations:** notifications (in-app + email), audit log for sensitive
  actions, analytics from quiz/attendance/Tutor data, AI usage logging per
  user/university, **data import** (CSV/XLSX with row validation and error
  reporting; large files processed by the worker) and **reports/exports**
  (PDF/XLSX/CSV).

## AI / RAG design summary

1. **Ingestion (worker):** extract text with page provenance (Docling-based
   service — **proposed, measured in experiments**, not yet a team
   decision), OCR for scanned PDFs, clean, split into chunks that keep
   document + page + section, embed, index in pgvector. Each chunk records
   its material version, processing job and embedding model, so citations
   are exact and re-indexing is safe.
2. **Retrieval:** vector search over the student's course chunks only,
   filtered to published + ready + active version. Hybrid search and
   reranking are added only if evaluation shows they help.
3. **Answering:** LLM answers from retrieved chunks with citations; weak
   evidence means refusal or escalation to the doctor in university scope,
   and clearly labelled general/external sources where allowed. Refusals are
   recorded (`answer_outcome`) so quality is measurable.
4. **Evaluation:** a known-answer question set in Arabic and English,
   checked on every change: retrieval hit rate, citation correctness,
   source-labelling accuracy, refusal rate. Evaluation lives outside the
   product database.

## When the external AI fails

Every AI call has a timeout and limited retries. If the provider is down or
too slow, the user sees a clear "service unavailable, try again" message
(BRD 6.4) — never a fabricated answer. Each attempt is logged in
`ai_usage_logs` with its status (success / timeout / error), so failures are
visible and measurable, and background AI jobs surface their error status in
the UI instead of hanging.

## Coding sandbox rules

Student code is untrusted. The path is fixed: `code_submissions` job →
worker → sandbox runner → worker writes the results. The sandbox has **no
database access, no network, and no Docker socket** (a runner holding the
Docker socket effectively has root on the host — that setup is forbidden).
It runs with a restricted filesystem and per-problem time/CPU/memory
limits, sample vs hidden tests separated. "Run samples" never counts as a
graded submission. **Open decision, close before v0.7:** adopt an existing
self-hosted engine (Judge0 or Piston) instead of building one — recommended,
because building a safe sandbox is the riskiest piece for a student team.
Sandbox isolation is verified by security tests in v1.0 — the design does
not claim it, the tests must prove it.

## Security and tenant isolation

- Every university's data is separated by `university_id` tenant keys with
  composite foreign keys and named enforcement mechanisms (see ERD README),
  plus isolation tests per rule, run when each version's migration lands.
  **Open decision, close before v0.2** (every query depends on it): tenant
  enforcement = composite FKs + application-level filtering for the pilot,
  row-level security later if needed.
- **Open decision, close before v0.2:** auth/session handling — cookies vs
  tokens, with refresh through `user_sessions`.
- Roles: university admin, doctor, TA (instructor role with teaching role),
  student, plus platform staff with time-boxed, approved, audited support
  access only.
- Secrets live in environment variables, never in Git. Passwords hashed,
  tokens hashed and expiring, login lockout — all modelled in the ERD.
- GPA/grades: consent-gated, erasable, audited, and gated on university
  authorisation before v0.8 goes live.

## Technology choices

| Choice | Status | Why |
|---|---|---|
| Next.js + TypeScript | Decided (stack direction) | One web app, Arabic/English RTL, team familiarity |
| FastAPI + Python | Decided | Same language as the AI/RAG work, fast to build APIs |
| PostgreSQL + pgvector | Decided | One database for data and vectors; no separate vector DB to run |
| Modular monolith | Proposed here | Right size for six people; boundaries allow later splits |
| Background worker (DB-backed jobs) | Proposed here | Slow ingestion must not block requests; job rows give status/errors for free |
| Docker + GitHub Actions | Decided (v0.1) | Same setup on every machine; tests on every push |
| Embedding model | **Open — close before v0.4** | v0.4 builds the pgvector column, which has one fixed dimension; changing model later means re-indexing everything |
| LLM / search providers | **Open — close before v0.5** | Cost, Arabic quality and licensing to compare |
| Email service (SMTP vs provider) | **Open — close before v0.2** | Activation/password-reset emails and BRD 6.10 notifications |
| Auth/session handling | **Open — close before v0.2** | Cookies vs tokens; refresh via `user_sessions` |
| Tenant enforcement | **Open — close before v0.2** | Composite FKs + app-level filtering for pilot; RLS later |
| Sandbox engine (Judge0/Piston vs build) | **Open — close before v0.7** | Adopting an existing engine is recommended; building one is the riskiest choice |
| Docling extraction | Proposed (measured in experiments) | Worked on sample PDFs; team confirms during v0.4 |
| File storage (local vs object storage) | **Open** | Local disk is fine for dev/demo; decide before production |
| Attendance validation method | **Open** | BRD Wi-Fi approach stays primary until OD-01–OD-05 feasibility tests are done; rotating QR + doctor finalisation is the recommended fallback. If QR is chosen, the ERD needs a `qr` value in `validation_source` and a rotating secret per lecture — recorded here as a logical-stage impact; the ERD is not edited until the decision is made |
| Hosting | **Open** | Demo environment first; production hosting decided later |

## Versions map to components

| Version | Components touched |
|---|---|
| v0.1 Foundation | Repo, Docker (web/api/worker/postgres/sandbox), CI, app shell |
| v0.2 Identity | Identity module, roles, admin-provisioned accounts, email service |
| v0.3 Academic | Academic module + admin pages |
| v0.4 Materials | Materials module, file storage, worker ingestion (embedding model decided first) |
| v0.5 AI Tutor | Tutor module, retrieval, external AI services, evaluation set |
| v0.6 Question bank | Quiz module (generation, approval) |
| v0.7 Assessment + coding | Quiz attempts/grading, coding module, sandbox (engine adopted, not built) |
| v0.8 Team formation | Teams module, consent-gated profiles |
| v0.9 Indoor navigation | Navigation module, map admin, route computation |
| v1.0 Release | Integration, security review, load tests, deployment, docs, demo data |

Tables are created by migration when their version starts — the design covers
the whole project now, implementation stays phased.

## Deliberately not designed yet

API endpoint contracts (next step, per module), logical model/DDL (next
step, from the ERD — including the AI-generation job status row and, if QR
attendance is chosen, the `qr` validation source), exact providers, production
hosting and scaling, native mobile apps, voice tutor, payments/billing,
advanced learner profiling. Each has a named place to attach when its time
comes; none blocks starting v0.1.
