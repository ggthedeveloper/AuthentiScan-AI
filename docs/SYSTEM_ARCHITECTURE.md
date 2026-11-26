# AuthentiScan AI — System Architecture

## 1. High-Level Architectural Topology

AuthentiScan AI is structured as a decoupled, multi-tier asynchronous architecture designed for high throughput, strict tenant isolation, and resource-efficient local or enterprise deployment.

```mermaid
flowchart TD
    subgraph ClientLayer["Frontend Client Layer (React 19 + TypeScript + Tailwind + Recharts)"]
        UI_Upload["Document Upload & Ingestion UI"]
        UI_Report["Interactive Report & Evidence Ledger"]
        UI_Viewer["Dual-Pane Split Diff Viewer"]
        UI_HW["HumanWrite Clarity Studio"]
        UI_Corpus["Repository & Corpus Manager"]
    end

    subgraph APILayer["FastAPI Gateway & Security Layer"]
        AuthMiddleware["JWT Auth & RLS Context"]
        RateLimiter["Rate Limiting & Token Bucket"]
        InputSanitizer["Decompression Bomb & MIME Guard"]
        Router["FastAPI REST & SSE Router"]
        JobOrchestrator["Analysis Job Orchestrator"]
    end

    subgraph IngestionPipeline["Document Processing & Normalization"]
        ParserPDF["PyMuPDF (fitz) Two-Column Extractor"]
        ParserDOCX["python-docx AST Extractor"]
        Sanitizer["Unicode NFKC & Zero-Width Sanitizer"]
        Chunker["Sentence-Aware Sliding Window Chunker"]
        CitationExtractor["Citation & Reference AST Extractor"]
    end

    subgraph DetectionEngines["Multi-Engine Analysis Core"]
        direction TB
        E1["1. Exact Match Engine\n(Winnowing & Rabin-Karp)"]
        E2["2. Lexical Engine\n(BM25 + Token N-Grams)"]
        E3["3. Semantic RAG Engine\n(all-MiniLM-L6-v2 + ChromaDB)"]
        E4["4. Paraphrase & NLI Engine\n(DeBERTa-v3 / MiniLM Cross-Encoder)"]
        E5["5. AI-Writing Stylometry Engine\n(Perplexity, Burstiness, GLTR Ranks)"]
        E6["6. Citation Verification Engine\n(Bibliography & Passage Cross-Check)"]
        E7["7. HumanWrite Module\n(Clarity, Grammar, Entity-Preserving Style)"]
    end

    subgraph DataStorage["Data & State Persistence"]
        PG[("PostgreSQL 16\n(Relational Metadata, Offsets,\nEvidence Ledger, Auth, Jobs)")]
        Chroma[("ChromaDB Vector Store\n(384-dim HNSW, Tenant Collections)")]
        BM25_Index[("In-Memory / Disk BM25\nInverted Index")]
        FSCache[("Local Disk Artifact Storage\n(Raw PDFs, DOCX, Rendered Spans)")]
    end

    ClientLayer <-->|HTTPS REST & SSE Events| APILayer
    APILayer --> IngestionPipeline
    IngestionPipeline --> Chunker
    Chunker --> DetectionEngines
    JobOrchestrator --> DetectionEngines
    DetectionEngines <--> DataStorage
```

---

## 2. Core Architectural Components

### 2.1 Frontend Client (Presentation Layer)
- **Framework:** React (v19) with TypeScript and Vite.
- **Styling & UI Kit:** Tailwind CSS with custom academic-neutral design tokens (clean slate, dark/light mode support, high-contrast accessible highlighting).
- **Visualization:** Recharts for AI stylometric distribution curves (perplexity histograms, burstiness plots, GLTR rank bar charts) and citation network graphs.
- **Document Viewing:** Dual-pane visual diff viewer with character-exact synchronized scrolling, interactive match highlights, and clickable source reference overlays.

### 2.2 API Gateway & Security Layer
- **Framework:** FastAPI (Python 3.13 / ASGI).
- **Execution Model:** Asynchronous non-blocking endpoints for I/O bound requests (file uploads, status polling, report retrieval) coupled with a decoupled thread/process pool for CPU-bound NLP processing.
- **Real-Time Streaming:** Server-Sent Events (SSE) `/api/v1/analysis/{job_id}/stream` providing live progress across all 6 engines (`parsing` -> `fingerprinting` -> `vector_search` -> `cross_encoding` -> `ai_stylometry` -> `citation_audit` -> `completed`).
- **Security Middlewares:**
  - Token-bucket rate limiting per IP and API key.
  - Decompression bomb detection (limiting uncompressed ZIP/DOCX ratios to 100:1 and PDF object recursion depth).
  - Multi-tenant context injector (extracts `org_id` and `user_id` from cryptographic JWT claims and applies PostgreSQL Row-Level Security).

### 2.3 Document Ingestion & Normalization Subsystem
- **PDF Extraction:** PyMuPDF (`fitz`) handles multi-column academic layouts, extracting reading-order text streams, bounding boxes for text spans, font sizes (to identify headings vs body), and embedded images.
- **DOCX Extraction:** `python-docx` parses document structure, tables, footnotes, and paragraph styles.
- **Defensive Sanitization:**
  - Strips zero-width spaces (`\u200B`), soft hyphens (`\u00AD`), and zero-width joiners used in anti-detection adversarial tricks.
  - Applies Unicode NFKC normalization to resolve Cyrillic/Greek homoglyphs (e.g., Cyrillic 'а' replacing Latin 'a').
  - Detects hidden text (font color matching background or font size $\le 0.5$pt).
- **Sentence-Aware Chunker:** Splits text into contiguous passages (150–250 words, 30–50 token overlap) while preserving sentence boundaries and recording absolute character start/end offsets relative to the original document.

### 2.4 Multi-Engine Analysis Core
Each engine operates as a stateless analyzer adhering to a unified interface:
```python
class BaseDetectionEngine(ABC):
    @abstractmethod
    async def analyze(
        self, document: ParsedDocument, context: AnalysisContext
    ) -> EngineResult:
        pass
```
Engines execute in orchestrated stages:
1. **Stage 1 (Exact & Lexical Filter):** Winnowing fingerprinting matches known hashes in $O(1)$ time; BM25 queries indexed collections for lexical candidates.
2. **Stage 2 (Dense Retrieval & Paraphrase Candidate Selection):** Sentence-Transformers embed query chunks; ChromaDB retrieves top-k semantic candidates.
3. **Stage 3 (Deep Verification):** Cross-encoder reranks semantic pairs; NLI model evaluates directional entailment for paraphrasing; AI-writing stylometry computes token perplexity and burstiness.
4. **Stage 4 (Citation Audit & Aggregation):** Citation extractor matches in-text markers to bibliography and verifies referenced text; the Aggregator constructs the unified Evidence Ledger.

### 2.5 Data & Persistence Layer
- **PostgreSQL 16:** Stores relational entities: organizations, users, document metadata, chunk text with character offsets, match records, citation graphs, and complete audit logs.
- **ChromaDB:** Stores dense vector embeddings of indexed documents with HNSW indexing, partitioned strictly by tenant collections or filtered metadata tags (`org_id`, `corpus_id`).
- **BM25 Inverted Index:** Persisted lightweight inverted index (SQLite or serialized BM25 Okapi structures) for high-speed lexical search.

---

## 3. End-to-End Analysis Sequence

```mermaid
sequenceDiagram
    autonumber
    actor User as User / Faculty
    participant UI as Frontend App
    participant API as FastAPI Gateway
    participant Pipe as Ingestion Pipeline
    participant Orch as Job Orchestrator
    participant Eng as Detection Engines
    participant DB as PostgreSQL & ChromaDB

    User->>UI: Uploads paper (PDF/DOCX) + Selects Engines
    UI->>API: POST /api/v1/analysis/submit (Multipart File + Config)
    API->>DB: Create Document & AnalysisJob (status: QUEUED)
    API-->>UI: Return job_id + 202 Accepted
    UI->>API: Connect SSE /api/v1/analysis/{job_id}/stream

    API->>Pipe: Dispatch document to Parser & Sanitizer
    Pipe->>Pipe: Extract text, normalize NFKC, build chunks & offsets
    Pipe->>DB: Store DocumentChunks with character spans
    API->>UI: SSE Event: status=PARSED, progress=20%

    API->>Orch: Start Analysis Workflow(job_id)
    
    par Exact & Lexical Matching
        Orch->>Eng: Winnowing Hash Lookup + BM25 Query
        Eng->>DB: Match against indexed fingerprints & corpus
    and Dense Semantic Retrieval
        Orch->>Eng: Generate Embeddings (all-MiniLM-L6-v2)
        Eng->>DB: ChromaDB Query (top_k=25 per chunk)
    end
    API->>UI: SSE Event: status=CANDIDATES_FOUND, progress=50%

    Orch->>Eng: Cross-Encoder Rerank & NLI Paraphrase Verification
    Orch->>Eng: AI-Writing Stylometry (Perplexity & Burstiness)
    Orch->>Eng: Citation Graph Verification
    API->>UI: SSE Event: status=ANALYZING_PATTERNS, progress=80%

    Eng->>Orch: Return Engine Results
    Orch->>Orch: Aggregate Evidence Ledger & Compute Indices
    Orch->>DB: Persist Matches, AI Scores, Citation Validations
    Orch->>DB: Update AnalysisJob (status: COMPLETED)
    API->>UI: SSE Event: status=COMPLETED, progress=100%

    UI->>API: GET /api/v1/analysis/{job_id}/report
    API->>DB: Fetch Aggregated Report with Span Offsets
    API-->>UI: Return Comprehensive Evidence-Based Report JSON
    UI->>User: Render Interactive Visual Diff & Analysis Dashboard
```

---

## 4. Hardware Optimization for Apple Silicon M2 (8GB RAM)

Deploying machine learning models locally on an 8GB Apple M2 system requires strict memory budgeting:

```
+-------------------------------------------------------------------------+
|                  8GB Unified Memory Allocation Budget                   |
+-------------------------------------------------------------------------+
| macOS System & GPU Display Buffer:                           ~2.5 GB   |
| FastAPI Backend, Python Runtime, ChromaDB, PostgreSQL:       ~1.2 GB   |
| Frontend Dev Server (Node/Vite) & Browser Tab:               ~1.0 GB   |
| ML Models & Embedding Cache (Active Working Set):            ~2.0 GB   |
| Free Memory Headroom (Buffer against Swap):                  ~1.3 GB   |
+-------------------------------------------------------------------------+
```

### 4.1 Memory Optimization Strategies
1. **Lightweight Embedding Models:**
   - Standard: `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions, ~80MB RAM footprint).
   - Speed: Sub-millisecond inference on Apple Silicon using PyTorch MPS (Metal Performance Shaders) or optimized CPU INT8 ONNX runtime.
2. **Compact Cross-Encoder Reranker:**
   - Standard: `cross-encoder/ms-marco-MiniLM-L-6-v2` (~80MB RAM).
   - Strategy: Evaluates only top-25 candidate pairs per chunk retrieved by hybrid BM25 + vector search, preventing memory spikes.
3. **Quantized / Efficient AI Stylometry Model:**
   - Use `distilgpt2` (~300MB RAM) or quantized `gpt2-small` for token probability and perplexity calculations.
   - Batch evaluation with a maximum sequence length of 512 tokens to constrain memory.
4. **Lazy Engine Loading & Model Offloading:**
   - Models are loaded as singleton instances on first demand and cached.
   - If memory usage approaches 85% of total capacity, the orchestrator triggers garbage collection (`gc.collect()` and MPS cache clearing).
