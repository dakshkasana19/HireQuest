# Architecture & Evaluation Report

## 1. Target User Personas

HireQuest is designed around three primary personas within **Problem Pool C9 (Resume Feedback Against a Job Description)**:

### Persona 1: University Students & Final-Year Intern Applicants
- **Profile**: Computer Science undergraduates preparing internship or entry-level resumes (e.g., matching `sample_resume_ml_intern.txt` against `sample_jd_python_ml.txt`).
- **Pain Points**: Unsure why ATS filters reject strong academic projects; struggle to translate coursework into recruiter-facing keywords.
- **How HireQuest Helps**: Highlights missing production keywords (`Docker`, `CI/CD`) and uses **Opportunities [O]** to turn academic projects into quantifiable interview talking points.

### Persona 2: Early-Career Developers (0–3 Years Experience)
- **Profile**: Junior full-stack or frontend engineers targeting mid-to-senior hybrid roles (e.g., `sample_resume_fullstack.txt` vs. `sample_jd_frontend_ai.txt`).
- **Pain Points**: Partial stack overlap creates false confidence while hidden gaps in TypeScript, automated testing (`Jest`, `Playwright`), or seniority thresholds cause late-stage rejections.
- **How HireQuest Helps**: Applies the calibrated **50/30/20 weighted rubric** to surface realistic fit scores and uses **Threats [T]** to flag where competing applicants hold stronger production tenure.

### Persona 3: Technical Job Seekers Preparing for Interviews
- **Profile**: Candidates iterating rapidly on tailored resumes across multiple job postings under tight privacy and bandwidth constraints.
- **Pain Points**: Uploading personal resumes to opaque third-party SaaS tools raises privacy concerns; generic chatbots produce verbose, inconsistent prose.
- **How HireQuest Helps**: Parses PDFs 100% client-side in the browser via PDF.js, enforces deterministic JSON SWOT dossiers in Live Mode, and works instantly offline when API keys are unavailable.

---

## 2. Layered System Architecture

```text
+-------------------------------------------------------------------+
| Layer 3: Retro 8-Bit Presentation UI (index.html + pixel_bg.jpg)  |
| - Screen 1: PDF dropzone, plain-text fallback, sample loaders     |
| - Screen 2: 0-100 pixel meter, missing tags, 4-pillar SWOT cards  |
+-------------------------------------------------------------------+
                                  ^
                                  | Strict JSON Payload
+-------------------------------------------------------------------+
| Layer 2: Dual-Mode ATS & SWOT Evaluation Engine                   |
| +-------------------------------+ +-----------------------------+ |
| | Live API Mode                 | | Offline Simulation Fallback | |
| | - gemini-2.5-flash REST API   | | - runOfflineEvaluation()    | |
| | - temperature = 0.2           | | - 19-term technical corpus  | |
| | - Strict responseSchema (v4)  | | - Deterministic bounds      | |
| +-------------------------------+ +-----------------------------+ |
+-------------------------------------------------------------------+
                                  ^
                                  | Extracted Resume Text + JD Text
+-------------------------------------------------------------------+
| Layer 1: Client-Side Document Ingestion (PDF.js v3.11.174 CDN)    |
| - Zero server upload; page-by-page textContent extraction         |
| - Scanned image-only PDF warning guard (<= 20 chars threshold)    |
+-------------------------------------------------------------------+

Reference Algorithms (Offline/CLI Benchmarking):
- backend/ats_helper.py   -> Regex tokenization, Jaccard + coverage score
- core/string_matcher.cpp -> KMP prefix-table exact pattern frequency
```

### Layer Breakdown

1. **PDF.js Ingestion Layer**:
   - Runs entirely in the browser using `pdfjsLib.getDocument({ data: arrayBuffer })`.
   - Protects candidate privacy by never transmitting raw PDF binaries to a backend server.
   - Detects non-text / image-only PDFs (`trimmed.length <= 20`) and prompts manual verification via `#resume-text`.
2. **Gemini 2.5 Flash REST API + Offline Heuristic Fallback**:
   - **Live Mode**: Reads `GEMINI_API_KEY` from optional `config.js` (git-ignored) and calls `gemini-2.5-flash:generateContent` with `temperature: 0.2` and `responseSchema`.
   - **Offline Fallback**: Triggers automatically when `config.js` is missing, contains `"YOUR_GEMINI_API_KEY_HERE"`, or when a network/HTTP error is caught. Guarantees zero downtime during live demos or offline evaluations.
3. **Retro Pixel UI Layer**:
   - Uses `Press Start 2P` and `VT323` typography, Tailwind CSS, translucent frosted glass (`screen2-glass-card`), a 10-segment pixel health bar, and XSS-safe rendering (`escapeHtml()` + `textContent`).

---

## 3. How Evaluator Feedback Shaped v1–v4 & Repository Structure

Milestone 2 grading feedback highlighted four concrete gaps in our initial single-file prototype:

1. **Missing Prompt Engineering Traceability**
   - *Feedback*: Prompt text was embedded inside `index.html` without documented iterations, rationale, or separate prompt artifacts.
   - *Action Taken*: Created `prompts/final_prompts.md` (documenting stages `P1`–`P6`), `prompts/prompt_iterations.md` (logging `v1`–`v4` experiments and failure modes), and `prompts/versions/` (`v1_baseline.txt` through `v4_final_schema.json`).
2. **Unstandardized Quantitative Scoring Criteria**
   - *Feedback*: Early `v1` baseline prompts produced fluctuating scores without explaining how skills vs. seniority were weighted.
   - *Action Taken*: Calibrated `v2`–`v4` around an explicit **50/30/20 weighted rubric** (50% core technical skills, 30% domain/project & experience relevance, 20% tooling, testing, CI/CD & soft skills) and locked `temperature=0.2`.
3. **Need for Structured Validation Evidence & Edge-Case Testing**
   - *Feedback*: Required verifiable test cases covering normal fits, seniority mismatches, invalid uploads, and tokenizer edge cases.
   - *Action Taken*: Created `test-data/samples/` (5 realistic `.txt` resumes/JDs) alongside `test-data/test_matrix.md` and `test-data/test_cases.json` documenting all **12 test cases (`T1`–`T12`)**, explicitly capturing `T10` (`ReactJS` vs. `React.js` offline regex discrepancy) and `T12` (scanned image-only PDF warning).
4. **Incomplete Architecture & Documentation Indexing**
   - *Feedback*: Reviewers needed clear documentation of target personas, system layers, Live vs. Offline usage, and where academic PDF deliverables belong.
   - *Action Taken*: Created `docs/README_DOCS.md`, `docs/architecture_and_evaluation.md`, and updated root `README.md` with the complete repository tree without breaking any existing logic in `index.html`, `backend/`, or `core/`.
