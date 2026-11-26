# AuthentiScan AI — REST & Real-Time API Specification

## 1. Overview & Protocol Standards

AuthentiScan AI exposes an OpenAPI 3.1 compliant REST API coupled with Server-Sent Events (SSE) for asynchronous streaming of document analysis milestones.

- **Base URL:** `/api/v1`
- **Authentication:** Bearer JWT in `Authorization` header (`Bearer <token>`).
- **Standard Content-Type:** `application/json` (Multipart for document uploads: `multipart/form-data`).
- **Standard Error Format:** RFC 7807 Problem Details.

---

## 2. Authentication & User Endpoints

### 2.1 POST `/api/v1/auth/login`
Authenticates a user and returns an access token.

**Request:**
```json
{
  "email": "professor.chen@university.edu",
  "password": "SecurePassword123!"
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "expires_in": 86400,
  "user": {
    "id": "u_9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
    "email": "professor.chen@university.edu",
    "full_name": "Dr. Elena Chen",
    "role": "educator",
    "org_id": "org_1a2b3c4d-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
    "organization_name": "Department of Computer Science"
  }
}
```

---

## 3. Document Management Endpoints

### 3.1 POST `/api/v1/documents/upload`
Uploads a document (PDF, DOCX, TXT, MD) for parsing, sanitization, and chunking.

**Request:**
- `Content-Type: multipart/form-data`
- `file`: Binary file stream
- `title` (optional): String override for filename
- `retention_policy`: `"standard"` | `"ephemeral"` | `"indefinite"`

**Response (201 Created):**
```json
{
  "document_id": "doc_4e5f6a7b-8c9d-0e1f-2a3b-4c5d6e7f8a9b",
  "title": "Quantum Neural Networks Review.pdf",
  "file_format": "pdf",
  "file_size_bytes": 1420580,
  "sha256_hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
  "page_count": 8,
  "word_count": 3410,
  "character_count": 22450,
  "chunk_count": 18,
  "created_at": "2026-11-26T18:30:00Z"
}
```

---

## 4. Multi-Engine Analysis Endpoints

### 4.1 POST `/api/v1/analysis/submit`
Enqueues a document for multi-engine verification.

**Request:**
```json
{
  "document_id": "doc_4e5f6a7b-8c9d-0e1f-2a3b-4c5d6e7f8a9b",
  "selected_engines": [
    "exact_matching",
    "lexical_matching",
    "semantic_rag",
    "paraphrase_detection",
    "ai_writing_patterns",
    "citation_verification"
  ],
  "corpus_scope": {
    "include_global_academic": true,
    "include_institutional_repository": true,
    "custom_corpus_ids": []
  },
  "sensitivity_thresholds": {
    "exact_min_words": 7,
    "semantic_similarity_cutoff": 0.65,
    "ai_pattern_sensitivity": "medium"
  }
}
```

**Response (202 Accepted):**
```json
{
  "job_id": "job_98a7b6c5-d4e3-f2a1-0b9c-8d7e6f5a4b3c",
  "document_id": "doc_4e5f6a7b-8c9d-0e1f-2a3b-4c5d6e7f8a9b",
  "status": "queued",
  "sse_stream_url": "/api/v1/analysis/job_98a7b6c5-d4e3-f2a1-0b9c-8d7e6f5a4b3c/stream",
  "created_at": "2026-11-26T18:30:05Z"
}
```

### 4.2 GET `/api/v1/analysis/{job_id}/stream` (SSE Event Stream)
Streams real-time updates as analysis progress transitions through stages.

**Event Protocol:**
```text
event: progress
data: {"job_id": "job_...", "stage": "sanitizing", "percent": 15, "message": "Sanitizing Unicode and checking homoglyphs"}

event: progress
data: {"job_id": "job_...", "stage": "exact_matching", "percent": 35, "message": "Evaluating Winnowing fingerprints against 150k indexed chunks"}

event: progress
data: {"job_id": "job_...", "stage": "dense_retrieval", "percent": 60, "message": "Generating embeddings and executing vector retrieval"}

event: progress
data: {"job_id": "job_...", "stage": "ai_stylometry", "percent": 85, "message": "Computing token perplexity and burstiness profiles"}

event: complete
data: {"job_id": "job_...", "status": "completed", "report_url": "/api/v1/analysis/job_.../report"}
```

### 4.3 GET `/api/v1/analysis/{job_id}/report`
Retrieves the comprehensive, evidence-based verification report.

**Response (200 OK):**
```json
{
  "job_id": "job_98a7b6c5-d4e3-f2a1-0b9c-8d7e6f5a4b3c",
  "document": {
    "id": "doc_4e5f6a7b-8c9d-0e1f-2a3b-4c5d6e7f8a9b",
    "title": "Quantum Neural Networks Review.pdf",
    "word_count": 3410,
    "sha256": "e3b0c442..."
  },
  "summary_metrics": {
    "total_plagiarism_index": 14.2,
    "exact_match_percentage": 6.8,
    "lexical_similarity_percentage": 4.1,
    "semantic_paraphrase_percentage": 3.3,
    "ai_writing_probability": 18.5,
    "ai_classification": "likely_human",
    "ai_confidence_interval": [12.0, 24.0],
    "citation_health_score": 92.5
  },
  "plagiarism_matches": [
    {
      "match_id": "match_01",
      "type": "exact",
      "similarity_score": 1.0,
      "query_span": {
        "char_start": 2410,
        "char_end": 2615,
        "page": 2,
        "snippet": "Variational quantum circuits represent parameterized quantum algorithms that can be optimized on classical hardware..."
      },
      "source": {
        "title": "Parameterized Quantum Circuits for Machine Learning",
        "authors": "Benedetti et al.",
        "year": 2019,
        "source_type": "arxiv",
        "url": "https://arxiv.org/abs/1906.07682",
        "matched_snippet": "Variational quantum circuits represent parameterized quantum algorithms that can be optimized on classical hardware..."
      },
      "is_cited": true,
      "citation_marker": "[14]"
    }
  ],
  "ai_pattern_analysis": {
    "mean_perplexity": 84.3,
    "median_perplexity": 76.1,
    "burstiness_score": 0.82,
    "gltr_distribution": {
      "top10_percent": 38.2,
      "top100_percent": 34.1,
      "top1000_percent": 18.4,
      "tail_percent": 9.3
    },
    "classification": "likely_human",
    "sentence_scores": [
      {
        "sentence_index": 0,
        "char_start": 0,
        "char_end": 145,
        "perplexity": 112.4,
        "burstiness_delta": 28.1,
        "ai_probability": 8.0
      }
    ]
  },
  "citation_verification": {
    "total_in_text_citations": 28,
    "resolved_to_bibliography": 26,
    "unmatched_in_text": 2,
    "ghost_citations_detected": 0,
    "audit_details": [
      {
        "marker": "[29]",
        "char_start": 18450,
        "char_end": 18454,
        "status": "unmatched_in_bibliography",
        "context": "Recent breakthroughs in topological qubits [29] have demonstrated..."
      }
    ]
  }
}
```

---

## 5. HumanWrite Writing-Improvement Endpoints

### 5.1 POST `/api/v1/humanwrite/analyze`
Analyzes input text for readability, sentence variance, passive voice, and protected entities before rewriting.

**Request:**
```json
{
  "text": "The experiments were conducted by the researchers to ascertain whether the model was performing accurately in terms of classification tasks.",
  "target_style": "academic"
}
```

**Response (200 OK):**
```json
{
  "readability_scores": {
    "flesch_reading_ease": 38.2,
    "flesch_kincaid_grade_level": 14.8,
    "passive_voice_count": 2,
    "complex_word_percentage": 24.1
  },
  "protected_entities_detected": [
    {"type": "technical_term", "text": "classification tasks"}
  ]
}
```

### 5.2 POST `/api/v1/humanwrite/rewrite`
Rewrites text to improve clarity, concise phrasing, and flow while strictly preserving mathematical notations, citations, and terminology.

**Request:**
```json
{
  "text": "The experiments were conducted by the researchers to ascertain whether the model was performing accurately in terms of classification tasks as demonstrated in (Chen et al., 2023).",
  "target_style": "academic",
  "preserve_terms": ["classification tasks", "Chen et al., 2023"]
}
```

**Response (200 OK):**
```json
{
  "session_id": "hw_f8a7b6c5-4321-efab-0987-123456789abc",
  "original_text": "The experiments were conducted by the researchers to ascertain whether the model was performing accurately in terms of classification tasks as demonstrated in (Chen et al., 2023).",
  "revised_text": "The researchers evaluated model classification accuracy through empirical experiments, following the protocol established by (Chen et al., 2023).",
  "metrics_comparison": {
    "flesch_kincaid_before": 16.4,
    "flesch_kincaid_after": 12.1,
    "word_count_reduction": 18.2
  },
  "transformations": [
    {
      "original_phrase": "were conducted by the researchers to ascertain",
      "revised_phrase": "The researchers evaluated",
      "reason": "Converted passive voice to active subject-verb construction for clarity."
    }
  ],
  "preserved_entities": ["classification tasks", "(Chen et al., 2023)"],
  "disclaimer": "This revision was generated by AuthentiScan HumanWrite for readability enhancement. It does not conceal authorship or guarantee AI-detector classification."
}
```
