# AuthentiScan AI — Phased Development Roadmap & MVP Scope

## 1. Phased Development Roadmap

The engineering roadmap follows a modular, test-driven progression that delivers a functional, verifiable end-to-end MVP early, followed by iterative refinement of specialized neural engines.

```mermaid
gantt
    title AuthentiScan AI Engineering Progression
    dateFormat  YYYY-MM-DD
    section Phase 0
    Planning & Architecture Specs        :done, p0, 2026-11-26, 1d
    section Phase 1
    Core Foundation & Data Layer         :active, p1, 2026-11-27, 3d
    section Phase 2
    Exact & Lexical Matching Engines     :p2, after p1, 3d
    section Phase 3
    Semantic RAG & Paraphrase Engines    :p3, after p2, 4d
    section Phase 4
    AI Stylometry & Citation Verifier    :p4, after p3, 4d
    section Phase 5
    HumanWrite & Evidence Aggregator     :p5, after p4, 3d
    section Phase 6
    Frontend Dashboard & Visual Diffs    :p6, after p5, 5d
    section Phase 7
    Benchmarking & Security Hardening    :p7, after p6, 3d
```

---

## 2. Phase Breakdown & Deliverables

### Phase 0: Project Planning & Architecture (Current Phase)
- **Status:** Complete.
- **Deliverables:** Architectural diagrams, PostgreSQL schemas, ChromaDB collection designs, RAG pipeline specifications, detection engine formulas, REST/SSE API specifications, evaluation datasets/metrics, privacy & security policies, HumanWrite ethics, and phased roadmap.

### Phase 1: Core Foundation, Parsers & Ingestion Pipeline
- **Objectives:** Establish the backend environment, database persistence, and robust document extraction.
- **Key Tasks:**
  1. Configure FastAPI project scaffolding and Pydantic v2 schemas.
  2. Implement SQLAlchemy 2.0 async database models for PostgreSQL.
  3. Initialize ChromaDB client with tenant collection management.
  4. Build document parsers: PyMuPDF (`fitz`) for PDF with two-column sorting, `python-docx` for Word documents, and plain-text normalizers.
  5. Implement defensive sanitization: Unicode NFKC normalization, homoglyph mapping, zero-width space removal.
  6. Build sentence-aware sliding window chunker with character offset tracking.
- **Verification:** Unit tests verifying zero-width character stripping, homoglyph normalization, and character-exact offset recovery on test PDF/DOCX files.

### Phase 2: Exact & Lexical Matching Engines
- **Objectives:** Implement deterministic plagiarism detection with zero hallucination.
- **Key Tasks:**
  1. Implement Winnowing fingerprinting algorithm ($k=25, w=15$) and rolling Rabin-Karp hashing.
  2. Build in-memory and SQLite-backed inverted index for BM25 Okapi lexical scoring.
  3. Implement token $n$-gram Jaccard similarity and Damerau-Levenshtein span distance calculator.
  4. Implement longest common subsequence (LCS) span expansion to merge adjacent fingerprint hits into contiguous highlighted blocks.
- **Verification:** Benchmark against synthetic verbatim copy-paste and synonym-swapped test suites.

### Phase 3: Semantic RAG & Paraphrase Detection Engines
- **Objectives:** Enable conceptual borrowing and deep paraphrase detection using dense embeddings.
- **Key Tasks:**
  1. Integrate `sentence-transformers/all-MiniLM-L6-v2` with PyTorch Metal (MPS) / CPU optimization.
  2. Implement dense vector indexing and cosine similarity candidate retrieval in ChromaDB.
  3. Implement Reciprocal Rank Fusion (RRF) to merge BM25 and vector search results.
  4. Integrate `cross-encoder/ms-marco-MiniLM-L-6-v2` for cross-attention reranking of top-25 candidate passages.
  5. Integrate DeBERTa-v3 NLI model for directional entailment paraphrase classification.
- **Verification:** Evaluate against MRPC and PAWS paraphrase benchmark splits.

### Phase 4: AI-Writing Stylometry & Citation Verification Engines
- **Objectives:** Deliver calibrated, probabilistic AI pattern analysis and citation integrity checking.
- **Key Tasks:**
  1. Implement token log-probability perplexity evaluator using `distilgpt2`.
  2. Implement sentence-to-sentence perplexity burstiness variance calculations.
  3. Build GLTR rank distribution classifier (Top-10, Top-100, Top-1000, Tail).
  4. Calibrate classifier against TOEFL11 non-native human writing corpus to ensure false positive rate $\le 5\%$.
  5. Build regex AST parser for IEEE, APA, Harvard, and MLA citation formats.
  6. Implement bibliography reference extractor and in-text citation linker.
  7. Implement ghost citation detector flagging unresolvable references.
- **Verification:** Benchmark AI classifier against TuringBench/MGTBench; test citation engine against synthetic hallucination papers.

### Phase 5: HumanWrite Module & Evidence Aggregation
- **Objectives:** Provide writing enhancement and unify all engine outputs into an auditable ledger.
- **Key Tasks:**
  1. Implement regex entity locker for citations, LaTeX math, and technical terms.
  2. Build multi-persona style transformation engine (Academic, Professional, Concise).
  3. Implement Myers word-level diff generator with pedagogical change annotations.
  4. Calculate Flesch Reading Ease and Flesch-Kincaid Grade Level metrics before and after revision.
  5. Build the unified Evidence-Based Reporting Aggregator: maps every flagged span to source document IDs, exact character offsets, and verified metrics.
  6. Build PDF and JSON report export generators with SHA-256 cryptographic hashes.
- **Verification:** Verify that 100% of mathematical equations and citations remain intact through HumanWrite transformations.

### Phase 6: Frontend Development & Interactive Dashboard
- **Objectives:** Build an intuitive, accessible React user interface.
- **Key Tasks:**
  1. Scaffold React 19 + TypeScript + Vite + Tailwind CSS frontend application.
  2. Implement Document Upload view with drag-and-drop, format validation, and engine selector.
  3. Build real-time SSE progress monitor displaying granular engine milestone events.
  4. Build Interactive Evidence Dashboard:
     - Dual-pane split-screen document viewer with synchronized scrolling.
     - Character-exact color-coded match highlights (Exact = Red, Lexical = Orange, Semantic = Blue).
     - Click-to-source jump navigation.
     - Recharts visualizations: Perplexity distribution histogram, GLTR rank breakdown, citation network graph.
  5. Build HumanWrite Clarity Studio with interactive side-by-side diff viewer and per-suggestion accept/reject controls.
  6. Implement Institutional Corpus Management interface for indexing reference papers.
- **Verification:** End-to-end user journey testing from upload to interactive report inspection.

### Phase 7: Benchmarking, Optimization & Production Hardening
- **Objectives:** Validate performance, optimize memory for Apple Silicon, and secure system boundaries.
- **Key Tasks:**
  1. Execute full PAN Plagiarism Corpus benchmark and measure Plagdet score.
  2. Profile memory consumption on Apple M2 (target: $< 2.5\text{GB}$ active ML RAM usage).
  3. Implement PostgreSQL Row-Level Security (RLS) policies for multi-tenancy.
  4. Implement rate-limiting, ZIP bomb defenses, and anti-tamper security layers.
  5. Author comprehensive developer documentation and production deployment guides.

---

## 3. MVP Scope vs Future Enhancements

| Feature Area | In MVP (Phase 1–6) | Post-MVP Enhancements (Phase 7+) |
| :--- | :--- | :--- |
| **Document Formats** | PDF (two-column native), DOCX, TXT, MD | Scanned image-only PDFs via OCR (Tesseract / PaddleOCR), LaTeX source files (`.tex`) |
| **Exact Plagiarism** | Winnowing ($k=25, w=15$) + LCS character span expansion | Distributed sharding of billions of hashes via Redis cluster |
| **Lexical Retrieval** | BM25 Okapi + Token Jaccard + Levenshtein | Elasticsearch / OpenSearch integration for multi-million document repositories |
| **Semantic Retrieval** | `all-MiniLM-L6-v2` (384-dim) in ChromaDB with Cross-Encoder reranking | Cross-lingual multilingual embeddings (`paraphrase-multilingual-MiniLM-L12-v2`) |
| **AI Detection** | Perplexity + Burstiness + GLTR Ranks with Non-Native Writer Calibration | Multi-model ensemble (RoBERTa fine-tuned + watermarking verification) |
| **Citation Verification** | In-text marker extraction + Bibliography linking + Ghost citation detection | Live real-time DOI resolution against Crossref and OpenAlex APIs |
| **HumanWrite** | Style personas + Entity locking + Myers diffs + Readability metrics | Multi-sentence paragraph restructuring and tone-slider fine-tuning |
| **Execution Environment** | Single-node async execution (Apple Silicon / CPU optimized) | Distributed Celery / RabbitMQ worker fleet with autoscaling Kubernetes pods |
| **Export Formats** | Interactive Web Dashboard + JSON Evidence Ledger + Print-friendly PDF | Native DOCX with Word Track Changes XML annotations |

---

## 4. Risk Matrix & Mitigation Strategies

| Risk Description | Severity | Probability | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Memory Pressure on 8GB Apple M2** | High | Medium | Use compact 384-dim embeddings (`all-MiniLM-L6-v2`, ~80MB) and `distilgpt2` (~300MB); enforce sequential engine execution; trigger aggressive garbage collection between job stages. |
| **False Accusations from AI Detection** | Critical | High | Frame AI scores as probabilistic anomaly indicators, not proof; display confidence intervals; mandate human review before any academic sanction. |
| **Adversarial Evasion (Homoglyphs / Zero-Width)** | High | Medium | Implement defensive Unicode NFKC normalization and confusables mapping prior to tokenization; flag suspicious character sets. |
| **Citation Hallucination / Drift in HumanWrite** | Critical | Low | Enforce deterministic regex entity masking before text generation; abort and roll back if any masked citation token is altered. |
| **Tenant Data Cross-Contamination** | Critical | Low | Enforce PostgreSQL Row-Level Security (RLS) on all tenant queries; namespace ChromaDB vector collections by `org_id`. |
