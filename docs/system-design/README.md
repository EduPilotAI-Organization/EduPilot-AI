# System Architecture

`EduPilot_AI_Architecture.drawio` contains three pages: system context, containers and deployment. PNG exports (`architecture-1.png` to `architecture-3.png`) are rendered from the same source.

## Design

- **Next.js / TypeScript** web application; the browser communicates only with Next.js over HTTPS.
- **FastAPI modular monolith** reached by the Next.js server over an internal route; the API is not exposed to the browser.
- **PostgreSQL 16** with pgvector and full-text search for relational data, embeddings and hybrid retrieval.
- **Object storage** for uploaded course materials.
- **Background worker** processing ingestion, embedding and AI jobs from a PostgreSQL queue (`FOR UPDATE SKIP LOCKED`); no Redis in the MVP.
- **Replaceable AI provider** abstraction for inference and embeddings; embeddings are pinned to BGE-M3 (`BAAI/bge-m3`, 1024 dimensions, `vector(1024)`).
- Email, web research and video links are external integrations. Wi-Fi attendance validation is conditional on feasibility; instructor-manual attendance at the end of the lecture is the baseline, and NFC is disabled in the MVP.

## Connector conventions

Solid arrows show synchronous requests or direct data access. Dashed arrows show asynchronous jobs or external calls. Arrowheads point in the direction of the call or data flow, and labels name the protocol or payload where it matters.

## Physical decisions

UUID primary keys; tenant isolation by composite foreign keys including `university_id`, without row-level security in the MVP; audit events use `target_type` + `target_id`; bounded JSONB settings validated in the application layer.

## Context boundary

The context page shows users and external systems only; Course Tutor RAG and the Background Worker are internal containers. University Platform commercial arrangements are handled outside the system; there is no in-product billing or subscription management in the MVP.
