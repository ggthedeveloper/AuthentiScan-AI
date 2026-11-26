# AuthentiScan AI — System Architecture (Phase 0.1 Corrected)

## 1. High-Level Architectural Topology

AuthentiScan AI is structured as a decoupled, multi-tier asynchronous architecture designed for strict tenant isolation, evidence-backed attribution, and memory-aware local execution on resource-constrained hardware.

```mermaid
flowchart TD
    subgraph ClientLayer["Frontend Client Layer (React 19 + TypeScript + Tailwind + Recharts)"]
        UI_Upload["Document Upload & Ingestion UI"]
        UI_Report["Evidence Ledger & Interactive Report"]
        UI_Viewer["Dual-Pane Visual Diff Viewer"]
        UI_HW["HumanWrite Clarity Studio"]
        UI_Corpus["Repository & Corpus Manager"]
    end

    subgraph APILayer["FastAPI Gateway & Security Layer"]
        AuthMiddleware["JWT Authentication & RLS Context Guard"]
        RateLimiter["Token Bucket Rate Limiter"]
        InputSanitizer["MIME / Magic-Byte Validator & Decompression Guard"]
        Router["FastAPI REST & SSE Router"]
        JobOrchestrator["Durable Job Orchestrator & State Machine"]
    end

    subgraph IngestionPipeline["Document Processing & Dual-Representation Normalization"]
        ParserPDF["PyMuPDF (fitz) Column-Aware Extractor"]
        ParserDOCX["python-docx Structural Extractor"]
        RawStore["Raw Extracted Text Store (Preserved Baseline)"]
        Sanitizer["Suspicious Character / Homoglyph Flagger & Normalizer"]
        OffsetMapper["Bidirectional Coordinate Offset Mapper\n(Raw <-> Normalized)"]
        Chunker["Sentence-Aware Sliding Window Chunker"]
        CitationExtractor["Citation & Reference AST Extractor"]
    end

    subgraph DetectionEngines["Multi-Engine Analysis Core (Sequential Execution)"]
        direction TB
        E1["1. Exact Match Engine\n(Winnowing Fingerprints + Original Text Verification)"]
        E2["2. Lexical Similarity Engine\n(BM25 Okapi + N-Gram Jaccard + Levenshtein)"]
        E3["3. Semantic RAG Engine\n(all-MiniLM-L6-v2 + ChromaDB)"]
        E4["4. Combined Paraphrase Engine\n(Semantic Retrieval + Lexical Overlap + NLI Calibrated Rerank)"]
        E5["5. AI-Writing Stylometry Engine (Experimental)\n(Perplexity, Burstiness, GLTR Distribution)"]
        E6["6. Citation Verification Engine\n(Bibliography AST + Passage Grounding Cross-Check)"]
        E7["7. HumanWrite Module (Ethical Writing Assistant)\n(Clarity, Conciseness, Entity-Preserving Style)"]
    end

    subgraph DataStorage["Data & State Persistence"]
        PG[("PostgreSQL 16\n(Transaction-Scoped RLS, Raw/Norm Offsets,\nEvidence Ledger, Durable Jobs, Audit Logs)")]
        Chroma[("ChromaDB Vector Store\n(384-dim HNSW, Tenant Collections,\nPost-Retrieval Ownership Validation)")]
        BM25_Index[("In-Memory / Disk BM25\nInverted Index")]
        FSCache[("Secure Ephemeral Scratch Directory\n(Auto-Unlink & Shredding)")]
    end

    ClientLayer <-->|HTTPS REST & SSE Events| APILayer
    APILayer --> IngestionPipeline
    IngestionPipeline --> RawStore
    IngestionPipeline --> OffsetMapper
    OffsetMapper --> Chunker
    Chunker --> DetectionEngines
    JobOrchestrator --> DetectionEngines
    DetectionEngines <--> DataStorage
```

---

## 2. Core Architectural Components

### 2.1 Frontend Client (Presentation Layer)
- **Framework:** React 19 with TypeScript and Vite.
- **Styling & UI Kit:** Tailwind CSS with accessible, high-contrast visual tokens.
- **Visual Evidence Viewers:** Dual-pane visual diff viewer displaying original document spans synchronized with source reference excerpts. Matched highlights are color-coded by verified match category (`exact`, `lexical`, `semantic`, `paraphrase`).
- **Statistical Visualizations:** Recharts for AI stylometry distribution histograms (perplexity curves, burstiness variance, GLTR rank percentiles) and citation validation graphs.
- **Unmodified Measurement Guarantee:** All displayed similarity metrics reflect actual mathematical measurements without artificial manipulation or score dithering.

### 2.2 API Gateway & Security Layer
- **Framework:** FastAPI (Python 3.13 / ASGI).
- **Execution Model:** Asynchronous non-blocking endpoints for I/O requests coupled with a background worker orchestrator executing engines sequentially to respect memory constraints.
- **Authentication & Transaction-Scoped Tenant Security:**
  - JWT Bearer tokens carry cryptographic claims (`sub`, `org_id`, `role`).
  - Every database connection sets a transaction-scoped PostgreSQL session configuration:
    ```sql
    SET LOCAL app.current_org_id = '...';
    ```
  - PostgreSQL Row-Level Security (RLS) policies enforce data boundary isolation at the database layer.
- **Upload Validation & Decompression Guards:**
  - File signature inspection using magic bytes (not just trusting file extensions).
  - Strict ZIP decompression ratio caps (refusing DOCX/ZIP files exceeding a 100:1 expansion ratio or 50MB uncompressed limit).
  - PDF parser limits on nested object depth and page counts ($\le 250$ pages).
- **Safe Ephemeral File Handling:**
  - Files are uploaded into dedicated, permissions-restricted temporary directories (`0700`).
  - Temporary files are guaranteed to be unlinked and cryptographically wiped upon job completion, failure, or cancellation.

### 2.3 Document Ingestion & Dual-Representation Subsystem
A fundamental flaw in naive plagiarism architectures is modifying extracted text in-place during normalization, which corrupts character offsets and destroys the original evidence. AuthentiScan AI implements a **dual-representation architecture**:
1. **Raw Extracted Stream (Preserved Baseline):**
   - Extracted directly from PDF (via PyMuPDF column-aware layout extraction) or DOCX (via `python-docx` AST traversal).
   - Stored in its exact original form, including original whitespace, casing, and punctuation.
2. **Normalized Stream with Bidirectional Coordinate Offsets:**
   - Text is normalized (stripping zero-width characters, normalizing Unicode forms) into a parallel stream.
   - **No Automated Replacement of All Homoglyphs:** Rather than blindly replacing Cyrillic or Greek lookalikes (which alters valid non-English or mathematical terms), suspicious homoglyphs are flagged as potential tampering and tracked.
   - An offset coordinate map `Map[norm_offset -> raw_offset]` preserves exact alignment between normalized tokens and original document coordinates.

### 2.4 Multi-Engine Analysis Core
To ensure stability on 8 GB unified memory hardware, engines are invoked **sequentially** rather than concurrently:
1. **Stage 1: Exact Match Engine:** Evaluates Winnowing fingerprints against indexed hashes. Any hash collision is explicitly verified against the original text to eliminate false positives and determine true character boundaries.
2. **Stage 2: Lexical Similarity Engine:** Queries the BM25 inverted index and calculates token $n$-gram Jaccard overlap and Damerau-Levenshtein distances.
3. **Stage 3: Semantic Retrieval (RAG):** Embeds query chunks using `all-MiniLM-L6-v2` and queries ChromaDB. All returned candidate IDs are validated against PostgreSQL tenant ownership records before proceeding.
4. **Stage 4: Combined Paraphrase Engine:** Evaluates candidate pairs using a multi-signal pipeline (semantic vector score + lexical overlap + calibrated NLI entailment reranking).
5. **Stage 5: AI-Writing Stylometry Engine (Experimental):** Evaluates token log-probabilities, sentence-to-sentence burstiness variance, and GLTR rank distributions. Explicitly framed as probabilistic and experimental anomaly detection.
6. **Stage 6: Citation Verification Engine:** Extracts citation AST, resolves in-text markers to bibliography entries, verifies source existence, and checks passage grounding.
7. **Stage 7: Evidence Aggregator:** Compiles verified matches and metrics into an auditable Evidence Ledger.

---

## 3. Background Job Reliability & State Persistence

Long-running document evaluations require durable persistence to survive transient errors, process restarts, and worker crashes.

```mermaid
stateDiagram-v2
    [*] --> Queued : POST /api/v1/analysis/submit
    Queued --> Parsing : Worker claims job (Lease Acquired)
    Parsing --> Analyzing_Exact : Raw & Normalized Text Persisted
    Analyzing_Exact --> Analyzing_Lexical : Stage 1 Complete
    Analyzing_Lexical --> Analyzing_Semantic : Stage 2 Complete
    Analyzing_Semantic --> Analyzing_Paraphrase : Stage 3 Complete
    Analyzing_Paraphrase --> Analyzing_AI : Stage 4 Complete
    Analyzing_AI --> Analyzing_Citations : Stage 5 Complete
    Analyzing_Citations --> Aggregating : Stage 6 Complete
    Aggregating --> Completed : Report Persisted
    
    Parsing --> Failed : Unrecoverable Error
    Analyzing_Exact --> Failed : Error (Retry Limit Reached)
    Analyzing_Semantic --> Failed : Error (Retry Limit Reached)
    
    Queued --> Cancelled : User Aborts
    Analyzing_Exact --> Cancelled : Cooperative Cancellation Token
    Analyzing_Semantic --> Cancelled : Cooperative Cancellation Token
    
    Failed --> [*]
    Completed --> [*]
    Cancelled --> [*]
```

### 3.1 Durable Job State Machine
Job state is persisted in PostgreSQL with atomic transitions:
- Columns: `id`, `document_id`, `user_id`, `status`, `stage`, `retry_count`, `heartbeat_at`, `progress_percent`, `cancellation_requested`, `error_details`.
- **Heartbeat & Orphan Recovery:** Active workers update `heartbeat_at` every 5 seconds. If a worker process crashes, a supervisory reaper identifies orphaned jobs (`heartbeat_at < NOW() - INTERVAL '30 SECONDS'`) and either requeues them (up to 3 retries) or marks them as `failed` with diagnostic traces.
- **Cooperative Cancellation:** Workers check `cancellation_requested` at each stage boundary and after every 5 processed chunks. If cancellation is detected, processing halts immediately, temporary resources are freed, and the job status transitions to `cancelled`.
- **Dual Progress Tracking:** Progress percentage and stage descriptions are written to PostgreSQL (durable record) and simultaneously published to the SSE channel `/api/v1/analysis/{job_id}/stream`.

---

## 4. Hardware Optimization for Apple Silicon M2 (8GB RAM)

### 4.1 Realistic Hardware Memory Assessment
On an Apple Silicon MacBook Air with 8 GB unified memory:
- macOS system services, WindowServer, and GPU display buffers typically consume 2.5 GB to 3.5 GB of RAM.
- Python runtime, PostgreSQL, ChromaDB, and active server processes require 1.0 GB to 1.5 GB.
- **Crucial Architectural Rule:** We do **not** assume the entire application and all models will fit within a static 1.5 GB budget. Instead, the architecture enforces active memory management:

```
+-------------------------------------------------------------------------+
|                  8GB Unified Memory Execution Strategy                  |
+-------------------------------------------------------------------------+
| macOS System, WindowServer, Shared GPU Buffers:              ~3.0 GB   |
| Backend (FastAPI, PostgreSQL, ChromaDB, App State):          ~1.5 GB   |
| Active ML Model (Only ONE loaded at a time):                 ~0.5 - 1.2 GB |
| Dynamic Working Memory (Batches, Embeddings, Offsets):       ~1.0 GB   |
| Safe Headroom (Prevents Memory Pressure & System Swapping):  ~1.3 - 2.0 GB |
+-------------------------------------------------------------------------+
```

### 4.2 Mandatory Memory-Aware Implementation Rules
1. **Lazy Model Loading:** Models (`all-MiniLM-L6-v2`, `ms-marco-MiniLM-L-6-v2`, `nli-deberta-v3-small`, `distilgpt2`) are **never** all loaded at application startup. Each model is loaded into memory only when its specific engine begins execution.
2. **Sequential Model Inference:** Only one neural model is active in RAM at any given time. When Stage 3 (Semantic Retrieval) finishes, embeddings are stored and the bi-encoder is allowed to idle or unload before Stage 4 (Paraphrase NLI) or Stage 5 (AI Stylometry) begins.
3. **Dynamic Model Unloading & Eviction:** The `ModelRegistry` maintains an LRU eviction policy. If system memory utilization exceeds 80% (measured via `psutil.virtual_memory()`), inactive model instances are evicted, Python garbage collection is triggered (`gc.collect()`), and Apple MPS cache is cleared (`torch.mps.empty_cache()` if PyTorch Metal is active).
4. **Configurable Small Batch Sizes:** Chunk embeddings and token probability evaluations are processed in small, configurable batch sizes (default: 8 chunks per batch) to prevent memory allocation spikes.
5. **CPU / MPS Fallback Engine:**
   - By default, Apple Silicon Metal Performance Shaders (`mps`) are utilized for matrix acceleration.
   - If `mps` allocation fails due to memory pressure or an unsupported PyTorch operation is encountered, the engine catches the exception and falls back transparently to optimized CPU execution (`device="cpu"`).
