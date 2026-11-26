# AuthentiScan AI — Security, Privacy & Data Governance (Phase 0.1 Corrected)

## 1. Multi-Tenant Isolation Architecture

AuthentiScan AI provides enterprise-grade data isolation across institutions, departments, and individual researchers through cryptographic credentials, transaction-scoped database boundaries, and explicit post-retrieval ownership validation.

```mermaid
flowchart TD
    subgraph ClientReq["Incoming Request"]
        JWT["Cryptographic JWT Bearer Token\n(claims: sub, org_id, role)"]
    end

    subgraph SecurityMiddleware["FastAPI Security & Context Layer"]
        Verifier["JWT Signature & Revocation Verifier"]
        ContextManager["Trusted Transaction Context Manager"]
    end

    subgraph RelationalDB["PostgreSQL 16 with RLS"]
        SetLocal["SET LOCAL app.current_org_id = :org_id;\n(Scoped strictly to single transaction)"]
        RLS_Policy["Row-Level Security Policies\n(FOR ALL USING org_id = current_setting(...))"]
        TenantData["Tenant-Isolated Relational Records"]
    end

    subgraph VectorDB["ChromaDB Vector Store"]
        QueryMetadata["Filtered Vector Query:\nwhere={'org_id': current_org_id}"]
        PostValidation["Post-Retrieval Ownership Validation\n(Join candidate IDs in PG with RLS)"]
    end

    JWT --> Verifier
    Verifier --> ContextManager
    ContextManager --> SetLocal
    SetLocal --> RLS_Policy
    RLS_Policy --> TenantData
    ContextManager --> QueryMetadata
    QueryMetadata --> PostValidation
    PostValidation --> TenantData
```

### 1.1 PostgreSQL Transaction-Scoped Row-Level Security (RLS)
To prevent connection-pool leakage across requests in asynchronous connection pools (e.g., SQLAlchemy with `asyncpg`), tenant identity is **strictly scoped to the active database transaction**:
```sql
-- Executed inside every managed transaction block
SET LOCAL app.current_org_id = 'e4d2a1b0-9876-5432-10fe-dcba09876543';
```
PostgreSQL RLS policies strictly enforce table-level isolation:
```sql
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_chunks ENABLE ROW LEVEL SECURITY;
ALTER TABLE plagiarism_matches ENABLE ROW LEVEL SECURITY;
ALTER TABLE analysis_jobs ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_documents ON documents
    FOR ALL
    USING (org_id = NULLIF(current_setting('app.current_org_id', true), '')::uuid);

CREATE POLICY tenant_isolation_chunks ON document_chunks
    FOR ALL
    USING (
        document_id IN (
            SELECT id FROM documents 
            WHERE org_id = NULLIF(current_setting('app.current_org_id', true), '')::uuid
        )
    );
```

### 1.2 ChromaDB Ownership Validation
ChromaDB does not natively enforce SQL-style Row-Level Security. To prevent vector similarity leakage across organizations:
1. Every vector query includes strict metadata filtering: `{"org_id": current_org_id}` or `{"is_public": true}`.
2. **Post-Retrieval Verification:** All candidate chunk IDs returned by ChromaDB are re-verified against PostgreSQL within the tenant's transaction-scoped context:
   ```sql
   SELECT id FROM reference_corpus_chunks 
   WHERE id = ANY(:candidate_ids) 
     AND (org_id = current_setting('app.current_org_id')::uuid OR is_public = true);
   ```
   Any candidate not belonging to the requesting organization or public corpus is immediately discarded.

### 1.3 Automated Cross-Tenant Isolation Test Suite
Phase 1 integration tests include explicit multi-tenant penetration tests:
- Attempting to query Organization B's documents while authenticated as Organization A (verifies SQL returns zero rows).
- Attempting direct primary-key lookups of Organization B chunks from Organization A (verifies `404 Not Found`).
- Triggering vector searches where Organization B has identical text to verify that ChromaDB results are filtered out prior to evidence generation.

---

## 2. Safe Ephemeral File Handling & Storage Lifecycle

1. **Restricted Scratch Directories:**
   - Uploaded files and intermediate extraction artifacts are placed in dedicated temporary directories created with `0700` POSIX permissions (accessible only by the backend application user).
2. **Guaranteed File Cleanup:**
   - Temporary file handles are managed using Python asynchronous context managers.
   - Upon job completion, job failure, or cooperative cancellation, scratch files are unlinked immediately.
3. **Cryptographic Shredding for Expired Documents:**
   - When a document retention TTL expires or a user triggers a document deletion, raw file blocks on disk are overwritten before unlinking.
   - Associated database records cascade via `ON DELETE CASCADE`, and vector embeddings are pruned from ChromaDB collections.

---

## 3. Upload Validation & Anti-Tamper Defenses

### 3.1 File Signature & Magic-Byte Inspection
AuthentiScan AI rejects blind trust of file extensions or client-sent `Content-Type` headers:
- PDF files must begin with the `%PDF` signature header.
- DOCX files must verify as valid ZIP archives containing the required `[Content_Types].xml` package part.
- Plain-text files are validated for valid UTF-8 encoding.

### 3.2 Decompression & Memory Bomb Mitigation
- **Zip Bomb Defense:** The DOCX parser inspects archive headers before decompression. If the uncompressed size exceeds 50MB or the expansion ratio exceeds $100:1$, extraction is aborted immediately.
- **PDF Recursion Limits:** PyMuPDF limits PDF object tree depth, maximum stream length, and page count ($\le 250$ pages) to prevent CPU starvation.

### 3.3 Protection of Internal Thresholds (No Score Dithering)
AuthentiScan AI strictly rejects artificial score modification or score dithering. All displayed similarity scores represent **actual mathematical measurements**.

System thresholds are protected exclusively through robust external security controls:
- **Token-Bucket Rate Limiting:** Enforces submission quotas per user and per IP address (e.g., maximum 5 scans per hour for student accounts).
- **Audit Logging:** Logs repeated submissions of near-identical text to identify automated threshold probing.
- **Strict Authentication & Scoped API Keys:** Every API invocation requires an authenticated, verifiable user identity.

---

## 4. Copyright, Fair Use & Source Snippet Minimization

When comparing submissions against reference repositories or open-access papers, AuthentiScan AI operates in strict compliance with fair use and copyright boundaries:
1. **No Public Reproduction:** AuthentiScan AI never makes the full text of indexed third-party copyrighted papers downloadable or viewable.
2. **Snippet Minimization:** In the side-by-side evidence view, the system displays only the minimum necessary contextual snippet surrounding the matched span (the matched sentence plus 50 characters of preceding/following context).
3. **Attribution Transparency:** Every snippet is accompanied by complete bibliographic metadata (author, title, year, DOI) linking to the original publisher or repository.
