# AuthentiScan AI — HumanWrite Module Specification

## 1. Vision & Ethical Mission

**HumanWrite** is an optional writing-enhancement studio embedded within AuthentiScan AI. Its mission is to empower students, scholars, and researchers to elevate the clarity, conciseness, and readability of their drafts while strictly preserving original authorship, academic rigor, and domain-specific meaning.

```mermaid
flowchart LR
    UserText["Original Draft Text"] --> EntityMasker["1. Deterministic Entity Locker\n- Citations: (Smith, 2020), [14]\n- LaTeX Math: $E=mc^2$\n- Chemical / Technical Terms\n- Numeric Data: 94.2%, 12.5mg"]
    
    EntityMasker --> StyleEngine["2. Multi-Persona Style Engine\n- Academic / Professional / Concise\n- Passive-to-Active Transformation\n- Redundancy Elimination\n- Sentence Length Variance"]

    StyleEngine --> EntityRestorer["3. Entity Unmasker & Integrity Check\n- Verifies 100% preservation of math & citations"]

    EntityRestorer --> DiffEngine["4. Myers Diff & Annotation Engine\n- Word-level additions & deletions\n- Pedagogical change explanations\n- Readability Score (Flesch-Kincaid)"]

    DiffEngine --> StudioUI["HumanWrite Interactive Studio\n- Dual-Pane Side-by-Side View\n- Per-Sentence Accept/Reject\n- AI Disclosure Watermark & Export"]
```

---

## 2. Ethical Guardrails & Explicit Anti-Bypass Architecture

> [!WARNING]
> **Strict Anti-Bypass Policy:**
> HumanWrite is intentionally designed **not** to function as an "AI bypass," "humanizer spinner," or anti-detection cloak.
> - **No Evasion Prompts:** The system rejects adversarial prompts intended to artificially skew perplexity or burstiness metrics.
> - **Mandatory AI-Assisted Disclosure:** Any exported document processed through HumanWrite includes an automated provenance note:
>   > *"Portions of this text were refined for clarity using AuthentiScan HumanWrite (Academic Mode). Original claims, data, and citations were preserved."*
> - **No Guarantees on AI Detector Classifications:** The system explicitly notifies authors that statistical AI detectors may still flag human text edited with AI assistance.

---

## 3. Style Personas & Linguistic Guidelines

HumanWrite provides four targeted style profiles:

| Style Persona | Target Audience | Primary Transformations | Tone & Voice |
| :--- | :--- | :--- | :--- |
| **Academic Formal** | Peer-reviewed manuscripts, theses, dissertations | Eliminates colloquial phrasing; introduces precise hedges (*"suggests"* rather than *"proves"*); simplifies convoluted subordinate clauses while preserving scholarly vocabulary. | Formal, objective, third-person. |
| **Professional Executive** | Policy briefs, whitepapers, industry reports | Emphasizes active voice; front-loads key findings; strips redundant adverbs; shortens sentences. | Direct, confident, action-oriented. |
| **Clear & Concise** | General readers, student essays, summaries | Aggressively targets wordiness; simplifies inflated prose; optimizes Flesch Reading Ease score to $60+$. | Accessible, clear, plain-language. |
| **Conversational Scholarly** | Science communication, academic blogs, lectures | Uses first-person where appropriate; conversational transitions; engaging cadence without sacrificing technical accuracy. | Engaging, intellectual, narrative. |

---

## 4. Deterministic Entity Locking Engine

Academic writing relies on exact citations, mathematical formulas, and scientific terminology. HumanWrite executes a strict regex and AST masking pass prior to any stylistic transformation:

```python
class EntityLocker:
    # 1. LaTeX Math Equations: $...$, $$...$$, \begin{equation}...\end{equation}
    MATH_PATTERN = r"(\$\$.*?\$\$|\$.*?\$|\\begin\{[a-z*]+\}.*?\\end\{[a-z*]+\})"
    
    # 2. Citations: [1], [1-3], (Author et al., 2024), etc.
    CITATION_PATTERN = r"(\[[0-9,\s\-]+\]|\([A-Z][a-zA-Z\s,]+(?:\set\sal\.)?,\s*[12][0-9]{3}[a-z]?\))"
    
    # 3. Numeric Quantities: 12.5%, 450 nm, p < 0.001
    NUMERIC_PATTERN = r"(\b\d+(?:\.\d+)?(?:\s*(?:%|nm|μm|kg|mg|mL|ms|GHz|km|miles|dollars|\$))?\b|p\s*[<>=]\s*0\.\d+)"
```

### 4.1 Masking & Restoration Protocol
1. Scan text and replace each matched pattern with an immutable UUID token: `[[LOCK_ENTITY_7a9f]]`.
2. Pass masked text to the style refinement engine.
3. Verify that all tokens `[[LOCK_ENTITY_*]]` remain intact in the revised output.
4. Replace tokens with original literal expressions.
5. If any protected token was modified or dropped, the engine aborts the rewrite and falls back to conservative phrase-level adjustments.

---

## 5. Visual Diffing, Annotation & Readability Analytics

### 5.1 Myers Word-Level Diffing
The HumanWrite frontend renders modifications using word-level diffing:
- **Red Strikethrough:** Deleted original phrasing.
- **Green Highlight:** Inserted refined phrasing.
- **Gray Neutral:** Unmodified baseline text.

### 5.2 Change Explanations
For every modification span, HumanWrite generates a concise, pedagogical explanation:
- *"Converted passive construction ('was evaluated by') to active voice ('the team evaluated')."*
- *"Replaced wordy phrase ('in order to facilitate the achievement of') with direct infinitive ('to achieve')."*
- *"Corrected dangling modifier for syntactic precision."*

### 5.3 Real-Time Readability Comparison
- **Flesch Reading Ease (FRE):**
  $$\text{FRE} = 206.835 - 1.015 \left(\frac{\text{total words}}{\text{total sentences}}\right) - 84.6 \left(\frac{\text{total syllables}}{\text{total words}}\right)$$
- **Flesch-Kincaid Grade Level (FKGL):**
  $$\text{FKGL} = 0.39 \left(\frac{\text{total words}}{\text{total sentences}}\right) + 11.8 \left(\frac{\text{total syllables}}{\text{total words}}\right) - 15.59$$

---

## 6. Document Export Modes

1. **Clean Markdown (.md):** Fully revised text with preserved footnotes and formatting.
2. **DOCX with Tracked Changes:** Generates a Microsoft Word document containing native Word revision markup (`w:ins` and `w:del` XML tags) allowing authors to accept or reject edits in Word.
3. **Audit PDF Report:** Includes side-by-side comparison tables, Flesch-Kincaid improvements, and the mandatory AI assistance provenance statement.
