# HireQuest: ATS & SWOT Evaluator

**HireQuest** is an AI-powered applicant tracking system (ATS) screener and SWOT candidate evaluation tool built as a lightweight, high-performance web application. Designed for early-career developers, university students, and technical recruiters, HireQuest extracts plain text from resumes client-side, analyzes alignment against target job descriptions, computes quantifiable match ratings, identifies under-indexed skills, and generates an actionable Strengths, Weaknesses, Opportunities, and Threats (SWOT) candidate dossier.

---

## Academic Context & Problem Pool

- **Institution**: Bennett University
- **Course**: Prompt Engineering Mini-Project
- **Problem Pool**: C9 (Resume Feedback Against a Job Description)

---

## Developer Team

| Member Name | Student ID |
|---|---|
| **Daksh Kasana** | `s24cseu2714` |
| **Rohit Gangwar** | `s24cseu2533` |
| **Vabhravi Vashishth** | `s24cseu2534` |
| **Abhigyan Manit Jha** | `s24cseu0622` |
| **Saivats** | `s24cseu1436` |
| **Vishesh Agarwal** | `s24cseu2521` |

---

## Repository Structure

```text
HireQuest/
├── index.html                          # Main web application (Tailwind CSS, PDF.js, Gemini API + offline UI runtime)
├── pixel_bg.jpg                        # 16-bit retro pixel landscape backdrop asset
├── config.example.js                   # Template for configuring Gemini API credentials (copy to config.js)
├── .gitignore                          # Ignores sensitive config.js, .env, and *.local files
├── README.md                           # Project overview, structure tree, and run instructions
├── backend/
│   └── ats_helper.py                   # Python text normalization, tokenization, and Jaccard/coverage scoring utilities
├── core/
│   └── string_matcher.cpp              # High-performance C++ KMP string search & frequency indexing utility
├── prompts/
│   ├── final_prompts.md                # Full P1-P6 prompt pipeline, model settings (temp=0.2), and sample runs
│   ├── prompt_iterations.md            # Iterative engineering log across v1, v2, v3, and v4
│   └── versions/
│       ├── v1_baseline.txt             # v1 zero-shot baseline prompt
│       ├── v2_rubric.txt               # v2 recruiter persona + 50/30/20 weighted rubric prompt
│       ├── v3_swot.txt                 # v3 4-pillar SWOT integration prompt
│       └── v4_final_schema.json        # v4 production Gemini 2.5 Flash configuration & strict responseSchema
├── test-data/
│   ├── test_matrix.md                  # Validated 12-case test matrix (T1-T12) covering normal, edge, and invalid inputs
│   ├── test_cases.json                 # Machine-readable test suite specification and Pass/Fail results
│   └── samples/
│       ├── sample_resume_fullstack.txt # Sample full-stack intern resume (T1)
│       ├── sample_resume_ml_intern.txt # Sample ML/Python intern resume (T2 & T4)
│       ├── sample_jd_frontend_ai.txt   # Sample Senior Frontend & AI Engineer JD (T1 & T3)
│       ├── sample_jd_python_ml.txt     # Sample Junior Python & ML Engineer JD (T2)
│       └── sample_jd_senior_cloud.txt  # Sample Senior Cloud & DevOps Architect JD (T4)
└── docs/
    ├── README_DOCS.md                  # Documentation index, 6-step workflow, and PDF report placement guide
    └── architecture_and_evaluation.md  # User personas, system layers, and Milestone 2 feedback trace
```

---

## Key Features & Evaluation Engines

### 1. Client-Side PDF Parsing (PDF.js CDN)
- Parses PDF documents directly within the browser using Mozilla's PDF.js library (`v3.11.174`).
- Eliminates server file transfer overhead, preserves candidate privacy, and warns users if a PDF appears to be a scanned image (`<= 20` extractable characters).
- Provides an optional plain-text pasting fallback and built-in sample loaders.

### 2. Live LLM Inference (`gemini-2.5-flash`)
- Interfaces directly with Google's `gemini-2.5-flash` model via REST API (`temperature: 0.2`).
- Implements strict JSON schema definitions (`responseMimeType: "application/json"` with `responseSchema`) ensuring predictable, parseable output structures without Markdown fences.
- Generates numeric match ratings (`0–100`), executive summaries, missing keyword tags, and targeted SWOT breakdowns.

### 3. SWOT Evaluation Framework
- **Strengths [S]**: Highlights candidate's verified core proficiencies and clear alignment with JD requirements.
- **Weaknesses [W]**: Identifies explicit skill deficits, missing frameworks, or unmentioned credentials.
- **Opportunities [O]**: Recommends strategic interview talking points, architectural trade-offs, and resume enhancements.
- **Threats [T]**: Flags competitive market risks and areas where other applicants may present stronger tenure.

### 4. Built-in Offline Simulation Mode
- Operates automatically when `config.js` is omitted, holds the placeholder key, or when an API request fails/is offline.
- Executes client-side heuristic keyword extraction and corpus cross-matching so the interface remains operational in all environments.

### 5. Retro 8-Bit Pixel Aesthetic
- Custom typography using Google Fonts (`Press Start 2P` headers, `VT323` body text).
- Translucent frosted glass card overlay (`rgba(255, 255, 255, 0.88)` with `backdrop-filter: blur(8px)`).
- Tactile pixelated action buttons and segmented 10-cell score meters.

---

## Running Live API Mode vs. Offline Simulation Mode

### Option A: Offline Simulation Mode (Zero Setup)
1. Open `index.html` directly in any modern browser, or serve the root directory locally:
   ```bash
   python -m http.server 8000
   ```
   *(or `npx serve .`)*
2. Do **not** configure a `config.js` API key (or leave `config.example.js` uncopied).
3. Click **`[LOAD SAMPLE RESUME]`** and **`[LOAD SAMPLE JD]`** (or upload a `.pdf`), then click **`EXECUTE HIREQUEST [GO!]`**.
4. Screen 2 displays the **`OFFLINE SIMULATION MODE`** badge using the built-in client-side heuristic engine.

### Option B: Live Gemini 2.5 Flash API Mode
1. Copy `config.example.js` to `config.js` in the repository root:
   ```bash
   cp config.example.js config.js
   ```
2. Open `config.js` (which is ignored by `.gitignore`) and replace `"YOUR_GEMINI_API_KEY_HERE"` with your valid Google Gemini API key.
3. Open `index.html` in your browser (or via `python -m http.server 8000`).
4. Run an evaluation; Screen 2 will display the **`GEMINI 2.5 FLASH (API)`** badge with schema-validated output from `gemini-2.5-flash`. If the key is invalid or network is unreachable, HireQuest automatically falls back to Offline Simulation Mode.

### Static Cloud Hosting
Deploy directly to GitHub Pages, Vercel, or Netlify by pointing the root directory to `index.html`.
