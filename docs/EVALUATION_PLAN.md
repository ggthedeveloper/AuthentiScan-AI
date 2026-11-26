# AuthentiScan AI — Evaluation Plan, Benchmarks & Metrics

## 1. Evaluation Methodology & Ground-Truth Benchmarks

To ensure high empirical accuracy and prevent subjective or fabricated results, AuthentiScan AI requires comprehensive benchmarking across standardized corpora for each engine.

```mermaid
flowchart TD
    BenchData["Ground-Truth Benchmark Corpora"]
    
    BenchData --> D1["1. PAN Plagiarism Corpus\n(PAN-PC-11, Webis-CPC)"]
    BenchData --> D2["2. Paraphrase & NLI Datasets\n(MRPC, PAWS-Wiki, MNLI)"]
    BenchData --> D3["3. AI-Writing & Non-Native Corpora\n(MGTBench, TuringBench, TOEFL11)"]
    BenchData --> D4["4. Academic Citation Integrity Corpus\n(PubMed Central + Injected Ghost Citations)"]

    D1 --> TestPlag["Plagiarism & Lexical Evaluator\n- Plagdet Score\n- Precision & Recall\n- Boundary Granularity"]
    D2 --> TestPara["Paraphrase Evaluator\n- ROC-AUC & F1-Score\n- Adversarial Word Swap Resistance"]
    D3 --> TestAI["AI Stylometry Evaluator\n- Expected Calibration Error (ECE)\n- Brier Score\n- Non-Native False Positive Rate (FPR)"]
    D4 --> TestCite["Citation Evaluator\n- Extraction Recall\n- Reference Linking Accuracy\n- Ghost Citation Detection F1"]
```

---

## 2. Benchmark Corpora by Engine

### 2.1 Plagiarism & Lexical Retrieval (Engine 1 & Engine 2)
- **Primary Benchmark:** PAN Plagiarism Corpus (Webis-CPC-11 & PAN-PC-11).
- **Dataset Properties:** Thousands of documents with annotated exact copy-paste passages, randomized word replacements, and structural transposition.
- **Synthetic Academic Evaluation Suite:** 500 computer science and physics arXiv papers with controlled insertions:
  - Verbatim copies ($10 \text{ to } 200 \text{ words}$).
  - Synonym-substituted text ($15\% \text{ to } 40\%$ word replacements).
  - Shuffled clause structures.

### 2.2 Paraphrasing & NLI (Engine 4)
- **Microsoft Research Paraphrase Corpus (MRPC):** 5,800 sentence pairs extracted from news sources with human-labeled semantic equivalence.
- **PAWS (Paraphrase Adversaries from Word Scrambling):** 108,000 sentence pairs designed to challenge naive lexical bag-of-words models by swapping words while changing semantic meaning (e.g., "Flights from New York to Florida" vs "Flights from Florida to New York").

### 2.3 AI-Writing Pattern Analysis (Engine 5)
- **TuringBench & MGTBench:** 20,000+ texts spanning human-written academic prose (arXiv, IEEE, PubMed) versus LLM generations (GPT-4, Claude 3.5, Llama 3 70B, Mistral).
- **ETS TOEFL11 Corpus (Critical Fairness Benchmark):** 11,000 essays written by non-native English speakers across 11 native language backgrounds. Used specifically to ensure that simpler vocabulary or non-standard syntax is not falsely classified as AI-generated.

### 2.4 Citation & Reference Verification (Engine 6)
- **PubMed Central Open Access (PMC-OA) Benchmark:** 1,000 open-access biomedical papers with known citation maps.
- **Synthetic Hallucination Injection Set:** 200 papers injected with:
  - 100 fictitious references (LLM-hallucinated authors, titles, DOIs).
  - 100 mismatched citations (in-text citation points to a valid paper, but the cited paper does not mention the claimed finding).

---

## 3. Quantitative Evaluation Metrics

### 3.1 Plagiarism Detection: PAN Plagdet Metric
Standard precision and recall do not account for boundary fragmentation. AuthentiScan AI adopts the official PAN Plagdet score:

$$\text{Plagdet} = \frac{F_1}{\log_2(1 + \text{Granularity})}$$

Where:
- $\text{Precision } (P) = \frac{|\text{Detected Spans} \cap \text{Ground-Truth Spans}|}{|\text{Detected Spans}|}$
- $\text{Recall } (R) = \frac{|\text{Detected Spans} \cap \text{Ground-Truth Spans}|}{|\text{Ground-Truth Spans}|}$
- $F_1 = \frac{2 \cdot P \cdot R}{P + R}$
- $\text{Granularity } (G) \ge 1.0$: Measures whether a single contiguous plagiarized section was fragmented into multiple small flags. An ideal system achieves $G = 1.0$.

### 3.2 AI Stylometry: Calibration & Non-Native FPR
- **Expected Calibration Error (ECE):**
  Measures whether the predicted probability reflects true empirical frequency across 10 probability bins $B_m$:
  $$\text{ECE} = \sum_{m=1}^{10} \frac{|B_m|}{N} \left| \text{acc}(B_m) - \text{conf}(B_m) \right|$$
  Target: $\text{ECE} < 0.08$.
- **False Positive Rate at 95% Recall (FPR@95):**
  The false positive rate on human academic texts when the classification threshold is set to catch 95% of AI texts.
- **Non-Native Writer False Positive Cap:**
  Strict requirement: False positive rate on the TOEFL11 corpus must remain $\le 5.0\%$. If a model flags non-native writers at higher rates, the burstiness variance weighting is automatically increased.

### 3.3 Citation Verification Metrics
- **Marker Extraction Recall:** $\ge 98.0\%$ across numeric (`[1]`), author-year (`(Smith, 2020)`), and superscript formats.
- **In-Text to Bibliography Linking Precision:** $\ge 99.0\%$.
- **Ghost Citation Detection Precision:** $\ge 95.0\%$.

---

## 4. Adversarial & Edge Case Test Matrix

| Category | Attack / Edge Case | Test Vector | Expected System Behavior |
| :--- | :--- | :--- | :--- |
| **Homoglyph Injection** | Replacing ASCII characters with Cyrillic lookalikes | `"Th\u0435 r\u0435sults d\u0435monstr\u0430t\u0435"` | Sanitizer converts Cyrillic to Latin NFKC; logs `Anti-Tamper Warning`; exact match succeeds. |
| **Zero-Width Evasion** | Inserting `\u200B` between every token | `"Machine\u200BLearning\u200BModel"` | Stripped during sanitization; Winnowing hash detects 100% match. |
| **Font Concealment** | White-on-white text or 0.1pt font in PDF | Font color `#FFFFFF` or size `0.5pt` | PDF parser flags hidden text block; generates security alert in report. |
| **Short Text Analysis** | Submitting abstract of $< 100$ words | 60-word submission | AI engine returns `status: "insufficient_text"`; refuses to output a statistical AI probability. |
| **Mathematical Formulas** | Heavy LaTeX syntax ($E=mc^2$, matrices) | Dense equation blocks | Chunker isolates equation delimiters; prevents false plagiarism flags on standard equations. |
| **Two-Column Academic PDF** | Reading across column borders | Two-column IEEE paper | Column-aware block sorter reads column 1 top-to-bottom, then column 2. No scrambled sentences. |
