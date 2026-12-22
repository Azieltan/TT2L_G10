# TT2L_G10 — 4-Member End-to-End Workload Allocation

**Course:** CDS6214 Data Science Fundamentals (Semester 2630)  
**Tutorial / Group:** TT2L (*Real Estate & Housing Market*) — `TT2L_G10`  
**Contribution Split:** 25% each (4 equal, non-overlapping end-to-end blocks)  
**Guiding Principle:** Each member owns **complete, self-contained parts** across the entire workflow (analysis/narrative, slides, speaking segment, and non-code QA/documentation/submission tasks) — no single part is split into fragments to merge later.

---

## 1. End-to-End Ownership Matrix

| Member (Student ID) | Owned Block (Complete) | Notebook Sections (`TT2L_G10_Notebook.ipynb`) | PPT Slides (`TT2L_G10_Presentation.pptx`) | Video Segment (`doc/presentation_script.md`) | Non-Code / Documentation / QA / Submission Tasks |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Aziel Tan Zheng Chuan** (`261UC240LY`) | **Part A — Problem Framing, Literature & Submission Lead** | README (Cell 0), Section 1 (Introduction, Problem Statement & Literature Review), Section 2 (Data Source & Understanding), References (APA style) | Slides 1–4 (Title, Background, Dataset Scope, 4-Question Pipeline) | **Speaker 1** (~2 min 15 sec) | Maintain tutor approval & Kaggle `CC BY-NC 4.0` license records; audit APA citation consistency; upload final Unlisted YouTube video & insert link into Notebook README; submit final non-zipped files on eBwise |
| **See Wing Kit** (`261UC240PJ`) | **Part B — Data Quality, Preprocessing, Reproducibility & EDA Lead** | Environment setup & single-load relative path fallback (Cell 1), Section 3 (Initial Checks), Section 4 (Cleaning, Imputation Validation & `past_rates` Aggregation), Section 5 (EDA & Visuals), Final Self-Checklist (Cell 26) | Slides 5–8 (Data Audit, Preprocessing Validation, Univariate EDA, Submarkets & Seasonality) | **Speaker 2** (~2 min 20 sec) | Maintain GitHub repo & `TT2L_G10_Requirements.txt`; run clean-room end-to-end `nbconvert --execute` reproducibility check; coordinate full-group video recording & audio/screen quality check (≤10 min total) |
| **Chia Yuen Ping** (`251UC25063`) | **Part C — Q1 Inference, Q2 Clustering & Q3 Pattern Mining Lead** | Section 6.1 (Q1 Kruskal-Wallis, Bonferroni Mann-Whitney U & Cliff's delta), Section 6.2 (Q2 Leakage-Free PCA + K-Means), Section 6.3 (Q3 Dual-Track FP-Growth), Section 8 (Q1–Q3 Answers & Visuals) | Slides 9–11 (Q1 Effect Sizes, Q2 Asset Tiers, Q3 Amenity Rules) | **Speaker 3** (~2 min 20 sec) | Document methodological justification for Q1–Q3 (why non-parametric, why leakage-free, why dual-track mining); verify numeric consistency of Q1–Q3 stats across Notebook, PPT, and script |
| **Mojtaba Mohamed Khairalla Mohamed** (`241UC240V8`) | **Part D — Q4 Modeling, Diagnostics, Insights & Limitations Lead** | Section 6.4 (Q4 Hedonic Regression Benchmark), Section 7 (5-Fold CV, VIF, Residuals & Permutation Importance), Section 8 (Q4 Answer), Section 9 (Results & Actionable Insights), Section 10 (Conclusions & Limitations) | Slides 12–15 (Q4 Benchmark, Diagnostics & Importance, Insights & Caution, Conclusions & Limitations) | **Speaker 4** (~2 min 20 sec) | Review modeling assumptions & correlation-vs-causality disclaimer; refine real-estate investor/host recommendations; verify Q4 metrics, limitations, and reflection align across Notebook, PPT, and script |

---

## 2. Clean Collaboration Rules (Avoid Merge Conflicts)

- **One Owner per Section:** Never have two members editing the same Notebook section or the same PPT slide simultaneously.
- **No Raw Data in Git:** Keep `airbnb market data/` local only (`.gitignore` already excludes `*.parquet`, `*.csv`, and course PDFs).
- **Notebook Edits:** Before modifying `TT2L_G10_Notebook.ipynb` or `TT2L_G10_Presentation.pptx`, run `git pull origin main` and announce in group chat which owned part is being edited so only one person saves binary/JSON files at a time.

---

## 3. Shared Pre-Submission Checklist (Due: 2027-02-07 23:59 +08:00)

- [x] Official group naming applied (`TT2L_G10_Notebook.ipynb`, `TT2L_G10_Presentation.pptx`, `TT2L_G10_Requirements.txt`) — **See Wing Kit**
- [x] Group member IDs, names, and contributions filled in Notebook README & PPT Slide 1 — **See Wing Kit**
- [ ] All 4 members review and rehearse their assigned slides & script (target total **~9 min 15 sec**, strictly **≤ 10 min**) — **All Members**
- [ ] Record group presentation with **all 4 members appearing on camera** and clear audio/screen capture — **See Wing Kit** (coordination) & **All Members**
- [ ] Upload recording to YouTube as **Unlisted**, verify playback in incognito/logged-out browser, paste link into Notebook README, and re-run final save — **Aziel Tan Zheng Chuan**
- [ ] Final clean-room check: Notebook runs top-to-bottom without errors using relative paths only — **See Wing Kit**
- [ ] Upload `.ipynb`, `.pptx`, and `.txt` **individually (NOT zipped, NO dataset files)** to eBwise before **2027-02-06** (24h buffer) — **Aziel Tan Zheng Chuan**
