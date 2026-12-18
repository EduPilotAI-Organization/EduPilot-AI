# EduPilot AI — Entity-Relationship Diagrams (BRD v1.2)

Conceptual database design for EduPilot AI, derived from the Business Requirements
Document v1.2 (16 December 2026, Refined Draft). The model contains **52 entities**
and **132 relationships**, split into five module diagrams plus a Chen-notation overview.
It incorporates the fixes from an independent audit of the previous 39-entity version
(question-version approval, drawn attempt questions, topics and quiz composition,
platform roles and support access grants, enforceable tenant keys, attendance
pre-creation, account-security data, chunk processing-run provenance, and the
material version lifecycle). A re-audit then confirmed all nine must-fix items
and asked for three small final fixes, applied in this version: enforceable
composite-key columns for every isolation rule (F1), a single storage path for
MCQ selections (F2), and one question version per quiz/attempt with a current
version and superseded approvals (F3), plus the worthwhile should-fix items.
A final check then approved it as the conceptual design for the logical-model
stage; that check's logical-stage notes (conversation-owner membership rule,
`current_version_id` constraint, complete row-level-security policy paths,
named mechanisms for the remaining rules, remaining allowed values, circular
FK handling, and three scope-map rewordings) are incorporated below.

> **Status:** approved conceptual design for the logical-model stage (independent
> final check, 18 December 2026), with that check's logical-stage notes
> incorporated; pending team review. This is not yet the logical
> model, DDL, or database migrations. Attribute lists show the identifier
> (underlined) and the principal attributes; types, constraints and indexes are
> defined in the logical-model stage. Allowed values and uniqueness rules that
> the logical stage must enforce are listed explicitly below.

## Diagrams

| Page | Diagram | Shows |
|---|---|---|
| 1 | [Identity & Academic Structure](erd-crow-1-identity.png) | Global identity separated from university membership, roles and course permissions; account security (tokens, sessions), platform roles, support access grants, university settings; departments, academic periods, courses, instructors, enrollments. |
| 2 | [Materials & Ingestion](erd-crow-2-materials.png) | Folders, materials and versions with an explicit version lifecycle, tags, processing jobs with embedding provenance, and document chunks tied to the indexed processing run. |
| 3 | [AI Tutor — Global & University](erd-crow-3-ai-tutor.png) | Conversations and messages for both services, chunk citations with excerpt snapshots, external sources, instructor escalation and AI usage/cost logging. |
| 4 | [Quiz Generation & Assessment](erd-crow-4-quiz.png) | Question bank with per-version approval, topics, quiz composition rules and generation sources, the exact questions drawn per attempt, attempts and answers with AI-suggested and final grading. |
| 5 | [Timetable, Attendance & Operations](erd-crow-5-operations.png) | Buildings, classrooms, lectures, attendance records and corrections, notifications with university policy, audit logs, data-import batches and per-record import errors. |
| 6 | [Core Overview (Chen notation)](erd-chen-overview.png) | The core entities and selected relationships in Chen notation. |

### Identity & Academic Structure

![Identity & Academic Structure](erd-crow-1-identity.png)

### Materials & Ingestion

![Materials & Ingestion](erd-crow-2-materials.png)

### AI Tutor — Global & University

![AI Tutor — Global & University](erd-crow-3-ai-tutor.png)

### Quiz Generation & Assessment

![Quiz Generation & Assessment](erd-crow-4-quiz.png)

### Timetable, Attendance & Operations

![Timetable, Attendance & Operations](erd-crow-5-operations.png)

### Core Overview (Chen notation)

![Core Overview (Chen notation)](erd-chen-overview.png)

## Editing the diagrams

Open `EduPilot_AI_ERD_BRD_v1.2.drawio` in [diagrams.net](https://app.diagrams.net)
(File → Open from → Device), or with the draw.io desktop app / VS Code extension.
Each diagram above is one page of the file. Entity boxes are a header cell plus a
body cell; relationship lines are orthogonal connectors with Crow's Foot line ends
and explicit waypoints, so they can be rerouted by dragging.

## Notation

**Crow's Foot line ends** — read an end from the entity at the other end of the line:

| Symbol | Meaning |
|---|---|
| `\|\|` | exactly one (must) |
| `o\|` | zero or one (may) |
| `o<` | zero or more (may, many) |
| `\|<` | one or more (must, many) |

- Underlined attribute = identifier.
- Teal header = the key entity on that page.
- Grey `(REF)` box = an entity defined on another module page. Only its key
  relationships are drawn; remaining links are the foreign-key attributes inside
  the boxes. Of the 132 relationships, 79 are drawn as lines and 53 are
  represented by their FK attribute only (marked *(FK only, not drawn)* in the
  list below) — mostly actor links such as `created_by` / `approved_by` and the
  denormalised tenant keys, which would otherwise cross every page. Every FK
  attribute in the boxes appears in the relationship list, so nothing is hidden.
- **Chen page:** rectangles are entities (attributes listed inside), diamonds are
  relationships, `1`/`N`/`M` next to an entity is its cardinality, and a double
  line is total participation (must). The Chen page is an overview and shows
  selected core relationships only; “member of” aggregates
  `university_memberships` and “split into” aggregates `material_versions`.


## Entities by module (52)


### Identity

- **users** (BRD 6.1, 6.4, 8.4): `id PK`, `email UQ`, `password_hash`, `display_name`, `preferred_language`, `knowledge_level`, `explanation_detail`, `account_status`, `email_verified_at`, `failed_login_count`, `locked_until`, `password_changed_at`, `created_at`
- **auth_tokens** (BRD 6.1, 8.4): `id PK`, `user_id FK`, `purpose`, `token_hash`, `expires_at`, `consumed_at`, `issued_by FK→university_memberships (optional)`, `created_at`
- **user_sessions** (BRD 8.4): `id PK`, `user_id FK`, `refresh_token_hash`, `created_at`, `expires_at`, `revoked_at`
- **universities** (BRD 5.2, 6.2): `id PK`, `name`, `slug UQ`, `status`, `subscription_status`, `created_at`
- **university_settings** (BRD 6.2, BR-15, BR-19): `id PK`, `university_id FK`, `timezone`, `default_language`, `default_validation_window_minutes`, `quiz_results_release_default`, `updated_at`
- **university_memberships** (BRD 6.1): `id PK`, `user_id FK`, `university_id FK`, `institutional_id`, `membership_status`, `joined_at`
- **roles** (BRD 6.1, 4.5, 4.6): `id PK`, `code UQ`, `name`, `scope`
- **membership_roles** (BRD 6.1): `membership_id PK/FK`, `role_id PK/FK`, `granted_by FK→university_memberships (optional)`, `granted_at`
- **platform_role_assignments** (BRD 4.5, 4.6): `id PK`, `user_id FK`, `role_id FK`, `granted_by FK→users (optional)`, `granted_at`, `revoked_at`
- **support_access_grants** (BRD BR-22, 8.5): `id PK`, `university_id FK`, `staff_user_id FK→users`, `approved_by FK→university_memberships`, `scope`, `reason`, `starts_at`, `expires_at`, `revoked_at`

### Academic

- **departments** (BRD 6.2): `id PK`, `university_id FK`, `name`, `code`, `status`
- **academic_periods** (BRD 6.2): `id PK`, `university_id FK`, `name`, `starts_on`, `ends_on`, `status`
- **courses** (BRD 6.2): `id PK`, `university_id FK`, `department_id FK`, `academic_period_id FK (optional)`, `code`, `title`, `status`
- **course_instructors** (BRD 6.2): `course_id PK/FK`, `membership_id PK/FK`, `university_id FK`, `teaching_role`, `assigned_at`
- **enrollments** (BRD 6.2): `id PK`, `university_id FK`, `course_id FK`, `membership_id FK`, `enrollment_status`, `enrolled_at`

### Materials

- **material_folders** (BRD 6.3): `id PK`, `course_id FK`, `parent_folder_id FK (optional)`, `name`, `created_by FK→university_memberships`, `deleted_at`, `deleted_by FK→university_memberships (optional)`
- **materials** (BRD 6.3): `id PK`, `university_id FK`, `course_id FK`, `folder_id FK (optional)`, `title`, `publication_status`, `download_allowed`, `active_version_id FK→material_versions (optional)`, `created_by FK→university_memberships`, `deleted_at`, `deleted_by FK→university_memberships (optional)`
- **material_versions** (BRD 6.3): `id PK`, `material_id FK`, `version_no`, `file_name`, `mime_type`, `file_size`, `storage_key`, `content_hash`, `version_status`, `indexed_job_id FK→processing_jobs (optional)`, `uploaded_by FK→university_memberships`, `uploaded_at`
- **tags** (BRD 6.3): `id PK`, `course_id FK`, `name`, `normalized_name`
- **material_tags** (BRD 6.3): `material_id PK/FK`, `tag_id PK/FK`
- **material_topics** (BRD 6.3, 6.9): `material_id PK/FK`, `topic_id PK/FK`
- **processing_jobs** (BRD 6.3, 8.10): `id PK`, `material_version_id FK`, `status`, `stage`, `embedding_model`, `embedding_dim`, `pipeline_version`, `attempts`, `error_message`, `started_at`, `finished_at`
- **document_chunks** (BRD 6.3, 6.4): `id PK`, `university_id FK`, `course_id FK`, `material_version_id FK`, `processing_job_id FK`, `chunk_index`, `content`, `embedding vector`, `page_start`, `page_end`, `section_path`, `token_count`, `metadata jsonb`

### AI Tutor

- **tutor_conversations** (BRD 6.4): `id PK`, `user_id FK`, `scope`, `university_id FK (optional)`, `course_id FK (optional)`, `membership_id FK (optional)`, `title`, `mode`, `language`, `knowledge_level`, `created_at`
- **tutor_messages** (BRD 6.4): `id PK`, `conversation_id FK`, `role`, `content`, `source_label`, `language`, `confidence_level`, `model_name`, `input_tokens`, `output_tokens`, `latency_ms`, `created_at`
- **tutor_citations** (BRD 6.4): `id PK`, `university_id FK`, `course_id FK`, `message_id FK`, `chunk_id FK (optional)`, `material_version_id FK`, `cited_excerpt`, `page_number`, `section_path`, `relevance_score`
- **tutor_sources** (BRD 6.4): `id PK`, `message_id FK`, `title`, `url`, `publisher`, `source_type`, `reliability_label`, `source_published_at`, `retrieved_at`
- **instructor_questions** (BRD 6.4, BR-18): `id PK`, `university_id FK`, `conversation_id FK`, `message_id FK (optional)`, `course_id FK`, `student_membership_id FK`, `question`, `status`, `answer`, `answered_by FK→university_memberships (optional)`, `answered_at`
- **ai_usage_logs** (BRD 8.10, OD-06/14): `id PK`, `user_id FK`, `university_id FK (optional)`, `message_id FK→tutor_messages (optional)`, `processing_job_id FK (optional)`, `feature`, `provider`, `model_name`, `input_tokens`, `output_tokens`, `estimated_cost`, `cost_currency`, `latency_ms`, `status`, `created_at`

### Quiz

- **questions** (BRD 6.5): `id PK`, `university_id FK`, `course_id FK`, `current_version_id FK→question_versions (optional)`, `source_material_version_id FK (optional)`, `source_page`, `generation_source`, `created_by FK→university_memberships`, `created_at`
- **question_versions** (BRD 6.5, BR-06): `id PK`, `question_id FK`, `course_id FK`, `version_no`, `question_type`, `difficulty`, `stem`, `explanation`, `rubric jsonb`, `max_score`, `approval_status`, `approved_by FK→university_memberships (optional)`, `approved_at`, `rejection_reason`
- **question_options** (BRD 6.5): `id PK`, `question_version_id FK`, `label`, `option_text`, `is_correct`, `position`
- **topics** (BRD 6.5, 6.9): `id PK`, `course_id FK`, `name`, `normalized_name`, `created_at`
- **question_topics** (BRD 6.5, 6.9): `question_version_id PK/FK`, `topic_id PK/FK`
- **quizzes** (BRD 6.5): `id PK`, `university_id FK`, `course_id FK`, `title`, `description`, `status`, `difficulty`, `time_limit_minutes`, `attempt_limit`, `available_from`, `available_until`, `question_count`, `randomization_mode`, `results_release_mode`, `show_correct_answers`, `show_explanations`, `created_by FK→university_memberships`, `published_by FK→university_memberships (optional)`, `published_at`
- **quiz_questions** (BRD 6.5): `quiz_id PK/FK`, `question_version_id PK/FK`, `course_id FK`, `question_id FK`, `position`, `points`
- **quiz_composition_rules** (BRD 6.5): `id PK`, `quiz_id FK`, `topic_id FK (optional)`, `difficulty (optional)`, `question_count`
- **quiz_sources** (BRD 6.5): `id PK`, `quiz_id FK`, `material_version_id FK (optional)`, `topic_id FK (optional)`
- **quiz_attempts** (BRD 6.6): `id PK`, `university_id FK`, `course_id FK`, `quiz_id FK`, `enrollment_id FK`, `attempt_no`, `status`, `started_at`, `deadline_at`, `submitted_at`, `last_autosaved_at`, `submission_source`, `graded_at`, `total_score`
- **attempt_questions** (BRD 6.5, 6.6): `id PK`, `attempt_id FK`, `question_version_id FK`, `course_id FK`, `question_id FK`, `position`, `option_order`, `points`
- **attempt_answers** (BRD 6.6): `id PK`, `attempt_question_id FK`, `selected_option_id FK (optional)`, `text_answer`, `is_correct`, `ai_suggested_points`, `ai_feedback`, `ai_confidence`, `grading_status`, `final_points`, `graded_by FK→university_memberships (optional)`, `graded_at`, `saved_at`

### Operations

- **buildings** (BRD 6.7, 6.8): `id PK`, `university_id FK`, `name`, `status`
- **classrooms** (BRD 6.8): `id PK`, `university_id FK`, `building_id FK`, `name`, `floor`, `capacity`
- **lectures** (BRD 6.7, 6.8): `id PK`, `university_id FK`, `course_id FK`, `instructor_membership_id FK`, `classroom_id FK (optional)`, `starts_at`, `ends_at`, `status`, `validation_window_minutes`, `attendance_finalized_by FK→university_memberships (optional)`, `attendance_finalized_at`
- **attendance_records** (BRD 6.7): `id PK`, `course_id FK`, `lecture_id FK`, `enrollment_id FK`, `status`, `validation_source`, `validated_at`, `marked_by FK→university_memberships (optional)`
- **attendance_correction_requests** (BRD 6.7): `id PK`, `attendance_record_id FK`, `requested_by FK→university_memberships`, `raised_during_lecture`, `reason`, `status`, `reviewed_by FK→university_memberships (optional)`, `decision_note`, `reviewed_at`
- **notifications** (BRD 6.10): `id PK`, `user_id FK`, `university_id FK (optional)`, `type`, `title`, `body`, `resource_type`, `resource_id`, `channel`, `delivery_status`, `sent_at`, `read_at`, `created_at`
- **notification_preferences** (BRD 6.10): `id PK`, `user_id FK`, `notification_type`, `channel`, `is_enabled`, `updated_at`
- **notification_policies** (BRD 6.10): `id PK`, `university_id FK`, `notification_type`, `channel`, `is_mandatory`, `updated_at`
- **audit_logs** (BRD 6.13, BR-22): `id PK`, `actor_user_id FK (optional)`, `actor_membership_id FK (optional)`, `university_id FK (optional)`, `access_grant_id FK→support_access_grants (optional)`, `action`, `resource_type`, `resource_id`, `old_value jsonb`, `new_value jsonb`, `justification`, `created_at`
- **import_batches** (BRD 6.12): `id PK`, `university_id FK`, `uploaded_by FK→university_memberships`, `import_type`, `source_format`, `status`, `summary jsonb`, `created_at`
- **import_errors** (BRD 6.12): `id PK`, `batch_id FK`, `row_no`, `field`, `error_type`, `message`


## Relationships and cardinalities (132)


79 drawn as lines; 53 represented by their FK attribute only, marked *(FK only, not drawn)*.

- `users` (1) — has — (0..N) `university_memberships` (`user_id`)
- `universities` (1) — has members — (0..N) `university_memberships` (`university_id`)
- `university_memberships` (1) — granted — (0..N) `membership_roles` (`membership_id`)
- `roles` (1) — assigned in — (0..N) `membership_roles` (`role_id`)
- `university_memberships` (0..1) — grants — (0..N) `membership_roles` (`granted_by`) *(FK only, not drawn)*
- `users` (1) — issued tokens — (0..N) `auth_tokens` (`user_id`)
- `university_memberships` (0..1) — issues — (0..N) `auth_tokens` (`issued_by`) *(FK only, not drawn)*
- `users` (1) — has sessions — (0..N) `user_sessions` (`user_id`)
- `users` (1) — holds platform role — (0..N) `platform_role_assignments` (`user_id`)
- `roles` (1) — assigned in — (0..N) `platform_role_assignments` (`role_id`)
- `users` (0..1) — grants platform role — (0..N) `platform_role_assignments` (`granted_by`) *(FK only, not drawn)*
- `universities` (1) — approves support access — (0..N) `support_access_grants` (`university_id`)
- `users` (1) — staff access via — (0..N) `support_access_grants` (`staff_user_id`)
- `university_memberships` (1) — approves — (0..N) `support_access_grants` (`approved_by`) *(FK only, not drawn)*
- `universities` (1) — configured by — (0..1) `university_settings` (`university_id`)
- `universities` (1) — contains — (0..N) `departments` (`university_id`)
- `universities` (1) — defines — (0..N) `academic_periods` (`university_id`)
- `universities` (1) — scopes — (0..N) `courses` (`university_id`) *(FK only, not drawn)*
- `departments` (1) — offers — (0..N) `courses` (`department_id`)
- `academic_periods` (0..1) — schedules — (0..N) `courses` (`academic_period_id`)
- `courses` (1) — taught by — (0..N) `course_instructors` (`course_id`)
- `university_memberships` (1) — teaches — (0..N) `course_instructors` (`membership_id`)
- `universities` (1) — scopes — (0..N) `course_instructors` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — has — (0..N) `enrollments` (`course_id`)
- `university_memberships` (1) — enrolled via — (0..N) `enrollments` (`membership_id`)
- `universities` (1) — scopes — (0..N) `enrollments` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — organised in — (0..N) `material_folders` (`course_id`)
- `material_folders` (0..1) — contains subfolders — (0..N) `material_folders` (`parent_folder_id`)
- `university_memberships` (1) — creates — (0..N) `material_folders` (`created_by`) *(FK only, not drawn)*
- `university_memberships` (0..1) — deletes — (0..N) `material_folders` (`deleted_by`) *(FK only, not drawn)*
- `universities` (1) — scopes — (0..N) `materials` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — contains materials — (0..N) `materials` (`course_id`)
- `material_folders` (0..1) — contains — (0..N) `materials` (`folder_id`)
- `material_versions` (0..1) — is active version of — (0..1) `materials` (`active_version_id`) *(FK only, not drawn)*
- `university_memberships` (1) — creates — (0..N) `materials` (`created_by`) *(FK only, not drawn)*
- `university_memberships` (0..1) — deletes — (0..N) `materials` (`deleted_by`) *(FK only, not drawn)*
- `materials` (1) — versioned as — (1..N) `material_versions` (`material_id`)
- `processing_jobs` (0..1) — is indexed run of — (0..1) `material_versions` (`indexed_job_id`) *(FK only, not drawn)*
- `university_memberships` (1) — uploads — (0..N) `material_versions` (`uploaded_by`) *(FK only, not drawn)*
- `courses` (1) — defines — (0..N) `tags` (`course_id`)
- `materials` (1) — tagged in — (0..N) `material_tags` (`material_id`)
- `tags` (1) — applied in — (0..N) `material_tags` (`tag_id`)
- `materials` (1) — classified by topic — (0..N) `material_topics` (`material_id`)
- `topics` (1) — classifies materials in — (0..N) `material_topics` (`topic_id`) *(FK only, not drawn)*
- `material_versions` (1) — processed by — (0..N) `processing_jobs` (`material_version_id`)
- `universities` (1) — scopes — (0..N) `document_chunks` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — scoped to — (0..N) `document_chunks` (`course_id`)
- `material_versions` (1) — split into — (0..N) `document_chunks` (`material_version_id`)
- `processing_jobs` (1) — produced — (0..N) `document_chunks` (`processing_job_id`) *(FK only, not drawn)*
- `users` (1) — owns — (0..N) `tutor_conversations` (`user_id`)
- `universities` (0..1) — scopes — (0..N) `tutor_conversations` (`university_id`)
- `courses` (0..1) — scopes — (0..N) `tutor_conversations` (`course_id`)
- `university_memberships` (0..1) — participates via — (0..N) `tutor_conversations` (`membership_id`)
- `tutor_conversations` (1) — contains — (0..N) `tutor_messages` (`conversation_id`)
- `universities` (1) — scopes — (0..N) `tutor_citations` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — scopes — (0..N) `tutor_citations` (`course_id`) *(FK only, not drawn)*
- `tutor_messages` (1) — cites via — (0..N) `tutor_citations` (`message_id`)
- `document_chunks` (0..1) — cited in — (0..N) `tutor_citations` (`chunk_id`)
- `material_versions` (1) — cited version in — (0..N) `tutor_citations` (`material_version_id`)
- `tutor_messages` (1) — references — (0..N) `tutor_sources` (`message_id`)
- `universities` (1) — scopes — (0..N) `instructor_questions` (`university_id`) *(FK only, not drawn)*
- `tutor_conversations` (1) — escalates — (0..N) `instructor_questions` (`conversation_id`)
- `tutor_messages` (0..1) — escalated from — (0..N) `instructor_questions` (`message_id`) *(FK only, not drawn)*
- `courses` (1) — about — (0..N) `instructor_questions` (`course_id`)
- `university_memberships` (1) — asks — (0..N) `instructor_questions` (`student_membership_id`) *(FK only, not drawn)*
- `university_memberships` (0..1) — answers — (0..N) `instructor_questions` (`answered_by`) *(FK only, not drawn)*
- `users` (1) — generates — (0..N) `ai_usage_logs` (`user_id`)
- `universities` (0..1) — charged to — (0..N) `ai_usage_logs` (`university_id`) *(FK only, not drawn)*
- `tutor_messages` (0..1) — generated — (0..N) `ai_usage_logs` (`message_id`) *(FK only, not drawn)*
- `processing_jobs` (0..1) — generated — (0..N) `ai_usage_logs` (`processing_job_id`) *(FK only, not drawn)*
- `universities` (1) — scopes — (0..N) `questions` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — bank for — (0..N) `questions` (`course_id`)
- `question_versions` (0..1) — is current version of — (0..1) `questions` (`current_version_id`) *(FK only, not drawn)*
- `material_versions` (0..1) — source for — (0..N) `questions` (`source_material_version_id`)
- `university_memberships` (1) — creates — (0..N) `questions` (`created_by`) *(FK only, not drawn)*
- `questions` (1) — versioned as — (1..N) `question_versions` (`question_id`)
- `courses` (1) — scopes — (0..N) `question_versions` (`course_id`) *(FK only, not drawn)*
- `university_memberships` (0..1) — approves — (0..N) `question_versions` (`approved_by`) *(FK only, not drawn)*
- `question_versions` (1) — has options — (0..N) `question_options` (`question_version_id`)
- `courses` (1) — defines topics — (0..N) `topics` (`course_id`)
- `question_versions` (1) — tagged with — (0..N) `question_topics` (`question_version_id`)
- `topics` (1) — classifies — (0..N) `question_topics` (`topic_id`)
- `universities` (1) — scopes — (0..N) `quizzes` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — contains — (0..N) `quizzes` (`course_id`)
- `university_memberships` (1) — creates — (0..N) `quizzes` (`created_by`) *(FK only, not drawn)*
- `university_memberships` (0..1) — publishes — (0..N) `quizzes` (`published_by`) *(FK only, not drawn)*
- `quizzes` (1) — includes — (0..N) `quiz_questions` (`quiz_id`)
- `question_versions` (1) — used in — (0..N) `quiz_questions` (`question_version_id`)
- `courses` (1) — scopes — (0..N) `quiz_questions` (`course_id`) *(FK only, not drawn)*
- `questions` (1) — pooled as — (0..N) `quiz_questions` (`question_id`) *(FK only, not drawn)*
- `quizzes` (1) — composed by — (0..N) `quiz_composition_rules` (`quiz_id`)
- `topics` (0..1) — draws from topic — (0..N) `quiz_composition_rules` (`topic_id`)
- `quizzes` (1) — generated from — (0..N) `quiz_sources` (`quiz_id`)
- `material_versions` (0..1) — source material for — (0..N) `quiz_sources` (`material_version_id`)
- `topics` (0..1) — source topic for — (0..N) `quiz_sources` (`topic_id`) *(FK only, not drawn)*
- `universities` (1) — scopes — (0..N) `quiz_attempts` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — scopes — (0..N) `quiz_attempts` (`course_id`) *(FK only, not drawn)*
- `quizzes` (1) — attempted in — (0..N) `quiz_attempts` (`quiz_id`)
- `enrollments` (1) — makes — (0..N) `quiz_attempts` (`enrollment_id`)
- `quiz_attempts` (1) — drew — (1..N) `attempt_questions` (`attempt_id`)
- `question_versions` (1) — drawn as — (0..N) `attempt_questions` (`question_version_id`)
- `courses` (1) — scopes — (0..N) `attempt_questions` (`course_id`) *(FK only, not drawn)*
- `questions` (1) — drawn as — (0..N) `attempt_questions` (`question_id`) *(FK only, not drawn)*
- `attempt_questions` (1) — answered by — (0..1) `attempt_answers` (`attempt_question_id`)
- `question_options` (0..1) — selected in — (0..N) `attempt_answers` (`selected_option_id`)
- `university_memberships` (0..1) — grades — (0..N) `attempt_answers` (`graded_by`) *(FK only, not drawn)*
- `universities` (1) — has — (0..N) `buildings` (`university_id`)
- `universities` (1) — scopes — (0..N) `classrooms` (`university_id`) *(FK only, not drawn)*
- `buildings` (1) — contains — (0..N) `classrooms` (`building_id`)
- `universities` (1) — scopes — (0..N) `lectures` (`university_id`) *(FK only, not drawn)*
- `courses` (1) — scheduled as — (0..N) `lectures` (`course_id`)
- `university_memberships` (1) — teaches — (0..N) `lectures` (`instructor_membership_id`)
- `classrooms` (0..1) — hosts — (0..N) `lectures` (`classroom_id`)
- `university_memberships` (0..1) — finalises attendance for — (0..N) `lectures` (`attendance_finalized_by`) *(FK only, not drawn)*
- `courses` (1) — scopes — (0..N) `attendance_records` (`course_id`) *(FK only, not drawn)*
- `lectures` (1) — records — (0..N) `attendance_records` (`lecture_id`)
- `enrollments` (1) — recorded for — (0..N) `attendance_records` (`enrollment_id`)
- `university_memberships` (0..1) — marks — (0..N) `attendance_records` (`marked_by`) *(FK only, not drawn)*
- `attendance_records` (1) — challenged by — (0..N) `attendance_correction_requests` (`attendance_record_id`)
- `university_memberships` (1) — requests correction in — (0..N) `attendance_correction_requests` (`requested_by`) *(FK only, not drawn)*
- `university_memberships` (0..1) — reviews — (0..N) `attendance_correction_requests` (`reviewed_by`) *(FK only, not drawn)*
- `users` (1) — receives — (0..N) `notifications` (`user_id`)
- `universities` (0..1) — scopes — (0..N) `notifications` (`university_id`)
- `users` (1) — sets preferences — (0..N) `notification_preferences` (`user_id`)
- `universities` (1) — sets policy — (0..N) `notification_policies` (`university_id`)
- `users` (0..1) — acts in — (0..N) `audit_logs` (`actor_user_id`)
- `university_memberships` (0..1) — acted as — (0..N) `audit_logs` (`actor_membership_id`) *(FK only, not drawn)*
- `universities` (0..1) — scopes — (0..N) `audit_logs` (`university_id`) *(FK only, not drawn)*
- `support_access_grants` (0..1) — authorises — (0..N) `audit_logs` (`access_grant_id`) *(FK only, not drawn)*
- `universities` (1) — imports into — (0..N) `import_batches` (`university_id`)
- `university_memberships` (1) — uploads — (0..N) `import_batches` (`uploaded_by`)
- `import_batches` (1) — reported errors — (0..N) `import_errors` (`batch_id`)

## Allowed values (to enforce as CHECK constraints / enums in the logical stage)

- `users.account_status`: invited, active, suspended, deactivated. Provisioning
  creates the `users` row in the invited state; activation consumes an
  `auth_tokens` row of purpose activation/invitation.
- `auth_tokens.purpose`: activation, invitation, password_reset, email_verification.
- `roles.scope`: platform, university. University role codes: university_admin,
  instructor, student. Platform role codes: system_administrator, company_staff.
  Platform roles are assigned only through `platform_role_assignments`;
  university roles only through `membership_roles`.
- `materials.publication_status`: draft, published.
- `material_versions.version_status`: uploaded, processing, ready, failed,
  superseded. This is the authoritative lifecycle state, derived from
  `processing_jobs`; there is no separate processing status on the version.
- `processing_jobs.status`: queued, running, succeeded, failed.
- `tutor_conversations.scope`: global, university. `mode`: quick_answer,
  deep_research, resource_discovery, study_guide.
- `tutor_messages.role`: user, assistant, system.
  `source_label`: course_grounded, general_knowledge, mixed, not_applicable.
  A mixed answer is labelled `mixed` at message level; span-level labels are a
  logical-stage refinement.
- `question_versions.question_type`: mcq, true_false, short_answer.
  `difficulty`: easy, medium, hard. `approval_status`: draft, approved, rejected, superseded.
- `quizzes.status`: draft, published, closed. `quizzes.difficulty` (the
  generation request only): easy, medium, hard, mixed. `randomization_mode`: none,
  shuffle, random_selection. `results_release_mode`: immediate, after_close,
  instructor_release.
- `quiz_attempts.status`: in_progress, submitted, auto_submitted, graded.
  `submission_source`: manual, timer_expiry.
- `attempt_answers.grading_status`: ungraded, auto_graded, ai_suggested,
  instructor_approved.
- `lectures.status`: draft, published, cancelled, completed.
- `attendance_records.status`: present, absent — only these two values.
  `validation_source`: location, manual, correction.
- `attendance_correction_requests.status`: pending, approved, rejected.
- `notifications.channel` / `notification_preferences.channel` /
  `notification_policies.channel`: in_app, email.
  `notifications.delivery_status`: pending, sent, delivered, failed, read.
- `universities.subscription_status`: trial, active, suspended, cancelled
  (commercial state only; pricing/payment deferred, OD-18).
- `instructor_questions.status`: open, answered, closed.
- `ai_usage_logs.status`: succeeded, failed, rate_limited.
- `import_batches.status`: uploaded, validating, imported, partially_imported, failed.
- `university_memberships.membership_status`: invited, active, suspended, removed.
- `enrollments.enrollment_status`: active, completed, withdrawn, suspended.
- `tutor_sources.source_type`: official_institution, peer_reviewed_research,
  educational_platform, textbook, video_lecture, other_web (BRD 6.4 source
  hierarchy, in that priority order). `reliability_label`: high, medium, low,
  unverified.
- `support_access_grants.scope`: read_only, support_write (never unrestricted;
  the grant also carries reason and expiry).
- `course_instructors.teaching_role`: lead_instructor, co_instructor,
  teaching_assistant.
- `courses.status`: draft, active, archived (`academic_period_id` is required
  once a course leaves draft). `departments.status`: active, archived.
  `academic_periods.status`: planned, active, closed.
- `tutor_messages.confidence_level`: high, medium, low.
- `quiz_sources` must carry at least one of `material_version_id`, `topic_id`
  (CHECK rule in the logical stage).
- `processing_jobs.stage`: extraction, chunking, embedding, indexing
  (the pipeline stage a queued/running/failed job is in or failed at).
- `import_batches.import_type`: memberships, enrollments, courses,
  timetable (extensible catalogue; a new import kind adds a value, not a
  schema change). `source_format`: csv, xlsx.
- Notification types (`notifications.type`,
  `notification_preferences.notification_type`,
  `notification_policies.notification_type`) share one extensible catalogue:
  material_published, quiz_published, quiz_results_released,
  attendance_correction_decided, lecture_cancelled, lecture_rescheduled,
  instructor_question_answered, import_completed, account_invitation,
  support_access_granted. New features add catalogue values; preferences and
  policies key on the same values.
- `buildings.status`: active, inactive, archived.
  `universities.status`: active, suspended, archived (institutional state;
  distinct from `subscription_status`, the commercial state).
- `ai_usage_logs.feature`: tutor_answer, deep_research, resource_discovery,
  study_guide, quiz_generation, short_answer_grading, material_embedding
  (extensible catalogue, one value per AI call site).

## Uniqueness rules (to enforce in the logical stage)

- `users.email`, `universities.slug`, `roles.code` are unique.
- One `university_settings` row per university; one membership per
  (user, university) while active; one row per (membership, role) and per
  (user, platform role) while not revoked.
- One enrollment per (course, membership); one course-instructor row per
  (course, membership).
- One material version per (material, version_no); one question version per
  (question, version_no); one option position per question version.
- One topic per (course, normalized_name); one tag per (course, normalized_name);
  one question-topic row per (question version, topic); one material-topic row
  per (material, topic).
- One quiz-question row per (quiz, question version) in the fixed list/pool
  and per (quiz, question_id), so two versions of one question can never both
  be in a quiz pool; one attempt per (quiz, enrollment, attempt_no); one
  attempt-question row per (attempt, position), per (attempt, question
  version) and per (attempt, question_id), so an attempt never draws two
  versions of one question; at most one attempt-answer per attempt-question.
  MCQ selection has exactly one storage path:
  `attempt_answers.selected_option_id`.
- One attendance record per (lecture, enrollment).
- One notification preference per (user, notification_type, channel); one
  notification policy per (university, notification_type, channel).
- `auth_tokens.token_hash` and `user_sessions.refresh_token_hash` are unique;
  tokens are single-use (`consumed_at`) and expire (`expires_at`).
- One chunk per (processing_job, chunk_index); `material_versions.indexed_job_id`
  points to a succeeded job of that same version.

## Design rules

- Global identity is separate from university membership, role and course
  permission (BRD 6.1, BR-03/BR-04). A public Global account grants no university
  access; access flows only through `university_memberships`, `membership_roles`,
  `course_instructors` and `enrollments`. System administrators and company staff
  hold platform roles through `platform_role_assignments` only, which by itself
  grants no university data access.
- Company personnel have no automatic access to university data (BR-22).
  Exceptional access requires a `support_access_grants` row: approved by a
  university membership, scoped, justified, time-boxed (`starts_at`/`expires_at`)
  and revocable; every action taken under it is written to `audit_logs` with
  `access_grant_id` and `justification`.
- Account security is modelled, not assumed: activation/invitation/password-reset/
  email-verification tokens in `auth_tokens` (hashed, expiring, single-use),
  refresh sessions in `user_sessions` (hashed, revocable), and lockout state on
  `users` (`failed_login_count`, `locked_until`, `password_changed_at`) (BRD 6.1, 8.4).
- Institutional defaults administrators configure (BR-15, BR-19) live in
  `university_settings` (one row per university): timezone, default language,
  default attendance validation window, default quiz results release. A lecture
  may override the validation window. `subscription_status` on `universities`
  records commercial state only — pricing and payment are postponed (OD-18).

### Tenant isolation: reachable and enforceable (BR-20, OD-11)

Every institutional row reaches exactly one university, and where several paths
meet, the paths must agree. Denormalised tenant/course keys
(`university_id` on `courses`, `classrooms`, `materials`, `questions`,
`quizzes`, `enrollments`, `course_instructors`, `lectures`, `quiz_attempts`,
`document_chunks`, `tutor_citations`, `instructor_questions`; `course_id` on
`question_versions`, `quiz_questions`, `attempt_questions`, `quiz_attempts`,
`attendance_records`, `tutor_citations`; `question_id` on `quiz_questions`,
`attempt_questions`) exist so the logical stage can enforce agreement. They
are not free-standing data: each rule below names its enforcement mechanism —
a composite foreign key on named columns, a unique index, a CHECK, or a
trigger where no key path exists. Parent tables carry the matching unique keys
the composite FKs reference (e.g. `departments(id, university_id)`,
`courses(id, university_id)`, `courses(id, course_id)`-style pairs read as
`(id, university_id)` / `(id, course_id)` as applicable, `topics(id, course_id)`,
`quizzes(id, course_id)`, `question_versions(id, question_id, course_id)`,
`roles(id, scope)`, `university_memberships(id, user_id)`,
`question_versions(id, question_id)`).
Trigger-enforced rules must fire when the parent row changes, not only the
child; the simplest sound approach, adopted here, is that tenant and course
keys (`university_id`, `course_id`, and the parent links they mirror) are
unchangeable after insert — the logical stage enforces this with UPDATE
triggers or column privileges, so a parent-side edit cannot silently break
an agreement a child-side check already validated.

- `courses.university_id` equals its department's university — composite FK
  `courses(department_id, university_id)` → `departments(id, university_id)`;
  its academic period, when set, is the same university — composite FK
  `courses(academic_period_id, university_id)` →
  `academic_periods(id, university_id)`.
- `classrooms.university_id` equals its building's university — composite FK
  `classrooms(building_id, university_id)` → `buildings(id, university_id)`.
- `enrollments`: course, membership and `university_id` agree — composite FKs
  `enrollments(course_id, university_id)` → `courses(id, university_id)` and
  `enrollments(membership_id, university_id)` →
  `university_memberships(id, university_id)`. `course_instructors`: same two
  composite FKs.
- `lectures`: course, instructor membership, classroom and `university_id`
  agree — composite FKs on `(course_id, university_id)`,
  `(instructor_membership_id, university_id)` and
  `(classroom_id, university_id)`; the lecture instructor must be a
  `course_instructors` row of that course — composite FK
  `lectures(course_id, instructor_membership_id)` →
  `course_instructors(course_id, membership_id)`.
- `attendance_records`: lecture's course = enrollment's course =
  `course_id` — composite FKs `attendance_records(lecture_id, course_id)` →
  `lectures(id, course_id)` and `attendance_records(enrollment_id, course_id)`
  → `enrollments(id, course_id)`.
- `quiz_attempts`: quiz's course = enrollment's course = `course_id`, and
  `university_id` matches — composite FKs `(quiz_id, course_id)` →
  `quizzes(id, course_id)`, `(enrollment_id, course_id)` →
  `enrollments(id, course_id)`, `(course_id, university_id)` →
  `courses(id, university_id)`.
- `materials`, `questions`, `quizzes` carry `university_id` as tenant roots —
  composite FK `(course_id, university_id)` → `courses(id, university_id)` on
  each, so row-level security can filter them directly if OD-11 chooses RLS.
- `question_versions.course_id` equals its question's course — composite FK
  `question_versions(question_id, course_id)` → `questions(id, course_id)`.
- `quiz_questions`: quiz course = question-version course = `course_id`, and
  `question_id` is the version's question — composite FKs
  `(quiz_id, course_id)` → `quizzes(id, course_id)` and
  `(question_version_id, question_id, course_id)` →
  `question_versions(id, question_id, course_id)`; unique index
  `(quiz_id, question_id)` (one version per question per quiz, F3).
- `attempt_questions`: same pattern — composite FKs `(attempt_id, course_id)`
  → `quiz_attempts(id, course_id)` and
  `(question_version_id, question_id, course_id)` →
  `question_versions(id, question_id, course_id)`; unique index
  `(attempt_id, question_id)` (one version per question per attempt, F3).
- `question_topics`: topic's course = question version's course — trigger
  (no single key path joins both sides), or denormalise `course_id` onto
  `question_topics` in the logical stage and use composite FKs
  `(question_version_id, course_id)` and `(topic_id, course_id)` →
  `topics(id, course_id)`.
- `quiz_composition_rules`: topic, when set, belongs to the quiz's course —
  trigger, or the same denormalised-`course_id` composite-FK pattern.
- `quiz_sources`: topic, when set, belongs to the quiz's course (trigger or
  denormalised composite FK as above); source material version belongs to a
  material of the quiz's course — trigger (material versions carry no course
  key); at least one of material/topic set — CHECK.
- `questions.source_material_version_id` belongs to a material of the same
  course — trigger.
- `attempt_answers.selected_option_id`, when set, belongs to the attempt
  question's `question_version_id` — trigger (option → version vs
  attempt-question → version), or denormalise `question_version_id` onto
  `attempt_answers` and use composite FK
  `(selected_option_id, question_version_id)` →
  `question_options(id, question_version_id)`. This is the only MCQ selection
  storage path (F2); multi-answer MCQ is not in the BRD and returns only if
  the SRS enables it.
- `tutor_conversations`: for university scope, university = membership's
  university and course belongs to that university — composite FKs
  `(membership_id, university_id)` and `(course_id, university_id)`; global
  scope carries none — CHECK on `scope` vs the three nullable keys. The
  conversation's membership must belong to the conversation's owner, so user
  A's conversation can never carry user B's membership and inherit B's
  course access (BR-05, BRD 8.5) — composite FK
  `tutor_conversations(membership_id, user_id)` →
  `university_memberships(id, user_id)`.
- `tutor_citations`: chunk's course = conversation's course = `course_id`,
  `university_id` matches — composite FK `(chunk_id, course_id)` →
  `document_chunks(id, course_id)` when `chunk_id` is set, plus trigger
  joining message → conversation for the conversation-course side; cited
  material version is the chunk's version (or the version the excerpt was
  taken from, if the chunk was later reprocessed) — trigger.
- `instructor_questions`: course, student membership and conversation agree —
  composite FKs `(course_id, university_id)` and
  `(student_membership_id, university_id)`; conversation side by trigger,
  which also requires `student_membership_id` to equal the conversation's
  `membership_id` (the escalating student is the conversation's owner, per
  the rule above).
- `document_chunks`: course, material version and processing job agree —
  composite FK `(course_id, university_id)`, and the chunk's `course_id`
  equals its material version's material's course — trigger (material
  versions carry no course key, so no composite-FK path exists);
  job-processed-this-version and
  `material_versions.indexed_job_id` is a succeeded job of the same version —
  trigger (or composite FK `(indexed_job_id, id)` →
  `processing_jobs(id, material_version_id)` in the logical stage).
- `materials.active_version_id` belongs to the same material — composite FK
  `materials(active_version_id, id)` → `material_versions(id, material_id)`.
- `questions.current_version_id` belongs to the same question and points to
  an approved version — composite FK `questions(current_version_id, id)` →
  `question_versions(id, question_id)`, plus a trigger (or partial unique
  index pattern in the logical stage) rejecting a current version whose
  `approval_status` is not approved; treated exactly like
  `materials.active_version_id`: it moves only to a ready-to-use (approved)
  version, and the previous current version stays in place until then.
- Circular foreign keys: `materials.active_version_id`,
  `questions.current_version_id` and `material_versions.indexed_job_id`
  each point back at a child row, so in the DDL these three constraints must
  be declared DEFERRABLE (initially deferred) to allow inserting the parent
  and child in one transaction.
- `material_folders.parent_folder_id` and `materials.folder_id` are in the
  same course — composite FKs `(parent_folder_id, course_id)` →
  `material_folders(id, course_id)` and `(folder_id, course_id)` →
  `material_folders(id, course_id)`. `topics`/`tags` only classify their own
  course's questions/materials — composite FKs via `question_topics` /
  `material_topics` / `material_tags` triggers or denormalised course keys as
  above.
- Role scope: a membership role must have `roles.scope = university` and a
  platform role `scope = platform` — composite FK `(role_id, scope)` →
  `roles(id, scope)` with a constant scope column on each assignment table
  (or CHECK + trigger). `support_access_grants.approved_by` must hold the
  `university_admin` role in that same university — trigger checking
  `membership_roles`.
- `attendance_correction_requests.requested_by` is the enrollment's own
  membership (a student challenges only their own record) — trigger joining
  request → attendance record → enrollment, or denormalise `membership_id`
  onto the request and use composite FKs `(attendance_record_id,
  membership_id)` and `(requested_by, membership_id)`-style keys in the
  logical stage.
- `quiz_composition_rules` counts sum to `quizzes.question_count` —
  checked at publish time (trigger on the quiz's transition to published,
  summing its composition rules); a draft may be temporarily inconsistent
  while being configured, a published quiz may not.
- Row-level security (if OD-11 chooses it): tables carrying `university_id`
  filter directly on it. Every other university-data table has no tenant key,
  so its policy works through a join; the policy path for each is:
  `material_folders`, `tags`, `topics` → `courses` via `course_id`;
  `material_tags`, `material_topics` → `materials` via `material_id`;
  `material_versions` → `materials` via `material_id`;
  `processing_jobs` → `material_versions` → `materials`;
  `tutor_messages`, `tutor_sources` → `tutor_conversations` via
  `conversation_id` / `message_id` (global-scope conversations are visible
  to their owner only, university-scope rows to that university);
  `question_versions` → `courses` via `course_id`;
  `question_options` → `question_versions` via `question_version_id`;
  `question_topics` → `topics` via `topic_id` (then `courses`);
  `quiz_questions`, `attempt_questions` → `courses` via `course_id`;
  `quiz_composition_rules`, `quiz_sources` → `quizzes` via `quiz_id`;
  `attempt_answers` → `attempt_questions` via `attempt_question_id`;
  `attendance_records` → `courses` via `course_id`;
  `attendance_correction_requests` → `attendance_records` via
  `attendance_record_id`;
  `import_errors` → `import_batches` via `batch_id`;
  `membership_roles` → `university_memberships` via `membership_id`.
  Stated here so the DDL stage implements join policies rather than assuming
  a column. `tutor_messages` and `attempt_answers` will be large tables, so
  if OD-11 chooses RLS, add a denormalised `university_id` to those two
  (constrained like the other tenant keys) instead of paying a join per row
  in their policies.

Isolation acceptance tests (one per rule, to run against the DDL): for each rule
above, attempt an insert/update that crosses universities or courses (e.g.
enroll a membership of university A in a course of university B; cite a chunk
from another course; set `active_version_id` to another material's version;
draw an attempt question from another course's bank; select an option from
another question version; put two versions of one question in one quiz;
attach another user's membership to a conversation; escalate an instructor
question under a membership that is not the conversation's; point
`current_version_id` at another question's version or at an unapproved
version; file a correction request for another student's enrollment;
publish a quiz whose composition counts do not sum to `question_count`;
insert a chunk whose `course_id` differs from its material version's course;
update a parent row's tenant/course key after children exist) and
verify the database rejects it, plus a row-level-security test that a
university-scoped session cannot read another university's rows in each tenant
table, including the join-policy tables.

### Materials, processing and RAG eligibility

- Materials and questions are versioned. Replacing a material or editing a
  question creates a new version; published quizzes, submitted attempts and
  existing citations keep pointing at the version they used.
- `material_versions.version_status` is the authoritative lifecycle state,
  derived from its processing jobs. `materials.active_version_id` moves only to
  a `ready` version. While a replacement is processing or has failed, the
  previous version stays active and downloadable, and the instructor is
  notified; unpublished or outdated content is never silently exposed (BRD 6.3).
- Every chunk belongs to one material version, one course, one university and
  the exact `processing_jobs` run that produced it, and keeps page/section
  provenance. The job records `embedding_model`, `embedding_dim` and
  `pipeline_version`, so mixed-model or failed-run chunks are identifiable.
- AI features may retrieve a chunk only when **all** hold: its material is
  `published` and not deleted, its version is the material's active version,
  and the chunk belongs to that version's `indexed_job_id` (the one successful
  run). Draft, deleted, failed-processing or superseded-run content must never
  reach the Tutor or quiz generation (BRD 6.3, 6.4). Retrieval additionally
  uses only chunks whose job's `embedding_model` is the platform's current
  model: a pgvector column has one fixed dimension, so changing the embedding
  model (or dimension) means re-indexing, never mixing models in one search.
- `tutor_messages.source_label` records course-grounded vs general knowledge
  (including `mixed`) in the data, not only in the UI. External research
  references live in `tutor_sources`; fabricated citations are prohibited.
  `tutor_citations.cited_excerpt` snapshots the cited text and `chunk_id` is
  optional, so citations survive reprocessing or chunk deletion.
- Escalation copies only the question into `instructor_questions`; the
  instructor gets no access to the student's conversation (BR-18). Private
  Tutor conversations are not visible to instructors by default.

### Quizzes, randomisation and grading

- Approval lives on `question_versions`, with `question_type` and `difficulty`
  fixed per version: editing an approved question creates a new unapproved
  version. Only approved versions may enter `quiz_questions` or random
  selection (BR-06). Rejection records `rejection_reason`.
  `questions.current_version_id` names the version new quizzes draw from;
  approving a new version supersedes the previous approved version
  (`approval_status = superseded`) for new quizzes and random selection,
  while existing quizzes and attempts keep the versions they already hold.
  At most one version of each question appears in a quiz pool and in an
  attempt, enforced by the `(quiz_id, question_id)` and
  `(attempt_id, question_id)` unique indexes.
- Topics are a per-course academic taxonomy (`topics`, `question_topics`),
  separate from material `tags`. `material_topics` links materials to the
  same topics, so weak-topic analytics (BRD 6.9) can recommend materials by
  topic, not only through a question's source material. `quiz_composition_rules` stores the required
  topic/difficulty distribution (topic and difficulty each optional per rule);
  `quiz_sources` records the material versions/topics a quiz is generated from
  (at least one of the two, CHECK). `quiz_composition_rules` is authoritative
  for the quiz's make-up: its `question_count` values must sum to
  `quizzes.question_count`; `quizzes.difficulty` (easy/medium/hard/mixed) is
  only the generation request, not the stored distribution. The sum is
  enforced at publish time (see isolation rules); drafts may be temporarily
  inconsistent while configured.
- `quiz_questions` is the fixed question list when `randomization_mode` is
  none/shuffle, and the approved pool to draw from when it is
  random_selection. At attempt start the exact drawn set is materialised in
  `attempt_questions` (question version, position, shuffled `option_order`,
  points snapshot), so unanswered questions can be shown, the same quiz is
  restored after interruption, and what each student was given is provable.
  `attempt_answers` reference the attempt-question; the question version is
  reachable through it.
- Points precedence: `attempt_questions.points` (snapshot at draw) wins for
  grading; `quiz_questions.points` is the configured value copied at draw;
  `question_versions.max_score` is the default when a quiz does not override.
- Objective questions are auto-graded by approved keys (BR-07). MCQ
  selection has exactly one storage path,
  `attempt_answers.selected_option_id`, constrained to an option of the
  attempt question's version; multi-answer MCQ is not in the BRD and is not
  modelled until the SRS enables it. Short-answer AI grades are suggestions
  (`ai_suggested_points`, `ai_feedback`, `ai_confidence`, `grading_status`);
  the final grade requires instructor approval (BR-08, BR-09).
  `attempt_answers.saved_at` supports per-answer autosave recovery.
- Quiz configuration is explicit, not a settings blob: `question_count`,
  `randomization_mode`, `results_release_mode`, `show_correct_answers`,
  `show_explanations`, plus `published_by`/`published_at`. A quiz draft may be
  empty while configured; publishing requires at least one approved question
  and a composition the approved bank can satisfy, otherwise the instructor
  is warned rather than the distribution silently changing (BRD 6.5).

### Attendance, timetable, notifications, operations

- Attendance has only Present/Absent. When a lecture's validation window
  opens, one `attendance_records` row (Absent) is created for every active
  enrollment of the course, so every student has a record to validate,
  be marked on, or challenge; a student who enrols after the window opens
  gets a record on enrollment if the lecture is not yet finalised, and
  cancelling a lecture leaves its unfinalised records in place but ignored:
  a cancelled lecture is never finalised, so its records never enter
  percentages (statuses stay present/absent only; nothing is deleted).
  A correction's `requested_by` must be the enrollment's own membership
  (mechanism named in the isolation rules). Successful validation
  or instructor marking flips the record to Present. Instructor finalisation
  is explicit, manual changes and corrections are auditable, correction
  requests may be raised during the lecture (`raised_during_lecture`), and
  percentages count finalised lectures only (BR-10 to BR-17). Location-based
  validation is not claimed to work until it is tested in the real building.
- Timetable changes are published explicitly (`lectures.status` draft →
  published; cancelled lectures notify). Pilot rule: one `courses` row is one
  offering in one academic period — reusing a course in a new period creates a
  new row, so enrollments, attendance and quizzes never mix terms.
  `course_offerings` and sections are deferred until the pilot needs them.
  Because the bank, topics, tags and materials hang off one term's course row,
  a new term starts empty unless copied: the planned procedure is a
  "copy to new offering" operation that clones topics, tags, approved
  questions (as new questions with their current approved version) and
  material references into the new course row. Copying is the committed
  approach: it keeps every existing key intact. Moving the bank to
  catalogue level instead would re-key `questions`, `topics` and
  `materials` and is not planned; if offerings ever force it, that is a
  deliberate future re-keying, not a silent extension.
  `academic_period_id` is
  required once a course is activated.
- Notifications are delivered in-app and by email (`channel`,
  `delivery_status`, `sent_at`). Whether a notification type is mandatory is
  university policy (`notification_policies`), not a flag on the user's own
  preference row; `notification_preferences` only records what the user chose
  for non-mandatory types. Preferences are per user for now; per-membership
  preferences are a possible refinement.
- Data import reports per-record failures in `import_errors`, not only a
  summary; `import_batches.uploaded_by` is the administrator's membership.
- Folders and materials are soft-deleted (`deleted_at`, `deleted_by`) so
  deletion/restoration is auditable (BRD 6.3, 6.13).
- `ai_usage_logs` records provider, model, tokens and estimated cost per
  feature and links to the generating tutor message or processing job. This
  is usage logging only: fair-use caps are not modelled yet and need a
  policy/limit table once OD-15 is decided, set from this logged evidence
  (OD-06, OD-14, OD-15).
- Analytics dashboards are derived from quiz, attendance and tutor data
  (including strong/weak topics via `question_topics`); no separate analytics
  tables are created until a measured performance need appears.

## Scope and future extension map

This ERD is adopted as the project's stable core design, not a version-one
throwaway. It covers the full BRD v1.2 initial release: every Must Have and
Should Have, for both services — the free Global AI Tutor and the subscription
University Platform — including identity/membership separation, materials and
RAG provenance, source-labelled tutoring, instructor-approved quizzes and
grading, attendance, timetable, analytics derivation, notifications, import,
audit, and AI usage logging. Two initial-release concerns are deliberately
not modelled yet and are deferred, not covered: fair-use caps on the free
Global Tutor (usage is logged; the policy/limit table waits for OD-15) and
configurable data retention/deletion (BRD 8.12, 6.4 C; deferred to OD-16).
Implementation order may phase delivery
(University slice first, Global Tutor as a thin layer), but the data model
already has a home for the whole initial release, so phasing needs no
redesign.

No design covers unknown future requirements forever, and this one does not
claim to. What it does claim is narrower and checkable: each future or
out-of-scope item named in the BRD, and each deferred modelling choice,
attaches to an existing extension point below by adding new tables or columns
only — with one acknowledged exception: course offerings keep the committed
copy-to-new-offering procedure, because the alternative (a catalogue-level
question bank) would re-key `questions`, `topics` and `materials`; that
re-keying remains possible in the future if offerings force it, and is not
claimed away here.

| Future / deferred item | Extension point in the current model | What gets added later |
|---|---|---|
| Coding assessment | `question_versions.question_type`, `attempt_answers`, `quiz_attempts` | New question type value plus code-submission/run-result tables keyed to attempt answers |
| Indoor wayfinding | `buildings`, `classrooms`, `lectures` | Floor/space graph and route tables referencing buildings/classrooms |
| Native mobile apps | `users`, `user_sessions`, `notifications` | Device/push-token table per user; no schema change to academic data |
| Advanced learner profiling / adaptive paths | `users`, `enrollments`, `attempt_answers`, `tutor_messages`, `topics` | Profile/knowledge-state and learning-path tables derived from existing attempt/topic data |
| Voice tutor | `tutor_conversations`, `tutor_messages`, `ai_usage_logs` | Audio artefact references on messages and new usage feature values |
| Payments / subscription billing | `universities.subscription_status`, `university_settings` | Plans, subscriptions, invoices and payment tables keyed to universities (OD-18) |
| Multi-university scale-out | `universities` tenant keys on every institutional table | No new core tables; tenancy mechanism (OD-11) and capacity work only |
| University-hosted deployment | Whole model (PostgreSQL/pgvector, tenant keys) | Deployment/packaging change; schema travels as-is |
| Smart scheduling / timetable optimisation | `lectures`, `classrooms`, `course_instructors`, `academic_periods` | Constraint/preference and solver-run tables feeding lecture creation |
| Faculties above departments | `departments`, `universities` | `faculties` table and a faculty key on departments |
| Course offerings / sections | `courses` (one row = one offering per period), `enrollments`, `lectures` | `course_offerings`/`sections` tables; bank/topics/materials copied per the committed copy-to-new-offering procedure (catalogue-level bank would re-key them — acknowledged possible future re-keying) |
| Recurring lecture series | `lectures` (individual occurrences) | Series/recurrence table generating lecture occurrences |
| Multi-answer MCQ | `attempt_answers.selected_option_id` (single path today) | Selection join table, only if the SRS enables it |
| Async report/export jobs | Derived analytics over quiz/attendance/tutor data | Export-job table keyed to the requesting membership |
| Attendance location evidence | `attendance_records.validation_source`, `lectures.validation_window_minutes` | Evidence fields/table once OD-01 to OD-05 feasibility is proven |
| Fair-use caps (Global Tutor) | `ai_usage_logs` (usage logged per user/feature) | Policy/limit table once OD-15 is decided; caps are not modelled today |
| Data retention / deletion policy | Soft-delete fields on folders/materials; `audit_logs` | Retention/deletion configuration and purge jobs once OD-16 is decided; not modelled today |

If a future requirement cannot attach through one of these points, that is a
signal to revisit the BRD and this design deliberately — not to bend the core
silently.

## Open decisions affecting this model

- **OD-09** — exact linking between Global and institutional accounts. The model supports one identity with many memberships; if separate accounts are chosen, only the membership link changes.
- **OD-06 / OD-07 / OD-08** — AI, research/search and video providers. Provider and model are recorded as data, not hard-coded.
- **OD-11** — multi-tenant implementation approach. The model carries tenant keys and same-university/same-course rules; composite FKs vs row-level security vs application filtering is a DDL-stage decision, with the isolation tests above as acceptance criteria.
- **OD-01 to OD-05** — attendance location feasibility (building, Wi-Fi/Bluetooth access, classroom-level accuracy, validation window). Attendance tables are designed, but the validation method is not promised until tested.
- **OD-14 / OD-15** — free Global Tutor operating costs and fair-use policy; usage is logged so limits can be set from evidence, but no cap/policy table exists until OD-15 lands.
- **OD-20** — final MVP boundaries. This model covers the initial release; implementation order still starts with the University Platform slice, with the Global Tutor as a thin layer.
- **OD-18 / OD-16** — commercial agreements and data retention. Only `universities.subscription_status` is modelled; pricing, payment plans and configurable retention/deletion (BRD 8.12, 6.4 C) are deliberately deferred until these decisions land.
- Deferred modelling choices for the SRS, not silently assumed here: a faculty level above departments (departments are flat in the pilot), `course_offerings`/sections (pilot rule: one course row per period), recurring lecture series (lectures are individual occurrences), asynchronous report/export jobs (exports are derived on demand), span-level source labels, per-membership notification preferences, and attendance location-evidence fields (pending the OD-01 to OD-05 feasibility test).

## Traceability

Each entity above cites the BRD v1.2 section it comes from. Business rules are
referenced as BR-01 to BR-22 and open decisions as OD-01 to OD-20, matching the
BRD numbering. The next stage is the logical model (full
columns, types, unique/check constraints and indexes), then PostgreSQL DDL with
pgvector for the backend team to turn into migrations.

