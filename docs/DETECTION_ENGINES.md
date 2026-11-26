# AuthentiScan AI — Detection Engines Technical Specification

## 1. Multi-Engine Architecture Overview

AuthentiScan AI relies on a decoupled, multi-engine verification pipeline. Rather than delivering a single opaque percentage, the system evaluates documents across distinct linguistic, statistical, and relational dimensions:

```mermaid
flowchart TD
    DocIn["Parsed Document Stream"] --> PreSplit["Preprocessing & Segmenter"]
    
    PreSplit --> Eng1["Engine 1: Exact Match Engine\n- Winnowing Fingerprints\n- Longest Common Subsequence\n- Character Span Alignment"]
    PreSplit --> Eng2["Engine 2: Lexical Similarity Engine\n- BM25 Token Matching\n- N-Gram Jaccard Index\n- Damerau-Levenshtein Span Distances"]
    PreSplit --> Eng3["Engine 3: Semantic Similarity (RAG)\n- Dense Vector Embedding Search\n- Cross-Encoder Re-scoring\n- Conceptual Borrowing Indicator"]
    PreSplit --> Eng4["Engine 4: Paraphrase & NLI Engine\n- Cross-Sentence Entailment\n- Syntax Transformation Tracking\n- Active/Passive & Synonym Detection"]
    PreSplit --> Eng5["Engine 5: AI Stylometry Engine\n- Token Perplexity Distributions\n- Perplexity Burstiness Variance\n- GLTR Token Rank Probabilities\n- Syntactic Entropy Profile"]
    PreSplit --> Eng6["Engine 6: Citation Verification Engine\n- Citation Marker AST Parser\n- In-Text to Bibliography Linker\n- Source Passage Grounding Check"]

    Eng1 --> Aggregator["Evidence-Based Aggregator & Ledger"]
    Eng2 --> Aggregator
    Eng3 --> Aggregator
    Eng4 --> Aggregator
    Eng5 --> Aggregator
    Eng6 --> Aggregator

    Aggregator --> Report["Interactive Evidence Report\n- Character Offset Visual Diffs\n- Probabilistic Stylometric Curves\n- Citation Integrity Graph\n- Zero-Fabrication Audit Ledger"]
```

---

## 2. Engine 1: Exact Match Engine

### 2.1 Purpose
Detects 100% verbatim copy-pasting, including copied blocks that have been inserted into novel paragraphs or slightly reordered across sections.

### 2.2 Mathematical & Algorithmic Formulation
1. **Winnowing Algorithm (Schleimer et al.):**
   - Normalize query text: strip casing and punctuation.
   - Extract character $k$-grams ($k = 25$).
   - Compute hash $h_i = \text{Hash}(c_i \dots c_{i+k-1})$ using rolling Rabin-Karp polynomial hashing:
     $$H(c_1 \dots c_k) = \sum_{j=1}^k c_j \cdot b^{k-j} \pmod M$$
   - Using a window size $w = 15$, record the minimum hash in every sliding window.
2. **Span Expansion via Longest Common Subsequence (LCS):**
   - When a fingerprint collision is discovered in the database, the engine expands the matched region outward left and right.
   - It performs character-by-character verification against the original document text to identify the maximal contiguous verbatim span.
3. **Attribution Guarantee:**
   - Every exact match outputs exact character start and end coordinates `[char_start, char_end]` mapped directly to the source document ID and page number.

---

## 3. Engine 2: Lexical Similarity Engine

### 3.1 Purpose
Detects "patchwriting," synonym swapping, and minor token rearrangements that evade verbatim hash matching but preserve sentence vocabulary and structure.

### 3.2 Methodology
1. **Token $N$-Gram Jaccard Similarity:**
   Evaluates token 3-grams and 4-grams between query sentences and candidate corpus passages:
   $$J(Q, S) = \frac{|N(Q) \cap N(S)|}{|N(Q) \cup N(S)|}$$
2. **Damerau-Levenshtein Edit Distance:**
   Measures the minimum edit operations (insertions, deletions, substitutions, and transpositions of adjacent words) between candidate sentences.
3. **Thresholding:**
   Pairs exhibiting Jaccard similarity $J(Q, S) \ge 0.40$ or normalized edit distance $< 0.45$ without qualifying as an exact match are classified as **Lexical Similarity**.

---

## 4. Engine 3: Semantic Similarity Engine (RAG)

### 4.1 Purpose & Critical Boundary
Identifies conceptual borrowing, idea duplication, and translated or heavily reworded academic claims.

> [!IMPORTANT]
> **Semantic Similarity is a Candidate Signal, Not Proof of Plagiarism.**
> High semantic similarity between two texts merely indicates they discuss the same concept or domain topic. It does not prove misconduct. AuthentiScan AI explicitly categorizes semantic similarity as an investigatory flag that requires human review and checks whether proper citations were provided.

### 4.2 Pipeline
1. **Dense Bi-Encoder Retrieval:**
   Encodes chunks using `sentence-transformers/all-MiniLM-L6-v2`. Queries ChromaDB to retrieve top-50 candidate passages with cosine similarity $\ge 0.60$.
2. **Cross-Encoder Scoring:**
   Feeds query chunk $Q$ and candidate passage $C$ jointly into `cross-encoder/ms-marco-MiniLM-L-6-v2`.
3. **Citation Cross-Check:**
   If the query passage contains a verified citation pointing to the matched source document, the match is marked as **"Properly Attributed Concept"** rather than flagged as an uncredited match.

---

## 5. Engine 4: Paraphrasing & NLI Detection Engine

### 5.1 Purpose
Identifies sophisticated structural paraphrasing, such as converting active to passive voice, changing sentence clause order, substituting domain synonyms, and restructuring arguments.

### 5.2 Natural Language Inference (NLI) Architecture
AuthentiScan AI utilizes a lightweight NLI cross-encoder (`cross-encoder/nli-deberta-v3-small` or `distilroberta-base` fine-tuned on MNLI/SNLI):
1. **Premise-Hypothesis Pair Formation:**
   - Premise ($P$): Candidate sentence from reference corpus.
   - Hypothesis ($H$): Query sentence from uploaded document.
2. **Entailment Scoring:**
   The model computes probabilities across three classes:
   $$[p_{\text{entailment}}, p_{\text{neutral}}, p_{\text{contradiction}}] = \text{Softmax}\left(\text{NLI}(P, H)\right)$$
3. **Paraphrase Verification Rule:**
   A sentence pair is classified as a **Paraphrase** if and only if:
   - Bidirectional Entailment: $p_{\text{entailment}}(P \to H) \ge 0.75$ and $p_{\text{entailment}}(H \to P) \ge 0.70$.
   - Lexical Discrepancy: Verbatim token overlap is $< 65\%$ (to distinguish it from simple exact copying).
   - Uncited: The query sentence does not cite the author of premise $P$.

---

## 6. Engine 5: AI-Writing Pattern Analysis Engine

### 6.1 Critical Engineering Ethics & Disclaimers
- **Probabilistic, Not Definitive:** No mathematical or neural model can definitively prove AI authorship. All results are delivered with confidence intervals and calibrated probabilities.
- **Fairness for Non-Native English Writers:** Non-native English academic writers frequently use simpler vocabulary, lower syntactic variation, and formulaic phrasing that can trigger false positives on crude AI detectors. AuthentiScan AI includes explicit burstiness and stylometric variance measures to prevent non-native penalties.

### 6.2 Stylometric Feature Extraction
The engine evaluates four distinct statistical features:

```mermaid
flowchart LR
    Text["Document Text"] --> PerplexityCalc["1. Perplexity (PPL)\n- DistilGPT-2 Token Log-Probabilities\n- Mean & Median Evaluation"]
    Text --> BurstinessCalc["2. Perplexity Burstiness\n- Sentence-to-Sentence PPL Variance\n- Human writing spikes; AI is flat"]
    Text --> GLTRCalc["3. GLTR Rank Distribution\n- % Tokens in Top-10, Top-100, Top-1000\n- High top-10 concentration indicates LLM"]
    Text --> StylometryCalc["4. Syntactic Stylometry\n- Simpson's D Vocabulary Richness\n- Sentence Length Standard Deviation\n- Function Word Distribution"]

    PerplexityCalc --> Calibrator["Bayesian Ensemble & Logistic Calibrator"]
    BurstinessCalc --> Calibrator
    GLTRCalc --> Calibrator
    StylometryCalc --> Calibrator

    Calibrator --> Output["Probabilistic Classification\n+ Confidence Interval [Low, High]\n+ Sentence-Level Perplexity Heatmap"]
```

1. **Perplexity (PPL):**
   Calculates the exponentiated average negative log-likelihood of token sequence $W = (w_1, \dots, w_N)$ under a lightweight autoregressive language model (`distilgpt2`):
   $$\text{PPL}(W) = \exp\left(-\frac{1}{N} \sum_{i=1}^N \log P(w_i \mid w_1, \dots, w_{i-1})\right)$$
   - AI-generated text typically exhibits consistently low perplexity (e.g., $\text{PPL} \in [15, 35]$).
   - Human academic writing exhibits wide perplexity swings ($\text{PPL} \in [30, 250+]$).
2. **Burstiness (Variance of Perplexity across Sentences):**
   Burstiness measures the standard deviation and coefficient of variation of sentence-level perplexities:
   $$\text{Burstiness} = \frac{\sigma(\text{PPL}_s)}{\mu(\text{PPL}_s)}$$
   - Human writers fluctuate between short punchy sentences and complex parenthetical clauses (high burstiness).
   - LLMs generate predictable, uniform sentences with uniform perplexity (low burstiness).
3. **GLTR (Giant Language Model Test Room) Rank Distribution:**
   For each token $w_i$, we determine its rank $R_i$ in the model's vocabulary sorted by predicted probability:
   - Green: $R_i \le 10$
   - Yellow: $10 < R_i \le 100$
   - Red: $100 < R_i \le 1000$
   - Purple: $R_i > 1000$
   If $> 80\%$ of tokens fall into the Top-10 rank without intentional technical repetition, it indicates high model predictability.
4. **Sentence Length Invariance:**
   Computes the variance of sentence word counts. AI writing clusters closely around $18 \text{ to } 24 \text{ words}$ with minimal standard deviation.

---

## 7. Engine 6: Citation & Reference Verification Engine

### 7.1 Purpose
Detects fabricated "ghost citations", unreferenced in-text claims, mismatched bibliographies, and misattributed findings.

### 7.2 Multi-Step Verification Pipeline
1. **Citation Marker Extraction:**
   Identifies in-text citations using regex AST patterns for standard styles:
   - Bracketed / Numeric: `[1]`, `[12, 14-16]` (IEEE, ACM, Nature)
   - Author-Year: `(Smith & Jones, 2021)`, `(Vaswani et al., 2017)` (APA, Harvard)
   - Superscript citations: `^1`, `^2-4` (AMA, Vancouver)
2. **Bibliography AST Parsing:**
   Isolates the document's "References" or "Bibliography" section. Parses each entry into structured fields:
   `{title, authors, year, journal/conference, doi, volume, pages}`.
3. **Internal Consistency Verification:**
   - **Orphan Citations:** In-text markers that have no corresponding entry in the References list.
   - **Dangling References:** Works listed in the bibliography that are never cited in the body text.
4. **External Grounding & Ghost Citation Detection:**
   - Resolves DOIs and titles against Crossref, OpenAlex, and PubMed public metadata APIs (when network connectivity is enabled) or local reference corpus.
   - Flags non-existent papers, impossible journal volumes, or hallucinated author combinations.
5. **Passage Grounding Verification:**
   When the cited paper exists in the local corpus or open-access repository, the engine performs cross-encoder passage verification between the citing sentence and the cited paper’s abstract/conclusion to verify that the cited paper actually supports the asserted claim.

---

## 8. Evidence Ledger & Aggregation Logic

### 8.1 Evidence-Based Reporting
AuthentiScan AI rejects arbitrary black-box scoring. Every flagged element in the final report is backed by an **Evidence Ledger Entry**:

```json
{
  "match_id": "m_8f2910a",
  "engine": "exact_matching",
  "query_span": {
    "char_start": 1420,
    "char_end": 1585,
    "text": "Deep residual learning frameworks ease the training of networks that are substantially deeper than those used previously.",
    "page": 2
  },
  "source": {
    "source_id": "ref_he2016deep",
    "title": "Deep Residual Learning for Image Recognition",
    "authors": "He, K., Zhang, X., Ren, S., & Sun, J.",
    "year": 2016,
    "source_char_start": 320,
    "source_char_end": 485,
    "matched_text": "Deep residual learning frameworks ease the training of networks that are substantially deeper than those used previously."
  },
  "metrics": {
    "verbatim_character_length": 165,
    "similarity_score": 1.0000,
    "is_cited_in_text": false
  }
}
```

### 8.2 Composite Integrity Report
The final report presents clear, unbundled metrics:
- **Exact Verbatim Overlap:** $\frac{\sum \text{verbatim matched characters}}{\text{total document characters}} \times 100\%$
- **Paraphrase / Semantic Overlap:** $\frac{\sum \text{paraphrased characters without citation}}{\text{total document characters}} \times 100\%$
- **AI Stylometric Index:** Probabilistic evaluation with calibrated confidence intervals (e.g., $18\% \pm 5\%$ probability of machine generation, classified as `Likely Human-Authored`).
- **Citation Health Score:** Percentage of verified in-text citations successfully resolved to valid references.
