# HireQuest Final Prompts Specification (P1–P6)

This document details the complete six-stage prompt architecture used by **HireQuest: ATS & SWOT Evaluator** (Problem Pool C9: Resume Feedback Against a Job Description). In the live browser runtime ([`index.html`](../index.html)), stages P1 through P6 are orchestrated into a single deterministic `gemini-2.5-flash` request backed by a strict JSON `responseSchema` (`v4`), while the offline simulation engine (`runOfflineEvaluation`) mirrors stages P2–P5 deterministically when no API key is configured.

---

## Global Model Configuration

| Parameter | Value | Purpose |
|---|---|---|
| **Model** | `gemini-2.5-flash` | Low-latency structured reasoning over resume and JD text |
| **Endpoint** | `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent` | Direct client-side REST API call |
| **Temperature** | `0.2` | Minimizes variance in scoring and entity extraction across repeated runs |
| **MIME Type** | `application/json` | Forces raw JSON output without Markdown code fences |
| **Schema Enforcement** | `generationConfig.responseSchema` | Guarantees exact UI payload keys (`match_score`, `summary`, `missing_keywords`, `swot_report`) |

---

## Consolidated Production System Instruction & User Template

### System Instruction (`systemInstruction`)

```text
You are an expert ATS (Applicant Tracking System) Screener and Executive Technical Recruiter.
Evaluate the candidate's resume against the target job description using the SWOT framework:
- S (Strengths): Candidate's core technical skills, verified achievements, and alignment with the job description.
- W (Weaknesses): Skill gaps, missing tools, unmentioned qualifications, or experience mismatches against the requirements.
- O (Opportunities): Areas for high-impact interview pivoting, narrative positioning, and strategic resume enhancement.
- T (Threats): Potential risks in the candidate profile compared to competitive applicants and stringent job criteria.

Return STRICT JSON complying with the specified schema without Markdown fences.
```

### User Prompt Template

```text
TARGET JOB DESCRIPTION:
{{TARGET_JOB_DESCRIPTION}}

CANDIDATE RESUME:
{{CANDIDATE_RESUME}}
```

---

## Stage-by-Stage Prompt Architecture (P1–P6)

### P1: ATS Recruiter Role & Evaluation Framing

- **Objective**: Establish an objective, domain-aware technical recruiter persona that avoids generic encouragement and evaluates evidence strictly against the supplied Target Job Description.
- **Variables**:
  - `{{EVALUATION_FRAMEWORK}}`: `"SWOT + Quantitative ATS Fit"`
  - `{{OUTPUT_DISCIPLINE}}`: `"Strict JSON without Markdown fences"`

#### System Instruction (P1)
```text
You are an expert ATS (Applicant Tracking System) Screener and Executive Technical Recruiter.
Assess candidate evidence strictly against the explicit requirements in the Target Job Description. Do not hallucinate unstated credentials, years of experience, or tools. Maintain an analytical, recruiter-grade tone suitable for technical hiring managers and interview preparation.
```

#### User Template (P1)
```text
Initialize evaluation context for Problem Pool C9 (Resume Feedback Against a Job Description).
Target Role Context:
{{TARGET_JOB_DESCRIPTION}}
```

#### Sample Run (P1)
- **Input**: `sample_jd_frontend_ai.txt` (Senior Frontend & AI Application Engineer)
- **Output Frame**: Recruiter persona calibrated to screen for React.js, Tailwind CSS, TypeScript, client-side PDF parsing, LLM structured JSON integration, CI/CD, Docker, and Jest/Playwright testing.

---

### P2: Resume & Job Description Entity Normalization

- **Objective**: Canonicalize technical entities, framework aliases (e.g., `ReactJS` / `React.js` -> `React.js`, `Node` -> `Node.js`, `Restful APIs` -> `REST APIs`), and experience markers before keyword comparison.
- **Variables**:
  - `{{CANDIDATE_RESUME}}`: Extracted PDF.js or pasted plain-text resume
  - `{{TARGET_JOB_DESCRIPTION}}`: Pasted target JD text

#### System Instruction (P2)
```text
Extract and normalize technical skills, tools, architectural concepts, certifications, and seniority signals from both the Target Job Description and the Candidate Resume.
Treat synonymous surface forms as equivalent entities during matching (e.g., "React" / "ReactJS" / "React.js"; "CI/CD" / "Continuous Integration"; "Postgres" / "PostgreSQL"; "LLM APIs" / "Gemini" / "OpenAI"). Preserve qualifiers such as "(Basic)" or years of tenure when assessing proficiency depth.
```

#### User Template (P2)
```text
Normalize technical entities from the following inputs:

TARGET JOB DESCRIPTION:
{{TARGET_JOB_DESCRIPTION}}

CANDIDATE RESUME:
{{CANDIDATE_RESUME}}
```

#### Sample Run (P2)
- **Input**: `sample_resume_fullstack.txt` vs. `sample_jd_frontend_ai.txt`
- **Normalized Overlap**:
  - Matched Entities: `React.js`, `Tailwind CSS`, `JavaScript`, `Python`, `REST APIs`, `Docker (Basic)`, `Client-side PDF parsing`, `Prompt Engineering`, `Agile`
  - Under-Indexed / Missing Entities: `TypeScript`, `3+ years experience` (candidate is an intern), `CI/CD pipelines`, `Jest`, `Playwright`, `Strict JSON schemas`

---

### P3: Missing & Under-Indexed ATS Keyword Detector

- **Objective**: Identify high-priority keywords, credentials, or production practices emphasized in the JD that are absent or insufficiently evidenced in the resume.
- **Variables**:
  - `{{JD_ENTITIES}}`: Normalized mandatory & preferred JD terms
  - `{{RESUME_ENTITIES}}`: Normalized candidate terms
  - `{{MAX_KEYWORDS}}`: `7` (UI cap for clean tag rendering in `#missing-keywords-container`)

#### System Instruction (P3)
```text
Compare normalized JD requirements against candidate resume evidence. Return a concise array (`missing_keywords`) of high-signal skills, frameworks, testing tools, or qualifications emphasized in the JD that are missing or under-indexed in the resume. Order items from highest ATS screening impact to lowest, avoiding stopword noise or duplicate variants.
```

#### User Template (P3)
```text
Identify missing or under-indexed ATS keywords for the candidate:

JD_REQUIREMENTS:
{{JD_ENTITIES}}

CANDIDATE_PROFILE:
{{RESUME_ENTITIES}}
```

#### Sample Run (P3)
- **Input**: `sample_resume_fullstack.txt` vs. `sample_jd_frontend_ai.txt`
- **Sample Output (`missing_keywords`)**:
```json
[
  "TypeScript",
  "Jest",
  "Playwright",
  "CI/CD Pipelines",
  "Structured JSON Schemas",
  "3+ Years Frontend Experience"
]
```

---

### P4: Quantitative ATS Match Score & Executive Summary (50/30/20 Weighted Rubric)

- **Objective**: Compute a calibrated integer `match_score` (0–100) and a crisp executive `summary` grounded in the 50/30/20 rubric.
- **Scoring Rubric**:
  1. **Core Technical Skills & Stack Overlap (50%)**: Coverage of required languages, frameworks, APIs, and domain fundamentals.
  2. **Domain, Project & Experience Relevance (30%)**: Seniority alignment (e.g., Intern vs. Senior 3+ years), project complexity, and production ownership.
  3. **Tooling, Testing, CI/CD & Soft-Skill Alignment (20%)**: Automated testing (`Jest`, `Playwright`), containerization (`Docker`), `CI/CD`, and structured communication (`STAR`/`STAB`, agile collaboration).
- **Variables**:
  - `{{MATCHED_ENTITIES}}`: Verified overlaps from P2
  - `{{MISSING_KEYWORDS}}`: Gaps identified in P3

#### System Instruction (P4)
```text
Compute an integer `match_score` from 0 to 100 using the weighted rubric:
- 50% Core Technical Skills & Stack Overlap
- 30% Domain, Project & Experience Relevance (penalize significant seniority mismatches such as intern-level tenure applying for 3+ year senior roles)
- 20% Tooling, Testing, CI/CD & Soft-Skill Alignment

Write a 2–3 sentence `summary` explaining why the candidate earned this score, citing verified strengths and the primary blockers to a higher ATS rank.
```

#### User Template (P4)
```text
Score and summarize candidate fit using the 50/30/20 ATS rubric:

MATCHED_SIGNALS: {{MATCHED_ENTITIES}}
MISSING_KEYWORDS: {{MISSING_KEYWORDS}}
TARGET_JD: {{TARGET_JOB_DESCRIPTION}}
RESUME: {{CANDIDATE_RESUME}}
```

#### Sample Run (P4)
- **Input**: `sample_resume_fullstack.txt` vs. `sample_jd_frontend_ai.txt`
- **Sample Output**:
```json
{
  "match_score": 74,
  "summary": "The candidate aligns well on core frontend technologies (React.js, Tailwind CSS, JavaScript) and directly relevant AI/PDF-parsing project work. However, the score is moderated by an internship-level tenure against a 3+ year senior requirement and missing production signals in TypeScript, CI/CD pipelines, and automated testing (Jest/Playwright)."
}
```

---

### P5: Four-Pillar SWOT Candidate Interview Strategy

- **Objective**: Transform raw ATS findings into an actionable four-quadrant SWOT dossier (`strengths`, `weaknesses`, `opportunities`, `threats`) usable by both recruiters and candidates.
- **Variables**:
  - `{{MATCH_SCORE}}`: Integer score from P4
  - `{{MISSING_KEYWORDS}}`: Missing terms from P3
  - `{{CANDIDATE_RESUME}}`: Source resume text
  - `{{TARGET_JOB_DESCRIPTION}}`: Source JD text

#### System Instruction (P5)
```text
Synthesize the evaluation into a four-pillar `swot_report` object with concise, evidence-backed prose for each key:
- `strengths`: Core technical competencies and verified project/work alignments with the JD.
- `weaknesses`: Explicit skill gaps, basic-only proficiency qualifiers, missing tooling, or seniority shortfalls.
- `opportunities`: Concrete interview talking points, architectural trade-offs, metric quantification, and resume edits to improve shortlisting odds.
- `threats`: Competitive applicant risks where peers may hold deeper production tenure, stricter type-safety experience, or end-to-end DevOps ownership.
```

#### User Template (P5)
```text
Generate the four-pillar SWOT candidate dossier:

SCORE: {{MATCH_SCORE}}
MISSING_KEYWORDS: {{MISSING_KEYWORDS}}
TARGET_JD: {{TARGET_JOB_DESCRIPTION}}
CANDIDATE_RESUME: {{CANDIDATE_RESUME}}
```

#### Sample Run (P5)
- **Sample Output (`swot_report`)**:
```json
{
  "strengths": "Verified hands-on experience with React.js, Tailwind CSS, JavaScript, Python, and REST API integration, directly reinforced by building an ATS Resume Screener using client-side document parsing and prompt engineering.",
  "weaknesses": "Lacks explicit TypeScript experience, automated testing frameworks (Jest, Playwright), and CI/CD pipeline ownership; Docker is listed only as '(Basic)', and current tenure is internship-level against a 3+ year senior threshold.",
  "opportunities": "Quantify resume impact metrics (e.g., PDF parsing latency or prompt accuracy gains), highlight how strict JSON schema outputs were engineered in the ATS project, and add unit/E2E tests to the portfolio repository before technical screening.",
  "threats": "Competing senior applicants will present multi-year production TypeScript codebases, automated CI/CD release governance, and full Playwright/Jest test coverage."
}
```

---

### P6: Strict JSON Schema Validator & UI Payload Formatter

- **Objective**: Enforce structural compliance at the Gemini API boundary so `JSON.parse(rawText)` in [`index.html`](../index.html) never fails due to Markdown wrappers, missing keys, or type mismatches.
- **Model Settings**: `temperature: 0.2`, `responseMimeType: "application/json"`, `responseSchema` (defined in [`prompts/versions/v4_final_schema.json`](versions/v4_final_schema.json)).
- **Variables**:
  - `{{RAW_EVALUATION_PAYLOAD}}`: Combined output from P1–P5

#### System Instruction (P6)
```text
Return STRICT JSON complying with the specified schema without Markdown fences.
Required top-level keys: `match_score` (INTEGER 0-100), `summary` (STRING), `missing_keywords` (ARRAY of STRING), and `swot_report` (OBJECT requiring `strengths`, `weaknesses`, `opportunities`, `threats` as STRINGs).
```

#### User Template (P6)
```text
Serialize the complete ATS & SWOT evaluation strictly according to generationConfig.responseSchema.
```

#### Sample Run (P6 Full Validated JSON Payload)
```json
{
  "match_score": 74,
  "summary": "The candidate aligns well on core frontend technologies (React.js, Tailwind CSS, JavaScript) and directly relevant AI/PDF-parsing project work. However, the score is moderated by an internship-level tenure against a 3+ year senior requirement and missing production signals in TypeScript, CI/CD pipelines, and automated testing (Jest/Playwright).",
  "missing_keywords": [
    "TypeScript",
    "Jest",
    "Playwright",
    "CI/CD Pipelines",
    "Structured JSON Schemas",
    "3+ Years Frontend Experience"
  ],
  "swot_report": {
    "strengths": "Verified hands-on experience with React.js, Tailwind CSS, JavaScript, Python, and REST API integration, directly reinforced by building an ATS Resume Screener using client-side document parsing and prompt engineering.",
    "weaknesses": "Lacks explicit TypeScript experience, automated testing frameworks (Jest, Playwright), and CI/CD pipeline ownership; Docker is listed only as '(Basic)', and current tenure is internship-level against a 3+ year senior threshold.",
    "opportunities": "Quantify resume impact metrics (e.g., PDF parsing latency or prompt accuracy gains), highlight how strict JSON schema outputs were engineered in the ATS project, and add unit/E2E tests to the portfolio repository before technical screening.",
    "threats": "Competing senior applicants will present multi-year production TypeScript codebases, automated CI/CD release governance, and full Playwright/Jest test coverage."
  }
}
```
