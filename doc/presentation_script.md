# Presentation Speaker Script (Max 10 Minutes — 4-Member Allocation)

> **Target Duration:** ~9 minutes 15 seconds (leaves 45s safety margin under the strict **10-minute limit** — exceeding 10 minutes incurs **-10 marks**).  
> **Delivery Rules (Rubric Criteria 8 & 9):**  
> - All group members **must speak and appear on camera** (Unlisted YouTube link placed in Notebook README).  
> - Speak naturally and conversationally—explain **why** each method/metric was chosen and what the numbers mean in real-estate terms rather than reading slides word-for-word.

---

## Speaker 1 — Aziel Tan Zheng Chuan (`261UC240LY`, Leader) (Slides 1–4) — Background, Domain Alignment & Pipeline Design (~2 min 15 sec)

- **Slide 1 (Title — 15s):**  
  Hello everyone, we are Group `G10` from Tutorial `TT2L` (*Real Estate & Housing Market*). Today we present our data science study on Malaysia's urban residential short-term rental market, examining pricing determinants, asset segmentation, and rental yield drivers.
- **Slide 2 (Background & Literature — 40s):**  
  Across Malaysian cities, residential condominiums and landed homes increasingly operate as flexible short-term rental assets. Prior hedonic pricing research—such as Gibbs et al. (2018) and Wang & Nicolau (2017)—shows that property size, amenities, and location shape nightly rates. However, Sainaghi et al. (2021) proved that drivers of nightly rate often diverge from drivers of realized revenue per available night, or RevPAR. Our project bridges that gap for Malaysian property investors, hosts, and housing analysts.
- **Slide 3 (Dataset Scope — 40s):**  
  We use the AirROI *Airbnb Market Data: Asia-Pacific* dataset from Kaggle under CC BY-NC 4.0. It pairs a cross-sectional property table (`listings.parquet`) with 12 months of operational history from February 2025 to January 2026 (`past_rates.parquet`). Focusing on Malaysia gives us **3,752 intact MYR listings** across **14 cities and 9 states**, matched 100% to **44,422 monthly records**, with condominiums and rental apartments forming roughly 60% of the housing stock.
- **Slide 4 (Problem Statement & 4-Question Pipeline — 40s):**  
  To solve our problem without methodological overlap, we designed a sequential 4-technique pipeline: Q1 uses **non-parametric hypothesis tests and Cliff's delta** to separate statistical noise from real impact; Q2 applies **leakage-free PCA + K-Means** to segment supply-side asset tiers; Q3 uses **FP-Growth association rule mining** to discover high-RevPAR amenity bundles; and Q4 compares **linear and gradient-boosted regression** to predict nightly rates and rank drivers.

---

## Speaker 2 — Chia Yuen Ping (`251UC25063`) (Slides 5–6; plus Slide 15) — Data Quality & Preprocessing (~1 min 10 sec)

- **Slide 5 (Data Quality Audit — 35s):**  
  Before modeling, we audited both CSV and Parquet files and caught four critical data traps. First, both files suffer from an upstream multi-line text export bug that split 32 Malaysian listings—removing 40 continuation fragments, 31 truncated rows, and 1 broken record leaves 3,752 intact MYR listings. Second, `ttm_adjusted_occupancy` records zero whenever blocked days equal zero, so we use `ttm_occupancy`. Third, we deduplicated amenity strings per listing (fixing tags like `Wifi` exceeding 100%) and dropped `instant_book` (87.3% missing) and `registration` (near-zero variance).
- **Slide 6 (Preprocessing & Validation — 35s):**  
  Missingness in `bedrooms` (20%) and `guests` (6.4%) is Missing at Random—concentrated in private rooms and studios rather than entire homes. We added missingness flags and applied grouped-median imputation conditioned on `room_type` and `beds`, validating pre- and post-imputation distributions. We also flagged 19 extreme placeholder rates above RM 1,934/night (up to RM 14,704 at 3.3% occupancy) and aggregated longitudinal features from `past_rates`, finishing with 92 features and zero core nulls.
## Speaker 3 — See Wing Kit (`261UC240PJ`) (Slides 7–8; plus Slide 14) — EDA, Submarkets & Practical Insights (~1 min 45 sec: Slides 7–8 ~70s here, Slide 14 ~35s below)

- **Slide 7 (Univariate EDA — 35s):**  
  Let's start with what a typical listing looks like. Nightly rates are heavily right-skewed. The median is about RM 217 a night, but the mean is nearly RM 300 because a few very expensive listings pull it up. That's why we use medians, and why our model predicts the log of the rate. Occupancy is low: the median listing is booked on only about 16% of the year. By property type, landed houses and villas have the highest median RevPAR at about RM 60 a night, versus RM 39 for condos and under RM 14 for private rooms.
- **Slide 8 (Submarkets & 12-Month Pattern — 35s):**

  Now across cities. George Town has the highest median RevPAR at RM 60, and Sepang has the lowest at about RM 25. Landed homes have the highest median RevPAR in 7 of 11 cities with at least 15 landed listings. We grey out groups with fewer than 15 listings, such as Kuala Lumpur landed homes. Month by month, median revenue per listing was highest in December 2025 and lowest in November and January. This is only one year of data, so we treat it as a pattern to test, not a proven seasonal cycle.

---

## Speaker 4 — Mojtaba Mohamed Khairalla Mohamed (`241UC240V8`) (Slides 9–13) — Q1–Q4 Modeling, Tuning & Diagnostics (~3 min 30 sec)

- **Slide 9 (Q1 Hypothesis Tests & Effect Sizes — 50s):**  
  For Q1, Kruskal-Wallis confirms property category has a large effect on nightly rate ($\epsilon^2 = 0.243$) and medium effect on RevPAR ($\epsilon^2 = 0.104$), with Landed Houses outperforming Condos and Apartments (`p_bonf < 0.0001`). More importantly, Cliff's delta prevents us from confusing statistical significance with business value at $n = 3,752$: *Swimming Pool* shows $p = 0.012$ on rate yet a negligible effect ($\delta = -0.065$) and no RevPAR gain. In contrast, *Superhost status* barely changes nightly rate ($\delta = -0.024$) yet boosts median RevPAR by **65%** (RM 47.60 vs. RM 28.90, $\delta = +0.250$) via higher occupancy, while *Free Parking* lifts both rate and RevPAR.
- **Slide 10 (Q2 Leakage-Free Clustering — 45s):**  
  In Q2, we intentionally excluded nightly rate and RevPAR from clustering so our segments remain leakage-free for Q4. PCA + K-Means ($K=3$) reveals three clear operational tiers: Segment 0 (Low-Turnover Compact units, median RevPAR RM 17.90), Segment 1 (High-Turnover Urban Condos, 33% occupancy, median RevPAR **RM 65.20**), and Segment 2 (Large Group Properties, 11 guests, median rate RM 443.40, median RevPAR **RM 65.50**). Remarkably, high-turnover urban condos generate essentially the same RevPAR as large villas at less than half the nightly rate.
- **Slide 11 (Q3 FP-Growth Rules — 45s):**  
  In Q3, FP-Growth shows that generic building perks like Wifi or AC offer zero differentiation. Instead, combining Superhost credibility with practical livability amenities—`Dining table + Free parking + Microwave + Superhost`—doubles the probability of reaching top-quartile RevPAR ($\ge$ RM 74.33), achieving 50.4% confidence and **Lift = 2.02**. Even isolating pure physical amenities without Superhost, `Dining table + Free parking + Microwave` lifts yield odds by **1.48x**. We engineered these high-lift bundle flags directly into Q4.

---

- **Slide 12 (Q4 Regression Benchmark — 40s):**  
  For Q4, we predicted log nightly rate across an 80/20 split with 5-fold cross-validation. Non-linear ensembles beat linear hedonic models by a wide margin: OLS achieves $R^2 = 0.685$ (MYR MAE RM 80.43), Random Forest reaches $0.745$, and after `GridSearchCV` tuning, `HistGradientBoosting` reaches **$R^2 = 0.7868$** with **MAE RM 66.65**. Excluding just two extreme 99.5th-percentile placeholder outliers in the test set lifts $R^2$ to **0.7988** and drops RMSE by 24% to RM 126.19.
- **Slide 13 (Diagnostics & Feature Importance — 35s):**  
  Checking model assumptions, `bedrooms`, `guests`, and `beds` exhibit moderate multicollinearity (VIF 4.15–5.49), supporting our use of regularization and tree splits. Residuals center cleanly around zero, and test permutation importance confirms that guest capacity (`0.226`), micro-location (`latitude` `0.113`, `longitude` `0.038`), `baths`, `property_category`, `rating_overall`, and longitudinal `pr_mean_lead_time` are the top pricing drivers.
### Closing Slides (Edited into Final Flow)
- **Slide 14 — See Wing Kit (`261UC240PJ`) (Actionable Insights & Caution — 35s):**  
  So what can people do with this? Investors should compare RevPAR, not just nightly rate. High-turnover units earn about the same per night as large group homes at less than half the rate. We don't have purchase prices, though, so this is gross revenue, not return on investment. For hosts, Superhost listings and the dining table, parking and microwave bundle are linked with higher RevPAR. December's peak is worth testing in pricing. And our rate model is off by about RM 67 a night on average. All of these are associations, not proof that changing one thing will raise income.
- **Slide 15 — Chia Yuen Ping (`251UC25063`) (Conclusions & Limitations — 30s):**  
  To conclude, we note three honest limitations: major cities cap around 300 listings (a ranked sample rather than a full census), `past_rates` has minor late-year attrition, and we lack floor area or purchase prices to compute net cap-rate ROI. Integrating NAPIC price-per-square-foot benchmarks and transit proximity is the natural next step. Thank you!
