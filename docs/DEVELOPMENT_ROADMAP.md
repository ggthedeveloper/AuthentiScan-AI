# AuthentiScan AI — Phased Development Roadmap & MVP Scope (Phase 0.1 Corrected)

## 1. Phased Development Roadmap

The engineering roadmap follows a modular, test-driven progression that delivers a functional, verifiable end-to-end MVP early, followed by iterative refinement of specialized neural engines.

```mermaid
gantt
    title AuthentiScan AI Engineering Progression
    dateFormat  YYYY-MM-DD
    section Phase 0
    Planning & Architecture Review (v0.1) :done, p0, 2026-11-26, 1d
    section Phase 1
    Core Foundation, Jobs & Ingestion    :active, p1, 2026-11-27, 3d
    section Phase 2
    Exact & Lexical Matching Engines     :p2, after p1, 3d
    section Phase 3
    Semantic RAG & Paraphrase Engines    :p3, after p2, 4d
    section Phase 4
    Experimental AI Stylometry & Citations :p4, after p3, 4d
    section Phase 5
    HumanWrite & Evidence Aggregator     :p5, after p4, 3d
    section Phase 6
    Frontend Dashboard & Visual Diffs    :p6, after p5, 5d
    section Phase 7
    Benchmarking & Security Hardening    :p7, after p6, 3d
```

---

## 2. Phase Breakdown & Deliverables

### Phase 0: Project Planning & Architecture (Phase 0.1 Review Completed)
- **Status:** Complete.
- **Deliverables:** Architectural diagrams, PostgreSQL schemas with transaction-scoped RLS, ChromaDB ownership validation, dual-representation RAG pipeline with bidirectional coordinate mapping, multi-signal paraphrase specification, experimental AI stylometry guidelines, REST/SSE API specifications, empirical evaluation plan without unverified claims, safe ephemeral file handling, and hardware optimization rules for Apple Silicon M2 (8GB RAM).

### Phase 1: Core Foundation, Durable Jobs & Dual-Representation Ingestion
- **Objectives:** Establish the backend environment, durable database persistence, and robust document extraction.
- **Key Tasks:**
  1. Configure FastAPI project scaffolding and Pydantic v2 schemas.
  2. Implement SQLAlchemy 2.0 async database models for PostgreSQL with transaction-scoped RLS session injection (`SET LOCAL app.current_org_id = :org_id`).
  3. Implement durable background job state persistence in PostgreSQL: state machine (`queued`, `parsing`, `analyzing_*`, `completed`, `failed`, `cancelled`), worker lease heartbeats, retry policies with backoff, and cooperative cancellation tokens.
  4. Initialize ChromaDB client with tenant collection namespacing.
  5. Implement safe ephemeral file handling: dedicated restricted scratch directories (`0700`), automatic unlinking upon completion/failure/cancellation.
  6. Build document parsers: PyMuPDF (`fitz`) for PDF with column-aware block sorting, `python-docx` for Word documents, and plain-text extractors.
  7. Implement dual-representation architecture: preserve raw extracted text stream as immutable truth; generate normalized text stream; construct bidirectional `OffsetMapper` array.
  8. Implement suspicious character and homoglyph inspection (flagging mixed-script tokens as potential tampering rather than blindly modifying raw text).
  9. Build sentence-aware chunker recording both raw and normalized character offsets.
- **Verification:** Unit tests verifying offset recovery, homoglyph anomaly detection, and job state machine transitions.

### Phase 2: Exact & Lexical Matching Engines
- **Objectives:** Implement deterministic verbatim plagiarism detection with verification against original text.
- **Key Tasks:**
  1. Implement Winnowing fingerprinting algorithm ($k=25, w=15$) and rolling Rabin-Karp hashing.
  2. Implement **Original Text Verification**: every fingerprint collision triggers character-by-character substring comparison against the raw source text to resolve hash collisions and eliminate false triggers.
  3. Build in-memory and SQLite-backed inverted index for BM25 Okapi lexical scoring.
  4. Implement token $n$-gram Jaccard similarity and Damerau-Levenshtein span distance calculations with consistent whitespace normalization.
  5. Implement longest common subsequence (LCS) span expansion to merge adjacent verified hits into contiguous highlighted blocks mapped to raw coordinates.
- **Verification:** Benchmark against synthetic verbatim copy-paste and synonym-swapped test suites; verify zero false declarations on synthetic hash collisions.

### Phase 3: Semantic RAG & Combined Paraphrase Detection Engines
- **Objectives:** Enable conceptual borrowing and paraphrase detection using dense embeddings, lexical constraints, and bidirectional NLI.
- **Key Tasks:**
  1. Integrate `sentence-transformers/all-MiniLM-L6-v2` with PyTorch Metal (MPS) / CPU fallback.
  2. Implement dense vector indexing and cosine candidate retrieval in ChromaDB with **Post-Retrieval Ownership Validation** against PostgreSQL.
  3. Implement Reciprocal Rank Fusion (RRF) to merge BM25 and vector search results.
  4. Integrate `cross-encoder/ms-marco-MiniLM-L-6-v2` for cross-attention reranking of top-25 candidate passages.
  5. Implement Combined Paraphrase Engine:
     - Clarify NLI limitations (NLI is directional entailment, not mutual paraphrase).
     - Build multi-signal pipeline: dense semantic similarity cutoff + lexical overlap window ($25\% \le \text{Jaccard} \le 75\%$) + bidirectional NLI entailment scoring ($\min(p_{P \to H}, p_{H \to P})$).
     - Calibrate decision thresholds using validation splits of MRPC and PAWS datasets.
- **Verification:** Benchmark against MRPC and PAWS validation sets; verify rejection of word-scrambled adversaries.

### Phase 4: AI-Writing Stylometry (Experimental) & Citation Verification Engines
- **Objectives:** Deliver experimental stylometric anomaly signals and citation integrity checking.
- **Key Tasks:**
  1. Implement token log-probability perplexity evaluator using `distilgpt2` with lazy loading and small batching.
  2. Implement sentence-to-sentence perplexity burstiness variance calculations.
  3. Build GLTR rank distribution classifier (Top-10, Top-100, Top-1000, Tail).
  4. Define and execute experimental evaluation across human academic prose (arXiv, PubMed), LLM generations (GPT-4, Claude, Llama 3), and non-native English essays (ETS TOEFL11).
  5. Explicitly treat AI stylometry as an experimental signal: present results as probabilistic anomaly spreads with confidence intervals; do not claim reliable authorship detection or unsubstantiated accuracy.
  6. Automatically suspend AI evaluation for short texts ($< 100$ words) returning `status: "insufficient_text"`.
  7. Build regex AST parser for IEEE, APA, Harvard, and MLA citation formats.
  8. Implement bibliography reference extractor and in-text citation linker.
  9. Implement ghost citation detector flagging unresolvable references (clearly distinguishing bibliographic metadata from full-text availability).
- **Verification:** Benchmark citation extractor against PMC-OA articles and synthetic hallucination test sets.

### Phase 5: HumanWrite Module & Evidence Aggregation
- **Objectives:** Provide ethical writing enhancement and unify all engine outputs into an auditable ledger.
- **Key Tasks:**
  1. Implement regex entity locker for citations, LaTeX math, and technical terms.
  2. Build multi-persona style transformation engine (Academic, Professional, Concise) with strict anti-bypass guardrails.
  3. Implement Myers word-level diff generator with pedagogical change annotations.
  4. Calculate Flesch Reading Ease and Flesch-Kincaid Grade Level metrics before and after revision.
  5. Build the unified Evidence-Based Reporting Aggregator: maps every verified span to source document IDs, exact character offsets, and real mathematical measurements.
  6. Enforce **Zero Score Dithering**: ensure all reported percentages reflect actual measurements.
  7. Build PDF and JSON report export generators with SHA-256 cryptographic hashes.
- **Verification:** Verify that 100% of mathematical equations and citations remain intact through HumanWrite transformations.

### Phase 6: Frontend Development & Interactive Dashboard
- **Objectives:** Build an intuitive, accessible React user interface.
- **Key Tasks:**
  1. Scaffold React 19 + TypeScript + Vite + Tailwind CSS frontend application.
  2. Implement Document Upload view with drag-and-drop, format validation, and engine selector.
  3. Build real-time SSE progress monitor displaying granular engine milestone events backed by durable job state in PostgreSQL.
  4. Build Interactive Evidence Dashboard:
     - Dual-pane split-screen document viewer with synchronized scrolling.
     - Character-exact color-coded match highlights (Exact = Red, Lexical = Orange, Semantic = Blue, Paraphrase = Purple).
     - Click-to-source jump navigation.
     - Recharts visualizations: Perplexity distribution histogram, GLTR rank breakdown, citation network graph.
  5. Build HumanWrite Clarity Studio with interactive side-by-side diff viewer and per-suggestion accept/reject controls.
  6. Implement Institutional Corpus Management interface for indexing reference papers.
- **Verification:** End-to-end user journey testing from upload to interactive report inspection.

### Phase 7: Benchmarking, Optimization & Production Hardening
- **Objectives:** Validate performance, optimize memory for Apple Silicon, and secure system boundaries.
- **Key Tasks:**
  1. Execute full PAN Plagiarism Corpus benchmark and measure Plagdet score.
  2. Implement hardware optimization suite for Apple Silicon M2 (8GB RAM):
     - Lazy model loading (instantiate only on demand).
     - Sequential model inference (never run multiple neural models simultaneously).
     - Automatic CPU/MPS fallback on memory pressure.
     - Memory-aware processing with small batch sizes (8 chunks) and explicit MPS cache clearance (`torch.mps.empty_cache()` and `gc.collect()`).
     - Dynamic model unloading/eviction based on system memory headroom.
  3. Execute automated cross-tenant penetration test suite to verify RLS enforcement.
  4. Implement rate-limiting, ZIP bomb defenses, and upload validation guards.
  5. Author comprehensive developer documentation and production deployment guides.

---

## 3. MVP Scope vs Future Enhancements

| Feature Area | In MVP (Phase 1–6) | Post-MVP Enhancements (Phase 7+) |
| :--- | :--- | :--- |
| **Document Formats** | PDF (column-aware), DOCX, TXT, MD | Scanned image-only PDFs via OCR (Tesseract / PaddleOCR), LaTeX source files (`.tex`) |
| **Exact Plagiarism** | Winnowing ($k=25, w=15$) + Original Text Verification + LCS span expansion | Distributed sharding of billions of hashes via Redis cluster |
| **Lexical Retrieval** | BM25 Okapi + Token Jaccard + Levenshtein with consistent whitespace | Elasticsearch / OpenSearch integration for multi-million document repositories |
| **Semantic Retrieval** | `all-MiniLM-L6-v2` in ChromaDB + Post-Retrieval Ownership Validation + Cross-Encoder reranking | Cross-lingual multilingual embeddings (`paraphrase-multilingual-MiniLM-L12-v2`) |
| **Paraphrase Detection** | Multi-signal ensemble (Dense vector + Lexical window + Bidirectional NLI calibrated on MRPC/PAWS) | Specialized domain-adapted syntactic paraphrase generation models |
| **AI Detection** | Experimental stylometry (Perplexity + Burstiness + GLTR Ranks + Non-Native Writer Analysis) | Watermarking verification and multi-model probabilistic ensembles |
| **Citation Verification** | In-text marker extraction + Bibliography linking + Ghost citation detection (PMC-OA & metadata APIs) | Live automated Crossref/OpenAlex synchronous bulk harvesting pipeline |
| **HumanWrite** | Style personas + Entity locking + Myers diffs + Readability metrics + Mandatory disclosure notice | Multi-sentence paragraph restructuring and interactive tone sliders |
| **Execution Environment** | Single-node async execution (Apple Silicon M2 8GB RAM memory-managed sequential engine) | Distributed Celery / RabbitMQ worker fleet with autoscaling Kubernetes pods |
| **Export Formats** | Interactive Web Dashboard + JSON Evidence Ledger + Print-friendly PDF | Native DOCX with Word Track Changes XML annotations |

---

## 4. Risk Matrix & Mitigation Strategies

| Risk Description | Severity | Probability | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Memory Pressure on 8GB Apple M2** | High | High | Lazy loading; sequential engine execution; CPU/MPS fallback; small chunk batch sizes (8); explicit garbage collection and MPS cache clearing; dynamic model unloading. |
| **False Accusations from AI Detection** | Critical | High | Treat stylometry as experimental signals; do not claim reliable authorship detection; display confidence bounds; flag high uncertainty on formulaic or non-native writing; mandate human review. |
| **Paraphrase False Positives from Asymmetric NLI** | High | Medium | Do not rely on NLI alone; enforce bidirectional entailment plus lexical overlap constraints; calibrate thresholds empirically on MRPC and PAWS datasets. |
| **Fingerprint Hash Collisions & Offset Mismatches** | High | Low | Treat Winnowing hits as candidate triggers; verify every match character-by-character against raw source text; maintain raw text as immutable baseline with `OffsetMapper`. |
| **Corpus Licensing Misunderstanding** | High | Medium | Clearly distinguish bibliographic metadata (Crossref/OpenAlex) from full-text access; index full text only from permitted sources (PMC-OA CC licenses, arXiv, tenant institutional papers). |
| **Worker Process Crash & Job Starvation** | High | Medium | Implement durable job state persistence in PostgreSQL; heartbeat lease tracking; automatic orphaned job reaping; cooperative cancellation tokens. |
| **Cross-Tenant Data Leakage** | Critical | Low | Enforce transaction-scoped PostgreSQL Row-Level Security (`SET LOCAL`); validate ChromaDB candidate ownership in PostgreSQL; run automated multi-tenant penetration tests. |
