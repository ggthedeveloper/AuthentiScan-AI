# AuthentiScan AI — Document Ingestion & RAG Retrieval Pipeline (Phase 0.1 Corrected)

## 1. End-to-End Dual-Representation Architecture

The ingestion pipeline translates diverse, semi-structured document formats into dual representations: an immutable **Raw Extracted Stream** (preserving original casing, whitespace, and layout) and a parallel **Normalized Stream** with bidirectional character offset mapping.

```mermaid
flowchart TD
    RawFile["Raw Upload (PDF / DOCX / TXT / MD)"] --> TypeRouter{"Format Router"}
    
    TypeRouter -->|PDF| PDFEngine["PyMuPDF (fitz)\n- Column-Aware Geometric Block Sorter\n- Running Header/Footer Stripping\n- Font & Bounding Box Extractor"]
    TypeRouter -->|DOCX| DOCXEngine["python-docx\n- Paragraph & Table AST Extractor\n- Footnote Isolator\n- Style Tagging"]
    TypeRouter -->|TXT/MD| PlainEngine["UTF-8 Parser & Markdown AST"]

    PDFEngine --> RawStream["Raw Extracted Text Stream (Immutable Baseline)"]
    DOCXEngine --> RawStream
    PlainEngine --> RawStream

    RawStream --> OffsetBuilder["Bidirectional Offset Mapper\n(Map[norm_pos -> raw_pos], Map[raw_pos -> norm_pos])"]
    RawStream --> Sanitizer["Defensive Character Inspector\n- Unicode NFKC Form Generation\n- Suspicious Homoglyph Flagger (Does NOT blindly alter text)\n- Zero-Width Character Stripper\n- Hidden Text Detector"]

    Sanitizer --> NormStream["Normalized Text Stream (Analytical Representation)"]
    OffsetBuilder --> NormStream

    NormStream --> SectionDetect["Structural AST Parser\n- Title, Abstract, Body\n- References / Bibliography Separator"]

    SectionDetect --> BodyChunks["Sentence-Aware Sliding Window Chunker\n- 150-250 Words, 35-Token Overlap\n- Dual Offsets: [raw_start, raw_end] & [norm_start, norm_end]"]

    SectionDetect --> BibExtractor["Bibliography Reference Parser"]

    BodyChunks --> Fingerprinter["Exact Fingerprint Generator\n(Winnowing k=25, w=15)"]
    BodyChunks --> BM25Indexer["Lexical Tokenizer & BM25 Inverter"]
    BodyChunks --> DenseEmbedder["Dense Vector Generator\n(all-MiniLM-L6-v2)"]

    Fingerprinter --> HashStore[("PostgreSQL Fingerprint Store")]
    BM25Indexer --> BM25Store[("BM25 Inverted Index")]
    DenseEmbedder --> ChromaStore[("ChromaDB Vector Store")]
```

---

## 2. Dual-Representation Normalization & Offset Mapping

### 2.1 Preserving Original Document Content
A critical flaw in standard NLP pipelines is in-place string modification (such as stripping characters or replacing letters), which permanently desynchronizes character indices from the original document. AuthentiScan AI enforces a strict separation:
- **Raw Stream ($S_{\text{raw}}$):** Preserves verbatim characters, original typography, non-standard punctuation, and whitespace extracted from the document.
- **Normalized Stream ($S_{\text{norm}}$):** Created for robust tokenization and mathematical comparison.
- **Bidirectional Coordinate Mapper:** An offset lookup array maps every index in $S_{\text{norm}}$ back to its exact span in $S_{\text{raw}}$:
  ```python
  class OffsetMapper:
      def __init__(self, raw_text: str, norm_text: str, norm_to_raw_indices: list[int]):
          self.raw_text = raw_text
          self.norm_text = norm_text
          self.norm_to_raw = norm_to_raw_indices  # norm_index -> raw_index
  
      def get_raw_span(self, norm_start: int, norm_end: int) -> tuple[int, int]:
          raw_start = self.norm_to_raw[norm_start]
          raw_end = self.norm_to_raw[min(norm_end, len(self.norm_to_raw) - 1)] + 1
          return raw_start, raw_end
  ```

### 2.2 Suspicious Character & Homoglyph Inspection
- **No Blind Replacement:** The system does **not** automatically overwrite all Cyrillic, Greek, or non-Latin glyphs with Latin equivalents. Doing so would corrupt valid foreign names, non-English quotations, and LaTeX mathematical expressions (e.g., $\alpha, \beta, \rho$).
- **Tampering Detection & Anomaly Flags:** Instead, tokens containing mixed alphabetic scripts (e.g., a Latin word containing an isolated Cyrillic 'а' `\u0430` or Greek 'ο' `\u03BF`) are flagged as **Suspicious Character Anomalies**. Both the untouched token and its normalized projection are recorded, and an anti-tamper alert is attached to the report.
- **Zero-Width Character Handling:** Zero-width spaces (`\u200B`), soft hyphens (`\u00AD`), and zero-width joiners are stripped from the normalized representation while being recorded as offset adjustments in the `OffsetMapper`.

---

## 3. Sentence-Aware Sliding Window Chunking

To ensure evidence can be traced back to exact visual locations in the user's document, chunking strictly records both raw and normalized character offsets:

```python
class DocumentChunk(BaseModel):
    chunk_index: int
    page_number: int
    raw_char_start: int      # Exact character start in the original raw document
    raw_char_end: int        # Exact character end in the original raw document
    norm_char_start: int     # Character start in the normalized representation
    norm_char_end: int       # Character end in the normalized representation
    token_count: int
    text_content_raw: str    # Verbatim original text snippet
    text_content_norm: str   # Normalized text for search and hashing
    clean_hash: str          # SHA256 of normalized text
```

### 3.1 Chunking Parameters
- **Target Size:** $150 \text{ to } 250 \text{ words}$ (approximately $200 \text{ to } 350 \text{ subword tokens}$).
- **Window Overlap:** $30 \text{ to } 50 \text{ tokens}$ across chunk boundaries to prevent boundary-split matches.
- **Boundary Constraint:** Chunks **never** cut through the middle of a sentence. Boundaries are aligned with sentence delimiters.
- **Section Separation:** Abstract, Main Body, and Bibliography are processed as distinct partitions. Bibliography entries are routed to the Citation Engine and excluded from plagiarism candidate queries.

---

## 4. Multi-Layer Indexing & Exact Matching Verification

### 4.1 Winnowing Fingerprinting & Hash Collision Handling
1. Generate character $k$-grams ($k = 25$ characters) over normalized text.
2. Compute 64-bit rolling Rabin-Karp polynomial hashes of all $k$-grams.
3. Apply a sliding window of size $w = 15$ hashes to select minimum window fingerprints.
4. **Collision Handling & Verification:**
   - Fingerprint matches are **candidate triggers**, not definitive proof of plagiarism. Hash collisions can occur in 64-bit spaces or across repetitive boilerplate.
   - When a fingerprint hit occurs, the engine performs **Original Text Verification**: it retrieves the source text snippet and performs character-level substring comparison against the query passage.
   - Only when verbatim text identity is confirmed is a match registered in the Evidence Ledger.

---

## 5. Hybrid Retrieval & Reranking Architecture

When an uploaded document is analyzed, each query chunk undergoes a two-phase hybrid retrieval process:

```mermaid
flowchart LR
    QueryChunk["Query Chunk\n(200 tokens)"] --> BM25Search["BM25 Lexical Retrieval\n(Top-50 candidates)"]
    QueryChunk --> DenseSearch["ChromaDB Vector Retrieval\n(Top-50 candidates)"]

    BM25Search --> RRF["Reciprocal Rank Fusion\n(RRF k=60)"]
    DenseSearch --> RRF

    RRF --> TopCandidates["Unified Top-25 Candidates"]
    TopCandidates --> OwnershipCheck{"ChromaDB Ownership Check\n(Tenant Validation in PG)"}
    OwnershipCheck -->|Authorized| CrossEncoder["Cross-Encoder Reranker\n(ms-marco-MiniLM-L-6-v2)"]
    OwnershipCheck -->|Unauthorized / Stale| Discard["Discard Candidate"]
    CrossEncoder --> ThresholdFilter{"Calibrated Threshold Check\n(Validated Score Cutoff)"}
    ThresholdFilter -->|Pass| EvidenceLedger["Evidence Ledger"]
    ThresholdFilter -->|Fail| Drop["Discard / No Match"]
```

### 5.1 ChromaDB Retrieval Ownership Validation
Because ChromaDB does not provide database-enforced Row-Level Security:
1. Every vector query includes strict metadata filtering: `{"org_id": current_org_id}` or `{"is_public": true}`.
2. All retrieved candidate chunk IDs are cross-validated against PostgreSQL in a transaction-scoped query:
   ```sql
   SELECT id FROM reference_corpus_chunks 
   WHERE id = ANY(:candidate_ids) AND (org_id = current_setting('app.current_org_id')::uuid OR is_public = true);
   ```
3. Any candidate failing ownership validation is dropped immediately.

### 5.2 Reciprocal Rank Fusion (RRF) & Cross-Encoder Reranking
- **Reciprocal Rank Fusion (RRF):**
  $$RRF(d) = \frac{1}{60 + \text{Rank}_{\text{BM25}}(d)} + \frac{1}{60 + \text{Rank}_{\text{Vector}}(d)}$$
- **Cross-Encoder Scoring:** Evaluates all-to-all attention between query chunk and candidate passage via `cross-encoder/ms-marco-MiniLM-L-6-v2`. Score thresholds are empirically calibrated on validation datasets to prevent over-attribution.

---

## 6. Academic Corpus Licensing & Full-Text Availability

A critical real-world boundary is the distinction between bibliographic metadata and licensed full text:

| Source Type | Permitted Access | Licensing & Copyright Constraints | Full-Text Availability |
| :--- | :--- | :--- | :--- |
| **Institutional Repository** | Institutional submissions, theses, dissertations | Governed by institutional data sharing agreements and student submission policies. Strictly private to tenant. | Full text indexed locally within tenant PostgreSQL & ChromaDB. |
| **PubMed Central Open Access (PMC-OA)** | Biomedical research articles in the Open Access subset | Governed by Creative Commons licenses (CC BY, CC BY-NC, CC0). Specific terms must be preserved. | Full text available in XML/PDF via official PMC Open Access FTP/API. |
| **arXiv Preprints** | Scientific preprints (physics, math, CS, quantitative bio) | Governed by arXiv non-exclusive distribution licenses or Creative Commons. Bulk harvesting via arXiv bulk S3 / API. | Full text available where authors grant open distribution. |
| **Bibliographic APIs (Crossref, OpenAlex, Semantic Scholar)** | Paper metadata, author names, publication years, DOIs, abstracts | **Metadata only.** API terms do NOT grant bulk full-text reproduction rights. | **No full text.** Used exclusively for Citation Verification and reference validation; never assumed to provide full text for plagiarism matching. |
| **Commercial Paywalled Publishers (Elsevier, Springer, Wiley)** | Proprietary academic journals | Proprietary copyright. No indexing without lawful commercial license. | **Not indexed.** AuthentiScan AI explicitly disclaims universal web or paywall coverage. |
