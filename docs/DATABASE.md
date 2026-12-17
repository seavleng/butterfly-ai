# Butterfly AI — Database Design

## 1. Overview

Butterfly AI uses PostgreSQL as its primary relational database and pgvector for vector storage and similarity search.

Authentication is handled by Supabase Auth. Uploaded files are stored in Supabase Storage.

The database is designed to support:
- Multi-user data isolation.
- Research projects and sessions.
- Document ingestion and processing.
- RAG retrieval and vector search.
- Evidence and claim traceability.
- AI agent workflows.
- Research reports and exports.

## 2. Database Technology

| Component | Technology | Responsibility |
|---|---|---|
| Primary Database | PostgreSQL | Structured application data |
| Vector Extension | pgvector | Embeddings and similarity search |
| Authentication | Supabase Auth | User identity and authentication |
| File Storage | Supabase Storage | Uploaded documents and exports |
| Database Migrations | Alembic | Version-controlled schema changes |
| ORM | SQLAlchemy | Database interaction |

## 3. Core Database Tables

### 3.1 User and Project Management

#### users
Stores application-level user profiles.

- id — UUID, primary key; references the Supabase Auth user ID.
- display_name — User's display name.
- avatar_url — Optional profile image.
- created_at — Account creation timestamp.
- updated_at — Last update timestamp.

#### projects
Stores research projects owned by users.

- id — UUID, primary key.
- user_id — UUID, references users.id.
- name — Project name.
- description — Project description.
- status — active or archived.
- created_at — Creation timestamp.
- updated_at — Last update timestamp.

Each project belongs to one user.

### 3.2 Research Sessions and Conversations

#### research_sessions
Represents an individual research activity inside a project.

- id — UUID, primary key.
- project_id — UUID, references projects.id.
- user_id — UUID, references users.id.
- title — Research session title.
- research_mode — quick or deep.
- source_mode — my_resources, specific_websites, search_internet, or all_sources.
- status — Research workflow status.
- created_at — Creation timestamp.
- updated_at — Last update timestamp.

#### messages
Stores user and AI conversation messages.

- id — UUID, primary key.
- session_id — UUID, references research_sessions.id.
- role — user, assistant, or system.
- content — Message text.
- created_at — Message timestamp.

### 3.3 Sources and Documents

#### sources
Stores the original sources used in research.

- id — UUID, primary key.
- project_id — UUID, references projects.id.
- user_id — UUID, references users.id.
- source_type — document, website, or web_search.
- title — Source title.
- source_uri — Original URL or source identifier.
- status — Processing or availability status.
- metadata — JSONB metadata.
- created_at — Creation timestamp.

#### documents
Stores uploaded document information.

- id — UUID, primary key.
- source_id — UUID, references sources.id.
- user_id — UUID, references users.id.
- original_filename — Original uploaded filename.
- file_type — File format.
- storage_path — Supabase Storage location.
- file_size — File size in bytes.
- processing_status — uploaded, processing, completed, or failed.
- created_at — Upload timestamp.

#### document_chunks
Stores smaller text sections extracted from documents.

- id — UUID, primary key.
- document_id — UUID, references documents.id.
- chunk_index — Position within the document.
- content — Extracted text.
- page_number — Optional page number.
- token_count — Approximate token count.
- metadata — JSONB metadata.
- created_at — Creation timestamp.

#### embeddings
Stores vector representations of document chunks.

- id — UUID, primary key.
- chunk_id — UUID, references document_chunks.id.
- embedding — pgvector vector.
- embedding_model — Embedding model name.
- model_version — Model version.
- created_at — Creation timestamp.

The vector dimension must match the selected embedding model. We will finalize it before implementing the database migration.

### 3.4 Evidence and Claims

#### evidence
Stores individual pieces of supporting information retrieved from sources.

- id — UUID, primary key.
- session_id — UUID, references research_sessions.id.
- source_id — UUID, references sources.id.
- chunk_id — Optional reference to document_chunks.id.
- evidence_text — Extracted supporting text.
- location_reference — Page, section, paragraph, or URL fragment.
- metadata — JSONB metadata.
- created_at — Creation timestamp.

#### claims
Stores statements or findings identified during research.

- id — UUID, primary key.
- session_id — UUID, references research_sessions.id.
- claim_text — Research claim.
- verification_status — unverified, supported, contradicted, or insufficient_evidence.
- created_at — Creation timestamp.

#### claim_evidence
Connects claims with their supporting or contradicting evidence.

- claim_id — UUID, references claims.id.
- evidence_id — UUID, references evidence.id.
- relationship — supports, contradicts, or contextualizes.

This many-to-many relationship allows one claim to have multiple evidence records and one evidence record to support multiple claims.

### 3.5 Reports and AI Workflows

#### reports
Stores generated research reports.

- id — UUID, primary key.
- session_id — UUID, references research_sessions.id.
- user_id — UUID, references users.id.
- title — Report title.
- content — Report content.
- version — Report version number.
- status — draft or finalized.
- created_at — Creation timestamp.
- updated_at — Last update timestamp.

#### agent_runs
Tracks AI agent execution.

- id — UUID, primary key.
- session_id — UUID, references research_sessions.id.
- agent_name — Agent role.
- status — pending, running, completed, or failed.
- input_data — JSONB input.
- output_data — JSONB output.
- error_message — Optional error information.
- started_at — Start timestamp.
- completed_at — Completion timestamp.

#### exports
Tracks exported research files.

- id — UUID, primary key.
- report_id — UUID, references reports.id.
- user_id — UUID, references users.id.
- file_format — PDF, DOCX, or another supported format.
- storage_path — Export file location.
- status — Export processing status.
- created_at — Creation timestamp.

#### audit_logs
Records important security-sensitive application activities.

- id — UUID, primary key.
- user_id — UUID, references users.id.
- action — Activity name.
- resource_type — Affected resource type.
- resource_id — Affected resource ID.
- metadata — JSONB details.
- created_at — Activity timestamp.

## 4. Entity Relationships

- One user can own many projects.
- One project can contain many research sessions.
- One research session can contain many messages.
- One project can contain many sources.
- One source can have an associated uploaded document.
- One document can contain many document chunks.
- One document chunk can have an embedding.
- One research session can contain many evidence records and claims.
- Claims and evidence have a many-to-many relationship through claim_evidence.
- One research session can produce multiple report versions.
- One research session can have multiple agent runs.
- One report can have multiple export records.

## 5. RAG Data Flow

1. User uploads a document.
2. The application stores the original file in Supabase Storage.
3. Document metadata is recorded in documents and sources.
4. The document parser extracts its text.
5. The text is divided into document_chunks.
6. The embedding model converts chunks into vectors.
7. Vectors are stored in embeddings.
8. Retrieval searches for semantically similar chunks.
9. Relevant results are converted into evidence records.
10. Claims are connected to their supporting or contradicting evidence.
11. The LLM generates a grounded research response.

## 6. Indexing and Performance

Recommended indexes:

- Primary keys on all tables.
- Foreign-key indexes on frequently queried relationships.
- Indexes on user_id, project_id, and session_id.
- Indexes on document processing status.
- Indexes on source type and creation timestamps.
- A pgvector index for embedding similarity search.

The vector index type and similarity metric will be selected based on the embedding model and expected data volume.

## 7. Security and Data Isolation

- Use Supabase Auth for authentication.
- Enable PostgreSQL Row Level Security (RLS) on user-owned data.
- Verify ownership through the authenticated user ID.
- Ensure access to a project also controls access to its related sessions, documents, evidence, and reports.
- Never trust user_id supplied by the frontend as proof of ownership.
- Keep service-role keys and other secrets on the backend only.
- Validate file ownership before reading, downloading, or processing files.
- Use private storage buckets for user documents and reports.
- Record important security-sensitive actions in audit_logs.

## 8. Data Integrity

- Use UUID primary keys.
- Use foreign keys to maintain relationships.
- Use NOT NULL constraints for required fields.
- Use unique constraints where duplicate records are not allowed.
- Use timestamps for creation and updates.
- Use transactions for operations that must succeed or fail together.
- Define appropriate deletion and retention policies before implementation.

## 9. Implementation Strategy

Database implementation will follow these stages:

1. Configure PostgreSQL and pgvector.
2. Connect the backend using SQLAlchemy.
3. Create database models.
4. Configure Alembic migrations.
5. Implement authentication and data isolation.
6. Implement project and research session tables.
7. Implement document, chunk, and embedding storage.
8. Implement evidence and claim relationships.
9. Implement reports, agent runs, and exports.
10. Test relationships, permissions, and data integrity.

## 10. Design Principles

- Preserve source provenance.
- Never generate fabricated citations.
- Keep user data isolated.
- Separate original documents from extracted chunks.
- Separate evidence from claims.
- Keep vector search data linked to its original source.
- Design for future scalability without unnecessary complexity.
