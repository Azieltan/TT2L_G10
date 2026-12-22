# TT2L_G10 — Malaysia Urban Residential Short-Term Rental (STR) Market Analysis

**Course:** CDS6214 Data Science Fundamentals (Semester 2630)  
**Tutorial Section:** TT2L (*Real Estate & Housing Market*)  
**Group:** TT2L_G10  

---

## Project Overview

This project analyzes Malaysia's urban residential short-term rental (STR) market (`3,752` intact `MYR` properties across 14 cities and `44,422` monthly panel records from Feb 2025 to Jan 2026) using a sequential four-technique data science pipeline:

1. **Q1 — Statistical Inference & Effect Sizes:** `Kruskal-Wallis H`, Bonferroni-adjusted `Mann-Whitney U`, and `Cliff's delta` / `epsilon-squared` separating statistical significance from practical real-estate impact.
2. **Q2 — Unsupervised Market Segmentation:** Leakage-free `StandardScaler + PCA + K-Means (K = 3)` clustering on structural capacity and operational velocity (excluding rate/RevPAR).
3. **Q3 — Pattern Mining:** `FP-Growth` association rule mining identifying residential amenity and host combinations driving Top-25% RevPAR (`>= RM 74.33`).
4. **Q4 — Hedonic Nightly Rate Regression:** 5-fold cross-validated comparison of `OLS`, `Ridge`, `Random Forest`, and tuned `HistGradientBoosting` (`Test R² = 0.7868`, `MYR MAE = RM 66.65`; `R² = 0.7988`, `MAE = RM 61.28` excluding 99.5th-pct extreme outliers), with VIF checks, residual diagnostics, and permutation feature importance.

---

## Repository Contents

- [`TT2L_G10_Notebook.ipynb`](TT2L_G10_Notebook.ipynb) — Complete end-to-end Jupyter Notebook (README, literature review, single-load cleaning, EDA, Q1–Q4 pipeline, evaluation, insights, APA references).
- [`TT2L_G10_Presentation.pptx`](TT2L_G10_Presentation.pptx) — 15-slide executive presentation deck.
- [`TT2L_G10_Requirements.txt`](TT2L_G10_Requirements.txt) — Python dependencies.
- [`Airbnb_项目数据初步整理.md`](Airbnb_%E9%A1%B9%E7%9B%AE%E6%95%B0%E6%8D%AE%E5%88%9D%E6%AD%A5%E6%95%B4%E7%90%86.md) — Dataset audit report & methodology notes.
- [`doc/presentation_script.md`](doc/presentation_script.md) — 4-speaker <10-minute presentation script.
- [`doc/workload_allocation.md`](doc/workload_allocation.md) — 4-member end-to-end workload & non-code responsibility matrix.
- [`doc/project_progress.md`](doc/project_progress.md) — Stage-by-stage project log.

---

## Team & Workload Allocation (25% Each — End-to-End Ownership)

Full breakdown in [`doc/workload_allocation.md`](doc/workload_allocation.md):

| Member | Student ID | Owned Block | Slides / Speaker |
| :--- | :--- | :--- | :--- |
| Aziel Tan Zheng Chuan | `261UC240LY` | Part A: Problem framing, APA literature review, data governance, YouTube upload & eBwise submission | Slides 1–4 (Speaker 1) |
| See Wing Kit | `261UC240PJ` | Part B: Cleaning, imputation validation, `past_rates` aggregation, EDA, reproducibility QA & video recording | Slides 5–8 (Speaker 2) |
| Chia Yuen Ping | `251UC25063` | Part C: Q1 non-parametric inference, Q2 PCA+K-Means clustering, Q3 FP-Growth & Q1–Q3 narrative QA | Slides 9–11 (Speaker 3) |
| Mojtaba Mohamed Khairalla Mohamed | `241UC240V8` | Part D: Q4 regression & diagnostics, actionable insights, limitations & causality review | Slides 12–15 (Speaker 4) |

---

## Dataset Setup (Required Before Running Notebook)

Raw dataset files are excluded from this repository in accordance with Kaggle CC BY-NC 4.0 terms and course submission rules:

1. Download **Airbnb Market Data: Asia-Pacific** from Kaggle:  
   https://www.kaggle.com/datasets/jasonairroi/airbnb-market-data-asia-pacific
2. Extract `listings.parquet` and `past_rates.parquet` into `./airbnb market data/` at the root of this repository.
3. Install dependencies and run top-to-bottom:
   ```bash
   pip install -r TT2L_G10_Requirements.txt
   jupyter nbconvert --to notebook --execute --inplace TT2L_G10_Notebook.ipynb
   ```
