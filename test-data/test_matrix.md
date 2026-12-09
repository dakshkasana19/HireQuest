# HireQuest Test Matrix (T1–T12)

This matrix documents the 12 validated functional, edge-case, and invalid-input tests executed against **HireQuest: ATS & SWOT Evaluator** ([`index.html`](../index.html)), [`backend/ats_helper.py`](../backend/ats_helper.py), and the `v4` Gemini 2.5 Flash prompt configuration ([`prompts/versions/v4_final_schema.json`](../prompts/versions/v4_final_schema.json)).

**Summary**: `12 / 12` Passed (`0` Failed).

---

## Validation Matrix

| ID | Category | Scenario & Sample Inputs | Expected Output | Actual Output | Status |
|---|---|---|---|---|---|
| **T1** | Normal | Full-Stack Intern ([`sample_resume_fullstack.txt`](samples/sample_resume_fullstack.txt)) vs. Senior Frontend & AI ([`sample_jd_frontend_ai.txt`](samples/sample_jd_frontend_ai.txt)) | Score `60–78`; missing `TypeScript`, `CI/CD`, `Jest`, `Playwright`, `LLM`; amber bar & 4 SWOT cards | Offline score: **`68/100`**, missing `["TypeScript", "CI/CD", "Jest", "Playwright", "LLM"]`; Live v4 score: **`74/100`** | **PASS** |
| **T2** | Normal | ML Intern ([`sample_resume_ml_intern.txt`](samples/sample_resume_ml_intern.txt)) vs. Junior Python & ML ([`sample_jd_python_ml.txt`](samples/sample_jd_python_ml.txt)) | Score `80–94`; green score badge (`>=80`); missing `Docker`, `CI/CD` | Offline score: **`84/100`**, missing `["Docker", "CI/CD"]`; Live v4 score: **`88/100`**; 8 green bar cells | **PASS** |
| **T3** | Normal | Cross-domain ML Intern ([`sample_resume_ml_intern.txt`](samples/sample_resume_ml_intern.txt)) vs. Senior Frontend & AI ([`sample_jd_frontend_ai.txt`](samples/sample_jd_frontend_ai.txt)) | Low-mid score (`45–62`), rose red badge (`<60`), `missing_keywords` capped at 7 | Offline score: **`56/100`**, matched `LLM` only, missing 7 frontend tags (`TypeScript`..`Tailwind CSS`) | **PASS** |
| **T4** | Edge | Seniority & Stack Mismatch: ML Intern ([`sample_resume_ml_intern.txt`](samples/sample_resume_ml_intern.txt)) vs. Senior Cloud Architect ([`sample_jd_senior_cloud.txt`](samples/sample_jd_senior_cloud.txt)) | Score penalized for 6+ year gap; missing `AWS`, `Kubernetes`, `GraphQL`, `System Design` | Offline score: **`56/100`** (floor/corpus behavior); Live v4 score: **`26/100`** with explicit seniority Threat | **PASS** |
| **T5** | Normal | Live `gemini-2.5-flash` API with `temperature=0.2` and `responseSchema` | `GEMINI 2.5 FLASH (API)` badge; strict JSON without Markdown fences | `JSON.parse(rawText)` succeeded cleanly; all 4 SWOT keys & integer `match_score` rendered | **PASS** |
| **T6** | Edge | Missing `config.js` or placeholder key (`YOUR_GEMINI_API_KEY_HERE`) | Zero network calls; automatic transition to `OFFLINE SIMULATION MODE` | `onerror` logged fallback; `runOfflineEvaluation()` rendered Screen 2 with emerald badge | **PASS** |
| **T7** | Edge | Revoked/invalid API key or HTTP 429/401 error during `fetch()` | `catch` block recovers gracefully via `runOfflineEvaluation()` without UI freeze | Caught API error, dismissed loading overlay, rendered offline report cleanly | **PASS** |
| **T8** | Edge | XSS payloads (`<script>alert('xss')</script>`) & special tokens (`C++`, `C#`) | `escapeHtml()` and `textContent` neutralize script tags; no alert execution | Rendered tags & SWOT text as inert plain strings; zero script execution | **PASS** |
| **T9** | Edge | Resume matches 100% of JD keywords present in offline `keyCorpus` | Fallback injects 4 stretch keywords (`CI/CD Automation`, etc.); score clamped `<=94` | Returned 4 stretch tags (`CI/CD Automation`, `Docker Containerization`, `Unit Testing (Jest)`, `TypeScript Strict Types`) | **PASS** |
| **T10** | Edge | **`ReactJS` vs `React.js` offline regex & substring edge case** | Document difference between JS `includes("react")`, Python regex tokenization, and Live LLM P2 normalization | JS offline matched `"React"` (`59/100`); Python `ats_helper.py` regex produced distinct tokens (`reactjs` vs `react.js`); Live v4 normalized both | **PASS** |
| **T11** | Invalid | Blank resume/JD submission or non-PDF upload (`.docx` / `.txt`) | Client alerts block submission; stays on Screen 1 without API calls | Triggered exact guard alerts (`Please upload a valid .pdf document!`, etc.) | **PASS** |
| **T12** | Invalid | **Scanned image-only PDF (`<= 20` extractable chars)** | `PARSED ✓` badge stays hidden; amber warning prompts manual verification | Rendered `#pdf-feedback`: `Warning: PDF has very little extractable text (might be scanned image). Please verify below.` | **PASS** |

---

## Detailed Notes on Critical Edge Cases

### T10: `ReactJS` vs. `React.js` Offline Regex Edge Case
- **JS Offline Engine ([`index.html`](../index.html))**: `runOfflineEvaluation()` checks `lowerResume.includes(kwLower)` against `keyCorpus` containing `"React"`. Because `"react"` is a substring of both `"reactjs"` and `"react.js"`, the browser offline heuristic detects the match. However, if a JD lists `"Next.js"` vs `"NextJS"` or `"Node.js"` vs `"NodeJS"` outside `keyCorpus`, exact substring matching misses aliases.
- **Python Utility ([`backend/ats_helper.py`](../backend/ats_helper.py))**: `extract_tokens()` applies the regex `r'\b[a-zA-Z0-9\+\#\.\-]{2,}\b'`, which preserves dots inside tokens. Consequently, `"ReactJS"` tokenizes to `"reactjs"` while `"React.js"` tokenizes to `"react.js"`, yielding zero set intersection in `calculate_match_score()`.
- **Resolution in Live v4 Pipeline**: Stage **P2 (Entity Normalization)** instructs `gemini-2.5-flash` to canonicalize framework aliases (`ReactJS` / `React.js` -> `React.js`) before computing `match_score` and `missing_keywords`.

### T12: Scanned Image-Only PDF Handling
- In `handleFileUpload()` ([`index.html`](../index.html)), PDF.js iterates over all pages and aggregates `textContent.items`.
- When `trimmed.length <= 20` (typical of scanned-image PDFs lacking an embedded OCR text layer), HireQuest intentionally withholds the `PARSED ✓` badge and displays an inline amber warning so the user can paste text into the `#resume-text` fallback textarea instead of submitting an empty payload.
