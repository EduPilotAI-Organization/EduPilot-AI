# EduPilot AI

### AI-Powered University Learning Management & Academic Support Platform

EduPilot AI is an intelligent university platform designed to enhance the academic experience by bringing learning management, AI-powered academic assistance, assessment automation, and student services together in one integrated environment.

The platform empowers students to access personalized academic support, understand their course materials, evaluate their knowledge, and monitor their academic progress. At the same time, it provides instructors with intelligent tools to manage learning resources, create assessments, evaluate student performance, and gain meaningful insights into academic outcomes.

By combining modern web technologies with Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and intelligent data processing, EduPilot AI aims to create a more connected, efficient, and accessible university learning experience.

---

## Current Milestone: Requirements (24 December 2026)

The BRD (v1.5.3) and SRS (v0.3) are **drafts for supervisor review**, not approved. See the [requirements documents](docs/requirements/README.md) and the [market research status](docs/market-research/README.md).

**Problem and objectives.** University learning tools and academic support are fragmented. The BRD proposes an integrated platform with course-grounded AI tutoring, instructor-approved assessment, attendance and analytics, in Arabic and English, plus a separate Global AI Tutor. Its business goals are in BRD section 2.

**MVP status.** Scope is proposed for a graduation prototype of about three months. Effort has not been estimated, no pilot university is confirmed, and nothing has been implemented or deployed.

> **Unresolved scope conflict.** BRD v1.5.3 treats team formation, indoor navigation and programming assessments as **future** work. The [scope change record of 18 December 2026](docs/database/erd/SCOPE_CHANGE_RECORD.md), based on BRD v1.2, puts team formation, indoor navigation and coding assessment **in scope**, as do the feature list below and the system design. The project owner and supervisor need to decide which applies.

**Awaiting decision.** Whether the MVP fits the time and team, who approves the BRD and by what deadline, and the other items in the decision register.

**Research and testing limits.** Research files are still to be added. No product tests or feasibility studies have been run.

**ERD and database design** are a separate phase and not part of this milestone. The earlier files under `docs/database/` and `docs/system-design/` have not been reconciled with BRD v1.5.3.

**Next:** resolve the scope conflict, obtain supervisor review, add the research files, then reconcile the database design.

---

## Overview

EduPilot AI is built around three main objectives:

- **Enhance Student Learning:** Provide intelligent, course-grounded academic assistance and tools that help students understand learning materials and improve their performance.
- **Empower Instructors:** Simplify course management, assessment creation, grading workflows, and student performance analysis.
- **Improve Academic Services:** Integrate essential academic tools and services into a unified platform with an intuitive user experience.

The platform supports three primary user roles: Students, Instructors, and Administrators, each with dedicated capabilities and access permissions.

## Key Features

### 1. AI-Powered Academic Tutor

An intelligent academic assistant that helps students understand their courses and find answers based on approved university learning materials.

- Retrieval-Augmented Generation (RAG).
- Course-specific knowledge retrieval.
- Answers grounded in uploaded academic documents.
- Relevant source citations, including page references where available.
- Context-aware academic explanations.
- Reliable refusal when supporting information is unavailable.
- Assessment-aware access controls to preserve academic integrity.

### 2. Course and Learning Material Management

A centralized environment for organizing and managing academic resources.

- Course and subject organization.
- Instructor document uploads.
- PDF text extraction and document processing.
- OCR support for scanned documents.
- Document chunking, embedding, and indexing.
- Controlled access to learning resources.

### 3. AI-Assisted Assessment Generation

Intelligent tools that help instructors prepare academic assessments using course materials.

- Multiple-choice question generation.
- Written question generation.
- Programming question generation.
- Course-grounded question generation.
- Instructor review, editing, approval, and rejection workflows.
- Question bank management.

AI-generated questions remain drafts until reviewed and approved by instructors.

### 4. Assessment and Evaluation System

A comprehensive assessment environment supporting different question formats and evaluation workflows.

- Multiple-choice assessments.
- Written assessments.
- Coding assessments.
- Student submissions and assessment management.
- Automatic evaluation where appropriate.
- AI-assisted written-answer evaluation.
- Coding assessment evaluation.
- Feedback and explanations.
- Instructor review and modification of AI-assisted grades.
- Grading history and audit records.
- Controlled publication of assessment results.

The system keeps instructors in control of final academic grading decisions.

### 5. Academic Analytics and Dashboards

Data-driven dashboards that provide useful insights into academic performance and platform activity.

**Student Dashboard**
- Academic performance overview.
- Assessment results and progress.
- Strength and weakness analysis.
- Personalized improvement insights.

**Instructor Dashboard**
- Course performance statistics.
- Student progress monitoring.
- Assessment analytics.
- Grading and submission insights.

**Administrator Dashboard**
- Platform activity overview.
- User and academic statistics.
- Relevant operational insights.

Interactive charts and visual reports help users understand academic information more effectively.

### 6. Student Team Formation

A collaborative feature that helps students discover peers and organize academic teams.

- Student profiles with optional information sharing.
- Manual student search and discovery.
- Team creation and management.
- Support for teams of 2–6 members.

### 7. Indoor Campus Navigation

An indoor navigation service designed to help students and university visitors find locations within campus buildings.

- Indoor floor maps.
- Destination selection.
- Route calculation.
- Shortest-path navigation.
- Step-free route options.
- QR-based navigation starting points.

---

## User Roles

| Role | Main Capabilities |
|---|---|
| Student | Access learning materials, interact with the AI Tutor, complete assessments, track academic progress, and participate in team formation. |
| Instructor / TA | Manage courses and materials, create assessments, review AI-generated content, evaluate submissions, and monitor student performance. |
| Administrator | Manage platform users and oversee academic and operational activities. |

## Planned Technology Stack

The following technologies represent the current architectural direction. Optional and under-evaluation tools are identified separately.

| Layer | Technology |
|---|---|
| Frontend | Next.js, TypeScript |
| Backend | FastAPI, Python |
| Data Validation | Pydantic |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Database | PostgreSQL |
| Vector Database Extension | pgvector |
| AI Models | Hosted LLM API and embedding models |
| Containerization | Docker |
| CI/CD | GitHub Actions |

**Additional technologies under consideration:**
- LangChain for selected AI workflows, if needed.
- PaddleOCR for scanned-document processing.

## High-Level Architecture

The following diagram illustrates the intended interaction between the platform's main components.

```mermaid
flowchart TD
    U[Students, Instructors, Administrators]
    U --> FE[Next.js Frontend]
    FE --> API[FastAPI Backend]

    API --> AUTH[Authentication and Authorization]
    API --> DB[(PostgreSQL + pgvector)]

    API --> CM[Course Management]
    CM --> DP[Document Processing and OCR]
    DP --> DB

    API --> AI[AI Services]
    AI --> RAG[RAG Pipeline]
    RAG --> DB
    RAG --> LLM[Hosted LLM API]

    AI --> QG[Question Generation]
    AI --> GR[AI-Assisted Grading]

    API --> ASM[Assessment Management]
    ASM --> DB

    API --> AN[Academic Analytics]
    API --> TF[Team Formation]
    API --> NAV[Indoor Navigation]
```

*Note: This diagram represents the proposed architecture and does not imply that these components have already been implemented.*

## Data Privacy and Security

EduPilot AI is designed with academic data privacy, access control, and responsible AI usage as important considerations.

- Role-based access control.
- Protected academic resources and student information.
- Controlled access to course materials.
- Synthetic academic records for development, testing, and demonstrations when real data is unavailable or unauthorized.
- Use of university-provided data only when appropriate authorization is available.
- Human oversight of AI-assisted academic decisions.

## Project Status

EduPilot AI is currently in the requirements and system design stage. The platform's features and architecture are being defined before implementation.

| Component | Status |
|---|---|
| Requirements and System Design | In Progress |
| Frontend Application | Planned |
| Backend Services and APIs | Planned |
| Database and Data Management | Planned |
| Course Material Processing | Planned |
| AI Tutor and RAG Pipeline | Planned |
| AI Question Generation | Planned |
| Assessment Management | Planned |
| AI-Assisted Grading | Planned |
| Dashboards and Analytics | Planned |
| Student Team Formation | Planned |
| Indoor Campus Navigation | Planned |

## Academic Context

**Helwan National University**  
Computer Science and Information Technology  
Academic Year: 2026/2027

---

*EduPilot AI — Making university learning smarter, more connected, and more accessible.*
