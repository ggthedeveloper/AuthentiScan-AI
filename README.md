# AuthentiScan AI

> **Professional Full-Stack Academic Integrity & Document Verification Platform**

AuthentiScan AI is an open-architecture, evidence-based academic integrity and document verification system. Combining exact matching, lexical analysis, RAG-based dense semantic retrieval, NLI paraphrase detection, probabilistic AI stylometry, and citation verification, AuthentiScan AI replaces opaque "percentage black boxes" with transparent, verifiable evidence ledgers.

---

## Current Status: Phase 0 Completed (Planning & Architecture)

AuthentiScan AI is currently in **Phase 0: Planning & Architecture**. In accordance with engineering guidelines, no application implementation code or heavy dependencies have been installed yet.

### Phase 0 Documentation Suite

Complete, exhaustive architectural specifications have been prepared and are available in the [`docs/`](./docs) directory:

1. [**`PROJECT_OVERVIEW.md`**](./docs/PROJECT_OVERVIEW.md) — System vision, multi-engine verification paradigm, core principles, persona analysis, scope boundaries, and legal disclaimers.
2. [**`SYSTEM_ARCHITECTURE.md`**](./docs/SYSTEM_ARCHITECTURE.md) — High-level topological design, component breakdown, end-to-end data sequence diagrams, and Apple Silicon M2 (8GB RAM) resource allocation strategy.
3. [**`DATABASE_SCHEMA.md`**](./docs/DATABASE_SCHEMA.md) — PostgreSQL 16 relational DDL specifications (13 tables, RLS policies, indexes) and ChromaDB collection partitioning strategies.
4. [**`RAG_PIPELINE.md`**](./docs/RAG_PIPELINE.md) — Ingestion pipeline, defensive sanitization (Unicode NFKC, homoglyph mapping, zero-width stripping), sentence-aware chunking with character offsets, hybrid BM25 + dense retrieval, and cross-encoder reranking.
5. [**`DETECTION_ENGINES.md`**](./docs/DETECTION_ENGINES.md) — Mathematical and algorithmic formulations for all 6 detection engines (Winnowing, BM25/Jaccard, Semantic RAG, DeBERTa NLI Paraphrase, AI Stylometry Perplexity/Burstiness/GLTR, and Citation Graph Validation).
6. [**`API_SPECIFICATION.md`**](./docs/API_SPECIFICATION.md) — Complete RESTful and Server-Sent Events (SSE) API specification with request/response schemas and real-time streaming protocols.
7. [**`EVALUATION_PLAN.md`**](./docs/EVALUATION_PLAN.md) — Evaluation datasets (PAN, MRPC, PAWS, TuringBench, TOEFL11, PubMed Central), metrics (Plagdet, ECE, Brier score, non-native FPR cap), and adversarial test suites.
8. [**`SECURITY_AND_PRIVACY.md`**](./docs/SECURITY_AND_PRIVACY.md) — Multi-tenant isolation (RLS), retention policies (ephemeral, 90-day, indefinite), threat modeling (reverse engineering, decompression bombs), and fair-use snippet minimization.
9. [**`DEVELOPMENT_ROADMAP.md`**](./docs/DEVELOPMENT_ROADMAP.md) — Phased milestone plan (Phases 0 through 7), MVP scope vs post-MVP enhancements, and risk mitigation matrix.
10. [**`HUMANWRITE_MODULE.md`**](./docs/HUMANWRITE_MODULE.md) — Dedicated specification for the ethical writing enhancement studio, style personas, deterministic entity locking (citations, formulas), Myers visual diffs, and mandatory disclosure tags.

---

## Planned Technology Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS, Recharts, Lucide Icons, Dual-Pane Visual Diff Viewer.
- **Backend:** Python 3.13, FastAPI (Async ASGI), Pydantic v2, SQLAlchemy 2.0.
- **Data Persistence:** PostgreSQL 16 (Relational Metadata & RLS), ChromaDB (Dense Vector Store).
- **AI & NLP:**
  - Dense Embeddings: `sentence-transformers/all-MiniLM-L6-v2` (384-dim, ~80MB RAM)
  - Cross-Encoder Reranker: `cross-encoder/ms-marco-MiniLM-L-6-v2` (~80MB RAM)
  - Paraphrase & NLI: `cross-encoder/nli-deberta-v3-small`
  - AI Stylometry: `distilgpt2` (~300MB RAM) for token log-probability perplexity & burstiness variance
  - Lexical Search: BM25 Okapi & Winnowing Fingerprinting ($k=25, w=15$)
- **Document Processing:** PyMuPDF (`fitz`), `python-docx`, Python CSV/plain-text normalizers.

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
│   │   └── workers/              # Asynchronous Job Execution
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
