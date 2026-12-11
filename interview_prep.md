# Data Analytics Interview Preparation — Gloria Okeyo

---

## Part 1: Technical Interview Questions

### 1. Explain a `LEFT JOIN` and how it differs from an `INNER JOIN`.
A **`LEFT JOIN`** returns **all rows from the left table** along with matching rows from the right table based on a join key. If a row in the left table has no matching record in the right table, the query still keeps the left row and fills the right table's columns with `NULL`. By contrast, an **`INNER JOIN`** returns **only rows where the join key exists in both tables**, dropping unmatched records.

* **Practical Example:** In my Fetal Health SQLite database (`data/fetal_health.db`), running a `LEFT JOIN` from `ctg_clinical_signals` (`2,113` tracings) to `ctg_histogram_metrics` preserves every clinical recording even if a histogram record were missing—making `LEFT JOIN` essential for auditing data completeness and spotting orphaned records without silently losing rows.

---

### 2. How do you handle missing data in a dataset?
I follow a four-step diagnostic and remediation workflow rather than dropping rows blindly:
1. **Quantify & Profile Missingness:** Calculate the exact percentage of missing values per column and per row to see whether gaps are isolated or systemic.
2. **Diagnose the Mechanism:** Determine whether data is *Missing Completely at Random (MCAR)*, *Missing at Random (MAR)*, or *Missing Not at Random (MNAR)* (for example, skipped survey fields or sensor dropouts during acute events).
3. **Select a Domain-Appropriate Strategy:**
   * **Drop:** Remove columns with excessive missingness (e.g., `>40–50%` missing with low analytical value) or drop rows only when missingness is tiny (`<1–2%`) and MCAR.
   * **Impute:** Use the **median** for skewed numeric variables, the **mean** for symmetric variables, **group-wise imputation** (e.g., median by risk tier or category) when subgroup differences matter, and **mode** or an explicit `"Unknown"` category for categorical fields.
   * **Flag:** Add a binary indicator column (e.g., `is_metric_missing`) when the absence of data itself carries predictive or operational meaning.
4. **Validate Post-Cleaning:** Re-check summary distributions and row counts to confirm imputation did not distort variance or introduce bias.

---

### 3. When should you use the median instead of the mean?
You should use the **median** instead of the **mean** whenever a numeric distribution is **skewed** or contains **extreme outliers**, because the mean pulls heavily toward extreme values while the median reflects the true 50th-percentile center of the data. Use the **mean** when data is roughly symmetric without extreme outliers and you need properties like total sum or variance decomposition.

* **Practical Example:** In my SisPorto 2.0 CTG dataset (`n = 2,113`), `baseline_value` (resting fetal heart rate) has a skewness of `0.02`, so its mean and median are virtually identical. However, `prolongued_decelerations` (`skew = 4.32`) and `histogram_variance` (`skew = 3.22`) are heavily right-skewed due to acute distress spikes—making the **median and interquartile range (IQR)** far more accurate metrics for comparing typical patient groups.

---

### 4. What does a p-value mean in hypothesis testing?
A **p-value** is the probability of observing a test statistic at least as extreme as the one calculated from your sample data, **assuming the null hypothesis ($H_0$) is true**.

* **How to interpret it:** If the p-value is smaller than your pre-set significance threshold (typically $\alpha = 0.05$), the observed difference is unlikely to be due to random chance alone under $H_0$, so you reject the null hypothesis in favor of the alternative hypothesis ($H_1$).
* **Common pitfall to avoid:** A p-value is **not** the probability that the null hypothesis is true, nor does a small p-value alone measure practical impact—it should always be paired with **effect size** or domain thresholds.
* **Practical Example:** In my capstone analysis, a Kruskal-Wallis H-test comparing `abnormal_short_term_variability` across Normal, Suspect, and Pathological cohorts yielded $p < 0.001$, confirming statistically significant separation across risk classes before translating those findings into actionable clinical alert thresholds (`>= 60%` abnormal STV).

---

### 5. How would you investigate a sudden drop in sales?
I use a structured root-cause funnel moving from **data integrity** to **segmentation** to **external/internal drivers**:
1. **Verify Data & Tracking First:** Confirm the drop is real and not caused by a broken ETL pipeline, delayed ingestion, duplicate filtering, timezone shifts, or checkout event logging bugs.
2. **Define Scope & Shape:** Check whether the drop was an abrupt cliff (pointing to a technical outage, pricing error, or stockout) or a gradual slide (pointing to competition, seasonality, or churn), and compare against week-over-week and year-over-year baselines.
3. **Slice & Segment the Data:** Break down revenue into `Traffic × Conversion Rate × Average Order Value (AOV)` and segment across **product category/SKU, region, acquisition channel, device/platform, and customer type (new vs. returning)** to isolate where the loss is concentrated.
4. **Check Internal & External Factors:** Audit recent deployments, payment gateway failures, website latency, out-of-stock top SKUs, expired promotions, or competitor campaigns.
5. **Quantify & Recommend Action:** Estimate the revenue impact of the isolated root cause and propose an immediate mitigation step (e.g., rolling back a broken checkout change or restocking key inventory) alongside ongoing KPI alerting.

---

## Part 2: Behavioural Interview Stories (STAR Method)

### Story 1: Uncovering Hidden Duplicate Bias & Building a Reproducible Clinical Pipeline
* **Situation:** While working on my PLP Track C Public Health Capstone analyzing `2,126` SisPorto 2.0 Cardiotocography (CTG) recordings, initial inspection showed zero missing values (`100%` completeness), which could easily have led to skipping deeper validation and moving straight into statistical testing.
* **Task:** My goal was to design a thorough, reproducible data quality audit (`src/cleaning.py` and `01_cleaning.ipynb`) and normalize the dataset into a relational SQLite database (`data/fetal_health.db`) that clinical stakeholders could trust for triage threshold modeling.
* **Action:** I structured an automated six-dimension quality audit covering completeness, uniqueness, validity, accuracy, consistency, and timeliness. During uniqueness and schema checks, I uncovered `13` exact duplicate CTG recordings, inconsistent column spacing (`baseline value`), and float-encoded class labels. I built parameterized cleaning functions to deduplicate the cohort (`2,126` to `2,113` unique tracings), enforce physiological heart-rate bounds (`50–240` bpm), standardize snake_case headers, and split the cleaned data into three indexed SQLite tables (`ctg_clinical_signals`, `ctg_histogram_metrics`, and `clinical_triage_reference`).
* **Result:** Eliminating the `13` duplicate records prevented artificial cohort inflation, ensured `100%` referential integrity across `2,113` unique clinical records, and provided a clean analytical foundation that confirmed statistically significant separation ($p < 0.001$) in abnormal variability across fetal risk tiers.

---

### Story 2: Coordinating Scientific Deliverables Across Time Zones Under Tight Deadlines
* **Situation:** While serving on the Education and Scientific Committee for the 70th International Pharmaceutical Students' Federation (IPSF) World Congress alongside my final-year Bachelor of Pharmacy coursework, our team had to review and finalize educational and scientific program materials across student committee members working in different time zones.
* **Task:** I needed to help keep review cycles on schedule, align contributors on quality standards, and ensure all assigned deliverables were completed accurately before congress deadlines.
* **Action:** I set up a clear milestone breakdown with explicit task owners and internal buffer deadlines, introduced a concise review checklist so feedback was structured and actionable on the first pass, and communicated early whenever conflicting academic schedules required redistributing review tasks.
* **Result:** Our committee delivered all assigned educational and scientific session materials on time ahead of the August 2025 congress in Nairobi, reducing last-minute revision bottlenecks and strengthening the structured documentation habits I now bring to collaborative data analytics projects.
