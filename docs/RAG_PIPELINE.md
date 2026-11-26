# AuthentiScan AI — Document Ingestion & RAG Retrieval Pipeline

## 1. End-to-End Ingestion & Processing Architecture

The ingestion pipeline translates diverse, semi-structured document formats into normalized, span-tracked passages indexed for multi-engine verification.

```mermaid
flowchart TD
    RawFile["Raw Upload (PDF / DOCX / TXT / MD)"] --> TypeRouter{"Format Router"}
    
    TypeRouter -->|PDF| PDFEngine["PyMuPDF (fitz)\n- Two-Column Layout Sorter\n- Header/Footer Stripping\n- Font & Bounding Box Extractor"]
    TypeRouter -->|DOCX| DOCXEngine["python-docx\n- Paragraph & Table Extractor\n- Footnote Isolator\n- Style Tagging"]
    TypeRouter -->|TXT/MD| PlainEngine["UTF-8 Parser & Markdown Parser"]

    PDFEngine --> RawStream["Raw Text Stream with Offset Registry"]
    DOCXEngine --> RawStream
    PlainEngine --> RawStream

    RawStream --> Sanitizer["Defensive Sanitization & Normalizer\n- Unicode NFKC Conversion\n- Homoglyph Resolution (Cyrillic to Latin)\n- Zero-Width Space Stripping\n- Hidden Text Flagging"]

    Sanitizer --> SectionDetect["Structural AST Parser\n- Title, Abstract, Body\n- References / Bibliography Separator"]

    SectionDetect --> BodyChunks["Sentence-Aware Sliding Window Chunker\n- 150-250 Words, 35-Token Overlap\n- Exact Char Offsets [start, end]\n- Clean Hash Computation"]

    SectionDetect --> BibExtractor["Bibliography Reference Parser"]

    BodyChunks --> Fingerprinter["Exact Fingerprint Generator\n(Winnowing k=25, w=15)"]
    BodyChunks --> BM25Indexer["Lexical Tokenizer & BM25 Inverter"]
    BodyChunks --> DenseEmbedder["Dense Vector Generator\n(all-MiniLM-L6-v2)"]

    Fingerprinter --> HashStore[("PostgreSQL Fingerprint Store")]
    BM25Indexer --> BM25Store[("BM25 Inverted Index")]
    DenseEmbedder --> ChromaStore[("ChromaDB Vector Store")]
```

---

## 2. Document Processing & Defensive Sanitization

Academic integrity tools are frequently targeted by adversarial document manipulation designed to evade simple keyword or hash matchers. AuthentiScan AI implements a multi-layer sanitization pipeline:

### 2.1 Format-Specific Extractors
- **PDF Extraction (PyMuPDF / fitz):**
  - Academic publications are predominantly typeset in two-column layouts. Naive extraction scrambles reading order by reading across lines horizontally.
  - AuthentiScan AI uses PyMuPDF block detection to group text spans by geometric columns ($x_0, y_0, x_1, y_1$), sorting blocks vertically within column boundaries.
  - Automatically isolates and strips running headers, page numbers, and copyright footers using recurring coordinate and page-frequency heuristics.
- **DOCX Extraction (`python-docx`):**
  - Traverses paragraph elements and table cells in logical order.
  - Identifies embedded comment threads and footnotes, isolating them from body text while retaining their provenance.

### 2.2 Defensive Normalization
1. **Unicode NFKC Normalization:**
   Decomposes and recomposes Unicode characters to prevent evasion using visually identical ligatures or non-standard compatibility characters (e.g., converting `ﬁ` ligature into `fi`).
2. **Homoglyph Attack Neutralization:**
   Adversaries frequently substitute Latin letters with Cyrillic or Greek lookalikes (e.g., Cyrillic 'а' `\u0430` for Latin 'a' `\u0061`, Cyrillic 'е' `\u0435` for Latin 'e'). AuthentiScan AI checks every token against a confusables mapping table and normalizes homoglyphs to standard Latin equivalents while logging an anti-tamper alert.
3. **Zero-Width & Invisible Character Stripping:**
   Strips non-rendering characters inserted between words to break n-grams:
   - Zero-Width Space (`\u200B`)
   - Zero-Width Non-Joiner (`\u200C`)
   - Zero-Width Joiner (`\u200D`)
   - Word Joiner (`\u2060`)
   - Soft Hyphen (`\u00AD`)
4. **Hidden Text & Font Discrepancy Detection:**
   Flags text rendered in white-on-white (`#FFFFFF`), opacity 0, or micro-font sizes ($\le 1.0$pt) commonly used to manipulate word count or confuse AI detectors.

---

## 3. Sentence-Aware Sliding Window Chunking

To ensure evidence can be traced back to exact visual locations in the user's document, chunking strictly records character offsets:

```python
class DocumentChunk(BaseModel):
    chunk_index: int
    page_number: int
    char_start: int          # Absolute character start offset in cleaned document
    char_end: int            # Absolute character end offset in cleaned document
    token_count: int
    text_content: str
    clean_hash: str          # SHA256 of lowercase alphanumeric text
```

### 3.1 Chunking Parameters
- **Target Size:** $150 \text{ to } 250 \text{ words}$ (approximately $200 \text{ to } 350 \text{ subword tokens}$).
- **Window Overlap:** $30 \text{ to } 50 \text{ tokens}$ across chunk boundaries to prevent split sentence matches.
- **Boundary Constraint:** Chunks **never** cut through the middle of a sentence. Boundaries are aligned with sentence delimiters (period, exclamation, question mark, newline followed by capital letter).
- **Section Separation:** Abstract, Main Body, and Bibliography are processed as distinct partitions. Bibliography entries are diverted to the Citation Engine and excluded from plagiarism candidate queries.

---

## 4. Multi-Layer Indexing Strategy

Every indexed document passage is registered across three complementary indices:

| Index Layer | Representation | Purpose | Time Complexity |
| :--- | :--- | :--- | :--- |
| **Winnowing Hash Table** | Rolling 64-bit integer hashes of k-grams | Exact verbatim substring matching | $O(1)$ per hash probe |
| **BM25 Inverted Index** | Token inverted list with term frequencies | Fast lexical / keyword overlap search | $O(|Q| \cdot \text{postings})$ |
| **ChromaDB HNSW** | 384-dimensional dense vectors | Deep semantic & conceptual retrieval | $O(\log N)$ approximate nearest neighbor |

### 4.1 Winnowing Fingerprinting Algorithm
To detect verbatim plagiarism even after sentence reordering or minor insertions:
1. Normalize text: lowercase, remove non-alphanumeric characters.
2. Generate character $k$-grams ($k = 25$ characters).
3. Compute 64-bit rolling Rabin-Karp hashes of all $k$-grams.
4. Apply a sliding window of size $w = 15$ hashes.
5. In each window, select the minimum hash value (the "fingerprint").
6. Record `{fingerprint: (chunk_id, offset)}`.
Any shared fingerprint proves a verbatim sequence of at least $k$ characters.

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
    TopCandidates --> CrossEncoder["Cross-Encoder Reranker\n(ms-marco-MiniLM-L-6-v2)"]
    CrossEncoder --> ThresholdFilter{"Score Threshold Check\n(Similarity > 0.65)"}
    ThresholdFilter -->|Pass| EvidenceLedger["Evidence Ledger\n(Semantic Match)"]
    ThresholdFilter -->|Fail| Discard["Discard / No Match"]
```

### 5.1 Reciprocal Rank Fusion (RRF)
To merge lexical rankings ($R_{\text{lexical}}$) and vector rankings ($R_{\text{dense}}$) without requiring fragile score normalization:

$$RRF(d) = \frac{1}{60 + \text{Rank}_{\text{BM25}}(d)} + \frac{1}{60 + \text{Rank}_{\text{Vector}}(d)}$$

Where:
- Candidate passages appearing in both top rankings receive a massive boost.
- Passages with unusual technical jargon benefit from BM25.
- Passages with heavy synonym substitutions benefit from Vector search.

### 5.2 Cross-Encoder Reranking
While bi-encoders (`all-MiniLM-L6-v2`) encode query and document passages independently into static vectors, a cross-encoder evaluates both passages simultaneously with full all-to-all cross-attention:

$$\text{Input: } [\text{CLS}] \circ \text{Query Chunk} \circ [\text{SEP}] \circ \text{Candidate Passage} \circ [\text{SEP}]$$

$$\text{Reranker Score} = \sigma\left(W \cdot \text{BERT}_{\text{CLS}}\right)$$

This step filters out semantic false positives (e.g., two completely different papers discussing general machine learning definitions) and retains true conceptual borrowings.
