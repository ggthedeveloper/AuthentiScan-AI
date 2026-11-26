# AuthentiScan AI — Security, Privacy & Data Governance

## 1. Multi-Tenant Isolation Architecture

AuthentiScan AI provides enterprise-grade data isolation across institutions, departments, and individual researchers.

```mermaid
flowchart TD
    subgraph ClientReq["Incoming HTTPS Request"]
        JWT["Bearer JWT (org_id: A, user_id: X)"]
    end

    subgraph SecurityLayer["FastAPI Security Middleware"]
        Validator["JWT Signature & Expiry Verifier"]
        RLSInjector["Set Session RLS: app.current_org_id = 'A'"]
        TenantFilter["ChromaDB Tenant Scope Enforcer: org_A_*"]
    end

    subgraph DB["PostgreSQL 16 with RLS"]
        TenantA_Data["Org A Documents & Chunks (Accessible)"]
        TenantB_Data["Org B Documents & Chunks (BLOCKED by RLS)"]
    end

    subgraph Chroma["ChromaDB Isolated Stores"]
        CollectionA["Collection: org_A_documents"]
        CollectionB["Collection: org_B_documents"]
        CollectionGlobal["Collection: global_academic_corpus (Read-Only)"]
    end

    JWT --> Validator
    Validator --> RLSInjector
    Validator --> TenantFilter
    RLSInjector --> DB
    TenantFilter --> Chroma
```

### 1.1 PostgreSQL Row-Level Security (RLS)
Every database transaction executed on behalf of a tenant sets the session configuration:
```sql
SET LOCAL app.current_org_id = 'e4d2a1b0-9876-5432-10fe-dcba09876543';
```
PostgreSQL RLS policies strictly prevent cross-tenant data leakage at the database engine level:
```sql
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON documents
    FOR ALL
    USING (org_id = NULLIF(current_setting('app.current_org_id', true), '')::uuid);
```

### 1.2 ChromaDB Collection Namespacing
ChromaDB collections are physically separated by tenant prefix (`org_{org_id}_documents`). Vector similarity searches dispatched on behalf of Organization A are prevented from querying Organization B's collection, eliminating cross-tenant embedding data leakage.

---

## 2. Data Retention & Sovereignty Policies

Educational institutions and corporate R&D divisions frequently handle sensitive student records (protected under FERPA) and proprietary patents. AuthentiScan AI supports three retention tiers:

| Retention Tier | Storage Duration | Chunk Vectors Retained | Document Text Retained | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Ephemeral (Zero-Storage)** | 0 seconds (in-memory processing) | Deleted post-analysis | Deleted post-analysis | Confidential research, unpublished preprints, legal filings |
| **Standard (Term-Based)** | 90 days | Stored for 90 days | Stored for 90 days | University semester courses, student revision cycles |
| **Institutional Repository** | Indefinite (until org deletion) | Indexed in tenant collection | Encrypted at rest | Institutional anti-collusion and thesis repository |

### 2.1 Cryptographic Shredding
When a document or analysis job is deleted by a user or exceeds its retention TTL:
1. Associated PostgreSQL rows in `documents`, `document_chunks`, `plagiarism_matches`, and `ai_writing_analyses` are purged via `ON DELETE CASCADE`.
2. Corresponding vector IDs are removed from ChromaDB indices.
3. Raw file storage on disk is overwritten and unlinked.

---

## 3. Threat Modeling & Anti-Abuse Defenses

### 3.1 Detector Reverse-Engineering Attack
**Threat:** A student or adversarial actor repeatedly submits slightly modified text through the API to systematically map detection thresholds and engineer automated evasion tricks.
**Mitigation:**
- Strict token-bucket rate limiting (e.g., maximum 5 submissions per hour for standard student accounts).
- Subtle random dithering ($\pm 1.5\%$) on the displayed probabilistic AI score to prevent gradient-based threshold probing.
- Complete audit logging of repeated rapid submissions of nearly identical text.

### 3.2 Decompression & Memory Bombs
**Threat:** Malicious DOCX or PDF files crafted with nested ZIP structures (Zip Bomb) or infinite PDF stream loops to trigger CPU starvation and denial of service (DoS).
**Mitigation:**
- Maximum uncompressed file size cap (50MB).
- Maximum compression ratio threshold (refuses extraction if expanded file exceeds $100\times$ compressed size).
- PyMuPDF stream limits: aborts parsing if a PDF exceeds 250 pages or 100,000 text objects.

### 3.3 Homoglyph & Hidden Text Tampering
**Threat:** Replacing Latin characters with visually indistinguishable Cyrillic letters to evade keyword matchers, or injecting invisible white-on-white text to lower AI perplexity.
**Mitigation:**
- Unicode NFKC normalization and automated confusables mapping table.
- Visual anomaly detector flagging font sizes $< 1.0$pt and font color identical to page background.
- Generates an explicit **"Document Tampering Suspected"** alert banner on the report.

---

## 4. Copyright, Fair Use & Source Snippet Minimization

When comparing documents against an institutional repository or open-access papers, AuthentiScan AI strictly complies with fair use doctrine:
1. **No Public Reproduction:** AuthentiScan AI never makes the full text of indexed third-party copyrighted papers downloadable or viewable.
2. **Snippet Minimization:** In the side-by-side evidence view, the system displays only the minimum necessary contextual snippet surrounding the matched span (typically the matched sentence plus 50 characters of preceding and following context).
3. **Attribution Transparency:** Every snippet is accompanied by complete bibliographic metadata (author, title, year, DOI) linking to the original publisher or repository.
