# EduPilot AI

EduPilot AI is a learning platform combining a free Global AI Tutor for learners aged 16+ with a university platform for course materials, retrieval-augmented tutoring with page citations, instructor-approved quizzes, AI-assisted grading with instructor review, gradebook, timetable, attendance and notifications.

The university offering is a commercial arrangement with the institution, handled outside the product. There is no billing, payment or subscription management in the MVP, and students and instructors never pay inside the product.

## Architecture

```mermaid
flowchart LR
  Browser -->|HTTPS| Next[Next.js web application]
  Next -->|internal API| API[FastAPI modular monolith]
  API --> DB[(PostgreSQL + pgvector)]
  API --> Store[Object storage]
  API --> AI[Replaceable AI provider]
  Worker[Background worker] --> DB
  Worker --> Store
  Worker --> AI
```

The browser communicates only with Next.js. The Next.js server calls FastAPI over an internal route; FastAPI is not exposed directly to the browser. Background jobs run through a PostgreSQL queue.

## Scope

MVP scope is governed by BRD v1.9 and SRS v0.7 in `docs/requirements/`. Coding assessment, team formation and indoor navigation are future additions outside the MVP; the design does not preclude adding them later.

## Documentation

- Requirements: `docs/requirements/`
- System architecture: `docs/system-design/`
- Database design: `docs/database/erd/`
- Use case diagrams: `docs/design/use-case/`
- Activity diagrams: `docs/design/activity/`
