# AuthentiScan-AI

> **Professional Full-Stack Academic Integrity & Document Verification Platform**

AuthentiScan AI is an open-architecture, evidence-based academic integrity and document verification system. Combining exact matching, lexical analysis, RAG-based dense semantic retrieval, calibrated multi-signal paraphrase detection, experimental AI stylometry, and citation verification, AuthentiScan AI replaces opaque "percentage black boxes" with transparent, auditable evidence ledgers.

---

## Current Status: Phase 0.1 Completed (Architecture Review Corrections Applied)

AuthentiScan AI has successfully completed **Phase 0.1: Architecture Review Corrections**. In strict accordance with engineering guidelines, no application implementation code or heavy dependencies have been installed yet.

### Phase 0.1 Corrected Documentation Suite

Complete, exhaustive architectural specifications have been updated and are available in the [`docs/`](./docs) directory:

1. [**`PROJECT_OVERVIEW.md`**](./docs/PROJECT_OVERVIEW.md) — System vision, multi-engine verification paradigm, core principles, persona analysis, scope boundaries, and legal disclaimers.
2. [**`SYSTEM_ARCHITECTURE.md`**](./docs/SYSTEM_ARCHITECTURE.md) — High-level topological design, component breakdown, durable background job state machine, dual-representation pipeline, and Apple Silicon M2 (8GB RAM) sequential memory-management strategy.
3. [**`DATABASE_SCHEMA.md`**](./docs/DATABASE_SCHEMA.md) — PostgreSQL 16 relational DDL specifications (13 tables, transaction-scoped RLS policies, indexes) and ChromaDB collection partitioning strategies.
4. [**`RAG_PIPELINE.md`**](./docs/RAG_PIPELINE.md) — Dual-representation ingestion pipeline (`OffsetMapper` raw-to-normalized tracking), suspicious character & homoglyph inspection, sentence-aware chunking with raw/norm offsets, hybrid BM25 + dense retrieval, ChromaDB post-retrieval ownership validation, and academic corpus licensing boundaries.
5. [**`DETECTION_ENGINES.md`**](./docs/DETECTION_ENGINES.md) — Mathematical and algorithmic formulations for all 6 detection engines:
   - Winnowing exact matching with **Original Text Verification** (collision handling)
   - BM25 and token Jaccard lexical similarity
   - Semantic retrieval (RAG) with ownership validation
   - Combined paraphrase detection (dense vector + lexical overlap window + calibrated bidirectional NLI on MRPC/PAWS)
   - **Experimental AI stylometry** (perplexity, burstiness, GLTR distribution, non-native writer false-positive analysis; no reliable authorship or ungrounded target accuracy claims)
   - Citation graph validation (in-text to bibliography linking, ghost citation detection)
   - **Zero score dithering**: all reported metrics reflect actual measurements.
6. [**`API_SPECIFICATION.md`**](./docs/API_SPECIFICATION.md) — Complete RESTful and Server-Sent Events (SSE) API specification with request/response schemas and real-time streaming protocols.
7. [**`EVALUATION_PLAN.md`**](./docs/EVALUATION_PLAN.md) — Ground-truth benchmark corpora (PAN, MRPC, PAWS, TuringBench, MGTBench, TOEFL11, PubMed Central), official PAN Plagdet metrics, calibration error formulas, and adversarial edge-case test matrix without unverified performance claims.
8. [**`SECURITY_AND_PRIVACY.md`**](./docs/SECURITY_AND_PRIVACY.md) — Transaction-scoped PostgreSQL Row-Level Security (`SET LOCAL`), ChromaDB post-retrieval ownership validation, automated cross-tenant penetration test suite, safe ephemeral file handling (`0700` scratch dirs, auto-unlinking, cryptographic shredding), MIME magic-byte verification, and zip bomb decompression ratio guards.
9. [**`DEVELOPMENT_ROADMAP.md`**](./docs/DEVELOPMENT_ROADMAP.md) — Phased milestone plan (Phases 0 through 7), MVP scope vs post-MVP enhancements, risk mitigation matrix, and hardware resource budgeting for Apple Silicon M2.
10. [**`HUMANWRITE_MODULE.md`**](./docs/HUMANWRITE_MODULE.md) — Dedicated specification for the ethical writing enhancement studio, style personas, deterministic entity locking (citations, formulas), Myers visual diffs, and mandatory disclosure tags.

---

## Planned Technology Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Recharts, Lucide Icons, Dual-Pane Visual Diff Viewer.
- **Backend:** Python 3.13, FastAPI (Async ASGI), Pydantic v2, SQLAlchemy 2.0.
- **Data Persistence:** PostgreSQL 16 (Relational Metadata & Transaction-Scoped RLS), ChromaDB (Dense Vector Store).
- **AI & NLP:**
  - Dense Embeddings: `sentence-transformers/all-MiniLM-L6-v2` (384-dim, ~80MB RAM)
  - Cross-Encoder Reranker: `cross-encoder/ms-marco-MiniLM-L-6-v2` (~80MB RAM)
  - Paraphrase & NLI: `cross-encoder/nli-deberta-v3-small` (evaluated bidirectionally and calibrated on MRPC/PAWS)
  - Experimental AI Stylometry: `distilgpt2` (~300MB RAM) for token log-probability perplexity & burstiness variance
  - Lexical Search: BM25 Okapi & Winnowing Fingerprinting ($k=25, w=15$) with Original Text Verification
- **Document Processing:** PyMuPDF (`fitz`), `python-docx`, Python CSV/plain-text extractors.
- **Hardware Profile:** Optimized for Apple Silicon M2 MacBook Air (8GB unified memory) via lazy loading, sequential model execution, small batch sizes, and CPU/MPS fallback.

---

## Directory Layout (Planned)

```text
authentiscan-ai/
├── README.md
├── docs/                         # Phase 0 Architecture & Specifications
│   ├── PROJECT_OVERVIEW.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── DATABASE_SCHEMA.md
│   ├── RAG_PIPELINE.md
│   ├── DETECTION_ENGINES.md
│   ├── API_SPECIFICATION.md
│   ├── EVALUATION_PLAN.md
│   ├── SECURITY_AND_PRIVACY.md
│   ├── DEVELOPMENT_ROADMAP.md
│   └── HUMANWRITE_MODULE.md
├── backend/                      # Backend Service (FastAPI) [Phase 1+]
│   ├── app/
│   │   ├── api/                  # REST & SSE Endpoints
│   │   ├── core/                 # Config, Security & Logging
│   │   ├── db/                   # SQLAlchemy Models & Sessions
│   │   ├── engines/              # The 6 Detection Engines + HumanWrite
│   │   ├── parsers/              # PyMuPDF, python-docx, Sanitizers, Chunker
│   │   ├── schemas/              # Pydantic v2 Schemas
│   │   └── workers/              # Durable Asynchronous Job Execution
│   ├── tests/
│   ├── requirements.txt
│   └── main.py
└── frontend/                     # Frontend Application (React 19 + Vite) [Phase 6]
    ├── src/
    │   ├── components/           # UI Components (Diff Viewer, Charts, Highlighting)
    │   ├── pages/                # Upload, Dashboard, Report, HumanWrite, Corpus
    │   ├── services/             # API & SSE Clients
    │   └── types/                # TypeScript Interfaces
    ├── package.json
    └── vite.config.ts
```
