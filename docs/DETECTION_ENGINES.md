# AuthentiScan AI — Detection Engines Technical Specification (Phase 0.1 Corrected)

## 1. Multi-Engine Architecture Overview

AuthentiScan AI relies on a decoupled, multi-engine verification pipeline. Rather than delivering a single opaque percentage, the system evaluates documents across distinct linguistic, statistical, and relational dimensions:

```mermaid
flowchart TD
    DocIn["Parsed Document Stream\n(Raw + Normalized)"] --> PreSplit["Preprocessing & Offset Coordinate Alignment"]
    
    PreSplit --> Eng1["Engine 1: Exact Match Engine\n- Winnowing Fingerprints\n- Original Text Verification\n- Hash Collision Resolution"]
    PreSplit --> Eng2["Engine 2: Lexical Similarity Engine\n- BM25 Token Matching\n- N-Gram Jaccard Index\n- Damerau-Levenshtein Edit Distance"]
    PreSplit --> Eng3["Engine 3: Semantic Similarity (RAG)\n- Dense Vector Embedding Search\n- Cross-Encoder Re-scoring\n- Conceptual Borrowing Indicator"]
    PreSplit --> Eng4["Engine 4: Combined Paraphrase Engine\n- Multi-Signal Candidate Ensemble\n- Lexical Overlap Window\n- Calibrated NLI Bidirectional Verification"]
    PreSplit --> Eng5["Engine 5: AI Stylometry Engine (Experimental)\n- Token Perplexity Distributions\n- Perplexity Burstiness Variance\n- GLTR Token Rank Probabilities\n- Non-Native Writing Anomaly Analysis"]
    PreSplit --> Eng6["Engine 6: Citation Verification Engine\n- Citation Marker AST Parser\n- In-Text to Bibliography Linker\n- Source Passage Grounding Check"]

    Eng1 --> Aggregator["Evidence-Based Aggregator & Ledger"]
    Eng2 --> Aggregator
    Eng3 --> Aggregator
    Eng4 --> Aggregator
    Eng5 --> Aggregator
    Eng6 --> Aggregator

    Aggregator --> Report["Interactive Evidence Report\n- Real Measured Similarity Metrics (No Dithering)\n- Character Offset Visual Diffs\n- Probabilistic Stylometric Curves\n- Citation Integrity Graph\n- Zero-Fabrication Audit Ledger"]
```

---

## 2. Engine 1: Exact Match Engine

### 2.1 Purpose & Algorithmic Limits
Identifies verbatim copy-pasting, including copied blocks that have been inserted into novel paragraphs or slightly reordered across sections. 

> [!NOTE]
> **Collision Handling & Verification:** No fingerprint hashing scheme provides guaranteed attribution on its own. Hash collisions and accidental matches across common academic idioms can occur. AuthentiScan AI treats fingerprint hits strictly as **candidate triggers** that require verification against original text.

### 2.2 Formulation & Pipeline
1. **Winnowing Algorithm (Schleimer et al.):**
   - Normalize query text: strip non-alphanumeric characters, lowercase, normalize whitespace.
   - Extract character $k$-grams ($k = 25$).
   - Compute hash $h_i = \text{Hash}(c_i \dots c_{i+k-1})$ using rolling Rabin-Karp polynomial hashing:
     $$H(c_1 \dots c_k) = \sum_{j=1}^k c_j \cdot b^{k-j} \pmod M$$
   - Using a sliding window size $w = 15$, record the minimum hash in every window.
2. **Original Text Verification & Collision Resolution:**
   - When a fingerprint collision is discovered in the database, the engine does **not** immediately declare a match.
   - The engine retrieves the raw source text corresponding to the candidate chunk and performs an exact substring comparison against the raw query text.
   - If the text does not match character-for-character, the collision is discarded.
3. **Span Expansion via Longest Common Subsequence (LCS):**
   - Verified matches are expanded outward to identify the maximal contiguous verbatim span.
   - The verified normalized span is mapped back to original raw document coordinates via `OffsetMapper`.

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
3. **Consistent Whitespace & Tokenization:**
   Tokens are derived from normalized whitespace representations while character coordinates remain tied to raw document text.

---

## 4. Engine 3: Semantic Similarity Engine (RAG)

### 4.1 Purpose & Critical Boundary
Identifies conceptual borrowing, idea duplication, and translated or heavily reworded academic claims.

> [!IMPORTANT]
> **Semantic Similarity is a Candidate Signal, Not Proof of Plagiarism.**
> High semantic similarity between two texts merely indicates they discuss the same concept or domain topic. It does not prove misconduct. AuthentiScan AI categorizes semantic similarity as an investigatory flag that requires human review and checks whether proper citations were provided.

### 4.2 Pipeline
1. **Dense Bi-Encoder Retrieval:**
   Encodes chunks using `sentence-transformers/all-MiniLM-L6-v2`. Queries ChromaDB to retrieve top-50 candidate passages with cosine similarity $\ge 0.60$.
2. **Post-Retrieval Ownership Validation:**
   Every retrieved vector ID is validated against PostgreSQL to guarantee the requesting tenant has lawful access to that corpus document.
3. **Cross-Encoder Scoring:**
   Feeds query chunk $Q$ and candidate passage $C$ jointly into `cross-encoder/ms-marco-MiniLM-L-6-v2` with full cross-attention.
4. **Citation Cross-Check:**
   If the query passage contains a verified citation pointing to the matched source document, the match is marked as **"Properly Attributed Concept"** rather than flagged as an uncredited match.

---

## 5. Engine 4: Combined Paraphrase Detection Engine

### 5.1 Clarification on Natural Language Inference (NLI)
> [!IMPORTANT]
> **NLI is NOT inherently a paraphrase classifier.**
> Natural Language Inference (NLI) measures asymmetric directional entailment: whether a premise strictly necessitates a hypothesis ($P \implies H$). For example:
> - Premise: *"The laboratory synthesized 50 grams of graphene oxide under high temperature."*
> - Hypothesis: *"The researchers produced graphene oxide."*
> 
> Here, $P$ entails $H$ ($p_{\text{entailment}} \approx 0.98$), but $H$ does not entail $P$. This is an asymmetric subsumption or summary, **not a bidirectional semantic paraphrase**. 

### 5.2 Multi-Signal Paraphrase Verification Architecture
To avoid false positives, paraphrase detection uses an ensemble combining semantic retrieval, lexical constraints, and bidirectional NLI:

```mermaid
flowchart TD
    Pair["Candidate Sentence Pair (Premise P, Hypothesis H)"] --> Step1["1. Semantic Similarity Check\n(Cosine Vector Similarity >= 0.70)"]
    Step1 --> Step2["2. Lexical Overlap Window\n(Jaccard Index between 0.25 and 0.75)"]
    Step2 --> Step3["3. Bidirectional NLI Entailment\nEvaluate NLI(P -> H) AND NLI(H -> P)"]
    Step3 --> Step4["4. Empirical Threshold Calibration\n(Thresholds Calibrated on MRPC & PAWS)"]
    Step4 --> Decision{"Both Entailments >= Threshold\nAND Lexical Overlap in Window?"}
    Decision -->|Yes| Paraphrase["Flagged as Potential Paraphrase"]
    Decision -->|No| Reject["Rejected (Not a Paraphrase)"]
```

1. **Semantic Candidate Retrieval:** Candidate pairs are first retrieved via dense embeddings.
2. **Lexical Overlap Constraint:** Verbatim token overlap must be bounded ($25\% \le \text{overlap} \le 75\%$). Overlap $> 75\%$ is classified as Lexical/Exact plagiarism; overlap $< 25\%$ requires exceptionally high semantic proof.
3. **Bidirectional NLI Scoring:** Evaluates both forward entailment $P \to H$ and reverse entailment $H \to P$ using `cross-encoder/nli-deberta-v3-small`:
   $$\text{Paraphrase Score} = \min\left(p_{\text{entailment}}(P \to H), p_{\text{entailment}}(H \to P)\right)$$
4. **Empirical Threshold Calibration:** Thresholds are empirically calibrated on MRPC and PAWS validation sets rather than relying on unverified assumptions.

---

## 6. Engine 5: AI-Writing Pattern Analysis Engine (Experimental)

### 6.1 Critical Engineering Limitations & Disclaimers
- **Experimental Signal Only:** Perplexity, burstiness, and GLTR rank distributions are **experimental statistical indicators**, not reliable proof of AI authorship.
- **No Claims of Reliable Authorship Determination:** Large language models and human writers exhibit significant linguistic overlap. Highly structured academic writing, standard scientific methodologies, and formulaic literature reviews often generate low perplexity and low burstiness naturally.
- **No Unsubstantiated Performance Claims:** AuthentiScan AI makes no claims of a guaranteed accuracy percentage or guaranteed false-positive rate. All performance characteristics must be derived from experimental validation on labeled corpora.

### 6.2 Evaluated Statistical Signals
The engine evaluates four distinct statistical features:

1. **Perplexity (PPL):**
   Calculates exponentiated average negative log-likelihood of token sequence $W = (w_1, \dots, w_N)$ under a lightweight language model (`distilgpt2`):
   $$\text{PPL}(W) = \exp\left(-\frac{1}{N} \sum_{i=1}^N \log P(w_i \mid w_1, \dots, w_{i-1})\right)$$
2. **Burstiness (Sentence-Level Perplexity Variance):**
   Measures the coefficient of variation of sentence-level perplexities:
   $$\text{Burstiness} = \frac{\sigma(\text{PPL}_s)}{\mu(\text{PPL}_s)}$$
3. **GLTR Rank Distribution:**
   Calculates the proportion of tokens falling into Top-10, Top-100, Top-1000, and tail probability bins under the model vocabulary.
4. **Non-Native English Writer False-Positive Analysis:**
   - Non-native English academic writers (ESL/EFL) frequently exhibit reduced vocabulary variance, reliance on repetitive transitional phrases, and uniform sentence lengths.
   - Uncalibrated statistical detectors disproportionately flag non-native writers as "AI-generated."
   - AuthentiScan AI includes explicit non-native writing evaluation protocols (using the TOEFL11 corpus) and flags high uncertainty whenever stylometric signals diverge from vocabulary diversity indicators.
   - For short texts ($< 100$ words), the engine automatically returns `status: "insufficient_text"` and refuses to output a statistical score.

---

## 7. Engine 6: Citation & Reference Verification Engine

### 7.1 Purpose
Detects fabricated "ghost citations", unreferenced in-text claims, mismatched bibliographies, and misattributed findings.

### 7.2 Multi-Step Verification Pipeline
1. **Citation Marker Extraction:** Regex AST identifies bracketed `[1]`, author-year `(Smith & Jones, 2021)`, and superscript forms.
2. **Bibliography AST Parsing:** Extracts and parses bibliography entries into structured metadata (`{title, authors, year, journal, doi}`).
3. **Internal Consistency Verification:** Flags orphan in-text markers (no bibliography entry) and dangling references (bibliography items never cited).
4. **External Grounding & Ghost Citation Detection:**
   - Validates DOIs and titles against Crossref, OpenAlex, and PubMed metadata APIs (or local reference indices).
   - Flags non-existent papers, impossible publication years, or hallucinated author combinations.
5. **Passage Grounding Verification:** Cross-checks cited statements against abstract text in the local or open-access corpus to verify claim support.

---

## 8. Evidence Ledger & Aggregation Logic

### 8.1 Real Measurements Guarantee (No Score Dithering)
AuthentiScan AI rejects score dithering or artificial perturbation of detection outputs. Every score displayed in the user interface reflects **actual mathematical measurements**:
- Exact match length is the exact count of verified verbatim characters divided by total document characters.
- Lexical similarity reflects measured Jaccard and edit distance coefficients.
- AI stylometry displays empirical perplexity, burstiness, and rank distributions alongside clear experimental confidence intervals.
- Protection against detector reverse-engineering is handled strictly through security controls (rate limiting, authentication, audit logging), never by modifying mathematical results.
