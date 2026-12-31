# Database Design — Entity Relationship Diagram

`EduPilot_AI_ERD.drawio` documents 84 entities across eight pages. `erd_table_list.csv` is the companion specification: primary keys, foreign keys, uniqueness and business rules per entity. PNG exports (`erd-page-1.png` to `erd-page-8.png`) are rendered from the same source.

## Notation

Relationships use Crow's Foot notation, with cardinality derived from foreign-key ownership, nullability and uniqueness:

| Symbol | Meaning |
|---|---|
| `||` | Exactly one |
| `O|` | Zero or one |
| `|<` | One or many |
| `O<` | Zero or many |

Cardinality symbols sit directly at the entity boundary they describe.

## Key rules

- One role per person per university; a section is a separate course offering.
- Composite foreign keys enforce same-university, same-offering and same-course consistency, including material folders, quiz question snapshots, attendance records, quiz attempts, assessment items, gradebook entries and course conversations.
- Course conversation access is re-checked server-side on every request.
- Notification preferences use partial unique indexes / `NULLS NOT DISTINCT` so global preferences cannot duplicate.
- Final and coursework marks are fixed at 50/50.
- No tables exist for coding assessment, team formation or indoor navigation; these are future additions outside the MVP.

## Physical decisions

UUID primary keys; composite-FK tenant isolation including `university_id`, without row-level security in the MVP; audit `target_type` + `target_id`; bounded JSONB settings; BGE-M3 embeddings pinned at `vector(1024)`; PostgreSQL job queue.

## Integrity and job lifecycle

CourseConversation is bound to a specific enrollment (exactly one enrollment per conversation; zero-or-many conversations per enrollment). Its redundant `membership_id`, `course_offering_id` and `university_id` are retained and enforced by composite FK `(enrollment_id, membership_id, course_offering_id, university_id)` referencing `Enrollment(id, membership_id, course_offering_id, university_id)`, backed by a matching `UNIQUE(id, membership_id, course_offering_id, university_id)` on Enrollment. SharedOffering uses one offering and its instructor assignment for both departments. Composite constraints keep quiz topics, extra attempts, recommendations, grade contributions and department history in the same course/offering/university context. GradebookEntry stores one grading scheme, constrained to match its assessment item. ContentPassage embeddings are pgvector `vector(1024)` (BGE-M3). AIProcessingJob uses leases, bounded retries with backoff, idempotency per material version/job/model, stuck-job recovery and a dead-letter failed state.


Relationship representation: structural relationships on the same page are drawn as Crow's Foot connectors (including AssessmentItem → GradingSchemeItem: exactly one grading scheme item per assessment item, zero-or-many assessment items per scheme item). Tenant (`university_id`) and actor/audit foreign keys, and relationships whose entities live on different pages, are shown as FK rows inside each entity and specified in `erd_table_list.csv` rather than drawn as connectors, to keep pages readable; the CSV is the complete FK register. AttemptQuestion snapshots are constrained to the attempt's QuizVersion by composite FKs through a redundant `quiz_version_id` (see CSV).
