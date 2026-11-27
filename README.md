# EduPilot AI

An AI-powered university Learning Management System (LMS) that connects course management, lecture organization, AI-assisted learning, assessment and grading, student performance analytics and smart attendance.

> Graduation project, Computer Science and Information Technology, Helwan National University, 2026/2027.
> **Status: proposal and early setup. Features listed below are planned, not yet implemented.**

## Project Overview

EduPilot AI is a full LMS with AI built into its workflows, not just a chatbot. It manages the learning cycle: preparation, attendance, learning, assessment, grading, feedback, analysis and personalized improvement. Instructors approve published assessments and final grades.

## Users

- Student
- Instructor / Teaching Assistant
- Administrator

## Planned Features

| Level | Features |
|---|---|
| MVP | Authentication and three roles; courses and enrollment; lecture and material management; dashboards; AI Tutor with RAG and source citations; AI quiz generation with instructor approval; MCQ and written assessments; automated MCQ grading and AI-assisted written grading with review; student and instructor reports; NFC attendance prototype |
| V2 (if MVP is on time) | OCR pilot for scanned assignments; personalized recommendations; flashcards; early-support indicators; limited instructor AI assistant |
| V3 (future) | Mobile app; programming sandbox; study scheduling; voice tutor; gamification; adaptive learning paths |

## Initial Scope

The MVP targets one to two demo courses. Further courses can be added after the core workflow works.

## Technology Stack (candidates, confirmed by Week 4)

- Frontend: Next.js, TypeScript, Tailwind CSS
- Backend: Python, FastAPI, Pydantic, SQLAlchemy, Alembic
- Database: PostgreSQL with pgvector
- AI: hosted LLM API, embeddings, RAG (frameworks such as LangChain, LlamaIndex or LangGraph only if needed)
- OCR (evaluation): PaddleOCR, Google Cloud Vision, Mathpix
- Attendance prototype: ESP32 with PN532 NFC reader
- Infrastructure: Docker, GitHub Actions

## Project Status

| Area | Status |
|---|---|
| Requirements and scope | In progress |
| Database design | Planned |
| Backend | Planned |
| Frontend | Planned |
| AI tutor (RAG) | Planned |
| Assessment and grading | Planned |
| NFC attendance | Planned |
| Deployment | Planned |

## Repository Structure

- `backend/` FastAPI application
- `frontend/` Next.js application
- `ai/` evaluation scripts, prompts, notebooks
- `firmware/` NFC reader code
- `infra/` Docker and deployment files
- `docs/` requirements, architecture, ERD, test reports

## Getting Started

Setup instructions will be added when the development environment is ready (Week 4).

## Team Workflow

- Branches: `main` (stable), `develop` (integration), `feature/<role>-<name>`
- Commits: `feat:`, `fix:`, `docs:`, `test:`, `chore:`
- Every change goes through a pull request with at least one review
- Never commit secrets, `.env` files or course material files

## Team

| Role | Member |
|---|---|
| Project Manager / System Analyst | [Name] |
| Data and Database Engineer | [Name] |
| Backend Developer | [Name] |
| Frontend Developer | [Name] |
| AI / ML Engineer | [Name] |
| Integration, Testing and Deployment Engineer | [Name] |

Supervisor: [Name]

## Data and Privacy

No real student data is used. Course materials are used only with permission. Course files and API keys are not stored in this repository.
