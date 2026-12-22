# TT2L_G10 — 4-Member End-to-End Workload Allocation

**Course:** CDS6214 Data Science Fundamentals (Semester 2630)  
**Tutorial / Group:** TT2L (*Real Estate & Housing Market*) — `TT2L_G10`  
**Group Leader:** Aziel Tan Zheng Chuan (`261UC240LY`)  
**Contribution Split:** 25% each (4 balanced, non-overlapping end-to-end blocks)  
**Guiding Principle:** Each member owns **complete, self-contained deliverables** (no single Notebook section or deck is split into fragments to merge later). All 15 PPT slides are owned by a single member for consistent visual style.

---

## 1. End-to-End Ownership Matrix

| Member (Student ID) | Role & Owned Block | Notebook Sections (`TT2L_G10_Notebook.ipynb`) | Approx. Code | Owned Deliverables & Non-Code Responsibilities | Speaking Segment (`doc/presentation_script.md`) |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Aziel Tan Zheng Chuan** (`261UC240LY`) | **Leader · Part A** — Problem Framing, Literature & Submission | README (Cell 0), Section 1 (Introduction, Problem Statement & APA Literature Review), Section 2 (Data Source & Understanding), References (APA) | ~45 lines | Group Leader coordination & timeline tracking; maintain tutor approval & Kaggle `CC BY-NC 4.0` license records; APA citation audit; upload final Unlisted YouTube video & insert link into Notebook README; upload final non-zipped files on eBwise | Slides 1–4 (~2 min 15 sec) |
| **See Wing Kit** (`261UC240PJ`) | **Part B** — EDA, Full Slide Deck, Reproducibility & Video QA | Section 5 (EDA & Visualizations), Final Self-Checklist (Cell 26) | ~110 lines | **Single owner of all 15 slides** (`TT2L_G10_Presentation.pptx`) for unified visual design; maintain GitHub repo & `TT2L_G10_Requirements.txt`; clean-room end-to-end `nbconvert --execute` check; coordinate full-group video recording & audio/screen QA (≤10 min total) | Slides 7–8 + 14 (~1 min 45 sec) |
| **Chia Yuen Ping** (`251UC25063`) | **Part C** — Data Engineering, Synthesis & Limitations | Environment setup & relative path fallback (Cell 1), Section 3 (Initial Data Checks), Section 4 (Cleaning, Imputation Validation & `past_rates` Aggregation), Section 8 (Four Questions Summary), Section 9 (Results & Interpretation), Section 10 (Conclusions & Limitations) | ~284 lines | Audit data traps (split rows, 300-listing city cap, missingness mechanism); verify pre/post imputation validation & longitudinal aggregation; write narrative synthesis & honest data limitations *(no PPT design or admin/video editing)* | Slides 5–6 + 15 (~1 min 45 sec) |
| **Mojtaba Mohamed Khairalla Mohamed** (`241UC240V8`) | **Part D** — Modeling & Deeper Analysis (Q1–Q4) + Evaluation | Section 6 (Q1 Kruskal-Wallis/Cliff's delta, Q2 Leakage-Free PCA + K-Means, Q3 Dual-Track FP-Growth, Q4 Hedonic Regression Benchmark), Section 7 (5-Fold CV, Tuning, VIF, Residual Diagnostics & Permutation Importance) | ~428 lines | Pure technical ownership of all four analytical methods, metric validation, hyperparameter tuning & model assumption checks *(exempt from PPT design, admin, video editing & long narrative synthesis)* | Slides 9–13 (~3 min 30 sec) |

---

## 2. Clean Collaboration Rules (Zero Mid-Part Merges)

- **Single Owner per Deliverable:** `TT2L_G10_Presentation.pptx` is edited exclusively by **See Wing Kit**; `Section 6–7` exclusively by **Mojtaba**; `Section 3–4 & 8–10` exclusively by **Chia Yuen Ping**; `README / Sec 1–2 / References / eBwise` exclusively by **Aziel (Leader)**.
- **No Raw Data in Git:** Keep `airbnb market data/` local only (`.gitignore` excludes `*.parquet`, `*.csv`, and course PDFs).
- **Notebook Edits:** Always run `git pull origin main` before saving `TT2L_G10_Notebook.ipynb` and post in group chat when updating your owned section so only one person writes the JSON file at a time.

---

## 3. Shared Pre-Submission Checklist (Due: 2027-02-07 23:59 +08:00)

- [x] Official group naming applied (`TT2L_G10_Notebook.ipynb`, `TT2L_G10_Presentation.pptx`, `TT2L_G10_Requirements.txt`) — **See Wing Kit**
- [x] Group member IDs, names, and contributions filled in Notebook README & PPT Slide 1 — **See Wing Kit**
- [ ] All 4 members review and rehearse their assigned slides & script (target total **~9 min 15 sec**, strictly **≤ 10 min**) — **All Members**
- [ ] Record group presentation with **all 4 members appearing on camera** and clear audio/screen capture — **See Wing Kit** (coordination) & **All Members**
- [ ] Upload recording to YouTube as **Unlisted**, verify playback in incognito/logged-out browser, paste link into Notebook README, and re-run final save — **Aziel Tan Zheng Chuan (Leader)**
- [ ] Final clean-room check: Notebook runs top-to-bottom without errors using relative paths only — **See Wing Kit**
- [ ] Upload `.ipynb`, `.pptx`, and `.txt` **individually (NOT zipped, NO dataset files)** to eBwise before **2027-02-06** (24h buffer) — **Aziel Tan Zheng Chuan (Leader)**
