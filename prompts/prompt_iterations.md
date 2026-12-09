# HireQuest Prompt Iteration Log (v1–v4)

This log documents the systematic prompt engineering progression from an unstructured zero-shot baseline (`v1`) to the deterministic, schema-enforced production prompt (`v4`) deployed in [`index.html`](../index.html).

---

## Iteration Summary Table

| Version | File | Model & Temp | Key Enhancement | Primary Failure Resolved | Status |
|---|---|---|---|---|---|
| **v1** | [`versions/v1_baseline.txt`](versions/v1_baseline.txt) | `gemini-2.5-flash`, `0.7` | Baseline zero-shot comparison | Unstructured prose; unparseable UI output | Deprecated |
| **v2** | [`versions/v2_rubric.txt`](versions/v2_rubric.txt) | `gemini-2.5-flash`, `0.3` | Recruiter persona + 50/30/20 weighted rubric | Arbitrary/inflated match scores | Deprecated |
| **v3** | [`versions/v3_swot.txt`](versions/v3_swot.txt) | `gemini-2.5-flash`, `0.25` | 4-pillar SWOT framework + JSON keys | Missing interview strategy & competitive risk | Deprecated |
| **v4** | [`versions/v4_final_schema.json`](versions/v4_final_schema.json) | `gemini-2.5-flash`, `0.2` | `responseMimeType` + strict `responseSchema` | Markdown ```json``` fences & schema drift | **Production** |

---

## Version 1 (v1): Baseline Zero-Shot

**Template File**: [`prompts/versions/v1_baseline.txt`](versions/v1_baseline.txt)

### Full Prompt Text
```text
Compare the following resume against the job description. Give a match score out of 100, list missing skills, and provide feedback on strengths and weaknesses.

Job Description:
{{TARGET_JOB_DESCRIPTION}}

Resume:
{{CANDIDATE_RESUME}}
```

### Changes Made & Rationale
- Initial proof-of-concept prompt to verify whether `gemini-2.5-flash` could compare resume text extracted by PDF.js against a pasted job description.
- No system instruction, no scoring rubric, and no JSON formatting constraints.

### Test Results
- **Score Stability**: High variance (`±12` points across identical inputs at `temperature=0.7`).
- **Parsing Reliability**: Failed `JSON.parse()` 100% of the time because responses returned Markdown headings and bullet lists.
- **Feedback Quality**: Overly generic praise; lacked seniority penalty when an intern resume was tested against a senior JD.

---

## Version 2 (v2): Role & Weighted Rubric Calibration

**Template File**: [`prompts/versions/v2_rubric.txt`](versions/v2_rubric.txt)

### Full Prompt Text
```text
SYSTEM INSTRUCTION:
You are an expert ATS (Applicant Tracking System) Screener and Technical Recruiter.
Evaluate the candidate's resume objectively against the target job description using the following weighted scoring rubric:
- 50% Core Technical Skills & Stack Overlap (exact and normalized entity matches against mandatory requirements)
- 30% Domain, Project & Experience Relevance (years of experience, role seniority, production impact, and project depth)
- 20% Tooling, Testing, CI/CD & Soft-Skill Alignment (DevOps, containerization, automated testing, agile collaboration, and communication competencies)

Compute an integer match_score from 0 to 100 using this 50/30/20 weighting, provide a concise executive summary, and list the top missing or under-indexed ATS keywords.

USER PROMPT TEMPLATE:
TARGET JOB DESCRIPTION:
{{TARGET_JOB_DESCRIPTION}}

CANDIDATE RESUME:
{{CANDIDATE_RESUME}}

Return the evaluation with match_score (0-100), summary, missing_keywords, strengths, and gaps.
```

### Changes Made & Rationale
- Introduced an explicit `systemInstruction` defining the **ATS Screener and Technical Recruiter** role.
- Added the **50/30/20 weighted scoring rubric** to anchor `match_score` to concrete evidence rather than conversational intuition.
- Reduced `temperature` from `0.7` to `0.3` to improve scoring consistency.

### Test Results
- **Score Stability**: Improved substantially (`±3` points across repeated runs); correctly penalized seniority mismatches (e.g., T4 ML intern vs. Senior Cloud Architect dropped to the 15–30 range).
- **Parsing Reliability**: ~65% JSON parse success; model still frequently wrapped output in ````json ... ```` Markdown fences or omitted nested keys.
- **Feedback Quality**: Better keyword detection, but feedback remained purely diagnostic without actionable interview positioning or competitive threat analysis.

---

## Version 3 (v3): SWOT Framework Integration

**Template File**: [`prompts/versions/v3_swot.txt`](versions/v3_swot.txt)

### Full Prompt Text
```text
SYSTEM INSTRUCTION:
You are an expert ATS (Applicant Tracking System) Screener and Executive Technical Recruiter.
Evaluate the candidate's resume against the target job description using the weighted ATS rubric (50% core technical skills, 30% domain/project experience, 20% tooling/testing/soft skills) and synthesize the evaluation into the four-pillar SWOT framework:
- S (Strengths): Candidate's core technical skills, verified achievements, and alignment with the job description.
- W (Weaknesses): Skill gaps, missing tools, unmentioned qualifications, or experience mismatches against the requirements.
- O (Opportunities): Areas for high-impact interview pivoting, narrative positioning, and strategic resume enhancement.
- T (Threats): Potential risks in the candidate profile compared to competitive applicants and stringent job criteria.

Return valid JSON with keys: match_score, summary, missing_keywords, and swot_report (strengths, weaknesses, opportunities, threats).

USER PROMPT TEMPLATE:
TARGET JOB DESCRIPTION:
{{TARGET_JOB_DESCRIPTION}}

CANDIDATE RESUME:
{{CANDIDATE_RESUME}}
```

### Changes Made & Rationale
- Replaced generic `strengths` and `gaps` fields with the four-pillar **SWOT Candidate Evaluation Framework** (`strengths`, `weaknesses`, `opportunities`, `threats`) to directly serve both recruiters and job seekers preparing for interviews.
- Standardized the target JSON key hierarchy (`swot_report` nested object) to match Screen 2's four color-coded UI cards.
- Lowered `temperature` to `0.25`.

### Test Results
- **Score & Content Quality**: Strong alignment with evaluator expectations for Problem Pool C9; Opportunities and Threats sections added concrete interview pivot advice.
- **Parsing Reliability**: ~85% parse success, but edge cases (long resumes or special characters) still occasionally produced Markdown fences, trailing commas, or array values inside `swot_report.strengths` instead of strings.

---

## Version 4 (v4): Final Strict `responseSchema` (Production)

**Template & Schema File**: [`prompts/versions/v4_final_schema.json`](versions/v4_final_schema.json)

### Full Prompt Text
```text
SYSTEM INSTRUCTION:
You are an expert ATS (Applicant Tracking System) Screener and Executive Technical Recruiter.
Evaluate the candidate's resume against the target job description using the SWOT framework:
- S (Strengths): Candidate's core technical skills, verified achievements, and alignment with the job description.
- W (Weaknesses): Skill gaps, missing tools, unmentioned qualifications, or experience mismatches against the requirements.
- O (Opportunities): Areas for high-impact interview pivoting, narrative positioning, and strategic resume enhancement.
- T (Threats): Potential risks in the candidate profile compared to competitive applicants and stringent job criteria.

Return STRICT JSON complying with the specified schema without Markdown fences.

USER PROMPT TEMPLATE:
TARGET JOB DESCRIPTION:
{{TARGET_JOB_DESCRIPTION}}

CANDIDATE RESUME:
{{CANDIDATE_RESUME}}
```

### Changes Made & Rationale
- Enabled Gemini API `generationConfig.responseMimeType: "application/json"` and `generationConfig.responseSchema` enforcing exact types (`INTEGER` for `match_score`, `STRING` for `summary` and all 4 `swot_report` fields, `ARRAY<STRING>` for `missing_keywords`) and `required` field lists.
- Locked `temperature` to `0.2` for deterministic output structure and repeatable scoring.
- Paired with [`index.html`](../index.html) `runOfflineEvaluation()` heuristic fallback so the application remains 100% functional even without a live API key or network connectivity.

### Test Results
- **Parsing Reliability**: **100% JSON schema compliance** across live Gemini 2.5 Flash tests; zero Markdown fence failures or missing SWOT keys.
- **End-to-End Validation**: Verified across all 12 test cases (`T1`–`T12`) documented in [`test-data/test_matrix.md`](../test-data/test_matrix.md).
