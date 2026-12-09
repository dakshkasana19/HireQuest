# HireQuest Documentation Index

Welcome to the documentation hub for **HireQuest: ATS & SWOT Evaluator** (Bennett University — Prompt Engineering Mini-Project, Problem Pool C9: *Resume Feedback Against a Job Description*).

---

## Documentation Directory & Repository Map

| Document / Path | Purpose |
|---|---|
| [`docs/architecture_and_evaluation.md`](architecture_and_evaluation.md) | Target user personas, layered system architecture, and Milestone 2 evaluator feedback synthesis |
| [`prompts/final_prompts.md`](../prompts/final_prompts.md) | Complete specification of the 6-stage prompt pipeline (`P1`–`P6`), model settings, and sample runs |
| [`prompts/prompt_iterations.md`](../prompts/prompt_iterations.md) | Prompt engineering evolution log from `v1` baseline to `v4` strict `responseSchema` |
| [`prompts/versions/`](../prompts/versions/) | Archived templates (`v1_baseline.txt`, `v2_rubric.txt`, `v3_swot.txt`, `v4_final_schema.json`) |
| [`test-data/test_matrix.md`](../test-data/test_matrix.md) | Human-readable validation matrix across 12 test cases (`T1`–`T12`) |
| [`test-data/test_cases.json`](../test-data/test_cases.json) | Machine-readable expected vs. actual test suite results (`T1`–`T12`) |
| [`test-data/samples/`](../test-data/samples/) | Five standardized sample resumes and job descriptions used across `T1`–`T4` |
| [`README.md`](../README.md) | Project overview, developer roster, repository tree, and Live vs. Offline run instructions |

---

## Architecture Overview (At a Glance)

1. **Client-Side Ingestion Layer (`PDF.js` v3.11.174)**: Extracts text from uploaded `.pdf` resumes directly in the browser (`handleFileUpload`) with scanned-PDF detection (`<= 20` characters warning) and a plain-text fallback textarea.
2. **Dual-Mode Evaluation Layer**:
   - **Live API Mode (`gemini-2.5-flash`)**: Sends `systemInstruction`, user prompt, `temperature: 0.2`, `responseMimeType: "application/json"`, and strict `responseSchema` to the Gemini REST endpoint.
   - **Offline Simulation Mode (`runOfflineEvaluation`)**: Activates automatically when `config.js` is absent, contains the placeholder key, or an API error occurs, using a curated technical keyword corpus and deterministic scoring bounds.
3. **Retro 8-Bit Presentation Layer (`Screen 1` & `Screen 2`)**: Renders the `0–100` match score, 10-cell pixel progress bar, executive summary, missing keyword tags, and four-pillar SWOT cards over `pixel_bg.jpg`.
4. **Reference Analysis Utilities (`backend/` & `core/`)**: Standalone Python (`backend/ats_helper.py`) and C++ (`core/string_matcher.cpp`) implementations of text normalization, Jaccard/coverage scoring, and KMP pattern matching.

---

## 6-Step Prompt Workflow (P1–P6)

| Stage | Name | Core Responsibility |
|---|---|---|
| **P1** | ATS Recruiter Role & Evaluation Framing | Grounds the model as an objective technical recruiter evaluating Problem Pool C9 inputs |
| **P2** | Resume & JD Entity Normalization | Aligns synonymous tech terms (e.g., `ReactJS` / `React.js`, `LLM` / `Gemini`) before scoring |
| **P3** | Missing & Under-Indexed Keyword Detector | Surfaces high-impact missing skills capped for clean UI tag display |
| **P4** | Quantitative ATS Match Score & Summary | Applies the `50%` Core Skills / `30%` Experience & Domain / `20%` Tooling & Soft Skills rubric |
| **P5** | Four-Pillar SWOT Interview Strategy | Generates `strengths`, `weaknesses`, `opportunities`, and `threats` guidance |
| **P6** | Strict JSON Schema Validator & UI Formatter | Enforces Gemini `responseSchema` compliance without Markdown fences |

---

## Academic Deliverables & PDF Artifacts (Placeholders)

To complete final submission packaging, place the two graded PDF reports inside the `docs/` directory using the exact filenames below:

1. **`docs/TeamNova_TechnicalReport.pdf`** *(Pending placement)*
   - **Contents**: Full TeamNova technical report covering Problem Pool C9 motivation, prompt engineering methodology (`v1`–`v4`), architecture diagrams, and evaluation findings.
   - **Action**: Copy the exported PDF into `c:\Users\daksh\OneDrive\Desktop\HireQuest\docs\TeamNova_TechnicalReport.pdf`.

2. **`docs/PE-B49-58_B49.pdf`** *(Pending placement)*
   - **Contents**: Bennett University Prompt Engineering course presentation / evaluation deck (`PE-B49-58_B49`).
   - **Action**: Copy the exported deck PDF into `c:\Users\daksh\OneDrive\Desktop\HireQuest\docs\PE-B49-58_B49.pdf`.
