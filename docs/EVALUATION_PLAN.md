# AuthentiScan AI — Evaluation Plan, Benchmarks & Metrics (Phase 0.1 Corrected)

## 1. Evaluation Methodology & Ground-Truth Benchmarks

To ensure rigorous scientific validity, AuthentiScan AI defines formal evaluation procedures and benchmark datasets before making empirical performance assertions.

```mermaid
flowchart TD
    BenchData["Ground-Truth Benchmark Corpora"]
    
    BenchData --> D1["1. Plagiarism & Verbatim Corpora\n(PAN-PC-11, Webis-CPC)"]
    BenchData --> D2["2. Paraphrase Calibration Sets\n(MRPC, PAWS-Wiki, MNLI)"]
    BenchData --> D3["3. AI-Writing & Non-Native Corpora\n(TuringBench, MGTBench, TOEFL11)"]
    BenchData --> D4["4. Academic Citation Integrity Sets\n(PubMed Central + Injected Synthetic Errors)"]

    D1 --> TestPlag["Plagiarism & Exact Evaluator\n- Plagdet Score & Boundary Granularity\n- Hash Collision Rate & Offset Accuracy"]
    D2 --> TestPara["Paraphrase Calibration Suite\n- Multi-Signal ROC-AUC & F1\n- Bidirectional NLI vs PAWS Swapping"]
    D3 --> TestAI["AI Stylometry Experimental Suite\n- Human vs LLM Distribution Overlap\n- Non-Native English False-Positive Profile\n- Calibration Error & Anomaly Spreads"]
    D4 --> TestCite["Citation Evaluator\n- Marker Extraction Recall\n- Reference Linking Accuracy\n- Ghost Citation Detection F1"]
```

---

## 2. Benchmark Corpora by Engine

### 2.1 Exact & Lexical Matching (Engine 1 & Engine 2)
- **Primary Benchmark:** PAN Plagiarism Corpus (Webis-CPC-11 & PAN-PC-11).
- **Evaluation Procedures:**
  1. **Fingerprint Hash Collision Evaluation:** Measure false-positive candidate trigger rates across 100,000 random non-overlapping n-grams to determine optimal $k$-gram ($k=25$) and window ($w=15$) parameters.
  2. **Original Text Verification Test:** Verify that 100% of candidate collisions are checked against raw source text before being declared a match.
  3. **Offset Fidelity Evaluation:** Test whether the recovered raw character span `[raw_start, raw_end]` exactly matches the injected verbatim span in raw PDFs and DOCX files.
  4. **Whitespace Consistency Test:** Verify that variations in tabs, double-spaces, and line breaks in the query document do not break exact match detection after normalization.

### 2.2 Paraphrasing & NLI Calibration (Engine 4)
- **Calibration Datasets:**
  - **Microsoft Research Paraphrase Corpus (MRPC):** 5,800 sentence pairs extracted from news sources with human-labeled semantic equivalence.
  - **PAWS (Paraphrase Adversaries from Word Scrambling):** 108,000 sentence pairs designed to challenge naive bag-of-words models by swapping words while reversing semantic meaning (e.g., *"Flights from New York to Florida"* vs *"Flights from Florida to New York"*).
- **Evaluation Procedures:**
  1. Clarify that NLI alone is directional entailment ($P \implies H$), not mutual paraphrase equivalence.
  2. Optimize threshold cutoffs on validation splits for:
     - Minimum dense semantic similarity ($S_{\text{cosine}}$)
     - Lexical overlap window ($J_{\text{min}} \le \text{Jaccard} \le J_{\text{max}}$)
     - Bidirectional NLI entailment scores ($\min(p_{P \to H}, p_{H \to P})$)
  3. Measure ROC-AUC and F1-score across both MRPC (semantic equivalence) and PAWS (adversarial word swapping).

### 2.3 AI-Writing Stylometry (Engine 5 — Experimental Signals)
- **Corpora:**
  - **TuringBench & MGTBench:** 20,000+ texts spanning human-written academic prose (arXiv, IEEE, PubMed) versus LLM generations (GPT-4, Claude 3.5, Llama 3 70B, Mistral).
  - **ETS TOEFL11 Corpus (Critical Non-Native English Benchmark):** 11,000 essays written by non-native English speakers across 11 native language backgrounds.
- **Evaluation Procedures:**
  1. **Distributional Overlap Analysis:** Plot probability density functions of perplexity and burstiness across human academic writers versus LLMs to quantify overlapping linguistic zones.
  2. **Non-Native Writer False-Positive Analysis:** Specifically measure the rate at which human non-native English writers (TOEFL11) produce low perplexity and low burstiness metrics. No target accuracy or false-positive rate is claimed without empirical data.
  3. **Length Sensitivity Analysis:** Measure signal decay on short texts ($< 100$ words, $100\text{--}250$ words, $> 500$ words).

### 2.4 Citation & Reference Verification (Engine 6)
- **Corpus:** 1,000 open-access PubMed Central (PMC-OA) articles + 200 synthetic evaluation manuscripts with injected ghost citations (hallucinated DOIs, fake author-year combinations, unreferenced claims).
- **Evaluation Procedures:**
  1. Measure in-text marker extraction recall across IEEE `[1]`, APA `(Smith, 2020)`, and superscript formats.
  2. Measure bibliography entry parsing accuracy and matching precision.
  3. Measure precision and recall of ghost citation detection against synthetic hallucination test sets.

---

## 3. Quantitative Evaluation Metrics

### 3.1 Plagiarism Detection: Official PAN Plagdet Metric
Standard precision and recall do not account for boundary fragmentation. AuthentiScan AI evaluates plagiarism using the official PAN Plagdet metric:

$$\text{Plagdet} = \frac{F_1}{\log_2(1 + \text{Granularity})}$$

Where:
- $\text{Precision } (P) = \frac{|\text{Detected Spans} \cap \text{Ground-Truth Spans}|}{|\text{Detected Spans}|}$
- $\text{Recall } (R) = \frac{|\text{Detected Spans} \cap \text{Ground-Truth Spans}|}{|\text{Ground-Truth Spans}|}$
- $F_1 = \frac{2 \cdot P \cdot R}{P + R}$
- $\text{Granularity } (G) \ge 1.0$: Penalizes systems that fragment a single contiguous copied block into multiple small highlights.

### 3.2 AI Stylometry: Calibration & False Positive Metrics
- **Expected Calibration Error (ECE):**
  Evaluates whether the predicted confidence matches empirical observation across probability bins $B_m$:
  $$\text{ECE} = \sum_{m=1}^{M} \frac{|B_m|}{N} \left| \text{acc}(B_m) - \text{conf}(B_m) \right|$$
- **Brier Score:**
  Measures mean squared error of probability forecasts:
  $$\text{Brier} = \frac{1}{N} \sum_{i=1}^N (p_i - y_i)^2$$
- **False Positive Profile on Non-Native Writers:**
  Measures empirical false-positive frequency on the TOEFL11 corpus across various threshold configurations to determine the operational uncertainty zone.

---

## 4. Adversarial & Edge Case Test Matrix

| Category | Test Vector | Expected System Behavior |
| :--- | :--- | :--- |
| **Homoglyph Injection** | `"Th\u0435 r\u0435sults d\u0435monstr\u0430t\u0435"` | Flags mixed-script suspicious tokens in report; preserves raw text in $S_{\text{raw}}$; normalized projection enables exact match detection. |
| **Zero-Width Evasion** | `"Machine\u200BLearning\u200BModel"` | Stripped from $S_{\text{norm}}$ with offset tracking; Winnowing hash detects match; raw text retained verbatim. |
| **Hash Collision Simulation** | Injected synthetic 64-bit hash collision | Original Text Verification retrieves candidate chunk text, performs substring comparison, detects mismatch, and discards false match. |
| **Word-Scrambled Adversary** | PAWS sentence pair with inverted subject/object | Semantic search retrieves candidate; bidirectional NLI detects asymmetric entailment; rejected as a valid paraphrase. |
| **Short Text Analysis** | Abstract of $< 100$ words | AI engine flags `status: "insufficient_text"`; refuses to compute or display a statistical AI probability. |
| **Non-Native Formulaic Text** | TOEFL essay with repetitive transitional phrases | Perplexity evaluated; stylometric uncertainty indicator flagged; displayed with explicit confidence interval. |
| **Two-Column Academic PDF** | IEEE two-column paper with formulas and footnotes | Column-aware layout sorter reads column 1 top-to-bottom, then column 2. No cross-column sentence fragmentation. |
