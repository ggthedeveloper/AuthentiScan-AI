# AuthentiScan AI — Project Overview

## 1. Executive Summary & Vision

**AuthentiScan AI** is an enterprise-grade, open-architecture academic integrity, document verification, and writing enhancement platform. Built to serve educational institutions, research publishers, legal document reviewers, and students, AuthentiScan AI bridges the gap between commercial, opaque "black-box" plagiarism checkers and the modern demands of verifiable, multi-modal linguistic analysis.

Modern academic integrity challenges have evolved beyond simple verbatim copy-pasting. The proliferation of large language models (LLMs), automated paraphrasing spinners, machine-assisted ghostwriting, and citation hallucination necessitates a multi-engine verification paradigm. AuthentiScan AI replaces arbitrary, unexplainable "percentage scores" with an **evidence-based ledger**: every highlighted match, every similarity score, and every citation critique is tied directly to verifiable source passages, mathematical metrics, and transparent linguistic features.

---

## 2. Core Objectives

1. **Deterministic Plagiarism Verification:** Detect exact, lexical, and structural overlap with granular character-level attribution to verified repository passages.
2. **Context-Aware Semantic Retrieval (RAG):** Identify conceptual paraphrasing, ideas borrowed without credit, and translated or restructured prose using dense vector embeddings and cross-encoder reranking.
3. **Probabilistic AI-Writing Pattern Analysis:** Analyze statistical stylometric indicators (perplexity distributions, burstiness variance, vocabulary entropy, and syntactic dispersion) while explicitly communicating the probabilistic, non-definitive nature of AI detection.
4. **Rigorous Citation & Reference Validation:** Verify in-text citations against reference bibliographies, validate source passages, and detect "ghost citations" (hallucinated references).
5. **Explainable Reporting:** Provide interactive visual diffing, side-by-side passage comparisons, and full audit trails rather than opaque single-number summaries.
6. **Ethical Writing Assistance (HumanWrite):** Offer an integrated writing improvement module that enhances clarity, conciseness, and academic tone while preserving citations and technical terminology—strictly without acting as an "AI bypass" or obfuscation tool.
7. **Privacy-Preserving Architecture:** Enforce multi-tenant data isolation, zero unauthorized cloud document retention, and transparent compliance with copyright and fair use boundaries.

---

## 3. Scope Boundaries & Legal/Corpus Disclaimers

### 3.1 What AuthentiScan AI Is
- A locally deployable and enterprise-hostable verification suite.
- A multi-engine analyzer capable of scanning against an organization’s indexed repository, open-access academic corpuses (e.g., arXiv, PubMed Central, OpenAlex), and user-provided reference libraries.
- An explainable research and educational tool providing auditable evidence for academic reviewers and authors.

### 3.2 What AuthentiScan AI Is Not (Explicit Boundaries)
- **Not a Turnitin Clone with Universal Web Access:** Proprietary commercial services like Turnitin maintain private global student paper repositories aggregated over decades. AuthentiScan AI does **not** claim to possess or search this proprietary closed database. All detections are limited strictly to:
  1. The organization's indexed local repository.
  2. Publicly accessible, lawful open-access academic datasets.
  3. Reference documents explicitly uploaded by the user or institution.
- **Not a "Definitive AI Judge":** AI text generators and human writers exhibit overlapping linguistic distributions. AuthentiScan AI explicitly avoids labeling any document as "100% AI-generated" or "Definitively Cheating." All AI-writing evaluations are delivered as probabilistic anomaly signals with explicit confidence bounds and calibration indicators.
- **Not an AI Detection Bypass Tool:** The HumanWrite module explicitly disclaims AI detection bypassing. It refuses requests aimed at disguising authorship, evading institutional detection, or introducing adversarial perturbations to fool statistical filters.

---

## 4. Multi-Engine Verification Paradigm

AuthentiScan AI rejects the monolithic score approach. Instead, document analysis is executed across five specialized, decoupled engines, followed by evidence aggregation:

| Engine | Primary Method | Input Scope | Output Signal |
| :--- | :--- | :--- | :--- |
| **1. Exact Match Engine** | Winnowing Fingerprinting & Rabin-Karp | Verbatim n-grams (k=20-50 tokens) | Deterministic 100% verbatim overlap spans with exact offsets |
| **2. Lexical Similarity Engine** | BM25 + Jaccard & Damerau-Levenshtein | Normalized token sequences | Lexical overlap, synonym substitutions, and word rearrangement |
| **3. Semantic Similarity (RAG)** | Dense Bi-Encoder Embeddings + Cross-Encoder | Chunk-level passages (150–250 words) | Conceptual similarity, topic borrowing, and deep paraphrasing |
| **4. Paraphrase & NLI Engine** | DeBERTa-v3 Natural Language Inference | Paired candidate sentences | Directional entailment, semantic equivalence, and structural rephrasing |
| **5. AI-Writing Stylometry Engine** | Perplexity, Burstiness, Entropy, Rank (GLTR) | Sentence-level and document-level text | Probabilistic curve, burstiness index, and stylometric profile |
| **6. Citation & Reference Engine** | Regex/Citation AST + Passage Cross-Checking | In-text citations & References section | In-text citation linkage, bibliography validity, and ghost citation flags |

---

## 5. Target User Personas

### 5.1 Faculty & Academic Educators
- **Needs:** Fast, auditable integrity reports for student submissions; clear distinction between verbatim plagiarism, poor paraphrasing, and uncited sources; side-by-side view with source documents.
- **Pain Points:** False positives on standard academic boilerplate, false AI accusations damaging student-educator trust, opaque percentage scores that cannot be defended in academic conduct hearings.

### 5.2 Research Journals & Peer Reviewers
- **Needs:** Deep semantic overlap detection against preprints and open repositories; verification that cited papers actually support stated claims; detection of duplicate publication or self-plagiarism.
- **Pain Points:** Hallucinated citations in peer review manuscripts, subtle paraphrasing of competitor lab findings, missing references.

### 5.3 Students & Scholarly Authors
- **Needs:** Pre-submission checks to ensure proper quotation attribution, citation consistency, and grammar/clarity enhancement (via HumanWrite) without altering scholarly voice.
- **Pain Points:** Fear of accidental plagiarism, fear of false AI flags caused by non-native English fluency, need to format citations across APA, IEEE, MLA, and Chicago styles.

### 5.4 Institutional Administrators & IT Directors
- **Needs:** On-premise or sovereign private cloud deployment; multi-tenant isolation; zero data leakage of sensitive research or unpublished patents; compliance with FERPA, GDPR, and institutional privacy policies.

---

## 6. Functional & Non-Functional Requirements

### 6.1 Functional Requirements
- **FR-1 Multi-Format Ingestion:** Ingest PDF (with two-column layout parsing), DOCX, TXT, and Markdown files up to 50MB and 250 pages.
- **FR-2 Multi-Stage Pipeline Execution:** Asynchronous job processing with real-time SSE (Server-Sent Events) progress tracking.
- **FR-3 Evidence Ledger & Visual Diffs:** Interactive dual-pane document viewer highlighting matched text spans linked to source passages with exact page/line coordinates.
- **FR-4 Multi-Tenant Workspace & Corpus Management:** Separate tenant workspaces with private and shared institutional document repositories.
- **FR-5 Citation Graph Extraction:** Complete mapping between in-text citations (e.g., `(Vaswani et al., 2017)`, `[12]`) and bibliography entries.
- **FR-6 HumanWrite Style Revision:** Interactive writing enhancement providing side-by-side diffs, readability metrics (Flesch-Kincaid), and strict preservation of mathematical expressions, citations, and terminology.
- **FR-7 Report Export:** Tamper-evident PDF and JSON verification reports with cryptographic hash of the analyzed document.

### 6.2 Non-Functional Requirements
- **NFR-1 Resource Efficiency:** Optimized for local and edge execution, specifically calibrated to operate smoothly on Apple Silicon (M-series 8GB Unified Memory) and moderate multi-core CPU environments.
- **NFR-2 Latency:** Complete multi-engine analysis of a 10-page academic manuscript (approx. 4,000 words) in under 30 seconds on local hardware.
- **NFR-3 Zero Fabrication Guarantee:** The platform shall never synthesize, hallucinate, or estimate source citations, matches, or similarity percentages. If no evidence exists in the indexed corpus, the engine outputs an explicit `Insufficient Evidence` state.
- **NFR-4 Data Sovereignty:** Zero user documents uploaded to external proprietary APIs unless explicitly configured by the user with their own opt-in credentials.
- **NFR-5 Accessibility & Responsiveness:** Clean, accessible web interface meeting WCAG 2.1 AA standards.
