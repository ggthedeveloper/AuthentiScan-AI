# AuthentiScan AI — Database Schema & Vector Store Strategy

## 1. Entity-Relationship Overview

The AuthentiScan AI persistence layer utilizes **PostgreSQL 16** for relational metadata, document chunk tracking, character offsets, analysis jobs, match ledgers, and audit logs, combined with **ChromaDB** for vector similarity search.

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ USERS : "has"
    ORGANIZATIONS ||--o{ REFERENCE_CORPUS_DOCUMENTS : "owns"
    USERS ||--o{ DOCUMENTS : "uploads"
    USERS ||--o{ HUMANWRITE_SESSIONS : "conducts"
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : "splits into"
    DOCUMENTS ||--o{ ANALYSIS_JOBS : "triggers"
    ANALYSIS_JOBS ||--o{ PLAGIARISM_MATCHES : "produces"
    ANALYSIS_JOBS ||--o{ AI_WRITING_ANALYSES : "records"
    AI_WRITING_ANALYSES ||--o{ AI_SENTENCE_SCORES : "details"
    ANALYSIS_JOBS ||--o{ CITATION_VERIFICATIONS : "validates"
    DOCUMENT_CHUNKS ||--o{ PLAGIARISM_MATCHES : "matched in"
    REFERENCE_CORPUS_DOCUMENTS ||--o{ REFERENCE_CORPUS_CHUNKS : "contains"
    REFERENCE_CORPUS_CHUNKS ||--o{ PLAGIARISM_MATCHES : "sources"
    USERS ||--o{ AUDIT_LOGS : "generates"
```

---

## 2. PostgreSQL DDL Specification

```sql
-- Enable necessary extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- 1. Organizations (Multi-Tenancy)
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(255) NOT NULL,
    slug VARCHAR(100) UNIQUE NOT NULL,
    plan_tier VARCHAR(50) DEFAULT 'academic_standard',
    settings JSONB DEFAULT '{}'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 2. Users Table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    org_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(255) NOT NULL,
    role VARCHAR(50) DEFAULT 'educator' CHECK (role IN ('admin', 'educator', 'researcher', 'student')),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_users_org ON users(org_id);

-- 3. Documents Table (Uploaded submissions)
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    org_id UUID NOT NULL REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(500) NOT NULL,
    original_filename VARCHAR(500) NOT NULL,
    file_format VARCHAR(20) NOT NULL CHECK (file_format IN ('pdf', 'docx', 'txt', 'md', 'csv')),
    file_size_bytes BIGINT NOT NULL,
    sha256_hash CHAR(64) NOT NULL,
    file_storage_path VARCHAR(1024) NOT NULL,
    page_count INT DEFAULT 1,
    word_count INT DEFAULT 0,
    character_count INT DEFAULT 0,
    retention_policy VARCHAR(50) DEFAULT 'standard' CHECK (retention_policy IN ('ephemeral', 'standard', 'indefinite')),
    is_archived BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_docs_org_user ON documents(org_id, user_id);
CREATE INDEX idx_docs_hash ON documents(sha256_hash);

-- 4. Document Chunks Table (Sentence-aware passages with exact offsets)
CREATE TABLE document_chunks (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    chunk_index INT NOT NULL,
    page_number INT DEFAULT 1,
    paragraph_index INT,
    char_start INT NOT NULL,
    char_end INT NOT NULL,
    token_count INT NOT NULL,
    text_content TEXT NOT NULL,
    clean_hash VARCHAR(64) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_doc_chunk_index UNIQUE (document_id, chunk_index)
);
CREATE INDEX idx_chunks_doc_id ON document_chunks(document_id);
CREATE INDEX idx_chunks_clean_hash ON document_chunks(clean_hash);

-- 5. Reference Corpus Documents (Indexed benchmark and comparison repository)
CREATE TABLE reference_corpus_documents (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    org_id UUID REFERENCES organizations(id) ON DELETE SET NULL, -- NULL = Global open repository
    title VARCHAR(500) NOT NULL,
    author_list VARCHAR(1000),
    publication_year INT,
    source_type VARCHAR(50) DEFAULT 'institutional' CHECK (source_type IN ('institutional', 'arxiv', 'pubmed', 'openalex', 'user_uploaded')),
    doi_or_url VARCHAR(500),
    sha256_hash CHAR(64) NOT NULL,
    is_public BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_corpus_source_type ON reference_corpus_documents(source_type);

-- 6. Reference Corpus Chunks
CREATE TABLE reference_corpus_chunks (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    corpus_document_id UUID NOT NULL REFERENCES reference_corpus_documents(id) ON DELETE CASCADE,
    chunk_index INT NOT NULL,
    text_content TEXT NOT NULL,
    token_count INT NOT NULL,
    clean_hash VARCHAR(64) NOT NULL,
    winnowing_fingerprints BIGINT[] DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_ref_chunks_doc ON reference_corpus_chunks(corpus_document_id);
CREATE INDEX idx_ref_chunks_hash ON reference_corpus_chunks(clean_hash);

-- 7. Analysis Jobs
CREATE TABLE analysis_jobs (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    document_id UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    status VARCHAR(50) DEFAULT 'queued' CHECK (status IN ('queued', 'parsing', 'indexing', 'analyzing', 'completed', 'failed', 'cancelled')),
    selected_engines JSONB NOT NULL DEFAULT '["exact", "lexical", "semantic", "paraphrase", "ai_patterns", "citations"]'::jsonb,
    progress_percentage INT DEFAULT 0,
    overall_plagiarism_score NUMERIC(5,2) DEFAULT 0.00,
    exact_match_score NUMERIC(5,2) DEFAULT 0.00,
    lexical_similarity_score NUMERIC(5,2) DEFAULT 0.00,
    semantic_similarity_score NUMERIC(5,2) DEFAULT 0.00,
    ai_generated_probability NUMERIC(5,2) DEFAULT 0.00,
    citation_health_score NUMERIC(5,2) DEFAULT 0.00,
    error_message TEXT,
    execution_time_ms INT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP WITH TIME ZONE
);
CREATE INDEX idx_jobs_doc_status ON analysis_jobs(document_id, status);

-- 8. Plagiarism Matches (Evidence Ledger)
CREATE TABLE plagiarism_matches (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    job_id UUID NOT NULL REFERENCES analysis_jobs(id) ON DELETE CASCADE,
    query_chunk_id UUID NOT NULL REFERENCES document_chunks(id) ON DELETE CASCADE,
    matched_corpus_chunk_id UUID REFERENCES reference_corpus_chunks(id) ON DELETE SET NULL,
    matched_document_chunk_id UUID REFERENCES document_chunks(id) ON DELETE SET NULL,
    match_type VARCHAR(50) NOT NULL CHECK (match_type IN ('exact', 'lexical', 'semantic', 'paraphrase')),
    similarity_score NUMERIC(5,4) NOT NULL, -- 0.0000 to 1.0000
    query_char_start INT NOT NULL,
    query_char_end INT NOT NULL,
    source_char_start INT,
    source_char_end INT,
    source_title VARCHAR(500) NOT NULL,
    source_identifier VARCHAR(500),
    matched_snippet TEXT NOT NULL,
    source_snippet TEXT NOT NULL,
    is_false_positive_flagged BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_matches_job ON plagiarism_matches(job_id);
CREATE INDEX idx_matches_query_chunk ON plagiarism_matches(query_chunk_id);

-- 9. AI Writing Analyses (Stylometric Document Level)
CREATE TABLE ai_writing_analyses (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    job_id UUID UNIQUE NOT NULL REFERENCES analysis_jobs(id) ON DELETE CASCADE,
    mean_perplexity NUMERIC(8,2) NOT NULL,
    median_perplexity NUMERIC(8,2) NOT NULL,
    perplexity_variance NUMERIC(10,2) NOT NULL,
    burstiness_score NUMERIC(6,4) NOT NULL,
    entropy_score NUMERIC(6,4) NOT NULL,
    gltr_top10_percentage NUMERIC(5,2) NOT NULL,
    gltr_top100_percentage NUMERIC(5,2) NOT NULL,
    gltr_top1000_percentage NUMERIC(5,2) NOT NULL,
    gltr_tail_percentage NUMERIC(5,2) NOT NULL,
    composite_ai_probability NUMERIC(5,2) NOT NULL,
    confidence_interval_low NUMERIC(5,2) NOT NULL,
    confidence_interval_high NUMERIC(5,2) NOT NULL,
    classification_label VARCHAR(50) NOT NULL CHECK (classification_label IN ('likely_human', 'mixed_or_uncertain', 'likely_ai_generated', 'insufficient_text')),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 10. AI Sentence Scores (Granular Sentence Map)
CREATE TABLE ai_sentence_scores (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    ai_analysis_id UUID NOT NULL REFERENCES ai_writing_analyses(id) ON DELETE CASCADE,
    sentence_index INT NOT NULL,
    char_start INT NOT NULL,
    char_end INT NOT NULL,
    sentence_text TEXT NOT NULL,
    perplexity NUMERIC(8,2) NOT NULL,
    burstiness_delta NUMERIC(8,2) NOT NULL,
    ai_probability NUMERIC(5,2) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_ai_sent_analysis ON ai_sentence_scores(ai_analysis_id);

-- 11. Citation Verifications
CREATE TABLE citation_verifications (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    job_id UUID NOT NULL REFERENCES analysis_jobs(id) ON DELETE CASCADE,
    in_text_marker VARCHAR(100) NOT NULL, -- e.g. "[1]" or "(Smith et al., 2021)"
    char_start INT NOT NULL,
    char_end INT NOT NULL,
    enclosing_sentence TEXT NOT NULL,
    matched_reference_raw TEXT,
    bib_title VARCHAR(500),
    bib_authors VARCHAR(500),
    bib_year INT,
    doi_or_url VARCHAR(500),
    status VARCHAR(50) NOT NULL CHECK (status IN ('verified', 'unmatched_in_bibliography', 'ghost_citation_suspected', 'external_unreachable', 'format_malformed')),
    evidence_notes TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_citations_job ON citation_verifications(job_id);

-- 12. HumanWrite Sessions (Clarity & Tone Enhancement)
CREATE TABLE humanwrite_sessions (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    original_text TEXT NOT NULL,
    revised_text TEXT,
    style_target VARCHAR(50) DEFAULT 'academic' CHECK (style_target IN ('academic', 'professional', 'conversational', 'concise')),
    flesch_kincaid_before NUMERIC(5,2),
    flesch_kincaid_after NUMERIC(5,2),
    preserved_entities JSONB DEFAULT '[]'::jsonb, -- citations, equations, technical terms
    transformation_diffs JSONB DEFAULT '[]'::jsonb,
    is_exported BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- 13. Audit Logs (Security & Compliance)
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    org_id UUID REFERENCES organizations(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE SET NULL,
    action VARCHAR(100) NOT NULL,
    resource_type VARCHAR(50) NOT NULL,
    resource_id UUID,
    ip_address VARCHAR(45),
    user_agent TEXT,
    metadata JSONB DEFAULT '{}'::jsonb,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_audit_org_action ON audit_logs(org_id, action);
```

---

## 3. ChromaDB Vector Store Strategy

### 3.1 Collection Partitioning
To guarantee strict tenant boundary separation and optimize query speeds, ChromaDB collections are partitioned as follows:

1. **Tenant Institutional Collections:**
   - Collection Name: `org_{org_id}_documents`
   - Scope: Internal student submissions, faculty theses, and institutional research papers uploaded by organization members.
   - Access Control: Only users authenticated with the corresponding `org_id` can query or write to this collection.
2. **Global Open-Access Academic Corpus:**
   - Collection Name: `global_academic_corpus`
   - Scope: Open-access preprints (arXiv), PubMed Central open papers, and public domain academic resources.
   - Access Control: Read-only query capability available to all authorized organizations.
3. **Session / Single-Submission Temporary Store:**
   - Ephemeral collections for cross-comparing batch uploads within a single seminar or grading assignment.

### 3.2 Vector Specification & Metadata Schema
- **Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2`
- **Vector Dimension:** 384 dimensions (FP32 or INT8 quantized).
- **Distance Metric:** `cosine` (Normalized Inner Product).
- **Index Type:** HNSW (Hierarchical Navigable Small World) with `M=16`, `efConstruction=200`, `efSearch=50`.

```json
{
  "id": "ref_chunk_a7b8c9d0-1234-5678-9abc-def012345678",
  "embedding": [0.0215, -0.0431, 0.0812, "... 384 dimensions ..."],
  "metadata": {
    "org_id": "e4d2a1b0-9876-5432-10fe-dcba09876543",
    "document_id": "f5e4d3c2-1111-2222-3333-444455556666",
    "chunk_id": "a7b8c9d0-1234-5678-9abc-def012345678",
    "chunk_index": 14,
    "page_number": 3,
    "char_start": 3410,
    "char_end": 4520,
    "document_title": "Attention Is All You Need",
    "authors": "Vaswani et al.",
    "publication_year": 2017,
    "source_type": "arxiv",
    "clean_hash": "d41d8cd98f00b204e9800998ecf8427e"
  },
  "document": "The dominant sequence transduction models are based on complex recurrent or convolutional neural networks..."
}
```
